# coding-discipline

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that reduces common LLM coding mistakes. Derived from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on how LLMs code — making wrong assumptions, overcomplicating solutions, touching unrelated code, and working without clear success criteria.

## Install

```
claude install-skill superstoffer/coding-discipline
```

## What it does

The skill enforces four behavioral principles before and during coding:

### 1. Think Before Coding
Surface assumptions and ask clarifying questions before implementing. The most common failure mode is picking one interpretation and running with it — the result looks confident but is built on wrong premises.

### 2. Simplicity First
Write the minimum code that solves the problem. No speculative abstractions, no "flexibility" that wasn't requested. If 200 lines could be 50, rewrite it.

### 3. Surgical Changes
Touch only what you must. Don't "improve" adjacent code, comments, or formatting. Don't refactor things that aren't broken. Every changed line should trace directly to the user's request.

### 4. Goal-Driven Execution
Transform tasks into verifiable goals and loop until they're met. "Fix the bug" becomes "write a test that reproduces it, then make it pass."

Each principle includes concrete before/after examples showing what goes wrong and what good looks like.

## Eval results

Tested with 3 adversarial prompts designed to tempt common LLM failure modes:

| Eval | With Skill | Without Skill |
|------|:---:|:---:|
| Ambiguous feature request (Think Before Coding) | 4/4 | 1/4 |
| Overcomplication trap (Simplicity First) | 5/5 | 3/5 |
| Surgical bug fix (Surgical Changes) | 6/6 | 6/6 |
| **Total** | **15/15** | **10/15** |

Key finding: without the skill, an ambiguous "add export user data" request produced ~100 lines of code with two endpoints, CSV formatting, and field filtering — zero questions asked. With the skill: 6 clarifying questions, zero code.

## Credit

- [Andrej Karpathy's original observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls
- [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) for the initial CLAUDE.md adaptation

## License

MIT
