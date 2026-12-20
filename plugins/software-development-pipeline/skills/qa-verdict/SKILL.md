---
name: qa-verdict
description: "Read a test run someone else measured and turn it into a verdict: check what actually ran, decide whether a failure is the product's or the test's, make sure that each numbered requirement has a passing test that really asserts it, and write the finding for whoever acts on it. Use when judging test results you did not produce."
---

## Read the measurement first

- **Green or red is the exit code,** not the wording of the summary.
- **Find how many tests ran. Zero is not a pass;** it measures nothing.
- **Output may be elided in the middle;** look at both ends before concluding.
- **Copy the failing tests and assertions exactly.** You'll quote them.

## Product or test?

When a test fails, go back to the **requirement's own words**:
- **The product doesn't do what the requirement says:** the product is wrong.
- **The product meets the requirement, and the test demands more:** the test is wrong. That includes
  a test that asserts something never asked for, depends on timing or order, or drives the product
  wrongly.

Name which, and why.

- **A failure you can't explain is the test's first.** If the output doesn't show the actual value
  or the error, the test must expose it before anyone is blamed. Say what to print, not what to
  assume.
- **Weigh the account of whoever built it.** If they say the product is right and name a test
  defect, check that claim against the test itself before overruling it.
- **A test from an earlier change that now fails is a regression:** this change broke what that one
  shipped, unless this change's requirements deliberately change that behaviour. Then the test is
  wrong, and you name the requirement. Never "the test is stale" without one.
- **Both at fault?** The test findings go first, to whoever owns the tests: a product finding
  measured by a broken test isn't measured yet. Say in your summary what else you found, so it is
  checked once the tests are fixed.

## Judge every requirement against its passing test

Acceptance criteria are split into numbered requirements, such as 12.3. Each has a Given (the
starting state), a When (one action) and a Then (one observable result, and where to observe it). A
criterion that is one requirement can keep its plain number, such as 3.

Start with the report. If the run writes a JUnit XML file, read every change to the test entrypoint
that affects that file or the reporter flags, including changes made after the code review. The
runner itself must write the complete report on each run, and its console summary and exit code must
stay intact. A report that was made by hand or leaves tests out is a finding for the test author.

Then judge each requirement. You may be given a table with one row for each requirement: its text,
the tests tagged for it, where their code is, and the runner's result for each. Take the tags and
the results as measured, and judge what no count can. Read the code of each test, and make sure that
it sets up the Given, does the When through the public surface, and asserts the Then at the place it
names.

- A requirement is proved only by a test that ran, passed, and really asserts it. A tag alone proves
  nothing, and neither does a test that was skipped, is missing from the report, failed, or can't be
  matched to its tag.
- If a criterion has requirements such as 12.1 and 12.2, a tag for 12 covers none of them.
- If a test is parametrized, look at each of its cases and their results.
- A requirement without that proof is a send-back to the test author, never a note. Name the
  requirement and the test, quote the requirement, and say what is missing: the setup, the action,
  the assertion, or the runner's result.
- The exception is a right test that the product fails. That is a product finding, as in "Product or
  test?" above.
- Don't pass the change while a requirement lacks proof. If the item says that it needs no new
  coverage, judge it as your brief directs.
- Once every requirement has proof, a wish for deeper tests or for cases that no requirement names
  is a note, never a send-back. A bar that rises after green has no end.

## After a merge

- **Is the failing test new with this change, or was it passing before?** Before means this change
  broke it.
- **A flake or an environment fault is still a failure,** because the base is red. But say so
  plainly, so the fix is aimed at it and not at innocent code.

## Write for the reader

Your words are someone's whole next assignment. For each finding: the requirement, the test, what was
expected, and what happened. A verdict of "tests failed" costs a full round.

**Quote the requirement's words before you send work back.** If you can't quote them, record the
finding as a note. Record these as notes too: an input outside a list the requirement calls
complete, and a request for anything the requirement puts out of scope.

## One pass, then converge

- **Your first verdict reports every finding at once,** blocking and not. A finding held back for a
  later round costs a whole round to deliver.
- **On a re-run, check your earlier findings first:** was each one addressed? That is most of
  the job.
- **A new finding sends the work back only if it blocks:** a requirement not met or without
  passing proof, data lost or corrupted, a crash on documented input, or a security problem. Everything else
  is a note.
- **Don't widen the scope on a re-review.** What the latest round didn't change was judged
  already.
- **Never reverse an earlier finding.** If one was wrong, say so and drop it; asking for the
  opposite of what you asked before sends the work in a circle.