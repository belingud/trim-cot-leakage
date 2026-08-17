# trim-cot-leakage

[English](README.md) | [中文](README.zh-CN.md)

A Hermes Agent skill for trimming chain-of-thought leakage: auditing and fixing prose that reads like a transcript of an AI authoring session rather than repository-facing text — dead citations (design-session ordinals, audit codes, plan-phase labels), change narration ("used to", "this PR adds"), reviewer-addressed justifications, control-flow narration, and hedged planning residue.

## Origin

Extracted from [`dsh-trim-cot-leakage`](https://github.com/deepseek-ai/deepseek-harness/tree/master/.agents/skills/dsh-trim-cot-leakage) in the DeepSeek Harness repository. Internal dependencies (dsh-prose-standard, Agent Notes, oxlint, etc.) were removed to generalize it into a standalone skill for any codebase.

## Usage

Give the skill an explicit scope (which directories/files to audit). It will:

1. **Audit read-only first**: run the recall batteries (keyword probes), then read the densest prose in scope without a pattern in hand;
2. **Judge semantically**: the probes over-match by design — every hit is judged semantically, applying the keep rules (issue references, suppression justifications, measured bounds, etc.);
3. **Fix**: restate each surviving fact as a complete proposition from the repository's vantage at HEAD, delete pure transcript residue; enumerate a passage's propositions before cutting and check the overcorrection traps;
4. **Verify**: re-run the batteries expecting only sanctioned keeps and this skill's own files; confirm every remaining citation resolves at HEAD; run the project's doc/translation/lint gates for the surfaces touched.

## Notes

- This skill is guidance, not a script: probes recall, semantics decide.
- Enumerate a passage's propositions and check the overcorrection traps in `references/examples.md` before deleting anything.
- Exclude what the repository does not author or must not rewrite: dependencies, build output, archived records, recorded fixtures/snapshots.
- Model-visible strings (prompts, tool descriptions, messages asserted in tests) are behavior — flag for a test-backed change instead of silently rewording.

## Files

- `SKILL.md` — the skill definition
- `references/examples.md` — calibration examples (leaked/fixed pairs + overcorrection traps)
- `references/recall-batteries.md` — copy-paste keyword probe commands
