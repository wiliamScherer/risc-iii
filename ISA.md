# RISC-III Instruction Set Architecture

## Genesis T9 · Canonical Architecture Draft 0.2

> *Never mistake two possibilities for all possibilities.*

*The specification is sovereign.*

---

## 0. Status of this document

This is **Draft 0.2** of the RISC-III Instruction Set Architecture. It records the
decisions of the design council so far. Companion documents:

- `MANIFESTO.md`: the project's principles and commandments (not normative for implementers).
- `ABI.md`: calling convention, stack layout and register roles for Trust and TrinityOS (not yet written).

### 0.1 Authority

This document defines the architecture. Emulators, assemblers, compilers and hardware
conform to it; none of them defines it. Where an implementation and this document
disagree, the implementation is wrong.

### 0.2 Requirement language

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT,
RECOMMENDED, MAY and OPTIONAL are to be interpreted as described in RFC 2119 and
RFC 8174 when, and only when, they appear in all capitals.

### 0.3 Ratification markers

Every rule in this document carries one of three markers:

| Marker | Meaning |
|---|---|
| **[RATIFIED]** | Accepted by the council. Normative. |
| **[PROPOSED]** | Put forward in the current round. Written in normative language so it can be ratified as is, but **not binding** until ratified. |
| **[OPEN]** | Undecided. Implementations MUST NOT depend on any particular answer. Listed in §13. |

A section heading's marker applies to every rule under it unless a rule carries its
own marker.

**Classification rule used for this draft.** An item is marked [RATIFIED] if it was
approved in the council's checklist or appeared in the Canonical Architecture Draft
0.2 table without being named among the items explicitly not yet ratified (exact EXT
format, BR3 offset unit, mandatory alignment, reserved address zero, third privilege
mode). Everything else from the current round is [PROPOSED]. The council should
correct any misclassification.

---

## 1. Notation

1. A **trit** takes one of three values: −1, 0, +1. In text and encodings they are
   written `T`, `0` and `1` respectively.
2. Trit strings are written **most significant trit first**. `1T` is 1·3 + (−1) = +2.
3. Trits within a word are numbered **0 (least significant) to 8 (most significant)**.
   Trits within an address are numbered 0 to 17.
4. Decimal numbers use commas as thousands separators: 9,841.
5. `x[i]` denotes trit *i* of value *x*. `x[j:i]` denotes trits *j* down to *i*.
6. `3^n` denotes three to the power *n*.

---

## 2. Data model [RATIFIED]

### 2.1 Units

| Unit | Trits | Distinct values | Signed range |
|---|---|---|---|
| Trit | 1 | 3 | −1 to +1 |
| Tryte | 3 | 27 | −13 to +13 |
| Word | 9 (3 trytes) | 19,683 | −9,841 to +9,841 |
| Address | 18 (2 words) | 387,420,489 | −193,710,244 to +193,710,244 |

All values are **balanced ternary**. There is no separate unsigned interpretation: every
trit string denotes exactly one integer, and its sign is the sign of its most significant
non-zero trit.

### 2.2 Width conversion

Because balanced ternary needs no sign extension, widening a value MUST be done by
filling the new high-order trits with `0`. This preserves the value for both positive and
negative numbers. Narrowing a value MUST be done by discarding high-order trits, which is
the balanced wraparound defined in §8.1.

### 2.3 Three meanings for three states

The same three trit states carry different meanings depending on the instruction that
consumes them. The architecture keeps these meanings separate:

| Domain | −1 | 0 | +1 |
|---|---|---|---|
| Arithmetic | minus one | zero | plus one |
| Logic (Kleene) | false | unknown | true |
| Comparison | less than | equal | greater than |

An instruction's definition states which domain its operands and result belong to.

---

## 3. Implementation freedom: the temple and its material [RATIFIED]

Ternary purity governs the **programmer-visible architecture**, not its implementation.

1. An implementation MAY represent trits internally in any way, including binary
   integers in an emulator or two physical bits per trit in an FPGA.
2. Such internal representations are not architectural and are not violations of this
   specification.

### 3.1 On heresy: unrepresentable states [PROPOSED]

An implementation that encodes a trit in two bits has a fourth bit pattern that names
no trit (conventionally `11`).

1. An implementation MUST NOT expose such a pattern through any architectural register,
   memory location or instruction result.
2. An implementation SHOULD treat the appearance of such a pattern in internal state as an
   implementation fault, not as an architectural exception.

