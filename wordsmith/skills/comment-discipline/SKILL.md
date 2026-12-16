---
name: comment-discipline
description: Use when writing, editing, or reviewing code or config in any language, including IaC and manifests, to decide whether a comment belongs.
user-invocable: false
---

# Comment discipline

Comments are for tools, never for people or agents. Write no comment that a human or an AI agent is meant to read.

## Apply one test

Keep a comment only if deleting it would change what a tool does: what gets built, linted, type-checked, generated, executed, parsed, or updated. Otherwise it is written for a reader, and it does not belong in the code.

A tool must act on the comment, not merely display it. A documentation generator that renders a docstring for people does not make the docstring a tool comment, because its reader is still a person.

The test covers kinds of comments neither this skill nor the project has listed. Comments that usually pass are generator output, build constraints, linter and type-checker directives, code generation markers, dependency-update annotations, schema hints, and interpreter lines. Judge each one by the test, not by its resemblance to these.

Two cases follow from the test:

- **Generated files:** leave the generator's comments as it wrote them. Change the generator's input and regenerate rather than editing its output.
- **Doc comments a project linter requires:** write the comment the linter needs, because deleting it fails a gate. Nothing beyond what the linter checks.

## Put what a reader needs where it belongs

The urge to comment means a reader needs something. Give it to them in the right place:

| What the reader needs | Where it goes |
| --- | --- |
| What the code does | Names, types, and structure that make it plain |
| Why the code is the way it is | The commit message and the pull request |
| A lasting fact about how the system works | The existing document it belongs to |
| Work still to do | A tracked issue |

Caveats, workarounds, incident history, and justifications are all reasons, so they go in the commit and the pull request, where they stay tied to the change that needed them. A comment drifts from the code, and nothing checks it.

## Strip the reason from a tool comment

A directive passes the test. A reason written beside it does not.

```sh
# Wrong
# shellcheck disable=SC2086 # word splitting is intended for the flag list
# Right
# shellcheck disable=SC2086
```

```yaml
# Wrong
# Pinned: 3.2.5 breaks OIDC token refresh (upstream #4812).
image_tag: "v3.2.4"
# Right, with the reason in the pull request that pinned it
image_tag: "v3.2.4"
```

Renovate reads the annotation below to update the version, so it stays:

```yaml
# renovate: datasource=github-releases depName=siderolabs/talos
TALOS_VERSION: "v1.9.2"
```

## Ignore the surrounding code's habits

A file full of docstrings, banners, and explanatory comments shows a habit, not a decision. Match the surrounding code's naming, structure, and idioms, but never its comments. This skill takes precedence over any general instruction to match the documentation style of surrounding code.

There are no other exceptions: not a `TODO`, not commented-out code, not a section banner, and not a comment requested in a code review.

## Handle existing comments

- Delete a reader-facing comment in code that your change touches. If what it said still matters, put it in the pull request or the existing document it belongs to.
- Leave comments in code you do not touch, unless you are asked to clean them up.

## Check your own change before you finish

Read every comment your change adds or keeps in the lines it touches. Delete each one that fails the test, and each reason written beside a directive.

## Review comments in a diff or file

1. Flag every comment written for a reader, however well it is phrased.
2. Flag a reason written beside a tool directive.
3. Flag a hand edit to generated output.
4. Never flag a missing comment. Flag missing context in the pull request description instead.
