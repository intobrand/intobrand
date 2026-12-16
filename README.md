# intobrand

**Design assets that stay on brand.**

Original visual asset collections proved inside cohesive brand worlds, shipped with paired light/dark vector files and the matching AI style skills behind them—so icon #101 still belongs with icons #1–100.

- **Website**: [intobrand.design](https://intobrand.design)
- **Documentation**: [intobrand.design/docs](https://intobrand.design/docs)
- **X**: [@intobrandHQ](https://x.com/intobrandHQ)
- **Contact**: [hello@intobrand.design](mailto:hello@intobrand.design)

---

## Collections

### 01 · Prism Cut Icons

100 paired light and dark SVG icons (**200 pure-vector files**) engineered on a `48×48` optical keyline grid with sharp `3.6px` architectural strokes (`butt` / `miter`) and translucent emerald wash planes. Crisp from `24px` to `64px` on both light and dark surfaces.

<table>
  <tr><td align="center" width="84"><img src="skills/prism-cut-icons/assets/icons/dark/shield-verified.svg" width="44" height="44" alt="shield-verified"/><br/><sub><code>shield-verified</code></sub></td><td align="center" width="84"><img src="skills/prism-cut-icons/assets/icons/dark/wallet-vault.svg" width="44" height="44" alt="wallet-vault"/><br/><sub><code>wallet-vault</code></sub></td><td align="center" width="84"><img src="skills/prism-cut-icons/assets/icons/dark/prompt-chat.svg" width="44" height="44" alt="prompt-chat"/><br/><sub><code>prompt-chat</code></sub></td><td align="center" width="84"><img src="skills/prism-cut-icons/assets/icons/dark/model-router.svg" width="44" height="44" alt="model-router"/><br/><sub><code>model-router</code></sub></td></tr>
  <tr><td align="center" width="84"><img src="skills/prism-cut-icons/assets/icons/dark/trend-forecast.svg" width="44" height="44" alt="trend-forecast"/><br/><sub><code>trend-forecast</code></sub></td><td align="center" width="84"><img src="skills/prism-cut-icons/assets/icons/dark/expense-split.svg" width="44" height="44" alt="expense-split"/><br/><sub><code>expense-split</code></sub></td><td align="center" width="84"><img src="skills/prism-cut-icons/assets/icons/dark/context-memory.svg" width="44" height="44" alt="context-memory"/><br/><sub><code>context-memory</code></sub></td><td align="center" width="84"><img src="skills/prism-cut-icons/assets/icons/dark/sandbox-eval.svg" width="44" height="44" alt="sandbox-eval"/><br/><sub><code>sandbox-eval</code></sub></td></tr>
</table>

> Browse, recolor, and copy every icon interactively at **[intobrand.design/icons/prism-cut](https://intobrand.design/icons/prism-cut)** or inspect the full skill package in [`skills/prism-cut-icons/`](skills/prism-cut-icons/).

---

## Install the AI Style Skill (Extend Beyond Icon #100)

Give your coding or design agent the **Prism Cut Icons** skill so it can draw icon #101, #102, and beyond in the exact same geometry, keyline proportions, and dual-polarity emerald wash—and verify every output with the bundled strict SVG auditor.

### Option 1 · Skills CLI (Claude Code, Cursor, Codex, Antigravity)

```bash
npx skills add intobrand/intobrand --skill prism-cut-icons
```

### Option 2 · Clone Directly into Your Agent Skills Directory

```bash
# Claude Code
git clone --depth 1 https://github.com/intobrand/intobrand.git /tmp/ib && cp -R /tmp/ib/skills/prism-cut-icons ~/.claude/skills/

# Codex / Universal Agent Skills
git clone --depth 1 https://github.com/intobrand/intobrand.git /tmp/ib && cp -R /tmp/ib/skills/prism-cut-icons ~/.agents/skills/
```

### Example Prompt

```text
Use the Prism Cut Icons skill to draw a cross-border refund icon.
Return matching 48 × 48 SVGs for light and dark backgrounds, then run the included strict audit.
```

### Verify Generated SVGs

```bash
python3 skills/prism-cut-icons/scripts/icon_audit.py path/to/generated/ --mode expressive --safe-inset 4 --strict
```

---

## Repository Structure

```text
intobrand/
├── LICENSE.txt                              # intobrand Free Commercial License v1.0
├── README.md
└── skills/
    └── prism-cut-icons/
        ├── SKILL.md                         # Full geometric, color, seam & craft specification
        ├── README.md                        # Package quick start & token summary
        ├── LICENSE.txt                      # Free Commercial License v1.0
        ├── spec.json                        # Machine-readable tokens (48x48, 3.6px, light/dark stops)
        ├── assets/
        │   ├── manifest.json                # Catalog of all 100 icons & categories
        │   ├── keyline-grid-48px.svg        # Physical 48x48 optical keyline grid for Figma
        │   └── icons/
        │       ├── light/                   # 100 light-surface SVGs (#0B1F16 ink + #0A6842 wash)
        │       └── dark/                    # 100 dark-surface SVGs (#F4F1E8 ink + emerald wash)
        ├── examples/
        │   ├── light/                       # 8 light anchor SVGs
        │   └── dark/                        # 8 dark anchor SVGs
        └── scripts/
            └── icon_audit.py                # Zero-dependency Python 3 strict SVG validator
```

---

## Full 100-Icon Index

| Category | Count | Slugs |
| :--- | :---: | :--- |
| **Finance & Treasury** | 13 | `wallet-vault`, `fx-sync`, `global-rails`, `ledger-bookmark`, `bank-institution`, `card-payment`, `invoice-receipt`, `wire-transfer`, `treasury-yield`, `expense-split`, `payroll-batch`, `escrow-lock`, `recurring-billing` |
| **AI & Automation** | 34 | `lightning-speed`, `api-endpoint`, `spark-ai`, `workflow-nodes`, `model-router`, `auto-trigger`, `guardrail-safety`, `context-memory`, `sandbox-eval`, `knowledge-rag`, `agent-bot`, `agent-swarm`, `vector-db`, `mcp-plug`, `skill-cube`, `tool-wrench`, `subagent-fork`, `agent-handoff`, `prompt-chat`, `reasoning-tree`, `vector-embed`, `token-stream`, `system-rules`, `memory-graph`, `code-synth`, `web-browse`, `voice-wave`, `vision-frame`, `video-gen`, `doc-extract`, `model-tune`, `prompt-library`, `benchmark-score`, `auto-heal` |
| **Workspace & Operations** | 32 | `users-team`, `calendar-schedule`, `inbox-unified`, `bell-alert`, `folder-archive`, `search-discovery`, `sliders-control`, `layers-stack`, `cloud-deploy`, `webhook-event`, `terminal-cli`, `git-branch`, `code-diff`, `workspace-grid`, `command-palette`, `cron-schedule`, `background-job`, `plugin-puzzle`, `markdown-doc`, `canvas-board`, `clipboard-copy`, `version-history`, `tag-label`, `bookmark-pin`, `export-package`, `kanban-board`, `checklist-tasks`, `comment-thread`, `mention-at`, `share-link`, `approval-gate`, `focus-mode` |
| **Security & Trust** | 11 | `shield-verified`, `lock-vault`, `key-access`, `fingerprint-id`, `eye-privacy`, `audit-check`, `seal-trust`, `kyc-verify`, `role-permissions`, `secret-env`, `sandbox-isolation` |
| **Analytics & Performance** | 10 | `analytics-pulse`, `smart-scan`, `instant-speed`, `pie-allocation`, `trend-forecast`, `target-precision`, `radar-monitor`, `pulse-live`, `token-usage`, `trace-span` |

---

## Design & Contributors

Maintained by **[intobrand](https://github.com/intobrand)**.  
Design & engineering contributors: **[intobrand](https://github.com/intobrand)**, **[Dunben](https://github.com/Dunben)**.

---

## License

Released under the **[intobrand Free Commercial License v1.0](LICENSE.txt)**:

- **Allowed**: Unlimited personal, commercial, and client projects (websites, apps, presentations, campaigns); recoloring, resizing, and modifying SVGs; generating new matching icons with the Prism Cut Style Skill. No attribution required.
- **Not Allowed**: Reselling, sublicensing, or redistributing the icon set (or substantial parts of it) as a standalone icon pack, stock library, template marketplace bundle, or competing design-asset repository.
