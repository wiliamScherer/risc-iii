# RISC-III Glossary

## The words of the canon

> **Status: [PROPOSED].** This glossary records how the project uses its words. It
> defines no architectural rule of its own. Each technical entry cites the section of
> `ISA.md` it comes from, and that section's marker governs the rule behind the word.
> Where this glossary and `ISA.md` disagree, the glossary is a Sin and `ISA.md` wins.
> When a term changes meaning in `ISA.md`, this glossary MUST be updated in the same
> Confession or the next one.

Notation follows `ISA.md` §1: trit values are written `T` (−1), `0` and `1` (+1), most
significant trit first.

---

## 1. Ternary foundations

| Term | Meaning | Source |
|---|---|---|
| **Balanced ternary** | Positional base-3 notation whose digits are −1, 0 and +1. Every trit string denotes exactly one integer; there is no separate unsigned reading. | ISA §2.1 |
| **Trit** | One balanced-ternary digit: −1, 0 or +1. The architecture's smallest unit. | ISA §1, §2.1 |
| **Tryte** | 3 trits. 27 values, −13 to +13. The unit of memory addressing. | ISA §2.1, §5.1 |
| **Word** | 9 trits, or 3 trytes. 19,683 values, −9,841 to +9,841. The width of a general-purpose register and of a one-word instruction. | ISA §2.1 |
| **Address** | 18 trits, or 2 words. −193,710,244 to +193,710,244. The width of address and special registers. | ISA §2.1 |
| **Most / least significant trit** | The leftmost / rightmost trit of a written string. Trits are numbered from 0 (least significant). | ISA §1 |
| **Sign** | The sign of a value is the sign of its most significant non-zero trit. | ISA §2.1 |
| **Widening** | Filling new high-order trits with `0`. Preserves the value for every sign, so balanced ternary needs no sign extension. | ISA §2.2 |
| **Narrowing** | Discarding high-order trits. Produces balanced wraparound. | ISA §2.2, §8.1 |
| **Balanced wraparound** | Reducing an exact result to the unique value in range that is congruent to it mod 3^9 (for a word). What the basic arithmetic instructions do on overflow. | ISA §8.1 |
| **Checked arithmetic** | Optional instructions that raise an overflow exception instead of wrapping. Encoding not yet decided. | ISA §8.1, Q7 |

## 2. The three meanings of three states

The same trit carries different meanings in different domains. An instruction's
definition says which one applies (ISA §2.3).

| Term | Meaning | Source |
|---|---|---|
| **Arithmetic domain** | −1, 0, +1 read as minus one, zero, plus one. | ISA §2.3 |
| **Logic domain (Kleene)** | −1, 0, +1 read as false, unknown, true. | ISA §2.3, §8.3 |
| **Comparison domain** | −1, 0, +1 read as less than, equal, greater than. The result of `CMP`. | ISA §2.3, §8.4 |
| **Unknown** | The logical reading of 0. Not "false". | ISA §2.3 |
| **Kleene AND / OR** | Trit-wise minimum / maximum (`MIN`, `MAX`). | ISA §8.3 |
| **Kleene NOT** | Trit-wise inversion. The same trit operation as arithmetic negation; whether it gets its own mnemonic is open. | ISA §8.3, Q12 |

## 3. Architecture

