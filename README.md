# .github

Default community health files for every repository owned by
[@garymike](https://github.com/garymike).

GitHub shows a file from this repository on any of those repositories that has no
file of the same kind in its own root, `.github/` or `docs/` folder. A repository's
own file always wins. This repository has to stay public for the defaults to apply.

## What is here

| File | Purpose |
|---|---|
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability in any repository that has no policy of its own |

## Repositories that keep their own policy

A repository keeps its own `SECURITY.md` when it says something this one cannot:
supported versions, a threat model, or a different way to report.

## Checks

The reusable workflows in
[`security-workflows`](https://github.com/garymike/security-workflows) check that every
repository has a security policy. They accept either the repository's own file or the
default from here.
