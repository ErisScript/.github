# Contributing to ErisScript

Thanks for your interest. This page is the organization-wide starting point;
each repository may add its own notes in its README or AGENTS.md.

## Getting set up (about 5 minutes)

1. Install ErisScript from the latest release of
   [ErisScript/erisscript](https://github.com/ErisScript/erisscript/releases)
   (All-in-One packages need no C compiler or LLVM setup).
2. Verify: `eris --version`
3. Clone the repository you want to work on, then build and test it with the
   commands in that repository's README.

## Opening an issue

Use the issue templates. A minimal reproduction is required for bug reports.
Issues labelled `good first issue` are a good entry point.

## Opening a pull request

- Branch naming: `feat-<slug>` / `fix-<slug>` / `docs-<slug>` /
  `enhance-<slug>` / `chore-<slug>`
- For ErisScript/erisscript, the integration branch is `dev`: cut your branch
  from `dev` and open the PR against `dev`. `main` is production.
- One logical change per PR. Link the issue it resolves.
- Make sure the repository's test suite passes, and say what you ran in the
  PR description.
- For user-visible changes in erisscript, update CHANGELOG.md in the same PR.

## Language-changing proposals

Changes to the language itself (syntax, type system, semantics) go through
the RFC process described in [`rfcs/README.md`](rfcs/README.md) before
implementation.
