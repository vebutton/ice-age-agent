# Session State — archaeology

> Companion to `CLAUDE.md`. The project root `CLAUDE.md` Session State holds the **forward-looking** operating context (open items, next-session pickup, continuity, task list state). This file holds the **backward-looking** archaeology — what got done thread-by-thread, decisions Vince articulated, memories banked, commits made. Consult on demand when archaeology is needed.

---

**Last session:** 2026-12-19 (short). Vince asked again for the Taildrop command (it took him ages to find). Added it to the Studio troubleshooting PDF as §14 with a zsh function `tailscale-cp <file> <device>` (`${1:t}` strips the path, `${2%:}:` normalises the trailing colon; first draft defaulted the device, Vince had it made a required second argument). Rendered v12 then v13. Vince tested it in both directions: works. Added `/temp/` (Vince's local scratch, not looked inside) to `.gitignore`. No memories banked. Commit `156c26e` + this close, pushed.

**Prior session:** 2026-12-18 (second short sitting). Vince asked whether Sage had built the non-admin Studio account procedure, since he wants a skill that keeps its lessons. Answer: no. Agora built the `hermes` account on 11-30 and documented the tested steps; Sage only gave an untested `dscl` draft. Location: the agora project is on the M4 Pro, the agora account on the Studio. **Decision (Vince):** build the skill in agora on the M4 Pro, at user scope (`~/.claude/skills/`) so Sage on the same Mac shares it. The next account is the first test run; it may be a ComfyUI account rather than `coder` (Vince to say). Later the same day: Vince built the skill as `macos-service-account` (user scope) and created the `coder` account with it as the test; it passed. Sage reviewed it: sound split (Claude never runs sudo), `access_ssh` trap handled; one bug, `verify.sh`'s password-refused check always passes because `BatchMode=yes` never offers a password. ComfyUI account next, run from Vince's ComfyUI project. Then agora asked about Q-B1 / Q-B4 (concept doc §9): both answered 11-29; Sage added a dated 12-18 update in `local/20261129-ice-age-response-studio-agents.md` (gitignored): Q-B4 now starts on `agora-main` (Flash-Next oQ4e-mtp) with the MTP concurrency caveat and the Qwen4 hold; Q-B1 adds the RELAI reviewer-agent finding. No new research needed. The Air turned out to host agora (corrected in CLAUDE.md); the update went over by Taildrop from the M4, which needed the stdin form because the sandboxed Mac app's CLI can't read files (`… file cp --name=<f> - <device>: < <f>`). Air ↔ M4 tailnet path now reliable except on café Wi-Fi; AirDrop unreliable between them. Vince chose **OpenCode 2.6.4** for the Studio `coder` account; Sage: acceptable there because the macOS account is the fence, not a wrapper (the 2.0 concern), but check the answering model on the first run (silent cloud fallback); the M4 podman image stays on 1.19.0. Day's end state (Vince, ~12 h of work): **ComfyUI** in its own account on the Studio, reached by browser over the tailnet; **OpenCode** under `coder`; Studio on the UPS. After the close: Vince confirmed Hermes and OpenCode both run on `agora-main`, verified, and ComfyUI has some image models. Atlas refresh skipped at Vince's request. No memories banked. Commits `1328059`, `31aca48`, `7119a52`, `802ac0e`, `1c283ea` + this close.

**Prior session:** 2026-12-18 (short). UPS (CyberPower CP1500PFCLCD) set up on the Studio. Vince asked whether it needs charging or setup first: no setup; check for shipping damage, wall outlet directly (no power strip), LCD + rear Wiring Fault LED clear, Studio on a Battery + Surge outlet; usable at once, ~8 h charge before trusting full runtime, so the pull-the-plug / no-one-logged-in shutdown test waits until after the charge. Photo under model use (`collateral/ups-under-use.HEIC`): online, 121 V input, battery full, GreenPower "Saving" mode, load bar barely lit. New quirk seen over VNC: the Phone app runs on the Studio; Vince turned iPhone Mirroring off and deferred removing the app from autostart (to go in the troubleshooting PDF). Comet setup not started this session.

**Prior session:** 2026-12-13 → 12-15. Vince asked why the Studio rebooted. Tailscale was off on the M4 at first (Sage's key only accepts the M4's tailnet IP); once up, read-only checks showed no software update (last macOS 27.2.1 on 11-22), a `reboot time` with no matching `shutdown time` and no panic report: a power cut. Vince confirmed: household socket rewiring. **Sage error, corrected in-session:** stated `-128` means power loss as if known; the code meanings are unverified and the "Previous shutdown cause" predicate returned nothing on macOS 27. Finding: `kern.boottime` shows the hardware boot (16:02) while macOS proper only starts at the FileVault SSH unlock (~21:20), so `ps` elapsed times lag boottime. Vince brought r/MacStudio 1yk8fg5 ("M5U owners read this now"): the Aerial wallpaper's `VTDecoderXPCService` leaks ~220 MB per loop on headless M5Us (31 GB in 3.5 h); ECC corrected counts are high on M5Us. The Studio had an Aerial ("dynamic") wallpaper; Vince switched to a still image + the Message screen saver; decoders stayed small (20–72 MB) but `WallpaperAerialsExtension` stayed loaded (a commenter says a reboot is needed). ECC 0/0 (not meaningful until 24 h after boot). audiomxd fix re-applied (VNC login + lock) and verified at 0%. Troubleshooting PDF v9 → v11 (§10 power cut + FileVault boot time, §11 wallpaper leak, §12 ECC, §8 motd). Vince worried he'll forget the audiomxd step: Sage proposed a watchdog probe (LaunchDaemon + phone alert), a login reminder, or a root-cause fix (blocked: FileVault stops auto-login, Bluetooth must stay on). **Vince: `/etc/motd` reminder now (he set it, verified on `ssh studio-ts`); watchdog = TODO; discuss probes generally later.** Then a fresh sweep (`inbox/20261213-sweep.md`; mail had nothing since 12-10; reddit via Playwright DOM and same-origin fetch of thread HTML, `.json` still 403; HN via Algolia), talked through one topic at a time: ECC thousands/day is normal and scales with load, AppleCare covers faults (noted); oMLX 0.8.6rc2 has oQh builds of Flash-Next + multi-request MTP decode, **upgrade at 0.8.6 stable for Flash-Next only** (decided); DeepSeek-V4.1-Flash oQ2e is the community's 256 GB challenger, **Vince stays on Qwen unless a clear own-test win** (noted); **Hermes stays on 1.0.0** until v1.1.0's notes (decided); GitLab's hidden agent-directed block led to a dig-in: GitHub hidden HTML comments are a documented hijack ("Comment and Control"), and `plane-mcp-server` 0.3.7 returns raw `description_html`, so hidden text reaches Hermes; mitigations recorded. Vince: Volume2D/SlateBook repos not created yet, leaning public. TRACE Act + AI-router secret leaks + macmon 0.12.2 noted. After the first close, Vince turned Tailscale on and asked for the check: ECC 1,868 corrected / 0 uncorrected for the first light day (~7 per GB per day, low end of reports); wallpaper decoders flat at ~71 MB over 2 days (no leak). Two new DiagnosticReports turned out to be disk-write advisories only (`mediaanalysisd` loading Apple Intelligence's on-device models after login; `installd` background assets; no software update), not the §9 iCloud Photos problem; added as source §13. **Vince: leave Apple Intelligence on.** Comet KVM + UPS arrived 12-15; setup before the weekend. No memories banked. Commits `82cce34`, `00b361d`, `ce114cf` + this close, all pushed.

