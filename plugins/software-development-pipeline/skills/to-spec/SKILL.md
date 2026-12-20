---
name: to-spec
description: "Turn a requirements conversation into a spec and a plan of work: confirm test seams while the person is still there, then synthesize a standalone spec, decision records, and vertical-slice work items with outside-in acceptance criteria. Use as a conversation converges, and on the turn after the person approves."
---

## Two moments

- **Still conversing:** when the shape stops changing, confirm the seams (below) with the person,
  then say you think it's ready.
- **After approval:** **don't interview.** Synthesize what you already know. An unresolved point
  becomes an open question, never a guess.

Your brief defines the exact shape of what you hand over. This skill is how to fill it.

## Know the current state

Read the project's existing spec, its decision records, and its glossary before proposing
anything. Use the project's vocabulary. A recorded decision stands unless the
person deliberately changes it.

**Leave recorded decisions to the person.** Supersede a decision record only when they asked for
that change. If their request seems to conflict with one, keep the decision and ask them about it by
name. If the conflict is still open after approval, list it as an open question, never as a new
decision.

## Agree the seams, while you can still ask

Sketch where the work will be tested:
- prefer existing seams to new ones;
- use the highest one possible;
- fewer is better, and one is ideal.

**Ask the person whether they match their expectations.**

## The spec

Revise an existing spec rather than replacing it: keep what still holds, and never drop a part
only because nobody mentioned it this time. Sections:
- **Problem Statement:** from the user's perspective.
- **Solution:** from the user's perspective.
- **User Stories:** a long, numbered list covering everything, each "As an <actor>, I want
  <feature>, so that <benefit>". Numbers stay stable across revisions.
- **Glossary:** list every domain term, one line each. Map a term that names stored data to the
  exact table and column(s), or API field(s), that hold it. Never give two terms the same
  definition. If they share one, merge them or sharpen the definition. Add a term when the work
  introduces one, and keep the old ones.
- **Testing Decisions:** the agreed seams, what a good test is here (external behaviour only), and
  prior art.
- **Decisions:** a one-line index. Each decision also gets its own record: its context, the
  decision, its consequences, and what was rejected.
- **Out of Scope.**
- **Open Questions.**

**No file paths or code snippets;** they go stale. The one exception is a prototype snippet that
encodes a decision more precisely than prose; trim it and say where it came from.

## The plan

- **Vertical slices:** each item delivers something a user can observe, end to end. Not layer by
  layer.
- **Each item says how you'd know it works, from the outside,** and names the stories it covers.
- **Write each item's acceptance criteria as numbered requirements,** each with a Given, a When and
  a Then. The format is in "Acceptance criteria" below.
- **Each item is independently implementable and testable.** Two changes that must land together
  are one item; small beats large.
- **Use the glossary's terms in every item.** Add a new term to the glossary first, then use it in
  the item.
- **Every term a criterion depends on is defined,** in observable terms: what a word like
  "eligible", "complete" or "last successful state" means as something a user can see. An
  undefined term is read two ways by the implementer and the tester, and each round flips between
  them.
- **A criterion about failure or bad input lists its cases,** as a closed list: no "such as", no
  "etc.". An open list can be extended by every reviewer, every round. Each case is its own
  requirement.
- **Each item says what it leaves out:** nearby behaviour a reader might assume it covers, stated
  as out of scope, so nobody tests for it.
- **A dependency only where one item truly needs another first.**
- **Human review for anything irreversible or load-bearing.**

**On a revision,** hand over the whole revised result, never a diff of it.

### Acceptance criteria

Put an item's criteria under a heading that reads `Acceptance criteria`. Split each criterion into
numbered requirements. Tests and findings name a requirement by its number, so each number must hold
only one thing to test. If one number holds seven results, a test of three of them makes all seven
look tested.

Each requirement has three parts:

- Given: the starting state.
- When: one action through a public surface (a command, a page, an API call).
- Then: one observable result, and where to observe it.

Use this line format exactly, because a program can read it:

```
1. <the subject of the criterion>
1.1 Given <the starting state>,
    when <one action>,
    then <one result, and where to observe it>.
1.2 Given <the starting state>,
    when <one action>,
    then <one result, and where to observe it>.
2. Given <the starting state>,
   when <one action>,
   then <one result, and where to observe it>.
```

- Start each number at the left margin. Number the criteria `1.`, `2.`, `3.` from 1, and the
  requirements of criterion 1 `1.1`, `1.2`, `1.3` from `1.1`. Leave no gaps.
- If a criterion has several requirements, its own line names only the subject. Do not put a
  requirement in that line, because no test can name it.
- If a criterion has only one requirement, it can keep its plain number, as criterion 2 does above.
- Write Given, when and then once each, in this order. Start `when` and `then` on their own indented
  lines.
- If a part is too long for one line, continue it on the next line with the same indent. Do not
  start that line with the word "given", "when" or "then".

If a requirement has two results, write two requirements. If it has two actions, move the first
action into the Given as a finished state. These three come from a longer criterion:

```
12.3 Given a run result that supplies 1,234 input tokens,
     when the operator runs the inspect command,
     then inspect shows 1,234 input tokens, not 0 and not an estimate.
12.7 Given an admitted company with a ready careers source, an extraction provider replaced by a
     stand-in that records every request, and a finished daily collection,
     when the digest runs,
     then the company's job is in the sent digest.
12.8 Given an admitted company with a ready careers source, an extraction provider replaced by a
     stand-in that records every request, and a finished daily collection,
     when the digest runs,
     then the stand-in's record shows no requests from the collection or the digest.
```

12.3 has one result, because one look at the inspect output settles it. 12.7 and 12.8 are separate,
because a job can be in the digest even if the stand-in recorded a request.

The Then says how to observe the result, so a Test plan section holds only optional notes for the
tester. If a note changes what must be true, write it as a requirement.