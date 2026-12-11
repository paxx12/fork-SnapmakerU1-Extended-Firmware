---
title: AI Assistant (design proposal)
---

# AI Assistant (design proposal)

Status: **proposal**, nothing implemented yet. Date: 2026-12-11.

Goal: an **Ask AI** panel in Fluidd and Mainsail. You chat live with an agent
that runs on the printer (Codex, opencode or Claude Code). The agent sees the
current print and can change it, but it can reach the printer **only** through a
small MCP server we ship. The MCP server talks to Moonraker, the firmware
config, filament/Spoolman and pushraker.

It is built as a **dedicated project, `printer-ai-assistant`**, packaged the
way [pushraker](../../overlays/firmware-extended/42-feature-pushraker/README.md)
is: a generic Moonraker component in its own repository, released on PyPI and
usable on any Klipper printer. This firmware pins one release and adds the U1
specifics (toolheads, RFID, `extended2.cfg`, firmware-config). The project has
three parts and nothing more:

1. **`llms.txt`**: the knowledge the agent can read (§2.1).
2. **A simple MCP server**: the only way the agent touches the printer (§4).
3. **A simple chat**: a Moonraker endpoint plus one web page (§2).

## 1. Prior art (is there a product like this?)

As of December 2026, nothing we found puts an AI chat *inside* Fluidd or
Mainsail and scopes it to the current print. What exists:

