---
name: quality-gates
description: Create, change, or review a project's `QUALITY.md`, the document that lists the gates a change must pass before it merges. Use when the user wants to set up quality gates, or to add, tighten, relax, or remove one, and before any edit to that file.
---

# Quality gates

`QUALITY.md`, at the root of the project, says when a change is ready to merge. A change that passes every gate and fits the project's vision is ready. A change that fails any gate is not.

The document is worth reading only while every gate in it is real. A gate that nothing runs and nobody checks is a wish, and it teaches readers to ignore the others.

Treat the user as the project's owner unless the project names someone else.

## The project supplies the gates, the owner decides

- **Describe what is enforced or followed today.** Do not invent gates, and do not import them from what other projects do. When the owner wants a gate that does not exist yet, build it and list it in the same change.
- **Every gate blocks.** There are no optional gates and no recommendations. If the owner would merge a change that fails it, it is not a gate.
- **The owner approves the exact edit,** both to the document and to the automation behind it. Show both, wait for a clear yes, and only then make them.
- **Never weaken a gate to let a change through.** Fix the change. A gate changes only when the owner decides that the rule itself is wrong.
- **Propose, never correct silently.** When other work shows that the document is stale or wrong, leave it alone and propose the edit.

## Start from what exists

Look for the document at the root under any letter case. If it exists under another case, it is the same document: propose renaming it to `QUALITY.md`, and never create a second one beside it.

- **There is no document:** discover the gates, then draft the whole document.
- **There is a document and the owner wants it changed:** follow "Change a gate".
- **The owner wants it reviewed:** measure it against "Check the draft", report what fails and why, and propose edits without making them.

## Discover the gates

Read everything that accepts or rejects a change today: what CI runs, what the project's automation offers, what its tools are configured to check, what its merge settings require, and what its release process depends on. Run each check before you list it, because configuration shows what was intended, not what works.

Then read the project's written conventions, and compare them with the code. The conventions that the code follows and no tool checks are the candidates for judgment gates.

Bring the owner every mismatch you find between what is written, what is configured, and what runs. Each one is a decision: make the check real, or leave it out of the document.

When the project enforces little or nothing, say so. Ask the owner which failures would be costly here, and propose the few gates that would catch them.

## Choose the kind of gate

A gate is **deterministic** when a tool can decide it, and a **judgment** gate when only a reviewer can. Prefer deterministic gates, because a tool gives everyone the same answer without being asked. Before you write a judgment gate, consider whether a tool could decide it. When one can, propose the check instead.

A rule lives in one table only. When a judgment gate becomes checkable, move it.

### Deterministic gates

- **One target runs them all.** Contributors run it locally, and CI runs the same target on every pull request. If the project has no such target, propose adding it rather than documenting a list of commands.
- **The table and that target agree.** The target covers every row, and runs nothing that the table does not cover.
- **The command is a target in the project's automation,** never a direct call to the underlying tool, so that everyone runs the same check with the same settings.
- **It runs before the merge and can fail.** A check that runs only afterwards, or that reports without failing, does not gate the change.
- **The purpose says what passing guarantees,** not how the tool works.

### Judgment gates

- **A reviewer can answer it yes or no** by reading the change.
- **It is grounded.** The code already follows it. Where the code contradicts it, the owner chooses whether to fix the code, narrow the gate, or drop it.
- **It names its trigger.** The description says which changes it applies to, so a contributor knows which gates concern them.
- **It points to the details.** When a document holds the full rule, refer to that document instead of restating it.
- **The purpose says what the gate protects,** so a reviewer can rule on a case that the description does not foresee.

Look also at what contributors write that automation later acts on. If a mistake there would produce a wrong result and no tool catches it first, it needs a gate.

## Write rules, not cases

A request for a gate usually follows one failure. Write the gate for every failure of that kind, not for the one that happened: ask what made it a failure, and state that. The gate must catch the original failure without mentioning it.

Do not illustrate a gate with an example in the document. Readers take an example as the edge of the rule: they check for that case, or they decide that the gate does not cover whatever looks different. When a gate needs an example to be understood, rewrite it.

Point to values instead of copying them. A threshold, version, count, or list of members lives in the code or configuration, and a copy goes false without anyone noticing. Refer to a group of files by the pattern they share.

## Shape the document

The headings and columns are fixed, so that people and tools can find the gates in any project:

```md
# Quality gates

## Deterministic gates

| Name | Command | Purpose |
| --- | --- | --- |

## Judgment gates

| Name | Description | Purpose |
| --- | --- | --- |

## Changing the gates
```

- **Opening,** under the title: every gate blocks, one named target runs all the deterministic gates, and contributors check the judgment gates themselves and say in the pull request how the change meets each one that applies.
- **Changing the gates:** only the owner approves a change to this document, and a change to a deterministic gate updates the target that runs them all in the same change.

Leave out a table that would have no rows.

## Change a gate

1. Read the document, the target that runs every gate, and the CI configuration together, so that you change all the places where the gate lives.
2. Find the rule behind the request, and confirm it with the owner.
3. Confirm that it is a gate. What the project should or should not become belongs in `VISION.md`, which the `vision` skill manages. Guidance that would not block a merge belongs in neither. Say so instead of adding it.
4. Look for a gate that already covers part of the rule, and widen it rather than adding one that overlaps.
5. Show the owner the exact edit to the document and the automation change it needs. Say which changes would now be blocked, or no longer blocked. Wait for approval.
6. Make both edits in the same change. When a gate is removed, remove it from everywhere it lives.
7. Prove a new or changed deterministic gate: it passes on the project as it is, and it fails when the rule is broken. A gate that starts out failing gets bypassed, so fix the project first.

## Check the draft

- [ ] The opening says that every gate blocks, and names the one target that runs every deterministic gate.
- [ ] CI runs that target on every pull request.
- [ ] You ran every deterministic gate, and told the owner about any that you could not run.
- [ ] The table and the target agree in both directions.
- [ ] Every judgment gate can be answered yes or no, names its trigger, and matches what the code does today.
- [ ] No rule appears in both tables, and no judgment gate asks for something a tool already decides.
- [ ] Every purpose says what the gate guarantees or protects.
- [ ] No line copies a value or a list that the code or configuration holds.
- [ ] The document describes the present. A reader cannot tell what changed or when.

## Make sure it is read

Gates that nobody loads are found out only when a change fails. Check that the instructions agents receive at the start of every session import `QUALITY.md` and say to follow it. If they do not, propose the exact edit to the owner.
