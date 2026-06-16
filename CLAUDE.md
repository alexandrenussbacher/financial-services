# BRG IR Intelligence — Financial Services Plugins

Fork de `anthropics/financial-services` customizado para **Investor Relations no mercado brasileiro** pela **BRG Capital**.

O upstream da Anthropic entrega plugins e templates de Claude Managed Agent (CMA) para serviços financeiros (mercado americano: SEC, GAAP). Este fork **adiciona** uma camada de IR para o Brasil (CVM, B3, ANBIMA, IFRS local) e mantém todo o conteúdo original.

> Comandos rápidos BRG: `/earnings` · `/roadshow` · `/fato-relevante` · `/qa-prep`

---

## Adições deste fork (BRG) vs. upstream Anthropic

Apenas dois componentes são novos neste fork; o restante vem do upstream:

| Componente | Tipo | Caminho |
|------------|------|---------|
| `investor-relations` | vertical-plugin (comandos + skills) | `plugins/vertical-plugins/investor-relations/` |
| `ir-roadshow-agent` | agent-plugin + cookbook CMA | `plugins/agent-plugins/ir-roadshow-agent/` · `managed-agent-cookbooks/ir-roadshow-agent/` |

Diferenciais vs. templates originais: contexto regulatório brasileiro (CVM 358 fato relevante, CVM 480 formulário de referência, ANBIMA), terminologia local (CDI, SELIC, NTN-B, DI futuro), perfis de investidor local (fundos como Verde/SPX/Kapitalo, family offices SP/RJ, estrangeiros com mandato EM) e compliance automático de fatos relevantes. O `ir-roadshow-agent` orquestra três subagentes: `narrative-writer`, `qa-simulator`, `briefing-writer`.

### Comandos BRG IR (`investor-relations` vertical)

| Comando | O que faz |
|---------|-----------|
| `/earnings [ticker]` | Analisa earnings call ou release de resultados de empresa brasileira |
| `/roadshow [empresa] [tipo] [investidor]` | Prepara pacote completo de roadshow |
| `/fato-relevante` | Analisa comunicado CVM sob ótica do investidor institucional |
| `/qa-prep [empresa] [contexto]` | Simula escrutínio de analistas para preparar o management |

> Nota: `equity-research` (upstream) também define `/earnings`. Quando houver colisão, use o namespace do plugin: `/investor-relations:earnings`.

---

Cowork plugins and Claude Managed Agent templates for financial services. Each named agent ships two ways from **one source**: as an installable Claude Code plugin (`agent-plugins/`) and as a deployable CMA cookbook (`managed-agent-cookbooks/`).

## Repository Structure

```
├── .claude-plugin/
│   └── marketplace.json             #   marketplace manifest — registers every plugin + its source path
├── plugins/
│   ├── agent-plugins/               #   11 named agents — one self-contained plugin each
│   │   └── <slug>/
│   │       ├── .claude-plugin/plugin.json
│   │       ├── agents/<slug>.md     #   ← canonical system prompt (one source, two wrappers)
│   │       └── skills/              #   ← bundled copies, synced from vertical-plugins/
│   ├── vertical-plugins/            #   8 FSI verticals — skill SOURCES, commands, MCPs
│   │   └── <vertical>/
│   │       ├── .claude-plugin/plugin.json
│   │       ├── commands/*.md
│   │       ├── skills/<name>/SKILL.md
│   │       └── .mcp.json
│   └── partner-built/               #   partner plugins (lseg, spglobal)
├── managed-agent-cookbooks/         #   CMA cookbooks (one dir per named agent — mirrors agent-plugins/)
│   └── <slug>/
│       ├── agent.yaml               #   system + skills → ../../plugins/agent-plugins/<slug>/...
│       ├── subagents/*.yaml         #   depth-1 leaf workers
│       ├── steering-examples.json
│       └── README.md                #   security tier + handoff notes
├── claude-for-msft-365-install/     #   admin tooling for the Microsoft 365 add-in (separate from FSI plugins)
├── .github/workflows/               #   plugin-validate · secret-scan · version-bump
└── scripts/                         #   check.py, validate.py, orchestrate.py, sync-agent-skills.py,
                                     #   version_bump.py, deploy-managed-agent.sh, test-cookbooks.sh
```

### Plugin inventory

