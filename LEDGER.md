# Provenance Ledger

Write one entry per reviewable change or experiment, when the work is done. Use exactly
the schema in HANDOUT.md. Put the prompts you typed into AI tools in `prompts/` and name
the file in the entry's `prompts` field.

For a run, most of the entry comes straight from its trace: what the agent did and in
what order, the commands that checked it, and the result. You add what only you know:
how you reviewed it, what you rejected, and what is still uncertain.

## Worked example (not graded; leave it here and add your entries under "My entries")

This shows the level of detail expected. The commit SHAs, dates, steps and numbers are
made up, and so is the practice run.

```
## Entry 2
artifact:  agent/loop.py, run_agent, at commit 9c3a71e
tool:      Claude Code, model Claude Sonnet 5.5, 2026-11-01
prompts:   asked for the loop body from the comment above run_agent;
           prompts/loop-01.md
review:    read every line against the comment. It returned as soon as is_stuck was
           true, which skipped the tool results for the other calls in the same turn;
           moved the stuck check after the for loop as the comment says. Rejected its
           suggestion to import a framework's message classes; kept the dicts from
           core.py
checks:    pytest tests/test_loop.py: 9 passed
evidence:  HANDOUT Part 3; the comment above run_agent, steps 4 and 5
risk:      no test of mine has three tool calls in one turn

## Entry 4
artifact:  runs/try1, a practice run, agent code at commit 4b9e2d1
tool:      my agent (python -m agent run try1), anthropic claude-haiku-5-5, 2026-11-02
prompts:   the default task and BASE_SYSTEM in agent/loop.py; prompts/try1-task.md
review:    read every event in trace.jsonl. At attempt 1, steps 4 and 6, the model
           copied old_text with the read_file line numbers, and edit_file refused both
           times. At step 7 it made an edit that changed nothing the tests check, and
           at step 8 the stuck rule stopped it. I approved the step 7 edit without
           reading it closely
checks:    python -m agent check-trace try1: complete
evidence:  HANDOUT Part 1 (tool descriptions) and Part 2 (is_stuck)
risk:      one practice run; a better description may still not stop the copying
dataset:   fixture/ at commit 4b9e2d1, task "Make the tests pass."
result:    stopped stuck after 8 model calls, 14,880 input tokens, about $0.002;
           runs/try1/trace.jsonl
changed:   wrote "copy it without the line numbers" into the read_file and edit_file
           descriptions, and read every diff before approving
```

## My entries

