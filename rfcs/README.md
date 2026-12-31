# RFC Process

An RFC (Request for Comments) is required for changes that affect other
people's code or the language's future:

- Language syntax, type system, or semantics changes
- Breaking changes to the standard library or public APIs
- New standard library modules
- Changes to the package format (`eris.toml`) or the registry protocol

Small bug fixes, documentation, and internal refactors do not need an RFC —
an issue is enough.

## How it works

1. **Draft** — Copy `0000-template.md` to `rfcs/NNNN-short-title.md` (NNNN is
   the number of the tracking issue for the proposal) in a working branch of
   this repository and open a pull request.
2. **Discussion** — The proposal is discussed in the PR. The draft is edited
   in place as the design settles. Anyone may comment; real-world use cases
   and counterexamples are the most valuable input.
3. **Final comment period** — When discussion converges, a maintainer
   announces a one-week final comment period in the PR.
4. **Decision** — The proposal is accepted (PR merged; implementation is
   tracked in the linked issue) or rejected (PR closed with the reasoning
   recorded in the PR). Rejection is about the proposal as written, not the
   problem: a revised proposal may be submitted again.

## Rules of thumb

- An accepted RFC is a design commitment: implementation follows the RFC, or
  the RFC is amended first.
- Guard against specification/implementation drift: if implementation
  diverges from an accepted RFC, one of them is wrong and an issue should be
  opened to reconcile them.
