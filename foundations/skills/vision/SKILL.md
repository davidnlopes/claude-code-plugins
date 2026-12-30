---
name: vision
description: Use before creating, changing, or reviewing a project's `VISION.md`, and whenever the project's owner decides what the project accepts, resists, or must never become.
---

# Vision

`VISION.md`, at the repository root, says which changes the project accepts and which it resists. Every contributor, person or agent, reads it before planning any work, so every line binds every future change. That makes it small, stable and precise.

This skill is the only way `VISION.md` is created, changed or reviewed.

## The owner decides

The vision belongs to the project's owner. You draft, question and propose. The owner decides.

- Write the file only after the owner approves the exact text: the full draft when creating it, the exact edit when changing it.
- Silence, a reply on another topic, approval of a different change, or an earlier general go-ahead is not approval.
- When other work reveals that the vision is stale, wrong, or in conflict with a request, stop and tell the owner, with the exact edit you propose. Never change the vision as a side effect of other work.

## The owner is the only source

Code shows what was built, not what the project commits to or must never become. Never draft a commitment from what the code does, from the README, or from what similar projects promise. Every line traces to something the owner said and approved.

## Write principles, not cases

A case written into the vision narrows its rule to that case. Readers apply it literally where it fits and dismiss the rule where it doesn't. A principle with its reason decides cases nobody listed.

- Cases belong in the conversation, never in the document. Use them to discover a principle and to test it.
- When the owner states a rule as a case, ask what makes the case matter, and write that.
- When a term needs a boundary, state the criterion that draws it instead of listing what falls on each side.
- Leave out "such as", "for example" and "e.g." in the document. If a sentence is unclear without one, the sentence is not yet a principle.

## Interview the owner

Cover these questions, one topic at a time:

- Who is the project for, and what is the one thing it owns?
- What does it promise each kind of user?
- Which trade-offs does it always make the same way?
- What must it never become?
- Where does its scope end, and who is it not for?

Sharpen every answer before you write it down:

- **Ask what it refuses.** An answer that would make the project turn down no change is an aspiration. Ask what it rules out.
- **Find the winner.** When two answers can pull against each other, put the conflict to the owner and record which side wins.
- **Find the pressure.** Ask what would tempt the project to break the commitment, and whether it holds even then.
- **Separate who decides.** Where users could shape the product, ask what the product decides and what each user decides for themselves.
- **Test with hypothetical changes.** Describe a change and ask whether the project accepts it. Record the principle behind the owner's verdict, not the change.

## Shape the document

1. **Opening.** A few sentences: why the project exists, whom it serves, and the one thing it owns.
2. **Pillars.** A small number of commitments. Each is a heading that states the commitment as a sentence, followed by direct statements. A heading that names a category commits to nothing.
3. **Scope.** The last section. It says what the vision covers and where it stops: audiences, platforms, and who the project is not for. It names no tool, framework or vendor. It ends with two sentences: one saying which changes align, one saying which changes should be resisted.

## Test every pillar

A pillar earns its place only when all of these hold:

- **It decides.** A reviewer who reads a proposed change against the pillar alone can answer yes or no.
- **It names the trade-off.** When two goods conflict, it says which one wins.
- **It closes its loopholes.** It names the pressure most likely to erode it and says that the pillar holds anyway.
- **It says who decides.** Where users could reshape the product, it separates what the product decides from what users decide.
- **It states outcomes, not means.** It says which experience or outcome must hold, never which technology, structure or pattern delivers it.
- **It contributes to Scope.** It produces at least one clause in the align sentence and one in the resist sentence. A pillar that produces neither is an aspiration and needs sharpening.

## Test every line

- **Direct.** Each sentence says what is true or what must hold. Delete hedges, and delete any sentence that would change no decision.
- **Present.** A reader cannot tell what changed or when. Never write "now", "no longer", "from now on", "new", or a date. Git history records how the vision got here.
- **Durable.** No count, version, threshold, or list of members that the code holds.
- **Short.** The file loads into every session together with `AGENTS.md` and `QUALITY.md`, so count it towards that budget. Every line must justify its cost.

## Establish the vision

1. Read `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` and `QUALITY.md`, if they exist, so the vision neither repeats nor contradicts them. If a vision file already exists under another name or case, work on that file and don't create a second one.
2. Interview the owner until every pillar passes its tests.
3. Draft the whole document and run the checklist on it.
4. Show the owner the draft. Revise until they approve it, then write it.
5. Check that every session loads it. If `AGENTS.md` or `CLAUDE.md` does not import `VISION.md`, propose the import and add it only on approval.

## Evolve the vision

A change to the vision usually arrives as a decision about a concrete case. Turn it into a principle, then place it.

1. Read the whole of `VISION.md`.
2. Find the principle behind the request. Ask the owner when the reason is not clear; never guess it.
3. Decide where it belongs:
   - It sharpens, narrows or widens an existing pillar: rewrite that pillar.
   - It contradicts an existing statement: put the contradiction to the owner, and replace the statement that loses.
   - It moves the project's boundary: rewrite Scope.
   - No pillar can carry it: propose a new pillar, and ask whether an existing one should merge or go so the vision stays small.
4. Rewrite the affected text in place, and replace what it supersedes. Never append a note beside the old text.
5. Recheck the align and resist sentences, and every other pillar, for a contradiction the change introduced.
6. Show the owner the exact edit and run the checklist. Write it only on approval.
7. Tell the owner about any code, document or open work that the changed vision now resists. Don't change it as part of this edit.

## Review the vision

Run the checklist against the file and against the owner's current intent. Report each finding with the exact edit you propose. Change nothing until the owner approves each edit.

## Checklist

- [ ] Every line traces to the owner and was approved by them, not inferred from code.
- [ ] The document contains principles only, with no cases or examples.
- [ ] Each pillar heading states a commitment as a sentence.
- [ ] Each pillar decides cases, names its trade-off, closes its loopholes and stays out of implementation.
- [ ] Scope names no tool, and ends with one sentence on what aligns and one on what should be resisted.
- [ ] Every pillar contributes to both closing sentences.
- [ ] No line hedges, describes a change, or restates a count, version or list that the code holds.
- [ ] `AGENTS.md` or `CLAUDE.md` loads `VISION.md` in every session.
