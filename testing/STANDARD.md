---
domain: testing
applies_to:
  - "**/*.spec.ts"
  - "**/*.test.ts"
  - "**/*.test.js"
  - "**/*.test.mjs"
  - "**/*.test.cjs"
  - "**/*_test.py"
  - "**/test_*.py"
  - "**/__tests__/**"
  - "**/e2e/**"
  - "**/test/**"
phase: [implement, review]
task_signatures:
  - "unit test"
  - "integration test"
  - "contract test"
  - "e2e"
  - "mocking"
  - "test coverage"
summary: What to test at which level, what to mock, and how to keep tests reliable.
---

# Testing standard

What to test, at which level, and how to keep tests reliable. The `comments` standard applies
as well.

Add the file patterns your languages use to `applies_to` above.

## Rules

### Test the right thing

- **Pick the right level.** Unit-test logic that stands alone. Test a service together with its
  real dependencies. Never mock the thing you are testing.
- **Between services, test the contract.** Check the shape of what crosses the boundary. A
  small contract test often catches what a slow end-to-end test would.
- **A bug-fix test fails without the fix.** Run it against the unfixed code and see it fail. A
  test that passes either way guards nothing.
- **A test that something did not happen also shows the code ran.** "No call was made" passes
  just as well when the code stopped earlier for another reason. Check something that only the
  tested path produces.
- **Retest old callers when empty state starts filling.** If a change is the first to put data
  in a queue, cache or table, test the code that already reads it with that data there.

### Keep tests reliable

- **Every wait has a deadline.** A loop that waits for a file, a port or some output fails
  after a fixed limit, well under the test runner's own.
- **Use a fake clock for timers.** Step through a delay or a poll with your test framework's
  fake timers. Don't sleep for real.
- **Reproduce slowness with a stub.** To test a timeout, use a stand-in that is slow on
  purpose. Don't overload the machine.
- **Tests never reach real tools with side effects.** If the code under test can run a command
  that deploys, deletes or pushes, give it a stub that can't fall through to the real one. Stop
  every process the test started, even when it fails.

## Don't

- Don't mock the unit under test to make a test pass. You are then testing the mock.
- Don't fix a flaky test by running it again until it passes. Find the cause.
