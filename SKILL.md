---
name: google-colab-cli
description: >-
  Configure and operate remote Google Colab CPU/GPU/TPU runtimes using the official
  `google-colab-cli` (`colab --auth=adc ...`; always pass global `--auth=adc` before
  any subcommand to avoid macOS Keychain prompts). Use whenever setting up Colab
  automation in a project, auditing Colab scripts, provisioning cloud GPUs/TPUs,
  running remote training or evaluation jobs, syncing artifacts, or checking
  compute-unit balances.
---

# Google Colab CLI Automation Guardrails

Follow Google's official `google-colab-cli` subcommand architecture and runtime safety practices whenever automating remote Colab experiments.

## Core Architecture Guardrails

1. **Use Official CLI Subcommands Only (No Private SDK Imports)**
   - Interact strictly via `colab --auth=adc <subcommand>` (`new`, `run`, `exec`, `upload`, `download`, `ls`, `install`, `ssh`, `status`, `sessions`, `usage`, `stop`). Always place global flags (`--auth=adc`, `--config <path>/sessions.json`) **before** the subcommand.
   - Never import internal `colab_cli.*` modules (`StateStore`, `ColabRuntime`) or hardcode raw `/api/contents/` proxy requests: Colab's `colab-runtime-proxy-token` expires (~1 hour), and only official CLI invocations via `State.get_session()` automatically refresh expiring tokens and prune stale sessions.

2. **Preserve Activity-Based Liveness**
   - Colab keeps runtimes alive only while the **Jupyter kernel is active (`BUSY`)**.
   - Never detach long-running GPU jobs with `subprocess.Popen(..., start_new_session=True)` and exit `colab --auth=adc exec`, which leaves the kernel `IDLE` and triggers backend idle reclamation.
   - Instead, run workloads synchronously inside the active kernel via `colab --auth=adc exec -s <name> --timeout 0 -f <script.py>` or one-shot `colab --auth=adc run [--gpu <GPU>] --timeout 0 <script.py>`.

3. **Compute-Unit Safety & Dual Teardown**
   - Always pass an explicit `-s <session-name>` and isolate per-project state with global `--config <path>/sessions.json` placed before the subcommand alongside `--auth=adc` (e.g., `colab --auth=adc --config <path>/sessions.json ...`).
   - Check `colab --auth=adc usage` and `colab --auth=adc sessions` before allocation and after teardown to verify `0` leaked sessions.
   - Keep `colab --auth=adc new`'s built-in `COLAB_CLI_ASSIGN_RETRIES` reconciliation enabled (never set `COLAB_CLI_ASSIGN_RETRIES=0` with abrupt `terminate()`, which risks orphaned `[?]` VMs).
   - For long unattended runs, pair an in-VM `google.colab.runtime.unassign()` deadline watchdog with an explicit local `colab --auth=adc stop -s <name>` in `finally`.

4. **Fast Package Setup & Non-Blocking Side-Channel Inspection**
   - Install dependencies with `colab --auth=adc install -s <name> ...` (uses `uv pip install --system` on the VM, saving GPU compute time over `pip`).
   - While the primary kernel is busy in `colab --auth=adc exec`, inspect progress via `colab --auth=adc ls` / `colab --auth=adc download` and check GPU/processes via `colab --auth=adc ssh -s <name> -- <cmd>` (with `</dev/null` and an `ed25519` or `ecdsa` SSH key, since Colab rejects `ssh-rsa`).
   - Never run interactive TTY commands (`colab repl` without piped stdin, bare `colab ssh`, `colab auth`, or `colab drivemount`) from an automated turn.

5. **Sandbox & Credential Notes on macOS**
   - Always pass global `--auth=adc` before the subcommand so `colab` reads `~/.config/gcloud/application_default_credentials.json` instead of the default `oauth2` macOS Keychain (`keyring`) backend, which repeatedly prompts under ad-hoc-signed `uv` Python binaries and recreates the keychain item via delete+add on every ~1-hour token refresh. If ADC credentials are missing or expired, ask the user to run `gcloud auth application-default login --scopes=openid,https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/userinfo.email,https://www.googleapis.com/auth/colaboratory` (no quota project is needed for Colab) and verify with `colab --auth=adc whoami`; never run `colab auth` to fix CLI authentication.
   - `colab` writes logs to `~/.config/colab-cli/colab.log` and reads ADC credentials + network endpoints; if blocked in Standard Sandbox Mode, re-run with `BypassSandbox: true` using clean, prefix-matchable commands (`colab --auth=adc ...` or `sh scripts/colab_cli.sh ...`).
   - Read Hugging Face credentials from `~/.cache/huggingface/token` (or exported `HF_TOKEN`) when available to avoid macOS Keychain prompts, falling back to `security find-generic-password -s hf_token -w` if needed, and upload as a `0600` runtime file rather than passing secrets on CLI `argv`.
