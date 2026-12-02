# Reflection Brief — Harness Engineering Capstone

**Name:** [Your Name]
**Date:** 2026-12-02

**Environment**

- Model(s): claude-haiku-4-5-20251001 (System 1), claude models (Systems 2, 4)
- OS / Python: Linux / Python 3.13
- Approx. API spend: ~$0.14 USD (System 1 alone); total estimated $1-2

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → From `runs/20261202_070802/traces/claim_03_water_damage.jsonl`, the stop_reason sequence is: `tool_use → tool_use → tool_use → tool_use → tool_use → tool_use → end_turn` (7 turns). The file `claims_intake/loop.py` in the `run()` function (lines 103-131) decides continue-vs-stop: it continues the `while True` loop when `response.stop_reason == "tool_use"` (line 113), returns when `response.stop_reason == "end_turn"` (line 103), and raises `UnexpectedStopReason` for any other value (line 130).

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → The test `test_no_integer_literal_iteration_cap_in_loop` (lines 51-82) checks that the loop does NOT use a hardcoded integer cap like `for _ in range(10)` or `while turn < 10` as its primary stopping mechanism. If the loop used this, claim_03_water_damage (which took 7 turns) might succeed, but a complex claim requiring more turns than the cap would be prematurely truncated — the model would be forced to route/escalate before gathering enough facts, potentially misclassifying claims.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → `classify_claim` and `escalate_to_human` both deal with claim categorization. The descriptions prevent misrouting: `classify_claim` says "Call this exactly once per claim, after enough facts... If confidence is below 0.6, prefer escalate_to_human" while `escalate_to_human` says "when classification confidence is below 0.6 even after clarification." In `tools.py:285-297`, when `route_to_adjuster` is called without prior `classify_claim`, it returns a structured error `{"is_error": true, "error_category": "permanent", "is_retryable": false, "message": "classify_claim must be called before routing"}`. This tells the agent exactly what prerequisite is missing, letting it call `classify_claim` first, whereas a generic "error" string would leave the agent guessing.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → From `runs/20261202_070802/summary.md`: claim_03_water_damage took 7 turns, $0.0302 USD, 1 clarification asked. The turn count varies based on claim complexity — this claim required a clarification (turn 3 asked about the cause: plumbing vs storm vs neighbor), which added turns. Simpler claims like claim_08_minor_porch_damage took only 3 turns ($0.0136). The model adapts its turn count dynamically based on the information available, not a fixed cap.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → From `runs/20261202-075244/budget.json`: baseline_tokens=38,708, assembled_tokens=16,766, reduction_pct=56.69%. The `active` section dominates at 15,789 tokens (94% of assembled). It's kept verbatim because the active issue (payment-method update) is the ongoing conversation — the agent needs the full dialogue to understand what's been tried (multiple browser attempts, AVS_MISMATCH error), what the customer's emotional state is, and what commitments were made. Summarizing would lose critical context like the exact error code and the specific troubleshooting steps already attempted.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → The rule: **resolved issues get summarized; active issues and case facts are preserved verbatim**. From budget.json: `case_facts`=204 tokens (preserved — structured data needed for exact recall), `resolved_refund`=372 tokens (summarized from ~12k input), `resolved_subscription`=419 tokens (summarized from ~11k input), `active`=15,789 tokens (preserved verbatim). The compression_api shows refund used 12,334 input→359 output tokens. Resolved conversations become summaries because only the outcome matters; active conversations need full detail for continuity.

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → Comparing the files: `eval.jsonl` shows 6/6 questions passed. `eval_control.jsonl` shows Q6 failed: "What is the structured status of the payment-method update issue?" — expected "in_progress", but model answered "# Unknown" because without the case_facts block containing `payment_update_status: in_progress`, it couldn't find the exact status token. This proves the case_facts block is essential — it provides the structured data the model needs for precise recall. The control stripped case_facts and Q6 immediately regressed.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
   → From `.claude/rules/api.md` lines 1-5:
   ```yaml
   ---
   description: Conventions for Node.js API handlers
   paths:
     - "src/api/**/*"
   ---
   ```
   This is better than directory-level CLAUDE.md because cross-cutting conventions (like test conventions in `.claude/rules/tests.md` matching `**/*.test.{ts,tsx}`) apply wherever matching files exist — tests are co-located with source throughout the repo, not confined to one directory. A `tests/CLAUDE.md` would miss `src/components/Foo.test.tsx`.

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → From `.claude/skills/deploy-check/SKILL.md` lines 4-16:
   ```yaml
   context: fork
   allowed-tools:
     - Read
     - Grep
     - Glob
     - Bash(git status:*)
     - Bash(git diff:*)
     ...
   ```
   Running forked keeps verbose intermediate output (file lists, diffs, check traces) out of the main session — only the structured pass/fail summary returns. Read-only tools prevent accidental writes during checks. Without fork, megabytes of `git status` and diff output would pollute the main conversation context. Without read-only restriction, a buggy check could accidentally modify files.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → **Project-level** (committed to git, shared with team): `./CLAUDE.md`, `.claude/rules/api.md`, `.claude/skills/deploy-check/SKILL.md` — these define team conventions. **User-level** (in `~/.claude/`, not shared): personal preferences like a custom commit-message style or a personal `/morning` summary command. The CLAUDE.md explicitly states: "If something would only matter to you... put it under `~/.claude/`. Anything the whole team should agree on goes here in `./CLAUDE.md`."

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → The indexed query is `defects_since(since_ts, limit=50)` in `warm.py:75-86` which uses `SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?` with index `idx_defects_ts` on the `ts` column. The model only sees defects newer than its last checkpoint — not the full 28KB warm.sqlite history. This keeps prompt size bounded: if 1000 historical defects existed, sending all of them would explode context. The SQL filter + LIMIT 50 pushes filtering to the database layer, returning only what's actionable.

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → From `recovery.py`: `STALE_RESUME_THRESHOLD_MINUTES = 30`. The `decide()` function (lines 21-29) returns "resume" if the last step was ≤30 minutes ago, otherwise "fresh". A fresh start with injected summary is more reliable because: (1) a stale partial run may have accumulated confused state or dead-end reasoning, (2) model context may have drifted from current reality, (3) a clean prompt with the summary of what was already found avoids propagating earlier mistakes. The 30-minute threshold (~1/16 of an 8-hour shift) means a resume is still on the same shift's working set.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → `hot_state.json` is 643 bytes (well under 5KB limit). The budget matters because this system runs indefinitely across shifts — if state grew unboundedly (e.g., appending every defect hash seen), after a year it could become megabytes. The small state design ensures: (1) fast load/save, (2) the state fits in model context if needed, (3) no accumulating technical debt. The `recent_defect_hashes` array is bounded, `current_shift_summary` is overwritten not appended, and `active_alerts` are pruned.

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model: The Claude API calls themselves — in System 1's `loop.py:72-78` calling `client.messages.create()`, the model reasons about claims and decides which tool to call.
    → Harness: System 1's `tools.py` defining the 7-tool schema with structured error handling (lines 198-206), and System 2's context assembly that compresses 38K→16K tokens in `budget.json`.
    → Orchestration: System 4's `recovery.py` deciding resume-vs-fresh across shift boundaries, and the `warm.py` SQLite layer that filters defects before they reach the model.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → **Deterministic (code):** In `tools.py:286-287`, `if session.terminal_called: return _err(...)` prevents calling `route_to_adjuster` twice — this is enforced in code, not prompt. In System 3, `allowed-tools: [Read, Grep, Glob, Bash(git status:*)]` enforces read-only. **Prompt-guided:** System 1's tool descriptions guide when to escalate ("confidence is below 0.6, prefer escalate_to_human"). Code enforcement is right for invariants that must never be violated (double-terminal, write-safety). Prompt guidance is right for judgment calls (confidence thresholds) where the model should reason.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → System 2 manages intra-session context: 38,708 baseline tokens → 16,766 assembled (56.69% reduction in `budget.json`). It summarizes resolved issues to fit one long conversation in context. System 4 manages cross-session context: `hot_state.json` at 643 bytes carries only essential state between shifts; warm.sqlite holds 28KB of history but queries filter it (`defects_since` with LIMIT 50). **Same principle:** never send the model more than it needs. **Different mechanism:** System 2 compresses within a session via summarization; System 4 compresses across sessions via tiered storage (hot/warm) and SQL filtering.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → `test_antipatterns.py:test_stop_reason_is_loop_control` guarantees the loop terminates on `stop_reason`, not a hardcoded cap. A single successful run (like claim_03 with 7 turns) wouldn't reveal that the loop would fail if a claim needed 15 turns — the test uses AST analysis to verify the structural property. This matters before shipping because production will see edge cases: a complex multi-party liability claim might need 20 turns, and a hardcoded cap would truncate it, causing misrouting.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → **System 1 (Claims Intake):** Blast radius = one claim processed incorrectly (misrouted or wrongly escalated). The claim affects one policyholder, not the whole queue. Kill switches: (1) `Budget` in `loop.py:70` raises `BudgetExceeded` if token/time limits are hit, (2) terminal tools (`route_to_adjuster`, `escalate_to_human`) can only be called once per claim (enforced in code at `tools.py:286`), (3) unexpected `stop_reason` raises `UnexpectedStopReason` (line 130). State is per-claim (`ClaimSession`), so a misbehaving claim doesn't corrupt other claims. The escalation queue provides human review for edge cases.

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → System 1 pins `anthropic==0.39.0` while System 2 pins `anthropic==0.69.0` (visible in each system's `pyproject.toml`). Initially tried using a single shared venv and got import errors from API changes between versions — the `messages.create()` response shape differs. Fixed by following the README's advice to use separate venvs per system: `python -m venv .venv && source .venv/bin/activate && pip install -e ".[dev]"` in each solution directory. Verified by running `pip show anthropic` in each venv to confirm isolated versions.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → System 1's `request_clarification` tool (in `tools.py:107-127`) has no explicit limit on how many times it can be called. In `claim_03_water_damage.jsonl`, only 1 clarification was needed (turn 3), but nothing prevents the model from asking 10 clarifications on an ambiguous claim, frustrating the claimant and burning tokens. I'd add a `clarifications_remaining` counter to `ClaimSession` and have the tool return a structured error `{"is_error": true, "message": "max clarifications reached, must escalate or classify"}` after 2-3 attempts, forcing the agent toward a terminal action instead of endless questioning.
