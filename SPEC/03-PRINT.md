# 03. `Print()`: the format language of `StrPrintJoin`

Every TempleOS print goes through one routine, `StrPrintJoin()` in
`T:/Kernel/StrPrint.HC.Z` (line 208 of the expansion). `Print()`, `StrPrint()`,
`MStrPrint()` and `DocPrint()` all hand it a format and their arguments. In HolyC a
statement that is only a string, such as `"%d\n",x;`, is a `Print()` call. The
user's guide to these codes is `T:/Doc/Print.DD.Z`.

TempleOS's format codes look like C's but are not C's. This section says what
TempleOS does, from its own source, and marks where C would differ.

## 1. Grammar

Read left to right, exactly in this order (`StrPrint.HC`, lines 237 to 317):

```
%  [-]  [0]  [width | *]  [. [prec | *]]  { $ | / | , | t | l | h... }  code
```

| Part | Meaning | Flag set (TempleOS's `PRTF_*`, `KernelA.HH` line 3869) |
|---|---|---|
| `-` | left-justify | `PRTF_LEFT_JUSTIFY` 0x002 |
| `0` | pad with zeros | `PRTF_PAD_ZERO` 0x001 |
| digits, or `*` | width (`len`); `*` takes it from the next argument | |
| `.` digits, or `.*` | decimals (`dec_len`); its presence alone sets a flag | `PRTF_DECIMAL` 0x100 |
| `$` | for `%F`: the argument is a document, not a file name | `PRTF_DOLLAR` 0x010 |
| `/` | for `%Q`/`%q` | `PRTF_SLASH` 0x020 |
| `,` | group digits with commas | `PRTF_COMMA` 0x008 |
| `t` | truncate to the width | `PRTF_TRUNCATE` 0x004 |
| `l` | accepted and ignored | |
| `h?` | the aux number: choose it yourself (engineering letters) | `PRTF_AUX_FMT_NUM` 0x080 and `PRTF_QUESTION` 0x040 |
| `h*` | the aux number from the next argument | `PRTF_AUX_FMT_NUM` |
| `h` [`-`] digits | the aux number, signed | `PRTF_AUX_FMT_NUM` (and `PRTF_NEG_AUX_FMT_NUM` 0x800) |

The `$ / , t l h` group may come in any order and any number of times, but only
after the width and decimals. So `%10,h3d` is valid and `%,10d` is not what it looks
like: the width part is already over when `,` is read, so `1` is taken as the code.
TempleOS has no code `1`; nothing is printed for it, and the `0d` that follows is
printed as text. `-` and `0`
are tested once each, in that order: `%-0` works, `%0-` does not.

`*` reads the next argument as the width (or decimals, or aux number) before the
value itself is read.

## 2. Codes

| Code | Argument | What TempleOS prints | Where C differs |
|---|---|---|---|
| `d` | I64 | signed decimal; with `h`, engineering form (section 4) | C has no `h` aux number; C's `h` means `short` |
| `u` | U64 | unsigned decimal; same `h` rule | |
| `x` / `X` | U64 | hex, lower / upper case; `,` groups every 4 digits | C has no grouping |
| `b` / `B` | U64 | binary; `,` groups every 4 digits | C has none |
| `c` / `C` | I64 | the argument as up to 8 characters, lowest byte first, to its first 0 byte; `C` upper-cases them; with `h`, the aux number repeats it (`%h25c` prints 25 of it) | C prints one character |
| `s` | U8 * | a string | |
| `S` | | `Define()` of the argument | |
| `z` / `Z` | two | `LstSub` / `DefineSub` of a list and an index | |
| `f` | F64 | fixed point (section 3) | see section 3 |
| `e` | F64 | exponent form; width defaults to 12, `t` is forced | |
| `g` | F64 | `f` or `e`, by size; width defaults to 12, `t` forced | |
| `n` | F64 | engineering form (section 4); width defaults to 12, `t` forced | C's `%n` writes a count into memory |
| `p` / `P` | address | the function and offset it lies in; `P` also as a link | |
| `D` / `T` | CDate | `mm/dd/yy` / `hh:mm:ss` | |
| `F` | file name, or document with `$` | the file's text | |
| `Q` / `q` | U8 * | a string quoted / unquoted for source | |
| `%` | | `%` | |

`t` cuts the printed number to the width, keeping its last digits (for a number) or
first characters (for text through `OutStr`).

Integers (`sp_out_num`, line 488): the sign counts toward the width. With `0` the
sign is printed first and then the zeros; without it, the spaces come first and then
the sign. **`-` (left-justify) applies only to text** (`OutStr`, which `s`, `c`, `F`,
`D`, `T` and the others use). Numbers from `d u x X b B f e g n` are always right
aligned, whatever `-` says: `%-12f` of a small number is right aligned.

## 3. `%f`

From line 523:

1. A negative value sets `PRTF_NEG` and is made positive. Infinity prints the
   infinity sign.
2. `n` = `Log10(d)` (F64).
3. With decimals `i` = `dec_len` (less a quarter of them when `,` is given):
   if `n+i > 17`, scale by `10^(i-n)` after moving `n` past the excess; else scale by
   `10^i` and set `n` to 0. Without decimals, values above 10^17 are scaled down and
   the dropped digits are printed as zeros.
4. `m = Round(d)`: one F64 rounding, to nearest.
5. The digits of `m` are written, the decimal point is placed `dec_len` digits from
   the right, and zeros stand in for the scaled-away digits.
6. With `,`, commas go every 3 digits on both sides of the point.

The point of step 3 is that each step is a floating-point operation, and each one
rounds. `d*=Pow10I64(i)` rounds the product to an F64 before step 4 rounds it again.
For a value that is not exact in binary, the two roundings can land on a different
last digit from a single exact rounding: 9.95 is stored as 9.949999999999999289...,
so `%.1f` rounds it exactly to 9.9, but `9.95*10` in F64 is exactly 99.5, which
`Round` takes to 100, and TempleOS prints `10.0`.

## 4. Engineering form: `%n`, and `%d`/`%u` with `h`

From line 712 (`sp_out_eng`):

1. `n` = `FloorI64(Floor(Log10(d)), 3)`: the power of ten, down to a multiple of 3.
   `d /= 10^n`.
2. If there is an aux number and `-24 <= n <= 24`, a letter is written for the
   power:
   - `h?`: the letter for `n` itself, and `d` stays in 1..999.
   - `h` *k*: the letter for 10^*k* (k a multiple of 3 makes sense), and `d` is
     scaled to that unit, so `%16.2h-6n` of 0.00123456789 prints 1234.57µ.
3. Otherwise it writes `e` and the power (`e-6`).
4. If no decimals were given, they are chosen to fill the width: the width, less
   the letter, less the sign, less the integer digits (`d1 >= 10` and
   `d1 >= 100` each take one more).

The letters (`StrPrint.HC`, lines 200 and 201) are indexed by power/3:

| power | 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 |
|---|---|---|---|---|---|---|---|---|
| letter | K | M | G | T | P | E | Z | Y |

| power | -3 | -6 | -9 | -12 | -15 | -18 | -21 | -24 |
|---|---|---|---|---|---|---|---|---|
| letter | m | µ (byte 0xE6) | n | p | f | a | z | y |

Index 0 of both tables is byte 0x1F, `CH_SHIFT_SPACE`; at power 0 a space is written
instead.

`%d` and `%u` with `h` use the same path with the integer as an F64 and a default
width of 12, so `%10h?d` of 123456789 prints `123.45679M`.

## 5. `T:/Demo/Print.HC`, the demonstration

The disc's own demonstration of these codes, line by line, and what it prints
(`VERIFY/Print.HC.expected`; µ is byte 0xE6):

| Line | Prints |
|---|---|
| `"%10h?d\n",123456789;` | `123.45679M` |
| `"%10h?d\n",12345;` | `12.345000K` |
| `"%10h3d\n",123456789;` | `123456.79K` |
| `"%10h3d\n",12345;` | `12.345000K` |
| `"%10,h3d\n",123456789;` | `123,456.8K` |
| `"%10,h3d\n",12345;` | ` 12.345,0K` |
| `"%16h?n\n",.00123456789;` | `1.2345678900000m` |
| `"%16h?n\n",12345.0;` | `12.345000000000K` |
| `"%16.2h-6n\n",.00123456789;` | `        1234.57µ` |
| `"%16.2h-6n\n",12345.0;` | ` 12345000000.00µ` |
| `"%h25c\n",'x';` | 25 `x` |
| `"%h*c\n",25,'y';` | 25 `y` |
| `'zzzz\n';` | `zzzz` (a character constant alone is `PutChars`, up to 8 characters) |

Note the comma quirk in ` 12.345,0K`: with `,` the commas are counted from the
decimal point outward in both directions, as section 3 step 6 says.
