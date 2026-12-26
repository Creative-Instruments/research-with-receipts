# Research With Receipts

Research With Receipts is a Creative Instruments plugin for readable, source-verified public-web research. It supports quick checks, standard briefs, and deep reports, with citations beside the claims they support.

## Install

### Claude Code

In Claude Code, run:

```text
/plugin marketplace add Creative-Instruments/research-with-receipts
/plugin install research-with-receipts@research-with-receipts
```

### Codex

In a terminal, run:

```bash
codex plugin marketplace add Creative-Instruments/research-with-receipts
codex plugin add research-with-receipts@research-with-receipts
```

### Claude Cowork or manual install

Open [GitHub Releases](https://github.com/Creative-Instruments/research-with-receipts/releases) and download `research-with-receipts.zip`. In Claude Cowork, upload the ZIP through the skill settings. For manual installation in Claude Code or Codex, extract the ZIP and copy the enclosed `research-with-receipts` folder into `~/.claude/skills/` or `~/.agents/skills/`, respectively. Restart or refresh the host to discover the skill.

## What it does

- Opens and checks every cited page.
- Prefers applicable primary or authoritative sources.
- Distinguishes sourced facts from inference, estimates, anecdotes, and uncertainty.
- Escalates to another available browser route before treating an identified original source as inaccessible.
- Prevents repeated coverage of one underlying study from masquerading as independent corroboration.
- Produces reports shaped around the user's purpose: themes, chronology, comparisons, cases, practices, findings, recommendations, or direct questions.
- States `No adequate source found` when public evidence cannot support a requested claim.

## Included skills

- `research-with-receipts` — adaptive public-web research with claim-adjacent, parenthetical receipts.

Requires an agent host with live web search, page retrieval, filesystem access, and Python 3. Bundled validators use only the Python standard library. The skill needs no API keys of its own; host subscriptions and web-tool access are separate. Browser automation and parallel agents are optional capabilities.

Try: “Use Research With Receipts to compare these three options using current public evidence.” Choose a Quick scan, Standard brief, or Deep report when prompted.

The validators check source records, citation formatting, and report structure. They cannot prove that a source is truthful or that it supports a claim; the researching agent must inspect the evidence.

## Local testing

Validate the skill and plugin:

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py skills/research-with-receipts
claude plugin validate .
bash tests/run-fixtures.sh
bash tests/run-source-gate-fixtures.sh
```

Test in Claude Code for one session without installing it globally:

```bash
claude --plugin-dir /absolute/path/to/research-with-receipts
```

For agent-based testing, give the evaluator the absolute path to `skills/research-with-receipts/SKILL.md`. Do not symlink this repository into a maintainer's active skill directory.

## Repository layout

```text
research-with-receipts/
  .claude-plugin/marketplace.json
  .claude-plugin/plugin.json
  .codex-plugin/plugin.json
  skills/research-with-receipts/
  evals/
  tests/
```

## Build release packages

Run `python3 scripts/package_plugin.py` to create deterministic, versioned ZIPs and stable download aliases in `dist/`, plus `SHA256SUMS.txt`. Packages include the runtime and MIT license. Reusable tests and build tooling stay in the repository. Internal planning notes and evaluation run history are excluded from public source.

## License

[MIT](LICENSE). See the license for the original copyright notice.
