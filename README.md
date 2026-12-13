# ProdReady — an AI development department

> A complete AI development department: 22 specialist agents + an orchestration skill that take high-load services from idea to production. Evidence-based acceptance, production-safe by default, stack-agnostic.

**22 specialist agent roles + an orchestration skill** that take high-load services from idea to production — and maintain the systems you already have.

Most agent collections give you a long list of personas. This one is built as a **department that works together**:

- **Clear hand-offs.** Every role knows who it gets work from, what it delivers, and where its boundaries with neighbouring roles are.
- **Evidence over claims.** "Done" means verified. `dev-qa` defaults to *NOT READY*; `dev-reviewer` tries to disprove every finding before reporting it; every deliverable lists what was **not** verified.
- **Production safety.** Agents only read production. They prepare deploy scripts, migrations and rollback plans; a human approves before anything touches prod.
- **High load by default.** Capacity math with formulas, timeouts on every call, idempotency, non-blocking migrations, load-test scenarios (peak, ×2, ×5 to failure, ×10 spike, soak), SLOs and alerting.
- **Greenfield *and* brownfield.** Roles read existing code first, follow the project's style and change it in small, reversible steps.
- **Stack- and team-agnostic.** Any language, framework and infrastructure — roles follow what the project already uses. Works for a solo developer with AI agents and for larger teams; you set the parallelism and the production rules.

## Roles

| Stage | Roles |
|---|---|
| Management | `dev-pm` |
| Architecture | `dev-architect`, `dev-ux-architect` |
| Build | `dev-backend`, `dev-frontend`, `dev-ui-designer`, `dev-fix`, `dev-legacy` |
| Data & AI | `dev-db`, `dev-data`, `dev-ai` |
| Quality | `dev-reviewer`, `dev-qa`, `dev-api-tester`, `dev-autotests`, `dev-loadtest` |
| Security | `dev-security`, `dev-auth` |
| Production | `dev-devops`, `dev-sre`, `dev-dba` |
| Docs | `dev-writer` |

The `/prodready` skill turns the main Claude Code session into the orchestrator: it runs roles in waves (intake → plan → approval → build → review & QA → load & security → deploy & ops → docs), with short routes for small fixes and features.

## Install

As a Claude Code plugin:

```
/plugin marketplace add lokmadyr/prodready
/plugin install prodready@prodready
```

Or copy manually:

```bash
cp plugins/prodready/agents/*.md ~/.claude/agents/
mkdir -p ~/.claude/skills/prodready && cp plugins/prodready/skills/prodready/SKILL.md ~/.claude/skills/prodready/
```

Restart Claude Code so the new agents are loaded.

## Configure (5 minutes, strongly recommended)

Every role has a section **🏢 Environment (customize for your team)** with placeholders: infrastructure, main language and frameworks, legacy systems you integrate with, where alerts go, business timezone, and the list of production systems agents must only read. Fill it in — the roles become much more precise.

## Use

```
/prodready Add an export of orders to CSV with filters; must handle 1M rows
```

or call a role directly: *"use dev-architect to review this design"*, *"dev-fix: the nightly sync duplicates rows"*.

## Credits

Built on ideas and practices from these MIT-licensed projects — thank you:

- [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) — the original role set this department started from
- [wshobson/agents](https://github.com/wshobson/agents)
- [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)

All role texts were substantially rewritten. Copyright notices of the MIT-licensed sources are kept in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

MIT — see [LICENSE](LICENSE).