---

## 4. Register file

### 4.1 Registers [RATIFIED]

| Class | Names | Count | Width |
|---|---|---|---|
| General-purpose | R0 to R8 | 9 | 9 trits (1 word) |
| Address | A0, A1, A2 | 3 | 18 trits |
| Special | PC, SP, LR | 3 | 18 trits |

- **PC** holds the address of the instruction being executed.
- **SP** is the stack pointer. Its use is defined by `ABI.md`.
- **LR** is the link register. It receives the return address of a call.

### 4.2 Address-register namespace [PROPOSED]

The address registers and special registers share one namespace, the **A namespace**.
Instructions that name an address register (`As`, A-class `DST`/`SRC`) select from it.

### 4.3 Register identifier encoding [PROPOSED]

A register field is 2 trits. Its balanced value *v* (−4 to +4) selects register
identifier *v* + 4. The same identifier is interpreted in the R namespace or the A
namespace according to the instruction.

| Encoding | Value | ID | R namespace | A namespace |
|---|---|---|---|---|
| `TT` | −4 | 0 | R0 | A0 |
| `T0` | −3 | 1 | R1 | A1 |
| `T1` | −2 | 2 | R2 | A2 |
| `0T` | −1 | 3 | R3 | SP |
| `00` | 0 | 4 | R4 | LR |
| `01` | +1 | 5 | R5 | PC |
| `1T` | +2 | 6 | R6 | reserved |
| `10` | +3 | 7 | R7 | reserved |
| `11` | +4 | 8 | R8 | reserved |

Rules:

1. PC MAY be named as a source by any instruction that reads the A namespace.
2. PC MUST NOT be written by any instruction other than the control-flow instructions of
   §8.7 and exception entry and return (§11). An instruction that names PC as a
   destination MUST raise an illegal-instruction exception.
3. An instruction that names a reserved A identifier (6, 7, 8) MUST raise an
   illegal-instruction exception.

Note: because of the +4 bias, the field encoding `00` is **not** "no register"; it is R4
or LR. Where a format leaves a register field unused, this document says so explicitly,
and the field MUST be encoded as `00` and ignored.

---

## 5. Memory model

### 5.1 Organisation [RATIFIED]

1. RISC-III is a **Von Neumann** architecture: instructions and data share one address
   space.
2. Memory is **tryte-addressed**: each address names one tryte.
3. Multi-tryte values are stored **little-endian**: the least significant tryte is at the
   lowest address.
4. Addresses are **signed balanced** 18-trit values (§2.1).

### 5.2 Words in memory [RATIFIED with OPEN layout]

A word occupies three consecutive trytes. Within a word, tryte at the lowest address
holds trits 2..0, the next holds trits 5..3, and the highest holds trits 8..6.

Which three trytes a word **at address *a*** occupies is [OPEN] (§13, Q1). The two
candidates are:

| Layout | Word at *a* covers | Notes |
|---|---|---|
| **Forward** (council proposal) | *a*, *a*+1, *a*+2 | Leaves residual trytes at the ends of the space (§5.4). |
| **Centered** | *a*−1, *a*, *a*+1 | 3^17 aligned words tile the whole space exactly. |

An 18-trit value stored in memory occupies two consecutive words, the low word at the
lower address.

### 5.3 Alignment [OPEN]

An address is **aligned** when it is a multiple of 3. In balanced ternary this holds
exactly when trit 0 is zero:

```
aligned(addr) = (addr[0] == 0)
```

Whether word accesses and instruction fetches MUST be aligned is [OPEN] (§13, Q3).
The rest of this draft assumes instructions are aligned, since the BR3 offset unit
(§8.7.1) was chosen for that case.

### 5.4 Address-space geography [PROPOSED]

The sign of an address selects its region:

| Region | Sign | Access |
|---|---|---|
| Kernel | negative | supervisor only |
| Null | zero word | no access in any mode |
| User | positive | supervisor and user |

1. The entire word that contains address 0 MUST be reserved as the **null word**. Any
   fetch, load or store that touches a tryte of the null word MUST raise a null-access
   exception, in every privilege mode.
2. The region of an address is determined by its sign, that is, by its most significant
   non-zero trit. Implementations need not compare against any constant.

The concrete boundaries depend on the word layout (Q1):

