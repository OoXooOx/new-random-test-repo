# Notes on a Good Random Test Repo

A useful random test repo should look small, messy, and real enough to exercise an analyzer.

It should include:

- a few Markdown guides with normal human writing
- small code files in different folders
- commits that change names, move files, and fix mistakes
- at least one boring infrastructure-style change
- at least one user-facing content change
- safe file paths that work on Windows, macOS, and Linux

Avoid clever broken paths unless the goal is to test Git edge cases. A test repo should help the analyzer focus on commit meaning, not filesystem pain.

Good commit messages are also useful. They should be short but specific:

- `docs: add guide for buying a space ticket`
- `fix: clarify emergency filter instructions`
- `chore: move guides into docs folder`

The best test data is ordinary. It gives the analyzer enough signal to summarize what changed, why it matters, and whether users need to do anything.
