# QWETHOS — updated one-file notebook · 9 November 2026

## Default preset: uncensored 27B, 9 November 2026

The notebook now prefers **orcarouter Qwen3.8-27B Uncensored Q4_K_M**, with **16,384 context tokens, one slot and single-model inference**. On Kaggle select **T4 x2**, enable Internet and click **Run All**. No model Secrets are needed for this preset. Step 3 reads platform Secrets first, then supplies missing defaults:

```text
QW_ENABLE_27B=1
QW_27B_PROFILE=uncensored
QW_CONTEXT_PER_SLOT=16384
QW_SLOTS=1
```

The SHA-pinned 27B artifact is downloaded to scratch space; the existing 9B remains available on disk as a fallback. Step 4 prints the selected primary profile. Step 9 reads `state/llama.json` and prints the **actual** loaded profile, context and slots, including runtime fallback status. Successful 27B selection is `orcarouter-27b-uncensored-q4`; a 9B fallback is explicitly labelled. Explicit Secrets/environment settings override the preset. `QW_ENABLE_27B=0` disables prefetch; it does not prevent selection of an already attached verified 27B model.

The 27B download is roughly 18 GB in addition to the 9B fallback. Scratch storage may disappear between sessions, so old 9B-only cold/warm estimates below do not establish timing for this preset. For reuse, attach the exact SHA-verified 27B GGUF as a Kaggle Input and set `QW_ENABLE_27B=0` to avoid downloading another scratch copy. The existing snapshot mechanism saves the 9B, not the scratch 27B.

**Validation scope:** local startup/configuration and fallback checks; actual 27B GPU loading, throughput, coding quality and tool-call acceptance still need a live Kaggle run. The uncensored variant is a separate artifact from the official model and has no established Opus-equivalence result here. Remaining dated sections retain historical validation evidence.

> **Folder layout (14 Oct 2026):** this folder keeps only the notebook and this README. Everything else is under `support/`: `_QWETHOS_SUPPORT_BACKUP/` (earlier release tree: tests, docs, ledgers, the eight ChatGPT exports), `QWETHOS_EXHAUSTIVE_AUDIT/` (live-audit ledger and security findings), `build-tools/` (how the notebook is rebuilt and tested), `notebook-backups/` (previous notebook builds) and `kaggle-mcp.json` (the opencode/Kaggle session export). File names mentioned further down this README (`tests/`, `docs/`, `runtime/` ...) refer to `support/_QWETHOS_SUPPORT_BACKUP/`.

**Use this same `.ipynb` in Colab or Kaggle. In Colab select Runtime → Change runtime type → T4 GPU; in Kaggle enable an available NVIDIA GPU and Internet. Attach verified model inputs, then click Run All.** The payload restoration cell contains the complete current backend, 20 bundled Skill entry points including SKick, and integration/routing/update code; numbered cells run the setup stages. No separate source ZIP is required for startup.

This revision reconciles **8 supplied conversation exports, 177 prompt blocks, 146 distinct timestamp-bearing blocks / 140 distinct content-only prompts**, together with the actual code and the 98-item historical requirements ledger. Private transcripts and their credentials are not embedded in this notebook. Catalog entries are not installed integrations. Live Kaggle T4 ×2 acceptance of the core backend passed on 13–14 October 2026 (section below); Telegram, external-provider and Colab acceptance are still pending.


## Complete setup guide — fresh run, step by step (updated 2026-11-09)

This is the full, current walkthrough for getting QWETHOS online from zero and connecting a client (OpenCode, Cursor, Cline, Continue, Open WebUI, the OpenAI SDKs …). It reflects the **latest notebook: 13 cells, including an auto-setup cell at Step 6.5**. Where this differs from older notes further down, follow this section. Everything else in this README is kept as reference/audit history.

### What you need
- A free **Kaggle** account (Colab also works; this guide is written for Kaggle, which is the tested path).
- The file **`QWETHOS_COLAB_KAGGLE.ipynb`**.
- Time: **~30–45 min for the first (cold) run**; **~5–10 min on later (warm) runs**.

### 1. Import the notebook
Kaggle → **Create → New Notebook → File → Import Notebook** → upload `QWETHOS_COLAB_KAGGLE.ipynb`.

### 2. Session settings (right-hand panel) — set these BEFORE Run All
- **Accelerator: GPU T4 ×2** — required. Without a GPU the run stops at Step 4 with `No NVIDIA CUDA GPU detected`.
- **Internet: On** — required for the first run's downloads/build.
- **Persistence: Files only** — set it *while the session is running*. This is what makes the next day's run **warm** instead of re-downloading everything.
- **Environment:** "Latest" or "Pin to original" both work; pinning is slightly more reproducible across sessions.

### 3. Run it the right way
- Click **Run All** in the editor.
- **Do NOT** use *Save Version → Save & Run All (Commit)* to run it live: a commit run executes in a separate batch job (often with **no GPU**) and **kills the server when it finishes**, so you get no usable endpoint. Always use the interactive editor.

