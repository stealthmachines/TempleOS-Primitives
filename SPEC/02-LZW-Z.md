# 02. `.Z` files: `CArcCompress`

TempleOS compresses a file with its own LZW, written by Terry Davis in
`T:/Kernel/Compress.HC.Z` (expanded: `T-expanded/Kernel/Compress.HC`). Every rule
below is from that file and from `T:/Kernel/KernelA.HH.Z`, lines 3683 to 3721.

## 1. The header (17 bytes)

```
public class CArcCompress
{
  I64 compressed_size,expanded_size;
  U8  compression_type;
  U0  body;
};
```

| Offset | Size | Field |
|---|---|---|
| 0 | 8 | `compressed_size`: the whole file, header included (it equals the file's `size` in its directory entry) |
| 8 | 8 | `expanded_size`: the bytes the file expands to |
| 16 | 1 | `compression_type` |
| 17 | | `body` |

| `compression_type` | Value | Body |
|---|---|---|
| `CT_NONE` | 1 | the `expanded_size` bytes, as they are |
| `CT_7_BIT` | 2 | LZW, codes start at 8 bits (every input byte was below 0x80) |
| `CT_8_BIT` | 3 | LZW, codes start at 9 bits |

On this disc: 1 file is `CT_NONE`, 525 are `CT_7_BIT` and 119 are `CT_8_BIT`.

`CompressBuf()` picks the type itself: `ArcDetermineCompressionType()` returns
`CT_8_BIT` if any byte has bit 7 set, otherwise `CT_7_BIT`. If the compressed stream
does not fit in the input's own size plus the header, it stores the file as
`CT_NONE`.

## 2. The table

`CArcCtrl` holds a fixed table of `1<<ARC_BITS_MAX` entries (`ARC_BITS_MAX` 12, so
4096) and a fixed array of 4096 hash heads. Nothing is allocated while expanding
except the output and a 4096-byte stack. Each entry (`CArcEntry`, 16 bytes) holds
`next` (the next entry with the same prefix), `basecode` (the prefix's code) and `ch`
(the byte that extends it).

Set-up (`ArcCtrlNew`):

- `min_bits` = 7 for `CT_7_BIT`, otherwise 8.
- `min_table_entry` = `1<<min_bits` (128 or 256). Codes below it are single bytes.
- `free_idx` = `min_table_entry`, `next_bits_in_use` = `min_bits+1`,
  `free_limit` = `1<<next_bits_in_use`.
- `saved_basecode` = `U32_MAX`, `entry_used` = TRUE, then one `ArcEntryGet()`,
  then `entry_used` = TRUE again.

## 3. `ArcEntryGet()`: the next free entry

This routine is written in assembly in `Compress.HC`, with its HolyC form kept beside
it in a comment. It does nothing unless `entry_used` is set. Otherwise it clears
`entry_used`, makes the waiting entry current (`cur_entry` = `next_entry`,
`cur_bits_in_use` = `next_bits_in_use`), and finds the next one:

- While `next_bits_in_use` < 12: `next_entry` is entry `free_idx`, and `free_idx`
  goes up by one. When it reaches `free_limit`, `next_bits_in_use` goes up by one and
  `free_limit` doubles. So code widths grow from 8 or 9 bits up to 12.
- At 12 bits the table is full and entries are reused: step `free_idx` forward
  (wrapping from 4096 back to `min_table_entry`) until an entry is found that is no
  one's prefix (its hash head is empty). Unlink that entry from its parent's list
  (the list starting at the hash head of its `basecode`), and use it.

The table is never cleared. Old strings that are not a prefix of anything are
recycled one at a time.

## 4. Expanding (`ArcExpandBuf`)

Codes are read with `BFieldExtU32(buf, bit_pos, bits)`: the 4 bytes at
`bit_pos>>3`, little-endian, shifted right by `bit_pos&7`, masked to `bits`. The
first bit of the body is bit 17×8 = 136 of the file. Codes are packed least
significant bit first.

```
first code (next_bits_in_use wide)  -> write it as a byte; ArcEntryGet; last_ch = it
lastcode = first code
while output not full and src_pos + next_bits_in_use <= compressed_size*8:
    basecode = next code (next_bits_in_use wide)
    if cur_entry is entry[basecode]:           // the code not yet in the table
        push last_ch; code = lastcode
    else
        code = basecode
    while code >= min_table_entry:             // walk the string back to its first byte
        push entry[code].ch; code = entry[code].basecode
    push code; last_ch = code                  // its first byte
    cur_entry.basecode = lastcode; cur_entry.ch = last_ch
    link cur_entry at the head of hash[lastcode]'s list
    entry_used = TRUE; ArcEntryGet
    pop the stack into the output
    lastcode = basecode
```

The stack is popped in reverse, so the string comes out in order. Expanding stops
when `expanded_size` bytes have been written.

Note that the width read is always `next_bits_in_use`, the width of the entry that
will be filled next; the compressor writes with the same rule (`cur_bits_in_use`
after its own `ArcEntryGet`), so both sides change width at the same code.

## 5. Compressing (`CompressBuf` / `ArcCompressBuf`)

The compressor keeps the longest string it can find in the table, writes its code
at `cur_bits_in_use` bits, adds that string plus the next byte as a new entry, and
starts again from that byte. `ArcFinishCompression` writes the last code, advancing
by `next_bits_in_use`. The output is `(dst_pos+7)>>3` bytes, with the header filled
in last.

## 6. How this was checked

Two checks, both run on every `.Z` file on the disc:

1. **Expansion.** Every one of the 645 `.Z` files expands to exactly
   `expanded_size` bytes, and the stream ends where `compressed_size` says.
2. **Round trip.** Each expanded file was compressed again with `CompressBuf()` as
   `Compress.HC` writes it. All 645 came out byte for byte identical to the `.Z` file
   on the disc, header included. Since compression is deterministic, this proves the
   expansions in `T-expanded/` are exactly what Terry Davis compressed.

`VERIFY/MANIFEST.tsv` gives the sha256 of every file on the disc and of every
expansion. Some sizes, to check a reader against:

| File on T: | On disc | Expanded | Type |
|---|---|---|---|
| `/Demo/Print.HC.Z` | 442 bytes | 642 bytes | `CT_7_BIT` |
| `/Kernel/Compress.HC.Z` | 3,581 bytes | 7,600 bytes | `CT_7_BIT` |
| `/Compiler/Lex.HC.Z` | 10,655 bytes | 26,595 bytes | `CT_7_BIT` |
| `/Demo/Graphics/Bounce.HC.Z` | 616 bytes | 782 bytes | `CT_8_BIT` (its source names a variable θ, byte 0xE9) |

## 7. Bytes a reader must keep

Expanded TempleOS text is not plain ASCII, and a reader must not "clean" it:

- Byte 0x1F is `CH_SHIFT_SPACE` (`KernelA.HH`, line 3456), a space that DolDoc does
  not break a line at. It appears all through the sources, in comments, in
  `$LK` links and inside strings.
- Byte 0xE6 is µ in TempleOS's character set (see `03-PRINT.md`).
- Lines end in a single 0x0A.
- A DolDoc file (`.DD`, and many `.HC`) may carry binary data (sprites) after the
  text's terminating 0 byte.

Of the files on the earlier `main` of this repository (taken from a GitHub mirror,
not from this disc), 124 differ from the disc only because the mirror shows each 0x1F
as a space, and 40 differ in the binary part after the text. See
`VERIFY/mirror_comparison.tsv`.
