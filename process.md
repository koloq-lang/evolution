# How a proposal is made and decided

A Koloq Evolution Proposal (**KEP**) is a file of [`proposals/`](proposals/), written from
[`0000-template.md`](0000-template.md). It goes through four stages.

```
Idea ──▶ Draft ──▶ Review ──▶ Decision: Accepted · Rejected · Deferred
(Discussions)  (pull request)  (Discussions thread)     │
                                                     Accepted ──▶ Implemented (in version X)
```

## 1. Idea

Start a thread in the
[Ideas](https://github.com/koloq-lang/koloq/discussions/categories/ideas) category of
Discussions: the problem, a real program that runs into it, and a first idea of the
change. It costs a few lines, and it tells you early whether the change is welcome,
already planned (see the [roadmap](ROADMAP.md)), or better done as a package.

An idea that gets support moves on to a draft. Nobody owns an idea: anyone may write the
draft, naming the thread it came from.

## 2. Draft

Copy `0000-template.md` to `proposals/0000-short-name.md`, fill it in, and open a pull
request on this repository. Keep the number `0000`: the number is given when the review
starts.

A draft is complete when it shows the change on real code, says what it costs (to the
language, the VM, the tools, existing programs), and lists the alternatives considered,
"do nothing" included. The pull request is where the text is improved: wording, examples,
missing cases.

## 3. Review

When the draft is complete, a maintainer:

1. gives it the next number (`proposals/NNNN-short-name.md`, `KEP-NNNN`) and sets its
   status to **Review**;
2. opens its thread in the
   [Proposals](https://github.com/koloq-lang/koloq/discussions/categories/proposals)
   category of Discussions, links it from the proposal, and announces the end of the
   review: **at least two weeks** away.

The discussion of the substance happens in that thread; the pull request stays for the
text. The author may revise the proposal during the review; a revision that changes its
substance may extend it.

## 4. Decision

At the end of the review, the **project lead** decides, and writes the decision and its
reasons in the thread and at the top of the proposal. The pull request is then merged,
whatever the decision: a rejected proposal stays on record, with why.

For now the project lead decides alone. When Koloq has more maintainers, a committee
may take over the decision; that change will itself be made by a proposal.

| status | meaning |
|---|---|
| **Accepted** | the change will be made; the proposal says in which version when that is known |
| **Accepted with revisions** | accepted, provided the changes stated in the decision are made to the text |
| **Rejected** | the change will not be made, for the reasons given; a new proposal on the same subject must answer them |
| **Deferred** | a good idea, at the wrong time (it waits for another change, or for after a release); it may come back to review later |
| **Returned for revision** | the review found a problem the author can fix; the proposal goes back to Draft |
| **Withdrawn** | the author stopped it |
| **Implemented** | the change is released; the proposal names the version |

An accepted proposal is implemented by pull requests on the repository concerned, which
cite `KEP-NNNN`. If the implementation shows that the proposal must change, the change
comes back here as an amendment, reviewed the same way.

## Before 1.0

Until Koloq 1.0 is released, the bytecode format and the language are frozen except for
fixes: a proposal may be accepted before 1.0 and implemented after it. The
[roadmap](ROADMAP.md) says what is already planned.
