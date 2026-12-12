# Contributing to Kiln

Kiln is an experiment, and contributions are welcome. This page says what helps
most and what will be turned down, so nobody spends a weekend on a pull request
that cannot land.

## Start here

1. The [README](README.md) says what Kiln is for and what it trades away.
2. `kiln docs` is the whole language in about 1,800 tokens. Read all of it.
3. [CLAUDE.md](CLAUDE.md) is the contributor guide: the layout, the gate a
   change must pass, the order a language change lands in, and the design
   decisions that look like mistakes and why they are not. It is written for
   agents and people alike, and Claude Code loads it on its own.

## What helps most

- **A program that checks clean and is still wrong.** A link that 404s, a
  button that always denies, a total that adds the wrong column. That is the
  class of bug the checker exists to prevent, so each one is a hole in the
  design, not just in the code. File it with the smallest program that shows
  it.
- **A diagnostic that misleads.** Every diagnostic carries a fix line. If you
  followed it and it did not fix the problem, or it sent you the wrong way, that
  is a bug.
- **A new example app.** The second example found four defects in about an
  hour, because it exercised what the first never touched. Add one under
  `examples/<name>/` and the end-to-end suite picks it up on its own, holding it
  to the same four guarantees as the others. Pick something the existing two
  do not do.
- **Running an agent against it.** Whether the design works is a question for
  agents, so the most useful evidence is a cold session given only `kiln docs`
  and a feature request. [`eval/`](eval/) has the method and `eval/setup.sh`
  builds the clean room. Report what happened in an issue, including what went
  wrong.

## What will be turned down

- **Raising the 3,000-token cap on the reference.** A feature that does not fit
  has to displace one that does. This is the constraint the whole design rests
  on, and a test enforces it.
- **Convenience for human readers.** Human maintainability is traded away on
  purpose. Sugar that saves a person typing but gives an agent two ways to say
  one thing makes the language worse.
- **Client state, effects or a CSS escape hatch.** Each brings back a bug class
  the runtime is designed to remove.
- **Dependencies.** Kiln uses the Go standard library and nothing else.
- **Edits to `eval/results/` or to the recorded findings in `eval/RESULTS.md`.**
  They are the evidence. Add to them; do not rewrite them.

For anything that changes the language, open an issue first. Agreeing on the
reference entry before any code is written is cheaper for both of us, and it is
the order the change has to land in anyway.

## Making a change

You need Go 1.27 or later. Before you open a pull request, run the same gate CI
runs:

```
gofmt -w . && go vet ./... && go test ./...
go build -o kiln ./cmd/kiln
for e in examples/*; do ./kiln fmt "$e" && ./kiln check "$e" &&
  ./kiln test "$e" && ./kiln snap --check "$e"; done
```

- **A bug fix** comes with a test that fails without it.
- **A language change** follows the order in CLAUDE.md § *Adding to the
  language*: reference first, then AST, parser, checker and formatter, then a
  canonical-form test and a negative test. It also lands in an example, or it
  is not done: anything the examples do not exercise is unverified.
- **A new diagnostic** gets a code in `internal/diag/codes.go` and a fix line.
- **A snapshot change** is part of the change. Run `kiln snap <example>` to
  rewrite the snapshots and commit them. The text diff is how a reviewer sees
  what the UI now does.

Commit messages here state what is now true, with an area prefix when it helps:
`sum reads one column, an enum value is quoted`, `eval: drop a home directory
from the results`. No Conventional Commits needed.

## Using a coding agent

Kiln is a language for coding agents, so using one to work on it is expected.
You are still the one opening the pull request: say in it what you checked and
how, not only what changed.

## License

By contributing, you agree that your contribution is licensed under the
[MIT License](LICENSE).
