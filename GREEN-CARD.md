# RISC-III Green Card

## Quick reference · mirrors ISA.md Canonical Architecture Draft 0.2

> **Status: reference, not normative.** This card summarises `ISA.md` Draft 0.2 on one
> page. Every marker below is copied from `ISA.md`; the card ratifies nothing and adds no
> rule. Where this card and `ISA.md` disagree, the card is a Sin and `ISA.md` wins.
> When `ISA.md` changes, this card MUST be updated in the same Confession or the next one.

Markers: **[R]** RATIFIED · **[P]** PROPOSED (not binding) · **[O]** OPEN (do not depend on it).
Trits: `T` = −1, `0` = 0, `1` = +1, most significant first. Fields listed MSB → LSB.

---

### Data units [R] (ISA §2)

| Unit | Trits | Range |
|---|---|---|
| Trit | 1 | −1 .. +1 |
| Tryte | 3 | −13 .. +13 |
| Word | 9 | −9,841 .. +9,841 |
| Address | 18 | −193,710,244 .. +193,710,244 |

Widen by filling high trits with `0` (no sign extension). Arithmetic wraps mod 3^9 and
never traps in the basic instructions [R]. Checked arithmetic MAY exist; encoding [O] (Q7).

### Registers (ISA §4)

| Class | Names | Width | Status |
|---|---|---|---|
| General | R0 .. R8 | 9 trits | [R] |
| Address | A0, A1, A2 | 18 trits | [R] |
| Special | PC, SP, LR | 18 trits | [R] |

Register field = 2 trits, ID = value + 4 [P]:

| Field | `TT` | `T0` | `T1` | `0T` | `00` | `01` | `1T` | `10` | `11` |
|---|---|---|---|---|---|---|---|---|---|
| ID | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| R space | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| A space | A0 | A1 | A2 | SP | LR | PC | rsv | rsv | rsv |

`00` is R4 or LR, never "no register"; unused fields are encoded `00` and ignored [P].
Writing PC outside control flow, or naming A IDs 6..8, raises illegal instruction [P].

### Instruction formats (ISA §7)

Lengths 9 or 27 trits [R]. Primary opcode 3 trits, `TTT` = EXT [R]. `000` = NOP [P].
Opcode in trits 8..6 of the first word [P].

| Fmt | Fields | Status |
|---|---|---|
| R | OP 3 · Rd 2 · Rs1 2 · Rs2 2 | [P] |
| R2 | OP 3 · Rd 2 · Rs 2 · `00` | [P] |
| I | OP 3 · Rd 2 · imm 4 (±40) | [P] |
| X | OP 3 · MODE 2 · DST 2 · SRC 2 | [P] |
| M | OP 3 · Rd/Rs 2 · As 2 · offset 2 (±4, unit [O] Q2) | [P] |
| J | OP 3 · offset 6 (±364 words) | [P] |
| A | OP 3 · As 2 · `0000` | [P] |
| S | OP 3 · code 6 (±364) | [P] |
| EXT | `TTT` · SUBOP 3 · AUX 3, then 0 or 2 payload words; length set by SUBOP | [P], details [O] Q5 |

### Primary opcode map [P] (ISA §9, whole map [O] Q11)

| Val | Trits | Op | Fmt | | Val | Trits | Op | Fmt |
|---|---|---|---|---|---|---|---|---|
| −13 | `TTT` | **EXT** [R] | ext | | +1 | `001` | LDI | I |
| −12 | `TT0` | SYS | S | | +2 | `01T` | ADDI | I |
| −11 | `TT1` | ERET | S | | +3 | `010` | ADD | R |
| −10 | `T0T` | JMPA | A | | +4 | `011` | SUB | R |
| −9 | `T00` | CALLA | A | | +5 | `1TT` | MUL | R |
| −8 | `T01` | J | J | | +6 | `1T0` | NEG | R2 |
| −7 | `T1T` | CALL | J | | +7 | `1T1` | SH | R |
| −6 | `T10` | LD | M | | +8 | `10T` | MIN | R |
| −5 | `T11` | ST | M | | +9 | `100` | MAX | R |
| −4 | `0TT` | LDT | M | | +10 | `101` | CMP | R |
| −3 | `0T0` | STT | M | | +11 | `11T` | reserved | — |
| −2 | `0T1` | XFER | X | | +12 | `110` | reserved | — |
| −1 | `00T` | MOV | R2 | | +13 | `111` | reserved | — |
| 0 | `000` | **NOP** | — | | | | | |

### EXT SUBOP map [P] (ISA §10, allocation [O] Q6)

| SUBOP | Op | Length | AUX | Payload I | Payload II |
|---|---|---|---|---|---|
| `001` | BR3 | 3 words | Rs · `0` | Δ− (words) | Δ+ (words) |
| `01T` | LDI.W | 3 words | Rd · `0` | value | `0` (C4) |
| `010` | LDI.A | 3 words | Ad · `0` | low word | high word |
| `TTT` | reserved: second level of extension | — | | | |
| others | reserved: illegal instruction, no payload consumed | — | | | |

### Key semantics (ISA §8)

- `CMP Rd, Rs1, Rs2` → −1 / 0 / +1 on mathematical values [R]; format R [P].
- `BR3 Rs, Δ−, Δ+` [P]: next PC = PC + 9 (+ 3·Δ− if Rs < 0, + 0 if Rs = 0, + 3·Δ+ if Rs > 0).
- `J`/`CALL` [P]: PC + 3 + 3·offset; `CALL`/`CALLA` set LR ← PC + 3; `RET` = `JMPA LR`.
- `SH` [P]: Rd ← Rs1 × 3^Rs2; |count| ≥ 9 gives 0. `MIN`/`MAX` = Kleene AND/OR [P];
  NOT = same trit op as NEG, mnemonic [O] Q12.
- `XFER` MODE [P]: −4 `GET.LO` · −3 `GET.HI` · −2 `SET.LO` · −1 `SET.HI` · 0 `MOV.A` ·
  +1..+4 reserved. A = HI × 3^9 + LO.

### Memory and privilege (ISA §5, §6)

- Von Neumann, tryte-addressed, little-endian [R]. Aligned ⇔ `addr[0] == 0`;
  mandatory alignment [O] Q3. Word layout forward vs centered [O] Q1.
- Regions by sign [P]: negative = kernel, null word = no access, positive = user.
- Privilege trit [R]; values [P]: −1 supervisor · 0 reserved (fetch faults) · +1 user.
  Reset MUST set −1 and PC to a kernel-region vector [P].
- Exception vectors in negative space; controlled entry into supervisor mode [R].
  Cause list [P]; saved state, vector addresses, interrupts [O] Q8, Q9.

### Still open (ISA §13)

Q1 word layout · Q2 M offset unit · Q3 alignment · Q4 mode 0 · Q5 EXT format ·
Q6 SUBOPs · Q7 carry/overflow · Q8 exception state · Q9 interrupts and I/O ·
Q10 characters · Q11 opcode map · Q12 Kleene NOT · Q13 PC as source ·
Q14 address overflow · Q15 reset values. Known inconsistencies: Confessions C1..C6 (ISA §14).

---

*Never mistake two possibilities for all possibilities.*
