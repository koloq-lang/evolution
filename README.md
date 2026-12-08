# Koloq Evolution

This repository is where changes to Koloq itself are proposed, discussed and decided:
the language, its virtual machine and bytecode, the standard library's public interface,
and the formats and commands of the toolchain.

- [`process.md`](process.md) -- how a proposal goes from an idea to a decision.
- [`0000-template.md`](0000-template.md) -- the template every proposal starts from.
- [`proposals/`](proposals/) -- the proposals, one file each, with their status.
- [`ROADMAP.md`](ROADMAP.md) -- where Koloq is going: 1.0, then Koloq Actor Mesh.

## Before you write a proposal

**Most contributions don't need one.** A new library, a binding to a C library, a tool
built on Koloq: publish it as a package in the official index -- the
[contributor guide](https://koloq.org/contribute) takes you there step by step, and
[Libraries we'd love](https://koloq.org/ecosystem) lists what the ecosystem is missing.
A bug fix, a test, a documentation fix or a small improvement goes straight to a pull
request on [`koloq-lang/koloq`](https://github.com/koloq-lang/koloq) (see its
`CONTRIBUTING.md`).

**Write a proposal** when the change would be hard to undo once released:

- the syntax or the semantics of the language;
- the bytecode format or the behaviour of the virtual machine;
- a new module of the standard library, or a change to the public interface of an existing one;
- the manifest, the package format, the index's rules, or the command-line interface of `koloq`.

Not sure? Ask in the [Ideas](https://github.com/koloq-lang/koloq/discussions/categories/ideas)
category of Discussions first.

## Where to talk

[GitHub Discussions](https://github.com/koloq-lang/koloq/discussions) is Koloq's place for
discussion: ideas start there, and each proposal under review has its own thread there.
Pull requests on this repository are for the text of the proposals.

## License

The proposals, like Koloq itself and its documentation, are published under
`MIT OR Apache-2.0`.
