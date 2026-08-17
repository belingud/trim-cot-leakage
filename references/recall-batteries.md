# Recall batteries

Probes for [the taxonomy](../SKILL.md#taxonomy). Every hit needs semantic judgment — the batteries over-match by design, and they under-match by nature: a keyword probe cannot see leakage that carries no keyword. Pair them with an unpatterned read of the densest prose in scope.

## Invocation rules

- Add `--hidden --glob '!.git/**'` so dotted directories are searched; ripgrep skips them by default, and agent, CI, and tooling directories hold some of the densest unreviewed prose in a repository.
- Exclusions go last so a later include cannot re-admit them: dependencies and build output (`--glob '!vendor/**' --glob '!node_modules/**' --glob '!dist/**' --glob '!target/**'`), archived records, recorded fixtures and snapshots, and this skill's own directory — its files quote leaked wording as calibration. A change record that quotes leaked wording as evidence self-hits the same way; judge it as evidence, not usage.
- Natural-language lines carry `-i` so sentence-initial capitals hit ("This PR adds…", "Probably fine…"); the code-pattern line stays case-sensitive — `-i` would turn `\bT\d\b` and `\bP-I\b` into noise.
- A zero-hit pattern proves nothing until you have seen it match: test it against a known-positive string before trusting the negative.
- The task-code and phase-label alternatives are the one battery that never transfers verbatim. Replace them with whatever labels the project's own planning artifacts use.

## English battery

```sh
rg -n --hidden '\(decision \d|\(audit [A-Z]\d|design §|plan §|the ledger|\bP-I\b|\bW\d\b|\bT\d\b' ...
rg -n --hidden -i 'this PR|this MR|this branch|this stack|later PR|previous commit|this commit' ...
rg -n --hidden -i 'used to |no longer|previously|the old |was renamed|was moved' ...
rg -n --hidden -i '\bv1\b|this cut|\bcut \d|\btoday\b|\bfor now\b|roadmap' ...
rg -n --hidden -i 'rejected in review|review round|reviewer|as of v\d' ...
rg -n --hidden -i 'probably |should be enough|should suffice|it simply|is safe —|is safe --' ...
rg -n --hidden '§\d' ...
```

## Working-language battery

When the repository's prose language differs from the language the work was done in, probe that language's own residue. Chinese working language, English prose:

```sh
rg -n --hidden '设计稿|评审|上一?轮|旧版|老的|不再|以前|本版|遗留|私有' ...
rg -n --hidden '(^|[^a-zA-Z])端([^a-zA-Z]|$)' --glob '*.md' ...
```

Invert the direction for a translated page: search Latin-script sentences in a file whose language is otherwise CJK.

## Known false-positive families

Judged and kept in practice; expect them again:

- **Instrumental "used to"** — "the key used to sign requests" is instrumental, not temporal. The temporal form has a subject state before it ("colors used to come from…").
- **Runtime old/new** — "the old connection drains before the new one accepts" names live objects during handover, not repository states.
- **"This PR" in process docs** — documentation *about* the review workflow (contribution guides, PR templates, process notes) legitimately says "PR"; the ban is on a doc adopting one PR's vantage about the code.
- **`v1` as protocol or path segment** — `/v1/chat` endpoints and wire-format names are identifiers, not version stamps.
- **`§N` with a committed owner** — external standards (RFC 9110 §10.1.5) and committed docs that own their §-numbering stay citable by section.
- **Contrastive "actually" and noun "wait"** — ordinary English, not hedging; they surface only when you extend the battery with broader hedging patterns.
- **"Today" in generated timestamps and CLI output samples** — recorded output keeps its voice.
- **Working-language renderings of legitimate version words** — 本版本 for "this release" in a versioned-artifact context is fine; the banned indexical is the bare stamp mirroring "this cut".
- **Alternatives-considered sections** — "rejected" inside a decision record's genre slot is the sanctioned home, not review choreography.
