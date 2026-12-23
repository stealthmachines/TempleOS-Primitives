# 01. The disc and its RedSea file system

Everything here is read from the disc itself: `ISO/TempleOS.ISO`, 17,350,656 bytes,
sha256 `5d0fc944e5d89c155c0fc17c148646715bc1db6fa5750c0b913772cfec19ba26`.
Each rule names the TempleOS source on that same disc that states it. `T:` means
the disc's own tree, as TempleOS mounts it; `T-expanded/` in this repository holds
those sources expanded.

## 1. Two sizes of block

| Name | Value | Where TempleOS says so |
|---|---|---|
| `BLK_SIZE` | 512 bytes (`1<<BLK_SIZE_BITS`, `BLK_SIZE_BITS` 9) | `T:/Kernel/KernelA.HH.Z`, line 2308 |
| `DVD_BLK_SIZE` | 2048 bytes (`4*BLK_SIZE`) | line 2310 |
| `DVD_BOOT_LOADER_SIZE` | one DVD block | line 2311 |

All RedSea addresses (`clus`, `root_clus`, `drv_offset`) count 512-byte blocks from
the first byte of the image.

## 2. What sits where on the disc

TempleOS writes its own disc with `RedSeaISO()` (`T:/Adam/Opt/Boot/DskISORedSea.HC.Z`).
It puts a small set of CD descriptors in front so that a PC's firmware will boot the
disc, and then the RedSea file system itself. A reader of the files needs none of the
descriptors.

| 2048-byte block | 512-byte block | What it is | Read on this disc |
|---|---|---|---|
| 16 | 64 | primary volume descriptor, type 1, `CD001`; its publisher text is `TempleOS RedSea` | yes |
| 17 | 68 | boot record, type 0, `EL TORITO SPECIFICATION` | yes |
| 18 | 72 | supplementary descriptor, type 2 | yes |
| 19 | 76 | terminator, type 255 | yes |
| 20..21 | 80..87 | boot catalog and boot loader (`DVD_BOOT_LOADER_SIZE`) | yes |
| | **88** | **the RedSea boot record** (`CRedSeaBoot`) | yes |
| | 89..97 | the free-space bitmap (`bitmap_sects` = 9) | yes |
| | 98.. | the root directory, then every directory and file | yes |

Block 88 is not a constant chosen by a reader: TempleOS computes it in
`RedSeaISO()` as `19<<2+(DVD_BLK_SIZE*2+DVD_BOOT_LOADER_SIZE)/BLK_SIZE` = 76 + 12 = 88
(`DskISORedSea.HC`, line 165). When TempleOS mounts a disc
(`T:/Kernel/BlkDev/DskCDDVD.HC.Z`, lines 25 to 37) it looks for the publisher text
`TempleOS RedSea` and takes the same offset. The boot record also stores it
(`drv_offset` below), so a reader can check it.

## 3. The RedSea boot record (`CRedSeaBoot`, 512 bytes)

From `T:/Kernel/KernelA.HH.Z`, line 2335:

| Offset | Size | Field | This disc |
|---|---|---|---|
| 0 | 3 | `jump_and_nop` | |
| 3 | 1 | `signature`: `MBR_PT_REDSEA` 0x88 (a FAT32 boot sector never has it) | 0x88 |
| 4 | 4 | `reserved` | |
| 8 | 8 | `drv_offset` (I64): where the RedSea drive starts, in 512-byte blocks | 88 |
| 16 | 8 | `sects` (I64): the drive's size in blocks | 33,800 (88 + 33,800 = 33,888 = the whole image) |
| 24 | 8 | `root_clus` (I64): the root directory's block | 98 |
| 32 | 8 | `bitmap_sects` (I64) | 9 |
| 40 | 8 | `unique_id` (I64) | 0x000B3C3A0C2A4511 |
| 48 | 462 | `code` | |
| 510 | 2 | `signature2` 0xAA55 | 55 AA |

## 4. A directory entry (64 bytes)

`CDirEntry` (`KernelA.HH`, line 2520) is TempleOS's in-memory entry. Only the part
after `U0 start` is on the disc; `CDIR_SIZE` is defined as exactly that part, and it
is 64 bytes:

