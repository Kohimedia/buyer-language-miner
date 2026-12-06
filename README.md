# Buyer Language Miner

Mines buyer phrases, objections, and trigger words from your own notes into a tagged, traceable phrase bank.

## What it does

Marketing drifts from how buyers actually talk. Teams write "seamless solutions" while buyers
say "susah nak trust data yang tak masuk". This skill mines the real language buyers use —
phrases, objections, trigger words — from material the user already owns, then organises it
into a phrase bank tagged by theme, segment, and source.

## When to use

**Use when:**
- Preparing messaging and wanting the buyer's own words.
- Objections recur and the team wants the pattern.
- Building a phrase bank before outreach, landing copy, or ads.
- Reviewing support or review text for pains and triggers.

**Do not use when:**
- The user wants responses to objections — use `objection-handling-playbook`.
- The user wants final copy written or translated — use `bm-content-localiser` or a writer.
- The user wants competitor positioning — use `competitor-positioning-map`.
- Material contains personal data with no basis to process — stop and check.

Trigger phrases: "what do our customers actually say", "mine our call notes for phrases", "find
the recurring objections", "apa ayat pelanggan sebenarnya guna".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/buyer-language-miner` | `.claude/skills/buyer-language-miner` |
| OpenAI Codex | `~/.agents/skills/buyer-language-miner` | `.agents/skills/buyer-language-miner` |
| OpenCode | `~/.config/opencode/skills/buyer-language-miner` | `.opencode/skills/buyer-language-miner` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/buyer-language-miner.git ~/.claude/skills/buyer-language-miner
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/buyer-language-miner.git ~/.agents/skills/buyer-language-miner
```

Older Codex builds read `~/.codex/skills/buyer-language-miner` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/buyer-language-miner.git ~/.config/opencode/skills/buyer-language-miner
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Phrase Bank Summary   [Top themes and what they mean for messaging]
## Themes                | Theme | Verbatim phrases | Count | Sources | Segment |
## Objections            | Objection (verbatim) | Frequency | Context |
## Trigger Words         [Words that signal a buying moment]
## Contradictions        [Where segments say opposite things]
## Caveats               [Sample size, single-source themes, language mix]
```

Worked example (fictional): *Kira Mudah*, a Kuala Lumpur accounting-software vendor, supplies 20
redacted call summaries. Mining surfaces the theme "double entry kerja dua kali", the objection
"nanti susah nak pindah data lama", and the trigger "audit datang bulan depan". The bank marks
one theme single-source, notes the material is mostly BM with English technical terms, and
flags that lost deals mention migration fear more than price — contradicting the team's
assumption.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 88.8) on 2026-12-06.

## Regional notes

- Malaysian buyers mix BM, English, and Manglish; preserve the original and tag the language
  rather than normalising it into textbook BM.
- Do not apply the Threads channel voice here; this is analysis, not social copy.
- Call notes and WhatsApp threads often contain personal data. Redact identifiers, confirm a
  lawful basis, minimise, and quote no named individual publicly without consent.
- Avoid themes built on protected characteristics.

**Portability notes (SEA):** language mix, privacy law, and channel norms differ by country;
keep the method and swap the local references.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