### 4. What the auto-setup cell does (Step 6.5) — you set nothing by hand
Step 6.5 runs automatically on Run All and writes, into `/kaggle/working/qwagent/config/user.json` (which persists):
- `strict_install_acceptance = False` — **resilient boot**: if an *optional* component (a security scanner, an extra browser, a proxy, a source repo) fails to install, it is **skipped with a warning** instead of aborting the whole backend. The core model + gateway still must pass. (A failed **core** venv still always stops the boot.)
- `peer_mode_enabled = False` — **single-model mode**. Dual-model "peer" cross-check needs **two *distinct* pinned models** (e.g. a 27B primary + a 9B secondary); the new preset uses the uncensored 27B as the primary and keeps the 9B on disk as fallback; simultaneous peer inference stays off. **Enabling peer with identical profiles crashes core startup** (`Peer models must be two distinct pinned GGUF profiles`).
- `omega_independent_judge = True`, `omega_strict_acceptance = True`.
It also sets `QW_QUICK_TUNNEL=1`, so a temporary public HTTPS URL is created for you. (Step 5's switchboard prints *before* Step 6.5, so it may still show the tunnel as "off" — that is display order only; the URL appears in Step 9.)

### 5. Wait for ONLINE, then read your endpoint
The earlier 9B-only cold-start estimate was ~30–45 min. The uncensored 27B preset adds a roughly 18 GB scratch download; its total startup time has not been measured live. Watch for:
- **Step 8: `QWETHOS ONLINE: HEALTHY`**
- **Step 9** prints your connection details:
  - `REMOTE API HTTPS (temporary quick tunnel): https://<random>.trycloudflare.com/v1` ← **your endpoint**
  - **Model: `qwythos-auto`**
  - **API key:** auto-generated in `state/api_key.txt` (or set your own — see *Optional extras*)
- A ready-made client config is written to `qwagent/client/opencode.json` (endpoint + key already filled in).

### 6. Connect a client (OpenCode etc.)
In any OpenAI-compatible client:
- **Base URL:** the `https://<…>.trycloudflare.com/v1` from Step 9
- **API key:** your key (from `state/api_key.txt`, or your own `QWYTHOS_API_KEY`)
- **Model:** `qwythos-auto`

Or import the generated `client/opencode.json` directly (Console → Files → *Download local client ZIP*).

### 7. Closing and reopening (warm restart)
- The endpoint is live **only while the Kaggle session runs**. Stopping the session (or a timeout) takes the endpoint down — Kaggle cannot keep a server process alive between sessions.
- Before stopping: confirm **Persistence = Files only**, then click **Stop Session**.
- Next day: open the notebook → **GPU T4 ×2 on → Run All**. Step 4 should print **WARM** — no re-download or rebuild, ~5–10 min. If it prints **COLD**, persistence did not survive (full download again): check Files-only was really on, or attach the model as an Input (below) to skip the download permanently.
- The quick-tunnel **URL changes every run**, so update it in your client each time. For a URL that never changes, use a **permanent Cloudflare tunnel** (below).

### Optional extras (Kaggle → Add-ons → Secrets, unless noted)
None of these are required for a working endpoint.
- **Your own API key:** `QWYTHOS_API_KEY=<long random text>` (otherwise a strong one is auto-generated). `QW_SHOW_API_KEY=1` prints the generated key in Step 9's output — clear the output before sharing.
- **Permanent public URL (stable across runs):** `CLOUDFLARE_TUNNEL_TOKEN` + `QWYTHOS_PUBLIC_URL` (free Cloudflare account + a named tunnel). This is the right way to get a fixed URL — lock it further with Cloudflare Access if you want. (Changing the gateway port does **not** help: the port binds to `127.0.0.1` only and is never exposed; external access is the HTTPS tunnel, and the API key guards `/v1`.)
- **Better web search from a cloud IP:** keyless DuckDuckGo is already on. For better results add `TAVILY_API_KEY` (free tier, built for AI agents) or `BRAVE_SEARCH_API_KEY`. Keyless scrapers (SearXNG / free-search-api) are **not recommended on Kaggle** — a cloud datacenter IP gets blocked/CAPTCHA'd by the engines they scrape.
- **Skip the model download entirely:** attach `Qwythos-9B-v2-Q6_K.gguf` as a read-only **Kaggle Input dataset** → instant mount, zero download on every run (the most reliable speed-up; does not even depend on persistence).
- **Other opt-ins** (see the switchboard Step 5 prints for exact Secret names): browser automation `QW_ENABLE_BROWSER=1`; GitHub MCP `GITHUB_TOKEN` + `QW_ENABLE_GITHUB_MCP=1`; Telegram control; vision projector `QW_REQUIRE_VISION=1`; browser-client CORS `QW_CORS_ORIGINS=…`; 27B prefetch is now on by default; `QW_ENABLE_27B=0` skips it. Peer inference stays off in Step 6.5.

### Security notes
- The gateway binds to **`127.0.0.1` (loopback) only** — the local port is never reachable from the internet, so changing it adds no real security. External access is the HTTPS tunnel; the **API key** is the real guard on `/v1`.
- **Never share the tunnel URL and the API key together** publicly. Clear any notebook output containing a key before sharing the file.

### Troubleshooting (issues seen in practice)
- **`Installation acceptance failed` / `INSTALLATION_FAILED`:** an optional component failed to install (often Internet off, a transient rate-limit, or a Kaggle base-image change invalidating a venv). The Step 6.5 `strict_install_acceptance=False` makes this non-fatal. If it still aborts, confirm **Internet is On**, then run the diagnostic cell below.
- **`No NVIDIA CUDA GPU detected` (stops at Step 4):** GPU is not enabled for this run. Turn on **GPU T4 ×2** in the editor, and make sure you are running **interactively**, not via Save Version/Commit (commit runs often have no GPU).
- **`Core startup failed (exit 1)` at CORE_STARTUP:** the real cause is in **`logs/notebook-start.log`**, not in the Step 7 traceback. A known cause: enabling peer mode with identical primary/secondary profiles (`Peer models must be two distinct pinned GGUF profiles`). The current notebook keeps peer **off**, which avoids it.
- **Diagnostic cell** — add as a new cell after a failed boot, run only that cell, read/share its output:
  ```python
  import json
  from pathlib import Path
  R = Path('/kaggle/working/qwagent')
  lc = R/'state'/'lifecycle.json'
  if lc.exists():
      d = json.loads(lc.read_text())
      print('required_components:', json.dumps(d.get('required_components', {})))
      print('verification:', json.dumps(d.get('verification', {}))[:1500])
  else:
      print('lifecycle.json missing (supervisor crashed early)')
  nl = R/'logs'/'notebook-start.log'
  print('\n--- notebook-start.log (last 120 lines) ---')
  print('\n'.join(nl.read_text(errors='replace').splitlines()[-120:]) if nl.exists() else '(missing)')
  ```

### What changed in this build (vs the shipped notebook)
- `notebook_boot.py` now honours `strict_install_acceptance` on the notebook entry path (it previously ignored the flag and aborted unconditionally); a failed core venv still always aborts.
- A **Step 6.5 auto-setup cell** was added — the notebook is now **13 cells** (older sections below say 12).
- **Peer mode is off by default** in Step 6.5 (identical default profiles made it crash on 2×T4).
- **No pinned dependency versions were changed**; the SHA-pinned integrity model is intact, and there is no auto-update of pinned deps (that would weaken the supply-chain guarantees).

## Feature checklist — everything asked for, 14 October 2026

Built from all 177 prompt blocks (141 distinct) of the eight ChatGPT exports in `support/_QWETHOS_SUPPORT_BACKUP/Qwethos Conversation/` plus the Kaggle/opencode session, and checked against the code inside the notebook. **LIVE** = ran on Kaggle T4 ×2 on 13–14 Oct. **LOCAL** = implemented and tested only with fakes/offline fixtures. **OPT-IN** = off until you add the Secret named. Step 5 of the notebook prints the same switchboard for your current run.

| You asked for | Status | Notes / switch |
|---|---|---|
| One notebook, Run All, usable by a non-technical person | LIVE | Step 1–11; Step 4 reports `COLD` / `PARTIAL` / `WARM_FILES_RESTORED` / `SAME_SESSION`. |
| Kaggle T4 ×2 first; Colab and other Jupyter hosts too | Kaggle LIVE; Colab/generic LOCAL | Colab has not been re-run since the fixes; an earlier Colab run failed at core startup (cause never inspected). |
| Uncensored, strong local model | LIVE (9B) | Qwythos-9B-v2 Q6_K, SHA-256 verified, reasoning model, tool calls work. |
| 27B + 9B as equal peers, work shared, not parent/child | LOCAL, OPT-IN | `QW_ENABLE_27B=1` (needs 2 GPUs; fetches the pinned Qwen3.8-27B, `QW_27B_PROFILE=official` or default `uncensored`) or attach a 27B GGUF as Input. The planner then picks the CPU-backed 9B peer. Never run live. **Qwythos-27B-v2 does not exist yet** (Hugging Face listing of `empero-ai`, 14 Oct: only Qwythos-27B-v1 and 9B-v2). |
| Swap in a better model later without editing code | LOCAL | `model_registry.py`: pinned hash + revision, explicit activation. |
| API endpoint + key usable from any tool | Local endpoint LIVE; public URL see below | OpenAI-compatible `/v1/chat/completions`, `/v1/models`, SSE, tool calls. Model name `qwythos-auto` (or `qwythos-current`). Step 9 prints base URL, model, curl and Python snippets. Not built: an Anthropic-style `/v1/messages` endpoint. |
| Reachable from outside Kaggle | LOCAL, OPT-IN | `QW_QUICK_TUNNEL=1` gives a temporary no-account URL (and rewrites `client/opencode.json`, `CONNECT.txt` and the client ZIP to that URL, which previously kept the local address); permanent: `CLOUDFLARE_TUNNEL_TOKEN` + `QWYTHOS_PUBLIC_URL`. Choose your own key with `QWYTHOS_API_KEY`; `QW_SHOW_API_KEY=1` prints it. |
| Browser-based tools calling the API directly | LOCAL, OPT-IN | `QW_CORS_ORIGINS=https://your-app` (or `*`). Without it the browser's unauthenticated preflight was answered 401. No cookies/credentials are ever allowed; the key is still required. |
| Big enough context for coding agents | LOCAL | Was 8192. Now sized from VRAM (9B on two T4: 32768 × 2 slots, output 8192; 27B: 16384). Override with `QW_CONTEXT_PER_SLOT` / `QW_SLOTS`. If a size does not fit, the runtime falls back step by step to 8192. |
| Images (GPT/Claude-style vision) | LOCAL, OPT-IN | `QW_ENABLE_VISION=1` downloads the SHA-pinned projector. |
| Web search, fetch, scraping | Keyless LIVE; keys LOCAL | DuckDuckGo search (rate-limits after repeated calls: now retried once and reported as a clean `ok:false` with the failure type instead of a raw tool error), fetch with SSRF/DNS guards. Brave/Tavily keys are optional; **before 14 Oct a Brave key never reached the toolbox** (the notebook read `BRAVE_API_KEY`, the toolbox `BRAVE_SEARCH_API_KEY`, and the supervisor never forwarded it). Fixed, not yet run live. |
| MCPs: Serena, Semgrep, Context7, Repomix, toolbox | LIVE | 6 services, 94 tools, session handshake on protocol 2025-11-25. |
| Skills (SKick, Superpowers, Trail of Bits, Playwright CLI, Browser Harness, own cyber/purple-team skills) | LIVE (listed) | 35 skills in 5 sources. Matt Pocock skills, Ponytail server and others are catalogued, not installed. |
| Browser use / BrowserCode / computer use | LOCAL, OPT-IN | `QW_ENABLE_BROWSER=1` (Playwright MCP, Chromium ~1.5 GB). Client-side computer use is configuration only. Never run live. |
| GitHub MCP | OPT-IN | `GITHUB_TOKEN` + `QW_ENABLE_GITHUB_MCP=1`. |
| Prompt enhancement from earlier context | LOCAL | Applied in the mission API and the Telegram relay, not to plain chat calls. |
| Long tasks with an independent judge, watchdog, resume after interruption | LOCAL | Missions, checkpoints, judge gate and watchdog exist in code; no multi-hour live run was done. State survives only if the files survive. |
| Telegram control (Hermes/OpenClaw style) | LOCAL, OPT-IN | `QW_TELEGRAM_ENABLE=1` + token + allow-lists. Not a replica of those products. |
| Cybersecurity doctrine, purple-team lab, reverse-engineering resources | LOCAL | Doctrine/skills bundled; three synthetic lab cases. HexStrike, Ghidra MCP, Gepetto, PentestGPT, Garak and similar are **catalogued only** and need an isolated host. REA (`rea-agents`, catalog id `rea-agents`) has its own first-class catalog entry and skill doctrine (`authorized-reverse-engineering`); it installs and runs client-side only (`npx rea-agents setup`, operator-verified 17 October 2026), never inside the QWETHOS/Kaggle host, and is not auto-installed. |
| Repos/plugins/skills kept up to date | LOCAL | GitHub head watcher on by default; single-file skills staged with your approval. Multi-file packages, MCP schema changes and **automatic rollback of an incompatible upstream MCP are not built**. |
| Strands Decider routing | LOCAL, OPT-IN | `QW_STRANDS_DECIDER_ENABLED=1`. |
| Operator console / dashboard | LOCAL | `/omega/console`; the state routes need the API key. |
| Close the session, come back next day without redoing everything; not having to Run All every time | Mechanism LOCAL | Persistence = Files only (Kaggle, best-effort, untested here) **or** the snapshot dataset (`QW_SNAPSHOT_DATASET` + `KAGGLE_API_TOKEN`) **or** the model as an Input. Python variables are never restored, so after a finished session Run All starts at Step 1 and skips the heavy work. While the session is still alive nothing has to be run (the services are detached from the notebook), and a repeated Run All **attaches** to a healthy backend with unchanged config/Secrets instead of restarting it (`QW_FORCE_RESTART=1` forces a restart). |
| Security fixes | Serena shell bypass (QW-SEC-001) fixed in source, LOCAL | QW-SEC-002/003 fixed; QW-SEC-004…011 open (see `support/QWETHOS_EXHAUSTIVE_AUDIT/`). |

**Not possible or not built, said plainly:** free 24×7 uptime (Kaggle caps a session at about 12 h and GPU quota at 30 h/week); searching "dark web at any cost" (only public web search/fetch exists; Tor, authenticated or private sources are not built); closing "482 team issues" (the issue report was never supplied); a measured quality match with Claude or GPT (a 9B/27B local model is a different class, and no benchmark has been run); a signed release.

## Kaggle live status and resume behaviour — 14 October 2026

**Verified live on Kaggle (GPU T4 ×2, 13–14 October 2026):** platform detected as Kaggle with root `/kaggle/working/qwagent`; `health_state: HEALTHY`; MCP discovery 6/6 (serena, semgrep, ddgs, context7, repomix, toolbox; 94 tools) over protocol `2025-11-25` with the session handshake; a real model reply and a real tool call through the gateway with the SHA-verified 9B Q6_K model (7.46 GB). The fixes behind this: Kaggle checked before Colab (Kaggle sets `COLAB_RELEASE_TAG`), `httpx` in the toolbox environment, MCP handshake/protocol alignment (`mcp-proxy` caps `mcp<2`, so `2026-07-28` is unreachable), and the port resolver (no conflict occurred live; the conflict case is tested locally only). Only one model ran: the dual-peer 27B + 9B mode needs a 27B GGUF Input that was never attached.

**Not yet verified live** (source changes, tested locally only): the Serena shell-authorisation fix (QW-SEC-001: `execute_shell_command` was auto-granted as read-only), gateway chat-request validation, concurrent Secrets lookup (Step 3 spent about 350 s asking for 35 Secret labels one at a time), the CUDA-build / model-download overlap in `processes.start_llama`, the Step 4 continuity report, the Step 7 progress lines, the Step 9 live gateway check, `trust_env=False` on the last two httpx clients (QW-SEC-002/003), the automatic context sizing (32768 × 2 slots on two T4 for the 9B), attach-instead-of-restart, the Brave key forwarding, the ddgs retry, the in-process cache of model hash checks (a 7–19 GB file was re-hashed about six times per start), opt-in CORS, the opt-in quick tunnel, the 27B + 9B download, the vision switch and the Kaggle-Dataset snapshot. The other findings in `support/QWETHOS_EXHAUSTIVE_AUDIT/SOURCE_SECURITY_FINDINGS.md` (QW-SEC-004 to 011) are open.

**Local test status.** The 46-suite runner on Windows gives 30 pass / 16 fail, identical before and after these edits. The failures are not notebook defects: `notebook_boot_contract` needs Linux/CUDA; four expect an earlier release layout or a notebook file that no longer exists, or files of the full release tree that the scratch test tree lacks (`audit_current_release_contract`, `one_click_repeatability`, `universal_notebook_repeatability`, `conversation_reconciliation_regression`); `live_acceptance_contract` uses a fake tool list without `inputSchema`, which the current code requires; `protocol_regression` still asserts the old `_meta` envelope that the protocol alignment removed on purpose; `regression_rc2` flags `capture_output=True` in the opt-in `extended_acceptance.py` (the project's bounded-capture policy — a real but minor deviation that predates these edits and is not changed here); the remaining eight need Linux `fcntl`, symlink privilege or POSIX permission bits. These tests were written against an older runtime and have not been updated; they were not run inside a Kaggle VM.

### What survives when you close the session

| Situation | Still on disk | Step 4 prints | Time (estimate, not yet timed live) |
|---|---|---|---|
| Same VM, cells or kernel re-run | dependency envs, llama.cpp build, model; services may still run | `SAME_SESSION` | about 5–10 min: services restart; nothing is reinstalled or re-downloaded |
| New session, Kaggle **Persistence = Files only** | `/kaggle/working`, restored by Kaggle | `WARM_FILES_RESTORED` | similar, plus Kaggle's restore time |
| New session, no persistence | nothing | `COLD` | about 30–45 min: dependency installs, CUDA build, 7.46 GB model download |

Python variables are never restored, so Run All always starts at Step 1; the saving comes from files that survived. The code reuses them as follows: a dependency env is reused when its requirements stamp matches and `pip check` is clean (`install._ensure_venv`), the llama.cpp build when the binary, its stamp and `--help` all pass (`processes.ensure_llama_build`), the model when the GGUF exists and its SHA-256 matches (`model.resolve_model`). Anything that fails these checks is rebuilt automatically, so a partial restore is slower but safe.

Kaggle's Persistence setting (Session options → Persistence → **Files only**) is best-effort, applies to interactive sessions only (not Save Version), must be enabled before the session stops, and is limited by the 20 GB working directory. Whether it keeps venvs, binaries and the 7.46 GB model intact has not been tested here: run once, stop, start again, and read the Step 4 line. Attaching the GGUF as a read-only Input skips the download in every case. A second safety net that does not depend on Persistence: Secrets `QW_SNAPSHOT_DATASET=<user>/<name>` and `KAGGLE_API_TOKEN` make Step 11 upload the environments, binaries, the 9B model and a consistent copy of the mission/memory databases to a private dataset after a cold build; attach that dataset as an Input once and Step 4 restores from it (SHA-256 checked, archive members validated) when nothing else survived. Tested locally with a fake `kaggle` CLI only. Colab erases the VM disk on disconnect; `QW_DURABLE_STATE_DIR` on a Drive folder keeps only the mission/state databases.

## Colab + Kaggle packaging and current live status — 12 October 2026

This is the only editable notebook. README.md contains the detailed guide outside the notebook; it is not a runtime dependency. A solid XZ-compressed ZIP keeps all **85 backend files**, all SKick runtime/Skill/helper/test/documentation text, the other bundled Skills, the catalog and integration code in this file. The original **logo.png and icon.png** are restored from SKick commit `4a9988bf2b8143067ac181ab3ec20e590b4fd13a` only after exact size and SHA256 checks; already verified copies are reused. A failed branding download is reported and does not disable backend functionality. Favicons and the SVG remain embedded. Internet is therefore required for first-time branding restoration as well as dependency/model downloads.

Only four decorative `assets/readme/*.webp` pictures and their README image tags were omitted at the owner's request. No README instructions, `SKILL.md`, runtime functions, plugin/MCP catalog records or tests were dropped. The runtime variant contains **334 original SKick files inline + two restored original branding assets**, and an additional `QWETHOS_PACKAGING.json` records the exact exclusions and upstream provenance. Original upstream manifests retain their historical hashes; full-source checks requiring omitted README pictures are not runtime-variant checks.

Colab host signals now take precedence over a stray `/kaggle/input` directory or Kaggle API URL. Fresh default roots are `/content/qwagent` on Colab and `/kaggle/working/qwagent` on Kaggle. Platform Secrets are read only for the detected host. When updating a previously executed revision, restart the kernel first to clear imported module objects; preserve reusable GGUF files on a mounted input directory rather than assuming kernel restart creates persistent storage.

Observed live Colab test of the preceding full-size revision: one Tesla T4 with 14,913 MiB free; 84 backend and 340 original SKick files restored; isolated dependency installation reached core startup. The platform-label mismatch found in that test is corrected in this revision. **That preceding Colab run later failed core startup (exit 1). Its underlying private-log cause has not yet been inspected; it is not marked fixed or passed. Model generation/MCP acceptance remains pending.** Earlier 340-file and offline test reports below are historical evidence, not a live acceptance result for this variant.

Kaggle's current UI rejected the earlier 3.45 MiB import above its displayed 1 MB limit, then accepted the 905,244-byte portability revision as 884.03 KB and created the private notebook. The subsequent local diagnostic revision remains below that limit; its latest source has not been synchronized to the cloud copies while desktop work continues. This revision is checked below 1,000,000 bytes without saved outputs. Do not save model responses or large execution output into the shareable file; use Colab's “Omit code cell output when saving” setting for handoff. Each teammate has their own runtime, Secrets, model inputs and GPU allocation; sharing notebook source does not share the running VM.

Free Colab prioritizes interaction through its notebook UI and can terminate sessions that use a web UI as the primary interface. A hosted team service needs an appropriate runtime/account; this notebook does not guarantee 24/7 availability. [Colab FAQ](https://research.google.com/colaboratory/faq.html).

## Update handling added on 12 October 2026

The running watcher monitors **61 bundled GitHub identities**, plus **up to 50 explicitly tracked extra public repositories**, and **46 direct dependency pins across the bundled Python environments and npm**. Separate environment pins remain separate comparisons. Successful metadata is cached for 24 hours; the default watcher wakes every six hours and checks bounded batches. Newly due/oldest-attempted sources get priority. Network failures back off; GitHub rate-limit responses set a shared cooldown that a refresh cannot bypass. Deferred/failed checks never present old commits as fresh successes; last-good metadata is kept separately.

In the authenticated console, open **Tools & Skills, then Updates** to refresh reports, check a small batch, track an extra GitHub `owner/repository`, inspect plans and record review evidence against the **exact 64-character plan digest**. Tracking/baselines grant no execution permission and cannot replace bundled reviewed pins. Changed versions/evidence reset review; stale, failed or superseded observations cannot be reviewed as current updates. Recording review **does not install, activate or certify an executable upgrade**. Normal chat/login remains usable if optional update records are unavailable.

Registered single-file Skills stage immutable commit content for owner review. The stage queue now rotates fairly and backs off failed downloads. Watcher-driven staging refuses stale metadata, and a GitHub cooldown suppresses its network calls. Missing already-approved Skill files or catalog projections can be restored automatically from verified snapshots. Edited files and corrupt snapshots are blocked. Exact-digest activation and prior-approved-version rollback remain available. Registration stays limited to eligible bundled pinned Skill sources.

PyPI plans include release metadata evidence and Python requirements; npm plans include registry integrity metadata and the reported Node engine requirement. Both retain the old pin as a proposed rollback target. A compatible **host Python requirement is not a runtime compatibility test**. Registry metadata does not prove downloaded artifact verification or that MCP schemas, CUDA behavior and transitive dependencies work together. Pre-release/yanked/deprecated candidates are not proposed as upgrades; pins ahead of the registry are reported. No production pins changed in this revision.

Run the CLI with the installed core interpreter and `PYTHONPATH` pointing at the restored runtime. Its default state location follows `QWAGENT_ROOT`, `QW_DURABLE_STATE_DIR` and an explicit `QW_EXTENSION_STATE_DIR` on Colab and Kaggle:

```sh
python -m qwagent.extension_watch status
python -m qwagent.extension_watch track --repository OWNER/REPOSITORY --baseline-sha FULL_40_CHARACTER_SHA
python -m qwagent.extension_watch check --dependencies
python -m qwagent.update_review plans
python -m qwagent.update_review preview --id PLAN_ID
python -m qwagent.update_review review --id PLAN_ID --digest EXACT_PLAN_SHA256 --notes "Your actual source/dependency/test review evidence"
```

Replace placeholders with actual identities/evidence. Extra tracking may omit a baseline; the first observation is discovery, not approval. Stop extra monitoring with `extension_watch untrack --repository OWNER/REPOSITORY`.

**Coverage limits:** the VM needs Internet and must keep running. Models, OS packages, release binaries, transitive dependencies and arbitrary unregistered repositories are not universally monitored. Automatic compatibility repair, arbitrary executable upgrades and unattended pin promotion remain unimplemented. Existing configured Telegram update notifications remain available; no duplicate sender was added.

API contracts: [GitHub rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), [PyPI JSON API](https://docs.pypi.org/api/json/) and [npm Registry API](https://github.com/npm/registry/blob/main/docs/REGISTRY-API.md).

**Current verification:** nine local test groups passed: fair queues/backoff/cooldown, public transport boundaries, package versions/host requirements, digest/freshness/tamper checks, missing-file recovery/drift refusal, watcher credential isolation and real ASGI console authorization/actions. All 60 backend Python modules and notebook cells parse with Python 3.11 grammar; JavaScript syntax is checked. The standalone version-parser fixture used pip's real packaging 26.2 parser; production core remains pinned to packaging 25.0. Actual public metadata probes against GitHub `microsoft/playwright-cli`, PyPI `fastapi` and npm `repomix` succeeded, without installing or executing upstream code. Browser interaction for the new controls and live GPU/model/provider acceptance remain pending.

The single notebook has **12 cells, 420 inline entries and 20 bundled Skill entrypoints**, with no saved output. Two complete offline Run All passes restored **420 files, then zero changes**. Every restored file matches the archive; all embedded Skills are unchanged. Failed startup blocks later ONLINE/endpoint cells, earlier-cell reruns invalidate readiness, corrupt payloads are refused, and the update receipt makes no metadata network calls. Size: **757,511 bytes**, below 1 MB. Archive SHA256: `6118ab4415d2883befaa9323e358bb2fea88038f7dd29219c21e2b133a31365b`.

These changes are local. Existing cloud copies still need this revision and fresh live acceptance; the preceding Colab exit-1 private-log cause remains uninspected.

## First setup

1. Upload `QWETHOS_COLAB_KAGGLE.ipynb` to **Colab**, or import the same file into **private Kaggle**. Colab: select T4 GPU. Kaggle: enable GPU (T4 ×2 if available) and Internet. Linux NVIDIA Jupyter is also source-supported; native Windows/macOS backend startup is unsupported. Your Windows client can use the remote API.
2. Prefer attaching model GGUF files as reusable read-only Kaggle Input datasets. For two models attach one approved 27B and the Qwythos 9B. For vision attach the projector matching that exact 27B profile. A missing 27B does not cause a 27B download. The approved small 9B can download only when enabled and disk admission succeeds.
3. Set `QWYTHOS_API_KEY` in Kaggle Secrets (or Colab Secrets). Use a new private key: historical uploaded logs contain credential-like values and must not be reused publicly. Allow this notebook to access the Secret. Do not paste keys into cells or chat.
4. For an API reachable from your laptop, configure your own named HTTPS tunnel and set `CLOUDFLARE_TUNNEL_TOKEN` and `QWYTHOS_PUBLIC_URL`. Internet ON alone supplies no remote URL. If these are absent, startup exposes a local endpoint only.
5. Click **Run All**. The numbered cells verify/restore embedded code, read platform Secrets, restore configured durable state, plan models from detected hardware, install isolated dependencies, and start services using the **installed core interpreter**, rather than relying on notebook-kernel packages.
6. Wait for `QWETHOS ONLINE`, inspect the actual acceptance result and use the printed `REMOTE API HTTPS` origin. If `REMOTE ACCESS NOT ACTIVE` appears, remote access still needs setup. Keep the GPU session running while using the API.

## If Step 4 says initialization is missing

`Run QWETHOS initialization first` means `_qw_begin_step` was absent from the current Python kernel. Step 1 creates that helper; it does not survive a kernel/runtime restart. The traceback alone does not tell us whether earlier cells were skipped or the kernel restarted. Previously displayed output is not evidence that the current kernel ran those cells.

On Colab or Kaggle, run **all cells from the first code cell, Step 1**, and wait for **Step 2 (embedded source restore)** and **Step 3 (host/Secrets)** before Step 4. If an earlier cell fails, fix and rerun that cell before continuing. An updated notebook should be opened/imported as a complete notebook; copying only the Step 4 cell cannot initialize its prerequisites.

The updated messages name the current step and the missing prerequisite. Sequential startup checks remain in place: a failed earlier stage cannot be bypassed to print ONLINE. No model/dependency download is attempted by this initialization-error branch.

## Client connection

| Client field | Value |
| --- | --- |
| Base URL | `https://YOUR_CONFIGURED_DOMAIN/v1` |
| API key | Your private `QWYTHOS_API_KEY` |
| Model | `qwythos-auto` |
| Local notebook-only base | `http://127.0.0.1:8000/v1` |
| Generated OpenCode config | `qwagent/client/opencode.json` under the printed notebook root |

The hostname above is a placeholder, not an issued endpoint. Any client must actually support the API's chat, streaming and tool schemas. Client-native GPT/Claude require their separate provider accounts; their weights and proprietary app tools are not running on the Kaggle GPUs. Ponytail is an optional client plugin.

## Model inputs and routing

| Role | Profile | Expected attached file |
| --- | --- | --- |
| Primary candidate | `orcarouter-27b-uncensored-q4` | `orcarouter_Qwen3.8-27B-Uncensored-Q4_K_M.gguf` |
| Alternative primary | `qwen3.8-27b-official-q4` | `Qwen3.8-27B-Q4_K_M.gguf` |
| Small model / equal peer | `qwythos-9b-v2-q6` | `Qwythos-9B-v2-Q6_K.gguf` (approved Q5/Q4 variants also supported) |
| OrcaRouter vision | matching primary projector | `mmproj-orcarouter_Qwen3.8-27B-Uncensored-bf16.gguf` |
| Official vision | matching primary projector | `mmproj-Qwen3.8-27B-Q8_0.gguf` |

Runtime checks the actual file SHA256 against the approved profile. Two T4 GPUs have separate VRAM; the notebook never treats them as one contiguous 30 GB device. The automatic profile may put the 27B across both GPUs and use a **CPU-backed 9B peer** when system RAM permits. CPU-backed peer reasoning can be slow. Model cooperation is coordinated inference, not merged neural weights.

Simple requests may use one model; difficult tasks and uncertain tool requests may use equal-peer review. Calibration uses recorded tool-call results, not a model-size assumption. Missing peers permit an explicitly reported solo route unless `QW_REQUIRE_PEERS=1` requests strict failure. No real benchmark here proves that either model or the pair is the best choice.

Changing models later uses the embedded `qwagent.model_registry` CLI and requires an immutable upstream revision, file digest, compatible GGUF architecture, matching projector where needed, and a restart/live test. It does not silently install a newly advertised model.

## Options — no routine notebook source edits

Set these in the notebook's environment or supported Kaggle/Colab Secrets. Environment values take precedence over Secrets. A configured option does not certify live success.

| Setting | Default | Meaning |
| --- | --- | --- |
| `QW_AUTO_DOWNLOAD_SMALL` | `1` | Allow approved small-model download if no reusable model and sufficient disk; use `0` for attached-input-only |
| `QW_MODEL_INPUT_ROOTS` | platform defaults | Additional mounted model directories, separated with Linux `:` |
| `QW_ENABLE_PEERS` | `1` | Permit resource-admitted selective peer cooperation |
| `QW_REQUIRE_PEERS` | `0` | Use `1` to block startup if a verified pair is unavailable |
| `QW_REQUIRE_VISION` | `0` | Use `1` to require compatible attached projector and actual vision activation |
| `QW_ENABLE_BROWSER` | `0` | Use `1` to install/start the pinned Playwright browser path; action permissions still apply |
| `QW_ENABLE_GITHUB_MCP` | `0` | Use `1` with a scoped `GITHUB_TOKEN` for the GitHub MCP path |
| `QW_DURABLE_STATE_DIR` | unset | Existing private, writable persistent mount for DB snapshots and approved Skill lifecycle state |
| `QW_TELEGRAM_ENABLE` | `0` | Use `1` with all owner/bot Secrets below |
| `QW_VERIFY_MCP_DISCOVERY` | `1` | After core startup, verify non-empty MCP tool catalogs and toolbox `system_status`; failure blocks ONLINE. `0` explicitly skips this gate and reports NOT_RUN |
| `QW_EXTENSION_AUTO_CHECK` | `1` | Read-only bounded upstream commit checks while the backend runs |
| `QW_EXTENSION_POLL_SECONDS` | `21600` | Six-hour polling interval; successful per-source metadata is cached for 24 hours |
| `QW_EXTENSION_MAX_CHECKS` | `30` | Maximum GitHub metadata requests per watcher cycle |
| `QW_DEPENDENCY_AUTO_CHECK` | `1` | Also check bundled direct PyPI/npm version metadata |
| `QW_DEPENDENCY_MAX_CHECKS` | `12` | Maximum package-registry metadata requests per watcher cycle |
| `QW_EXTENSION_STATE_DIR` | runtime/durable state | Optional explicit private updater state directory, shared by CLI and console |
| `QW_EXTENSION_AUTO_STAGE` | `1` | Stage registered single-file Skills for review; does not activate |
| `QW_EXTENSION_TELEGRAM_APPROVAL` | `0` | Enable exact-digest owner approval/rollback commands |
| `QW_STRANDS_DECIDER_ENABLED` | `0` | Optional advisory localhost Strands sidecar; no sidecar/model auto-install |
| `QW_STRANDS_DECIDER_URL` | `http://127.0.0.1:8099` | Explicit localhost sidecar port |
| `QW_STRANDS_DECIDER_MIN_CONFIDENCE` | `0.90` | Low-confidence/invalid decisions fall back to deterministic routing |

Optional tool Secrets: `HF_TOKEN`, `BRAVE_API_KEY`, `TAVILY_API_KEY`, `CONTEXT7_API_KEY`, `GITHUB_TOKEN`. Feature availability depends on real credentials, package installation and reachable services.

## What's present and what needs deployment proof

| Conversation requirement group | Current implementation and evidence boundary |
| --- | --- |
| One notebook, repair/re-run | Embedded checksum-verified backend + SKick runtime variant (334 original files inline; original logo/icon restored by verified download); repeat bootstrap checked offline |
| Coding and repository work | Workspace tools, compare-before-write edits, diffs/backups, Git workflows, mission verification; consequential writes remain permission-scoped |
| Context-aware prompting | Context compiler, Omega retrieval/memory, prompt enhancement; conversation history must be privately ingested, not assumed accessible |
| Long tasks, steer/queue, judge | Durable missions/checkpoints, separate queued/steered input, monitoring and review paths; no unlimited-compute or correctness guarantee |
| Online research | Brave/Tavily/DDGS paths, source URLs, bounded public fetch and transport checks; real search providers not tested on this host |
| MCP | Protocol/schema/error handling and discovery; Serena, Semgrep, Context7, DDGS, Repomix, toolbox paths; real installation/handshake/tool calls are required |
| Browser | Optional isolated Playwright path and action gates; actual browser task remains live pending |
| Computer use | Bundled opt-in local stdio runner with seven desktop tools and mandatory local consent; source/fixture tests pass, real desktop qualification pending |
| Skills/plugins | 85 catalog records, 26 pinned discovery repositories and 20 bundled Skill entry points; catalog-only entries are not working plugins |
| BrowserCode/OpenTabs | Catalog and routing knowledge; separate client/browser setup and qualification, not a server-native installed MCP |
| Reverse engineering/security | Evidence-oriented Skills, scoped lab routing and synthetic Purple-Team cases; Ghidra/IDA/HexStrike/Garak etc. need their own isolated tool qualification |
| Telegram | Owner-allowlisted relay, mission submission/status/pause/resume/cancel and updates; Bot API deployment/recovery remains untested here |
| Auto-updates | Fair GitHub polling plus bundled direct PyPI/npm version checks, retry/backoff/cooldown, exact-digest metadata review plans, registered Skill staging, missing approved-file recovery and prior-approved Skill rollback; arbitrary executable upgrades/compatibility repair remain unimplemented |
| Strands Decider | Optional localhost confidence-gated advisory role ordering; does not grant permissions, and its 2B model is not bundled |
| Operator console | Authenticated interactive chat, task controls/events, file delivery, candidate/package reviews and integration status; browser/API tested locally with model fixtures |
| Persistence | SQLite backups use closed connections and verified snapshots; selected DBs and managed Skills only; no built-in encryption/full workspace or browser-session backup |
| One endpoint | Authenticated OpenAI-compatible API after successful boot; public HTTPS requires a configured working tunnel |
| 482 reported issues | Original individual findings/report absent; cannot certify closure |
| 24/7 free GPU | Cannot be guaranteed by an ephemeral notebook; stopped GPU session stops the backend |
| All deep/dark-web sources | Public research works by supported paths; private access needs authorized sessions; broad dark-web access is not implemented |

## Interactive console and local client

After verified startup, open the printed **OPERATOR CONSOLE** URL (`/omega/console`) and enter your private API key. The public page is only a sign-in shell. The key stays in page memory; disconnect clears private content and aborts outstanding requests. The existing `/omega/operator` snapshot remains available.

- **Chat:** interactive replies or background tasks, with stored conversation messages.
- **Tasks:** pause, resume, cancel, steer, queue and view events; steer/queue affect the next step and do not silently interrupt the active step.
- **Files:** document upload/indexing, seven artifact formats, authenticated artifact download and local client ZIP download.
- **Reviews:** inspect improvement candidates, run their evaluations, record your actual security/judge evidence, canary, promote or roll back. No fabricated review result is supplied by the UI.
- **Tools & Skills / System:** active metadata, upstream catalog qualification labels, lifecycle records and current acceptance reports.

For a multi-file Skill, choose a ZIP with `SKILL.md` at its root and a matching `package-*` name. Up to 100 UTF-8 text/code assets are allowed within 2 MiB expanded total and 256 KiB per file. Read each full asset, enter the exact staged SHA256 digest and review notes, and explicitly opt in to reviewed helper assets. Traversal, symlinks, binary assets, malformed JSON/Python and case-colliding paths are refused. Python syntax must fit Python 3.11. Activation and rollback never execute helpers; rollback only restores a previously approved version. Active source and copied catalog assets are hash-verified. Without a configured private writable durable mount, these versions remain session-local.

The local client ZIP refreshes approved Skills on delivery, includes generated OpenCode configs and `qwethos-desktop.py`, and blocks known provider/API credential values. Set `QWYTHOS_API_KEY` locally rather than storing it in the ZIP. Read `DESKTOP_SETUP.md`, install optional `PyAutoGUI==0.9.54` in a local desktop venv, and adjust the Python/script paths in the disabled desktop MCP entry before enabling it. `QW_LOCAL_DESKTOP_ENABLE=1` is required on the local process. Screenshot, click, ASCII typing, hotkey, scroll and HTTP(S) URL opening each require local consent; a missing consent UI denies the action. There is no network listener or arbitrary shell tool. Input targets the focused window and the primary monitor; real OS display permissions and behavior still need local verification.

The adapter follows [stable MCP stdio transport](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) and [PyAutoGUI's documented API/fail-safe](https://pyautogui.readthedocs.io/en/latest/). Its protocol and consent behavior were fixture-tested; those references and tests do not certify actual desktop interaction.

## Telegram

Configure `QW_TELEGRAM_ENABLE=1`, `QW_TELEGRAM_BOT_TOKEN`, `QW_TELEGRAM_ALLOWED_CHAT_IDS` and `QW_TELEGRAM_ALLOWED_USER_IDS`. The relay starts only after successful backend launch. Use `/do`, `/research`, `/code`, `/job`, `/pause`, `/resume`, `/cancel`, `/updates` and `/mode task` according to the relay's help.

Managed Skill updates use `/manageskill`, `/stageupdate`, `/reviewupdate`, `/approveupdate <name> <exact SHA256>` and `/rollbackupdate`. Registration/staging never grants permission to run an unknown tool. The console also supports bounded owner-reviewed multi-file Skill packages. Packaging does not execute helpers; executable MCPs and client hooks require separate installation/qualification. A stopped Kaggle VM also stops Telegram relay reachability.

## Restart and persistence

For routine same-session repair, re-run this same code cell. Verified identical embedded files are reused. Attached model Inputs avoid downloading model weights again. A new cloud VM may lose local runtime files, binaries, packages, models and state; the notebook can rebuild source, while cross-session state needs a genuine private writable persistent mount. Read-only `/kaggle/input` cannot be the writable state store. See *What survives when you close the session* above for the three cases (`SAME_SESSION`, `WARM_FILES_RESTORED`, `COLD`) and Kaggle's Persistence → Files only setting. If a platform ever restores Python variables, Step 9 still checks that the gateway answers right now and refuses stale state.

If importing a new notebook revision into an already-used kernel, restart that kernel first so old Python module objects do not remain cached. Stopping a notebook session kills services; browser-tab closure is not a reliable server lifecycle control. Observe the hosting platform's real session status.

## Live acceptance after boot

Using the notebook root printed during startup (Kaggle: `/kaggle/working/qwagent`), run this in the target notebook terminal:

```bash
PYTHONPATH=/kaggle/working/qwagent/runtime \
  /kaggle/working/qwagent/venvs/core/bin/python \
  -m qwagent.acceptance --trials 5
```

Check `state/live_model_acceptance.json`, actual streaming/tool calls, `/v1/models` and authenticated `/capabilities`. Verify each enabled MCP with a safe real tool call. If enabled, prove vision using an actual image and Telegram using an actual owner mission. Test reconnect/re-run and restoration on a real second session before relying on them. No stored offline log substitutes for this.

## Startup diagnostics for team runs

The executable cell now reports each isolated dependency environment and the Node/repository stages. Every backend attempt records `state/startup-diagnostics.json` with its current stage and actual pass/failure status. On a failure it scans bounded tails of current-attempt startup/build logs and reports evidence-matched categories such as missing dependency versions, disk exhaustion, compiler memory exhaustion, CUDA configuration, timeouts or MCP discovery failure. An unmatched error remains `UNCLASSIFIED_STARTUP_FAILURE`; no guessed cause is presented as a fix.

The diagnostic JSON contains stages, categories and log metadata, never raw exception/log text or credential values. Detailed private logs remain available under the printed root. A retry replaces the prior diagnostic result, and an older build log is not treated as the current run's error. This improves failure visibility; it does **not** certify that the uninspected Colab exit-1 cause has been repaired. The local source was updated after the browser test; the open cloud copies need this latest revision before final live acceptance.

## Troubleshooting

| Message or historical problem | Action / current behavior |
| --- | --- |
| No NVIDIA GPU | Enable an available GPU, then re-run |
| No verified model / SHA mismatch | Attach the exact approved asset; a renamed or different GGUF does not become trusted |
| No `pip`, `wrapt` or damaged environment | Isolated host-pip/virtualenv repair exists; inspect `state/install-status.json`; do not repeatedly paste old repair cells |
| Notebook kernel lacks `httpx` | Services now start in the installed core interpreter; no extra host-kernel httpx import is required |
| Core startup failed | Inspect private `logs/notebook-start.log` and `state/lifecycle.json`; an old healthy record is not accepted |
| Remote access not active | Configure and test the named HTTPS tunnel |
| Browser/vision requested but absent | Verify model/projector/browser binaries and relevant option; do not treat configured-only metadata as execution |
| Strict pair unavailable / out of memory | Verify both models and per-GPU/RAM resources; permit solo mode only if acceptable |
| State mount rejected | Use an existing absolute writable private persistent mount; Inputs are read-only |
| Native Windows startup | Run backend in supported Linux notebook hosting and connect Windows as a client |

Private startup logs may include project data; share only reviewed/redacted excerpts. The notebook has no saved execution outputs or embedded private conversation text.

## External contracts checked during this review

Published model file pages still show the approved 9B Q6 and official 27B Q4 digests. [Qwythos 9B file](https://huggingface.co/empero-ai/Qwythos-9B-v2-GGUF/blob/main/Qwythos-9B-v2-Q6_K.gguf), [official Qwen 27B file](https://huggingface.co/ggml-org/Qwen3.8-27B-GGUF/blob/main/Qwen3.8-27B-Q4_K_M.gguf).

The OrcaRouter model card/file page was reachable; the pinned-revision file page and one projector page could not be retrieved in this browsing session, so this review does not independently certify every sidecar/revision. Runtime SHA checks remain required. [OrcaRouter model](https://huggingface.co/bartowski/orcarouter_Qwen3.8-27B-Uncensored-GGUF).

Strands documents its `/v1/systemone` server interface; BrowserCode documents a separate browser-native client/harness. These pages establish upstream contracts, not a QWETHOS deployment test. [Strands repository](https://github.com/strands-labs/strands-decider), [BrowserCode repository](https://github.com/browser-use/browsercode).


## Complete conversation checklist — 98 requirements

Status labels below describe source/fixture coverage in the retained ledger, not current live GPU acceptance. The guide above gives current deployment limits.

| ID | Requirement | Source status | Evidence and remaining gate |
| --- | --- | --- | --- |
| 01 | One notebook to import; Run All executes numbered cells | SOURCE_TESTED | `QWETHOS_COLAB_KAGGLE.ipynb`, `tests/universal_notebook_repeatability.py` |
| 02 | Bundle entire backend with notebook, no extra source ZIP | SOURCE_TESTED | `scripts/rebuild_embedded.py`, `scripts/build_one_click_portable.py`, `tests/release_sanity.py` |
| 03 | Bundle SKick v1.1 runtime and specialist skills | SOURCE_TESTED / RUNTIME_VARIANT | `skills/skick/QWETHOS_PACKAGING.json`; runtime/Skill/helper/docs source retained, four README pictures omitted by request, original branding checksum-restored; live qualification pending |
| 04 | Kaggle T4x2 primary; Colab and generic Jupyter adaptable | SOURCE_TESTED | `runtime/qwagent/platform_runtime.py`, `tests/portable_adaptive_quality.py`; actual Colab not tested |
| 05 | Discover free GPU count/VRAM/RAM/disk; do not assume pooled 30GB | SOURCE_TESTED | `platform_runtime.py`, `platform_runtime.py`; synthetic GPU reports only |
| 06 | Preserve GPU quota; solo fast vs deep vs peer decisions | SOURCE_TESTED | `adaptive_router.py`, `calibration.py`, synthetic routing tests |
| 07 | 27B and 9B equal peers, not teacher/student | SOURCE_TESTED | `peer_coordinator.py`, `tests/equal_peer_coordination.py`; real simultaneous VRAM fit not established |
| 08 | Peer tool proposal dedup; no duplicate consequences | SOURCE_TESTED | `peer_coordinator.py`, `tests/equal_peer_coordination.py` |
| 09 | Cross-review, split read-only investigations, transparent disagreement | SOURCE_TESTED | `peer_coordinator.py`; model correctness unproven |
| 10 | Better tool-caller chosen based on real per-model results | SOURCE_TESTED | `calibration.py`, `adaptive_router.py`, `tests/model_calibration_contract.py`; uncalibrated models stay unranked |
| 11 | Missions use `qwythos-auto`, do not bypass calibrated router | SOURCE_TESTED | `mission_worker.py`, `tests/mission_auto_and_api_contract.py` |
| 12 | Automatic solo/degraded fallback when a peer unavailable | SOURCE_TESTED | `adaptive_router.py`, `peer_runtime.py`; actual CUDA failover live pending |
| 13 | Persistent mission task queue, stages and resume | SOURCE_READY_LIVE_PENDING | `mission_worker.py`, `missions.py`, `gateway.py`; multi-day cloud test unperformed |
| 14 | SQLite memory/FTS, context and user instructions | SOURCE_READY_LIVE_PENDING | `missions.py`, `omega_store.py`; no promises of learning new neural weights |
| 15 | Optional mounted DB snapshot/restore between new cloud VMs | SOURCE_TESTED | `durable_state.py`, `maintenance.py`, `tests/durable_mount_state.py`; mount must be writable AND genuinely persistent |
| 16 | No repeat GGUF download when reusable Kaggle Input/Drive model exists | SOURCE_READY_LIVE_PENDING | `platform_runtime.py`, `model_registry.py`, `build_one_click_portable.py`; ephemeral VM cache lost otherwise |
| 17 | Approved verified small-model auto-download if models absent | SOURCE_READY_LIVE_PENDING | `build_one_click_portable.py`, `model_registry.py`; network+disk+SHA required, not measured |
| 18 | New GGUF without editing notebook runtime source | SOURCE_TESTED | `model_registry.py`, `tests/custom_model_registry.py`; explicit activation/restart, no silent hot swap |
| 19 | Immutable HF revision, SHA256, quantization and projector | SOURCE_TESTED | `model_registry.py`, `model.py`, `omega_model.py`, source regressions; live HF metadata verification needed |
| 20 | Official Qwen 27B and OrcaRouter 27B and 9B candidates | SOURCE_TESTED | `MODEL_CATALOG.json`, included 4 original notebooks; no real quality winner |
| 21 | Vision projector fail-closed when required | SOURCE_TESTED | `processes.py`, `model.py`, `omega_model.py`, regression suites |
| 22 | OpenAI compatible `/v1/models`, `/v1/chat/completions` | SOURCE_TESTED | `gateway.py`, HTTP fixture tests; real OpenCode session not tested |
| 23 | SSE streaming, JSON tool IDs, schema validation | SOURCE_TESTED | `gateway.py`, `mcp_client.py`, `peer_coordinator.py`, transport suites |
| 24 | Single authenticated endpoint/client API key | SOURCE_TESTED | `gateway.py`, `tests/mission_auto_and_api_contract.py`; requires operator named HTTPS tunnel |
| 25 | Capabilities discoverable at protected `/capabilities` | SOURCE_TESTED | `gateway.py`, `tests/mission_auto_and_api_contract.py`; catalog marked unqualified where necessary |
| 26 | OpenCode 2 native provider file and optional legacy config | SOURCE_TESTED | `client_config.py`, `tests/release_sanity.py`; live OpenCode not executed |
| 27 | GPT/Claude provider options in OpenCode | CONFIGURED_ONLY | Client native provider authentication; cannot host proprietary models inside free Kaggle |
| 28 | Ponytail OpenCode client hooks | CONFIGURED_ONLY | `client_config.py`; client plugin not a Kaggle backend service |
| 29 | Full SKick + specialist Skills available on demand | SOURCE_TESTED | `runtime/skills`, `dynamic_capabilities.py`, `tests/deferred_capability_use.py`; instructions still untrusted |
| 30 | Superpowers TDD workflow optional | OPTIONAL_UNQUALIFIED | `ECOSYSTEM_QUALIFICATION.json`; external skill supply chain needs review |
| 31 | Serena symbols/search/references and edits | CONFIGURED_ONLY | `supervisor.py`, `integration_acceptance.py`; real project read-only test required |
| 32 | Safe workspace file read/write/search | SOURCE_TESTED | `toolbox_server.py`, `mission_worker.py` |
| 33 | SHA-bound surgical edit with dry-run diff, rollback snapshot | SOURCE_TESTED | `workspace_edits.py`, `tests/workspace_atomic_patch.py`; not an OS sandbox |
| 34 | Git status/diff/commit workflow | SOURCE_READY_LIVE_PENDING | `toolbox_server.py` and CLI allowlist; GitHub remote write approval required |
| 35 | GitHub MCP and repo permissions | CONFIGURED_ONLY | `supervisor.py`, `gateway.py`; exact token/scopes and real calls pending |
| 36 | Context7 current docs via approved MCP | CONFIGURED_ONLY | `supervisor.py`; live catalog/tool call pending |
| 37 | Repomix repository compression | CONFIGURED_ONLY | `supervisor.py` and toolbox; test actual installed executable |
| 38 | Semgrep source scanning | CONFIGURED_ONLY | `supervisor.py`, security_scan tool; source installed/live execution pending |
| 39 | Gitleaks, OSV Scanner, Trivy, ast-grep | OPTIONAL_UNQUALIFIED | `ECOSYSTEM_QUALIFICATION.json` and optional tools; no silent dependency downloads |
| 40 | Live web search Brave/Tavily/DDGS and source URLs | SOURCE_TESTED | `online_research.py`, `toolbox_server.py`; network source quality live pending |
| 41 | Safe web_fetch with DNS/SSRF/redirect hardening | SOURCE_TESTED | `common.py`, `toolbox_server.py`, `resource_limits.py`, networking negative tests; cannot guarantee security against all network attacks |
| 42 | Real browser Playwright, browser harness & fallback | CONFIGURED_ONLY | `toolbox_server.py`, `supervisor.py`; real browser and egress proxy live pending |
| 43 | Camoufox/Cloakbrowser optional only when qualified | OPTIONAL_UNQUALIFIED | `toolbox_server.py` alternate browser; not installed automatically |
| 44 | MCP advertised catalog actual `tools/list` on demand | SOURCE_TESTED | `dynamic_capabilities.py`, `tests/deferred_capability_use.py`; a tool listing is NOT execution proof |
| 45 | MCP tool execution, guarded task lifecycle | SOURCE_TESTED | `mcp_client.py`, `gateway.py`, action authority tests; remote real providers pending |
| 46 | Actions gated by permission, shell and write approval | SOURCE_TESTED | `omega_guard.py`, `mission_worker.py`; Python/Node subprocess is NOT sandboxed |
| 47 | Browser/client filesystem vs server workspace boundaries | SOURCE_READY_LIVE_PENDING | `client_config.py`, `gateway.py`; endpoint cannot touch remote client files unaided |
| 48 | A2A and remote integrations fail-closed | SOURCE_TESTED | `omega_api.py`, `a2a.py`, `mcp_client.py`, security negative suites |
| 49 | Health/watchdogs/restart budgets and process repair | SOURCE_TESTED | `maintenance.py`, `supervisor.py`, `processes.py`; real week-long load pending |
| 50 | Auth scope/secret isolation/transport protections | SOURCE_TESTED | `gateway.py`, `common.py`, `toolbox_server.py`, `resource_limits.py`, `status_summary.py`, networking suites; external tunnel pending |
| 51 | Cross-session workspaces & encrypted state backup | PARTIAL / OPERATOR_REQUIRED | `durable_state.py` snapshots SQLite only; no blanket cross-VM workspace sync or encryption |
| 52 | Unlimited 24/7 GPU engineering on free Kaggle/Colab | NOT_AVAILABLE | Notebook quotas/timeouts, no guaranteed persistence or uptime |
| 53 | Automatic future plugin/source updates without review | INTENTIONALLY NOT AVAILABLE | External packages remain pinned/qualified, no auto-executed unknown latest builds |
| 54 | 482 team issues all fixed | BLOCKED | Original issue IDs/report absent; cannot certify |
| 55 | Real peer coding benchmarks, GPU metrics and tokens/sec | BLOCKED | Actual Kaggle/Colab GPU, weights and credentials unavailable here |
| 56 | Working named TLS tunnel and remote streaming | OPERATOR_REQUIRED | Operator-owned verified tunnel/account required; quick tunnel not a production guarantee |
| 57 | Hardware-independent model performance/100% correctness | NOT_AVAILABLE | Honest benchmark tracking, conflict reporting and measured latency/quality tradeoffs |
| 58 | Read-only browser snapshot must not share permission with click/form updates | SOURCE_TESTED | `omega_guard.py`, `browser_permission_regression.py` |
| 59 | Browser JS/code execution requires high-impact authority | SOURCE_TESTED | `omega_guard.py`, `browser_permission_regression.py` |
| 60 | Client-local computer-use is not granted by Kaggle model API | SOURCE_FIXTURE_TESTED / LOCAL_SETUP_REQUIRED | `local_desktop.py`; seven stdio tools, disabled client entry and local consent; real GUI qualification pending |
| 61 | Current free/open-source MCP/Skill/plugin ecosystem discovered and reviewed | OPTIONAL_UNQUALIFIED | 44 inventory entries, current references, not installed/live |
| 62 | Peer tool constraints and selected function must not be silently bypassed | SOURCE_TESTED | `peer_coordinator.py`, `peer_schema_guard_regression.py` |
| 63 | Peer admission limits, response size and internal credential/proxy isolation | SOURCE_TESTED | `peer_coordinator.py`, `gateway.py`, mission and supervisor, negative regressions |
| 64 | Interrupted SQLite restore reverts preceding replacements | SOURCE_TESTED | `durable_state.py`, `durable_rollback_regression.py` (not power-loss atomic) |
| 65 | Owner's exported chats can be indexed privately, not silently imported | SOURCE_TESTED | `scripts/import_chat_exports.py`, optional `--apply`, `conversation_history_import_regression.py` |
| 66 | Telegram-controlled agent and owner-only operations | SOURCE_TESTED | `telegram_bridge.py` and `telegram_relay_security.py`; live Bot API pending |
| 67 | Telegram mission submission, jobs, pause/resume/cancel, notifications | SOURCE_TESTED | `telegram_bridge.py`; multi-hour network integration not run |
| 68 | Hermes/OpenClaw-style independent personal agent | PARTIAL | Mission and relay capabilities exist; not a replicated product or deployed 24x7 service |
| 69 | BrowserCode and Browser Harness for browser automation | CONFIGURED_ONLY | `integration_hub.py`, catalog; real BrowserCode execution not qualified |
| 70 | Browser and client PC computer-use tasks | PARTIAL / SOURCE_FIXTURE_TESTED | Browser action guards plus bundled local desktop bridge; real browser/PC task remains pending |
| 71 | Matt Pocock Skills, Ponytail, Superpowers, Serena | OPTIONAL_UNQUALIFIED | Pinned projects plus some client config; external code not bulk-installed/live-qualified |
| 72 | REA, Ghidra MCP, Gepetto, GhidrAssist and reverse skill ecosystem | OPTIONAL_UNQUALIFIED (REA: CATALOGED, CLIENT-SIDE OPT-IN) | Catalog source pins; requires isolated reverse-engineering host. REA additionally has a dedicated catalog entry (`rea-agents`) and skill doctrine; still client-side only, not auto-installed, not run inside the Kaggle host |
| 73 | Authorized purple-team red/blue, vulnerability root-cause, defend-and-retest | SOURCE_TESTED | Three synthetic lab cases; full telemetry/lab detection coverage not run |
| 74 | Semgrep maintained CLI MCP instead of archived semgrep/mcp | CONFIGURED_ONLY | Catalog and source metadata; actual supported CLI version/launch not tested |
| 75 | HexStrike AI, FuzzingLabs security hub, PentestGPT, Aegis, BugHunter | OPTIONAL_UNQUALIFIED | Pinned source roles and scope gates; external tools not auto-executed |
| 76 | Garak LLM red-team testing and fuzzing ecosystem | OPTIONAL_UNQUALIFIED | NVIDIA/garak source record; real local model assessment not run |
| 77 | Automatically monitor updates to GitHub repositories | SOURCE_TESTED / PUBLIC_METADATA_PROBED | `extension_watch.py`; 61 bundled identities plus up to 50 extra discovery sources; fair batches, cooldown and failure backoff |
| 78 | Auto-stage registered single-file Skills safely | SOURCE_TESTED | `extension_lifecycle.py`; owner registration and digest approval required |
| 79 | Owner-reviewed activation, quarantine, rollback, integrity checks | SOURCE_TESTED | `extension_lifecycle_regression.py`; no automatic plugin/MCP executable activation |
| 80 | Preserve approved managed Skills across Kaggle new sessions | SOURCE_TESTED / OPERATOR_REQUIRED | `extension_durable_lifecycle_regression.py`: now uses existing `QW_DURABLE_STATE_DIR` **if writable persistent mount configured**; local storage otherwise ephemeral |
| 81 | Strands Decider fast confidence-based routing | SOURCE_TESTED / LIVE_PENDING | `decider_bridge.py`, optional localhost sidecar, no downloaded model, no security-approval bypass |
| 82 | Modern responsive operator dashboard | SOURCE_BROWSER_TESTED | `operator_console.py` and HTML/JS/CSS; actual headless Chrome desktop/mobile and authenticated local API flows tested |
| 83 | Complete production web/desktop experience, live mission controls | PARTIAL / SOURCE_BROWSER_TESTED | Interactive six-view console and task controls implemented; hosted inference/production operations and real local desktop qualification pending |
| 84 | Automatic MCP/plugin/Skill package upgrades | PARTIAL / SOURCE_TESTED | Skill staging/recovery/approval/rollback plus direct PyPI/npm detection and exact-digest review plans; arbitrary executable upgrades/ABI/MCP compatibility repair remain unimplemented |
| 85 | Prompt enhancement with previous verified context | PARTIAL | `integration_hub.enhance_prompt`, `omega_api` context retrieval; optional exported chat ingestion, not automatic private-chat import |
| 86 | All user chat/export content available in each session | OPERATOR_REQUIRED | Private export importer is opt-in; hidden/unattached conversations are unavailable |
| 87 | Free 24x7 always-available GPU and HTTPS endpoint | NOT_POSSIBLE_AS_STATED | Kaggle sessions expire; operator-controlled persistent host/tunnel needed |
| 88 | Surface/deep/dark-web broad investigations | PARTIAL / SCOPE LIMITED | Public web search/fetch exists; deep web requires authorized access; dark-web access not implemented or guaranteed |
| 89 | Uncensored, maximum-intelligence models and automatic model selection | CONFIGURED_ONLY | Candidate catalog/calibration; quality/VRAM fit must be measured on attached models |
| 90 | 482 independent team issues resolved | BLOCKED | Original numbered team finding registry not supplied |
| 91 | Fully verified no errors for every task, endpoint, plugin and Skills | NOT_PROVEN | Source tests are fixtures; actual provider/runtime/hardware checks pending |
| 92 | User-requested reverse-engineering/security resources always up-to-date | PARTIAL | GitHub HEAD and bundled direct PyPI/npm pins monitored; release binaries, transitive dependencies, docs/models and every installed MCP/plugin are not universally tracked |
| 93 | Autonomous safe installation of arbitrary trending/unreviewed GitHub tools | INTENTIONALLY RESTRICTED | Third-party execution is a supply-chain risk; review/isolated qualification and explicit authority mandatory |
| 94 | No recurring manual notebook edits for routine use | SOURCE_READY_LIVE_PENDING | Single-file boot, environment secrets and optional updater; new models and user consent still require configuration |
| 95 | Independent 27B+9B same-level tool caller evaluation | SOURCE_TESTED / LIVE_PENDING | Peer coordinator and calibration contracts; no paired Kaggle inference acceptance |
| 96 | End-to-end Telegram-to-browser-to-repo-to-delivery workflow | NOT_PROVEN | Components implemented/configured separately; no live multi-tool mission demonstrated |
| 97 | Signed/reproducible release with complete acceptance proof | PARTIAL | Internal SHA manifest and offline cleanroom tests; not a cryptographically authenticated signer or live operations acceptance |
| 98 | Automatic rollback on upstream MCP/plugin incompatibility | NOT_IMPLEMENTED | Only approved single-file Skill rollback currently works; external MCP/plugin rollback is a qualification plan |

## Historical verification before the 12 October completion pass

Native Windows / Python 3.15.0: **38/46 source suites passed**. The remaining host failures are recorded below; no Linux/GPU/live-service pass is claimed.

| Suite | Result |
| --- | --- |
| inherited_regression_rc2 | PASS |
| protocol_regression | PASS |
| regression_rc2 | PASS |
| regression_v365_rc2 | PASS |
| transport_agent_hardening | PASS |
| agent_runtime_verified | PASS |
| live_acceptance_contract | PASS |
| archive_integrity | PASS |
| release_sanity | FAIL ON THIS HOST |
| universal_bridge | PASS |
| bridge_strict_security | PASS |
| online_web_research | PASS |
| custom_model_registry | PASS |
| online_capability_inventory | PASS |
| a2a_redirect_boundary | PASS |
| issue_intake | PASS |
| chatgpt_audit_contract | PASS |
| web_transport_boundary | PASS |
| equal_peer_coordination | PASS |
| peer_gateway_stream | PASS |
| one_click_repeatability | PASS |
| portable_adaptive_quality | PASS |
| qualified_ecosystem_catalog | PASS |
| universal_notebook_repeatability | PASS |
| model_calibration_contract | PASS |
| deferred_capability_use | FAIL ON THIS HOST |
| workspace_atomic_patch | FAIL ON THIS HOST |
| durable_mount_state | PASS |
| mission_auto_and_api_contract | PASS |
| tool_status_secrets | PASS |
| audit_current_release_contract | PASS |
| browser_permission_regression | PASS |
| peer_schema_guard_regression | PASS |
| peer_transport_limit_regression | PASS |
| durable_rollback_regression | PASS |
| security_proxy_admission_regression | PASS |
| conversation_history_import_regression | FAIL ON THIS HOST |
| telegram_relay_security | FAIL ON THIS HOST |
| acp_integration_security_lab | PASS |
| acp_update_manager_regression | FAIL ON THIS HOST |
| strands_decider_operator_design | PASS |
| extension_lifecycle_regression | FAIL ON THIS HOST |
| extension_durable_lifecycle_regression | FAIL ON THIS HOST |
| conversation_reconciliation_regression | PASS |
| notebook_boot_contract | PASS |
| sqlite_connection_lifecycle | PASS |


## Exact repository integration status

This table describes the code actually embedded in this notebook. A repository reference or pinned catalog entry does not install that repository or expose its tools. Live execution remains pending.

| Requested repository | Actual inclusion | Remaining functionality |
| --- | --- | --- |
| `browser-use/browsercode` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `mattpocock/skills` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `morluto/rea` | First-class catalog entry (`rea-agents`) plus skill doctrine; client-side npm install/registration operator-verified 17 October 2026 | Runs only on the operator's own machine via `npx rea-agents setup` (registers as an MCP server for whichever local coding agent is present); never auto-installed or executed inside the QWETHOS/Kaggle host; native-binary disassembly still needs the operator's own Ghidra/IDA/Hopper install. |
| `DietrichGebert/ponytail` | Client plugin configuration and pinned installer metadata | Actual local OpenCode plugin installation/hooks have not been verified. |
| `zhaoxuya520/reverse-skill` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `oraios/serena` | Server installer, launcher and MCP configuration | Requires successful startup and real repository tool calls. |
| `punkpeye/awesome-mcp-servers` | Reference/discovery collection | Collection entries are not automatically installed MCP servers. |
| `Erkan3034/aegis` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `grapeot/devin.cursorrules` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `opentabs-dev/opentabs` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `exa-labs/exa-mcp-server` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `JusticeRage/Gepetto` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `greydgl/pentestgpt` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `symgraph/GhidrAssist` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `bethington/ghidra-mcp` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `biniamf/ai-reverse-engineering` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `semgrep/mcp` | Flagged legacy/archived in embedded registry | Not installed; the Semgrep CLI path is the supported source configuration. |
| `modelcontextprotocol/servers` | Reference/discovery collection | Collection entries are not automatically installed MCP servers. |
| `semgrep/semgrep` | Semgrep CLI installer/launcher configuration | Requires successful installation and real scanning/MCP calls. |
| `0x4m4/hexstrike-ai` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `FuzzingLabs/mcp-security-hub` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `NVIDIA/garak` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `dimitristheodoropoulos/offensive-automation-framework` | Catalog/reference record only | Upstream package, dependencies and real tool qualification are not included as a working integration. |
| `mmahyar639-del/bughunter-toolkit` | Ambiguous candidate, identity unconfirmed | Exact intended BugHunter repository must be identified before installation. |
| `RushiVenkatadri/BugHunter-Toolkit` | Ambiguous candidate, identity unconfirmed | Exact intended BugHunter repository must be identified before installation. |
| `strands-labs/strands-decider` | Actual optional localhost advisory bridge | The upstream sidecar/model is not installed or bundled. |

### Bundled Skills

The original full SKick source package contained 340 files. This notebook retains its runtime variant: 334 original files inline, two checksum-restored branding assets and a variant provenance manifest; four README pictures are omitted. These 19 additional local Skill instruction entry points are embedded: `acp-lab-purple-team`, `acp-repo-capability-router`, `api-contract-verification`, `authorized-reverse-engineering`, `browser-computer-use`, `browser-routing`, `confidence-decision-routing`, `cyber-intelligence`, `deep-work`, `evidence-driven-engineering`, `extension-update-supervisor`, `fast-scraping`, `long-horizon`, `mcp-plugin-qualification`, `mcp-routing`, `model-upgrades`, `telegram-operator`, `verify-before-answer`, `web-evidence`. Bundling instructions does not install any external tool mentioned by those instructions.

### Additional referenced ecosystem

Browser Harness, Playwright CLI/MCP, Superpowers, Trail of Bits Skills, GitHub MCP, Camoufox, CloakBrowser, REA (`rea-agents`), Katana and Wireproxy appear in catalog and/or optional installer paths. Camoufox, CloakBrowser and REA have first-class `ecosystem_registry.py` entries and skill doctrine (`browser-routing`, `authorized-reverse-engineering`) restricting them to the operator's own, authorized targets, installed and run client-side only, never inside the QWETHOS/Kaggle host; CloakBrowser's binary is license-gated, not FOSS, despite its visible wrapper source. Activation, install success and tool qualification depend on the selected configuration. `llama.cpp` and Node/npm are runtime toolchain paths, not extra ready-to-use MCP servers. No blanket claim that all 85 catalog entries function is made.

### Explicit incomplete functionality

The interactive console, local desktop adapter and reviewed multi-file Skill rollback now have implementation and local acceptance evidence. Real desktop interaction, general executable MCP/plugin automatic upgrades and rollback, and the complete hosted Telegram-to-browser-to-repository delivery workflow remain unqualified or incomplete.


## Current notebook layout — 12 cells

The notebook has one short Markdown guide and eleven executable stages. The current update-handling revision embeds 420 files: 85 core files (60 Python modules) and 335 SKick entries, including the variant manifest. Historical records below describe the earlier 419-file revision. Moving documentation to README.md reduces notebook size; it does not remove runtime code. README.md is not needed to execute the notebook.

| Notebook cell | Purpose |
| --- | --- |
| 1 | Short setup guide |
| 2 | Initialize runtime and safe restoration helpers |
| 3 | Restore embedded backend and Skills (large payload, collapsed in Colab) |
| 4 | Platform Secrets and verified original branding assets |
| 5 | Durable-state recovery, GPU detection and model admission |
| 6 | Peer, browser, tool and service configuration |
| 7 | Setup capacity preflight |
| 8 | Isolated dependency installation, CUDA/model build and service startup |
| 9 | Current startup readiness and ONLINE result |
| 10 | Endpoint and local client instructions |
| 11 | MCP, model, Telegram and extension acceptance reports |
| 12 | Optional extended acceptance receipt and completion |

Run All executes these in order. A failed or skipped stage blocks later stages; rerunning an earlier stage invalidates subsequent completion markers, preventing an old state variable from printing a fresh ONLINE result. Detailed per-environment installer progress remains inside cell 8. Its module retains the existing dependency/model/MCP acceptance gates.

The original v1.0/v1.0.1 notebooks were previously compared directly: all 38/39 backend paths and top-level functions remain. Historical two-cell test reports below describe earlier notebook layouts. They are not the cell count of this revision or a live acceptance result.

### Historical download/setup issues

Host-pip seeding and the virtualenv fallback avoid dependence on broken ensurepip, seed pip/wrapt before venv health checks, and isolate service dependencies. The runtime includes huggingface_hub in the core environment. Exact approved model filenames, SHA256 verification, attached-input/cache reuse and download opt-out are present. A newly confirmed launcher omission has been corrected: the detailed setup budget now runs before dependency installation and is checked again before model/build startup, blocking insufficient storage rather than proceeding with an old healthy status.

Real package downloads, network interruptions, HF access, disk consumption and Kaggle GPU execution have not been tested on a live Kaggle session here. These safeguards do not guarantee every download succeeds. The earlier 38/46 source report describes the preceding revision; fresh targeted results for this preflight correction are recorded separately below.


### Historical targeted verification after restoring preflight

14 focused checks passed, including insufficient space before installation, shortage after installation, missing CUDA compiler, valid single-T4 9B admission, core-interpreter selection, stale-status rejection and exact notebook bootstrap twice. Six existing suites passed against the then-current extracted runtime: `inherited_regression_rc2`, `regression_v365_rc2`, `custom_model_registry`, `portable_adaptive_quality`, `model_calibration_contract`, `live_acceptance_contract`. No actual package/model download, CUDA allocation or hosted service was performed.

## Direct comparison with the owner's original notebooks

| Artifact | Cells | Core files | Core Python modules | Native Skills excluding SKick |
| --- | --- | --- | --- | --- |
| `QWYTHOS_Kaggle_Backend_v1.0.ipynb` | 12 (1 Markdown + 11 code) | 38 | 28 | 8 |
| `QWYTHOS_Kaggle_Backend_v1.0.1.ipynb` | 11 (all code) | 39 | 29 | 8 |
| Previous revision after recovering optional acceptance | 2 | 76 | 54 | 19 |
| Current single notebook after completion pass | 2 | 84 | 59 | 19 |

Original file SHA256 values: v1.0 `23f67af8bc57e9eb7dbf6bd16b73ca73a7e3f8ca6ebda67f4e9b09536dddfeb2`; v1.0.1 `d718a121e865e8f4e9a5af78aff619434fbd9925dee306f1cc468865ca58f8b5`. All legacy embedded archive copies have matching declared hashes and valid ZIP integrity. v1.0.1 removed repeated archive copies from intermediate cells; its smaller file size is not evidence of missing runtime features.

No legacy core file path or top-level function/class was lost in the current runtime. v1.0.1's added evaluation APIs, governance receipts, memory provenance, state replay/fork, review/canary/promotion/rollback and security-transaction APIs are present. `omega_otel.py` still matches v1.0.1 byte-for-byte. `omega_store.py` retains its legacy functions and now closes SQLite sessions explicitly; it is no longer byte-identical. Current llama build code retains v1.0.1's shared-library copying, reuse probe and startup stderr diagnostics. These source comparisons are not GPU or upstream-service test results.

### Recovered useful legacy acceptance checks

Set `QW_RUN_EXTENDED_ACCEPTANCE=1` in Kaggle/Colab Secrets or the process environment to run the restored extended checks after the normal verified backend startup. `QW_EXTENDED_SOAK_CYCLES` accepts integers from 2 to 100 (default 50); these checks consume generation time. Default startup does not run this optional sequence. Both settings are passed into the installed core interpreter.

The cognitive stage checks memory/RAG, seven artifact formats, governance rejection paths, action firewall and maintenance in a temporary workspace. It does not add test conversations or artifacts to the owner's working memory, and removes durable-backup/provider credentials from that child. It creates a SOURCE receipt from the actual test script hash after the checks pass; it never marks these checks KAGGLE_LIVE_TESTED.

The live stage tests the existing local API, repeated generation, configured vision, acknowledgement of cancellation for its own test request, mission lease recovery and process liveness. Cancellation acknowledgement alone does not prove CUDA computation stopped. Vision is explicitly recorded as optional when the profile does not require it. Test image/database paths are temporary; the owner's model profile and service configuration are retained. A failed, timed-out or malformed report makes optional acceptance fail and prevents the launcher from reporting successful startup for that invocation.

Results: `state/extended-acceptance.json`; private child logs: `logs/extended-cognitive.log` and `logs/extended-live-soak.log`. This sequence does not qualify all catalog repositories, client plugins or MCP providers. Original browser/MTP/vision defaults, two slots and 16K context are not restored automatically: current resource admission and explicit opt-ins remain in effect.

### Historical verification of the recovered acceptance runner

23 focused fixture/syntax checks passed: default-off behavior, separate cognitive/live roots, cleanup, credential and durable-backup isolation, actual script digest, structured success/failure, timeout, invalid cycle bounds, malformed configuration, and failure propagation through the real service entry script. Four existing source suites passed against the extracted updated runtime: `inherited_regression_rc2`, `regression_v365_rc2`, `model_calibration_contract`, `live_acceptance_contract`. The latter suite name does not mean a live GPU session was run. Subsequent focused checks verified explicit reporting for startup exit 3, the final scripts' syntax and structured failure rejection. Exact notebook bootstrap passed twice; second run restored zero files in both packages. Original Downloads notebooks were not modified.

An earlier isolated cognitive-script attempt on the local Windows host reached artifact creation and stopped because `python-docx` is not installed in that host Python. That earlier attempt did not complete; the 12 October completion pass below records a later successful cognition run. Live GPU acceptance is still pending. The notebook's installed core dependency list already includes `python-docx`, `python-pptx`, `openpyxl`, `reportlab`, `pypdf`, and `pillow`; their actual install/execution on Kaggle remains pending. No model download, GPU allocation, live API request, Telegram call or MCP-provider qualification was performed here.

## Completion pass — 12 October 2026

The preceding completion-pass archive had **84 core files, including 59 Python modules**, plus the unchanged **SKick runtime variant** and the same 20 bundled Skill entry points. This historical completion pass used one documentation cell and one executable launcher; the current layout has 12 cells as documented above. All legacy core paths and top-level functions/classes remain present. The notebook has no saved execution outputs or credentials.

Fresh acceptance of this revision:

| Check | Actual result and scope |
| --- | --- |
| Backend acceptance | **79 passed**: real local ASGI, SQLite, package activation/rollback, malformed inputs, authentication, credential-free refreshed client delivery, stdio protocol and startup discovery gates; model, MCP and GUI effects use fixtures |
| Browser acceptance | **15 passed** in actual isolated headless Chrome: sign-in/rejected key, memory-only key, text-safe chat rendering, task pause, artifact create/download, client ZIP, ZIP staging, full helper review, exact-digest activation, Skills, mobile fit, disconnect and no JS exceptions |
| Artifacts | All **7 formats** created and read back using real pinned document libraries in an isolated temporary dependency folder; no global Python installation changed |
| Recovered cognition | Actual isolated legacy cognition completed with exit **0**: memory/RAG/context, governance, world/evidence state, blackboard/cache, seven artifacts, firewall and SQLite maintenance |
| Existing source suites | Six selected suites passed against current extracted source: inherited regression, v365 targeted regression, ACP lab, Strands/operator design, SQLite lifecycle and the MCP contract with an updated temporary fixture that supplies the required inputSchema |
| Windows limitations | Deferred-discovery symlink fixture lacks Windows symlink privilege; two extension suites stop at POSIX 0600 assertions. These are not marked passed or treated as Linux acceptance |
| Syntax and archive | All 59 core Python files parse with Python 3.11 grammar, JS syntax checked, both ZIP hashes/integrity checked; exact launcher executed twice: 84+340 initial restores, then 0 changed files; symlink destinations rejected |

Earlier audit/test sections retain their historical dates and scope. In particular, the earlier missing-docx cognition attempt is superseded by the successful isolated cognition above. A passing source/browser fixture is not a successful model generation on Kaggle. Default startup now records current MCP discovery and blocks ONLINE on a failed enabled provider; toolbox receives a real read call in the target runtime. Other successful catalog probes remain DISCOVERY_PASSED until a specific real tool is exercised. Disabling the discovery gate reports NOT_RUN.

Remaining work needs the actual environment or missing source material: live GPU/model download and allocation, external MCP/provider/client plugin calls, owner tunnel and Telegram credentials, real consented desktop use, ambiguous upstream identities and original reported issue IDs. General executable MCP/plugin upgrade/ABI rollback is still incomplete. A free 24/7 GPU session cannot be supplied by this notebook. No blanket “all repositories/plugins are functional” claim is made.

Machine-readable verification summary (records this local completion pass, not live deployment):

```json
{
  "date": "2026-10-12",
  "core_sha256": "4ed85012dbc146568f58a2fd7b5b85b071dff962ee25222851f1211ff8cd646a",
  "core_files": 84,
  "core_python_modules": 59,
  "skick_files": 340,
  "local_backend_checks": 79,
  "browser_checks": 15,
  "browser": "isolated headless Chrome; mobile viewport 390x844",
  "artifact_formats": [
    "txt",
    "html",
    "docx",
    "pdf",
    "pptx",
    "csv",
    "xlsx"
  ],
  "actual_cognitive_source_exit": 0,
  "passed_source_suites": [
    "inherited_regression_rc2",
    "regression_v365_rc2",
    "acp_integration_security_lab",
    "strands_decider_operator_design",
    "live_acceptance_contract",
    "sqlite_connection_lifecycle"
  ],
  "blocked_windows_source_suites": [
    "deferred_capability_use",
    "extension_lifecycle_regression",
    "extension_durable_lifecycle_regression"
  ],
  "scope": "Local ASGI/SQLite/ZIP/artifacts/stdio/browser execution; model/MCP/GUI effects use fixtures. No hosted GPU, real desktop or external integration qualification."
}
```

The final recheck again verified the unchanged SHA256 values and retained paths/functions of the supplied v1.0 and v1.0.1 Downloads files. The older `QWETHOS_DEEP_REPAIRED_ONE_FILE_2026-10-11.ipynb` is no longer available at its supplied Downloads path; any earlier comparison with it remains historical evidence, not a fresh read in this final pass.


## Prior local portability verification (before the update-handling revision)

- Executable payload: 419 inline files, restored twice (419 changes, then zero); all archive bytes and Python 3.11 syntax validated.
- All 84 preceding backend paths and their top-level functions/classes remain. Only platform detection, startup diagnostics and installer progress changed.
- All 20 Skill entry points and all 98 requirement rows remain. Every retained SKick source file matches the preceding archive except README image-tag removal; the original logo/icon hashes match the pinned public files. Only four README pictures were omitted.
- New startup fixtures verify failed preflight/installation cannot launch services, MCP/extended acceptance failures still block startup, and process exit zero cannot override failed supervisor health. Diagnostics omit raw private logs/credentials, ignore stale build errors and replace earlier failure receipts after a successful retry.
- Existing portable hardware/adaptive-routing regression passes against this extracted revision. These are local source/fixture results; the preceding live Colab core-start failure remains unresolved pending private-log inspection and a fresh cloud run.


## Prior multi-cell packaging verification (before the update-handling revision)

The first multi-cell revision moved this complete guide and its embedded preview to README.md. At that point all original 419 archive members retained the same bytes and SHA256. The current update-handling revision changes seven backend files and adds one module; all embedded Skills remain byte-identical to that preceding variant. The payload uses Base85 plus lossless XZ compression. Both complete offline Run All passes restore the exact files (419 changes followed by zero). Additional stage fixtures prove that a failed service-start cell blocks ONLINE and endpoint/report cells; the successful fixture reaches all eleven executable stages. These are fixture results, not live model/provider acceptance. The open cloud copies still need this latest local revision.
