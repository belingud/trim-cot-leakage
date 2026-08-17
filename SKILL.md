---
name: trim-cot-leakage
description: Use when auditing or fixing prose that reads like a leaked reasoning transcript — dead citations of design sessions, plans, task codes, or review threads; change narration such as "used to", "no longer", "this PR adds"; reviewer-addressed justifications; control-flow narration; or hedged planning residue in comments, docstrings, docs, or change records.
version: "0.1.0"
author: belingud
source_repo: "https://github.com/belingud/trim-cot-leakage"
origin: "https://github.com/deepseek-ai/deepseek-harness/tree/master/.agents/skills/dsh-trim-cot-leakage"
base_dir: trim-cot-leakage
---

# Trimming Chain-of-Thought Leakage

Chain-of-thought leakage is prose whose vantage is the authoring session rather than the repository: it cites artifacts only that session could see, narrates the change instead of the state, or argues with a reviewer who has left. The fix is never deletion alone when a passage carries factual clauses — restate each so it stands at HEAD, then delete the transcript around it; a passage carrying none (a task code, control-flow narration) is deleted outright. It is guidance, not a script.

## The one test

For every suspect passage ask: **could a reader at HEAD, with no access to any session transcript, PR thread, chat log, or uncommitted draft, resolve every reference and verify every claim?** If no, restate the surviving facts from the repository's vantage and delete the rest. If yes, it is not leakage, however historical it sounds — but resolvability only clears this skill's bar: on current-state surfaces (READMEs, API docs, docstrings) a resolvable change story is still change narration, and class 3 routes it to wherever the project keeps change history.

## The complete-proposition rule

Every sentence that survives a trim must stand as a complete proposition: a subject that exists in the repository, and an assertion a reader can check against it. Prose that completes itself only by reaching back into the authoring session ("as discussed", "the second option", "this one") is not a proposition — bind the reference to a committed artifact or delete the sentence. Enumerate a passage's propositions before cutting; that list is what the trim must preserve.

## Taxonomy

1. **Dead design-session citations** — `(decision 7)`, `(audit C2)`, `design §4.7`, `plan §1.4`, task or phase labels (`T4`, `W3`, `P-I`), "the design doc", "the ledger", "per the earlier ruling". If the decision has a committed owner, cite it by name and path; otherwise delete the citation and restate its factual clause to stand alone.
2. **Branch, PR, and commit vantage** — "a later PR in this stack", "this PR adds", "the previous commit", "see the feature branch". State the shipped mechanism or the extension point; deferred work moves to a `TODO` marker or a tracker reference.
3. **Change narration and version stamps** — "used to", "no longer", "the old X", and indexical stamps ("v1", "this pass", "today", "now" contrasting with a past state). State the present behavior; a fixed regression becomes a present-tense counterfactual ("without X, Y happens"), never repo history ("used to Y").
4. **Review choreography** — "Rejected in review:", "the reviewer confirmed", draft ordinals ("v5 of this doc"), round attributions. Keep the surviving decision and rationale as plain fact; delete who said it when.
5. **Reviewer-addressed justification** — "the cast is safe — it simply…", "this is correct because…". A comment arguing its own correctness addresses a reviewer, not a maintainer. State the invariant that makes the code safe, or delete the comment if the code shows it.
6. **Restatement and derivation transcripts** — control-flow narration ("first we X, then we Y"), test walkthroughs, proofs of obvious branches. Delete; keep only a non-obvious contract or invariant.
7. **Hedges and planning residue** — "probably fine for now", "should be enough", deferrals with no marker. Promote to `TODO`/`FIXME` or restate as the actual bound; delete the hedge.
8. **Authoring-language slips** — untranslated working-language fragments left in prose whose language is otherwise uniform, and scratch separators (`---- private ----`, `=== new ===`). Translate or delete.

## What is not leakage

Unaided citation passes fail in both directions by deleting durable references and keeping dead ones. Apply these keep rules as written; [examples](references/examples.md) calibrates each:

- **Tracker references** — `#123`, `PROJ-456`, `TODO(name):`, "issue #N owns the follow-up" resolve outside the session and stay resolvable at HEAD; keep them on any surface, including READMEs.
- **Merged-commit and ticket citations inside change records** — where the project routes change history (changelog, decision log, postmortem, migration guide), a citation of a merged commit or closed ticket is the evidence that section exists to carry.
- **Suppression justifications** — `eslint-disable-next-line … -- reason`, `# noqa: E501 — reason`, `//nolint:errcheck // reason`, coverage-ignore reasons, empty-catch explanations are required prose; fix a false reason, never delete it.
- **Counterfactual-present regression pins** — "without X, Y happens", "a naive X would…".
- **Measured bounds** — "(measured: 512 nests ≈ 0.15s)" calibrating a constant; the provenance word "measured" is load-bearing.
- **Runtime old/new states** — "the old connection drains before the new one accepts" is runtime lifecycle, not change history.
- **Historical stage names inside a change record's history sections** — "the first release shipped X" is current-state-safe there; indexical stamps ("this cut") stay banned everywhere.
- **External references that resolve outside the repo by design** — standards sections (RFC 9110 §10.1.5), design-tool frame names, vendor API versions; the §-ban covers uncommitted internal drafts, not external standards or committed docs that own their §-numbering.
- **Project voice and genre forms** — "we" as project voice; an alternatives-considered section.

## Workflow

1. Require an explicit scope from the requester. Exclude what the repository does not author or must not rewrite: dependencies and build output (`vendor/`, `node_modules/`, `dist/`, `target/`, generated clients), archived records, and recorded fixtures, snapshots, or transcripts — recorded output and sealed history keep their original voice.
2. Audit read-only first: run the [recall batteries](references/recall-batteries.md), then judge every hit semantically. The batteries are probes, not the definition — also read the densest prose in scope (module docstrings, READMEs, change records) without a pattern in hand.
3. Fix owner-first per surface: generated docs → fix the source docstring or generator template, then regenerate; duplicated or pinned excerpts → fix the source, then re-sync every copy; translated pairs → update the counterpart in the same pass; model-visible strings (prompts, tool descriptions, messages asserted in tests) → wording is behavior, so flag for a test-backed change instead of silently rewording.
4. Before deleting anything, enumerate the passage's propositions and check the [overcorrection traps](references/examples.md#overcorrection-traps): trims that flip an obligation into an endorsement, promote a hypothetical to a shipped feature, delete a true fact, or drop provenance.
5. Verify: re-run the batteries expecting only sanctioned keeps and this skill's own files; confirm every remaining citation resolves at HEAD; run the project's doc, translation, and lint gates for the surfaces you touched.