| Project | What it is | Gap vs. this proposal |
|---|---|---|
| [lexfrei/mcp-raker](https://github.com/lexfrei/mcp-raker), [Charleslotto/klipper-mcp](https://github.com/Charleslotto/klipper-mcp), [kascode-com/moonraker-mcp](https://github.com/kascode-com/moonraker-mcp), [mikehatch/KlipperMCP](https://github.com/mikehatch/KlipperMCP) | Generic Moonraker MCP servers for Claude Desktop or Claude Code on your PC. moonraker-mcp has confirmation-gated actions. | Run on a PC. No UI in the printer and no idea of the current print. Not U1-aware (toolheads, RFID, extended config). |
| [couplet-physical-ai/qidi-max4-mcp](https://github.com/couplet-physical-ai/qidi-max4-mcp) | Safety-tiered MCP for the QIDI Max 4: temperature/motion limits, G-code screening, a mock printer | Good model for the safety layer. Only for that printer. |
| [OctoEverywhere MCP](https://blog.octoeverywhere.com/mcp-server-for-3d-printing/) | Cloud MCP for any Moonraker printer. **Already in this firmware** through `65-app-cloud`. | Cloud-relayed and mostly read-only. You use it from ChatGPT or Claude, not from Fluidd. |
| [SimplyPrint MCP](https://simplyprint.io/features/mcp.md), [Prusa MCP](https://www.prusa3d.com/p/prusa-mcp/) | Vendor cloud MCP servers | Cloud accounts, and not Klipper-local. |

**Snapmaker U1 Innovation Fund:** no assistant-style entry in Phase 1 winners
or Phase 2 listings. The only AI-adjacent entries are ChromaMatter (turns
AI-generated models into U1 full-spectrum 3MF) and Snap Studio (a desktop
workshop with AI part design). Phase 2 runs **Oct 28 – Dec 24, 2026** and has a
Software category. It requires an open-source licence (AGPL-3.0, MIT or
compatible), a public repo and a forum post in the Phase 2 category. Sources
differ on the dates, so check the forum's "Read First" topic.
Sources: [fund page](https://www.snapmaker.com/en/innovation-fund),
[winners](https://www.snapmaker.com/blog/built-by-makers-meet-the-20-snapmaker-u1-innovation-fund-winners/),
[forum announcement](https://forum.snapmaker.com/t/introducing-the-snapmaker-u1-innovation-fund/42210).

## 2. Architecture

```
 Fluidd / Mainsail  ──"Ask AI" drawer (iframe /assistant/)──┐
                                                            │ Moonraker websocket + HTTP
                                                            ▼    (same auth as Fluidd)
 Moonraker ── [ai_assistant] component ─────────────────────────────────
   • /server/ai/session, /server/ai/message, /server/ai/confirm
   • notify_ai_event  (streamed tokens, tool calls, confirm requests)
   • /server/ai/mcp   (streamable-HTTP MCP endpoint, optional, for PC clients)
   • spawns + supervises ONE agent runner (adapter) as user `ai`
         │ stdio JSONL
         ▼
   agent runner: codex app-server | opencode serve | claude -p --input-format stream-json
         │ MCP (stdio)  ← the agent's ONLY tools
         ▼
   printer-ai-assistant MCP ──► Moonraker :7125 (localhost), firmware-config.py,
                       filament_detect, Spoolman, pushraker config
```

Key decisions:

1. **The chat backend is a Moonraker component**, the way pushraker is. Fluidd
   and Mainsail already keep a Moonraker websocket open, so streaming, auth
   ("Require Login") and reverse proxying cost nothing extra. No new port.
2. **UI = a standalone page at `/assistant/`**, served through
   `/etc/nginx/fluidd.d/` like `/notifications/` and `/firmware-config/`. A small
   patch (`62-app-fluidd/patches/`, plus the same for Mainsail) adds an
   "Ask AI" button that opens the page in a side drawer. One UI serves both
   frontends, and the patch stays tiny, which matters because Fluidd has no
   plugin system. It also works stand-alone and on the remote screen.
3. **Runner adapters.** One interface (`start_session`, `send`, `cancel`,
   event stream) and three back ends. The component never parses free text.
   Each CLI's structured stream is mapped to `notify_ai_event`.
4. **The MCP server is the security boundary, not the prompt** (see §4).
5. **Binaries are downloaded on demand** through `extended-pkg` (like
   OctoEverywhere), never baked into the image. Claude Code is proprietary and
   cannot be redistributed in a GPL image. Codex (Apache-2.0) and opencode (MIT)
   could be, but they are large and change weekly.

### Runner comparison on the U1 (RK3562, 4× Cortex-A53, aarch64)

| Runner | Footprint | Headless protocol | Login on a headless printer | Fit |
|---|---|---|---|---|
| **Codex CLI** (Rust, static musl build) | Smallest. Native binary, no JS runtime. | `codex app-server`: JSON-RPC over stdio, built for embedding ([docs](https://developers.openai.com/codex/app-server)) | `codex login --device-auth` prints a URL and code that we show in the panel. Uses your **ChatGPT Plus/Pro** plan. Device login must be enabled in ChatGPT security settings ([docs](https://developers.openai.com/codex/auth)). | **Recommended default** |
| **opencode** (Bun binary) | Medium-large | `opencode serve`: HTTP + OpenAPI, basic auth via `OPENCODE_SERVER_PASSWORD` ([docs](https://opencode.ai/docs/server/)) | Any provider: Zen free models, OpenRouter, Gemini, ChatGPT login, or API keys | **Recommended for free tier and BYO key** |
| **Claude Code** (Bun binary) | Largest. Community reports of multi-GB RSS growth on arm64 in some 2.1.x versions. Must be measured on the U1 before we offer it. | `claude -p --input-format stream-json --output-format stream-json --mcp-config … --strict-mcp-config` | `claude setup-token` on a PC, then paste the 1-year token into the panel (stored 0600, env `CLAUDE_CODE_OAUTH_TOKEN`), or an Anthropic API key | Optional, "experimental" |

Run `free -m` on a U1 under print load before committing to any on-printer
runner. Klipper and the camera stack must never be starved. The component
should start the runner with `nice 19` and a memory cgroup or `ulimit -v` cap,
**kill it if a print is running and free RAM drops below a threshold**, and stop
it after N minutes idle.

Fallback if RAM is too tight: the same the MCP server tools are exposed at
`/server/ai/mcp` (streamable HTTP, Moonraker auth). The agent then runs on the
user's PC (Claude Code, Codex, Claude Desktop), and the printer only serves
tools. The in-Fluidd chat can also point at a remote runner, since the adapter
does not care where the process lives.

### 2.1 `llms.txt`: what the agent knows

The agent has no web access (§4), so everything it may read is listed in one
[`llms.txt`](https://llmstxt.org/) file, served at `/assistant/llms.txt`.
It is a Markdown index of short, local Markdown documents:

```markdown
# Printer AI Assistant

> Knowledge for an assistant working on a Klipper printer through MCP tools.
> Read the sections that match the question; do not guess G-code or API names.

## Printer
- [Printer profile](printer.md): model, toolheads, limits, installed features (generated at startup)
- [Current print](print.md): live status, the same as the get_print_status tool

## How to
- [Tuning during a print](howto/tuning.md): speed, flow, pressure advance, z-offset, fans
- [Diagnosing defects](howto/defects.md): stringing, under-extrusion, layer shift, adhesion, and what to change
- [Toolchanges and filament](howto/filament.md)

## Reference
- [Tools](reference/tools.md): every MCP tool, its tier and its limits
- [Moonraker API subset](reference/moonraker.md)
- [Klipper G-code subset](reference/gcode.md): only the commands the run_gcode allowlist accepts

## Optional
- [Firmware docs](firmware/): this firmware's docs/, copied at build time
```

- **Generic part** (in `printer-ai-assistant`): the how-to and reference files.
- **Printer part** (in the firmware overlay): `printer.md` and `firmware/`,
  which the U1 overlay adds from this repository's `docs/`.
- **Live part**: `printer.md` and `print.md` are rendered from Moonraker when
  read, so the docs never go stale.

The agent reads it with two MCP tools: `list_docs()` returns `llms.txt`, and
`read_doc(path)` returns one file, restricted to paths that `llms.txt` lists.
The same URL also works for an agent running on a PC, or for a person who
wants to paste it into any chat.

## 3. Logging in / accounts

| Account | Mechanism | Allowed? |
|---|---|---|
| ChatGPT Plus/Pro → Codex | `codex login --device-auth`. The panel shows the verification URL and code, the user approves on their phone, and `~/.codex/auth.json` is stored on the printer (0600, user `ai`, persisted across reboots). | Yes. Codex sign-in with ChatGPT is a supported, plan-included use. |
| ChatGPT Plus/Pro → opencode | opencode's ChatGPT login | Supported by opencode. Same token caveats. |
| Claude Pro/Max → **Claude Code** | `claude setup-token` on any PC with a browser, then paste the token into the panel | The user runs Anthropic's own Claude Code with their own subscription. Since mid-2026, headless/`-p` use draws from a separate programmatic usage pool. **Re-check Anthropic's current [legal & compliance](https://code.claude.com/docs/en/legal-and-compliance) page before shipping.** |
| Claude Pro/Max → opencode or our own code | — | **Not allowed.** Anthropic forbids third-party apps from offering claude.ai login or routing requests through consumer plan credentials. Claude in opencode must use an **API key**. |
| API keys (Anthropic, OpenAI, Gemini, OpenRouter, Groq…) | Pasted in the panel, stored in `printer_data/ai.secrets` (0600), the way pushraker stores its tokens | Yes |

Rules for us: never proxy tokens through any server of ours, never log them,
leave them out of "Collect System Logs", and give the user a "Sign out / wipe
credentials" button.

## 4. Safety model: "only the current print, unless asked"

The prompt states the policy. **The MCP server enforces it.** The agent gets
*no* shell, file, edit or web-fetch tools. A web fetch to `localhost:7125` would
bypass the whole design, so it must be off. Concretely:

- Codex: `sandbox_mode = "read-only"`, `approval_policy = "never"`, a
  `[mcp_servers.u1]` entry only, and web search off.
- opencode: an `agent` whose `permission` sets bash/edit/webfetch to `deny`,
  with `tools` limited to `u1_*`.
- Claude Code: `--strict-mcp-config --allowedTools "mcp__u1" --disallowedTools "Bash,Edit,Write,Read,WebFetch,WebSearch,Task"`.
- The runner runs as an unprivileged user `ai` with an empty `HOME` jail, and
  outbound network goes only to the model provider (optional iptables owner
  match). The Moonraker API key / trusted-client access sits inside
  the MCP server, not in the agent's environment.

### Tool tiers

| Tier | Examples | Gate |
|---|---|---|
| **R: read** | `get_print_status` (file, layer, progress, ETA, `print_stats`), `get_temperatures`, `get_toolheads` (per-tool filament from `filament_detect`, offsets), `get_gcode_metadata` (slicer settings, filament per tool), `get_camera_snapshot` (internal or USB, as an image), `tail_klippy_log` (filtered), `get_extended_config`, `get_spoolman_spool`, `get_notifications_config`, `list_objects` (exclude_object) | none |
| **P: print-scoped** | `set_speed_factor` (M220), `set_flow_factor` (M221, per tool), `set_pressure_advance`, `adjust_z_offset` (babystep, capped ±0.2 mm per call), `set_fan`, `set_temperature` (clamped to the loaded filament's `HOTEND_MIN/MAX_TEMP`), `exclude_object`, `pause`, `resume` | Allowed only while `print_stats.state ∈ {printing, paused}`. Every call is written to a **change journal** and **reverted at print end** by a `_PRINT_END_AI` / `_CANCEL_PRINT_AI` [hook](../klipper_hooks.md), except Z-offset, which is only *offered* as "save for next print?". |
| **C: confirm** | `cancel_print`, `start_print(file)`, a temperature change outside the filament range, `run_gcode` (allowlist: M104/M109/M140/M106/M220/M221/SET_*/EXCLUDE_OBJECT/G-moves only when idle and homed) | The tool returns `{needs_confirmation, summary, token}`. The panel shows a **Confirm** button, and only a user click calls `/server/ai/confirm`. The model cannot confirm itself. |
| **X: persistent** | Edit `extended2.cfg` / firmware-config settings, write Klipper config includes under `extended/klipper/`, `SAVE_CONFIG`, `filament_detect/set`, Spoolman spool updates, pushraker settings | Confirm, plus the user must have asked for a persistent change in this turn (the component flags `persistent_intent` from the user message). A diff is shown before apply, and a backup is kept for one-click revert. |
| **Never** | Shell, firmware upgrade or recovery, `FIRMWARE_RESTART` / Klipper restart while printing, editing `printer.cfg` / stock files, SSH/VPN/security settings | Not exposed |

Hard limits apply in every tier: max hotend/bed temperature, a speed factor
range of 10–300 %, and no motion while printing apart from Klipper's own. The
MCP server enforces them, whatever the model says.

## 5. System prompt (draft)

Built per session from live state. The component refreshes the `<print>`
block on every user message, so the agent never acts on stale data.

```text
You are the print assistant built into a Snapmaker U1 (4-toolhead Klipper printer,
Extended Firmware {version}). You talk to the person at the printer through Fluidd.

<print>
file: {filename}  state: {state}  layer {layer}/{layers}  progress {pct}%  eta {eta}
tools: T0 {type/color/temp} … T3 …   bed {bed}°C   speed {speed}%  flow {flow}%
changes made this print: {journal}
</print>

Rules:
- You act on the CURRENT PRINT ONLY. Prefer runtime adjustments (speed, flow,
  pressure advance, z-offset babystep, fans, temperatures within the filament's
  range, excluding objects). These are reverted automatically when the print ends.
- Do NOT change configuration, filament data, Spoolman, notifications or
  anything that outlives this print unless the user explicitly asks for a
  lasting change. Then show what will change and wait for confirmation.
- Look before you act: read status, temperatures, the camera snapshot and the log.
- Make one small change at a time, say what you changed and why, and suggest
  what to watch for.
- If something looks unsafe (thermal runaway, spaghetti, a crash, a blob),
  recommend pausing and say why. Never cancel without confirmation.
- You can only use the u1 tools. If a tool refuses, explain the refusal; do not
  look for workarounds.
- Be brief. The user is standing next to a running machine.
```

## 6. Free tokens: what to offer out of the box

Without a subscription, the default should be **opencode + a free model**, with
these presets in the panel (numbers are third-party figures from late 2026 that
change often, so the UI should read live limits and not hard-code them):

| Option | Cost | Notes |
|---|---|---|
| **opencode Zen free models** (e.g. DeepSeek/Qwen/MiMo "-free" variants; list at `https://opencode.ai/zen/v1/models`) | Free, rate-limited | Zero setup, good default. The lineup rotates. Free models may log prompts for training, so tell the user. |
| **Google Gemini API free tier** (Flash models) | Free with a Google account key | Vision (camera snapshots) and long context, so a strong free choice. Free-tier data may be used to improve products. |
| **OpenRouter `:free` models** | Free, about 50 req/day (about 1000/day after a $10 top-up) | One key, many models |
| **Groq / Cerebras free tiers** | Free, daily token caps | Very fast, text-only for most models |
| **Local model on a LAN PC** (Ollama / LM Studio, OpenAI-compatible URL) | Free, private | The RK3562 cannot run a useful LLM itself, but a desktop GPU can |
| ChatGPT Plus/Pro via Codex, Claude Pro/Max via Claude Code | Already-paid subscription | Best quality, see §3 |

Tool calling and vision matter more than raw size. A model that cannot call
tools reliably or read a snapshot is not useful here, so the presets should
list only models that do both.

Token budget per turn: keep tool outputs compact. Summarise `print_stats`,
tail logs to about 50 filtered lines, and send 640 px JPEG snapshots. That keeps
free tiers usable.

## 7. Layout in this repo (proposed)

| Path | What |
|---|---|
In the **`printer-ai-assistant`** repository (generic, any Klipper printer, PyPI):

| Path | What |
|---|---|
| `printer_ai_assistant/component.py` | Moonraker component: chat sessions, runner adapters, confirm flow, change journal, RAM guard |
| `printer_ai_assistant/mcp/` | The MCP server (stdio + streamable HTTP), tool tiers and limits, `list_docs`/`read_doc` |
| `printer_ai_assistant/llms/` | `llms.txt` and the generic how-to/reference docs |
| `printer_ai_assistant/web/` | `/assistant/` chat UI (vanilla JS, no build step) |
| `tests/` | Tool-tier and limit tests against a mock Moonraker |

In **this repository**, the overlay that pins one release:

| Path | What |
|---|---|
| `overlays/firmware-extended/70-app-ai-assistant/scripts/01-install.sh` | `pip install printer-ai-assistant==<pinned> --hash=…`, copies `docs/` into the U1 part of `llms.txt` |
| `…/root/home/lava/moonraker/moonraker/components/ai_assistant.py` | One-line shim, like pushraker's |
| `…/root/usr/local/share/ai-assistant/moonraker.cfg` | U1 tools on: toolheads, RFID, `extended2.cfg`, firmware-config |
| `…/root/usr/local/share/ai-assistant/llms/printer.md` | U1 printer profile template |
| `…/root/etc/nginx/fluidd.d/ai-assistant.conf` | `/assistant/` location |
| `…/root/usr/local/share/ai-assistant/klipper.cfg` | `_PRINT_END_AI`, `_CANCEL_PRINT_AI` revert hooks |
| `…/root/usr/local/share/extended-pkg/{codex,opencode,claude-code}` | On-demand installers (checksummed) |
| `…/root/usr/local/share/firmware-config/functions/2x_settings_ai.yaml` | Enable/disable, choose runner, sign in/out |
| `62-app-fluidd/patches/04-ask-ai-button.patch`, Mainsail equivalent | The drawer button |
| `docs/ai_assistant.md` | User guide, including the privacy note: snapshots and logs go to the chosen provider |

Off by default and behind Advanced Mode, like the other apps.

## 8. Milestones

1. **`printer-ai-assistant` repository: `llms.txt` + read-only MCP +
   `/server/ai/mcp`**. Usable right away from Claude Code or Codex on a PC.
   Measure RAM on a U1 meanwhile.
2. **Moonraker component + `/assistant/` UI + opencode runner (free models)**.
   Chat works in the browser.
3. **P tier + change journal + print-end revert**, then the C tier with UI
   confirmations.
4. **Codex runner with device login**, then **Claude Code runner** (only if
   the RAM measurements allow it).
5. **X tier** (persistent changes with diff and backup), Fluidd/Mainsail button
   patches, docs. Submit to the Innovation Fund (Software).

## 9. Open questions

- Actual free RAM on the U1 during a 4-tool print with the camera on decides
  whether on-printer runners are viable or whether we go "tools on the printer,
  agent on the PC" by default.
- Should a running print be able to start a chat from a pushraker notification
  (e.g. a link from a "spaghetti detected" alert)?
- Multi-user: one shared session per printer, or one per browser?