- **Verticals (8):** `equity-research`, `financial-analysis`, `fund-admin`, `investment-banking`, `investor-relations` *(BRG)*, `operations`, `private-equity`, `wealth-management`
- **Named agents (11):** `earnings-reviewer`, `gl-reconciler`, `ir-roadshow-agent` *(BRG)*, `kyc-screener`, `market-researcher`, `meeting-prep-agent`, `model-builder`, `month-end-closer`, `pitch-agent`, `statement-auditor`, `valuation-reviewer`
- **Partner-built (2):** `lseg`, `spglobal`

Every named agent has a matching directory in **both** `plugins/agent-plugins/` and `managed-agent-cookbooks/`.

## The "one source, two wrappers" rule

A named agent's behavior is authored **once** and surfaced two ways:

1. **System prompt** lives in `plugins/agent-plugins/<slug>/agents/<slug>.md`. The CMA cookbook's `agent.yaml` references it via `system.file`.
2. **Skills** are authored in `plugins/vertical-plugins/<vertical>/skills/` (the source of truth) and **vendored** into `plugins/agent-plugins/<slug>/skills/` as copies.

⚠️ **Edit skills in `vertical-plugins/`**, then run `python3 scripts/sync-agent-skills.py` to propagate the copies into the agent bundles. Editing the bundled copy directly will be flagged as drift by `check.py`.

## Validation & pre-commit (run before committing)

```bash
python3 scripts/check.py        # lint every manifest + verify cross-references + detect skill drift
```

`check.py`:
- Lints every `plugin.json` / `agent.yaml` / `marketplace.json` and verifies all `system.file`, `skills.path`, and `callable_agents.manifest` references resolve.
- **Fails if any `agent-plugins/<slug>/skills/` copy has drifted** from its `vertical-plugins/` source.
- Self-installs a `pre-commit` hook via `git config core.hooksPath .githooks` (no Husky/Node).

The pre-commit hook patch-bumps any changed plugin's `.claude-plugin/plugin.json` `version` so a branch ends up **exactly one patch ahead of `main`** (bumped once per branch, not per commit — a plugin's `version` gates update delivery to already-installed users). The `version-bump` GitHub Action enforces the same rule on PRs as a backstop. Bump logic lives in `scripts/version_bump.py`. Bypass a single commit with `git commit --no-verify`.

## Scripts

| Script | Purpose |
|--------|---------|
| `check.py` | Manifest lint, cross-reference check, skill-drift detection; installs pre-commit hook |
| `sync-agent-skills.py` | Re-vendor each agent plugin's bundled skills from the `vertical-plugins/` source |
| `version_bump.py` | Single source of truth for the one-patch-ahead version-bump rule |
| `deploy-managed-agent.sh` | Deploy a cookbook to `POST /v1/agents` (inlines `system.file`, resolves conveniences) |
| `test-cookbooks.sh` | Dry-run every cookbook; assert resolved agent bodies are valid JSON, depth-1, non-empty system, no `output_schema` |
| `validate.py` | Harness-side JSON-schema validation for managed-agent worker output |
| `orchestrate.py` | **Reference only** event loop for cross-agent handoffs — replace with your firm's workflow engine |

## CI (`.github/workflows/`)

- `plugin-validate.yml` — runs `check.py` on PRs
- `secret-scan.yml` — secret scanning
- `version-bump.yml` — enforces the one-patch-ahead version rule

## Key Files

- `.claude-plugin/marketplace.json`: marketplace manifest (name `brg-ir-intelligence`, owner `alexandrenussbacher`) — registers all plugins with their `source` paths
- `<plugin>/.claude-plugin/plugin.json`: plugin metadata — name, version, description, author
- `commands/*.md`: slash commands, invoked as `/command-name` (or `/plugin-name:command-name` to disambiguate)
- `skills/<name>/SKILL.md`: detailed knowledge/workflows; invoked automatically when trigger conditions match
- `managed-agent-cookbooks/<slug>/agent.yaml` + `subagents/*.yaml`: CMA deployment templates (orchestrator + depth-1 leaf workers)
- `*.local.md`: user-specific configuration (gitignored)

## Development Workflow

1. Edit markdown files directly — changes take effect immediately in Claude Code.
2. Edit skills in `plugins/vertical-plugins/<vertical>/skills/`, never the vendored copies.
3. Run `python3 scripts/sync-agent-skills.py` to propagate skill edits into agent bundles.
4. Run `python3 scripts/check.py` before committing (also auto-runs as the pre-commit hook).
5. Test commands with `/command-name` syntax; skills fire automatically on matching triggers.
6. For CMA changes, dry-run with `scripts/test-cookbooks.sh` before deploying via `scripts/deploy-managed-agent.sh`.
