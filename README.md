# RISC-III

*Reject the binary orthodoxy. Let there be trits.*

RISC-III is an open-source computer architecture built on **balanced ternary**. Its digit is the trit, which takes the values -1, 0 and +1. Three trits make a tryte, nine trits make a word, and addresses are 18-trit balanced numbers, so negative, zero and positive addresses all carry meaning.

The project aims to grow a complete, coherent stack on top of that foundation:

- **ISA specification:** the instruction set architecture ([`ISA.md`](ISA.md), Draft 0.2).
- **Emulator:** a reference emulator written in Rust.
- **Assembler:** for RISC-III assembly.
- **Trust:** a programming language designed for the architecture.
- **TrinityOS:** an operating system for RISC-III.
- **Genesis core:** an eventual FPGA implementation.

## Principles

The specification is sovereign. Implementations obey it, and where an implementation and the specification disagree, the implementation is wrong.

RISC-III prioritizes architectural coherence and simplicity over performance and binary compatibility. It is an experiment in what a computer looks like when it is designed around three states from the start.

## Documents

The canon is being written.

- [`ISA.md`](ISA.md): the normative instruction set specification. Draft 0.2, under review by the council.
- `MANIFESTO.md`: why ternary, and the project's philosophy. Forthcoming.
- `ABI.md`: calling conventions and the application binary interface. Forthcoming.

## License

RISC-III is released under the [MIT License](LICENSE).

---

*In radix three we Trust.*