| Term | Meaning | Source |
|---|---|---|
| **R namespace** | The general-purpose registers R0 to R8. | ISA §4.1, §4.3 |
| **A namespace** | Address and special registers in one identifier space: A0, A1, A2, SP, LR, PC, then three reserved identifiers. | ISA §4.2, §4.3 |
| **Register identifier** | A 2-trit field with balanced value *v* selects identifier *v* + 4. The field `00` is R4 or LR, never "no register". | ISA §4.3 |
| **PC / SP / LR** | Program counter, stack pointer, link register. | ISA §4.1 |
| **Aligned** | An address whose trit 0 is zero, that is, a multiple of 3. Whether alignment is mandatory is open. | ISA §5.3, Q3 |
| **Forward / centered layout** | The two candidate answers to which trytes a word at address *a* covers: *a*..*a*+2, or *a*−1..*a*+1. | ISA §5.2, Q1 |
| **Residual tryte** | A tryte at the edge of the address space that belongs to no full aligned word (forward layout only). | ISA §5.4 |
| **Kernel region** | Negative addresses. Supervisor access only. | ISA §5.4 |
| **Null word** | The whole word containing address 0. No access in any mode. | ISA §5.4 |
| **User region** | Positive addresses. Supervisor and user access. | ISA §5.4 |
| **Privilege trit** | The single trit holding the current privilege. There is no privilege bit. | ISA §6.1 |
| **Supervisor / user mode** | Privilege trit −1 / +1. | ISA §6.2 |
| **Reserved mode** | Privilege trit 0. Grants no access; its future use is open. Sometimes called the *monitor* mode in council discussion. | ISA §6.2, Q4 |
| **Primary opcode** | The 3-trit opcode in trits 8..6 of an instruction's first word. 27 values. | ISA §7.2, §7.3 |
| **EXT** | Primary opcode `TTT`, the prefix of every extended instruction. | ISA §7.2, §7.6 |
| **Header word / SUBOP / AUX** | The first word of an extended instruction: EXT · SUBOP (3 trits, selects the operation and its length) · AUX (3 trits of operands). | ISA §7.6 |
| **Payload I / Payload II** | The second and third words of a 3-word extended instruction. | ISA §7.6 |
| **NOP** | Primary opcode `000`. Zero-filled memory executes as NOPs. | ISA §7.4 |
| **BR3** | The three-way branch: on the sign of a register, take Δ−, fall through, or take Δ+. | ISA §8.7.1 |
| **Fall-through** | Continuing to the next instruction; what `BR3` does on 0. | ISA §8.7.1 |
| **Specification is sovereign** | The specification defines the architecture; implementations conform to it and never define it. | ISA §0.1, CONTRIBUTING §2 |
| **Temple and material** | The distinction between the ternary programmer-visible architecture (the temple) and however an implementation stores trits internally (the material). | ISA §3 |
| **Ratification markers** | [RATIFIED], [PROPOSED] and [OPEN], the status of every rule. | ISA §0.3, CONTRIBUTING §3 |

## 4. The liturgy

The project's own vocabulary. Each word maps to an ordinary practice (CONTRIBUTING §1).

| Term | Ordinary meaning | Source |
|---|---|---|
| **Original Sin** | The binary legacy RISC-III sets out to leave behind. | CONTRIBUTING §1 |
| **Sin** | A bug, in the specification, an implementation or the documentation. | CONTRIBUTING §1, §5 |
| **Absolution** | The fix for a Sin. | CONTRIBUTING §1 |
| **Confession** | A pull request, including its code review. Every change enters through one. | CONTRIBUTING §1, §4 |
| **Schism** | A fork. Welcome, and licensed to exist. | CONTRIBUTING §1, §6 |
| **The council** | Everyone who takes part in reviewing a Confession. | CONTRIBUTING §1 |
| **The canon** | The body of specification documents: `ISA.md`, and later `ABI.md` and `MANIFESTO.md`. | README, ISA §0 |
| **Heresy** | In the specification: a bit pattern that names no trit, such as `11` in a two-bit-per-trit encoding. It MUST NOT become architecturally visible. | ISA §3.1 |
| **Trust** | The programming language designed for RISC-III. | README, ISA Appendix A |
| **TrinityOS** | The operating system for RISC-III. | README |
| **Genesis** | The first generation of the project: the Genesis T9 draft of the ISA and the eventual Genesis FPGA core. | README, ISA title |

---

## 5. Open questions [OPEN]

**G1. A second sense of Heresy.** Council discussion has also used *heresy* for a
proposal that breaks with binary orthodoxy. Whether the term keeps only its `ISA.md`
§3.1 sense (an unrepresentable state) or also names that kind of proposal is undecided.

**G2. The commandments.** `ISA.md` §0 places the project's commandments in
`MANIFESTO.md`, which is not yet written. They are not defined here until it is.

**G3. Name of privilege mode 0.** Whether mode 0 is formally called *monitor*, or
receives a name only when its purpose is decided (ISA Q4).

**G4. Glossary authority.** Whether this glossary stays informative, or whether some
terms become normative definitions referenced by `ISA.md`.

---

*Never mistake two possibilities for all possibilities.*
