# jodd-ai-host Roadmap

This roadmap captures the planned evolution of `jodd-ai-host` as a lean, self-hosted personal AI gateway serving **Jodd**, **Wipa**, **Clawdeck**, and future personal apps.

## North Star & Design Principles

- **One thin AI adapter for all apps:** Keep provider SDKs, auth flows, model IDs, and CLI quirks *out* of client apps. Every app talks to one small, stable host contract.
- **Own the stack, keep it small:** Prefer a single static Rust binary (`jodd-ai-mcp`) over heavyweight third-party gateways or sprawling shell scripts.
- **Official CLIs, no OAuth spoofing:** Continue running unmodified official `claude` and `codex` binaries. Never extract raw OAuth tokens or spoof upstream headers.
- **Plain-SSH simplicity:** Return to the original spirit—pointing at a plain SSH account should be enough to bootstrap, run, and update the host automatically.
- **Additive compatibility:** Follow [PROTOCOL.md](PROTOCOL.md) rules—new capabilities are additive and never silently break existing clients.

---

## Phase 1 — User Mode & Automated Lifecycle

Make setup and updates effortless from any plain SSH account, without requiring `sudo`, a dedicated OS user, or `sshd_config.d` edits (while keeping existing System/Docker mode intact for hardened VPS installs).

- **User-mode `jodd-ai-mcp`:**
  - Support running from `~/.local/bin/jodd-ai-mcp` with policy at `~/.config/jodd-ai-host/policy.toml`.
  - On personal Mac/Linux machines, share the user's existing `~/.claude` and `~/.codex` sessions to avoid duplicate logins and idle token expiration.
- **One-step bootstrap (`jodd-ai-mcp init --user`):**
  - Auto-detect installed CLIs (`claude`, `codex`), write a default `policy.toml`, and append the restricted `authorized_keys` line (`restrict,command="... --key <id>"`).
  - Designed so client apps (like Jodd) can automate installation over a plain SSH login.
- **Signed self-update (`jodd-ai-mcp self-update`):**
  - Fetch the latest GitHub Release, verify SHA-256 and a pinned Ed25519 signature, check `--version`, and atomically swap the binary.
  - Optional user-level timer (`systemd --user` / `launchd`) for hands-off updates.
- **Better OAuth expiration UX:**
  - Add structured `not_signed_in` error kind in `infer` (anticipated in [PROTOCOL.md](PROTOCOL.md)) so apps surface a clear re-auth prompt instead of a generic `cli_failed`.
  - Add a streamlined `jodd-ai-mcp signin <harness>` helper for headless/remote re-authentication.

---

## Phase 2 — Streaming & Client Ergonomics (MCP + OpenAI-Compatible)

Make daily usage feel fast and make it trivial to plug in Jodd, Wipa, Clawdeck, and future apps.

- **Streaming over SSH + MCP:**
  - Opt-in via standard MCP `_meta.progressToken` (100% backwards-compatible with non-streaming clients).
  - Read CLI stdout line-by-line in `run.rs` (`claude --output-format stream-json` with partial messages; `codex exec --json`) and emit MCP `notifications/progress` chunks immediately over SSH stdout before returning the final `CallToolResult`.
- **Multi-app observability & slot fairness:**
  - Log MCP `clientInfo.name` (`jodd`, `wipa`, `clawdeck`, etc.) alongside `key=<id>` in the call log.
  - Add an optional `slot_wait_secs` queue timeout in `policy.toml` (default `0` to preserve current immediate-`busy` behavior) so concurrent calls across multiple apps don't collide unnecessarily.
- **MCP & OpenAI-compatible client ergonomics:**
  - Document and support a persistent SSH+MCP session pattern (avoiding per-request SSH handshake overhead on desktop/server apps).
  - Add an optional **OpenAI-compatible HTTP (`/v1/chat/completions`)** and/or **MCP Streamable HTTP** mode (bound to `127.0.0.1` or Tailscale/LAN, opt-in via policy) so web/mobile apps and standard SDKs can connect without custom SSH plumbing.

---

## Phase 3 — Fallback & Tier Routing in `policy.toml`

Move model selection, fallback logic, and backend flexibility into `policy.toml` so client apps stay completely provider-agnostic.

- **Capability tiers / named profiles:**
  - Allow `policy.toml` to define logical tiers (e.g., `fast`, `balanced`, `deep`) mapped to specific harnesses and optional model/effort flags.
  - Clients can request a tier (or explicit harness) without hardcoding Anthropic/OpenAI model names.
- **Automatic fallback chains:**
  - Support ordered fallback lists per tier in `policy.toml` (e.g., `["claude", "codex", "local"]`).
  - Automatically fail over on rate-limit, `not_signed_in`, `cli_missing`, or transient CLI failure, recording both the attempted and final harness in the call log and `structuredContent`.
- **Policy-bounded model & effort parameters:**
  - Optional additive `infer` arguments (`tier`, `model`, `effort`) strictly constrained by policy allowlists.
- **Pluggable backends in `harness.rs`:**
  - Keep Claude Code and Codex as first-class subscription harnesses.
  - Add a lightweight generic **OpenAI-compatible HTTP backend** (for Ollama / local models / pay-as-you-go APIs) and optional additional CLIs (e.g., Gemini CLI) under the same `infer` contract and policy limits.

---

## Phase 4 — Hardening & Footprint Pruning

Keep the codebase clean, secure, and easy to maintain long-term.

- **Close the v1.0 System Mode security gap:** Move `authorized_keys` to a root-owned path via `sshd_config.d` and avoid shell startup rc execution before ever permitting write-capable harnesses.
- **Retire the legacy shim:** Announce deprecation and eventually remove `jodd-ai-run 2` (`crates/jodd-ai-mcp/src/legacy.rs`) once all Jodd installs have moved to MCP.
- **Consolidate shell scripts into Rust:** Gradually absorb `bin/jodd-ai-host` and `lib/*.sh` commands into `jodd-ai-mcp` to keep the project a single-binary tool.