| | Forward layout | Centered layout |
|---|---|---|
| Kernel | −193,710,244 to −1 (193,710,244 trytes) | −193,710,244 to −2 (193,710,243 trytes) |
| Null word | 0 to +2 | −1 to +1 |
| User | +3 to +193,710,244 (193,710,242 trytes) | +2 to +193,710,244 (193,710,243 trytes) |
| Full aligned words | 3^17 − 1 = 129,140,162 | 3^17 = 129,140,163 |
| Residual trytes | 1 at the negative end (−193,710,244), 2 at the positive end (+193,710,243, +193,710,244) | none |

For the forward layout, the council proposes: residual trytes MAY be accessed
individually by tryte operations, and any word access that would extend beyond
±193,710,244 MUST raise an exception.

---

## 6. Privilege

### 6.1 Privilege trit [RATIFIED]

The processor's current privilege is held in a single **privilege trit**. There is no
privilege bit.

### 6.2 Privilege values [PROPOSED]

| Trit | Mode | Permitted accesses |
|---|---|---|
| −1 | Supervisor | kernel and user regions |
| 0 | Reserved | none |
| +1 | User | user region only |

1. A privilege trit of 0 MUST NOT grant any access. Any instruction fetch while the
   privilege trit is 0 MUST raise a reserved-privilege exception. Mode 0 is reserved for
   a future extension (for example, a debug monitor).
2. Privilege MUST be checked on instruction fetch, load and store, for every tryte
   accessed, including every tryte of a multi-tryte access.
3. Unprivileged software MUST NOT be able to change the privilege trit except through
   the controlled entry mechanism of §11 (exceptions and `SYS`).
4. This protection separates kernel from user. It does not isolate user processes from
   each other; that requires mechanisms outside this draft.

### 6.3 Reset [PROPOSED]

On reset, an implementation:

1. MUST set the privilege trit to −1 explicitly.
2. MUST set PC to the reset vector, which lies in the kernel (negative) region.
3. MUST NOT rely on any register or memory being zero to establish privilege.

*Privilege is granted, never presumed.*

---

## 7. Instruction encoding

### 7.1 Lengths [RATIFIED]

Instructions are 9 trits (1 word) or 27 trits (3 words) long.

### 7.2 Opcode space [RATIFIED]

1. The primary opcode is 3 trits, giving 27 primary opcodes (−13 to +13).
2. Primary opcode `TTT` (−13) is the **EXT** prefix.

### 7.3 Field placement [PROPOSED]

Format diagrams list fields from the most significant trit to the least. The primary
opcode occupies trits 8..6 of the first instruction word. Because memory is
little-endian, the opcode is in the highest-addressed tryte of that word.

In a 3-word instruction, the header word is at the lowest address, followed by Payload I
and then Payload II.

### 7.4 NOP [PROPOSED]

Primary opcode `000` is **NOP**. The all-zero word `000000000` is therefore a NOP, so
zero-filled memory contains no destructive instructions.

### 7.5 One-word formats [PROPOSED]

All one-word formats total 9 trits.

| Format | Fields (MSB → LSB) | Used by |
|---|---|---|
| **R** | OP(3) · Rd(2) · Rs1(2) · Rs2(2) | three-register operations |
| **R2** | OP(3) · Rd(2) · Rs(2) · unused(2) = `00` | MOV, NEG |
| **I** | OP(3) · Rd(2) · imm(4) | LDI, ADDI |
| **X** | OP(3) · MODE(2) · DST(2) · SRC(2) | XFER |
| **M** | OP(3) · Rd/Rs(2) · As(2) · offset(2) | loads and stores |
| **J** | OP(3) · offset(6) | J, CALL |
| **A** | OP(3) · As(2) · unused(4) = `0000` | JMPA, CALLA |
| **S** | OP(3) · code(6) | SYS, ERET |

Immediate and offset fields are balanced signed values: a 2-trit field spans −4 to +4,
a 4-trit field −40 to +40, a 6-trit field −364 to +364.

### 7.6 Extended formats [PROPOSED]

Every extended instruction begins with a header word:

| Field | EXT | SUBOP | AUX |
|---|---|---|---|
| Trits | 3 (= `TTT`) | 3 | 3 |

1. The SUBOP selects one of 27 extended operations.
2. **The SUBOP determines the instruction's length**, initially either 1 word (header
   only) or 3 words (header, Payload I, Payload II). Extended instructions need not carry
   payload.
