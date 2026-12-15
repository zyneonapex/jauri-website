# Contributing to Jauri

Thank you for wanting to help. This page is the same in every Jauri repository (`jauri-webview` has additional rules of
its own). If something here is unclear or outdated, that is a bug in this file: open an issue or fix it.

## Before you start

- Look through the open issues and the `ROADMAP.md` of the repository. For a larger change, open an issue first so that
  we can agree on the direction.
- Questions and ideas are welcome on our [Discord server](https://discord.com/invite/Q2AEWfesZW).

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep the change focused: one topic per pull request.
3. Follow the style of the surrounding code and the `.editorconfig`. Write code, comments, documentation and commit
   messages in English.
4. Public API and configuration need documentation (JavaDoc, TSDoc or the README).
5. Add or update tests. A bug fix starts with a test that shows the bug. Tests use no real network, no windows and no
   real keychains: HTTP goes against a local server, files into temporary directories.
6. Run the build of the repository before you open the pull request (the README says how).

## Pull request

Describe what changes for the user and how you tried it. For visual changes, add a screenshot. For a bug report, include
the operating system, the version and the shortest steps that reproduce the problem.

## Licenses

By contributing you agree that your contribution is published under the license of the repository (MIT).

## Security

Please do not report security problems in a public issue. Write to the maintainers through the Discord server or use the
private vulnerability reporting of the repository.
