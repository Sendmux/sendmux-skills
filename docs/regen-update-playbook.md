# Regeneration and Drift-Check Playbook

Use this playbook before publishing the pack, and whenever the Qubrics OpenAPI, SDK, CLI, or MCP surface changes.

## Source Repos

- Skills pack: `/path/to/sendmux-skills`
- Docs/OpenAPI snapshots: `/path/to/sendmux-docs`
- SDK/CLI/MCP packages: `/path/to/sendmux-sdk`

Set both source paths in the shell you use for the drift checks. Use an SDK checkout at the release documented in the MCP setup skill.

```bash
export SENDMUX_DOCS=/path/to/sendmux-docs
export SENDMUX_SDK=/path/to/sendmux-sdk
```

## Drift Check

Run from the skills repo root:

```bash
node scripts/check-skill-drift.mjs
```

The script checks that:

- Sending OpenAPI still exposes `POST /emails/send` and `POST /emails/send/batch`.
- Mailbox OpenAPI still exposes batch, count, snippet, changes, event, and query-changes endpoints.
- CLI metadata still exposes the `qubrics` and compatibility `sendmux` binaries and `mailbox`, `management`, `profiles`, and `sending` topics.
- MCP curation still contains the low-token mailbox, management, and sending tools taught by the skills.
- SDK package manifests still use the names referenced by the skills.
- The pack still contains all 11 expected skill folders and catalogue entries.
- The skill corpus still teaches key prefixes, idempotency, conditional requests, cursor pagination, MCP servers, and efficient tool aliases.

If the script fails, treat the error as a source-to-skill drift signal. Update the affected skill text, evals, README, or metadata, then rerun the script.

## Regeneration Procedure

1. Refresh source facts:

   ```bash
   git -C "$SENDMUX_DOCS" status --short
   git -C "$SENDMUX_SDK" status --short
   node scripts/check-skill-drift.mjs
   ```

2. Identify affected skills:

   - Sending API or `@qubrics/sending`: `qubrics-send-email`, `qubrics-token-efficient-usage`, `qubrics-email-for-agents`.
   - Mailbox API or `@qubrics/mailbox`: `qubrics-mailbox-agent`, `qubrics-token-efficient-usage`, `qubrics-email-for-agents`.
   - Management API or `@qubrics/management`: `qubrics-management`, `qubrics-token-efficient-usage`, `qubrics-email-for-agents`.
   - CLI package: `qubrics-cli`, plus task skills that include CLI examples.
   - MCP package: `qubrics-mcp-setup`, plus task skills that name MCP tools.
   - Install or catalogue metadata: `README.md`, `skills.sh.json`, and affected `agents/openai.yaml` files.

3. Update affected files surgically:

   - Edit `skills/<skill-name>/SKILL.md`.
   - Update `skills/<skill-name>/evals/evals.json` when the expected workflow changes.
   - Regenerate or edit `skills/<skill-name>/agents/openai.yaml` only when the skill trigger or user-facing metadata changes.
   - Update `README.md` and `skills.sh.json` when the catalogue, install matrix, or grouping changes.

4. Run the per-skill loop from `docs/eval-lint-package-playbook.md` for every changed skill.

5. Run pack-level checks:

   ```bash
   node scripts/check-skill-drift.mjs
   git diff --check
   ```

6. Before publish, rerun cross-tool install validation from a temporary project:

   ```bash
   npx --yes skills add /path/to/sendmux-skills --skill '*' \
     --agent claude-code --agent cursor --agent codex \
     --agent github-copilot --agent windsurf --agent gemini-cli \
     --agent cline --copy --yes
   ```

## Injected-Drift Smoke Test

Use this to prove the check fails when a source surface changes:

```bash
mkdir -p /tmp/sendmux-skills-drift
node -e 'const fs = require("node:fs"); const spec = JSON.parse(fs.readFileSync(process.argv[1], "utf8")); delete spec.paths["/emails/send/batch"]; process.stdout.write(JSON.stringify(spec));' \
  "$SENDMUX_DOCS/openapi-sending.json" > /tmp/sendmux-skills-drift/openapi-sending.json
SENDMUX_SENDING_OPENAPI=/tmp/sendmux-skills-drift/openapi-sending.json \
node scripts/check-skill-drift.mjs
```

Expected result: non-zero exit and an error containing `Sending OpenAPI missing POST /emails/send/batch`.