3. Where an extended instruction names a register in AUX, it uses AUX trits 2..1 as a
   2-trit register field (§4.3). AUX trit 0 is then reserved and MUST be `0`.

3-word layout:

| Word | Contents |
|---|---|
| 0 | EXT(3) · SUBOP(3) · AUX(3) |
| 1 | Payload I (9 trits) |
| 2 | Payload II (9 trits) |

---

## 8. Instruction semantics

Unless stated otherwise, register operands named Rd, Rs, Rs1, Rs2 are in the R
namespace, and As, A-class DST and SRC are in the A namespace.

### 8.1 Overflow [RATIFIED]

1. Arithmetic is **balanced wraparound**: the result written is the unique value *r* with
   −9,841 ≤ *r* ≤ +9,841 and *r* ≡ (exact result) mod 3^9. This is exactly what
   discarding the trits above trit 8 produces.
2. Arithmetic overflow MUST NOT raise an exception in the basic instructions.
3. An implementation MAY provide **checked** arithmetic instructions that raise an
   overflow exception instead. Their encoding is [OPEN] (§13, Q7).

### 8.2 Arithmetic [PROPOSED]

| Mnemonic | Format | Operation |
|---|---|---|
| `ADD Rd, Rs1, Rs2` | R | Rd ← Rs1 + Rs2 |
| `SUB Rd, Rs1, Rs2` | R | Rd ← Rs1 − Rs2 |
| `MUL Rd, Rs1, Rs2` | R | Rd ← Rs1 × Rs2 (low 9 trits) |
| `NEG Rd, Rs` | R2 | Rd ← −Rs |
| `SH Rd, Rs1, Rs2` | R | Rd ← Rs1 × 3^Rs2 |
| `ADDI Rd, imm` | I | Rd ← Rd + imm (−40 to +40) |

- `SH` shifts by a signed trit count. A positive count shifts toward the most significant
  trit; a negative count shifts toward the least significant trit and discards the
  trits shifted out, which in balanced ternary rounds to the nearest integer. A count of
  magnitude 9 or more yields 0.
- All results wrap as in §8.1.

### 8.3 Logic (Kleene) [PROPOSED]

Logic instructions operate trit by trit, reading −1/0/+1 as false/unknown/true.

| Mnemonic | Format | Operation per trit |
|---|---|---|
| `MIN Rd, Rs1, Rs2` | R | min(a, b): Kleene AND |
| `MAX Rd, Rs1, Rs2` | R | max(a, b): Kleene OR |

Kleene NOT is trit-wise inversion, which is the same trit operation as arithmetic `NEG`.
Whether it receives its own mnemonic is [OPEN] (§13, Q12).

### 8.4 Comparison [RATIFIED]

`CMP Rd, Rs1, Rs2` writes to Rd:

| Condition | Rd |
|---|---|
| Rs1 < Rs2 | −1 |
| Rs1 = Rs2 | 0 |
| Rs1 > Rs2 | +1 |

The comparison MUST be made on the mathematical values of Rs1 and Rs2. It MUST NOT be
derived from the sign of a wrapped difference. Format R [PROPOSED].

### 8.5 Constants [PROPOSED]

| Mnemonic | Encoding | Destination | Range |
|---|---|---|---|
| `LDI Rd, imm` | primary, format I | R | −40 to +40 |
| `LDI.W Rd, imm` | EXT, 3 words | R | −9,841 to +9,841 |
| `LDI.A Ad, imm` | EXT, 3 words | A | −193,710,244 to +193,710,244 |

- `LDI.W`: AUX holds Rd. Payload I holds the value. Payload II is reserved and MUST be
  zero.
- `LDI.A`: AUX holds Ad. Payload I holds the low word and Payload II the high word:
  Ad ← PayloadII × 3^9 + PayloadI. Ad MUST NOT be PC (§4.3).

Example:

```
LDI   R0, 33
LDI.W R1, 3333
LDI.A A0, 33333333
```

### 8.6 Register transfers [PROPOSED]

#### 8.6.1 MOV

`MOV Rd, Rs` (format R2): Rd ← Rs. MOV is a primary opcode.

#### 8.6.2 XFER

`XFER` (format X) moves values between the R namespace and the A namespace. MODE is a
balanced 2-trit value:

