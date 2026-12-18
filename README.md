# Gstack

My working set of 16 skills for Claude Code and Codex. I use them in T3 Code to pick up interrupted work, verify changes in a running app and decide what is ready to merge.

A question I kept asking was *Did we actually ship this?* A working local build, a green check, a merged PR and a live release are four different answers. Gstack keeps them separate.

## Try one skill

Start with [catch-up](skills/catch-up/SKILL.md). It reads the current state and stops after a short briefing.

```sh
npx skills add GaetanVDB07/Gstack --skill catch-up
```

Choose the target agent and scope when prompted. To inspect the collection first, clone the repo and open the skill folders.

```sh
git clone https://github.com/GaetanVDB07/Gstack.git
cd Gstack
```

For manual installation, copy a whole skill folder into `~/.claude/skills/` or `~/.codex/skills/`. Check for an existing skill of the same name first. Keep support files and license notices together. Start a fresh session and invoke the skill by name, for example `/catch-up` in Claude Code or `$catch-up` in Codex.

> Catch me up on this branch. Is anyone else working on the same files? What has actually been verified, and what decision is left?

## From change to release

| Skill | When I reach for it |
| --- | --- |
| [catch-up](skills/catch-up/SKILL.md) | Resume a thread, identify overlapping work and decide whether to continue. |
| [blast-radius](skills/blast-radius/SKILL.md) | Identify the assumption that makes a small diff safe and try to disprove it. |
| [runtime-verify](skills/runtime-verify/SKILL.md) | Reproduce the user journey with isolated data and check the result after reload. |
| [file-pr](skills/file-pr/SKILL.md) | Explain the problem and show the evidence in a PR. A request for text stays local. |
| [babysit-pr](skills/babysit-pr/SKILL.md) | Follow CI and reviews, distinguish failures from noise and report blockers. |
| [pr-approval](skills/pr-approval/SKILL.md) | Bind a human approval to a reviewed commit. A new push invalidates the approval. |

**Example.** A CSV import appears to work. Use blast-radius to ask what a second upload would do. Use runtime-verify to replay it, reload the page and check a second account. Give the reviewer the observed totals and the commit tested. If the branch changes, repeat the affected check before asking for approval.

## Improve the next session

| Skill | Question it answers |
| --- | --- |
| [retro](skills/retro/SKILL.md) | Where did this session lose time or spend unnecessary CI minutes? |
| [reflect](skills/reflect/SKILL.md) | What should change in an existing skill after this session? |
| [correct](skills/correct/SKILL.md) | How can we prevent a repeated mistake in the codebase? |
| [automate-me](skills/automate-me/SKILL.md) | Which habits recur across authorized sessions and deserve a reusable workflow? |
| [writing-for-agents](skills/writing-for-agents/SKILL.md) | Where should a rule live so an agent sees it at the right moment? |

## Research and operations

| Skill | Output |
| --- | --- |
| [research](skills/research/SKILL.md) | A local note with sources beside the claims they support. |
| [to-questionnaire](skills/to-questionnaire/SKILL.md) | A questionnaire or interview guide focused on what the recipient can answer. |
| [server-health](skills/server-health/SKILL.md) | A read-only report separating observed health, unknowns and next actions. |
| [hex](skills/hex/SKILL.md) | Recover a dictated prompt, trace meeting decisions to timestamps or turn a narrated screen capture into a bug report. |
| [signing-preflight](skills/signing-preflight/SKILL.md) | A document and recipient checklist before a human signs. |

### Using Hex

Install the [Hex app](https://anoma.ly/hex/) on the machine with your recordings. Check `hex --version` there. The skill is a single guide and works independently of the optional Hex skills. It does not configure recording or connect an MCP server.

> Use Hex to find the point where we discussed the release date in yesterday's call. Separate confirmed dates from suggestions and cite the timestamps.

## Requirements and boundaries

Most skills are Markdown instructions. Available tools, explicit invocation and access depend on the client. Review each skill before use. Instructions alone cannot enforce permissions.

- T3 integrations use the host's thread and PR tools. Outside T3, the optional [PR watcher](skills/babysit-pr/scripts/pr-wait) requires Python 3.10+ and an authenticated GitHub CLI. It stores watch state locally. Run `python skills/babysit-pr/scripts/pr-wait --help` for options.
- Use only authorized history and infrastructure. Keep private evidence, recordings and credentials outside the repository. Supply your own test fixtures and connection settings.
- This is a curated public snapshot. The four portable workflows omit private deployment, signing, backup and approval integrations. The repository contains no personal agent configuration or chat exports.

## Credits and licensing

Four workflows are my own public versions: runtime-verify, pr-approval, server-health and signing-preflight. The other twelve build on the following work.

| Author and pinned source | Skills |
| --- | --- |
| [Matt Pocock](https://github.com/mattpocock/skills/tree/61703f8f71d668e40369940cc95e0d758d02e67b/skills) | research, retro, to-questionnaire, writing-for-agents |
| [Theo Browne](https://github.com/t3dotgg/tstack/tree/b4260d887cf22bd26617cdf86847138577d46414/skills) | catch-up, file-pr, babysit-pr |
| [Lauren Tan](https://github.com/cursor/plugins/tree/21fd23b108e61ccfbc99f48a07a3168dbec8e052/pstack) | automate-me, blast-radius, correct, reflect |
| [Hex by Christopher Langton](https://github.com/anomalyco/hex/tree/9ea101099afb4d017c28bac7cd1d3dd236418c56/skills/hex) | hex |

Each adapted folder includes the upstream MIT notice. Changes include read-only catch-up, explicit approval boundaries, cross-client instructions and Windows support for the PR watcher. Gstack is available under the [MIT License](LICENSE). Please retain the original copyright and license notices when redistributing adapted skills.
