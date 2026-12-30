---
name: quality-gates
description: Use before creating, changing, or reviewing a project's `QUALITY.md`, and whenever a merge gate is added, removed, changed, or moved from review to automation.
---

# Quality gates

`QUALITY.md`, at the repository root, says when a change is ready to merge. Every contributor, person or agent, reads it before planning any work, so every gate binds every future change.

This skill is the only way `QUALITY.md` is created, changed or reviewed.

## The owner decides

The gates belong to the project's owner. You inventory, draft and propose. The owner decides.

- Write the file only after the owner approves the exact text: the full draft when creating it, the exact edit when changing it.
- Silence, a reply on another topic, approval of a different change, or an earlier general go-ahead is not approval.
- When other work reveals that a gate is stale, wrong, missing, or failing on the default branch, stop and tell the owner, with the exact edit you propose. Never change the gates as a side effect of other work.

## Gates come from what the repository enforces

Draft every gate from what runs and what reviewers already check today. Never invent one. A gate that nothing runs and nobody checks is a wish, and it teaches readers to ignore the rest of the document.

Inventory these before you draft or change anything:

- The CI workflows that run on pull requests, and which of their checks the host requires before merging.
- The automation entry point, whatever file or folder holds the targets that people and CI run, and its targets. List them with the runner itself.
- The configuration of every linter, formatter, type checker and test runner, and where each threshold lives.
- The merge settings, and whether squash merges turn the pull request title into the commit.
- The release tooling, and what it reads from commits.
- The rule files and documents that hold conventions reviewers enforce by hand.

## Every gate blocks

- There are no recommended gates and no optional rows. A gate that may be skipped is not a gate.
- Passing every gate means the change is ready to merge, apart from its fit with `VISION.md`. Failing any gate means it is not.
- Nobody bypasses a failing gate. They fix the change, or the owner approves a change to the gate.

## One target runs every deterministic gate

The project has one automation target that runs every deterministic gate, and CI runs that target on every pull request. People, agents and CI therefore run the same checks with the same flags and versions.

If no such target exists, propose adding it to the automation, and wiring CI to run it, before you write the document. Never document a list of commands in its place.

## Shape the document

1. **Opening.** It says that every gate blocks, names the all-gates target, and says that CI runs it on every pull request.
2. **Deterministic gates.** A table with the columns `Name | Command | Purpose`.
3. **Judgment gates.** A table with the columns `Name | Description | Purpose`.
4. **Changing the quality gates.** Only the owner approves a change. Contributors and agents propose the exact edit. A change to a deterministic gate changes the all-gates target in the same change.

## Deterministic gates

- **It runs today, from a local target.** A check that exists only in CI does not belong in the table. If it matters, give it a target first.
- **Its command is a target,** never a raw tool invocation.
- **It agrees with the all-gates target.** Every row is part of that target, and the target runs nothing the table leaves out.
- **It runs before merge.** A check that runs only after merge or only at release is not a pull request gate. Run it on pull requests or leave it out.
- **It passes on the default branch.** A check that fails there today is not a gate yet. Tell the owner, who decides whether to fix the code or leave the check out.
- **Its purpose states what passing guarantees,** not how the tool works.

## Judgment gates

A judgment gate is a rule that a reviewer checks by hand, for something no tool can decide.

- **It is grounded.** The code and the existing documents already follow it. A convention the code does not follow yet is not a gate.
- **It is scoped by trigger.** It says which changes it applies to, so a contributor knows which gates apply and can say in the pull request how the change meets each one.
- **It points to where the details live.** It names the rule files or documents that hold the convention, by name or by pattern, and never restates them. It never counts them.
- **It moves to the deterministic table once a tool can check it.** Build the check as a target, wire it into the all-gates target, then move the row.
- **Commit titles are a gate when release tooling reads them.** When squash merges make the pull request title the commit and the release tooling derives versions or notes from commits, gate the title on the convention the tooling parses, including how it marks a breaking change.

## Write principles, not cases

- A purpose states the guarantee in general terms, so it stays true when the code under it grows.
- A trigger names the paths, the files or the pattern a change touches, never the feature that prompted the gate.
- When a gate is proposed after a concrete incident, write the rule that would have caught every incident of that kind, not that one.

## Test every line

- **Direct.** Each row says what must hold. "Should", "try to" and "where possible" do not belong in a gate.
- **Present.** A reader cannot tell when a gate was added or changed. Git history records that.
- **Durable.** No threshold, count, version or list of members that the code holds. Name the file or variable where a value lives.
- **Short.** The file loads into every session together with `AGENTS.md` and `VISION.md`, so count it towards that budget.

## Establish the gates

1. Inventory the repository as "Gates come from what the repository enforces" describes. If a quality file already exists under another name or case, work on that file and don't create a second one.
2. Make sure the all-gates target exists and CI runs it on every pull request. If either is missing, propose the change to the automation and CI and make it only on approval.
3. Run the all-gates target on the default branch. Report every check that fails.
4. Draft the document from the inventory, and run the checklist on it.
5. Show the owner the draft together with the evidence for each gate: the target and CI job behind each deterministic gate, and the rule files and code behind each judgment gate. Keep that evidence out of the document.
6. Revise until the owner approves it, then write it.
7. Check that every session loads it. If `AGENTS.md` or `CLAUDE.md` does not import `QUALITY.md`, propose the import and add it only on approval.

## Evolve the gates

1. Read the whole of `QUALITY.md`, the all-gates target and the CI workflow that runs it.
2. Make the change in the order that keeps the document true at every step:
   - **Add a deterministic gate:** the target exists and passes on the default branch, the all-gates target runs it, then the row.
   - **Add a judgment gate:** the convention lives in a rule file or document and the code follows it, then the row.
   - **Promote a judgment gate:** the check exists as a target, the all-gates target runs it, then the row moves.
   - **Change or remove a gate:** the row and the all-gates target change together.
   - **Change a threshold:** change it where it lives. The document changes only if it named the value, and then it should name the file or variable instead.
3. Merge a new check into an existing row when it runs from the same target, and rewrite that row's purpose to cover both guarantees.
4. Show the owner the exact edit to the document, the automation and CI, then run the checklist. Write it only on approval.

## Review the gates

1. Compare the deterministic table with the all-gates target, row by row and target by target.
2. Confirm that CI runs the all-gates target on every pull request, and that every command in the table exists.
3. Confirm that every rule file, document and pattern a judgment gate names still exists and still matches.
4. Look for enforcement the document misses: CI checks outside the all-gates target, linters with no gate, and conventions that reviewers enforce and that no gate names.
5. Run the checklist. Report each finding with the exact edit you propose, and change nothing until the owner approves each edit.

## Checklist

- [ ] The opening says every gate blocks and names the target that runs every deterministic gate, which CI runs on every pull request.
- [ ] Every deterministic gate runs today from a local target, passes on the default branch, and is part of the all-gates target, which runs nothing else.
- [ ] Every judgment gate is grounded in current practice, scoped by trigger, and points to where its details live.
- [ ] Every convention that the release tooling parses from commits is gated.
- [ ] No row is optional, hedged or aspirational.
- [ ] No line restates a threshold, count, version or list that the code holds.
- [ ] `AGENTS.md` or `CLAUDE.md` loads `QUALITY.md` in every session.