| MODE | Assembly mnemonic | DST | SRC | Operation |
|---|---|---|---|---|
| −4 | `GET.LO Rd, As` | R | A | Rd ← As[8:0] |
| −3 | `GET.HI Rd, As` | R | A | Rd ← As[17:9] |
| −2 | `SET.LO Ad, Rs` | A | R | Ad[8:0] ← Rs, Ad[17:9] unchanged |
| −1 | `SET.HI Ad, Rs` | A | R | Ad[17:9] ← Rs, Ad[8:0] unchanged |
| 0 | `MOV.A Ad, As` | A | A | Ad ← As |
| +1 to +4 | reserved | | | illegal-instruction exception |

For any 18-trit value A, with HI = A[17:9] and LO = A[8:0] each read as a balanced word:

```
A = HI × 3^9 + LO
```

A DST of PC MUST raise an illegal-instruction exception (§4.3).

### 8.7 Control flow

#### 8.7.1 BR3 [PROPOSED]

`BR3` is a 3-word extended instruction.

| Word | Contents |
|---|---|
| 0 | EXT(3) · SUBOP = BR3(3) · Rs(2) · `0`(1) |
| 1 | Δ− (9 trits) |
| 2 | Δ+ (9 trits) |

Rs may be any general-purpose register; BR3 reads the **sign** of its value. Δ− and Δ+
are balanced word counts, each of which MAY be positive or negative regardless of the
branch it belongs to. With PC the address of the BR3 header (all addresses in trytes):

```
PC_next = PC + 9 + 3·Δ−   if Rs < 0
PC_next = PC + 9          if Rs = 0   (fall through)
PC_next = PC + 9 + 3·Δ+   if Rs > 0
```

PC + 9 is the address of the instruction following the 9-tryte BR3. Each offset reaches
±9,841 words, that is ±29,523 trytes, from that address.

Assembly form and idiom:

```
CMP R0, R1, R2
BR3 R0, lesser, greater
; execution continues here when R1 = R2
```

#### 8.7.2 Jumps and calls [PROPOSED]

| Mnemonic | Format | Operation |
|---|---|---|
| `J offset` | J | PC ← PC + 3 + 3·offset (offset in words, ±364) |
| `CALL offset` | J | LR ← PC + 3; PC ← PC + 3 + 3·offset |
| `JMPA As` | A | PC ← As |
| `CALLA As` | A | LR ← PC + 3; PC ← As (As read before LR is written) |

The return idiom is `JMPA LR`, for which assemblers SHOULD accept the alias `RET`.

### 8.8 Memory access [PROPOSED]

Format M. Effective address EA = As + offset × unit.

| Mnemonic | Operation | Size |
|---|---|---|
| `LD Rd, offset(As)` | Rd ← word at EA | word |
| `ST Rs, offset(As)` | word at EA ← Rs | word |
| `LDT Rd, offset(As)` | Rd ← tryte at EA, widened per §2.2 | tryte |
| `STT Rs, offset(As)` | tryte at EA ← Rs[2:0] | tryte |

- The offset unit (tryte or word, possibly per operation) is [OPEN] (§13, Q2).
- `LDT` needs no sign extension: filling with zeros preserves the value.
- `STT` stores the low tryte, which is balanced wraparound to the tryte range.

### 8.9 System [PROPOSED]

| Mnemonic | Format | Operation |
|---|---|---|
| `NOP` | opcode `000` | no operation |
| `SYS code` | S | raise a system-call exception carrying `code` (±364) |
| `ERET` | S, code = 0 | return from exception; supervisor only |

The state that `ERET` restores, and where it is kept, is [OPEN] (§13, Q8).

---

## 9. Primary opcode map [PROPOSED]

22 operations, NOP and EXT take 24 of the 27 primary opcodes; the remaining three are
reserved. The grouping places control, memory and transfer on the negative side and
computation on the positive side. The whole table is a proposal.

| Value | Trits | Mnemonic | Format |
|---|---|---|---|
| −13 | `TTT` | **EXT** [RATIFIED] | ext |
| −12 | `TT0` | SYS | S |
| −11 | `TT1` | ERET | S |
| −10 | `T0T` | JMPA | A |
| −9 | `T00` | CALLA | A |
| −8 | `T01` | J | J |
| −7 | `T1T` | CALL | J |
| −6 | `T10` | LD | M |
| −5 | `T11` | ST | M |
| −4 | `0TT` | LDT | M |
| −3 | `0T0` | STT | M |
| −2 | `0T1` | XFER | X |
| −1 | `00T` | MOV | R2 |
| 0 | `000` | **NOP** | — |
| +1 | `001` | LDI | I |
| +2 | `01T` | ADDI | I |
| +3 | `010` | ADD | R |
| +4 | `011` | SUB | R |
| +5 | `1TT` | MUL | R |
| +6 | `1T0` | NEG | R2 |
| +7 | `1T1` | SH | R |
| +8 | `10T` | MIN | R |
| +9 | `100` | MAX | R |
| +10 | `101` | CMP | R |
| +11 | `11T` | reserved | — |
| +12 | `110` | reserved | — |
| +13 | `111` | reserved | — |

