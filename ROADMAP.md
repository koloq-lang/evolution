# Koloq roadmap

Where Koloq is going, in order. There are no dates: each step ships when it is ready.
What is not on this page is not planned yet -- propose it (see [`process.md`](process.md)).

## Now: toward Koloq 1.0

The language, the virtual machine and the toolchain are complete, and their formats are
frozen. Public release candidates come next, for everyone to try on all supported
platforms; what they reveal is fixed before 1.0.

What 1.0 brings:

- **The language**: general-purpose, statically typed and object-oriented, with
  generics, interfaces, sum types and pattern matching, and lambdas; actors and typed
  messages built in, for concurrency without shared mutable state.
- **A portable virtual machine** written in C99, and a frozen bytecode format: a compiled
  program runs unchanged on every supported platform.
- **One command, `koloq`**: create, build, run, test, document, and publish packages;
  a REPL, a debugger, a profiler, a language server, and an MCP server for AI assistants.
- **A standard library** for real programs: collections, text, files, networking and
  HTTP, JSON, cryptography, databases, time zones, and a foreign function interface to
  call C libraries.
- **Packages**: a package format, signed releases, and the official package index.
- **Editors**: the VS Code extension, and a language server for any editor that speaks LSP.
- **Platforms**: Linux (x86_64, arm64, and Alpine with musl), macOS (Apple silicon and
  Intel), Windows (x86_64, arm64); installed in one line, or through Homebrew, Scoop and apt;
  a container image of the runtime (amd64, arm64).

## Next: Koloq 1.0

The first stable release. From 1.0 on, programs, packages and compiled files written for
1.0 keep working with every 1.x release.

## Then: Koloq Actor Mesh (coming)

**Koloq Actor Mesh (KAM)** takes Koloq's actors from one process to many machines: the
same syntax as local actors, with failures made explicit (a remote call can fail, time out,
or arrive twice). Its specification is written and will be published with Koloq 1.0; its
runtime is built on top of Koloq 1.0, as a separate component. What it is designed to offer:

- **a fleet of actors over several machines**, placed, supervised and moved by the mesh,
  with or without Kubernetes;
- **virtual and durable actors**: activated on demand, their state kept by the runtime,
  resumed after a crash;
- **live migration** of an actor from one machine to another;
- **message evolution** checked at compile time and tolerated at run time, so that two
  versions of a service can talk;
- **confinement** at three levels of trust, inside the VM and by the operating system;
- **one bus across machines**, reachable from other languages and from AI assistants
  (JSON-RPC and MCP);
- **deployment and operations tools**: `kamdeploy`, `kamctl`, observability.

Actor Mesh is not available yet; this page will say when it is.

## Also after 1.0

Smaller items, in no particular order, that are planned but not scheduled:

- test coverage (`koloq test --coverage`), in the debugging VM, at no cost to the release VM;
- the Jupyter kernel, released separately: it already runs notebooks (macOS and Linux);
- language features deferred from 1.0, each through a proposal.

## The ecosystem

The language is only part of the road: most of what Koloq needs next is libraries --
web frameworks, numerical computing, machine learning, games, bindings to existing C
libraries. They don't wait for any release: see
[Libraries we'd love](https://koloq.org/ecosystem) and
[publish your first library](https://koloq.org/contribute).
