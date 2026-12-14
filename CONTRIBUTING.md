# Contributing

Thanks for your interest in contributing. This guide applies to every repository under [github.com/dipankar](https://github.com/dipankar) that doesn't have its own CONTRIBUTING.md. Where a repository has its own, that file takes precedence.

Most of these projects are command-line tools built for AI agents and scripts: apollo-io-cli, datalab-cli, gdelt-cli, gsheet-cli, hubspot-cli, imagine-cli, intelliflo-cli, wikicfp-cli, xplan-cli, zkb and zzz-cli. They're mostly written in Rust (wikicfp-cli is Python).

## Find something to work on

All open work is on the public roadmap board: **https://github.com/users/dipankar/projects/4**

The board shows each issue's status, priority (P0 to P2) and size:

- **S**: under about two hours
- **M**: about a day
- **L**: several days

These labels mark issues that are ready for outside contributors:

| Label | Meaning |
| --- | --- |
| `good first issue` | Small and well defined. A good first contribution. |
| `help wanted` | The maintainer would welcome a contribution. |
| `agent-ready` | Scoped with file pointers and acceptance criteria, so it suits a coding agent (or a person who likes a precise brief). |

Other labels you'll see:

- `bug`, `enhancement`, `chore`, `ci`: the kind of change.
- `needs-live-verification`: the code was tested against mocked HTTP, and someone needs to check it against the real service. This needs an account with that service. If you have one, help is welcome. Never post API keys or customer data in an issue.
- `release`: publishing work that needs the maintainer's credentials.

## Claim an issue

Comment on the issue to say you're working on it, so two people don't do the same work. If you stop, say so in a comment so someone else can pick it up. For anything larger than the issue describes, or if you want to change the approach, ask in the issue first.

## Pull request flow

1. Fork the repository and create a branch from `main` (for example `fix/no-cache-flag`).
2. Make the change. Keep it focused on one issue.
3. Run the repository's checks locally (see below).
4. Open a pull request against `main`. Reference the issue (`Fixes #12`), describe what changed and how you tested it.
5. The maintainer reviews it. Expect questions and suggestions. That's normal, not a rejection.

Small pull requests get reviewed faster than large ones.

## Tests and checks

Each repository's AGENTS.md lists its exact commands. They come from the repository's CI workflow and manifests. For the Rust CLIs this usually means:

```sh
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test
```

For wikicfp-cli (Python), see its own CONTRIBUTING.md and Makefile.

Tests must not call real third-party APIs. Use mocked HTTP instead; most repositories already have a setup for this in their tests.

## The shared CLI contract

The CLIs share a contract so that scripts and coding agents can drive any of them the same way:

- results are JSON on stdout
- errors are JSON on stderr: `{"error": {"code": "...", "message": "...", "hint": "..."}}`
- exit codes: `0` ok, `1` general, `2` usage, `3` auth, `4` not found, `5` rate limited, `6` network
- retries with backoff for transient failures
- `--dry-run` for anything that writes

Some CLIs still differ from this. Don't "fix" a difference in passing, because it's a breaking change. It's being decided in the [contract RFC](https://github.com/dipankar/.github/discussions/3).

## Using coding agents

Agent-assisted pull requests are welcome, as long as you've read the change, understand it, and stand behind it. Each repository has an AGENTS.md with build and test commands, the layout and the conventions. Issues labelled `agent-ready` are scoped for this.

## Mentorship

If you'd like mentoring while you contribute, see the [Open Source Mentorship Programme](https://github.com/dipankar/.github/discussions/2) and introduce yourself in [this thread](https://github.com/dipankar/.github/discussions/1).

## Questions and ideas

- Questions: the repository's Discussions Q&A, or [Q&A here](https://github.com/dipankar/.github/discussions/categories/q-a) for anything that spans several projects.
- Design proposals: Discussions, in the Ideas category.
- Bugs: an issue in the relevant repository, with the command you ran, the output, and the version (`<tool> --version`).

## Security

Please do **not** report security vulnerabilities in public issues or discussions. Use private vulnerability reporting instead: open the repository's **Security** tab and choose **Report a vulnerability**. Only the maintainers can see the report, and we will work with you on a fix and a coordinated disclosure.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence

By contributing, you agree that your contributions are licensed under the licence of the repository you contribute to.