Executing a reserved primary opcode MUST raise an illegal-instruction exception.

---

## 10. EXT subopcode map [PROPOSED]

| SUBOP | Trits | Mnemonic | Length |
|---|---|---|---|
| −13 | `TTT` | reserved for a second level of extension | — |
| 0 | `000` | reserved | — |
| +1 | `001` | BR3 | 3 words |
| +2 | `01T` | LDI.W | 3 words |
| +3 | `010` | LDI.A | 3 words |
| all others | | reserved | — |

Executing a reserved SUBOP MUST raise an illegal-instruction exception. Because length is
set by SUBOP, a reserved SUBOP's length is undefined; implementations MUST raise the
exception without consuming payload words.

---

## 11. Exceptions and interrupts

### 11.1 Ratified [RATIFIED]

Exception vectors reside in the negative (kernel) address region. Entry into an
exception handler is controlled and places the processor in supervisor mode.

### 11.2 Exception causes [PROPOSED]

This draft refers to the following causes:

| Cause | Raised by |
|---|---|
| Illegal instruction | reserved opcode or SUBOP, reserved MODE, reserved A identifier, write to PC |
| Privilege violation | user-mode access to the kernel region |
| Null access | any access to the null word |
| Reserved privilege | instruction fetch with privilege trit 0 |
| Out of range | word access beyond ±193,710,244 (forward layout) |
| Misalignment | unaligned access, if alignment is mandatory |
| Overflow | checked arithmetic, if provided |
| System call | `SYS` |

On entry, the processor MUST set the privilege trit to −1 and MUST transfer control to
the vector for the cause. Vector addresses, the saved state, interrupt sources and
priorities are [OPEN] (§13, Q8, Q9).

---

## 12. Instructions summary

| Domain | Instructions |
|---|---|
| Arithmetic | ADD, SUB, MUL, NEG, SH, ADDI |
| Logic | MIN, MAX |
| Comparison | CMP |
| Constants | LDI, LDI.W, LDI.A |
| Transfers | MOV, XFER (GET.LO, GET.HI, SET.LO, SET.HI, MOV.A) |
| Memory | LD, ST, LDT, STT |
| Control | BR3, J, CALL, JMPA, CALLA (RET alias) |
| System | NOP, SYS, ERET |

---

## 13. Open questions [OPEN]

**Q1. Word layout.** Does the word at aligned address *a* cover *a*..*a*+2 (forward) or
*a*−1..*a*+1 (centered)? Centered tiles the space with exactly 3^17 words, leaves no
residual trytes, makes the null word −1..+1, and gives kernel and user 193,710,243
trytes each. Forward keeps the familiar "address of the first tryte" convention but
leaves residual trytes and an asymmetric split (see §14, C1).

**Q2. M-format offset unit.** Is the 2-trit offset (±4) in trytes or words, and is it the
same for every memory operation? Words give LD/ST a reach of ±12 trytes; trytes give
LDT/STT tryte-exact addressing.

**Q3. Mandatory alignment.** MUST word accesses and instruction fetches be aligned? If
so, the check is a single trit (`addr[0] == 0`) and aligned word accesses can never cross
a region boundary.

**Q4. Privilege mode 0.** What, if anything, will mode 0 become (debug monitor, hypervisor,
something else), and how is it entered?

**Q5. EXT format.** Is the header EXT · SUBOP · AUX ratified? Are lengths other than 1 and
3 words allowed (for example, 2 words for LDI.W)?

**Q6. Subopcode allocation.** Final assignment of the 27 SUBOPs, including the one
reserved for a second level of extension.

**Q7. Carry and overflow reporting.** Is there any architectural carry or overflow
indication for the wrapping instructions (a flag, a high-part instruction such as a
MULH, an add-with-carry)? How are checked instructions encoded (see §14, C2)?