## Entry 1
artifact:  .env setup and model prices (Part 0)
tool:      OpenAI API, model gpt-5.6-luna, 2026-11-09
prompts:   none (no AI tool used for this step)
review:    looked up the model's prices on OpenAI's GPT-5.6 Luna model page
           (https://developers.openai.com/api/docs/models/gpt-5.6-luna.md):
           $0.20 per 1M input tokens, $1.20 per 1M output tokens. The main pricing
           page now lists gpt-6-luna instead; kept gpt-5.6-luna, the handout default
checks:    python -m agent check-setup: all checks passed; tool calling works
           (143 tokens in, 13 out)
evidence:  HANDOUT Part 0
risk:      prices may change after 2026-11-09

## Entry 2
artifact:  agent/tools.py, agent/policy.py, agent/loop.py, agent/reflexion.py, server.py
           at commit 18e2588
tool:      Claude (claude.ai), model Claude Opus 5.5, 2026-11-09
prompts:   gave it the assignment text and asked it to complete the parts;
           prompts/parts1-5-claude.md
review:    read every function against the comment above it. tools.py: safe_path refuses
           absolute paths and anything that resolves outside the workspace (tried
           ../judge/acceptance_test.py and /etc/passwd; "." is allowed); read_file caps
           limit at 200 and its description says to leave out the line numbers;
           edit_file counts matches first and leaves the file unchanged on 0, 2+ or empty
           old_text (tried "the", 4 matches); format_report shows no timings, so the stuck
           rule can compare outputs. policy.py: gate_for denies tests/x.py, ./tests/x.py,
           tests\x.py and src/../tests/x.py but not testsx.py, and denies unknown tools;
           is_stuck needs FAILED + same text + at least one edit. loop.py: stuck check
           runs after the for loop, so every call in a turn gets its tool result; one
           stop event per exit; denied tools are never offered. reflexion.py: NOTES.md is
           re-read each attempt, an "error" run stops without a retry, and the lesson is
           one line of at most 600 characters. server.py: importing it does not start the
           server. No changes made; no agent framework used
checks:    pytest: 40 passed; python -m agent check-mcp: all checks passed; edge
           cases above run by hand on a copy of fixture/ (run_tests there: FAILED: 1 of 4,
           test_lowercase_code_works, ValueError: unknown code: save10)
evidence:  HANDOUT Parts 1 to 5; the comments above each function
risk:      the hidden tests check more cases than the public ones; the tool
           descriptions are untested on a real model until the recorded runs

## Entry 3
artifact:  runs/runA, agent code at commit 7a6efe3
tool:      my agent (python -m agent run runA), openai gpt-5.6-luna, 2026-11-15
prompts:   the default task and BASE_SYSTEM in agent/loop.py; prompts/runA-task.md
review:    read every event in trace.jsonl. Attempt 1, step 1 list_files; step 2 read
           discounts.py, spec.md and tests/test_discounts.py and ran run_tests in one
           turn (FAILED: 1 of 4, ValueError: unknown code: save10). It asked for
           limit=240 and read_file capped it. Step 3 made one edit: code.upper() before
           the CODES lookup, plus "if today > last_day: raise ValueError" for the expiry
           rule in spec.md. I read the diff and approved it. Mistake: the handout said to
           reject the first edit, and I approved it, so this run has no rejection. I did
           not record it again, because the rules allow that only for outside failures
checks:    python -m agent check-trace runA: complete, 9 events, 7 tool calls;
           python -m agent replay runA: matches its trace
evidence:  HANDOUT Part 6; runs/runA/trace.jsonl, attempt 1, steps 1 to 5
risk:      the rejection-as-feedback path was not tested on a real model in this run;
           the judge's 6 tests are the only check of the expiry rule
dataset:   fixture/ at commit 7a6efe3, task "Make the tests pass."
result:    stopped done after 5 model calls, 7628 input and 450 output tokens, about
           $0.0021; visible tests 4 of 4; judge PASS, 6 of 6; runs/runA/trace.jsonl
changed:   nothing in the code; next time, reject the first edit as the handout asks

## Entry 4
artifact:  runs/runB, agent code at commit 7a6efe3, tools from server.py over MCP
tool:      my agent (python -m agent run runB --tools mcp --judge), openai gpt-5.6-luna,
           2026-11-15
prompts:   the default task and BASE_SYSTEM in agent/loop.py, NOTES.md empty at start;
           prompts/runB-task.md
review:    read every event in trace.jsonl and runs/runB/server.log. Same tool order
           as runA: step 1 list_files, step 2 three read_file calls and run_tests
           (FAILED: 1 of 4), step 3 one edit with the same fix as runA (upper() and
           the expiry check), which I read and approved, step 4 run_tests PASSED 4 of
           4. The judge passed attempt 1, so no lesson was written and NOTES.md is
           still empty
checks:    python -m agent check-trace runB: complete, 9 events, 7 tool calls;
           python -m agent replay runB: matches its trace
evidence:  HANDOUT Part 4 and Part 6; runs/runB/trace.jsonl, attempt 1, steps 1 to 5
risk:      Reflexion's second attempt never ran, so lesson writing is tested only by
           pytest, not on a real model
dataset:   fixture/ at commit 7a6efe3, task "Make the tests pass."
result:    stopped done after 5 model calls, 7779 input and 461 output tokens, about
           $0.0021; visible tests 4 of 4; judge PASS, 6 of 6 at attempt 1; no lesson;
           runs/runB/trace.jsonl
changed:   nothing

## Entry 5
artifact:  runs/vendor, the fixer session, at commit 0c2256e
tool:      Claude Code v2.1.325, model Opus 5.5, subagent .claude/agents/fixer.md,
           2026-11-15
prompts:   claude --agent fixer "Make the tests pass in runs/vendor/workspace.";
           evidence/fixer.md
review:    read each permission prompt before answering. Approved its one edit to
           discounts.py (code = code.upper() before the CODES lookup) after reading
           the diff, and both of its test runs; rejected nothing. It said rule 4
           (expiry) is still not enforced and left it, because no visible test
           covers it
checks:    python -m agent judge vendor: visible tests PASSED 4 of 4; judge FAILED
           1 of 6, test_rule_4_code_is_rejected_after_its_last_day; only
           discounts.py changed, nothing in tests/; runs/vendor/judge.txt
evidence:  HANDOUT Part 7; evidence/fixer.md
risk:      the expiry rule is still broken in runs/vendor/workspace; /export saved
           the shell commands collapsed

## Entry 6
artifact:  REPORT.md
tool:      Claude (claude.ai), model Claude Opus 5.5, 2026-11-26
prompts:   asked it to draft Sections 2-8 from my traces, judge.txt and evidence files
           in the repo; prompts/report-claude.md
review:    checked every step number, token count and test result against
           runs/runA/trace.jsonl, runs/runB/trace.jsonl, runs/vendor/judge.txt and
           evidence/review.md; pasted the summary table and the check-mcp quote myself
checks:    word counts within the limits
evidence:  HANDOUT Part 8
risk:      wording is AI-drafted; facts were checked against the traces
