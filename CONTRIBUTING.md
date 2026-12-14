# Contributing to RISC-III

## The rite of the council

> **Status: [PROPOSED].** This document describes how the project is meant to work. It is not binding until ratified, and it may change in the same way as the specification.

RISC-III is designed in the open, one small change at a time. This document explains how a change moves from an idea to the canon.

---

## 1. The liturgy

The project keeps its own vocabulary. The words are playful, but each one maps to an ordinary practice.

| Term | Ordinary meaning |
|---|---|
| **Original Sin** | The binary legacy RISC-III sets out to leave behind. |
| **Sin** | A bug: in the specification, an implementation or the documentation. |
| **Absolution** | The fix for a Sin. |
| **Confession** | A pull request. Every change enters through one. |
| **Schism** | A fork. Welcome, and licensed to exist (see §6). |
| **The council** | Everyone who takes part in reviewing a Confession. |

Code review is part of the Confession: questions and objections are asked in the open, on the pull request.

## 2. The specification is sovereign

The specification documents (`ISA.md`, and later `ABI.md`) define the architecture. Emulators, assemblers, compilers and hardware conform to them; none of them defines it.

- Where an implementation and the specification disagree, the implementation is wrong, and the fix is an Absolution to the implementation.
- If the specification itself is wrong or unclear, that is a Sin in the specification, and its Absolution is a Confession to the specification.
- An implementation MUST NOT introduce behaviour the specification does not describe. Propose the behaviour first.

## 3. Ratification markers

Every rule in the specification carries one of three markers, defined in `ISA.md` §0.3:

| Marker | Meaning |
|---|---|
| **[RATIFIED]** | Accepted by the council. Normative. |
| **[PROPOSED]** | Put forward in the current round, written so it can be ratified as is, but **not binding** until ratified. |
| **[OPEN]** | Undecided. Implementations MUST NOT depend on any particular answer. |

How markers change:

1. New rules enter as **[PROPOSED]** or **[OPEN]**, never directly as [RATIFIED].
2. A rule moves to **[RATIFIED]** only by decision of the project's maintainer, Wiliam Scherer ([@wiliamScherer](https://github.com/wiliamScherer)). Discussion informs the decision; it does not replace it.
3. Changing or removing a [RATIFIED] rule needs a Confession that says so in its title and explains why.

## 4. How to make a Confession

1. **Keep it small.** One idea per Confession: one rule, one Absolution, one document section.
2. **Branch.** Work on a branch named `confession/NNN-short-name`, where `NNN` is the next Confession number. Nothing is pushed straight to `main`.
3. **Title.** Name the pull request `Confession NNN: short description`.
4. **Body.** Say what the Confession adds or changes, which markers it touches, and what it leaves open.
5. **Mark it.** New normative text carries [PROPOSED] or [OPEN]. Use the requirement words MUST, SHOULD and MAY as described in `ISA.md` §0.2.
6. **Wait for the council.** A Confession stays open for review before it is merged. Merging a Confession does not ratify the rules in it; only the step in §3 does that.

## 5. Reporting a Sin

Open an issue that names the document and section, or the implementation and version, and says what is wrong and what you expected. A Sin report does not need a fix attached.

## 6. License

RISC-III is released under the [MIT License](LICENSE). By opening a Confession, you agree that your contribution is released under the same license.

Schisms are covered by the same license: you are free to fork, change and publish your own version, as long as the copyright notice stays with it.

---

*In radix three we Trust.*