**Q8. Exception state.** Where are the return address and previous privilege saved on
exception entry, and where does the privilege trit itself live architecturally (see §14,
C3)? Is there one SP or one per privilege mode? Vector addresses and the reset vector
address.

**Q9. Interrupts and I/O.** Interrupt sources, masking, priority; whether I/O is
memory-mapped and where.

**Q10. Character representation.** How text is encoded (per tryte, per word, a ternary
code page, or a mapping from Unicode).

**Q11. Primary opcode assignments.** The map in §9 is a proposal.

**Q12. Kleene NOT.** NOT and NEG are the same trit operation. Should NOT be an assembler
alias of NEG, or receive a distinct encoding to honour the semantic separation of §2.3?

**Q13. Value of PC as a source.** When PC is read by `XFER`, `MOV.A`, or as the base `As`
of a memory access, is the value the address of the current instruction or of the next?

**Q14. Address arithmetic overflow.** When As + offset, or a branch target, falls outside
±193,710,244, does it wrap (which would carry the most positive user addresses into the
kernel region) or raise an exception?

**Q15. Reset values.** Values of R0..R8, A0..A2, SP and LR after reset (unspecified,
zero, or defined).

---

## 14. Confessions: inconsistencies found in the proposals

These were found while drafting. They are recorded, not silently fixed.

**C1. Address-space symmetry.** Round one claimed 193,710,244 addresses on each side of
null. Reserving the whole null word under the forward layout leaves the kernel at
193,710,244 trytes and the user region at 193,710,242. The centered layout (Q1) restores
symmetry at 193,710,243 each.

**C2. One-word EXT has only 3 operand trits.** A 1-word extended instruction has only
AUX (3 trits) for operands: one register field and one spare trit. The proposed
optional checked arithmetic (three registers) cannot be a 1-word EXT, and as a 3-word
EXT it would carry two unused payload words. Checked instructions currently have no
encoding.

**C3. The privilege trit has no register.** The special registers are PC, SP and LR. The
privilege trit, and any saved PC and saved privilege needed for exception return, are not
in the register file.

**C4. LDI.W wastes a word.** With lengths limited to 1 or 3 words, LDI.W carries a
Payload II that MUST be zero.

**C5. LDI.A and PC.** LDI.A targets the A namespace, which contains PC. Under the rule
that only control flow writes PC, `LDI.A PC, x` must be illegal. This draft states that
(§8.5); the council should confirm it.

**C6. "Unused field = 0" is not "no register".** With the +4 bias, a register field
encoded `00` selects R4 or LR. The unused fields in formats R2 and A and the spare trit in
BR3's header are therefore defined here as "encoded `00`/`0` and ignored", not as
"register zero".

---

## Appendix A. Ratification checklist

| Item | Status |
|---|---|
| Balanced arithmetic | RATIFIED |
| 9-trit word, 3-trit tryte | RATIFIED |
| 18-trit signed balanced addressing | RATIFIED |
| Register file sizes (9 R, 3 A, PC/SP/LR) | RATIFIED |
| Instruction lengths 9 or 27 trits | RATIFIED |
| Separation of arithmetic, logic and comparison | RATIFIED |
| CMP with ternary result | RATIFIED |
| EXT prefix, encoded `TTT` | RATIFIED |
| Tryte granularity, little-endian | RATIFIED |
| Ternary privilege | RATIFIED |
| Wraparound overflow, optional checked instructions | RATIFIED |
| Von Neumann | RATIFIED |
| Exception vectors in negative space | RATIFIED |
| Trust as the language name | RATIFIED |
| Privilege values (−1 / 0 reserved / +1) and explicit reset | PROPOSED |
| NOP = `000` | PROPOSED |
| LDI primary; LDI.W, LDI.A in EXT | PROPOSED |
| MOV as primary opcode | PROPOSED |
| XFER and its MODE table | PROPOSED |
| EXT length set by SUBOP | PROPOSED |
| BR3 as 3-word EXT, offsets in words from PC + 9 | PROPOSED |
| Kernel negative, null word, user positive | PROPOSED |
| Register IDs = value + 4, A namespace | PROPOSED |
| Revised M format (2-trit As, 2-trit offset) | PROPOSED |
| Field placement, formats J/A/S, opcode and SUBOP maps | PROPOSED (drafting) |
| Word layout, offset unit, alignment, mode 0, EXT details, carry, characters, interrupts and I/O | OPEN |

---

*In radix three we Trust.*
