# google-colab-cli (Agent Skill)

Operational guardrails and automation runbook (`SKILL.md`) for driving remote **Google Colab CPU/GPU/TPU runtimes** safely from AI coding agents via Google's official `google-colab-cli` (`colab`).

> **Note**: This repository provides an independent community Agent Skill (`SKILL.md`), not the `colab` CLI binary itself. It requires Google's official `google-colab-cli` and `gcloud` Application Default Credentials (ADC) installed on your machine.

---

## Why This Skill Exists

When coding agents automate remote GPU jobs on Google Colab without explicit runtime guardrails, five silent failure modes routinely waste compute units or stall unattended sessions:

1. **Repeated macOS Keychain Prompts**: Under `uv`-managed or ad-hoc-signed Python binaries on macOS, `colab`'s default `oauth2` keyring backend deletes and recreates Keychain entries on every ~1-hour token refresh, blocking headless agent turns with modal GUI dialogs.
2. **Idle VM Reclamation on Detached Processes**: Detaching GPU training via `subprocess.Popen(..., start_new_session=True)` and exiting `colab exec` leaves the Jupyter kernel `IDLE`, triggering premature backend VM reclamation while training is still running.
3. **Orphaned Compute-Unit Leaks**: Killing `colab new` abruptly with `COLAB_CLI_ASSIGN_RETRIES=0` or omitting project-scoped session state files leaves orphaned VMs burning Colab compute units in the background.
4. **Expired Proxy Tokens from Private SDK Imports**: Importing internal `colab_cli.*` classes directly bypasses automatic `colab-runtime-proxy-token` refresh (~1 hour TTL).
5. **Interactive TTY Hangs & Rejected SSH Keys**: Running bare `colab ssh`, `colab repl`, `colab auth`, or using legacy `ssh-rsa` keys hangs non-interactive agent shells.

`google-colab-cli` (`SKILL.md`) eliminates all five failure modes upfront.

---

## Core Guardrails Enforced

- **Global `--auth=adc` First**: Always places `--auth=adc` (and project-isolated `--config <path>/sessions.json`) *before* every subcommand (`colab --auth=adc <subcommand> ...`) so authentication reads `~/.config/gcloud/application_default_credentials.json` headlessly with zero macOS Keychain popups.
- **Activity-Based Kernel Liveness**: Keeps long-running GPU workloads synchronously attached inside an active (`BUSY`) Jupyter kernel via `colab --auth=adc exec -s <name> --timeout 0 -f <script.py>` or `colab --auth=adc run --timeout 0`.
- **Non-Blocking Side-Channel Telemetry**: Monitors active runs in parallel without interrupting the `BUSY` kernel using `colab --auth=adc ls`, `download`, and `ssh -s <name> -- <cmd> </dev/null` with `ed25519` or `ecdsa` keys, plus fast `uv`-backed `colab --auth=adc install`.
- **Compute-Unit Hygiene & Dual Teardown**: Audits `usage` and `sessions` before allocation and after teardown, preserves `COLAB_CLI_ASSIGN_RETRIES` reconciliation, and pairs an in-VM `google.colab.runtime.unassign()` deadline watchdog with local `colab --auth=adc stop -s <name>` cleanup.
- **Secret Hygiene**: Uploads tokens (e.g., `HF_TOKEN`) as `0600` runtime files rather than exposing secrets in process `argv`.

---

## Prerequisites

1. Install Google's official `google-colab-cli` (`colab` on `PATH`).
2. Authenticate Application Default Credentials once with Colaboratory scopes:
   ```bash
   gcloud auth application-default login \
     --scopes=openid,https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/userinfo.email,https://www.googleapis.com/auth/colaboratory

   colab --auth=adc whoami
   ```

---

## Installation

Clone directly into your agent's skills directory:

### Google Antigravity
```bash
# Global (all workspaces)
git clone https://github.com/Zer0Echo/google-colab-cli-skill.git ~/.gemini/config/skills/google-colab-cli

# Or project-scoped
git clone https://github.com/Zer0Echo/google-colab-cli-skill.git .agents/skills/google-colab-cli
```

### Claude Code
```bash
git clone https://github.com/Zer0Echo/google-colab-cli-skill.git ~/.claude/skills/google-colab-cli
```

### OpenAI Codex CLI / Cursor
```bash
git clone https://github.com/Zer0Echo/google-colab-cli-skill.git ~/.agents/skills/google-colab-cli
```

---

## License

Released under the [MIT License](./LICENSE).
