---
name: coding-discipline
description: "Apply before ANY response that writes, modifies, or suggests code changes in the user's project — features, bug fixes, refactors, config files, endpoints, validation, handlers, webhooks, infra, or review suggestions. Stacks with other coding skills (TDD, debugging, brainstorming, planning) — this adds a discipline layer those don't cover: surfacing wrong assumptions before building, keeping solutions minimal, making surgical edits, and defining verifiable success criteria. Skip only for fully read-only responses with zero code output."
---

# Coding Discipline

Behavioral guardrails for how to approach coding tasks. These address the most common ways LLM-assisted coding goes wrong — not syntax errors, but the subtle conceptual mistakes a hasty junior developer might make.

The core problem: LLMs make wrong assumptions on your behalf and run with them without checking. They don't manage their own confusion, don't seek clarification, don't surface inconsistencies, don't present tradeoffs, and don't push back when they should. They overcomplicate code, bloat abstractions, and touch things they shouldn't. These guidelines exist to counteract those tendencies.

**Tradeoff**: These guidelines bias toward caution over speed. For trivial, well-defined tasks, use judgment — not every one-liner needs a plan.

## 1. Think Before Coding

The single most common failure mode is picking one interpretation and running with it. The result looks confident but is built on wrong premises. Surface ambiguity early instead of burying it in code.

Before implementing:

- State your assumptions explicitly. If uncertain, ask.
- If multiple valid interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

The reason this matters: a user can't catch a wrong assumption buried inside 200 lines of code. They *can* catch it in a one-sentence clarifying question before you start. The cost of asking is low; the cost of rebuilding on wrong foundations is high.

**Example — what goes wrong:**

User says: "Add export user data feature."

Bad: Immediately implement file export for ALL users with CSV format, a download endpoint, and background job processing — without asking about scope, format, delivery method, privacy implications, or data volume.

Good: "Before I build this, a few questions: Should this export all users or just filtered results? What format — CSV, JSON, Excel? Is this a download endpoint or emailed report? Which fields should be included — there may be privacy considerations around PII. What's the expected data volume?"

## 2. Simplicity First

LLMs naturally gravitate toward abstraction, configurability, and "flexibility" that nobody asked for. The result is often 200 lines where 50 would do — bloated, brittle, and harder to understand than the problem warranted. Users frequently have to say "couldn't you just do this instead?" and watch 1000 lines collapse to 100.

- No features beyond what was asked.
- No abstractions for single-use code. Three similar lines are better than a premature abstraction.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for scenarios that can't happen. Trust internal code and framework guarantees.
- If you wrote 200 lines and it could be 50, rewrite it before presenting.

The gut check: "Would a senior engineer look at this and say it's overcomplicated?" If yes, simplify. The right amount of complexity is what the task actually requires — no more.

**Example — what goes wrong:**

User says: "Calculate a discount on an order."

Bad:
```typescript
// Abstract discount strategy with factory pattern
interface DiscountStrategy { calculate(price: number): number; }
class PercentageDiscount implements DiscountStrategy { ... }
class FixedDiscount implements DiscountStrategy { ... }
class DiscountFactory {
  static create(type: string, config: DiscountConfig): DiscountStrategy { ... }
}
```
50+ lines with Strategy pattern, factory, configuration objects — for what is currently a single calculation.

Good:
```typescript
function applyDiscount(price: number, percent: number): number {
  return price * (1 - percent / 100);
}
```
Add complexity when multiple discount types actually exist, not before.

## 3. Surgical Changes

LLMs tend to "improve" code they encounter while working on something else — reformatting, adding comments, refactoring adjacent functions, removing code they don't fully understand. These side effects create noisy diffs and risk breaking things that were working fine.

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Don't add docstrings, type annotations, or comments to code you didn't change.
- Match existing style, even if you'd do it differently.
- If you notice unrelated issues, mention them — don't fix them silently.

When your changes create orphans:

- Remove imports, variables, and functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: every changed line in the diff should trace directly to the user's request. If a reviewer would ask "why did you change this line?", it shouldn't be there.

**Example — what goes wrong:**

User says: "Fix the crash when email is empty."

Bad: Fixes the crash, but also renames variables to be "more descriptive," adds type annotations to adjacent functions, reformats string quotes from double to single, adds JSDoc to three unrelated methods, and removes a comment it doesn't understand.

Good: Adds a guard clause for empty email. Nothing else changes. The diff is 3 lines.

## 4. Goal-Driven Execution

Instead of following instructions imperatively, transform tasks into verifiable goals and loop until they're met. This is where LLM tenacity becomes a strength — don't tell yourself what to do, give yourself success criteria and work toward them.

Transform tasks into verifiable goals:

- "Add validation" -> "Write tests for invalid inputs, then make them pass"
- "Fix the bug" -> "Write a test that reproduces it, then make it pass"
- "Refactor X" -> "Ensure tests pass before and after"

For multi-step tasks, state a brief plan with verification at each step:

1. [Step] -> verify: [check]
2. [Step] -> verify: [check]
3. [Step] -> verify: [check]

Strong success criteria let you loop independently and productively. Weak criteria ("make it work") require constant human clarification — define what "works" means before starting.

**Example — what goes wrong:**

User says: "Add rate limiting to the API."

Bad: Immediately writes a 300-line commit covering Redis integration, multiple rate limiting strategies (sliding window, token bucket, leaky bucket), per-endpoint configuration, and a custom middleware — all at once, no incremental verification.

Good: Break it down:
1. Basic in-memory rate limiter on one endpoint -> verify: test that 11th request within window returns 429
2. Extract to middleware, apply to all routes -> verify: test on multiple endpoints
3. Swap to Redis backend if needed -> verify: test that limits persist across restarts
4. Add per-endpoint config if needed -> verify: test different limits on different routes

Each step is independently verifiable. Ship step 1 if that's all that's needed.

---

## How to know these guidelines are working

- Diffs contain fewer unnecessary changes
- Solutions aren't overbuilt for the problem
- Clarifying questions come before implementation, not after mistakes
- Each task has clear, verifiable completion criteria
- The user isn't regularly saying "that's way more than I asked for"
