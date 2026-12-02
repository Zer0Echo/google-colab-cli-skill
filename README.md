# google-colab-cli (Agent Skill)

Operational guardrails and automation runbook (`SKILL.md`) for driving remote **Google Colab CPU/GPU/TPU runtimes** safely from AI coding agents via Google's official `google-colab-cli` (`colab`).

> **Note**: This repository provides an independent community Agent Skill (`SKILL.md`), not the `colab` CLI binary itself. It requires Google's official `google-colab-cli` and `gcloud` Application Default Credentials (ADC) installed on your machine.

---

## Why This Skill Exists

When coding agents automate remote GPU jobs on Google Colab without explicit runtime guardrails, five silent failure modes routinely waste compute units or stall unattended sessions:

1. **System Keyring Failures & Modal Popups (`macOS` & Headless `Linux`/`WSL2`)**: Under `uv`-managed or ad-hoc-signed Python binaries on macOS, `colab`'s default `oauth2` keyring backend deletes and recreates Keychain entries on every ~1-hour token refresh, blocking headless agent turns with modal GUI dialogs; on headless Linux SSH servers, Docker containers, or WSL2 without a desktop D-Bus `SecretService`, the same `keyring` backend crashes outright.
2. **Idle VM Reclamation on Detached Processes**: Detaching GPU training via `subprocess.Popen(..., start_new_session=True)` and exiting `colab exec` leaves the Jupyter kernel `IDLE`, triggering premature backend VM reclamation while training is still running.
3. **Orphaned Compute-Unit Leaks**: Killing `colab new` abruptly with `COLAB_CLI_ASSIGN_RETRIES=0` or omitting project-scoped session state files leaves orphaned VMs burning Colab compute units in the background.
4. **Expired Proxy Tokens from Private SDK Imports**: Importing internal `colab_cli.*` classes directly bypasses automatic `colab-runtime-proxy-token` refresh (~1 hour TTL).
5. **Interactive TTY Hangs & Rejected SSH Keys**: Running bare `colab ssh`, `colab repl`, `colab auth`, or using legacy `ssh-rsa` keys hangs non-interactive agent shells.

`google-colab-cli` (`SKILL.md`) eliminates all five failure modes upfront.

---

## Core Guardrails Enforced

- **Global `--auth=adc` First**: Always places `--auth=adc` (and project-isolated `--config <path>/sessions.json`) *before* every subcommand (`colab --auth=adc <subcommand> ...`) so authentication reads Application Default Credentials (`application_default_credentials.json`) headlessly across macOS, Linux, WSL2, and Windows.
- **Activity-Based Kernel Liveness**: Keeps long-running GPU workloads synchronously attached inside an active (`BUSY`) Jupyter kernel via `colab --auth=adc exec -s <name> --timeout 0 -f <script.py>` or `colab --auth=adc run --timeout 0`.
- **Non-Blocking Side-Channel Telemetry**: Monitors active runs in parallel without interrupting the `BUSY` kernel using `colab --auth=adc ls`, `download`, and `ssh -s <name> -- <cmd> </dev/null` with `ed25519` or `ecdsa` keys, plus fast `uv`-backed `colab --auth=adc install`.
- **Compute-Unit Hygiene & Dual Teardown**: Audits `usage` and `sessions` before allocation and after teardown, preserves `COLAB_CLI_ASSIGN_RETRIES` reconciliation, and pairs an in-VM `google.colab.runtime.unassign()` deadline watchdog with local `colab --auth=adc stop -s <name>` cleanup.
- **Secret Hygiene**: Reads tokens from `~/.cache/huggingface/token` or `HF_TOKEN` (with `security find-generic-password` strictly as a macOS-only fallback) and uploads them as `0600` runtime files rather than exposing secrets in process `argv`.

---

## Platform Support

| Platform | Status | Notes |
| :--- | :---: | :--- |
| **macOS** | Supported | Eliminates repeated macOS Keychain modal prompts via `--auth=adc`. |
| **Linux (Desktop & Headless SSH)** | Supported | Bypasses headless D-Bus `SecretService` keyring errors via `--auth=adc`. |
| **Windows (WSL2)** | Supported | Full POSIX compatibility (`</dev/null`, `0600` runtime secret permissions). |
| **Windows (Native PowerShell/CMD)** | Partial | Core `colab --auth=adc` commands work natively; replace `</dev/null` when invoking `colab ssh` outside WSL/Git Bash. |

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

## Related Ecosystem ([AI Research Agent Kit](https://github.com/Zer0Echo/ai-research-agent-kit))

Part of the modular [**AI Research Agent Kit**](https://github.com/Zer0Echo/ai-research-agent-kit) collection:

- [**`ai-research-agent-kit`**](https://github.com/Zer0Echo/ai-research-agent-kit) — Collection hub & one-command installer across Antigravity, Claude Code, Codex CLI, and Cursor.
- [**`academic-research-skill`**](https://github.com/Zer0Echo/academic-research-skill) — End-to-end falsification stage-gates (`Gates 0-5`), steelmanned baselines, 10k paired bootstrap CIs, plain deductive prose, and `#1F4E78` print-ink scientific figures.
- [**`codex_antigravity_collab`**](https://github.com/Zer0Echo/codex_antigravity_collab) — Cross-family `Builder != Referee` (`Gemini` + `Codex`) MCP bridge for proof audits, `Proven-by-Run` code review, and Reviewer #2 red-teaming.

---

## License

Released under the [MIT License](./LICENSE).