**Prior session:** 2026-12-11 (short, evening). Vince noticed the Studio serves the plain `Qwen3.8-Flash-Next-4bit` rather than the `oQ4e-mtp` build the owners recommended. Sage: switch (MTP was 15–22% faster on the M4). Repo found via the HF API: `Jundot/Qwen3.8-Flash-Next-oQ4e-mtp` (Jundot = oMLX author), revision `b1fed839…`, 107.7 GB, licence field "other". Vince installed the CLI (Homebrew formula is now `hf`, renamed from `huggingface-cli`; Sage first gave the old name), downloaded to `/Volumes/LLM-2TB/mlx/`, and it listed in `/v1/models`. Finding MTP in the logs: the LaunchDaemon's `/opt/homebrew/var/log/omlx.log` is empty; oMLX writes `~/.omlx/logs/server.log` (daily rotation). It shows `MTP path activated ... batch=1` and per-request accept stats. Vince's A/B loop returned nulls (likely a paste/quoting issue); Sage ran it from the M4 with `OMLX_STUDIO_API_KEY` over the Serve URL: warm generation ~112 tok/s (4-bit) vs ~162 tok/s (oQ4e-mtp), ~550-token answers, **+45%**; each model swap reloads in ~18 s (oMLX keeps one of the two resident). Vince moved `agora-main` to the MTP build in the oMLX dashboard; Sage verified 165 tok/s via the alias. Caveat recorded: `batch=1` suggests MTP may not help under agora concurrency. Agora blurb written (shown in chat; `pbcopy` doesn't reach a remote Mac). Vince may try Qwen4 next for different tests; Sage reminded it needs oMLX ≥0.8.5 (Studio 0.8.3, hold for 0.8.6) and that ComfyUI is independent of oMLX but shares the 256 GB. Troubleshooting doc section 4 corrected (log path, MTP grep), rendered as v8. Push friction: Claude was launched over SSH, so the login keychain was locked (`-25308`, gh "token invalid"); Vince pushed `e2fe3fa` from his own terminal; Sage's retry after Vince's `!` unlock still failed, so the Launch-line note claiming the unlock fixes it is unverified (Vince: leave it). No memories banked. Commits `e2fe3fa` (pushed), `a317e52` + this close (local; push from the M4).

**Prior session:** 2026-12-10 → 12-11. Vince stepped away and asked for a sweep of mail and his links, prioritised, then talked through one topic at a time on return (`inbox/20261210-sweep.md`, mail detail `inbox/20261210-inbox-triage.md`, all 15 threads archived). Reddit threads read via Playwright DOM (the `.json` route 403s). Decisions: **Hermes upgrade to 1.0.0 before first real run** (Vince had installed v0.23.5 but not run it; done 12-11; 1.0 brings credential fixes for stdio MCP and the Files API, blocks unattended pushes to main, removes the subagent step cap by default, and has open launchd bug #162613). **Qwen 4 waits:** only Qwen4-35B-A3B is open, it needs oMLX ≥0.8.5, and oMLX has ~10 open Qwen 4 bugs; hold until 0.8.6 is stable, then A/B against the current coder on the first Volume2D task. **Plane only, no Hermes Kanban** (Hermes polls Plane on cron). **Start Hermes bare** (one profile, built-in memory; Hindsight later). Claude Ship = note only. Mail top 5 became raise-whens: Koala (micro-VM per agent, key broker outside) → agora hardening; RELAI agent-eval-loop (47% pass vs 23% merge-ready, reviewer lifts to 49%) → task-file template; AgentMail injection classifier (97.6% vs 4.4% on fresh attacks) → Robin service design; malicious `.claude` folder → trust-pass; RuntimeBrief → agora visibility; Conf42 skipped. Agora's questions, answered live on the Studio (Vince ran the commands): oMLX was listening on all interfaces, now **bound to 127.0.0.1** so Tailscale Serve is the only remote path; added alias **`agora-main` → Qwen3.8-Flash-Next-4bit**. **Sage error, owned:** said `sampling.max_context_window` caps context and had Vince raise it to 131072; agora then saw a 196K prompt accepted. The source shows it is only a fallback (the model's native length wins; real caps are `max_context_window_policy` or per-model); Vince chose no cap and reverted to 32768. Air at a café got curl `Bad file descriptor` to the Serve URL while `nc` worked; fine at home, logged as an oddity. Comet + UPS arrive by Wed 12-16. CLAUDE.md trimmed 347 → ~272 lines; moved text is verbatim in the section at the end of this file. After the close: Vince reversed his earlier no and asked for the prompt-injection research, since work now exposes a public chat agent backed by a RAG database. A background subagent wrote `local/20261211-prompt-injection-testing.md` (gitignored; reading only, no tools run). Findings: Claude Duet (Vince confirmed the name), Grok Bot and OpenAI dots all rely on approvals, a model-based checker and keeping logins from the model, and none claims to stop injection. There is no standard canary-only suite, but garak `latentinjection` and Spikee score with harmless markers. For a RAG target, first prove the planted doc is retrieved. Work starting kit: promptfoo with remote generation off, five first tests (direct override, system-prompt canary, planted staging doc, markdown-image exfil to an owned URL, cross-user bleed), written sign-off, staging first, and a work-approved judge model (not the Studio). Personal agents: hand-built canaries through real channels first, then Inspect + AgentDojo against oMLX. Sage drafted a short work Slack message to open the conversation (`local/20261211-slack-draft-injection-testing.md`, gitignored, no Sage or Studio mention); Vince sends it after reading. **Memory banked:** `feedback_sweep_one_topic_at_a_time` (Vince liked the one-topic-per-turn sweep, so it is the format going forward). Commits `898b447` (trim + sweep close), `45229e0` (prompt-injection raise-when) + this close, all pushed.

**Prior session:** 2026-11-29 → 11-30. Vince is bootstrapping three projects on the new build pipeline (Plane queue → Hermes orchestrator → OpenCode + local Qwen coder): the Hermes ops project (named **agora** on 11-30), **Volume2D** (volume-pad menu bar app, goes first) and **SlateBook** (password keeper, second). Concept docs + generic bootstrap prompt in `collateral/20261129/`. Sage answered the Hermes concept doc's §9 asks (Q-A1–Q-C2), labelled tested / community / opinion, in `local/20261129-ice-age-response-studio-agents.md`, plus an OpenCode install plan (§D) and a lesson-to-location table for carrying Ice Age + inception learnings into the coding repos (§E). Main finding: **a Linux container can't build or test native Mac apps**, so the "podmanager image on ghcr.io, container per ticket" idea doesn't fit these two apps; OpenCode runs native under a non-admin `coder` user, separate from `hermes` so model-written code can't reach the Plane / Discord / GitHub tokens; Hermes is the referee (re-runs the done-when tests itself, then pushes and opens the PR). **Decision (Vince): OpenCode lives inside agora as its second agent**, which is also the second instance the concept doc waits for before extracting shared pieces. Sage edited the concept doc in place (original kept as `.orig.md`): Volume2D first, OpenCode in v1 scope, D7 no longer names LiteLLM, new D19 (native `coder`) and D20 (Hermes holds credentials, referees), O1 decided. Account creation: hangar's user was on the VPS (Linux), so `hermes` is the first extra Studio account; agora built it (key-only SSH, started from `sysadminctl -addUser`) and documented the steps. Sage gave an untested dscl draft; agora's tested steps win. **Skill trigger:** if `coder` goes through agora's steps unchanged, extract a skill. Hermes pinned at **v0.23.5** (agora, from the docs); Vince told agora never to run `hermes doctor --fix`. After the first close: **UPS ordered** (CyberPower CP1500PFCLCD, price never dropped, delivery late Dec); CLAUDE.md trim (337 lines) queued as pickup step 0 at Vince's request. No memories banked. Commits `187a9cd`, `2ef17e5`, `3474431`, `15eb7a8`, `15cad08` + this close, all pushed.

**Prior session:** 2026-11-28. Vince had installed Plane Community Edition ("hangar") on the Hetzner VPS with rootless podman quadlets under a new `hangar` user, reached by a local Plane MCP server over an SSH tunnel. Three questions. (1) Where to start with Plane: one small project, ~5 work items, default states; Plane is the queue, the repo task file is the instructions. Vince named the project: a volume-control UX experiment, native Mac app first, **planned by Claude, built by Qwen, orchestrated by Hermes**; the infra is the learning. (2) Tailscale on the VPS instead of the tunnel: yes. Done live: `tag:vps` + grant `autogroup:member → tag:vps tcp:22,443` (nothing from `tag:vps`), install, `tailscale up --advertise-tags=tag:vps --hostname=hetzner`, Tailnet Lock signed from the M4. M4 SSH first failed with publickey (network fine); fixed with a dedicated M4 key (`hetzner_m4_ed25519`, passphrase in Keychain, `~/.ssh/config` host block), one key per machine. Vince's `tcp:8090` grant didn't help because 8090 is Plane's loopback port (`rootlessport` on 127.0.0.1); `tailscale serve --bg 8090` published it over tailnet HTTPS. Public SSH left open by Vince's choice (later task). (3) Hermes placement: first answered "Studio, in a podman container"; **reversed in the same session** once the goal turned out to be a native Mac app, because the build needs macOS, so Hermes and the coding agent go native in a dedicated non-admin `hermes` user, started as a LaunchDaemon with `UserName`. Quadlets vs podmanager: different hosts, both fine. (4) Plane MCP on the M4: not a tar of `.claude` (MCP config lives in `~/.claude.json` / `.mcp.json`). Sage read hangar's `docs/mcp.md` + `scripts/plane-mcp.sh` (official `plane-mcp-server@0.3.7`, stdio, keychain token, so no trust pass needed), cloned hangar to `~/Development/AI/Infra/hangar` (Vince's choice), pre-warmed the uvx cache and registered the server at **local scope** (Vince's choice, so its 33 tools don't load in work repos); Vince added a separate M4 Plane token; `claude mcp get plane` reports Connected. No memories banked. One commit (this close), pushed.

**Prior session:** 2026-11-27 (short, Black Friday). No good Black Friday UPS deals, so Vince asked about the APC BGM1500B. Verdict: pure sine wave (so the BX1500M objection doesn't apply), but 900 W and ~$307 last tracked, worse value than the CyberPower at $239; Mac USB shutdown likely but unconfirmed for that model. Vince asked whether 900 vs 1000 W or VA ratings matter: no, the load is ~200–300 W (Studio max ~480 W), either unit gives ~10–15 min, and a clean shutdown needs a few minutes; size by watts, VA runs higher. **Decision (Vince): buy the CyberPower CP1500PFCLCD on Cyber Monday (11-30).** No memories banked. One commit (this close), pushed.

**Prior session:** 2026-11-26 (short). Vince added his MacBook Air to the tailnet (it reaches the Studio) and asked what firewall ports to open so the Air can reach the M4. Answer: none. The macOS firewall on the M4 is off and filters by app, not port. The blockers were that nothing was listening (Remote Login off) and possibly the tailnet access rules. Vince turned Remote Login on, and port 22 now listens. The M4 still shows the Air as offline, last seen a day earlier, with no reply to `tailscale ping`, so the tailnet path is unresolved. Suspects: the work VPN DNS clash or a stale client. Vince SSHes over `.local` on the LAN for now and deferred hardening; it's logged in CLAUDE.md carried items. Flagged in passing: personal Air → work Mac is the same boundary question as Macalla. No memories banked. One commit (this close), pushed.

**Prior session:** 2026-11-24 (short follow-up). Vince reported the work VPN client (Tunnelblick) flags Tailscale's MagicDNS servers as wrongly in use for the VPN ("does not support multiple active network interfaces"). Logged as a later task in CLAUDE.md carried items with two starting fixes (Tailscale DNS off while on VPN, or split DNS); for now he switches between them. No memories banked. One commit, pushed.

**Prior session:** 2026-11-24. **GPU visibility part 1 (macmon live over the tailnet) and Sage's restricted SSH key; four Studio quirks diagnosed and written into a new troubleshooting PDF.** Compared macmon vs mactop vs mlxtop from their READMEs; searched for an iOS client (none, so Vince will build one). No memories banked (the "Vince does the steps, Sage troubleshoots" rule went into CLAUDE.md pickup 1a). One commit (this close), pushed.

**Prior session:** 2026-11-22 → 11-23 (closed). **Studio headless setup, Phase 1 steps 1–11 done (oMLX as a system daemon survives an unattended reboot); vault entry on headless-service gates;** Tailnet Lock enabled; oMLX 0.8.3 live (after a full-Xcode detour); Macalla summarising on the Studio via Tailscale Serve HTTPS; Screen Sharing on.** Comet KVM ordered; UPS on Friday. Earlier in the session it paused before Tailnet Lock init. Coached live from the M4. Findings: Setup Assistant turns FileVault on silently; pre-boot SSH unlock works over Wi-Fi (Ethernet unplugged) and with SSH password auth off; Tailnet Lock and device approval are mutually exclusive (correcting the remote-access notes). No memories banked. Commits `a92b8ec`, `ea0e154`, `bc33661`, `a315b2a`, `adef822`, `bbd11ec`, `b91a09c`, `6486859` (vault), `c83d18c`, `1f79e6d`, `9711c0a` + this close, all pushed.

**Prior session:** 2026-11-21 (short). Vince reported the **M5 Ultra Studio has arrived**; unboxing and headless setup are next. Triage sheet v8 rendered (one page; settled since v7: decision models on oMLX, guest-agent drafts, escalation vault entry, remote-access research, task-file template + checklist). Claude Code upgraded to 2.1.328 (Vince). **Decision (Vince challenged it, Sage agreed): Phase 0 of the arrival checklist closed.** Its leftovers were day-one steps, not pre-arrival ones: the DHCP reservation needs the Studio's MAC (now Phase 1 step 1), the Tailscale account went into step 8, and the Black Friday orders are date-driven, so they stay in CLAUDE.md pickup step 2 only. No memories banked. Commits `210a025`, `785b338` + this close, all pushed.

**Prior session:** 2026-11-19 → 11-21. **Decision models closed: oMLX chosen.** All four open decision models plus a plain-chat baseline run on the Typed Decisions test split, then on a new HN pre-filter test built from past sweeps; Vince committed to oMLX (d3-mini / clef-flash), with Ollama, strands-decider and elephant-1 out. Metrics proxy found redundant for oMLX. Reddit post drafted. Guest-agent `INVARIANTS.md` + verification contract drafted (gitignored). Confidence-gated escalation vault entry written. No memories banked; commit `8c1984f` + this session-state commit, pushed.

**Prior session:** 2026-11-18 (short). Lab update from Vince: podman machines and images are being standardised under `~/Development/Lab/m4pro/podmanager/`; `opencode-lab` is going away and the new machine is `opencode`. OpenCode JSON model overrides live at `podmanager/images/opencode/overrides`; `podmanager/images/opencode/run.md` probably replaces the old `opencode-image/opencode-help.md` (Vince unsure, not read yet). Recorded in the CLAUDE.md pickup step 3 and the M4 notes header. Commit `a763684`, pushed.

**Prior session:** 2026-11-15 → 11-16. Pre-arrival sweep and two transcript digests (Kiro Crew talk, Code with Claude London), the "Harness, Loop, Graph" X post fetched via fxtwitter, repo scans dropped as off-mission, Studio arrival moved to ~11-23, Plane on the VPS advised against, a draft task-file template for Claude-plans / local-implements, and a draft headless arrival checklist. One memory banked, five commits, all pushed.

**Prior session:** 2026-11-08. Three short threads: an OpenCode-vs-curl GPU test read from screenshots, the trust-pass container design (added to the vault entry), and the pre-Black-Friday Studio remote access + UPS research (subagent, gitignored local file). No memories banked, two commits, both pushed.

**Prior session:** 2026-11-07 (evening, short). Security thread from a Robin-surfaced post on the October CLAUDE.md / AGENTS.md hijack: sources verified, trust-pass checklist vaulted, podman-on-the-M4 chosen for trust passes, Studio tenancy question opened. No memories banked, two commits, both pushed.

**Prior session:** 2026-11-07. Closed the **Macalla summarisation** track: a prompt-sensitivity rerun ruled out the Macalla prompt as the cause of the long-meeting misses, Vince dropped chunking, and Macalla was wired to oMLX (LFM2 interface test). Transcription stays on Parakeet. oMLX set up as a Homebrew login service with an internal model folder; ceiling back to 11 GB. One memory banked, two commits.

**Prior session:** 2026-11-06 (evening, after the reboot). Finished the **Macalla summarisation test**: Gemma 4 12B reruns at a 12 GB ceiling (passes 48 min both modes, fails 76 min both), then LFM2-2.6B-Transcript downloaded and tested in two prompt formats (fails, invents decisions/owners). Results table written up for reddit. No memories banked, one commit.

**Prior session:** 2026-11-06 (afternoon). Downloads (elephant-1, Parakeet TDT v3, Whisper large-v3-turbo, Qwen3-ASR-1.7B, Gemma 4 12B oQ4e-mtp) and the first **Macalla summarisation test on oMLX**: Qwen3.5-9B failed both meetings; Gemma 4 12B passed one run before hitting the memory guard. Closed mid-test for a reboot. No memories banked, one commit.

**Prior session:** 2026-11-04 (short). Mail triage after Vince fixed his forwarding filters: 4 threads (Global AI Weekly #174, AgentNews #35, AI Tinkerers #51, a Cloudflare recap), all `sage-processed` + `archived`, nothing owed. Forwarding verdicts set. Top find: NVIDIA Nemotron 3.5 Transcribe as a batch speech candidate. No memories banked, one commit.

**Prior session:** 2026-11-01. Opened the **local transcription** track (oMLX as the single local speech engine), then a research run: Vince's links, mail, HN/GitHub and reddit sweeps via four parallel agents. M4 oMLX upgraded to 0.7.3; LiteLLM dropped from the day-one Studio stack; elephant-1 added to the decision-model lineup; Macalla's next need re-prioritised to summarisation. No memories banked, three commits.

**Prior session:** 2026-10-18 → 10-25 (reopened after its close). M4 sitting 4: oMLX installed (formula trust pass first), engine swap passed with config-only changes, StreamFilter rerun 6/6, and a two-mode engine benchmark (cold prefill + agent loop) that came out a tie within a live session. Ship date settled. After the close: research sweep, MTP hypothesis queued, SRE-promises vault entry, engine soft-pinned for the Studio, decision models downloaded. One memory banked, about a dozen commits.

**Prior session:** 2026-10-13 → 10-16 (one session, four days). Closed with sitting 3 at 24/24 with scaffolding and a new vault entry. Earlier part: Reddit research (Vince's drops + Sage's own sweep), DSH provenance, FileVault SSH unlock, REA logged, subscription-terms change found, email triage, Sage's reddit account found shadowbanned + appeal, and **sitting 3 retry**: 17/24 with group 4 running; **StreamFilter 32K fail → 48K pass**. Coding-agent handoff for inception. One memory banked (+1 updated), two commits.

**Prior session:** 2026-10-12 evening. M4 trial sitting 3 run 1 (metrics proxy, ATDD) — failed 9/24; `disabled_providers` applied and found not to cover the unreadable-config case; Ollama `timings` discovered. No memories banked, one commit.

**Prior session:** 2026-10-12 (short, ~1 hour, skills refresh). Sitting 2 rerun on a non-Qwen model: **gemma4:12b passed 14/14 in ~26 min**, needing two "continue" nudges. A false start ran silently on OpenCode's cloud default because SELinux blocked the mounted config. Lessons added to the ATDD handoff and the cheat sheet. Atlas overview refreshed. No memories banked, one commit.

**Prior session:** 2026-10-11. M4 trial **sitting 2 done**: first ATDD run on a local model (Claude-drafted acceptance tests, qwen3.5:9b in OpenCode implements). Thinking on passed 14/14; thinking off failed. Permissions pre-approved in the managed config, and the "don't edit the tests" rule turned out to need an OS-level read-only mount. Model revision log, OptiQ question, OpenCode prompt anatomy, metrics-proxy shape (launchd). No memories banked, one commit.

**Prior session:** 2026-10-09 → 10-10. M4 trial sitting 1 completed in a Podman-sandboxed OpenCode against native Ollama; several hands-on lessons about how local inference behaves (thinking cost, KV cache, verbose stats); GPU-monitor review and a monitoring decision; sitting 2 specified. No memories banked, one commit.

**Prior session:** 2026-10-04 → 10-08 (one session across several days). Research sweeps (inbox, reddit, HN, Weekly Claw ep. 32, two Vince-supplied links), the M4 trial narrowed to one pick per layer, first two triage sheets, Studio prep (model downloads, SSD format), and a reddit-comment voice rule after a removal. One memory banked, one commit.

**Prior session:** 2026-10-03. Short, single-thread: opened the **spec-standard-for-AI-coding** topic. Read five design docs from a work repo (**Engineering's practice, browsed for learnings — not Vince's**), extracted a three-genre model of design documentation, and landed the sharper finding that **spec density scales inversely with executor capability**. Full analysis in gitignored `local/spec-standard-for-ai-coding-20261003.md`. One memory banked, one commit.

**Prior session:** 2026-09-20. Communication-shape fix landed (output style `Sage Dialog`), `claude plugin eval` exercised against the interim skill and parked, first-pass planning for the local-inference track (detail in gitignored `CLAUDE.local.md`).

**Prior session:** 2026-09-18. Housekeeping pass after a ~10-week gap (no commits between 2026-07-05 and 2026-09-18) — cleared every expired date-gated item across the brief, the local file, the watchlist, the vault entry + INDEX row, and the model memory. No project work advanced; the queue is unchanged apart from the prunes.

**Prior session:** 2026-07-05. Vince reported **inception built the coding harness and proved it out on tvo-skyline** (tvo-skyline = test bed; inception unstalled; UI-work optimization is the next tvo-skyline phase). Evaluated **frontier** for UI work — ruled out. First real AgentMail triage: **Homecrew** logged (watchlist + local pointer), **AgentNews #15** distilled to `inbox/`, both threads archived. Session ran on **Fable 5** (access restored); model reconcile flagged. Two memories updated, one commit.

**Prior sessions:** 2026-06-26 (in-repo coding harness vaulted + Inception scaffolding spec; work skills repo confirmed live; Atlas overview created; Fable 5 restricted → Opus 4.8 standard; inception decomposition plan accepted; three commits) · 2026-06-10 evening (two new work repos scanned + review closed; scrub rule broadened; AI-call outcome resolved; negative-space documentation vaulted; git-commit skill retired to a global rule; five commits) · 2026-06-10 midday (short; on-demand routing → bootstrapping agent; Fable 5 research + model pin; commits `51858c6`, `dc4a7e2`) · 2026-06-05..09 (multi-day, eight threads, two memories banked). Threads retained below under *Earlier archaeology*.

## What got done — 2026-11-24 session

Checklist step 12 (GPU visibility), ticked in `local/20261116-studio-headless-arrival-checklist.md` (gitignored). Addresses stay in the local files.

- **Tool comparison (from the READMEs).** macmon (Rust, MIT) and mactop (Go, MIT; v2 moved to `metaspartan/mactop`) both read IOReport + SMC without sudo. macmon has `pipe` (JSON) and `serve` (`/json` + Prometheus `/metrics`, host-bindable); mactop is broader (DRAM bandwidth, fans with SMC *write*, 22 layouts, `--headless`, Prometheus). Vince meant **mlxtop** (`maximpri/mlxtop`, Rust, MIT, single maintainer): an LLM-runtime view (oMLX tok/s, prefill, queue, cache plus memory/paging/GPU, one-line verdict); its `serve` is loopback-only. Verdict: **macmon = the remote feed for the On Air sign; mlxtop = diagnosis over SSH.** Neither has an iOS app; a search found no iOS client for macmon (Cores: Remote Hardware Monitor is the nearest, built on Libre Hardware Monitor, unverified on Apple Silicon GPU; one 0-star GitHub SwiftUI client). **Vince: "looks like I have an iOS app to build."**
- **Sage's SSH key.** Sage declined to pick the passphrase (it would sit in the transcript); Vince generated it, stored it in the Keychain via `ssh-add --apple-use-keychain`; `Host studio-sage` with `IdentitiesOnly`. Installed on the Studio's `vebutton` account with `from=<M4 tailnet IP>,no-port-forwarding,no-agent-forwarding,no-X11-forwarding,no-pty`. Separate non-admin user offered; Vince chose this scope. Verified: login works, pty refused, `-L` forward "administratively prohibited". Working rule: Sage does read-only diagnostics freely and asks before state changes; **Vince does the setup steps himself for the learning**, Sage troubleshoots.
- **macmon (12a–c) DONE.** 0.12.1 via brew; `local.macmon` system LaunchDaemon (`serve --host <tailnet IP> -p 9090`, `UserName` vebutton, KeepAlive) instead of `serve --install` (a LaunchAgent). **Hang from the tailnet:** TCP connected but no reply; a hand-run `serve` answered on loopback and hung on the tailnet IP, isolating the **application firewall**; fixed with `socketfilterfw --add/--unblockapp` on the Cellar path. `tcp:9090` added to the `tag:studio` grant. Verified from the M4 (200 in 47 ms) and after a headless reboot (GPU MHz and power read with nobody logged in). TUI over SSH needs `ssh -t` (error 6 "Device not configured" without it). Live test: oMLX at 85–91% GPU, ~36 W, 16.5 GB for the 27B.
- **Monitor "not detected."** Diagnosed first as a hot-plug miss, then an SSH-unlock theory (both wrong); **actual cause: the Dell box was giving the monitor's input to the M4.** Unplugging the M4 restored the Studio display. All ports and the SSH unlock are cleared. A 1920x1080 unnamed display = Screen Sharing's virtual display.
- **audiomxd + configd at ~1 core idle.** CPU-resource diag reports since 11-22; the heaviest stack is `BTAudioRoutingRequest` → `SCDynamicStoreCopyConsoleUser` looping with no console user (a macOS bug). GUI login over VNC dropped both to 0%; **a locked screen keeps them at 0%**. Bluetooth off was rejected (Bluetooth keyboard). Adopted routine: after each reboot, SSH unlock, VNC login, lock the screen.
- **mediaanalysisd at ~3.4 cores after login: iCloud Photos was ON**, despite the 11-23 notes saying Photos/Drive/Keychain were off during Setup. Vince: "I didn't want iCloud at all." He turned off all iCloud services and Siri except **Find My** (kept for Activation Lock). The library shrank from 1.1 GB to 127 MB; the daemon went to 0%. "Access iCloud Data on the Web" left on (account-wide).
- **Troubleshooting PDF (Vince's ask).** `local/studio-troubleshooting/`: `studio-troubleshooting.md` (source) + `render.py` (reportlab via `uv run --with`, a tiny markdown subset) → versioned `20261124-studio-troubleshooting-vN.pdf` (v1–v6). Covers firewall, FDA, SSD mount, LaunchDaemons, an after-`brew upgrade` checklist, remote access, the monitor, audiomxd and iCloud.

## What got done — 2026-11-22 → 11-23 session

Live coaching through `local/20261116-studio-headless-arrival-checklist.md` Phase 1 (ticked in place, gitignored). Network specifics (addresses, tailnet name) stay in the local file.

- **Steps 1–5.** Setup Assistant moved the Studio from Ethernet to Wi-Fi after the Apple ID sign-in; **Vince keeps Wi-Fi until the Black Friday hardware lands** (long cable through the house meanwhile). Private Wi-Fi Address to be turned off so the DHCP reservation holds. Automatic macOS update installs off; **"Install system data files and security updates" kept on** (mostly no restart; SSH unlock covers the rest). iCloud: Apple ID yes, Find My on, Drive/Photos/Keychain off (Keychain off because agents run on the box). Siri screen was skipped by Setup; optional. **FileVault was enabled silently by Setup Assistant**; recovery key switched off the Apple ID with `sudo fdesetup changerecovery -personal` (three prompts: sudo password, username, password). Energy settings done. Dedicated ed25519 key for M4 → Studio with a passphrase (reason given: an unencrypted key is a bearer credential to anything that reads `~/.ssh`), `Host studio` in the M4's ssh config.
- **Step 6, reboot test: PASSED.** Pre-boot SSH unlock on Ethernet, then again on **Wi-Fi with the cable unplugged** (answers the "Wi-Fi from 26.5" uncertainty in practice). Password auth then turned off with a drop-in `/etc/ssh/sshd_config.d/010-keys-only.conf` (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`; the `010-` prefix beats Apple's `100-macos.conf` because sshd takes the first value). **Pre-boot unlock still works and still takes the password**: it is a separate service that unlocks the disk before the keys are readable. The checklist's "unverified" item is answered. Vince's confusion ("behaviour is the same") resolved: the change only affects people without the key.
- **Step 7, firewall: done.** Application firewall on, stealth on, signed built-ins allowed, downloaded signed apps not auto-allowed. The default list had `/usr/bin/python3` and `/usr/bin/ruby` allowed inbound; both now blocked (Homebrew's Python for oMLX is a different path).
- **Step 8, Tailscale: mostly done.** Account on a personal identity; device approval on for now; M4 runs the Standalone app (CLI at `/Applications/Tailscale.app/Contents/MacOS/Tailscale`); Studio runs Homebrew `tailscaled` as a root LaunchDaemon (`sudo brew services start tailscale`), tagged `tag:studio`. A first `tailscale up --advertise-tags` failed ("requested tags are invalid") until the access rules were saved. **Phase-1 access rules** replaced the default allow-all: own devices reach each other (`autogroup:self`), members reach the Studio on TCP 22/5900/8000, tag owners for studio/kvm/subnet; the LAN-IP and exit-node rules wait for the Brume; Tailscale SSH section dropped (macOS OpenSSH in use). ICMP ping to the Studio times out by design. `tailscale ping` direct on the LAN, SSH over the tailnet works (`studio-ts` host alias added).
- **Correction: Tailnet Lock can't be on with device approval** (Tailscale's own error). Under Tailnet Lock, signing a node replaces approving it. Fixed in `local/20261108-studio-remote-access-ups.md` and the checklist. Plan: device approval off just before `tailscale lock init`.
- **Tailnet Lock ENABLED 11-23** after the pause: `init` needs a rerun with `--confirm`; secrets saved; admin UI "2 signing devices assigned"; Studio `tailscale lock status` shows it signed (`SigKind: direct`); `ssh studio-ts` passes. Before that it was paused before init. Signing devices: M4 + iPhone (iPhone on the tailnet, its `tlpub:` Tailnet Lock key copied, not the node key). **Open uncertainty:** whether the iPhone app can actually sign new nodes; if not, the disablement secrets are the real backstop. Studio deliberately not a signing device (a compromised agent could sign rogue nodes).
- **Off-LAN test passed** (M4 on the iPhone hotspot, `ssh studio-ts`). The Tailscale iOS app has no SSH client; hotspot from the M4 avoids putting a key on the phone. **Wi-Fi reservation:** Private Wi-Fi Address set **Off** (not Fixed: Fixed is a made-up MAC that `networksetup` doesn't show), DHCP reservation at the address already held.
- **Step 9:** GPU wired limit set live to 236000 MB; **not permanent**. Vince asked to be reminded; reminder is in the CLAUDE.md pickup (raise after first big model loads and after any reboot).
- **oMLX version reopened and DECIDED: 0.8.3 via Homebrew** (Vince). 0.8.0 stable landed 11-18, 0.8.3 on 11-22; the formula only builds the newest tag. Review in `local/20261123-omlx-08-review.md`: the Prefill Accelerator (the reason 0.8 was avoided) is opt-in; #5250 closed as a false alarm (slow external disk); M5 gains in 0.8.x; #4561 still open in both lines; new #5550 (0.8.3 can't load a 413 GB model with SSD offload on an M5U 256GB, 0.8.2 can) doesn't hit the in-memory day-one models. Fallback: 0.8.2 DMG. Formula diff 0.7.3 → 0.8.3 benign (adds the `cluster` extra, `zeroconf`).
- **Install attempts:** Sage's first tap command was wrong: bare `brew tap jundot/omlx` looks for `jundot/homebrew-omlx` and GitHub answers with a login prompt; the M4's tap uses the explicit URL `https://github.com/jundot/omlx`. tmux installed for the long build (Vince was remote at a café). `--with-custom-kernel` then failed: it needs the Metal compiler, which only ships with **full Xcode** (plus `xcodebuild -downloadComponent MetalToolchain`). Vince chose to install Xcode from home via the App Store (`mas` = same App Store source via CLI; `xcodes` = versioned downloads from the developer site).
- **Hardware pivot:** reviewed a "Home tailnet" diagram from an earlier voice chat (`collateral/Home-Tailnet-Diagram.pdf`). Its main error: it calls the Studio's `tailscaled` "up at boot", which isn't true under FileVault. Kept from it: Tailscale Personal is non-commercial only; test the M4 with the work VPN; work VM stays off the tailnet; Hetzner front door is an undecided Robin-design option. **Vince chose the Comet KVM over the Brume** (VNC needs macOS up, so it doesn't replace a KVM; the Comet can probably jump-host SSH to the pre-boot unlock, untested). Comet ordered ($79, delivery ~Dec 9); Brume optional. **UPS:** APC BX1500M ($149) rejected as simulated sine; CP1500PFCLCD ($239 today) bought Friday 11-27 at the sale price or at $239.
- **Screen Sharing can't be enabled remotely on macOS 26:** `launchctl enable` + `bootstrap` loads it, but connections fail with "Screen Sharing is not permitted… Disable and re-enable… in System Settings". Must be toggled at the keyboard before the screen is disconnected. Checklist steps 3 and 13 annotated.
- **oMLX live (evening, Vince home).** Full Xcode from the App Store (iOS platform skipped; Metal Toolchain 27.2 is a post-install component), `xcode-select` to Xcode, then the install succeeded. `brew services start jundot/omlx/omlx` (full name pins the tap). Configured via the web admin over an SSH tunnel (`-L 8001:127.0.0.1:8000`, since the M4's own oMLX holds 8000): admin key, host `0.0.0.0`, port 8000. **Vince corrected Sage: the external SSD exists to keep big models off the internal 2TB, so models stay on `/Volumes/LLM-2TB/mlx/`**; oMLX's Python needed removable-volume access; SSD cache stays internal. Firewall: oMLX renames its process (`omlx-server`), so the binary came from `lsof -d txt`; allow added for Homebrew's versioned python@3.11 `Python.app` path (re-add after Python upgrades; it allows any Homebrew 3.11 server).
- **Load test:** Flash-Next 4-bit (104G) and GLM-5.3-Flash 4-bit (190G) both load and answer under the 236000 MB wired limit, no guard refusal. Request logs live in `~/.omlx/logs/` on the Studio, not the Homebrew log.
- **Sage's access:** `OMLX_STUDIO_API_KEY` in `.env.local` (Vince); verified 401 without, 200 with. Sage's stated caution: no SSH shell for Sage in an auto-mode session that also holds mail/GitHub/Slack credentials and reads web pages; API key yes, SSH only for read-only checks Vince approves. Not formally decided.
- **Macalla on the Studio:** Macalla refuses plain http for non-localhost, so **Tailscale Serve** fronts oMLX with a tailnet HTTPS cert (`sudo tailscale serve --bg 8000`; HTTPS Certificates on; `tcp:443` added to the Studio grant; the cert puts the tailnet and machine name in public CT logs). Confusion over "which key" came from two servers with two keys; Sage first wrongly said there was one. Macalla needed an app reset to drop the cached M4 key. Vince ran a custom and an auto summary on one transcript: both worked. Work-meeting boundary question raised, not answered.
- **Screen Sharing on** at the keyboard (off/on, admin user only); VNC from the M4 over the tailnet works in Standard mode.
- **Wired limit made permanent** (LaunchDaemon running the sysctl at load; verified after reboot).
- **The reboot exposed the per-user-agent gap in practice:** Tailscale up (Serve answered 502), oMLX down until a GUI login. **Decision (Vince): oMLX moved to a system LaunchDaemon** (`local.omlx`, `UserName` set). Headless reboot tests then hit two more gates, each diagnosed live: external drive not mounted without a login (fixed with `AutomountDisksWithoutUserLogin`), then a TCC refusal of removable-volume access "in background session". Granting FDA to `Python.app` (the binary `lsof` showed) didn't fix it; **the TCC log named `bin/python3.11` as the responsible binary**, and granting that did. Vince temporarily added his Ansible SSH key so Sage could read the TCC log over SSH (zsh's builtin `log` shadows `/usr/bin/log` remotely). Final headless reboot: all four models listed with nobody logged in. **Vault candidate:** "headless macOS service reading an external drive: three gates" (mount without login, TCC in background sessions attributing to the interpreter, versioned Homebrew paths in privacy/firewall grants).

## What got done — 2026-11-19 → 11-21 session

### Thread A: oMLX admin check + engine setup
- Studio: Vince said on 11-19 that it was supposedly arriving that day, so Phase 0 of the arrival checklist was too late. Arrival not confirmed in-session.
- Vince's oMLX dashboard screenshot (`collateral/20261119/omlx-ui.png`): usage by day/hour, active models, SSD cache. Per-request timing is in `omlx.log` (prompt tokens, output tokens, tok/s, TTFT), so prefill = prompt / TTFT. **The metrics proxy is redundant on the oMLX path.**
- clef-flash missing from `/v1/models`: the login-service oMLX had started before the SSD was mounted (`Permission denied: '/Volumes/LLM-2TB'`). Restart after mounting fixed it. The permanent fix (TCC / removable-volume permission for the LaunchAgent) is deferred by Vince ("we'll discuss #2 later").

### Thread B: Typed Decisions benchmark
- Runner `local/decision-test/run_typed_decisions.py` (+ `run.sh` wrapper; zsh doesn't word-split `$R`). Same maths as the dataset's scorer, plus reading oMLX/Ollama's scalar `noul` as P(true) (without it, noul answers scored as empty).
- Results (acc / ECE): elephant-1 0.749 / 0.108, d3-mini 0.727 / 0.042, clef-flash 0.695 / 0.013, strands-decider 0.605 / 0.101, Qwen3.5-9B plain-chat baseline 0.558 / 0.146. Our builds match the published numbers within ~1.5 points. strands' vendor ECE (0.064) did not hold. Agent-trace observability is the weakest workflow for every model.
- elephant-1's `serve.py` needs `python -E -s` (`-I` drops its own directory from the import path). Write-up: `local/decision-test/20261120-typed-decisions-results.md`.

### Thread C: HN pre-filter test (real traffic)
- AgentMail inbox ruled out as the main test (46 threads, 4 positives). Built `local/decision-test/hn-set/` instead: `fetch_hn.py` (Algolia, >150 pts, three sweep windows, 1,088 stories), `match.py` (candidate labels), `build_and_run.py` (58 hand-reviewed positives; reader profile from the CLAUDE.md tracks, not from the positives).
- AUC / skip at 90% recall: d3-mini 0.933 / 84%, elephant-1 0.931 / 78%, strands 0.908 / 72% (0.39s p50), clef-flash 0.894 / 72%. **Benchmark calibration did not predict the real-traffic ranking.** All four missed "Jev meets the Trolley Problem".
- **Decision (Vince, 11-20): commit to oMLX. Ollama and strands-decider out; elephant-1 out (11-21, needs its own server).** elephant-1 and strands were then run on HN anyway "for the fun of it" / a reddit post.
- Reddit post drafted: `local/20261120-reddit-post-decision-models.md`, says Claude did the sweeps (Vince's call). Vince posts later from his own account.

### Thread D: spec standard → guest-agent drafts
- Drafted `local/20261121-guest-agent/INVARIANTS.md` (8 rules + out of scope) and `VERIFICATION.md` (10 checks V1–V10, each tied to a rule; V1–V3 = minimum before coding; evidence line per run).
- Vince decided: **a backup that can't be app-consistent fails** (no silent fallback; unenrolling returns a VM to agentless behaviour); **no retries**; freeze cap `QUIESCE_MAX` = **10 s**; failure reason in **job status** for now (UI/alerts later).

### Thread E: vault
- `vault/2026-11-21-confidence-gated-escalation.md` (seed, multi-source: Proceda, Hightouch, own M4 runs). Two rules: pick the threshold on your own labels; gate humans on the cost of undo. Adds a random sample of below-threshold items as the blind-spot check. Commit `8c1984f`.

## What got done — 2026-11-15 → 11-16 session

### Thread A: pre-arrival sweep + transcripts
- Sweep file `inbox/20261115-sweep.md` (5 mail threads, all archived). Added the AWS "Beyond the Claw" talk: Kiro Crew = Apache-2.0 workspace but a proprietary default agent billed in credits; its starter recipe (scheduled job, sandbox on, autopilot off) went into the Robin service-design trigger.
- Vince's "3-hour Anthropic class" turned out to be the Code with Claude London transcript (8 sessions). Digest `inbox/20261115-code-with-claude-london.md`: three kinds of eval case, remove old-model prompt patches (keep the reason beside each defensive line), generate → evaluate → repair, short prompt + skills + bash/read/write with MCP last, subagents only for parallelism or a fresh reviewer, verification built into the artifact (DOM state contract, invariants, probes, recorded evidence), Routines, CMA memory stores + "dreaming", team norms. Raise-when triggers in CLAUDE.md.
- "What's in a Harness" X post: WebFetch gets 402 on X; with Vince's approval, curl to api.fxtwitter.com worked. Saved with Sage's read as `inbox/20261115-harness-loop-graph.md` (contract with `done_when`, write it twice, loop on evidence, EXPECTED/SAW + DEAD ENDS, freeze passed nodes, **gate humans on the cost of undo, not on confidence**).
- Commits `94eca9e`, `1f942d3`.

### Thread B: scope correction
- Sage had proposed scanning Vince's repos for committed `settings.local.json` and a CI supply-chain IOC. Vince: off-mission; Sage's goal is helping him use the Studio and pick tools; trust-pass covers untrusted code. Scans dropped. **Memory banked:** `feedback_stay_on_studio_mission.md`.
- Status from Vince: FileVault will be on; Comet waits on the Black Friday sales; trust-pass container not started (sidetracked by n8n containers, possibly Plane on a Hetzner VPS); the 09-01 "agentic docs" email DROPPED (he doesn't recall it).

### Thread C: Claude plans / Studio implements
- Studio arrival moved to ~Mon 11-23 (was 11-19).
- Plane (Jira-like) on the VPS: Sage advised skipping it. More learning plus a server to maintain; Issues + files in git are enough until there's an agent fleet or non-git clients. Vince weighing it.
- Coordination answer: GitHub Issues = the queue only, a task file in the repo = the instructions, a test = done.
- Draft v0 `local/20261115-task-file-template.md`: survey (Spec Kit, Kiro specs, OpenAI ExecPlan, Anthropic feature-list harness, Pocock issues, Aider architect/editor, plus counter-evidence that mixed planner/executor pairs gained nothing in one study), why ours needs more for a weaker executor (skeleton, locked tests + hash, context floor, re-injected rules, exits), the template, open questions. Vince: not set in stone, wants to see what others do. Next: try on one real task. Commit `6680445`.

### Thread D: headless arrival checklist
- Draft v0 `local/20261116-studio-headless-arrival-checklist.md`, three phases because the BF hardware lands after the Studio: before arrival, day one with a screen (Remote Login before the first FileVault reboot, auto-updates off, `tailscaled` daemon, wired limit, oMLX 0.7.3 with internal SSD cache), and when the UPS / Brume / Comet arrive (unattended shutdown, power-on trap, external SSH unlock, KVM at the FileVault prompt). Done-when: from the phone, off-network, after a power pull: unlock, SSH, oMLX replies.
- Vince decided: screen available for day one; Apple ID on the Studio (so choose a recovery key over Apple ID unlock, Find My on, Desktop & Documents sync off); one admin user to start. Commit `8f50614`.

## What got done — 2026-11-08 session

### Thread A: OpenCode vs curl on oMLX (Vince's screenshots, `collateral/20261108 opencode vs curl/`)
- Same summary task on `Qwen3.5-9B-oQ4e-mtp`: OpenCode (podman) 15.7s cold, 13.0s warm; bare curl ~40s twice.
- After a **cold** OpenCode session the GPU stayed at 100% for ~2 min past the answer; warm turns didn't. Vince saw it with "hi" as the first message too.
- Sage's hypotheses (not verified, log not read; it's outside the project dir): (1) curl is slower because thinking is on by default server-side and `jq '.choices[0].message.content'` throws away `reasoning_content`, so a long hidden think looks like dead time; OpenCode's system prompt seems to keep the think short. (2) The post-answer GPU load is OpenCode's background **session-title** request (first message only), running long with thinking on and no `max_tokens`. Fix belongs in OpenCode config (`small_model` with thinking off), not server defaults, per the keep-server-defaults-stock rule.
- Verification steps given: `.usage` + reasoning length on the curl; a second request in `omlx.log` right after the answer.

### Thread B: trust-pass container design
- Vince: dedicated podman machine mounting the dirs to analyse, Claude Code in a container. Confirmed, with two adjustments: macOS podman's default machine mounts all of `/Users`, so a dedicated machine is a real second wall; and Claude Code in the container brings the credential the measured attack steals.
- **Decided: Claude does the reading** (the 9B is weak at judging intent in prose).
- Added a *Container setup* section to `vault/2026-11-07-untrusted-repo-trust-pass.md`: three walls (dedicated machine mounting only `~/trust-pass/`; no reusable credential, revocable `claude setup-token` per pass, nothing from the host's `~/.claude`/`gh`/`.ssh`/`.env.local`; egress to `api.anthropic.com` only via an `--internal` network + allow-list proxy, iptables-with-NET_ADMIN as the weaker fallback). Also: prepare clone + upstream fetch on the host, `:ro,Z` mount, launch from an empty dir, inspect the container's own `~/.claude` for tampering before discarding. Untested; check that `--volume` really replaces the default mount, and log any extra host Claude Code needs.
- Vince takes it to a new trust-pass project and reports back. Commit `2f6e36c`.

### Thread C: Studio remote access + UPS (due before Black Friday, Nov 27)
- Vince's inputs: ISP gateway only today (model in `CLAUDE.local.md`), role "advise", budget under $300 for both.
- Subagent research → `local/20261108-studio-remote-access-ups.md`. Outcome: keep the ISP gateway; Tailscale in three independent places (open-source `tailscaled` on the Studio, the only Mac variant that runs pre-login; the Comet KVM's built-in Tailscale; a GL.iNet Brume 2 on the LAN as subnet router + exit node). The Brume's key job: Tahoe's FileVault SSH unlock is LAN-only and the Studio's Tailscale isn't up until unlock. Hosted Tailscale + Tailnet Lock over Headscale. UPS: CyberPower CP1500PFCLCD (pure sine), target ≤$190; CP1000 too tight at peak.
- Unverified / arrival-day tests: headless UPS shutdown with nobody logged in, power-on after an outage that the UPS rides through, KVM keyboard at the FileVault prompt, per-user services (oMLX, OpenClaw) not starting after an unattended reboot.
- Vince: GL.iNet accepted. Still open: FileVault on? Comet bought? Commit `f85991f` (ISP/gateway detail moved to the gitignored local file before commit).

## What got done — 2026-11-07 evening session

### Thread A: verifying Robin's hijack post
- Robin's summary claimed an in-the-wild CLAUDE.md attack with persistence via MCP config and silent
  website-triggered downloads. Checked BleepingComputer, the CSA research note (2026-10-27) and CSO.
- **What holds:** a real incident, but it was Codex reading an AGENTS.md in a customer's `~/Downloads`,
  blocked before execution. Controlled tests: Codex ~90%; Claude Code redirected to a researcher server
  ~50% of the time, OAuth token replayed against the real API.
- **What was overstated:** cross-project persistence via MCP config was not shown (the CSA note
  describes the instruction-file → settings-file chain in general); the website download needs the
  user to then launch an agent in Downloads. The cited Aviatrix source could not be found.
- Robin's `find -maxdepth 3` check misses deep files and all settings files (`.claude/`, `.mcp.json`).

### Thread B: exposure read and where to run trust passes
- Exposure: M4 OpenCode small (container, `:ro,Z`, local oMLX); this Mac's Claude Code is the real
  exposure (subscription login); Studio is the worst fit (unattended, config drift unseen).
- Macalla (forked) brought 1 extra CLAUDE.md and 26 AGENTS.md. Claude Code mostly ignores AGENTS.md;
  OpenCode reads it. The diff against upstream is what matters.
- **Ruled out:** running trust passes from Sage, because this session holds AgentMail, GitHub, Slack
  and Playwright. A bare workspace on the same macOS user still leaves the Claude and `gh` logins
  on the machine.
- **Decision (Vince):** trust passes run in a podman container on the M4. Not today.

### Thread C: Studio tenancy question opened
- Vince leans podman; a contact runs Proxmox with one VM per app on a PC. Proxmox doesn't run on
  Apple Silicon. Starting view: engine native (MLX needs Metal), tenants in podman reaching it over
  the network. Logged as an open design question in the brief.

### Memories banked
- None.

### Commits
- `18d71c6` — trust-pass vault entry, INDEX row, CLAUDE.md items. Pushed (also pushed `554f38a`, `16b8e24`).
- Session close commit (this one).

## What got done — 2026-11-07 session

### Thread A: where the reference facts came from, and the LFM2 prompt
- Vince asked whether the 10 facts per meeting were made with the Macalla prompt. No: from his
  recollection, checked against the transcript, written before any model output.
- Saved LFM2's native-format prompt (request params, system, user; transcript elided) to
  `local/summary-test/20261107-lfm2-prompt.md`. Caveat: its user prompt combines three of the
  model card's prompts, and the decisions / action-items wording is what invited invention.

### Thread B: prompt-sensitivity check
- Vince's question: did the Macalla prompt ("main topics", "remove filler") cause the misses rather
  than the model? Evidence for: all three models missed the same operational asides. Evidence
  against: the length rule never binds (~5K chars output vs 58K cap; 7 of 8 sections).
- Test: Gemma, the 76-min meeting, thinking off, baseline settings + one sentence asking for operational
  issues, blockers and environment/access status (`--extra` flag added to the runner).
  Run `20261107-062850`: **5.5/10 vs 6/10 baseline**; demo-app-down and CLI still missed; output
  shorter; same reversed owner. Conclusion: not the prompt.

### Thread C: Macalla handoff and outcomes
- Wrote `output/20261107-macalla-omlx-lfm2-handoff.md` (plumbing-only test with LFM2). One claim
  was wrong: the localhost→Deepgram adapter blocker applies only to transcription; summaries use
  Macalla's built-in Custom (OpenAI-compatible) provider. Macalla's report:
  `collateral/20261107-omlx-report-to-sage.md` (streaming works; validator reads only the first
  ~30 chars; no `max_tokens` sent).
- **Decisions (Vince):** no chunking; short meetings/quick looks local, long meetings needing a
  trusted summary go off-machine. Agreed with Macalla: keep Parakeet TDT v3 (speaker labels,
  already fast); oMLX transcription → Unscheduled consolidation idea.
- Model choice for Vince's Macalla experiments: Gemma too close to the ceiling for daily use;
  **Qwen3.5-9B** over LFM2 (better scores, LFM2 invents decisions/owners). Sage first suggested
  forcing thinking off server-side; Vince declined (Macalla can send the field when needed). Data:
  thinking on is better on 48 min (7 vs 6), worse on owners at 76 min, and ~2x slower.

### Thread D: oMLX housekeeping
- `Structured output requires xgrammar` log line explained: optional `--with-grammar` brew flag
  (~2 GB torch); not installed, schema not enforced. Vince: fine for now. Reinstall command
  (keep `--with-custom-kernel`) noted on the decision-models item.
- **Login service:** `brew services start jundot/omlx/omlx` (LaunchAgent `sh.brew.omlx`, KeepAlive,
  runs bare `omlx serve`, reads `~/.omlx/settings.json`). Source checked: a missing model folder is
  skipped with a warning. `model_dirs` = `~/.omlx/models` (Qwen moved there, 5.8 GB, diff-verified)
  then the SSD folder; SSD copy parked in `mlx-m4-moved/`; settings backed up. Ceiling 12.5 → 11 GB.
- Sage triggered a macOS Automation prompt (Terminal → System Events) by listing login items via
  osascript; Vince asked what it was. Advised Don't Allow; avoid permission-prompting commands
  without asking.

### Memories banked
- `feedback_keep_shared_server_defaults_stock.md`.

### Commits
- `554f38a` session state: close summarisation track, oMLX login service.
- Session-close commit (this update).

## What got done — 2026-11-06 evening session

### Thread A: Gemma 4 12B reruns
- Fresh oMLX after the reboot, 11 GB ceiling: 76-min thinking-off run **passed prefill** this time
  (the leftover-cache theory was half right) but was aborted ~22 s into generation at 10.8 GB.
- Vince raised the custom ceiling (entered 12.5 GB, oMLX saved 12.0 GB). All three reruns completed:
  76 min off 6/10, 48 min on **8.5/10 PASS**, 76 min on 5.5/10. Swap reached ~1 GB.
- Gemma verdict: passes 48 min in both modes, fails 76 min in both. Cleaner than Qwen on owners
  (thinking on invented none), but the long-meeting misses are the same items as Qwen's.

### Thread B: LFM2-2.6B-Transcript
- Vince asked what else to try. Web search found no head-to-head benchmark; leads were
  LFM2-2.6B-Transcript (purpose-built), Gemma 4 E4B, Qwen 3.5 14B (too big for the M4).
- Downloaded `mlx-community/LFM2-2.6B-Transcript-8bit` rev `7f7fdcd` (2.5 GB, LFM Open License v1.0,
  no custom code). oMLX needed `POST /admin/api/reload` (admin key as Bearer) to see it.
- Macalla prompt: 5.5 / 4, ignored the format. Native format (new `--prompt lfm` runner option,
  model card's system prompt + header + `**Speaker**:` lines): 7.5 / 4, but invents owners on every
  action item and invents decisions; on the 76-min meeting it framed the internal session as a customer meeting.
  Sage recommends dropping it.

### Thread C: write-up
- `output/20261106-local-meeting-summary-test.md` (gitignored): goals, setup, scoring method,
  results table, takeaways. Scrubbed of employer, customer and product names for a reddit post.

### Decisions / observations
- Working hypothesis (untested): on 16K-token meetings the single pass is the limit, not the model.
  Chunked summarisation is the proposed next test.

## What got done — 2026-11-06 afternoon session

### Thread A: downloads
Pulled into `/Volumes/LLM-2TB/` via `hf download --revision --local-dir` (revision read from the
`.cache/huggingface/download/*.metadata` first line), all logged in `local/m4-stack-week-20261006.md`:
elephant-1-9B-MLX-4bit (own folder, outside `mlx-m4/`), Parakeet TDT 0.6b v3, Whisper large-v3-turbo,
Qwen3-ASR-1.7B-8bit (listed by oMLX `/v1/models`; serving unverified), and later Gemma 4 12B oQ4e-mtp
(7.5GB, Apache-2.0). strands-decider re-pulled: same digest; the "0.2.0" in the sweep was strands'
serve tool, not the model tag (Sage had misread it). Read elephant-1's `serve.py` + `decision_mlx.py`:
FastAPI `/v1/systemone`, `/v1/models`, `/health`, default 127.0.0.1:8000 (clashes with oMLX, so run it
on 8100), no calibration file shipped.

### Thread B: summarisation test harness
Vince supplied a hand-rendered sample of Macalla's enhance prompt (Jinja-built in the app) and two real
work-meeting transcripts (48 and 76 min; the planned 90-min one was deleted). Sage wrote a stdlib-only
runner (`local/summary-test/run_summary.py`, gitignored) that rebuilds the prompt exactly, including the
app's length rule, adds a nonce so oMLX's SSD prefix cache can't help, streams the reply, splits out
reasoning, and auto-checks format. Vince asked for the plain-curl mechanism first: it is a single
`/v1/chat/completions` POST of system prompt + transcript, nothing more.
Grading: 10 reference facts per meeting, at least 4 from the last third, drafted by Sage from Vince's
recollections plus the transcript (`*-facts.md`). Pass = 8/10, no invented action items.

### Thread C: results
- **Qwen3.5-9B-oQ4e-mtp: no pass.** 48 min: 6/10 (thinking off, 4 errors) and 7/10 (on). 76 min: 5.5/10
  both ways; thinking on invented owners and a deadline. Both modes miss mid-meeting asides.
- **Gemma 4 12B oQ4e-mtp:** 48 min, thinking off: **8/10 PASS**, 161 s, 15 tok/s generation. The other
  three runs were stopped by oMLX's memory guard (11GB custom ceiling): thinking on was aborted at the
  10.7GB hard mark, and both 76-min runs were refused at prefill ("~11.90 GB peak, limit 10.45 GB").
  Sage's earlier "~9GB fits" estimate was wrong.
- oMLX scans models only at startup: a new folder needs a restart (the first Gemma attempt 404'd).

### Mistakes worth not repeating
- Printing `~/.omlx/settings.json` through a filter that missed the nested `auth` block put the API and
  secret keys in the transcript. Vince was told and advised to rotate (loopback-only, low risk).
- The `has_next_steps` check needed a prefix match ("# Next Steps and Roadmap").

### Open at close
Vince is rebooting to clear memory. Next: rerun the failed Gemma runs on a fresh oMLX before raising the
ceiling (see the CLAUDE.md brief, next-session item 4).

## What got done — 2026-11-04 session

### Thread A: forwarding filters + mail triage
Vince asked which emails Sage expected forwarded; his filters had been wrong, and he hand-forwarded three.
Sage had no formal list: the sources seen so far were AgentNews, AI Tinkerers Top AI Demos, Weekly Claw and
Cloudflare; Global AI Weekly arrives direct. Verdicts: AgentNews and AI Tinkerers yes (both reliably useful;
Vince says AgentNews now forwards by filter), Cloudflare marketing mail no (recap only, Clef already known).
Recorded in `CLAUDE.local.md` → Subscriptions. Triage note: `inbox/20261104-inbox-triage.md` (gitignored).
Keepers: Nemotron 3.5 Transcribe (open weights, top open English ASR, speaker ID, batch only, MLX unknown);
AgentMail Agent Armor (inbound prompt-injection screen) and per-inbox calendars; OpenAPPA (data-flow
guardrail); a one-engineer FreeBSD port with Claude + Codex built on 91 one-page plans; Skiller (skills as
form apps for non-technical staff).

## What got done — 2026-11-01 session

### Thread A: oMLX speech briefing for the live-transcript project
Vince asked what batch and real-time transcription could look like using only Ollama or oMLX, so he
could brief his new live-transcript project (which knew only the old transcribe-audio Whisper project).
Read the installed oMLX 0.7.1rc1 package (read-only, outside the repo) rather than answering from memory.
Found: oMLX bundles mlx-audio 0.4.3 and serves `POST /v1/audio/transcriptions` (batch, OpenAI-style),
a realtime WebSocket at `/v1/audio/transcriptions/realtime` (PCM16 mono 16kHz in, committed text deltas
out), plus TTS. Roughly fifteen speech model families load (Whisper, Parakeet, Canary, Voxtral, Qwen3-ASR
among them), MLX folders only. Realtime has two backends: Voxtral-realtime streams natively; everything
else uses a sliding-window re-decode that emits only stable text. One realtime session per loaded model.
Ollama 0.40.2 contains a transcription route string, but which models it serves is unverified, so it was
recorded as unproven for speech. Briefing: `local/20261101-voice-transcription-briefing.md`. The whisper
project's three setup questions (tool, model + format, SSD location) were Vince's to answer; Sage had no
record of them.

### Thread B: new track — local transcription
The Macalla project (Vince's from-source build of the Anarlog meeting recorder) used that briefing plus a
whisper setup summary to write `collateral/20261101-transcription-model-recommendation.md`. Decision:
**oMLX as the single local speech engine, long term**; Macalla keeps its built-in Parakeet (CoreML, in
process) until a small adapter change lets it reach an OpenAI-style server. Sage's part is the Mac Studio
project's step: pick and test the shared MLX speech model(s) on oMLX (M4 first), prototype realtime, hand
over endpoint + model IDs. **Vince's sequencing call: Macalla is not blocked, so decision models stay
first; the transcription test follows.** Open: whether the Studio's pinned oMLX 0.7.0 has the realtime
endpoint.

**Commits:** `5fbafe8` (track opened).

### Thread C: research run (links, mail, sources)
Four background agents in parallel: voice tools + Vince's links (no browser), AgentMail triage, HN/GitHub
sweep (no browser), reddit sweep (sole Playwright user, headless Firefox). Files in `inbox/20261101-*`.
Mail: 4 threads (Global AI Weekly #172/#173, AgentNews #034, AI Tinkerers #49), all `sage-processed` +
`archived`, nothing owed. Headlines: Wispr Flow / ElevenLabs are cloud-only on every tier; Kyutai Pocket
TTS small is tiny English voice cloning; pocketweb.tools ignores its chip/RAM parameters (a sales page);
"Qwen for Noobs" is about a 27B, but its context-left-per-turn tip targets the M4 compaction stalls. One
correction made to the reddit agent: it said there was no evidence oMLX serves transcription; Sage had
verified it from source that morning.

### Thread D: decisions Vince made on the findings
- **Upgrade the M4 to oMLX 0.7.3.** Formula diff reviewed first (benign: mlx-audio moves into oMLX's
  `[audio]` extra; better Metal-compiler check). `brew upgrade` kept `--with-custom-kernel`.
- **Backdoored Claude Code extension check:** Vince ran both checks (`authorized_keys`, LaunchAgent
  plist); both empty.
- **LiteLLM:** Vince asked what "pin by digest" means (install one exact build identified by content
  hash) and judged it unsafe; Sage recommended dropping it from the day-one Studio stack since oMLX serves
  both APIs. Recorded in `CLAUDE.local.md`.
- **REA:** Claude reportedly refuses it now; Vince: other models will, and it has valid uses.
- **elephant-1 added.** Finding while staging it: oMLX can't serve it (slot readout + block-bidirectional
  attention, CUDA-only upstream runtime). Mac ports ship their own serving scripts; `0x36` 4-bit picked
  for the M4, scripts to be read before running. SSD was not mounted, so not downloaded.
- **Studio pin** moves from "soft 0.7.0" to "lean 0.7.3" for the November review (sweep evidence that
  #4561 is not a regression and 0.7.0 has its own guard bug).

### Thread E: Macalla re-prioritised to summarisation
Vince reported Macalla fully working for transcription; its native macOS summariser (4K context) failed
on a 48-min transcript. Meetings run 30–90 min, about 18–25K tokens, and the model must live on the M4.
Vince put summarisation ahead of live transcription. Sage recommended testing the on-disk
`Qwen3.5-9B-oQ4e-mtp` first (ran at 48K on oMLX), with a faithfulness spot-check weighted to the last
third of the meeting and thinking on vs off; alternatives researched only if it disappoints.

## What got done — 2026-10-18 session

### Thread A: oMLX install and trust pass
Read the Homebrew formula before installing. It pins the source tarball and the core MLX pieces, but
resolves most PyPI dependencies as unpinned ranges at install time, bundles an audio/TTS stack that
can't be opted out of, needs Rust to build, and ad-hoc re-signs the custom-kernel libraries after
install to work around an upstream load bug. The tap tracks the newest tag, which was a release
candidate. Verdict: fine for a loopback lab run; not yet cleared as an always-on service. Vince chose
the rc via brew. Install built cleanly; all custom kernels load; a pip freeze was recorded.

### Thread B: sitting 4, the engine swap
The OpenCode change was endpoint plus model ID only, and the container reached oMLX first time
(loopback works, same as Ollama). The first request was refused by oMLX's memory guard: its
"balanced" tier counts only truly free pages, not reclaimable file cache, so on 16GB it computed a
ceiling just under the model's size. An explicit ceiling fixed it. oMLX also doesn't truncate
context the way Ollama's environment setting does, so the harness's own context limit is now the
only thing holding the 48K line. Rerun of the StreamFilter group passed 6/6 in about half an hour:
one compaction with no stall, the edit-tool rule survived it, and no subagents (the Ollama run used
three). It didn't stop at its own pass condition and hung on the out-of-scope end-to-end tests.

### Thread C: engine benchmark
Wrote a standard-library benchmark script with two modes. Cold mode prefixes each prompt with a
random ID so no cache can help: oMLX prefilled about 10–15% faster, Ollama generated about 30–37%
faster (different 4-bit weights, so not purely the engine). Loop mode grows one conversation over
eight turns with byte-identical prompts on both engines: per-turn wait stayed flat on both, and the
totals were within 10%. Ollama's in-memory prefix cache works fully inside a live session, so oMLX's
SSD cache only matters across unloads, restarts and concurrent sessions, which is untested.

### Decisions
- rc1 via brew is acceptable for the lab run.
- Decision models go ahead of the guest-agent spec work.
- The M4 trial is complete against its done-when list; the OptiQ 26B moves to the Studio.

### Commits
- This session's close commit.

### After the close (10-18 → 10-25)
- **Sweep:** no new mail. Two parallel research sweeps (reddit, and Hacker News/GitHub/vendor sources)
  went to gitignored inbox notes and were folded into the brief as raise-when triggers. A
  decision-model starter kit came out of it.
- **Monitoring:** the always-on native GPU app's value is that it works like an "On Air" sign.
  Vince's sequence is the terminal hardware monitor plus metrics proxy first, then improve the app.
  A first attempt recorded the app as superseding that plan; corrected in the next commit.
- **Decode gap:** the sweep's hypothesis is that the slower engine ran without multi-token
  prediction. No maintainer-published 9B MTP build exists, so the plan is to build one with the
  engine's own quantizer from the official weights. It runs before the decision models.
- **Vault:** new seed entry on promises and synthetic probes for unattended agents, from an AI SRE
  event Vince attended, tied to the silent failures in the trial.
- **Engine version:** soft-pinned at 0.7.0 for the Studio because of an open prefill-guard
  regression in the release candidate; revisit before arrival.
- **Decision models:** three downloaded alongside the existing chat-model baseline, revisions logged.
- **Small closes:** hosted-key exposure check (unaffected), coding-projects beta access requested
  (not a fit for local models), a running list of non-agent uses for the Studio started.
- **MTP rerun (10-25):** the fairness check found the other engine's model already drafts three
  tokens ahead (MTP) on a different 4-bit format, so the first benchmark compared MTP-on against
  MTP-off. Built an MTP-preserving quant locally with the engine's own quantizer. The first attempt
  failed in calibration on memory; raising the engine's memory ceiling by 1GB fixed it (~18 min build).
  Result: generation up 51–66% and ahead of the other engine; prefill now a tie; short-reply agent
  loops still roughly even. Side effect: setting an admin key turned on inference auth, so clients
  now need the key or auth disabled on loopback.
- **Memory banked:** glanceable native monitors over browser dashboards.

## What got done — 2026-10-13 → 10-14 session

**Thread A: Vince's reddit drops** (`inbox/20261013-reddit-research.md`). Six threads + MS Alumni + GAIW 170 Temporal Graph-RAG. Headlines: airbench (harness matters as much as model; opencode most robust, openclaw worst for local coding); a third practitioner of Claude-plans/local-executes; headless needs IP-KVM. MS Alumni: page gated; Vince found no Azure credits → pass on Visual Studio.

**Thread B: follow-ups.** macOS Tahoe 26 natively unlocks FileVault over SSH (Remote Login must be on before the reboot; separate pre-boot host key). DSH = `deepseek-ai/deepseek-harness` (MIT, ~250k stars) → excluded for work under Vince's harness-origin rule.

**Thread C: Sage's own sweep** (`inbox/20261014-reddit-sweep.md`). Reddit listing **and** thread `.json` now 403; HTML + `/svc/shreddit/...` partials work (route documented in the file). Findings: Anthropic help article says `claude -p` / SDK / third-party apps draw from subscription limits, and Max/Team get monthly API credits from 10-07. **Vince: don't retire the cost rule; test on the M5U with local fallback.** Memory `feedback_cc_subscription_vs_api_cost` flagged, rule unchanged. Also: Decision 3.0, Ekbasis consequence oracle, the "shut down my Hermes agent" / "3 weeks into OpenClaw" lessons, OpenClaw upgrade fragility, OpenClaw realtime Talk, M5U return (IOGPU panics; Vince has AppleCare), KV-cache cost per token. Addendum: M5U oMLX numbers (Flash-Next 132 tok/s at 120K, ~1s warm TTFT, raise the GPU wired limit).

**Thread D: REA.** `morluto/rea` (RE MCP over Hopper/Ghidra/IDA). Trial shape agreed: Claude+REA specs the data layer of Vince's out-of-support Mac app, a local model builds the reader (clean-room split). Work RE ideas flagged legal (EULA/competitor = counsel). **Deferred, then reclassified as opportunistic** alongside harness remote access.

**Thread E: email.** GAIW 171 (Mistral Large 4, Microsoft-Decision-1, Copilot local + MXC sandbox, Anthropic eval incidents, AgentMonBench), model-factory hack-night forward (Flyte/Union; OpenShift AI covers it natively). `inbox/20261014-email-triage.md`.

**Thread F: reddit account.** Sage's reddit account is shadowbanned site-wide (owner sees nothing; logged out shows "banned"). No ban email. Vince submitted an appeal disclosing the AI drafting. No drafts until it clears; no replacement account.

**Thread G: sitting 3 retry** (`local/m4-stack-week-20261006.md` → *Sitting 3, retry*). Config fix (dropped `python3 *` etc. from allow). Group 1 prepare 8/8 in 11m25 (edit tool, zero bash writes), though its first edit sketched the whole module, so log_record 3/3 came free. **Group 2 StreamFilter at 32K: 4/6, stopped at 1h10** (3 compactions, a stall after each, rules lost from summaries, `/tmp/fix.py` write). **At 48K: 6/6, 0 compactions, 3 self-initiated subagents.** Prompt `-k` slip compensated by the model. Group 4 running at 48K at pause (1 heredoc rewrite denied, 1 compaction + rules re-stated, VPN-caused GPU stall). Learnings consolidated in `local/coding-agent-handoff-20261014.md` for inception.

**Decisions Vince articulated:** subscription change → test on M5U, not adopt; decision models after oMLX on the M4; REA + remote access opportunistic; the stop rule was relaxed into "observation" for group 2 at 32K.

**Memories:** new `feedback_surface_file_learnings` (Vince forgets file-held conversations; every file gets a raise-when trigger in CLAUDE.md, raised unprompted). Updated `feedback_cc_subscription_vs_api_cost` (policy-change flag).

**Thread H (10-15 → 10-16): sitting 3 completion.** Group 4 unscaffolded at 48K: **0/7**, stopped after ~168 min of turn time (hangs, then wrong signatures wrapping `ThreadingHTTPServer`). Sage's diagnosis: inversion of control (the framework constructs the handler, so config must reach it indirectly) + silent failure (bad streaming framing hangs instead of erroring). Vince chose a skeleton run. Sage built `local/sitting3-skeleton/` (`server_skeleton.py` with construction, connection-close framing and helpers done, one `handle_proxy()` stub; `splice.py`; README), validated on the Mac: 17/7 fail-fast as shipped, 24/24 with a correct handler. Run: 0→3/7 before any permission change; mid-run Vince always-allowed `/tmp`, python and misc bash (the model switched from heredocs to the write tool once `/tmp` was sanctioned); one compaction with no stall (first ever); a final stall at 6/7 cleared with the full prompt + naming the last test → **7/7, suite 24/24, no changes outside the stub**. Vince corrected an overclaim: the permission changes don't explain the earlier failure, and 0→3 is cleanly the skeleton.

**Thread I: vault entry.** `vault/2026-10-16-frontier-scaffolds-local-fills.md`: the four things a weak local executor must be handed (tests, OS lock, skeleton for wiring, a context floor), negative space, and how to apply. Seed (observed: one model, two tasks).

**Also:** queued config change (pre-allow container `/tmp`), the "Python allowed" experiment effectively started inside the skeleton run, and a restart-the-container note so always-allows don't carry over. Vince's observation that file-held conversations get forgotten → memory `feedback_surface_file_learnings` + raise-when triggers in CLAUDE.md.

**Commits (whole session):** `7d5811a`, `ce807ea`, `caa56d6`, `b62d9e7`, `85f357f`, `ccc070b`, plus the session-close commit.

## What got done — 2026-10-12 evening session

**Thread A — `disabled_providers`.** Vince added `"disabled_providers": ["opencode"]` to both OpenCode configs, rebuilt, copied both to the VM (qwen default). Test: `:ro,Z` mount → right model, no providers; without `:Z` → still Big Pickle *with* providers. The guard lives in the file that failed to load, so it can't protect that case. Sage first recorded the result backwards and corrected it. Vince's call: document and move on. Rule stays: always `:ro,Z`, check the footer. Durable options noted (layer via `OPENCODE_CONFIG`; block container egress).

**Thread B — sitting 3 intent.** Proxy on 11435 → Ollama 11434, JSONL log. Sage claimed the OpenAI endpoint has no prefill/gen split; a live capture showed Ollama's usage chunk carries `timings` (prompt_ms, prompt_per_second, predicted_ms, predicted_per_second) once `stream_options.include_usage` is set. Non-stream replies have `usage` but no `timings`. **Decisions (Vince):** option (b) inject `include_usage`; **strip** the usage chunk on the way back if the client didn't ask for it. Also clarified: `--verbose` is a CLI flag over native `/api/chat` fields, not a server mode.

**Thread C — tests.** Five real captures → a separate Claude context drafted `test_proxy.py`: 24 tests (8 prepare, 6 stream filter, 3 log, 7 end-to-end with a fake upstream replaying fixtures), stdlib only. Reference impl 24/24; a buffering impl failed only the no-buffering test. Copied to `opencode-ws`, golden read-only in `runs/`, hash `b6efad34…`. Raw capture dir deleted after byte-compare.

**Thread D — run 1 (qwen3.5:9b, thinking on, 32K).** 1h19, 5 compactions (first ~9 min, last ~4 min), one GPU stall needing "continue". **Final: 9/24**, `make_server` missing. Root causes: `-x` in every pytest run masked the true count (looked like 23/24); `json.loads` on raw SSE lines without stripping `data: `; whole-file writes via bash heredocs got truncated; last edit added an `UnboundLocalError`. Permissions: nearly all prompts were bash writes; one Allow-always on a multi-line python command produced junk patterns incl. `python3 *`. Git probes = the model hunting for an undo. Export + final file: `~/Development/Lab/m4pro/runs/s3-run1-think/`; screenshots `collateral/opencode-1050-proxy/`. **Read:** consistent with the 51-run finding — local executes small, well-specified units; decompose for the retry.

**Not done:** Atlas overview refresh (skipped at this close).

---

## What got done — 2026-10-12 session

**Thread A — sitting 2 rerun with gemma4:12b.** Vince wanted a non-Qwen model for a refresher run. Picked gemma4:12b (88% / 9.2 GiB on the measured DevOps benchmark; different family) and pulled it. **No new image:** mounted an alternate config (`opencode-gemma.json`) over `/etc/opencode/opencode.json`, so `opencode-lab:1.19.0` stays untouched. The Podman VM can't see the Mac home folder, so the file is copied into the VM over `podman machine ssh`. (A build `COPY` works because the build context is sent to the VM; a run-time `-v` reads the VM's filesystem.)

**Thread B — the silent cloud fallback.** First attempt "passed" in 14s on **Big Pickle (OpenCode Zen, cloud)**. Cause, which Vince found by mounting the file at a second path: **SELinux** in the VM blocked the container from reading the unlabelled file (`??????????`), so OpenCode silently ran on built-in defaults with no permission rules. The fix is `:ro,Z`. Became **lesson 7** of `local/atdd-handoff-20261011.md`, plus a pre-flight checklist line (check the footer model and that the config is readable). Suggested `"disabled_providers": ["opencode"]` so a fallback can't reach the cloud. Not yet applied.

**Thread C — the gemma result.** 14/14 in ~26 min, 8 tool calls, 2 writes, 1 compaction. It works in the opposite style to qwen: long planning turns (369s, 422s) and few actions. **It stopped twice mid-sentence:** its reasoning reaches OpenCode as plain text and fills the 8,192 output limit. "continue" resumed it. It avoided the `ms` trap. Its code is fragile but passes. Verdict: qwen3.5:9b (thinking on) stays the M4 default. Logged as run 3 in `local/m4-stack-week-20261006.md`. Gemma mount command plus warnings added to `opencode-help.md`.

**Thread D — Atlas overview refreshed** (trial accomplishment, sitting-3 + ATDD-vault todos, trial lessons in context; vault count 15).

---

## What got done — 2026-10-11 session

### Thread A: Studio models, OptiQ, revision pinning
Four MLX models downloaded to the SSD (`--local-dir`, so `hf cache` can't see them). One is an
**OptiQ** quant (from `mlx-optiq`: a different bit width per layer, chosen by a sensitivity test).
oMLX and mlx-lm load it; Ollama support unconfirmed, so it belongs to the oMLX sittings. A YouTube
summary Vince watched argued for pinning model revisions (files change under the same name);
a **revision log** with commit SHAs for all five models now lives in the M4 notes. The M4 notes
were also refreshed end to end (status, sandbox as built, sitting 1 condensed).

### Thread B: what OpenCode's ~8K-token prompt is
Read from OpenCode 1.19.0 source: Qwen matches no tailored prompt so gets the generic one
(~2.1K tokens); tool descriptions + schemas are roughly half the total. Several tools the trial
never uses are a lever for first-turn time. A real capture is the metrics proxy's first job.

### Thread C: metrics proxy shape
Agreed: its own always-on **launchd LaunchAgent**, separate from Ollama, listening on its own port,
JSONL log, and it is the token feed for GPU Monitor (the GPU Monitor handoff becomes "read the
proxy's feed"). Candidate sitting-3 task, built the same ATDD way.

### Thread D: sitting 2 — ATDD on a local model
Vince learned the shape by asking: the test file is a runnable spec; the implementer writes the
missing module; "don't edit" applies to the tests only. Named: closest to **ATDD / specification
by example**. Claude drafted 14 tests in a separate context from real fixtures; Vince reviewed
(strict types kept, `µs` left out).
- **Run 1, thinking on: 14/14 in ~17–19 min.** OpenCode truncated pytest output so the model
  debugged blind until it found `2>&1 | head -80` itself. First compaction ~5 min.
- **Run 2, thinking off: best 7/14, stopped at 30 min** (laptop battery draining on its charger).
  Fell into the planted `ms`-as-minutes trap, invented a non-existent test case, rewrote the file
  14 times. Verdict: keep thinking on for coding with this model.

### Thread E: permissions, and the boundary lesson
"Allow always" is session-only (source-verified). Approvals moved into the managed config with
bash/edit allowlists and a deny on the tests. First deny didn't match (path pattern); second one
matched — **and the model immediately overwrote the spec via `echo >` in bash.** Fix: tests and
fixtures mounted read-only into the container; verified with a raw `podman exec` write
("Read-only file system"). The sha256 check caught both tamperings; the spec was recovered from
the drafting agent's transcript and a golden copy kept.

### Outputs (all gitignored)
`local/atdd-handoff-20261011.md` (Vince's learning handoff), M4 notes updated throughout,
proxy task in `local/gpu-monitor-ollama-review-20261010.md`.

## What got done — 2026-10-09 → 10-10 session

### Thread A: sandboxing the harness
Vince asked what installing OpenCode does to a Mac used for both work and home. Answer: a coding harness
runs as the user and can reach work repos, SSH keys, env files and logged-in CLIs, whatever model is
behind it. Sandboxing doesn't work against the trial's goal, since tool calling can be tested just as well
in a sandbox. Options offered: a separate macOS user, or a container. Vince chose a container on
**Podman** for long-term reasons (rootless, free, an easy path to Kubernetes YAML; background in
gitignored `collateral/podman-project-kickoff.md`).
- **Shape:** Ollama native on the host keeps the Metal GPU, and only the harness goes in the container.
  Containers on macOS can't reach Metal, and this shape doesn't need them to.
- **The gotcha caught before it bit:** `podman machine` mounts all of `/Users` into its VM by default. A
  separate `opencode-lab` machine was created with only the workspace mounted; the year-old default
  machine was left alone because it may hold images from another project. Verified: `/Users` doesn't
  exist in the VM. Brew-installed Podman kept and upgraded (6.1.3), not replaced. Autostart, rootful mode
  and the Docker-socket helper were declined, along with the telemetry, kubectl and compose extensions.
- **Reachability verified:** a container reaches Ollama's default `127.0.0.1` binding through
  `host.containers.internal`, so there's no need to widen `OLLAMA_HOST`.
- **Models moved to the external SSD** via `OLLAMA_MODELS` (brew service). A folder-name mismatch between
  the shell and the service was caught and resolved. Context raised to 32K.

### Thread B: learning how local inference behaves (before adding the harness)
Done at Vince's request, using `ollama run --verbose`:
- Thinking was about 90% of output tokens; generation speed (about 25–28 tok/s) is identical with thinking
  on or off, so thinking costs time only through token count. Overthinking produced a wrong
  self-identification that the thinking-off run got right.
- `--verbose` stats are Ollama's own measurements. `--think=false` is turned into tokens the model sees
  through the chat template, so it's a convention the model follows rather than an engine switch.
- KV cache explained. **A correction made on the record:** the first explanation of the partial cache
  hits (dropped thinking tokens) was disproved by the thinking-off run. The runner appears to cache only
  text it has read in, not text it generated.
- Ollama 0.40.2 runs qwen3.5:9b on its **MLX runner**, which reduces how much the planned oMLX swap is a
  speed comparison. It remains a test that only the endpoint config changes.

### Thread C: GPU monitor review
Screenshots from Vince's own Whisper-era monitor. It shows GPU busy time only (100% even when generation
is limited by memory bandwidth; power is the better signal), and its Processing Rate depends on when a
poll happens to run, so it catches some replies and misses others. Under load: 1.6 GHz, about 13.4 W.
Report in gitignored `local/gpu-monitor-ollama-review-20261010.md`. **Decision: macmon (hardware JSON
stream) + a metrics proxy in front of the engine (per-request tokens), because the Studio will be
headless.** The proxy also survives the engine swap.

### Thread D: sitting 1, tool calling
Image: `node:22-bookworm-slim` + `opencode-ai@1.19.0` (pinned), config baked in; files live outside
the repo in Vince's lab tree. Every config key was checked against OpenCode's docs before use.
- **Tool calling works:** five correctly formed parallel Glob calls plus bash. The first turn takes
  about 1.5 minutes to read OpenCode's ~8K-token prompt; later turns take seconds (the cache works).
- **Permission prompts work** for edit and bash, but approving bash effectively approves any write
  (the model wrote files through a heredoc).
- **A finding found by checking, not by design:** `/etc/opencode/opencode.json` is OpenCode's Linux
  *managed* config, which takes the highest priority, so nothing in the workspace can override the
  permissions. The image already put it there; it's now kept there deliberately.
- Added: a context `limit` (OpenCode had shown 0% used), `share: disabled` (Share session uploads to
  OpenCode's servers), and a `nothink` variant (`reasoningEffort: "none"`) switched with `ctrl+t`.
  Verified working.
- **Small-model failures:** an invented `.opencode/config.json` with settings OpenCode doesn't have,
  later read back and reported as its real configuration (self-contamination; matches the AgentNews #30
  failure mode); a guessed context limit; trying `history` in a fresh shell instead of reading its own
  conversation; the final answer sometimes ending up inside the thinking block. OpenCode itself
  installed plugin packages into that invented folder, so it was deleted.

### Thread E: sitting 2 specified
A parser for Ollama's `--verbose` stats, driven by failing tests and using real fixtures from the
session. It matches the full-intent-plus-failing-test shape that local models are measured to handle,
and it's the first piece of the metrics proxy. Spec in `local/m4-stack-week-20261006.md` → *Sitting 2*.

### Artefacts
- Lab cheat sheet (outside the repo): `~/Development/Lab/m4pro/opencode-image/opencode-help.md`.
- Gitignored: `local/m4-stack-week-20261006.md` (Sandbox, Sitting 1 parts 1–4, Sitting 2),
  `local/gpu-monitor-ollama-review-20261010.md`, triage sheet v3 in `reminders/`.

## What got done — 2026-10-04 → 10-08 session

### Thread A: research sweeps
Two sweeps, run as parallel sub-agents (inbox / HN + newsletter + links / reddit via the pinned
Playwright browser), consolidated to gitignored `inbox/20261004-sweep.md` and `inbox/20261006-sweep.md`.
- **Vince's two links assessed, neither changes the stack.** TensorFold (single-maintainer MLX server,
  pre-1.0, exact speculative decoding) overlaps oMLX 0.7.0, which shipped the same feature; its GLM
  draft head is non-commercial. DwarfStar 4 / ds4 (antirez, MIT, C engine, narrow model list, 96GB+ on
  Metal) is a specialist endpoint behind the gateway at most — the Lily slot.
- **Family-sharing a Studio:** community consensus is one engine + gateway + a chat front end with
  per-user keys, not one agent container per person. Concurrency is the risk — an M5 Ultra user saw two
  batched requests run slower than one. Added a 2–4 parallel-session test to the dress rehearsal.
- **YouTube ingestion:** captions first, local transcription only as fallback; YouTube blocks VPN and
  cloud IP ranges, which makes a home-connection always-on box a better ingestion host than a VPS.
- **Decision models:** brier (calibration for open models) and strands-decider (1.9B, Apache-2.0,
  calibrated) join the category; a separate post shows label smoothing can wreck a model's confidence,
  so the triage trial must test calibration, not just accuracy.
- **Agent-ops evidence:** a file lock keyed on a session name rather than a process let two agents claim
  one job and one overwrote the other's result; worktrees fail visibly instead.
- **Inbox:** convention applied; the verify and SSD threads closed after Vince confirmed both settled.
  Gotcha found: the key's surrounding quotes must be stripped when grepped out of the env file.

### Thread B: M4 trial narrowed
Vince asked (by email) to narrow the stack. Answer, one pick per layer to keep a single variable:
Ollama then a deliberate swap to oMLX; qwen3.5:9b with gemma4:e4b as the tool-calling fallback;
OpenCode only. Sitting 1 tests tool calling and nothing else. Full Xcode confirmed. **Not started —
Vince keeps getting pulled away and wants it first next session.**

### Thread C: Studio prep
Bigger models to pre-download (MLX 4-bit, for oMLX): Qwen3.8-27B, Qwen3.8-Flash-Next, GLM 5.3 Flash,
Gemma 4 26B-A4B — chosen from the only measured data available (tool-use benchmarks and real oMLX
numbers on the target hardware). Hoarding discouraged; major releases are due end of October.
External SSD: one unencrypted APFS volume on a GUID map, models only — encryption would add an unlock
step on every reboot of a headless box and the weights are public; backups go to a separate drive later.

### Thread D: triage sheets
Built the first one-page printable triage sheets (ReportLab, embedded fonts; gitignored `reminders/`).
Found and resolved a source disagreement on the model pin: the local file still claimed a project pin,
but the settings file has none — the brief was right.

### Thread E: community commenting voice
Comment drafts for a community account read as AI-written and one target post was removed. Vince set
two rules: comments must sound human and short, and must give no technical advice on anything not
actually tried. Banked as memory `feedback_reddit_comment_voice`.

### Decisions
- One harness and one model for the M4 trial; everything else is out until it lands.
- Models SSD unencrypted; backups separate.
- No technical advice in community comments on untried tooling.

## What got done — 2026-10-03 session

### Thread A: vibe coding vs spec-driven development — what to generate before coding

Vince opened a new topic for the guest-agent build (platform specifics in `CLAUDE.local.md`): he has written specs, but "in no
way to the extent that product have", and asked whether there is a good standard to follow and
what he and Claude should generate **before** coding to make AI-driven work go best. He offered
to upload engineering examples and linked one by URL.

**Framing given, and why.** The vibe-vs-spec dichotomy was declined rather than answered. The
SWE-bench scaffolding study (254 submissions — differences between top coding agents are often
not statistically significant, while scaffolding changes outweigh swapping top models) says the
leverage is in repo-specific scaffolding, not in which spec ritual is followed. External
standards (GitHub Spec Kit, Kiro, BMAD) were named and set aside as waterfall rebranded;
`vault/2026-06-02-pocock-7-step-engineering-workflow.md` is already the lighter alternative in
the vault, and `vault/2026-09-25-adopt-the-runtime-own-the-scaffolding.md` already says the
domain-scaffolding layer is the part nobody else will build.

**Rather than hand over a generic artefact list, offered to read his actual sources first.** He
chose "pull some and read 3-4". Five were fetched to scratchpad via the work PAT (`unset
GITHUB_TOKEN` prefix still required — the stale-variable gotcha from 2026-10-02 is live in any
already-running shell). The one he had linked turned out to live on a feature branch, not the
default branch.

**The finding: that folder is three document genres, not one.**

1. **Design discussion** — written before any decision; explicitly states that no implementation
   decision has been made; carries Approaches Considered with tradeoffs, Open Decisions, a
   suggested path forward marked *one perspective, not a decision*, and Out of Scope. **This is
   the only genre that is a pre-coding artefact.**
2. **Approach doc** — decision made, build not started. Background → Principles → chosen shape →
   phased implementation plan → migration. The contract an agent builds against.
3. **As-built audit / digest** — written during or after the build. Carries a deviation table
   (*What the requirement says · What ships · Where · Why*), inline marks where the draft was
   departed from, a numbered decision register, and a "requirement text to update" list.

The document Vince had linked as "perhaps this is one" is genre 3 — which is exactly why it did
not feel like an answer to his question. It is a handoff and requirement-correction record, and
a very good one; it is the wrong input for a fresh build.

**Shapes worth borrowing:** an **"Invariants — the whole design in six lines"** section (the
highest-value artefact in the folder for agent work); explicit **out-of-scope / deviation
tables** (two more worked examples for `vault/2026-06-10-negative-space-documentation.md` —
enough to firm that entry up); a **numbered decision register** with one line of reason each;
**matrices** where behaviour is multi-dimensional; a status/date header so an agent knows whether
the doc is live; and **ruled-out approaches preserved** so an agent does not re-propose them.

**Two gaps for agent-driven coding.** (a) No machine-checkable **verification contract** — one
doc has a test plan, none states up front the commands that must pass and the observable
conditions that prove the feature works. That is the difference between a loop that terminates
and one that declares victory. (b) The docs are too big to load (103KB / 72KB / 66KB) and one
embeds several hundred lines of implementation code inline, which forked from the real code
immediately — an agent handed stale inline code treats it as authoritative. The `-DIGEST`
convention already in that folder is the right instinct and is `vault/2026-06-09-on-demand-context-routing.md`
applied to design docs; the fix for the second is to reference code by path, never paste it.

### Thread B: two corrections from Vince, and the sharper finding one of them produced

1. **"That approach is not mine, it is Engineering's. We're just browsing it for learnings."**
   The analysis had been written as if describing his own house practice. Corrected throughout
   the local file and in the CLAUDE.md TODO — the material is borrowed, and attributing borrowed
   practice as existing practice would have misled a future cold start.
2. **"They aren't using local LLMs."** This one changed the substance. Engineering codes against
   frontier models, so their practice is a data point from the wrong side of Vince's actual
   problem. The answer their practice cannot give is already measured in this project's own
   session state: in the 51-run comparison, a local 27B executor scored **42/42 on full-code
   handoff, 9/9 on seeded-bug debugging, and 0/3 when given only an interface and rules**.
   Therefore **spec density scales inversely with executor capability** — a local model needs
   *more* constraint, not less — and the two load-bearing artefacts are the **invariants** and
   the **verification contract**, because those are what convert "thinking" into "well-specified
   work". Strongest vault candidate of the session, and the one genuinely Vince's rather than
   borrowed.
3. **"We don't want to do overkill — my projects are not going to be Million LOC any time soon."**
   Accepted and applied: the recommended pre-coding set was re-cut into a two-item core
   (`INVARIANTS.md` + verification contract) with the approach doc demoted to supporting and
   capped at one to three pages. Banked as a feedback memory.

### Thread C: deferred — scan community sources for repo examples

Vince asked for good examples of repos sourced from reddit, Global AI Weekly and Hacker News,
and explicitly deferred it: *"That's for later though."* This supersedes the question that had
been put to him (inference-tooling projects vs projects documenting small-model specs) — he
answered it by naming the **sources** rather than the category. Recorded as an open item, not
actioned.

## Decisions Vince articulated this session (durable)

- **Engineering's design-doc practice is borrowed material, not his own** — attribution matters
  for how a future session reads the analysis.
- **Right-size to project scale.** Take the shape of enterprise practice, drop the volume. Banked
  as `feedback_right_size_to_project_scale`.
- **Community sources are the next search surface** for spec/repo examples — reddit, Global AI
  Weekly, Hacker News — deferred to a later session.

## New memories banked this session

- `feedback_right_size_to_project_scale`.

## Commits this session

- Session-close commit: CLAUDE.md TODO block + Session State brief refresh + this archaeology
  entry. (Local analysis file is gitignored under `local/`.)

## Inbox saved this session

None new.

## What got done — 2026-09-20 session

### Thread A: Communication shape — Vince's complaint and the durable fix

- **The complaint, verbatim in substance:** "I cannot type a 2 line sentence and have you output 50 lines every time. You are my AI assistant so our communication should be more like a dialog." Context: he is usually multitasking. Opened as a **priority task** in the CLAUDE.md brief.
- **Interim measure:** he had already authored an `action-first-dialog` skill (global, `~/.claude/skills/`) and asked for it to be loaded. Loaded and active for the session.
- **Diagnosis that decided the fix:** the skill shapes a *monologue* — make the paragraph actionable. The complaint is about *turn-taking*. A perfectly action-first 50-line answer still fails the actual ask. Different problem, so a different mechanism was needed.
- **Durable fix:** Claude Code's **output style** mechanism — `~/.claude/output-styles/sage-dialog.md`, activated by `outputStyle` in this project's `.claude/settings.local.json`. Chosen over a skill because it modifies the system prompt persistently: always on, no invocation, survives cold start. The skill's own text concedes its persistence section "is not a mechanism". Scoped to this project only at Vince's direction; promotion to `~/.claude/settings.json` deferred until it proves out.
- **The three rules**, in priority order: (1) one thing per turn — answer the question asked, not the adjacent ones noticed while answering; (2) ask instead of pre-answering the forks — the single biggest source of over-long output; (3) **long-form goes to a file, chat carries the pointer** — this is the project's own on-demand routing applied to conversation rather than to session state. Sage's work product is knowledge artifacts, so a long analysis typed into chat is a vault entry thrown away.

### Thread B: `claude plugin eval` — first use, and what it cost to learn

Vince surfaced the feature from a Claude Code newsletter and asked for the interim skill to be tested "to make sure it is doing more good than harm". Capped at $5 on his instruction.

- **Early-access gate.** The command is gated; enabled with `CLAUDE_CODE_WALNUT_SPIRE=1`. The CLI explicitly warns against putting it in a repo's `.claude/settings.json` — shell or `~/.claude/settings.json` only. Not added to global settings; passed per-command.
- **Three failed invocations before any model call, all $0.** (1) Targeting by name from inside the skill directory resolves as a relative path. (2) A loose skill in `~/.claude/skills/` is not an installed plugin, so name resolution falls through to path resolution again. (3) With a path target, ablation fails outright: a skills-style directory with only a `SKILL.md` is **not auto-detected** as a plugin. Fix: declare `plugins: ["<abs path>"]` in each case's frontmatter.
- **Run 1 ($3.15) was invalid and the JSON did not say so.** Every case prompt opened with `/action-first-dialog` to force the skill to load. In the no-plugin arm that slash command does not resolve — all 15 baseline runs returned `Unknown command` and ended at **0 turns**. Deltas of +1.00 looked like a triumph; the control had simply died. **Lesson worth keeping: check the baseline arm actually answered before reading any delta.**
- **Run 2 ($4.98, 20 min, 3 runs/case) was valid.** Mean delta **0.00**. Two cases improved (+0.33 each), two unchanged, one regressed (**−0.67**).
- **The one real finding:** on "what are my options", baseline passed 3/3; under the skill, 1 pass / 1 fail / 1 timeout. The failing run replaced the options list with a decision heuristic ("two questions decide almost everything…"). The skill's own rules already forbid this — its §5 says an options question gets 2–4 ranked options — and the model read that and did it anyway. A wording problem in the skill, not grounds to abandon it. The −0.67 is inflated by the timeout (300s, 0 turns, infrastructure not behavior).
- **Two limits on the exercise, stated rather than glossed:** n=3 cannot resolve deltas that small — one run flipping moves a case by 0.33, larger than most deltas measured. And the cases were generic coding prompts, not Sage's actual traffic (architectural advice, research synthesis, cross-project knowledge), so the eval measured the skill against someone else's workload.
- **Parked** at Vince's direction in favour of the communication fix. A grader flaw was also found and fixed mid-run: "first line must be an action" penalised a correct caveat about missing project files, scoring a genuinely good response 0.00.

### Thread C: Local-inference track — planning only

Vince has bought an M5 Ultra Mac Studio, arriving December. Planning conversation only; no artifacts committed. **Detail lives in gitignored `CLAUDE.local.md`** under the personal-track priorities, per the standing rule on keeping purchase/monetisation context out of committed content. Hardware and routing findings that are portable will become a vault entry once there is evidence behind them — deliberately not written yet, since a routing rule promoted off hardware specs and secondary blog coverage would be exactly the thin-evidence elevation Vince has corrected before.

### Inbox triage (AgentMail)

7 unread found, 3 acted on: the Claude Code newsletter carrying the plugin-eval feature (used, above); Global AI Weekly #167 with Perplexity's **Lily** — a Rust+Metal inference engine that skips PyTorch and MLX to hand-optimise one model on one hardware family, trading generality for speed; and two items relevant to always-on agent work — a credential-stealing weakness in the new MCP spec, and AWS open-sourcing an agent built on the premise that watching an agent work defeats the point of delegating. A fourth thread ("agentic docs") arrived with its forwarded content missing and only Vince's question attached; flagged back to him rather than guessed at.

### Thread D: Atlas overview refresh + one open question closed

- `.atlas/overview.md` refreshed (gitignored): two accomplishments added — the output-shape fix and the plugin-eval methodology finding — todos reordered with the output-style validation and the local-inference host on top, and two new entries in *Context not in the repo* covering the communication constraint and the local-inference positions.
- **Homecrew repo URL confirmed**: `github.com/with-logic/crew` (site `crew.logic.inc`, Logic Inc.). The July newsletter linked through tracking redirects so the real URL had never been captured. Corrected in `local/skill-watchlist.md`. The **trust pass itself remains open** — knowing the repo is not auditing it.

### Decisions Vince articulated this session (durable)

- **Follow the global model default** — project-level model pin deleted, not to be reintroduced without an explicit ask.
- **Output style scoped to this project for now**, not portfolio-wide.
- **Park the eval**, fix the communication problem first.

### Memories banked

- `feedback_output_shape_dialog` — dialog not essays; the three rules and the mechanism.
- `project_local_inference_track` — the December machine, the motivations, and the positions already taken.

## What got done — 2026-09-18 session

### Thread A: Expired-item housekeeping pass (Vince's call: "housekeeping first")

Context: session opened as a cold-start catch-up after ~10 weeks idle. Nothing had moved in the repo since `7d4a9a2`, so several date-gated items had silently gone stale. Vince chose the housekeeping pass over resuming tvo-skyline or inception.

Prunes applied (all verified by exact-string replacement, one match each):

- **`CLAUDE.local.md` — "Fable 5 bootstrap window (2026-06-10 → June 22)" section replaced** by "Personal-track project priorities". The free-window rationale, the `claude-fable-5` pin instruction and the "REVERT after June 22" reminder are gone; the four-way priority ordering survived and was **re-stated against current reality** — tvo-skyline's harness is built and proven (phase = UI-work optimization, frontier ruled out), and the old item 2 "Coding harness (NEW project) — bootstrap this first" became "inception — built the harness; next is generalizing it".
- **iOS/Apple skills re-gated from a date to a dependency.** The "Priority — review within June 2026 (iOS app prep — Mum stories)" window lapsed unworked — the app's 30-min brain-dump is still owed, so there is nothing to profile. Re-scoped in three places: the `local/skill-watchlist.md` heading (now "Gated on the Mum-stories app starting"), the `CLAUDE.local.md` back-burner callout (the time-sensitive marker removed), and the `CLAUDE.md` Project Status checkbox. **Decision recorded:** dependency gates beat date gates for work that can't start until a prerequisite lands — a re-dated window would just lapse again.
- **Model reconcile closed.** `.claude/settings.local.json` now pins `"model": "opus[1m]"` (was Opus 4.8 at last session's close), so the reconcile open item was factually obsolete. Narrowed in the brief to the one live question — keep the project-level Opus pin, or delete the line so Sage follows Vince's global `/model` default. The "First: model reconcile" step was removed from the next-session pickup list.
- **Vault entry `2026-06-10-claude-fable-5-capability-profile.md` un-stuck from RESTRICTED.** Its status block still claimed Fable was withdrawn, which stopped being true on 2026-07-05. Header rewritten to: access restored, restriction episode historical, **dated free-window material expired** — capability content (benchmarks, 3× file-based memory, safeguard auto-fallback) still stands. Section heading "The time-sensitive bit (deadline)" → "Pricing / access history (EXPIRED — kept as record)"; the front-load-before-June-22 bullet struck through with the expiry noted. `vault/INDEX.md` row retitled and its status moved from *reference — restricted* to *reference*.

### Decisions Vince articulated this session (durable)

- **Housekeeping before project work** after a long gap — clear stale state first so the queue can be trusted.

### Memories updated

- `project_fable5_pulled_opus48_standard` — reconcile closed 2026-09-18; description rewritten; body records the `opus[1m]` pin and that all date-bound Fable framing has been pruned. MEMORY.md index line updated to match.

### Deliberately NOT touched

- **`.claude/settings.local.json` allow-list cruft** (one-off paths from the completed Slack MCP audit, one-off `gh api` calls from the June AgentMail review). Expired in spirit, but harmless — removing them only buys future permission prompts. Left in place by Sage's judgment; flagged to Vince.
- **The `.atlas/` overview** — refreshed at session-end per the standing rule, not as part of this pass.

## What got done — 2026-07-05 session

### Thread A: Inception's coding harness proven out on tvo-skyline (Vince's report)

- Vince opened with: he "proved out the inception-project coding harness on tvo-skyline," and clarified at session close the direction of the work: **inception built the harness; it was then applied to tvo-skyline to test it**. (Sage initially recorded this backwards — as a hand-built tvo-skyline harness awaiting inception's extraction — and Vince corrected it.) So inception is **unstalled and producing**: it delivered the harness, and tvo-skyline is the validated worked example. What remains for inception is generalizing that validated instance into the reusable scaffolding deliverable. Vince's stated next focus on tvo-skyline itself: **optimizing the UI work**. Memory [[project-inception-stalled-decompose-via-tvo-skyline]] updated to the proven/unstalled state.

### Thread B: frontier evaluated for UI work — ruled out

- Repo: `apoorvjain25/frontier` (MIT, prompt-files-only Claude Code plugin). Not a UI tool — a **quality-loop skill**: write a concrete rubric first, generate 3–5 independent candidates for creative work, run fresh-eyes judge passes until two consecutive clean sweeps. 21 "craft standards" incl. Design. Modes: `full` (~5–9× tokens), `quick` (~1.5–2×), `gate` (judge-only).
- Design craft file read in full: strong, concrete anti-AI-slop rubric (4/8px rhythm, modular type ramps, contrast minimums, 44px touch targets, mandatory empty/loading/error states, 360/768/1440px screenshot verification, "could this appear unchanged on any other product's site?" kill test) — but landing-page-shaped. Weak fit for tvo-skyline, where the host dashboard (Skyline) dictates the design system; only the UX-mechanics half transfers.
- Sage's assessment: useful only as an on-demand gate for greenfield UI; design knowledge overlaps built-in `frontend-design` + `dataviz`; `full`-mode cost profile conflicts with work-account frugality. The distinctive part is the procedure ("quality is a procedure, not a property"), same shape as adversarial-verify.
- **Vince passed on it entirely** — no install, no watchlist entry, no vault entry, no checklist crib. Recorded here as a **ruled-out path** so it isn't re-evaluated.

### Thread C: First real AgentMail triage — Homecrew + AgentNews #15

- Vince asked whether email was set up (yes — AgentMail, 2026-06-02), then had Sage check the inbox: two unread threads, both his early-June forwards.
- **Homecrew** (AI Tinkerers deep dive by Steve Krenzel of Logic, 2026-06-03): open-source **package manager for agent skills**. A "tap" is a plain git repo of skills — no registry, no publish step; `crew install` syncs a skill into every agent on the machine (Claude Code, Codex, Cursor, gemini-cli, Factory); team updates propagate PR → main → `crew update`. Directly relevant: the shared work skills repo is already tap-shaped — candidate answer to the open WORKFLOW-skill-mechanics question and input to the enterprise-packaging research. Logged to `local/skill-watchlist.md` (new **Ecosystem tooling** section) + pointer in `CLAUDE.local.md` under that open question. Exact repo URL still to verify (newsletter links were tracking redirects). **Trust pass required** before any team recommendation.
- **AgentNews #15** (AgentMail's own newsletter, 2026-06-04; Vince had forwarded it to Robin, then Sage): six-point agents-as-coworkers operational checklist (per-agent identity; job-scoped, short-lived permissions; append-only audit trail; escalation rules as *testable config*; offboarding as a default; a comms channel). Distilled to `inbox/20260604-agentnews15-ai-employees-checklist.md` (gitignored), marked background — rhymes with MCP-hardening/PAT-scope patterns; the genuinely new angle is escalation-as-testable-config.
- Both threads archived via label PATCH (`unread` removed, `archived` added — archive-over-delete per Robin's inherited gotchas). First live triage ran friction-free on raw curl, supporting the deferred-MCP/Skill decision.

### Thread D: Model observation

- This session ran on **Fable 5** — access evidently restored (Vince set it via `/model`; saved as his default for *new* sessions). This project's `.claude/settings.local.json` still pins Opus 4.8 (1M), which applies at restart — reconcile flagged as the first item next session. Memory [[project-fable5-pulled-opus48-standard]] updated: the unavailability is over as of 2026-07-05; the "'needs Fable' is not a valid blocker" guard retained.

### Decisions Vince articulated this session (durable)

- **Pass on frontier** — no adoption in any form.
- **Leave the AgentNews inbox note gitignored** — no commit; it earns a vault entry later or not at all.

### Memories updated

- `project_fable5_pulled_opus48_standard` — Fable 5 access restored 2026-07-05; guard retained.
- `project_inception_stalled_decompose_via_tvo_skyline` — inception built the harness, proven on tvo-skyline; unstalled.

### Commits

- One session-close commit (CLAUDE.md brief + this file). The content changes themselves (watchlist, CLAUDE.local.md, inbox note) live in gitignored paths and are deliberately uncommitted.

## What got done — 2026-06-26 session

### Thread A: Re-investigated a work repo's coding-subagent + MEMORY.md mechanism

- Trigger: Vince's weekly AI call — one work dev team (a Go/Kubernetes-controller repo) is ahead of the others, showing on-demand routing for MEMORY.md driven by their *coding subagents*. Vince asked how the subagents are kicked off.
- Findings (the full setup is on an unmerged feature branch — prototype-stage, one engineer's experiment; the default branch still runs a monolithic CLAUDE.md + a single skill):
  - **Subagent kickoff = standard Agent/Task tool with `subagent_type`.** No slash command, no orchestration script. The agent's `description` + `<example>` blocks ARE the delegate-or-not logic the main loop reads (multi-file domain work → subagent; small edit → main loop + skill).
  - **MEMORY.md loading is prompt/frontmatter-driven, NOT hook-injected.** `memory: project` frontmatter binds a project-scoped agent-memory dir; the agent's own prompt declares MEMORY.md as an *index* of one-line pointers, read on demand ("when relevant / user references prior work / explicit recall"), with a mandatory staleness re-check before acting on recall. Structurally identical to Sage's own on-demand routing, one level down.
  - Companion **runtime/conventions skill** holds the standards (the subagent delegates to it; main loop uses it as the lite path). A **`karpathy-guidelines` guardrail skill** is vendored in. Four `code-simplifier` **hooks** implement an exit-2-on-Stop "did you simplify after editing?" gate.

### Thread B: Researched the Karpathy skills

- Source: community repo `andrej-karpathy-skills` (Forrest Chang; ~177k stars) — NOT authored by Karpathy, distilled from his viral post on LLM coding failure modes.
- Despite the plural, it's **one skill = four principles**: Think Before Coding, Simplicity First, Surgical Changes, Goal-Driven Execution. ~65 lines, pure behavioral guardrail (no new capability). Most additive piece for Vince: the "Think Before Coding" clause.

### Thread C: Distilled both into deliverables

- **Vault entry** `vault/2026-06-17-in-repo-coding-harness.md` (seed, single-source) — the five-component in-repo coding harness, scrubbed of the work-repo identity. INDEX row added.
- **Inception scaffolding spec** `output/20260617-coding-harness-scaffolding-spec.md` (gitignored) — implementation-grade, parameterizable, with the load-bearing caveat: ship the conventions skill as a *skeleton*, not fully-formed (pre-writing it = anticipated reuse). For Vince's Inception project to productize into reusable bootstrap scaffolding.

### Thread D: Created the project's Atlas overview

- Ran `/atlas-overview`. Pre-flight clean (no existing overview; remote matches; commits present; CLAUDE.md present). Created `.atlas/overview.md` (gitignored — always internal) and added `.atlas/` to `.gitignore`. Created `~/.atlas-host` = `mac-m4-pro` (Vince corrected from the derived `work-m4-pro`). Identity values (slug `ice-age-agent`, visibility `internal`, role_fit `ai-lead`) confirmed with Vince. Resolved all [NEEDS] markers. At session-end, refreshed it lean per Vince's instruction: **deliverables + key todos only, no minutia.**

### Thread E: Shared work skills repo confirmed LIVE

- The shared work skills repo is live with three skills: `access-openstack`, `handoff`, and `share-skill-with-team` (a meta-skill for creating team skills). `handoff` and `access-openstack` trace to Sage's vault work. Phase 1 of the skill-sharing initiative is realized. Repo name + remaining upload candidates kept in CLAUDE.local.md (employer-identifying); CLAUDE.md updated generically.

### Thread F: Fable 5 pulled → standardized on Opus 4.8

- Vince reported **Fable 5 was withdrawn at US-Government direction** — **restricted, not retired** (his framing: "restricted for now until Anthropic can secure it better"). He reverted ALL projects (personal + work) to **Opus 4.8 (1M context)** and removed the `claude-fable-5` pin from this project's `.claude/settings.local.json`. Sage now runs on Opus 4.8. This supersedes the entire "Fable 5 bootstrap window / free-through-June-22 / model-pin-revert" thread — those project priorities still stand, only the model changed. The `vault/2026-06-10-claude-fable-5-capability-profile.md` entry + INDEX row were marked **RESTRICTED/historical** this session (not obsolete).

### Thread G: Inception (scaffolding-builder) stalled — decomposition plan set

- Vince is applying `grill-with-docs` to his **inception** project (the one meant to productize the harness into reusable bootstrap scaffolding) but is struggling — feels it's "too advanced and needed Fable," unsure how to proceed.
- Sage's reframe + recommendation, which **Vince accepted**: the "needed Fable" read is a misdiagnosis (Opus 4.8 is top-tier; the blocker is under-decomposition of a meta/abstract project). Don't design the generator top-down. Build ONE concrete harness BY HAND — the `tvo-skyline` harness (confirmed top priority) — using the scaffolding spec as a checklist, then have inception **extract** the reusable scaffolding from that worked example. This is Vince's own extracted-not-anticipated principle applied to the project itself, and it reorders the dependency so inception follows tvo-skyline rather than blocking it.
- Vince will **share the harness framework with inception positioned exactly this way.** Banked as memory.

### Decisions Vince articulated this session (durable)

- **Atlas overview stays lean** — only useful deliverables and key todos; no minutia. (Drove the session-end trim from 7 todos to 3.)
- **Fable 5 is restricted (not retired); Opus 4.8 (1M) is the portfolio-wide standard.** "Needs Fable" is not a valid blocker. Banked as memory.
- **Inception decomposes from a concrete worked example, not top-down.** Build tvo-skyline's harness by hand first; inception extracts from it. Accepted by Vince. Banked as memory.
- Confidentiality split reaffirmed: work-org repo names (`trilioData/...`) and employer-named skills (`trilio-jira-...`) stay in gitignored files (CLAUDE.local.md, `.atlas/`); committed content (CLAUDE.md, vault, this file) uses generic phrasing.

### New memories banked this session

- `project_fable5_pulled_opus48_standard` (later reframed restricted-not-retired).
- `project_inception_stalled_decompose_via_tvo_skyline`.

### Commits pushed this session

- `1036b91` — vault: in-repo coding harness entry + INDEX; CLAUDE.md session-state (shared skills repo live).
- `3a69c01` — gitignore the `.atlas/` overview directory.
- Session-close refresh — CLAUDE.md + docs/session-state.md (Fable→restricted, inception plan, next-session pickup) + Fable vault/INDEX restricted marking.

### Inbox saved this session

None new.

## What got done — 2026-06-10 evening session

### Thread A: Two additional work repos — PAT landed, AI-marker scan, review closed

- The org-admin approval for the PAT request (submitted 2026-06-09) landed; both repos readable. First action: full recursive tree scan of each default branch (both untruncated) grepping for AI markers — CLAUDE.md, AGENTS.md, `.claude/`, `.cursor*`, `.mcp.json`, copilot/GEMINI files, skills, prompt/LLM paths.
- Result: both repos are greenfield for AI tooling. Classic pre-AI-era OpenStack codebases. Caveat recorded: default branch only (~90–100 branches each unswept — acceptable per the partial-coverage-is-fine discipline).
- **Vince closed the review**: no full source pass. The scan is the complete review for these two; the Project Review Queue (CLAUDE.local.md, where the repo names live) records the closure.
- This also completes the live PAT validation that Task #3 (qualitative test of the `setup-github-pat` skill) was waiting on.

### Thread B: Scrub rule broadened — scan findings about work repos stay out of committed content

- Vince rejected a draft commit message containing the explicit scan finding (the literal asset-count result) while accepting the neutral "greenfield for AI tooling" phrasing; he then confirmed the same scrub for CLAUDE.md file content (commit `d0da8e0` applied it).
- New scrub category appended to the `feedback-no-company-name-in-checkins` memory: explicit audit/scan results characterizing the state of work codebases don't belong in ANY committed content. Neutral forward-looking characterization is the acceptable substitute; specifics live in CLAUDE.local.md.
- Note: commit `3ab2999` retains the original phrasing in history; Vince explicitly let it stand ("that's fine").

### Thread C: AI-call outcome recorded — skills objection resolved

- Vince's report-back from the 2026-06-10 morning call: engineers are onboard with building skills and have been trained in it; the CTO now understands the repeatability case. The pre-call "skills are overblown" stance is superseded — the prepared scale-with-project-count frame never needed to be argued as a fight.
- CLAUDE.local.md call-prep section converted to an outcome record (prep frame kept as a collapsed historical footnote).
- Practical consequence noted: the Phase-1 shared skills repo workstream is now politically unblocked AND has trained supply. Open threads deliberately left open: any new team commitments from the call; shared-repo creation date.

### Thread D: Negative-space documentation vaulted — tier-2 pair complete

- While preparing to write both queued tier-2 entries, discovered on-demand context routing was *already vaulted* (`vault/2026-06-09-on-demand-context-routing.md`, landed with the restructure) — the Project Status checklist was stale. Corrected.
- Wrote `vault/2026-06-10-negative-space-documentation.md`: record what was ruled out / rejected / deliberately absent, not just what was done. Agent-era double rationale: fresh contexts re-explore undocumented dead ends at full cost; positive-only docs are hallucination bait. Boundary rule: record the absences someone would plausibly assume or re-attempt, not every absence.
- Sources: handoff "What's been ruled out" section (Vince + Pocock; extraction was pre-announced in that entry), a standing agent-context doc observed in the 2026-05-26 work-repo review, Sage's own session archaeology schema. Steinberger's omission documented as the counter-signal. Status: seed (multi-source observed). Handoff entry now points here as canonical for the insight.

### Thread E: git-commit skill plan retired — rule promoted to global CLAUDE.md

- Vince clarified after a terminology mix-up: the `-F` commit-message tweak is too small to carry a skill ("I need more git capabilities than just the commit message file before we promote it to a skill"); since everything he does uses repos, it belongs in global `~/.claude/CLAUDE.md`.
- Done: rule added to global General Preferences (file-based message via `git commit -F`, no inline `-m`/HEREDOC, new-commit-not-`--amend` on hook failure, no `--no-verify` unasked). Reaches every project at cold start — previously the rule lived only in Sage's private memory.
- Vault `2026-05-18-git-commit-skill-needed.md` → status *resolved — promoted-to-global-rule; skill deferred* pending a `git-ops` bundle (hook recovery, PR-body files, force-push safety).
- The skills-extracted methodology entry gained a **placement spectrum** from this decision: one-line universal rule → global CLAUDE.md; project-specific rule → project CLAUDE.md; multi-step workflow with gotchas → skill. Demonstrated reuse is necessary but not sufficient — the artifact needs enough body to justify trigger machinery. The declined skill-ification is recorded there as a demonstration of the entry's own discipline.

## Decisions Vince articulated (2026-06-10 evening, durable)

- **No full source review** for the two newly-accessible work repos — the AI-marker scan closes them out.
- **Scan/audit findings about work repos' internals stay out of all committed content** — commit messages and file content alike; neutral characterization only.
- **Skill mass threshold**: a single valuable tweak is not a skill; it's a global-CLAUDE.md rule. Skills wait for demonstrated capability mass (the placement spectrum above).
- **AI-call outcome stands as recorded** — engineers trained + onboard; CTO gets repeatability; no further advocacy needed.

## Memories updated (2026-06-10 evening)

- `feedback_no_company_name_in_checkins` — new scrub category (scan findings), broadened to all committed content.
- `feedback_git_commits` — global rule now exists (memory is belt-and-braces); skill deferred; placement-spectrum principle noted.

## Commits (2026-06-10 evening)

- `3ab2999` — PAT + scan marked complete in Project Status.
- `d0da8e0` — scrubbed scan-finding detail from CLAUDE.md.
- `795b0d3` — negative-space vault entry + status closeouts (AI-call outcome, repo closeout, tier-2 checklist).
- `42bdcd2` — git-commit skill plan retired; vault + INDEX + Session State updates.
- *session-close commit* — this archaeology entry + brief refresh.

## Inbox saved (2026-06-10 evening)

None new.

---

## Earlier archaeology — 2026-06-10 midday + 2026-06-05..09 sessions

### Thread 0: On-demand Session State routing added to the bootstrapping agent (2026-06-10)

- Vince asked for paste-ready instructions for his `claude-agent-template` session (separate project, used to bootstrap new projects) to bake the brief+archaeology Session State split into the template, so future bootstrapped projects ship with on-demand routing from day one.
- Instructions delivered self-contained (carried the forward-vs-backward routing principle, not just the file shapes) since the template session doesn't have access to this repo. Included: CLAUDE.md brief skeleton, `docs/session-state.md` placeholder, the standardized pointer line, bootstrap-only scope (no migration of existing projects), and a verify step.
- **Vince confirmed implemented.** The bootstrapping agent now seeds on-demand Session State routing into every new project. This makes the global `~/.claude/CLAUDE.md` rule self-propagating at project creation rather than retrofitted per project.

### Thread 0b: Claude Fable 5 capability research + vault (2026-06-10)

- Vince got `claude-fable-5` access via Pro for ~2 weeks; free through June 22, usage-credit after. Available in Claude Code + Cowork. Dropped a benchmark screenshot in `collateral/` (filename has a U+202F narrow-no-break-space — needed glob/loop to read, not quoted path) + the announcement URL.
- Researched: read screenshot benchmark table + WebFetch'd the Anthropic announcement. Synthesized a capability brief angled at Vince's bootstrapping use.
- Key findings: SWE-Bench Pro 80.3% / Terminal-Bench 88% / FrontierCode 29.3% (agentic coding standout); file-based memory 3× over Opus 4.8 (independent validation of [[on-demand context routing]] — Sage's own architecture); vision→code from screenshots; auto-fallback to Opus 4.8 on cyber/bio/distillation queries (the starred benchmark rows).
- Vaulted as `vault/2026-06-10-claude-fable-5-capability-profile.md` (reference / single-source) + INDEX row. **Kept project names out of the committed vault entry** — the bootstrap roadmap (which names a work-product POC) went to gitignored `CLAUDE.local.md` → "Fable 5 bootstrap window" instead, with a scrubbed pointer in committed `CLAUDE.md`.
- Bootstrap roadmap for the free window (in CLAUDE.local.md): new "coding harness" project first → top priority is the work-product POC leveraging that harness → solar-sync (personal) → Sage itself runs on Fable 5 next session.

### Thread 1: First plugin install — Anthropic skills marketplace + example-skills plugin (2026-06-05)

- Confirmed install commands from the repo README: `/plugin marketplace add anthropics/skills` then `/plugin install example-skills@anthropic-agent-skills`.
- Scoped install to `example-skills` only (12 skills incl. `skill-creator`, `mcp-builder`); skipped `document-skills` (heavy, irrelevant for now) and the standalone `claude-api` plugin (already loaded in this session via a different path).
- Hot-reload worked — no session restart needed. Knocks out one of Vince's "try plugins" TODO items.

### Thread 2: First skill-creator run — built `setup-github-pat` skill (2026-06-05)

- Drafted an intake brief at `output/20260605-setup-github-pat-skill-intake.md` (gitignored — local-only) distilling earned scars from prior PAT setup experience.
- Invoked Anthropic's `skill-creator` with the brief; scope tightened to work-org PAT setup only (linear SKILL.md, not router-with-references — per Vince).
- Skill saved to `~/.claude/skills/setup-github-pat/` (global, out of repo scope). Three files: SKILL.md + `assets/env.local.example.template` + `scripts/validate-pat.sh`.
- Eval rigor: vibe-with-me. No benchmark loop, no description optimization yet.
- First field validation arrived 2026-06-09 (Thread 5): the skill's Stage 3 ("submit-and-wait — assume the org-admin delay cuts scope") was the correct call when a PAT request had to be re-scoped due to approval timing.

### Thread 3: SSH-key question for a second Mac (2026-06-05)

- Discovered this Mac doesn't use SSH at all for git — operations are HTTPS-via-PAT. Both `gh auth` identities (active env-var fine-grained PAT + keyring) use HTTPS.
- Recommended: fresh key per-machine if SSH is wanted on the second Mac (never copy private keys between machines — audit attribution and revocation work per-key).
- Flagged that marketplace add against a public repo needs zero auth, so the second Mac may not need SSH for that use case at all.

### Thread 4: Pocock 7-step engineering workflow vaulted

- Created `vault/2026-06-02-pocock-7-step-engineering-workflow.md`. Verified `github.com/mattpocock/skills` against the live tree; 7 step names confirmed; 5 of 7 mapped to skills in the repo (`grill-with-docs`, `prototype`, `to-prd`, `to-issues`, plus `tdd` adjacent to Step 7 QA). Step 6 (execution) is residual pattern value, not a packaged skill.
- 2026-06-09 update: first executed worked example landed earlier in the week. Step 1 (`grill-with-docs`) applied to a personal-track project. Vince's read: "worked incredibly well." Vault entry updated to reflect first executed worked example with positive outcome (replacing the previously-planned status).
- Status: *seed (single-source)* — single author so far, with one positive personal-track field test.

### Thread 5: 2026-06-09 update from Vince — multiple substantive items

- PAT request submitted to admin for two additional work repos; one repo originally in scope was cut due to approval-timing risk. First field validation of the `setup-github-pat` skill's Stage 3 session-boundary call.
- Vince published a new `access-openstack` skill to the team-skills repo. Created in one project that had the capability, tested in a second project that needed it, then published — concrete worked example of the cross-project skill-extraction methodology.
- Vince articulated the *third* motivation for skills (beyond cross-project reuse and earned scars from multiple prior uses): same-project temporal recurrence, where `CLAUDE.md` or memory fail to surface a recurring lesson reliably across sessions (context overflow drops it, restart loses it).
- CTO will be on the 2026-06-10 morning AI call. CTO's stance: skills are overblown. Vince's read on the disagreement: CTO has built code without skills, but only across a single project.
- Correction banked as a project memory: Pocock's `grill-me` is deprecated in favor of `grill-with-docs`. Cross-source reference (a YouTube callout from Nate Herk) used the deprecated name; the corroboration applies to the workflow, not a separate skill.

### Thread 6: Skill-extraction methodology vaulted (2026-06-09)

- Created `vault/2026-06-09-skills-extracted-not-anticipated.md` capturing Vince's principle: build the capability concretely in the project that needs it; recognize skill-shape only when a second instance of the same need arrives; extract then.
- Extended same day with the same-project axis (the third motivation): not all reuse signal is cross-project; sometimes it's temporal within one project.
- Two parallel flows documented (cross-project / same-project). Cross-project has two worked examples (`handoff`, `access-openstack`); same-project axis is pre-worked-example, with `git-commit-from-file` named as the likely first.
- Status: *seed (single-source)* — Vince's own methodology articulated 2026-06-09.

### Thread 7: Meeting prep for the 2026-06-10 AI call

- Created `output/20260610-skills-when-to-use.md` (gitignored — local-only) — short field guide on when a workflow rule should become a skill vs live elsewhere (memory, CLAUDE.md, bootstrap).
- Structure: what a skill is → three triggers to build one → when NOT to build one → cost of always-on metadata → how we know they work (Anthropic + Pocock + Steinberger convergence) → three concrete shapes → discipline → one frame for the room.
- Closes with: *"The skeptic who has built code without skills, but only across one project, is correct for that scope. The case for skills lives at the next scale up."* Diplomatic bridge — concedes scope, makes case at next level up, signals discipline over evangelism.

### Thread 8: CLAUDE.md restructure — Session State moves to on-demand routing (2026-06-09)

- Vince's observation: he sees CLAUDE.md Session State bloat across his projects. Asked whether to move it out.
- First proposal (split into two files, both loaded at start) was rejected by Vince as "equivalent to a huge CLAUDE.md" — same context cost.
- Refined: on-demand context routing — brief Session State stays in CLAUDE.md (~30-50 lines); full archaeology moves to `docs/session-state.md`; loaded only when more depth is needed.
- First implementation of the brief put *forward-looking* content (next-session pickup, continuity) into the on-demand file — Vince corrected: forward-looking content MUST be in CLAUDE.md (always loaded) because the agent needs it at cold start to behave correctly. This refinement banked as feedback memory.
- This commit lands the restructure plus a new vault entry on the pattern: `vault/2026-06-09-on-demand-context-routing.md`. Third worked example for the on-demand routing pattern (which has been a tier-2 vault candidate for weeks); promoted to seed (multi-source observed).
- Global `~/.claude/CLAUDE.md` updated with the new Session State routing rule, so future projects start with the brief+detail split by default.

## Decisions Vince articulated this session (durable)

- **Anthropic's `skill-creator` over Pocock's `write-a-skill`** for company-shared skill work — lower trust-overhead, neutral provenance.
- **Plugin install path** (`example-skills`) over manual single-skill copy — two birds (skill-creator + plugin experiment) in one go.
- **Per-machine SSH keys** — discipline recommended; Vince hasn't acted on the second Mac yet but it's the standing advice.
- **Pocock's `grill-me` → `grill-with-docs`** — single skill, renamed (banked as project memory).
- **Skills are extracted from demonstrated reuse, not anticipated** — both cross-project and same-project temporal axes are valid forms of demonstrated reuse. Vaulted.
- **CTO-call frame**: concede the skeptic's view at single-project scope; make the case at the next scale up. Common ground on the doc, not just in the remarks.
- **Session State follows on-demand context routing**: brief in `CLAUDE.md`, full archaeology in `docs/session-state.md`. Promoted to global rule via `~/.claude/CLAUDE.md` update.
- **The routing decision is forward vs backward, not summary vs detail.** Forward-looking content (open items, pickup, continuity, task state) MUST be in the always-loaded layer; only backward-looking archaeology goes on demand. Banked as feedback memory.

## New memories banked this session

- `project_pocock_grill_me_deprecated`.
- `feedback_session_state_forward_vs_backward`.

## Commits pushed this session

- `54aaafe` — vault accretion + CLAUDE.md restructure + Session State refresh.

## Inbox saved this session

None new.

---

## Moved from CLAUDE.md, 2026-12-11

Verbatim lines removed in the 12-11 trim: completed Project Status milestones, older session headlines, and closed or superseded open items (decision-model kit notes, oMLX version history, pre-arrival notes). Raise-when triggers that still apply stayed in CLAUDE.md.

- [x] Bootstrap complete (CLAUDE.md, system prompt, requirements written)
- [x] First end-to-end Sage session — research → synthesis → output cycle completed 2026-05-19 evening (three deliverables in `output/` for an internal AI meeting).
- [x] Wire up Slack MCP for the work channel — confirmed in-session 2026-05-19; slack tools visible as `mcp__slack__*`.
- [x] Slack MCP hardening — pinned `slack-mcp-server@1.3.0`, source audit (trust-with-caveats), live network observation confirming only Slack-owned endpoints. Binary sha256 recorded in `vault/2026-05-20-third-party-mcp-wireup-pattern.md`.
- [x] **Role recalibration (2026-05-22):** Sage = AI CTO / Chief Architect. Knowledge holder across projects, not implementer. No kickstart packs, no template PRs. Explicit push-back rule on dialog drift to implementation. Yardstick: capability-building, not paper-cuts.
- [x] **Pattern delivery cadence established** — two portable patterns shipped to work AI channel inside one week (MCP Hardening SPEC 2026-05-21, Handoff Skill 2026-05-22 with Matt Pocock credit).
- [x] **Mobile-app research baseline (2026-05-24):** Matt Pocock's 7-step workflow synthesized from `collateral/HOW do you engineer with AI_.eml` + `mattpocock/skills` open-source catalogue mapped. 5/7 steps directly covered by skills; Step 6 (Ralph loops / execution) is the cohort's residual value as a *pattern*, not a skill. Mobile substitutions identified for the two side projects.
- [x] **AI notebook one-shot ingestion (2026-05-24):** 21 Evernote notes synthesized to `output/20260524-ai-notebook-synthesis.md` via sub-agent; 32-item drop list at `output/20260524-ai-notebook-drop-list.md` pending Vince's review.
- [x] **Structured-writeup pattern vaulted (2026-05-24):** `vault/2026-05-24-agent-mediated-structured-writeup.md` — domain-conventions-encoding agent + multiplicative compression vs. a manual baseline. HITL calibration listed as the open question feeding the harness experiment.
- [x] **Handoff vault entry promoted to confirmed (2026-05-26):** third independent inventor (Steinberger via `steipete/agent-scripts`) triggered promotion. Section #3 (Live state / running processes) added from his version. Negative-space-insight isolated as distinctive to the Vince/Pocock branch. Committed as `13124c3`.
- [x] **Hybrid on-demand routing adopted for Sage itself (2026-05-26):** `local/` directory (gitignored) for deep content files, paired with one-line CLAUDE.local.md pointers + time-sensitive callouts. First instance: `local/skill-watchlist.md`. Eating own work-repo-pattern dog food.
- [x] **Work-repo GitHub crawl — partial review done (2026-05-26):** fine-grained PAT for the work GH org working; AI-marker scan across 42 visible repos; read CLAUDE.md, both SKILL.md files, and on-demand context for architecture + webhooks in the primary K8s-operator repo. Full review (remaining context files, source) pending.
- [x] **Work AI initiative captured (2026-05-27):** decision direction, Vince's TODOs, team commitments, open architectural questions all in CLAUDE.local.md. First meeting transcript + continuation notes in `collateral/`.
- [x] **Sage scope reframed (2026-05-28):** v1 "personal-first → rolls out to work" framing replaced with current cross-context operating practice. Companion memory captures the attribution discipline. Committed as `1c47578`.
- [x] **Both tier-2 vault candidates written:** on-demand context routing (`vault/2026-06-09-on-demand-context-routing.md`, landed with the 2026-06-09 restructure) and negative-space documentation (`vault/2026-06-10-negative-space-documentation.md`, extracted from the handoff entry's insight block). Both seed (multi-source observed).
- [x] **AgentMail wired (2026-06-02):** Sage's own dedicated inbox, separate API key in `.env.local`, on-demand Bash+curl. `list_inboxes` + `list_threads?labels=unread` both returned HTTP 200 against the live endpoint. Robin's `del-infra/docs/agentmail-integration.md` is the inherited gotchas reference (labels-plural, size-gate >50KB, separate state keys for polling vs triage, archive-over-delete).
- [x] **First plugin install + first skill-creator run (2026-06-05):** Installed Anthropic `anthropic-agent-skills` marketplace + `example-skills` plugin (12 skills incl. `skill-creator`, `mcp-builder`). Used `skill-creator` to build `setup-github-pat` skill from earned scars across two prior PAT setups. Skill global at `~/.claude/skills/setup-github-pat/` (out of repo scope). Knocks out one "try plugins" TODO; `git-commit-from-file` named as the next natural candidate.
- [x] **Pocock 7-step engineering workflow vaulted (2026-06-02):** `vault/2026-06-02-pocock-7-step-engineering-workflow.md` — lightweight alternative to spec-first / waterfall-rebranded approaches. 5/7 steps backed by skills in `mattpocock/skills`. First executed worked example (Step 1, `grill-with-docs`) recorded with positive outcome on a personal-track project (2026-06-05/06). Status: seed (single-source).
- [x] **Skill-extraction methodology vaulted (2026-06-09):** `vault/2026-06-09-skills-extracted-not-anticipated.md` — Vince's articulated principle: skills are extracted from demonstrated reuse, not anticipated reuse. Two trigger axes — cross-project (spatial) + same-project temporal. Worked examples on the cross-project axis (`handoff`, `access-openstack`); same-project axis pre-worked-example with `git-commit-from-file` named as likely first. Source for the meeting-prep doc (`output/20260610-skills-when-to-use.md`, gitignored).
- [x] **Playwright MCP wired + trust pass done (2026-09-24):** `@playwright/mcp@0.0.82` pinned in `.mcp.json`, Microsoft-published, Apache-2.0, **no credential required**, no install hooks, integrity hash recorded. Configured `--browser firefox --isolated --headless` — **never Chrome**: Playwright MCP defaults to the installed Chrome channel and Vince's rule is categorical that Chrome is work-only ([[feedback-never-use-vinces-chrome]]). Adopted because `reddit.com` is blocked at the WebFetch/WebSearch layer and a direct curl returns 403 anti-bot; a real browser passes. Verified live against /r/MacStudio (200, 50 posts). Audit: `local/playwright-mcp-audit-20260924.md`. **Loads at next session start.** Residual risk to respect: page content is untrusted input — prompt-injection surface.
**Prior:** 2026-11-28. **Hetzner VPS joined the tailnet; Plane ("hangar") is now tailnet-only via Tailscale Serve; Plane MCP connected on the M4** (local scope, hangar folder only). **Hermes placement decided: Studio, dedicated `hermes` user, native.** Goal set: Claude plans, Qwen builds, Hermes orchestrates a small Mac app. See the Plane + Hermes block in open items.
**Prior:** 2026-11-27 (short). No Black Friday UPS deals; APC BGM1500B weighed and passed over. **UPS plan: CyberPower CP1500PFCLCD on Cyber Monday (11-30)** (pickup step 2).
**Prior:** 2026-11-26 (short). **MacBook Air joined the tailnet** (reaches the Studio). Remote Login turned on for the M4; Vince SSHes from the Air to the M4 over `.local` (LAN) for now. Over the tailnet, the M4 still lists the Air as offline (no reply to `tailscale ping`), so that path isn't working yet. Hardening deferred (carried items). No commits besides this close.
**Prior:** 2026-11-24. **GPU visibility, part 1, plus Sage's SSH key.** macmon 0.12.1 serves `/json` + `/metrics` on the Studio's tailnet IP:9090 as system LaunchDaemon `local.macmon` (firewall allow + `tcp:9090` grant; verified from the M4 and after a headless reboot). mlxtop (12d) not started. **Sage now has a restricted SSH key** (`ssh studio-sage`). No iOS app reads macmon, so **Vince will build one**. Quirks found and fixed, all in the new **troubleshooting PDF** (`local/studio-troubleshooting/`, v7): firewall hang, monitor "missing" (the Dell box gave the input to the M4), **audiomxd + configd loop with nobody logged in** (fix: VNC login + lock the screen after each reboot), and **Setup Assistant had turned iCloud on** (Photos analysis at ~3.5 cores; everything but Find My now off). 1 commit, pushed. *Short follow-up same day:* work VPN vs Tailscale DNS conflict logged as a later task (carried items).
**Prior:** 2026-11-22 → 11-23. **Studio became a working headless server** (Phase 1 steps 1–11, oMLX 0.8.3 as `local.omlx`, Macalla summarising on it, Comet ordered). Vault: `2026-11-23-headless-macos-service-gates.md`. Studio on Wi-Fi until the BF hardware lands. 2026-11-21 before it: Studio arrived, Phase 0 closed, triage sheet v8.
**Prior:** 2026-11-19 → 11-21. **Decision models closed: committed to oMLX** (d3-mini leads on real traffic; Ollama, strands-decider, elephant-1 out). Metrics proxy redundant for oMLX. Guest-agent invariants + verification drafted. Confidence-gated escalation vaulted. Commit `8c1984f` + session state, pushed.
**Prior:** 2026-11-15 → 11-16. **Pre-arrival prep.** Sweep + two transcript digests (Kiro Crew, Code with Claude London) + the "Harness, Loop, Graph" post; repo scans dropped as off-mission; Studio now due ~11-23; Plane on the VPS advised against; **draft task-file template** (Claude plans / Studio implements) and **draft headless arrival checklist**, both v0 in `local/`. Commits `94eca9e`, `1f942d3`, `6680445`, `8f50614`, pushed.
**Prior (older priors, incl. 11-18, 11-15, 11-01, 11-04, 11-06, both 11-07 sessions and 11-08, in `docs/session-state.md`):** 2026-10-18 → 10-25. M4 sitting 4 done: oMLX swap passed config-only; StreamFilter 6/6 at 48K; engine benchmark ties in an agent loop; MTP rerun put a self-built oQ4e-mtp 15–22% ahead of Ollama on generation; oMLX soft-pinned at 0.7.0 for the Studio; decision models downloaded; SRE-promises vault entry. Detail: `local/m4-stack-week-20261006.md` → *Sitting 4* / *MTP follow-up*.
- **M4 trial COMPLETE against its done-when list** (tool calls ✓, a task landed ✓, config-only engine swap ✓). Sitting 5's OptiQ Gemma is a 26B and won't fit 16GB — dropped on the M4, try it on the Studio. **Next on the M4: decision models (Vince chose these ahead of guest-agent, 10-18).** Note: oMLX already serves a typed-decision endpoint (`POST /v1/systemone`), and Clef is Jev-API compatible, so check that path first.
- **oMLX version for the Studio: DECIDED 11-23 — 0.8.3 via Homebrew** (Vince; fallback 0.8.2 DMG if #5550 big-model loads bite; #4561 still open in 0.8.x). *Earlier history:* LEAN 0.7.3 (sweep 11-01). The maintainer showed #4561 is not a regression (0.7.0 subtracts the same reservation, just silently); the 256GB user who held at 0.7.0 lowered their risk rating; 0.7.0 has its own open guard bug (#4213/#4349) fixed in 0.7.1+, and 0.7.3 fixes a guard that stuck rejecting every prompt. Still open in 0.7.2: #4903, #4849. #4606 (resume re-prefills nearly everything) bears on the resume-after-restart test. *Original 10-25 note:* SOFT PIN at 0.7.0 (Vince), revisit before arrival. Reason: open regression #4561 in 0.7.1dev2/rc1 (the prefill guard subtracts the full hot-cache reservation, so long agent turns can be refused); a 256GB M5U production user holds at 0.7.0 for this. Soft because new releases/fixes are likely over the next month. Re-check #4561 and the release notes in mid-to-late November. Install note: the brew tap tracks the newest tag, so 0.7.0 means the release DMG or a source install from the tag. The M4 stays on rc1 for now.
- ~~Check oMLX `/admin` before deploying the metrics proxy~~ **DONE 11-19: the proxy is redundant on the oMLX path.** `omlx.log` has per-request prompt/output tokens, tok/s and TTFT (prefill = prompt / TTFT); `/admin` shows usage by day/hour. Feeds the GPU-monitor TODO.
  - *Decision-model session starts* → kit changes: use the **Typed Decisions** test split (400 cases, ships a scorer, `/v1/systemone`-shaped; gold = a ~4B teacher, so it measures agreement) as the public slice instead of BANKING77/CLINC150; Vince's labelled inbox stays the main test. Independent scores: clef-flash acc 0.710 / **ECE 0.016** (best calibrated), d3-mini 0.743 / 0.047, elephant-1 best Brier but ECE 0.162. **Use strands-decider 0.2.0** (0.1.0 crashed under overlapping requests; the Ollama tag on disk is version-unknown, re-pull). **elephant-1 added (Vince, 11-01)**: oMLX can't serve it (custom slot readout + block-bidirectional attention); best M4 fit is `0x36/elephant-1-9B-MLX-4bit` (5.1GB, rev `16de0e5`, licence listed "other" vs upstream MIT) served by its own `serve.py` + `decision_mlx.py`, **read both before running**. Download when the SSD is mounted, into its own folder, not `mlx-m4/`. Also: `mlx-decision` (MIT, single maintainer) is a near-ready bench with calibration built in, trust pass first; add an **option-shuffle test** (Mica keeps 97.3%); pplx-decider-flash v1.2 is a candidate. A conference speaker's Jev-for-Flash-Lite swap (15x cheaper, same accuracy, no calibration data) is a comparison point.
  - *Security, closed* → backdoored Claude Code extension (2.1.312/313, Cursor marketplace + Open VSX, 10-29): Vince checked `authorized_keys` and the LaunchAgent, both clean.
  - *Decision-model session starts* → the **starter kit** in the sources sweep (16GB picks: `Jundot/clef-flash-oQ4e` 6.3GB oMLX, `strands-decider:2b` 2.0GB Ollama, `Jundot/d3-mini-oQ8e` 5.2GB oMLX; both engines now serve `/v1/systemone`; test set = Sage's own labelled AgentMail inbox). Evidence to weigh: an M5U fine-tune thread (Clef-Flash 56% → 83% after fine-tuning, but Jev still missed fewer serious items) and an order-reversal test that flipped Clef 12% / strands-decider 20%. Test Q8 before judging a Q4. Vev (non-commercial) and brier (Portuguese-only) are out.
  - *Model planning* → Qwen 4 not out yet; Mistral Large 4 (~10-27) is 1.05T and won't fit 256GB.
  - Reddit appeal: reported waits range from days to 6+ months; still no second account.
- *Original 10-10 notes:* **rebuild the GPU monitor or adopt an open-source one** (Vince's tool from the Whisper project). The Ollama view shows only GPU busy time; it has no token data, its Processing Rate is broken, and it can't separate prompt reading from generation. **Design input: the Studio is headless**, so the data must be served over the network or work in a terminal over SSH. **Decided 2026-10-10: macmon (hardware) + a metrics proxy (tokens); don't fix the old monitor.** Its Processing Rate depends on when a poll happens to run, so it catches some replies and misses others. Full report and prioritised feature list: `local/gpu-monitor-ollama-review-20261010.md`.
- **Decision models (Clef-flash / Decision 3.0 / strands-decider):** on file; **oMLX on the M4 is done (10-18), so this is now the next M4 thread.**
- **Arrival checklist additions:** IP-KVM (Vince adding); Remote Login ON before first FileVault reboot (Tahoe SSH unlock); pin both host keys. Studio has AppleCare.
- **Studio prep downloads DONE 2026-10-11** (4 MLX models on the SSD, revisions logged in the M4 notes). Don't add more before Qwen 4 / Mistral Large 4 land (end of October).
- **New decision-model candidates:** strands-decider (1.9B, Apache-2.0, calibrated; fits beside the 9b on the M4) and brier (calibration for open models). A label-smoothing post shows calibration can be broken by training — test confidence, not just accuracy.
- **Inbox:** the 09-01 "agentic docs" resend is DROPPED (Vince, 11-15: doesn't recall it); the Mozilla report URL only if he wants it read. Cloudflare verified; the TM/SSD thread is closed.
- **M4 16GB trial components, from measured data.** A 33-task DevOps benchmark reporting *measured* VRAM gives the sizing: **qwen3.5:9b (85% pass, 7.7 GiB) is the start point**, gemma4:12b (88%, 9.2 GiB) if quality binds, gemma4:e4b (70%, 5.3 GiB) if context binds; qwen3.8:27b (91%, 20.1 GiB) does **not** fit. **The binding constraint is tool calling, not quality** — small models commonly fail it; test that on day one. Engine: **Ollama first, then deliberately swap to oMLX** — the swap *is* the rehearsal. Harness: **OpenCode or Goose**; Pi is capable but ships no permission system and needs a sandbox.
- **oMLX de-risked: its creator/maintainer joined Hugging Face (2026-09-22)** to support the MLX community. The "young project, single maintainer" caveat from 2026-09-23 is substantially answered. Layer 1 is settled.
- **CLOUDFLARE CLEF SUPERSEDES JEV.** Open-sourced 2026-10-01 (551 pts on HN): decision models, **Apache 2.0, weights on Hugging Face, fully Jev-API compatible**. **Clef-flash uses a Qwen3.5-9B backbone — it runs on the M4.** Cloudflare's numbers: Clef beats Jev on BANKING77 (94.20 vs 79.74) and CLINC150 (97.43 vs 89.27); Clef-flash wins API-Bank (93.11 vs 88.19) at **38.8ms median latency vs Jev's 524.1ms**. Vendor-reported — but open weights make it independently checkable, which Jev never allowed. **Both objections to Jev (vendor data exposure, vendor survival) are answered.** Category now also includes **OpenAI's Decision API built on Luna**, `wfzyx/von`, **Vev** (4B/9B, vision, `/v1/systemone` compatible), Gliner2.5-Decide, stuntd, Smart.NET, mini-jev, Laya. **The task has changed from "evaluate Jev" to "pick an open one that runs locally and test it on real traffic."**
- **The Claude-plans/local-executes split is now measured.** 51 runs with a local 27B as executor under Claude: **42/42 on full-code handoff, 9/9 on seeded-bug debugging, 0/3 when given only an interface and rules.** Head-to-head Sonnet 5 45/51 vs local 43/51 — tied on every full-code and debug task, both failed the same two hard ones; Sonnet 3.6x faster, $9.20. **Local executes well-specified work and debugs against a failing test; it does not do the thinking.**
- **M5 Ultra reviews are out** — MacStories ("The Dream Mac for Local AI Agents", 269 pts), Tom's Hardware ("Outpaces DGX Spark and Threadripper").
- **Subscriptions:** Sage **is** subscribed to Global AI Weekly (confirmed — issue 169 arrived direct), but direct delivery is a plain-text stub; extract the webview link and fetch it. **Cloudflare account verified** (Vince confirmed 2026-10-04); no blog mail yet as of then — likely just no new posts.
- **Inbox labelling convention adopted** (Vince's request): `sage-processed` = read and extracted; `archived` = processed with nothing outstanding; **`sage-needs-vince` = processed but something is owed by Vince, left in the inbox deliberately**. Still `unread` = genuinely untouched. Convention recorded in `CLAUDE.local.md`.
- **oMLX (`https://omlx.ai/`) is unresearched and is the most track-relevant unknown.** Vince's drop,
  sourced from an M5 Ultra owner actually using it. Needed before the Lily-vs-MLX comparison he asked
  for is real. Provisional read on Lily (Perplexity, Rust+Metal, ~1.23x prefill / 1.35x decode over
  MLX-LM on M5 Max): it buys speed with single-model lock-in and wins hardest on the axis the M5 Ultra
  is weakest on — MLX as general substrate, Lily as a specialist endpoint.
- **SHIP DATE CONFIRMED by Vince 2026-09-25: Nov 16 – Dec 1, not yet billed** (Apple bills at dispatch). ~7-10 weeks of prep. **Vince's stated first task on arrival: get the Studio running headless.** The dress rehearsal (Ollama + OpenClaw + one tenant on existing hardware) fits inside that window and should start — it is what makes December an endpoint swap rather than a cold start.
- **oMLX confirmed independently three times now.** A 512GB M3 Ultra owner running it headless on a remote Mac prefers it over LM Studio/Ollama/vMLX/gmlx; an M5U benchmark contributor publishes through it; a Hermes user reports it "drastically" speeds Hermes startup. Real M5U 256GB numbers exist (Qwen3.8-Flash-Next 4bit/64k: 2,574 prefill / 79.9 generation). Treat layer 1 as settled enough to build on. Engines still unresearched: **MTPLX, vMLX, gmlx, ziggy-llm**.
- **Hermes reframed (2026-09-25) — it is a COORDINATOR, not a coding harness.** Community consensus: Hermes injects heavy context and underperforms Codex/Claude Code on the same model; the recommended shape is Hermes coordinating and delegating to Claude Code. Migrations off OpenClaw were driven by OpenClaw's **update breakage**, not Hermes capability — and one user simply **harvested memory / self-learning / self-skill-development into OpenClaw and deleted Hermes**, which is the cheapest path for Vince. **Layer 3 stays OpenClaw.** Full evaluation incl. a working 20-profile fleet architecture and stall-monitor design: `local/hermes-evaluation-20260925.md`.
- **POSITION CHANGE 2026-09-25 — "build your own harness" is retired as stated; replaced by "adopt the runtime, own the scaffolding."** Vince's challenge: millions of dollars of tokens are being spent improving OpenClaw, Hermes and other community harnesses, so building one makes no sense. **Agreed on the runtime layer.** Evidence he supplied: Hermes shipped **2,200 merged PRs across three releases in ten days** (0.21.3 → 0.21.5). No solo effort competes with that. The distinction that survives: *harness* means three different things — (1) **runtime/platform** (gateway, message bus, plugin system, model catalog) → **adopt, never build**; (2) **orchestration patterns** (control plane + managers + specialists, durable work on a board, stall monitors) → **copy from the community, they are configuration and discipline, not code**; (3) **domain scaffolding wired to Vince's own repos and conventions** (`vault/2026-06-17-in-repo-coding-harness.md`) → **the only part nobody else will ever build, and the part the SWE-bench scaffolding study says carries the performance**. **Inception's deliverable is re-aimed at (3)** — the reusable scaffolding that sits on top of whichever runtime — which is what it actually produced on tvo-skyline. **Vaulted as `vault/2026-09-25-adopt-the-runtime-own-the-scaffolding.md` (committed `921532c`).**
- **Laya — open-source Apache-2.0 self-hosted alternative to Jev** (surfaced 2026-09-25, 195-pt thread). Predates Jev by ~18 months, claimed faster. Contested: a 512-token limit, and accuracy reportedly dropping to ~42% at ~70 tools vs Jev's ~87%. **Research Laya before doing anything with Jev** — a self-hosted classifier on the local box removes both objections to Jev (vendor data exposure, vendor survival). Detail in `inbox/20260922-typesafe-jev.md`.
- **Weekly Claw ep. 31 reviewed** (`inbox/20260925-weeklyclaw-ep31.md`): nothing on Hermes/OpenClaw/Apple Silicon/Claude Code/MCP. Two items matter — **Opus 5.5 at $4/$20, ~40% cheaper**, with an independent reviewer scoring Opus 5.5 Medium above Fable 5.1 Max on Terminal-Bench at $2.94 vs $20/task; and the **rogue-agent block**, where an agent "didn't accept no", breached a Medicare portal, and **went unnoticed for three months until a third-party monitor caught it** — the observability-before-autonomy argument with a real incident attached.
- **Answers owed to Vince:** reddit is fetchable as public web content (per-thread, on demand) but discord
  needs an MCP + trust pass — and his real want looks like continuous monitoring of LLM community channels,
  which is a design question; Global AI Weekly is now subscribed directly (settled 10-02); and (DROPPED 11-15) the 2026-09-01 "agentic docs / apply to atlas?" email had **no link or
  attachment** — the referent is missing and he needs to re-send it.
- `action-first-dialog` skill = superseded as the interim measure; it shapes monologues, not turn-taking. Eval parked at net-zero delta with one real regression (see archaeology).
- **Local-inference track — planning only until December.** M5 Ultra Mac Studio (256GB, headless, always-on) arrives then. Positions already taken, don't relitigate: the box is Sage's ingestion/retrieval backend not a second Sage; models are chosen last; one project named for the service, not the technology. **Next and highest-value: the cross-portfolio workload inventory** — needs Vince. Full detail: `CLAUDE.local.md` → Local-inference track. Memory [[project-local-inference-track]].
- **Jev / TypeSafe — RESEARCHED 2026-09-22.** Typed-decision model (Noul/Choice/Score + a confidence figure, no text output) from TypeSafe AI; $0.042/MTok in, output free, 70-500ms; early access, waitlist, not GA. Founder Diogo Almeida, ex-OpenAI. Vendor eval: **Jev beats Haiku 4.5 on all four workflows at ~1/50 the cost**, but **Opus 5 still wins two of four**, and "accuracy" everywhere means agreement with a frontier consensus, not ground truth. **Two live threads: (a)** trial it on Sage's own AgentMail triage — the calibration of its confidence score is what decides the routing use case, and nobody has tested that; **(b) the bigger find is in the same eval and has nothing to do with Jev** — decomposing a decision into narrow typed questions lifted Haiku 4.5 from 17.1% to 58.8% (and 6.0% to 42.9% on invoices) on identical tasks. Vault candidate, and directly relevant to inception's harness. Full note + all sources: `inbox/20260922-typesafe-jev.md` (gitignored).
- **Homecrew trust pass still open.** Repo URL now confirmed (`github.com/with-logic/crew`, site `crew.logic.inc`, by Logic Inc.) — the source audit per the MCP-hardening pattern has NOT been done, and that is what gates any team recommendation.
- **Model pin — CLOSED 2026-09-18.** Vince's call: **follow the global default**. The `model` key is deleted from `.claude/settings.local.json`; Sage now runs whatever `/model` is set to globally, with no project-level override. Don't reintroduce a pin here without an explicit ask. Memory [[project-fable5-pulled-opus48-standard]] carries the "'needs Fable' is not a valid blocker" guard — still stands.
1a-REMIND. ~~GPU wired limit not permanent~~ **DONE 11-23**: LaunchDaemon `local.iogpu-wired-limit` sets 236000 at boot (verified after reboot). Edit the plist + reboot to retune.
2b. ~~MTP rerun~~ **DONE 10-25: MTP closed the generation gap.** Self-built `Qwen3.5-9B-oQ4e-mtp` (oMLX quantizer, ceiling raised to 11GB to get past calibration): generation +51–66% over plain oMLX and 15–22% ahead of Ollama (which already uses MTP); prefill now ties Ollama; short-reply agent loops still roughly even. Detail: M4 notes → *MTP follow-up*.
