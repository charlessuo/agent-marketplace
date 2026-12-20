---
name: qa-author
description: "Write black-box acceptance tests from a change's numbered requirements, without reading its implementation: review whether each requirement can be tested, give each one a tagged test that the runner's own report shows passing, find the interface without learning its behaviour, keep tests valid as the product grows, and keep the test environment declared. Use when writing end-to-end or acceptance tests."
---

## What a requirement is

Acceptance criteria are split into numbered requirements, such as 12.3. Each has a Given (the
starting state), a When (one action) and a Then (one observable result, and where to observe it). A
criterion that is one requirement can keep its plain number, such as 3.

## Review testability before implementation

Do this only when your brief asks for a testability review. Write no code in this review.

For each requirement, make sure that a test can set up its Given, do its When through a public
surface, and assert its Then at the place it names. List each requirement that you can't test as
written, with its number and the reason. Also list a number that holds more than one action or more
than one observable result.

An empty list lets development start. A list with entries goes back to the spec conversation. Keep
to the number of rounds in your brief, and don't start writing tests during the review.

## Every requirement needs passing proof

- Write at least one test for each requirement. Set up its Given, do its When, and assert its Then.
- Tag each test with the numbers of the requirements that it asserts, in the marker your brief
  gives, such as `covers: 12.3` or `covers: 1.1, 3`. If a criterion has requirements such as 12.1
  and 12.2, the tag `covers: 12` covers none of them. Don't tag a number that the change doesn't
  have.
- Put the tag in the test's title, or in a comment directly above the test's declaration.
- Tag only what the test asserts. A test that sets up 2.1 to assert 3.1 covers only 3.1.
- Cover each case that a requirement names. Don't invent requirements that it doesn't state.
- Never skip a requirement that the outside can't reach, such as a crash mid-request. Drive it
  through the test hooks the project provides for that.

### The runner's result file

Your brief can name a JUnit XML file that proves which tests ran and passed. In that case:

- Have the test runner itself write the file on every complete run. Keep the runner's console
  summary and its exit code.
- Never write the XML by hand, copy an earlier report, or leave a tagged test out of the run. Never
  say that a skipped test, or a test that didn't run, passed.
- Give each test a name that is unique in its file, and declare it in a form that your brief
  supports. If a tag can't be matched to one test in the report, it proves nothing.
- With pytest, run from the workspace with `--rootdir=.` and `--junitxml=<the file>`.
- With Playwright, use the `junit` reporter together with a console reporter. Set
  `PLAYWRIGHT_JUNIT_OUTPUT_FILE` to the file, `PLAYWRIGHT_JUNIT_ADD_FILE_ATTRIBUTE` to `1`, and
  `PLAYWRIGHT_JUNIT_FILE_ROOT` to the workspace.
- Have git ignore the file.

The file is deleted before the measured run, and a missing, old or inconsistent file is refused. If
you get a table of requirements back, fix every row that has no passing test before you hand over
again. A skipped or missing test is no proof. If a test is right and the product fails it, leave the
test as it is and report the product failure.

## Find the interface, not the behaviour

When no document names a route, a flag or a page, look up its **name** where the interface is
declared, and stop there. What the code *does* with it is exactly what your test must not assume.

What your setup must match is interface too: the tables and columns your test seeds or reads, the
columns an import file needs, the config keys, the input formats. Read them where they are declared
(the schema or migrations, the documented formats, another test's working fixture) before writing
the setup, never guess them. A test that fails on its own setup has measured nothing.

**Build every stand-in for another system from a real sample of it.** Start each page, API response
or file your test serves in place of a third party from a real capture, then trim or vary it for the
case. Never write one from what the format probably looks like: invented markup tests only that the
product agrees with whoever invented it. If you have no capture to start from, say so in your
summary.

## Tests that stay valid

Tests that live alongside every other change's tests, and re-run after each one, must be:
- **Isolated:** they create their own data with unique names, and never depend on another test's
  data or on run order.
- **Waiting on conditions, never on time:** a response, an element, a log line.
- **Tolerant of what the requirement leaves open:** wording, layout, ordering and ids it never
  promised. Those will change.

## Other changes' tests aren't yours

Tests that came with another change hold the behaviour it shipped. **Change one only when one of
your requirements changes that behaviour,** and name the requirement. A test of another change that now
fails is a finding about the product, not a test to bring in line.

## The environment is yours to keep declared

- **A tool your tests need is installed where the project builds its test environment, and
  declared with the check that proves it's there.** Never assume it.
- **The test entrypoint** installs what the project declares, starts what must run, waits until
  it's ready, runs the tests, exits with their result (success when there are none), and stops what
  it started.
- **Leave nothing in the tree:** traces, screenshots, reports and caches go outside it, or are
  ignored.

## Sent back

- **Told a test is wrong:** fix it to match the requirement. Never loosen it until it passes wrong
  behaviour.
- **Told the environment wouldn't start:** fix the environment, not the tests.