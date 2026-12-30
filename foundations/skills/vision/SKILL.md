---
name: vision
description: Create, change, or review a project's `VISION.md`, the document that says which changes the project accepts and which it resists. Use when the user wants to set, record, or revise what the project is for, what it promises, or what it must never become, and before any edit to that file.
---

# Vision

`VISION.md`, at the root of the project, says which changes the project accepts and which it resists. It is read before any work is planned, so every line binds every future change. That is why it stays short, changes rarely, and belongs to the project's owner.

Treat the user as the owner unless the project names someone else.

## The owner decides, you draft

- **The content comes from the owner.** Code shows what was built, not what the project commits to or must never become. Read the project to ask sharper questions, never to answer them on the owner's behalf.
- **Leave undecided matters out.** When the owner has no answer yet, tell them what stays open. Do not fill the gap with something plausible.
- **The owner approves the exact text.** Agreement with an idea is not approval of its wording. Show the text, wait for a clear yes, and only then write the file.
- **Propose, never correct silently.** When other work shows that the vision is stale or wrong, leave the file alone and propose the edit.

## Start from what exists

Look for the document at the root under any letter case. If it exists under another case, it is the same document: propose renaming it to `VISION.md`, and never create a second one beside it.

- **There is no vision:** interview the owner, then draft the whole document.
- **There is a vision and the owner wants it changed:** follow "Change an existing vision".
- **The owner wants it reviewed:** measure it against "Check the draft", report what fails and why, and propose edits without making them.

## Interview the owner

Cover these subjects:

- Whom the project serves, and the one thing it owns
- What it promises each kind of user
- Which side wins when two good things conflict
- What it must never become, even under pressure
- Where its scope ends, and whom it is not for

Ask a few questions at a time, and let each answer shape the next. When an answer is abstract, ask what it would make the owner refuse. When you think you understand, state your reading and let the owner correct it.

Test your understanding with changes that nobody has proposed: predict how the owner would rule, then ask. You have enough when your predictions are right. These invented changes are for the conversation only and stay out of the document.

## Turn each case into its principle

Owners often explain themselves through a case. The case is evidence of a principle, and the document holds only the principle. To find it, ask why the owner decided the case that way, and keep asking until the reason no longer depends on the details of the case. Then check the principle with the owner:

- It decides the original case without mentioning it.
- It decides cases that look nothing like the original.
- It does not decide any case against the owner's wishes. If it does, it is too broad, so narrow it.

Do not illustrate a principle with an example in the document. Readers take an example as the edge of the rule: they copy it, or they decide that the rule does not cover whatever looks different. When a statement needs an example to be understood, rewrite the statement and give its reason. Name a specific thing only when that thing is itself what the owner decided.

## Shape the document

1. **Opening.** Under the `# Vision` title, say why the project exists, whom it serves, and the one thing it owns.
2. **Pillars.** Each is a heading that states a commitment, followed by direct statements of what that commitment means. Name the heading after the idea, not after the category it falls in. Keep the pillars few enough for a reader to hold all of them in mind.
3. **Scope.** This section comes last. Say what the vision covers, where it stops, and whom it is not for. End with two sentences: one says which changes align, and the other says which changes should be resisted.

The two closing sentences are the vision in a form that can be checked against a proposed change, so every pillar contributes to both.

## Change an existing vision

1. Read the whole document, and find what it already says on the subject. The request may already be covered, or may contradict a commitment the owner made earlier.
2. Find the principle behind the request, and confirm it with the owner.
3. Confirm that it belongs in the vision. How a change is verified belongs in `QUALITY.md`, which the `quality-gates` skill manages. How something is built, or what is planned next, belongs in neither. Say so instead of adding it.
4. Hold the principle against every pillar. Where two conflict, ask the owner which wins, and write the answer into the text.
5. Rewrite the text where the subject already lives, and replace what the change supersedes. Add a pillar only when the commitment fits under none of the existing ones. When a commitment is dropped, remove every trace of it.
6. Bring the scope and the two closing sentences back in line with the pillars.
7. Show the owner the exact edit, and say which kinds of change would now be decided differently. Wait for approval.

## Check the draft

Check every pillar:

- [ ] **It decides cases.** Someone who has never met the owner could use it to accept or refuse a change, and the owner would agree with the result.
- [ ] **It names the trade-off.** Where two good things conflict, it says which one wins.
- [ ] **It closes loopholes.** It anticipates the pressure most likely to erode it, and says that the commitment still holds.
- [ ] **It draws the line of control.** Where users can shape the result, it separates what the project decides from what they decide.
- [ ] **It stays out of implementation.** It states an outcome, and would still be true if the project were rebuilt with different tools.
- [ ] **It reaches the closing sentences.** It adds at least one clause to what aligns and one to what is resisted.

A pillar that fails is an aspiration. Sharpen it with the owner, or drop it.

Check the document as a whole:

- [ ] Every commitment traces to something the owner said or approved.
- [ ] Every sentence says what is true or what must hold. Removing any of them would change some decision.
- [ ] It describes the present. A reader cannot tell what changed or when.
- [ ] It holds no count, version, date, or list that an ordinary change would make false.
- [ ] It names no tool, framework, or vendor.
- [ ] No two statements can be read against each other.

## Make sure it is read

A vision that nobody loads governs nothing. Check that the instructions agents receive at the start of every session import `VISION.md` and say to follow it before planning work. If they do not, propose the exact edit to the owner. Its length counts against the same context as those instructions, which is one more reason to keep it short.