| Offset | Size | Field | Meaning |
|---|---|---|---|
| 0x00 | 2 | `attr` (U16) | the bits in section 5 |
| 0x02 | 38 | `name` | `CDIR_FILENAME_LEN` 38, the terminating 0 included, so 37 characters at most |
| 0x28 | 8 | `clus` (I64) | first 512-byte block of the file or directory |
| 0x30 | 8 | `size` (I64) | its size in bytes, as stored (a `.Z` file's compressed size) |
| 0x38 | 8 | `datetime` (`CDate`) | `U32 time` (the fraction of a day) then `I32 date` (days); `KernelA.HH`, line 186 |

A directory is a run of these entries, 8 to a block, read up to the directory's
`size`. An entry whose `name` starts with a 0 byte is unused.

**Every directory starts with two entries that are not its contents.** The first is
the directory itself: in the root it is named `.`, and in every other directory it
carries that directory's own name, `clus` and `size` (for example, the first entry of
`/Adam` is `Adam`, block 473, 2560 bytes). The second is `..`, pointing at the parent.
A reader that walks the tree must skip both, or it walks into itself forever.

The root's size is the `size` field of its own first entry (`.`, 1536 bytes on this
disc).

## 5. Attribute bits

From `KernelA.HH`, lines 2497 to 2510:

| Bit | Name | Letter |
|---|---|---|
| 0x0001 | `RS_ATTR_READ_ONLY` | R |
| 0x0002 | `RS_ATTR_HIDDEN` | H |
| 0x0004 | `RS_ATTR_SYSTEM` | S |
| 0x0008 | `RS_ATTR_VOL_ID` | V |
| 0x0010 | `RS_ATTR_DIR` | D |
| 0x0020 | `RS_ATTR_ARCHIVE` | A |
| 0x0100 | `RS_ATTR_DELETED` | X |
| 0x0200 | `RS_ATTR_RESIDENT` | T |
| 0x0400 | `RS_ATTR_COMPRESSED` | Z |
| 0x0800 | `RS_ATTR_CONTIGUOUS` | C |
| 0x1000 | `RS_ATTR_FIXED` | F |

On this disc only five combinations occur (`VERIFY/MANIFEST.tsv`):

| attr | Meaning | Count |
|---|---|---|
| 0x0810 | directory, contiguous | 60 |
| 0x0C00 | file, compressed, contiguous | 626 |
| 0x0C20 | the same, archive bit set | 19 |
| 0x0820 | file, contiguous, archive bit set | 6 |
| 0x0800 | file, contiguous (`/0000Boot/0000Kernel.BIN.C`) | 1 |

Every file and directory on the disc is contiguous: its bytes are the `size` bytes
starting at block `clus`. There is no chain of blocks to follow.

## 6. Reading a file, step by step

1. Read the 512-byte block 88. Check `signature` 0x88 and `signature2` 0xAA55.
2. Take `root_clus`. Read the root's first entry to learn the root's `size`.
3. To find `A/B/C`: in the current directory, skip the first two entries, compare
   each `name` with the next part of the path (TempleOS compares without regard to
   case), and take its `clus` and `size`. Repeat for each part.
4. The file is the `size` bytes at byte `clus * 512` of the image.
5. If `attr` has `RS_ATTR_COMPRESSED` (0x0400) the file is a `CArcCompress`:
   expand it as in `02-LZW-Z.md`. Its name ends in `.Z`.

## 7. What this disc holds

652 files in 60 directories. 645 of the files are compressed (`.Z`); the 7 that are
not are `/0000Boot/0000Kernel.BIN.C` (the kernel image the boot loader reads),
`/Downloads/Linux/TOSZ`, `/Downloads/Linux/gw`, `/Downloads/Linux/make_tosz`,
`/Downloads/Linux/TOSZ.CPP`, `/Downloads/ReadMe.TXT` and
`/Demo/WebLogDemo/access_170622.log`. `T/` in this repository holds every file
exactly as its bytes sit on the disc. `VERIFY/MANIFEST.tsv` lists each one with its
attributes, block, size and sha256.

The version is V5.03: `T:/Kernel/KGlbls.HC.Z` sets `sys_os_version=5.030`, and
`T:/Doc/Start.DD.Z` names V5.03.
