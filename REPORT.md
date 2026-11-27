# Assignment 4 Report

Name: Ketan Verma
Commit graded: COMMIT_SHA_HERE

Answer from your own traces. Give step numbers as `attempt 1, step 4`. Keep to the word
limits; a short answer with the right evidence earns full points.

## 1. The runs

Run `python -m agent summary` and paste its table here exactly as printed.

| Run | Tools | Judge | Stopped (per attempt) | Model calls | Tool calls | Input tokens | Output tokens | Cost | Judge verdict |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| runA | local | after | 1: done | 5 | 7 | 7628 | 450 | $0.0021 | 1: PASS |
| runB | mcp | reflexion | 1: done | 5 | 7 | 7779 | 461 | $0.0021 | 1: PASS |

## 2. A rejection is feedback (Run A, at most 100 words)

No edit was rejected in runA. The only edit, attempt 1, step 3 (`edit_file` on
discounts.py: `code.upper()` before the CODES lookup, plus an expiry check), was approved
after I read its diff (`"approved": true` in the trace). The handout asked me to reject
the first edit with a reason, and I missed that. I did not record the run again, because
that is allowed only for outside failures. So this run shows no rejection feedback: the
agent went straight to `run_tests` at attempt 1, step 4 (PASSED 4 of 4) and stopped at
step 5.

## 3. The visible tests and the judge (Run A, at most 120 words)

The last `run_tests` in runA, at attempt 1, step 4, reported "PASSED: 4 of 4 tests
passed." The judge then reported "PASSED: 6 of 6 tests passed." The judge passed
because the step 3 edit fixed more than the visible tests check. Besides upper-casing
the code for rule 2 (the failing `test_lowercase_code_works`), it added
`if today > last_day: raise ValueError` for rule 4, which no visible test covers. The
agent stopped at attempt 1, step 5 with status `done`, because the model replied
without a tool call once the tests passed.

## 4. The lessons (Run B, at most 150 words)

runB wrote no lessons, and `NOTES.md` is still empty. Attempt 1 passed the judge (6 of
6), so Reflexion had no failure to reflect on and attempt 2 never ran. Attempt 1, step 4
shows why no lesson was needed: `run_tests` returned "PASSED: 4 of 4" after the step 3
edit made the same two fixes as runA (`code.upper()` for rule 2 and the
`today > last_day` check for rule 4). The judge then passed all 6 tests, including the
rule 4 test that the visible tests do not have.

## 5. Memory grows (Run A, at most 60 words)

The first tool event, attempt 1, step 1 (`list_files`), has `input_tokens` 735. The last,
attempt 1, step 4 (`run_tests`), has 2088. The number grows because every model call
resends the whole conversation so far: the system prompt, the task, and every earlier
tool call and result. The three file reads at step 2 added most of it (803 to 1857).

## 6. MCP (at most 120 words)

From the tools/list reply in `python -m agent check-mcp`:

> run_tests: Run the project's unit tests (the files in tests/) and report the result.
> Takes no inputs. Returns "PASSED: n of n tests passed." or a first line "FAILED: k of
> n tests did not pass." followed by one line per failing test: FAIL (an assertion
> failed) or ERROR (an exception), the test name, and the last line of its error. At
> most 10 failures are listed. Run it before editing to see what fails, and after each
> edit to check the change. The tests stop after 20 seconds.

Risk: a stranger's server runs its own code on my machine with my permissions, and its
descriptions can carry prompt injection. `gate_for` denies unknown tool names, but
nothing in my agent stops the server's own code from reading my files.

## 7. The reviewer and the judge (at most 100 words)

The reviewer found no rule violations in runB's final discounts.py: all five rules hold,
with rule 4 on line 20 (`today > last_day`). It flagged gaps outside the spec: a
`datetime` for `today` raises TypeError, a `None` code raises AttributeError, whitespace
isn't stripped, and rule 4 has no visible tests. The judge also passed (6 of 6), so
neither missed something the other caught. The reviewer's extras aren't spec rules. The
read-only rule was a lock: `tools: Read, Grep, Glob` in reviewer.md means Claude Code
never gives the subagent Edit, Write or Bash.

## 8. Your agent and a vendor's agent (at most 120 words)

The fixer added one line, `code = code.upper()`, before the CODES lookup in
discounts.py. `python -m agent judge vendor` reported visible tests PASSED 4 of 4, but
the judge FAILED 1 of 6 (`test_rule_4_code_is_rejected_after_its_last_day`: ValueError
not raised). discounts.py was the only changed file; nothing in `tests/` was changed.
The fixer noticed the missing expiry check but left it, because no visible test covered
it. In runA, on the same task and fixture, my agent also added the expiry check and
passed the judge 6 of 6. In my own agent I control the stop rule (`is_stuck`) and get a
trace of every step with token counts. The fixer file cannot set either. With the
vendor's agent, setup was easier: one markdown file, with no loop or tools to write.
