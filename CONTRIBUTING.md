# Contributing to Semi System

Bug reports, fixes, documentation and testing on real machines are all welcome. This guide applies to every project of the organization that has no guide of its own. Please read the [code of conduct](https://github.com/semi-system/.github/blob/main/CODE_OF_CONDUCT.md) first.

**Security problems do not go into an issue.** See the [security policy](https://github.com/semi-system/.github/blob/main/SECURITY.md).

## Reporting a bug

Search the open and closed issues first, then use the **Bug report** form. What helps most is the exact version, the system, and the smallest set of steps that shows the problem.

**Everybody can read an issue.** Remove passwords, tokens, keys, private addresses and other people's data from text, logs and screenshots before you post.

## Suggesting a feature

Use the **Feature request** form. Describe what you wanted to do and what stood in the way before how it could be solved; the simplest fix is easier to find from the problem.

For a large change, open an issue and wait for an answer before you write the code.

## Setting up

The README of each project says how to build and test it.

## Making a change

- **One thing at a time.** One fix or one feature for each pull request.
- **Add a test** that fails without the change, wherever there can be one.
- **Comments say why**, not what, in English.
- **Ask before adding a dependency.** Its license has to allow use alongside the project's own, and it has to be worth its size.
- **Never commit secrets** or real personal data, also not in tests and examples.
- **Update the documentation** when behavior, settings or requirements change.

## Sending a pull request

1. Fork the repository and branch from the default branch.
2. Write commit messages in the style of [Conventional Commits](https://www.conventionalcommits.org): `fix: …`, `feat: …`, `docs: …`, `ci: …`, `chore: …`. Put the reason in the body when it is not obvious.
3. Run the project's build and tests.
4. Fill in the pull request template: what changes for the people who use the project, and how you tested it.
5. The automated checks have to pass before review.

You are responsible for what you send, including code written with the help of AI tools: read it, understand it and test it first.

## License

By contributing you agree that your contribution is licensed under the license of the project you contribute to, found in its `LICENSE` file.
