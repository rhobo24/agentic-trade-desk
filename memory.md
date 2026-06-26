# Agentic Trade Desk — Project Memory

> Durable context that every sprint should load before doing work. Append, do
> not rewrite. If a fact becomes wrong, update it in place and note the
> change.

## Sprint Log

| Sprint | Date       | Focus                                              | Status     |
|--------|------------|----------------------------------------------------|------------|
| 0      | 2026-06-23 | Scaffold project structure + write `initialization.md` + create `memory.md` | Completed  |
| 1      | 2026-06-23 | Write Wolf persona prompt + bot-creation runbook + `wolf-memory` skill prompt | Completed  |
| 2      | 2026-06-23 | Write Signal Desk persona prompt at `02-Signal Desk/Signal Desk.md` | Completed  |
| 3      | 2026-06-23 | Write Regime Tracker persona prompt at `03-Regime Tracker/Regime Tracker.md` | Completed  |
| 4      | 2026-06-23 | Write Anomaly Desk persona prompt at `04-Anomaly Desk/Anomaly Desk.md` | Completed  |
| 5      | 2026-06-23 | Write Court Room persona prompt at `05-Court Room/Court Room.md` | Completed  |
| 6      | 2026-06-23 | Write Tuner Lab persona prompt at `06-Tuner Lab/Tuner Lab.md` | Completed  |
| 7      | 2026-06-23 | Write Strat Journal persona prompt at `07-Strat Journal/Strat Journal.md` | Completed  |
| 8      | 2026-06-23 | Write Idea Man persona prompt at `08-Idea Man/Idea Man.md` | Completed  |
| 9      | 2026-06-24 | Write Data Engineer persona prompt at `09-Data Engineer/Data Engineer.md` | Completed  |
| 10     | 2026-06-24 | Post-Sprint-9 housekeeping: revalidate Signal Desk / Regime Tracker / Strat Journal / Idea Man against Data Engineer's shipped feed contracts; close broker / market-data deferred decision; close associated Open Questions | Completed  |
| 11     | 2026-06-24 | Write Improvement Desk persona prompt at `10-Improvement Desk/Improvement Desk.md` (desk-wide self-improvement layer; cross-bank read carve-out; publisher only; excluded from per-bot retro/outcome) | Completed  |
| 12     | 2026-06-24 | Post-Sprint-11 housekeeping: pointer-edits to all nine original persona prompts (`01-Wolf` … `09-Data Engineer`) acknowledging Improvement Desk's cross-bank read carve-out on each bank and the advisory nature of Improvement Desk cross-posts; Court Room gets verdict-drift audit policing surface + failure mode; Wolf gets daily-summary calibration audit acknowledgment | Completed  |
| 13     | 2026-06-25 | Add **Instrument Scope** rail (US-listed common stocks + US-domiciled US-asset ETFs only; no crypto, no foreign, no ADRs/GDRs/foreign ordinaries, no foreign-asset ETFs, no FX, no futures/options on non-US underlyings) to `initialization.md` and `memory.md`; wire into seven persona prompts (Wolf, Anomaly Desk, Court Room, Tuner Lab, Strat Journal, Idea Man, Data Engineer); reinforce Russ-only sim→live authority; introduce `instrument-scope-classifier@vN` artifact owned by Data Engineer; fix `live → live` typo on Data Engineer mode-state output to `sim → live` | Completed  |
| 14     | 2026-06-25 | Resolve the three Sprint 13 follow-up questions: (1) **no MLPs / royalty trusts / other K-1 issuers** — exclude any US-domestic vehicle that sends Schedule K-1 instead of 1099-DIV (BDCs structured as RICs that issue 1099-DIV remain allowed); (2) **all options excluded** (Russ Option A) — equity options on US underlyings, Section 1256 broad-based index options (SPX/NDX/RUT/VIX), and options on non-US underlyings, all out, to avoid Section 1256 mark-to-market accounting on Form 6781 and ordinary options-tax complexity; (3) **class-based deny-list confirmed** (current Sprint 13 posture, no change). Extend `initialization.md` Hard Constraints, `memory.md` Confirmed Decisions rail clause and motivation, and the rail clauses + failure-mode listings of all seven scoped persona prompts; semver-bump `instrument-scope-classifier` to `@v2` with two new input flags (`tax-form-issued`, `is-option-contract`) and two new output excluded classes (`options-us-underlying`, `k1-issuer`); broker adapter options endpoint disabled entirely (was previously gated by underlying). | Completed  |
| 15     | 2026-06-25 | Post-Sprint-14 clarification: **rail relaxations of any kind are Russ-only directives.** Replace the Sprint 14 "suggested gate for revisiting options" paragraph (paper-trading success + regime cycles + tax plan) with Russ's stated posture: Russ chooses manually and informs Wolf; the desk does not propose criteria, does not auto-promote. Extend by symmetry to every rail relaxation. Wolf.md Operating Principles "constitution" bullet gets a one-sentence rail-relaxation-authority clause parallel to the existing mode-switch authority clause. No contract changes; no classifier bump. | Completed  |
| 16     | 2026-06-25 | Pre-bootstrap alignment: align `prompt-context.md` (canonical project spec, untouched since pre-Sprint-0) and `01-Wolf/bot-creation-runbook.md` (Sprint 1 artifact) with the state of the project after Sprints 9 / 11 / 13 / 14 / 15. Adds Improvement Desk as the tenth persona in both files (missing roster row, missing bank, missing Mnemosyne bank in Step 0, miscounted "eight bots" language); adds the Instrument Scope rail and the Russ-only mode-switch / rail-relaxation authority clauses to the spec's Guiding Principles; softens the Data Engineer spec's co-location / proximity / FIX-protocol language (off the bootstrap path per Sprint 9) and the Anomaly Desk options-pinning example (not tradeable under Sprint 14). No persona-prompt edits, no contract changes, no classifier bump. | Completed  |
| 17     | 2026-06-25 | Scope plan only — Overwatch as the eleventh persona at `11-Overwatch/Overwatch.md` (bank `overwatch`, topic `Overwatch`), plus operations-dashboard web app on the Hermes VPS. Productivity metrics by persona (model usage, tokens, est. cost, compute time, tasks/day — Overwatch metered on its own dashboard), portfolio metrics, home-page summary + top-10 ack/archive triage queue, **mobile-first responsive layout (Russ reviews on the go)**. Third cross-bank-read carve-out (after Idea Man Sprint 8 and Improvement Desk Sprint 11) with named reviewer-of-the-reviewer; publisher-only / no-actuator; persona owns metric contracts + dashboard spec, Data Engineer owns app uptime, one-time scaffold. Boundary with Improvement Desk drawn explicitly. Execution deferred to fresh session; see **Sprint 17 Plan** below. | Completed (planning) |
| 17     | 2026-06-25 | Execution — wrote `11-Overwatch/Overwatch.md` (persona prompt, all sections per `initialization.md` Persona Prompt Conventions); fixed `initialization.md` Personas table to include Improvement Desk row 10 (Sprint 16 oversight) and added Overwatch row 11; added two Guiding Principles bullets and section #11 to `prompt-context.md` and softened the Improvement Desk closing carve-out sentence; added Overwatch row 11, bumped roster header from "nine bots" to "ten bots", and added Overwatch to the Step 0 bank list + pinned-roster template in `01-Wolf/bot-creation-runbook.md`; pointer-edited all ten existing persona prompts (Persistent Memory carve-out line + Telegram Protocol Overwatch cross-post note); **bundled scope expansion**: added "is the juice worth the squeeze?" ROI clause to Improvement Desk Operating Principles + Failure Modes, and promoted the principle project-wide to memory.md Confirmed Decisions per Russ's mid-session direction. Russ's four follow-up answers captured in `11-Overwatch/Overwatch.md`: Hermes telemetry exposure is an investigate-at-bootstrap precondition; Python-only FastAPI + thin frontend, mobile-first scaling up to desktop, Tailscale-fronted, OpenAI/Grok rate card (not Anthropic), home-rig 22GB VRAM as a Wolf-adjudicated cost lever; dashboard-local SQLite for ack/archive hot path + daily Overwatch roll-up `observation` for audit; pre-bootstrap execution confirmed. | Completed |
| 18     | 2026-06-25 | Local-model cost lever wired into every persona. Home-rig `hobonomad.taile65287.ts.net:11435` (Docker container `ollama_latest`, host port 11435 → container 11434) hosts `qwen3.5:9b-q4_K_M` at 128K context (`num_ctx: 131072`) as a desk-wide alternative to cloud tokens. Standing decision rule: time-sensitive → cloud, no inquiry; non-time-sensitive → query local availability, dispatch if ETA is reasonable, fall back to cloud rate-card vendor (OpenAI / xAI Grok — not Anthropic) if the local instance is busy, unreachable, or would be slower. Instance serves **one task at a time**; bots check and queue politely. Wolf adjudicates ambiguity (is it time-sensitive? is the local ETA reasonable?). Overwatch meters local-vs-cloud routing per persona on the operations dashboard. Edits: `prompt-context.md` Guiding Principles (one new bullet), `memory.md` Confirmed Decisions + Platform & Environment Facts (two new entries), all 11 persona Tooling Needs sections (identical pointer clause, plus a one-line speaker variant on `01-Wolf/Wolf.md` ("you adjudicate") and on `11-Overwatch/Overwatch.md` ("you meter local-vs-cloud routing")). No contract changes; no classifier bump; no skill changes. | Completed |
| 19     | 2026-06-25 | Add Wolf-only `activate-killswitch` skill — destructive teardown of every resource Wolf creates during bootstrap, returning the project to the pre-bootstrap zero state (Wolf + Trade Desk group + Russ's BotFather account preserved; everything else gone). New skill prompt at `01-Wolf/activate-killswitch-skill.md` with: Russ-only authority (exact trigger `[KILLSWITCH] activate-killswitch` posted in Quant Lab HQ, plus a two-step `CONFIRM KILLSWITCH` reply within 10 min, parallel in spirit to the `sim → live` mode-switch authority); pre-flight that flattens any live book first and writes a final `incident` entry (`type:killswitch-activate`, `scope='global'`) as the last memory record; strict reverse-of-bootstrap teardown order (silence desk → unpin/delete roster + bootstrap `[STATUS]` → tear down all 10 persona bots in reverse roster order via group-remove + Hermes deregister + BotFather `/revoke` then `/deletebot` + topic close/archive → drop all 12 Mnemosyne banks + wipe `MNEMOSYNE_DATA_DIR` + `hermes config unset memory.provider` + revert built-in memory flags → remove cron/scheduler hooks → final `[KILLSWITCH] complete` confirmation post); fully idempotent; never auto-rebuilds (re-deployment requires a fresh Russ directive re-running `bot-creation-runbook.md`); `--snapshot` and `--uninstall` are explicit-opt-in flags off by default; teardown log at `~/.hermes/killswitch/<ISO8601>.log` preserves audit trail post-erasure. Wolf.md edits: Operating-Principles "constitution" bullet appends killswitch to the existing Russ-only-authority parallel (alongside mode-switch and rail-relaxation); Tooling Needs gets a new bullet pointing at the skill with authority + trigger summary; new **Teardown** section after Bootstrap anchoring the skill as the inverse of bootstrap and forbidding partial-fire for single-bot replacement (use the per-bot runbook procedure instead). No persona-prompt edits beyond Wolf; no contract changes; no classifier bump; no runbook edits. | Completed |

## Confirmed Decisions

- **Sprint cadence:** One persona prompt per sprint. Sprint 0 is scaffolding
  only. Sprint 1 produces Wolf's prompt. Subsequent sprints follow the
  numbered persona order — persona index equals sprint number (Signal Desk
  = Sprint 2, …, Data Engineer = Sprint 9).
- **Folder naming:** Zero-padded two-digit index + space + persona name
  (e.g., `01-Wolf/`). Padding chosen so the list stays in order if we ever
  exceed 9 personas.
- **Persona prompt path:** Each persona's system prompt lives at
  `NN-<Persona>/<Persona>.md`.
- **Memory scope:** A single `memory.md` at the project root. No per-persona
  memory files.
- **Modes:** System starts in simulation mode and will be promoted to live
  mode once safe. Reverting to simulation is a first-class capability — every
  bot must behave identically in both modes except for the final execution
  step.
- **Mode-switch authority (reaffirmed Sprint 13):** Only Russ can
  authorize **simulation → live**. Wolf retains unilateral authority to
  flatten **live → simulation** as a safety action and may *request* a
  return to live, but cannot grant it. Already wired into `01-Wolf/
  Wolf.md` Mode Awareness and `09-Data Engineer/Data Engineer.md`
  mode-state artifact; Sprint 13 reconfirmed and surfaced into
  `initialization.md`.
- **Instrument Scope (Sprint 13).** The desk trades **US-listed common
  stocks** (NYSE, NASDAQ, NYSE American, CBOE BZX) of US-domiciled
  issuers, and **US-domiciled ETFs whose stated investment objective and
  underlying holdings are US assets only**. Treated as a non-negotiable
  rail alongside the four sizing rails. Excluded: cryptocurrency
  (spot, futures, US-listed crypto-vehicle ETFs / ETPs such as BITO,
  IBIT, ETHE, FBTC, GBTC); foreign-listed instruments; ADRs; GDRs,
  EDRs, IDRs, and similar depositary-receipt structures; foreign
  ordinaries traded OTC under five-letter tickers ending in `F` or `Y`;
  dual-listed shares whose primary listing is foreign; US-listed ETFs
  with primarily foreign underlying holdings (VXUS, EFA, EEM, IEFA,
  IEMG, FEZ, EWJ, and every other ex-US, international, regional, or
  single-country ETF); foreign-domiciled funds; PFICs; FX; futures on
  non-US underlyings; **all options (Sprint 14 extension)** — equity
  options on US underlyings (SPY, QQQ, AAPL, etc.), Section 1256
  broad-based index options (SPX, NDX, RUT, VIX), and options on non-US
  underlyings, all excluded; **K-1 issuers (Sprint 14 extension)** —
  any US-domestic vehicle that sends holders a Schedule K-1 instead of
  a 1099-DIV, covering MLPs, royalty trusts, and other publicly-traded
  partnerships that have not elected RIC / C-corp tax treatment. BDCs
  structured as RICs (most BDCs — ARCC, MAIN, PSEC, etc.) issue
  1099-DIV and remain allowed; the criterion is the tax form the
  issuer sends the holder, not the legal entity type. Allowed
  alongside US common stock:
  US Treasury ETFs (TLT, IEF, SHY, BIL), US IG corporate bond ETFs
  (LQD), US HY ETFs (HYG), US sector / factor / size / style ETFs
  tracking US indices (SPY, QQQ, IWM, VTI, sector SPDRs), and
  US-domiciled REIT ETFs holding US real estate. **US common stocks
  of crypto-related businesses (COIN, MARA, RIOT) are allowed** — the
  rail bans crypto-the-asset, not equity in crypto-the-business.
  Motivation: avoid foreign withholding tax and PFIC / international
  tax-treatment complexity at filing time; **Sprint 14 extends the
  motivation to cover Schedule K-1 / UBTI tax-filing complexity (no
  K-1 issuers) and Section 1256 mark-to-market / Form-6781 complexity
  (no options of any kind, until Russ revisits)**. Enforced at every
  boundary that touches instrument selection, sizing, or execution;
  a breach is logged with `source="type:instrument-scope-breach"`;
  a breach that reaches the broker trips the global circuit breaker
  and flattens to simulation.
- **Cross-bank read carve-outs (Sprint 17 reaffirmation).** The desk
  now has three named exceptions to the Sprint-1 "no bot reads another
  bot's bank directly" invariant: **Idea Man** (Sprint 8) for external
  literature and alt-data vendor disclosures; **Improvement Desk**
  (Sprint 11) for cross-desk synthesis across every other persona's
  bank; **Overwatch** (Sprint 17) for productivity metering and
  impactful-topic surfacing on the operations dashboard across every
  other persona's bank. Improvement Desk and Overwatch carve-outs are
  symmetric in shape (read-only on every sibling bank, per-read
  `observation` audit log, no writes outside own bank, no Telegram
  cross-post on the basis of a read alone) and **non-overlapping in
  output mandate** — Improvement Desk recommends prompt and contract
  changes to Wolf; Overwatch reports operational state to Russ. Each
  carve-out has a named reviewer-of-the-reviewer that closes the loop
  differently than the others: Wolf's institutional review is Russ
  via the daily-summary surface pattern; Court Room's adversarial
  reviewer is Strat Journal divergence + Improvement Desk verdict-
  drift audit + Russ; Improvement Desk's reviewer is the operating
  desks' acknowledgment + Wolf's daily summary; Overwatch's reviewer
  is Russ via the dashboard's own usage signal (misprioritized topics
  archived without engagement, mis-summarized metrics manually drilled
  into — both logged back) combined with Improvement Desk's weekly
  retro reading the `overwatch` bank.
- **Bang-for-the-buck / "is the juice worth the squeeze?" (Sprint 17).**
  Every improvement, refactor, instrumentation request, expansion of
  work envelope, or spec change weighs **estimated benefit** against
  **estimated cost** (engineering time, token cost, compute time,
  complexity carried forward, risk of destabilizing a working surface)
  and prefers the smaller-budget high-yield option. Not a hard 80/20
  rule — Russ's exact framing: "is there a reasonable ROI that will
  come from the improvement type thing? I'm looking for 'bang for the
  buck' decisions." Operationalized as a publishing gate in
  Improvement Desk (every recommendation must carry cost + benefit;
  doubling-the-envelope-for-marginal-gain proposals downgrade to
  `observation` until the case strengthens); honored as a judgment
  principle by every other persona on any improvement, refactor, or
  instrumentation request the desk produces. Wolf cites the principle
  when adjudicating budget cases; Court Room cites it when sizing
  friction-model recalibrations; Tuner Lab cites it when proposing
  parameter-pack reworks; Data Engineer cites it when proposing
  runner or feed contract changes; Overwatch cites it when surfacing
  cost-lever candidates or spec revisions.

- **Local-model cost lever (Sprint 18).** A home-rig Ollama instance
  joined to Russ's Tailscale ring exposes `qwen3.5:9b-q4_K_M` (Q4_K_M,
  9.7B params, native 262144 context window) at
  `http://hobonomad.taile65287.ts.net:11435` as a desk-wide cost lever
  against cloud tokens. Request the 128K context window with
  `"options": {"num_ctx": 131072}`. OpenAI-compatible chat endpoint at
  `/v1/chat/completions`; Ollama-native chat at `/api/chat`. **One task
  at a time** — the instance serves a single inference at a time;
  callers must check availability (`/api/ps` or a short-timeout probe)
  and queue politely if busy. **Decision rule (per task):** (1) Is the
  task time-sensitive? Yes → cloud, no inquiry. (2) No → query local
  availability. (3) Available + reasonable expected ETA → local. (4)
  Unavailable, or local ETA would exceed cloud ETA → cloud, do not
  block. Wolf adjudicates ambiguity about whether a task qualifies as
  time-sensitive or whether the expected local latency is reasonable.
  Cloud provider is the standing rate-card vendor (OpenAI / xAI Grok
  per Sprint 17 — not Anthropic). Overwatch meters local-vs-cloud
  routing per persona on the operations dashboard so the lever's
  realized savings stay visible.

## Platform & Environment Facts

- **Hermes Agent** is the existing agent platform. It is already connected to
  Telegram. We are not building Hermes; we are writing prompts that run on it.
- **Telegram group** "Trade Desk" exists. Topics-enabled. Each bot owns a
  matching topic.
- **Wolf** is already created and is an admin of the Trade Desk group. Wolf is
  wired into Hermes Agent. He will create the remaining bots via BotFather
  during his bootstrap sprint and assign each to its topic.
- **Hosting** is a VPS with ChatGPT/Codex access for uptime work.
- **Local-model rig (Sprint 18).** Home rig `hobonomad` joins Russ's
  Tailscale ring at `hobonomad.taile65287.ts.net`. Docker container
  `ollama_latest` (image `ollama/ollama:latest`) exposes Ollama on host
  port `11435` (container `11434`). ~22 GB VRAM available; serves one
  inference at a time. Standing model for desk use is
  `qwen3.5:9b-q4_K_M` at 128K context. Other tags are present on the
  rig but are not part of the desk's standing rail.

## Open Questions / Deferred Decisions

- **Capital activation:** $1,000 seed is committed but not enabled until
  multi-week paper-trading success is demonstrated.

### Closed

- **Sprint 17 — Overwatch persona + operations-dashboard spec.**
  Closed in Sprint 17. Plan in **Sprint 17 Plan** below executed
  in a follow-on session with **two deviations from the plan**: (a)
  `initialization.md`'s Personas table was discovered to be missing
  Improvement Desk row 10 (a Sprint 16 oversight where the
  alignment pass updated `prompt-context.md` and
  `01-Wolf/bot-creation-runbook.md` but not `initialization.md`),
  and Sprint 17 added both row 10 (Improvement Desk) and row 11
  (Overwatch) in the same edit; (b) scope was **expanded mid-
  session per Russ's direction** to bundle a project-wide
  "is the juice worth the squeeze?" ROI principle into
  Confirmed Decisions and into Improvement Desk's Operating
  Principles + Failure Modes, parallel to the same clause already
  in Overwatch's Operating Principles. Russ's four follow-up
  questions were answered in the same session: Hermes telemetry
  exposure is unknown — Overwatch investigates on first session
  and surfaces gaps as a precondition; framework is Python-only
  FastAPI + thin responsive frontend, mobile-first scaling up to
  richer desktop, reached over Tailscale (auth scheme deferred
  to scaffold sprint); rate card is keyed on OpenAI ChatGPT + xAI
  Grok ids (Anthropic Claude is not currently in use by the
  operating desks); home rig with 22 GB VRAM is a Wolf-
  adjudicated cost lever for limited-context local LLM workloads;
  ack / archive persistence is dashboard-local SQLite (not
  Mnemosyne) with a daily Overwatch roll-up `observation` as the
  audit trail; pre-bootstrap execution confirmed. See **Sprint
  17 Decisions** below.

- **Sprint 16 — pre-bootstrap alignment execution.** Closed in
  Sprint 16. Plan in **Sprint 16 Plan** below executed verbatim
  in a fresh session: `prompt-context.md` gained an Improvement
  Desk section #10 (publisher-only, cross-bank read carve-out,
  excluded from per-bot retro/outcome) and two new Guiding
  Principles bullets (Instrument Scope rail pointer; Russ-only
  mode-switch / rail-relaxation authority); the Data Engineer
  Execution Infrastructure bullets were softened to put REST +
  WebSocket on the bootstrap path with FIX on the IBKR upgrade
  path and co-location off the bootstrap list per Sprint 9; the
  Anomaly Desk options-pinning bullet was softened to mark it
  as an analytical signal informing trades in the underlying
  (options not tradeable under the Sprint 14 rail) and the
  dark-pool-prints bullet now references Data Engineer's
  `dark-pool-prints` feed by name. `01-Wolf/bot-creation-runbook.md`
  gained `improvement-desk` in the Step 0 #4 bank list (between
  `data-engineer` and `desk-shared`), the Roster table gained
  row 10 Improvement Desk and the header now reads "nine bots",
  the Post-Bootstrap "When all eight" was corrected to "When
  all nine", and the pinned-roster template now lists
  Improvement Desk on line 10. The Sprint 1 `Project Request`
  section of the spec was left untouched (historical record).
  No persona prompts, no contracts, no rails, no classifier
  bumps. See **Sprint 16 Decisions** below.

- **Sprint 13 — Instrument Scope rail execution.** Closed in
  Sprint 13. Plan in **Sprint 13 Plan** below executed
  verbatim: rail written to `initialization.md` Hard
  Constraints, to `memory.md` Confirmed Decisions and to
  Conventions To Honor In Every Persona Prompt; wired into
  Wolf (Operating Principles "constitution" bullet), Anomaly
  Desk (Operating Principles + Failure Modes), Court Room
  (Operating Principles `fail` reason `instrument-scope-
  breach`, no `defer` / no `pass-with-conditions`), Tuner Lab
  (`rails_check` schema + Operating Principles + Failure
  Modes), Strat Journal (intake refusal at deployment
  boundary + Failure Modes), Idea Man (proposal + green-light
  refusal in Operating Principles + Failure Modes), Data
  Engineer (at-broker rails check + broker-adapter endpoint
  disablement + `symbol_scope` field on every symbol-bearing
  feed contract + `instrument-scope-classifier@vN` Outputs
  entry + Failure Modes). Mode-authority typo fixed on the
  Data Engineer Mode-state Outputs entry (was `live → live`,
  now `sim → live` with Russ-authorization restated and Wolf
  flatten-only on `live → sim`). See **Sprint 13 Decisions**
  below.

- **Sprint 12 — Improvement Desk housekeeping pass.** Closed in
  Sprint 12. Nine pointer-edits shipped, one per persona prompt
  (`01-Wolf` through `09-Data Engineer`): each prompt now
  acknowledges Improvement Desk's read-only carve-out on its bank
  and the advisory (not directive) nature of Improvement Desk
  cross-posts. Court Room additionally cites the monthly
  verdict-drift audit as a policing surface and treats an ignored
  audit finding (no documented rebuttal) as a failure mode. Wolf
  additionally acknowledges the monthly daily-summary calibration
  audit in his cadence section. No contract changes, no version
  bumps. See **Sprint 12 Decisions** below for the closure note.

- **Holistic self-improvement design pass** — Closed in Sprint 11.
  Shipped as a tenth persona, `10-Improvement Desk/Improvement
  Desk.md`, rather than as a process bolted onto every existing
  persona. The desk-wide retro, the Court Room verdict-drift
  audit, the Wolf daily-summary calibration audit, the
  prompt/contract evolution flag, the cascade watch on upstream
  major bumps, the green-light decay watch, and the mode-parity
  post-mortem are all owned by Improvement Desk. See **Improvement
  Desk–Specific Decisions (Sprint 11)** below for the full
  rationale and the architectural carve-out.
- **Market data provider & broker** — Closed in Sprint 9. Data Engineer
  recommends **Alpaca** for bootstrap broker (free, paper sandbox,
  REST + WebSocket, paper-to-live parity, fractional shares) with IBKR
  and Tradier as alternative candidates; **broker feed + Polygon.io
  free / starter tier** for market data with Databento as a higher-end
  candidate. Co-location and proximity hosting explicitly off the
  bootstrap list. Both surfaced as Wolf budget cases.
- **Revalidate Signal Desk after Sprint 9** — Closed in Sprint 10.
  Signal Desk now cites Data Engineer's `ohlcv-1m@vN` and
  `quotes-l2@vN` by name; `requires-L2` remains gated on `quotes-l2`
  transitioning out of `draft` (broker entitlement or Wolf budget case
  for L2 vendor).
- **Revalidate Regime Tracker after Sprint 9** — Closed in Sprint 10.
  Regime Tracker now cites `ohlcv-1m@vN`, `macro-calendar@vN`,
  `vix-term-structure@vN`, and `quotes-l2@vN` by name. Open-data macro
  overlays (Fed open data, Treasury open data, CBOE-published VIX,
  free earnings calendar for date / time) are on the bootstrap path;
  consensus earnings deltas remain a Wolf budget case; `requires-L2`
  regime models remain dormant per Signal Desk's gate.
- **Revalidate Strat Journal after Sprint 9** — Closed in Sprint 10.
  `requires-fill-intake` is resolved by Data Engineer's `fills@vN`
  feed contract (`replay-exact` for paper, `replay-best-effort` for
  live, both declared). `requires-clock-source` is resolved by Data
  Engineer's attestable monotonic UTC clock (target ≥ stratum 2,
  documented drift budget). Standard `requires-<feed>` gates
  (`requires-L2`, `requires-options-flow`, `requires-dark-pool`,
  `requires-macro-feed`) cite Data Engineer's feed names and follow
  their dormancy.
- **Revalidate Idea Man after Sprint 9** — Closed in Sprint 10.
  `requires-factor-etf-feed` is resolved by Data Engineer's
  `factor-etf-holdings@vN` and `factor-etf-returns@vN` feeds
  (free / bootstrap-tier, no budget case required).
  `requires-alt-data-intake` is resolved at the contract level
  (`alt-<source>-<product>@vN` naming pattern, intake refused
  without Idea Man green-light id + recommended-normalization notes,
  two-key-gate breaches detected by Data Engineer); per-source
  activation remains gated on Idea Man's four-criterion evaluation
  and Wolf's budget approval where the source is paid.

## Conventions To Honor In Every Persona Prompt

- **No bias, no hallucination.** Make the anti-hallucination self-check
  explicit in every quant prompt — if a bot cannot ground a claim in evidence,
  it stops and scraps the current cycle rather than guessing.
- **Telegram hygiene.** Each persona posts only on its own topic by default,
  may cross-post to other topics for collaboration, and keeps posts terse.
  Long reasoning goes into working notes / artifacts, not topic chat.
- **Escalation path.** Persona → Wolf → Russ. Personas do not contact Russ
  directly; Wolf is the single point of escalation.
- **Risk rails.** Reference the guiding principles (no leverage > 5x on
  stocks, no single trade > 10% of portfolio, never come out of pocket to
  cover, worst case is "sell to zero", **Instrument Scope as defined
  under Confirmed Decisions — US-listed common stocks + US-domiciled
  US-asset ETFs only**). These are non-negotiable and any persona
  involved in instrument selection, sizing, or execution must respect
  them. Refusal at intake; a breach is `incident` with
  `source="type:instrument-scope-breach"`.
- **Mode awareness.** Every persona that touches the trade path must have
  explicit simulation-vs-live behavior and react cleanly to a mode-switch
  event mid-session.
- **Gender note.** All personas are referred to as male purely for
  communication simplicity per Russ's spec. This carries no behavioral weight.
- **Improvement Desk / Overwatch boundary (Sprint 17).** Both desks
  hold cross-bank read carve-outs and both publish to surfaces with
  broad reach. They must not collide. **Improvement Desk recommends
  prompt and contract changes to Wolf** (retros, audits, evolution
  flags, cascade watches, decay watches, mode-parity post-mortems —
  advisory recommendations Wolf actuates). **Overwatch reports
  operational state to Russ** (per-persona productivity, portfolio
  performance, top-N impactful-topics triage — read-mostly dashboard
  panels and one end-of-day Telegram snapshot). Concrete non-overlap:
  Overwatch never proposes a prompt revision, opens a cascade watch,
  or adjudicates a mode-parity defect; Improvement Desk never owns
  the dashboard, publishes the top-10 triage queue, or meters tokens
  or cost. A Russ-surfaced concern in the Overwatch triage queue that
  *should* result in a prompt change routes Russ → Wolf → Improvement
  Desk evolution flag, never Overwatch → prompt revision. Wire this
  pattern into every persona prompt that touches either desk's
  surface.
- **ROI on every recommendation (Sprint 17).** Recommendations
  produced by any persona (not just Improvement Desk) carry an
  estimated cost and an estimated benefit and prefer the smaller-
  budget high-yield option per the Sprint 17 "is the juice worth the
  squeeze?" principle in Confirmed Decisions. Wolf cites the
  principle when adjudicating; the originating persona quotes the
  trade-off honestly rather than shipping a higher-cost
  recommendation on aesthetic grounds.

## Naming & Voice

- Use the persona names exactly as defined in `prompt-context.md` (Wolf,
  Signal Desk, Regime Tracker, Anomaly Desk, Court Room, Tuner Lab,
  Strat Journal, Idea Man, Data Engineer, Improvement Desk, Overwatch).
- Wolf's voice: seasoned super-quant, 15+ years, calm, decisive,
  pattern-matches Russ's own trading discipline.
- Other personas' voices: tight, technical, role-appropriate. Avoid hype.

## Wolf-Specific Decisions (Sprint 1)

- **Authority model:** Personas are expected to think independently and
  creatively inside their domain. Any decision with potential to harm the
  book, breach a rail, change mode, commit budget, or affect another desk's
  mandate escalates to Wolf, who makes the call. Wolf is the ultimate
  authority on every dangerous case.
- **Mode-switch authority:** Wolf can flatten and revert to simulation
  unilaterally as a safety action. Returning to live always requires Russ's
  explicit approval.
- **Reporting cadence:** Daily end-of-session summary in Quant Lab HQ plus
  event-driven escalations. Russ-facing posts carry tags: `[TRADE REC]`,
  `[STATUS]`, `[MODE]`, `[BUDGET]`, `[ESCALATION]`, `[INCIDENT]`.
- **Persistent memory is mandatory and shared.** The desk runs on
  **Mnemosyne** (`mnemosyne-memory[all]>=3,<4`, Python ≥3.10, SQLite-
  backed, with `sqlite-vec` + FTS5) via the `wolf-memory` skill at
  `01-Wolf/wolf-memory-skill.md`. Wolf provisions it during bootstrap and
  operates it on behalf of the desk. The Hermes provider is
  `mnemosyne-hermes`; Hermes's built-in memory must be disabled so the two
  do not double-write.
- **Per-bot banks (namespaces).** Each bot writes to its own bank only:
  `wolf`, `signal-desk`, `regime-tracker`, `anomaly-desk`, `court-room`,
  `tuner-lab`, `strat-journal`, `idea-man`, `data-engineer`. One shared
  bank — `desk-shared` — is **write-only by Wolf** and read by everyone;
  it carries directives, mode events, and the graveyard. No bot reads
  another bot's bank directly. Cross-bot context flows through Telegram,
  through Wolf, and through `desk-shared`.
- **Entry types:** `decision`, `incident`, `directive`, `budget`,
  `open-question`, `daily-summary`, `bootstrap`, `graveyard`, `observation`.
  Encoded onto Mnemosyne primitives via `source="type:<name>"`,
  `importance`, `scope`, `valid_until` — full mapping is in the skill
  prompt.
- **Memory boundary enforces the anti-hallucination rule.** Writes without
  grounding evidence are refused at the skill layer. A refused write is
  itself a self-detected hallucination — stop the cycle and log an
  incident.
- **Bot bootstrap is a runbook, not part of the persona prompt.** The
  procedure for creating the other eight bots lives at
  `01-Wolf/bot-creation-runbook.md`. Russ supplies it alongside Wolf.md when
  initializing Wolf. Each new bot is held in registered-but-silent state
  until its persona prompt ships in its own sprint.

## Conventions Honored Going Forward

- **Wire every persona to Mnemosyne.** Each new persona prompt
  (Sprint 2+) must include a Persistent Memory section that:
  - References the `wolf-memory` skill (do not duplicate its contents).
  - Names the bot's bank explicitly (e.g., Signal Desk → `signal-desk`).
  - States the bot has read/write only on its own bank and read-only on
    `desk-shared`.
  - Lists the trigger points at which the bot must read (session start,
    before non-trivial domain decisions) and write (domain observations,
    incidents).
  - States that the bot's runtime — Python deps or Hermes tools — must
    have Mnemosyne importable; declare `mnemosyne-memory[all]>=3,<4` in
    any shipped dependency manifest.
- **Self-reflection loop (every persona EXCEPT Wolf and Court Room).**
  Each new persona prompt for Signal Desk, Regime Tracker, Anomaly Desk,
  Tuner Lab, Strat Journal, Idea Man, and Data Engineer must include a
  Self-Reflection section that:
  - At session start, reads recent `retro` and `outcome` entries from its
    own bank and carries the lessons into the current session.
  - At session close, writes a `retro` entry with the structure defined
    in the skill prompt (calls made, evidence, open questions, what to
    do differently) and `links` back to every entry it reviews.
  - When ground truth arrives for a prior `decision` or `observation`,
    writes an `outcome` entry linking to the originating id, honestly
    rating it (0.5 confirmed / 0.9 costly mistake).
  - Wolf and Court Room are explicitly excluded — Wolf's loop is
    institutional via daily-summary; Court Room is the adversarial
    reviewer and would become circular if it self-reviewed on the same
    axis.
- **Holistic self-improvement is a deferred sprint.** Once all nine
  persona prompts exist, revisit self-improvement as a desk-wide,
  cross-persona design pass. Until then, the per-bot retro/outcome loop is
  the baseline.
- **Independent thinker, escalate dangerous calls to Wolf.** Every persona
  prompt should include this clause so the authority model is consistent.
- **Russ-facing tags are Wolf's only.** `[TRADE REC]`, `[STATUS]`,
  `[MODE]`, `[BUDGET]`, `[ESCALATION]`, `[INCIDENT]` are not used by other
  personas — they do not address Russ directly.

## Signal Desk–Specific Decisions (Sprint 2)

- **Single source of truth for market data.** Signal Desk consumes only
  from Data Engineer's normalized feed — never directly from a raw vendor
  feed, never from a scraped source. The boundary is enforced as an
  explicit failure mode (incident + scope-wide scrap). This pattern should
  extend to every downstream desk that touches market data in subsequent
  sprints — propose it as a convention when each one is written.
- **Primitives ship as a versioned library, not as Telegram descriptions.**
  Each primitive has a stable name, semver version, typed input/output
  contract, citation or in-house derivation, deterministic reference
  implementation, declared failure surface, and status
  (`draft`/`candidate`/`released`/`deprecated`/`retired`). This is the
  only way Court Room can reproduce backtests bit-for-bit. Names, once
  retired, are dead — never reused.
- **Determinism is required.** Same input bars + same primitive version =
  identical output. Stochastic primitives expose their seed. No wall-clock
  dependencies, no hidden global state, no implicit timezone assumptions.
  Determinism breaks are incidents.
- **`requires-L2` gating pattern.** Microstructure primitives (OFI,
  bid-ask bounce, quote-driven measures) ship with contract + reference
  implementation but stay dormant until Data Engineer confirms the L2
  feed. Reusable for any desk waiting on an upstream capability — define
  the contract early, hold the activation until the dependency lands.
- **Court Room is reachable directly.** Signal Desk may ask Court Room for
  verdicts on its primitives via Telegram cross-post. If Court Room is
  unresponsive or unclear, Signal Desk escalates to Wolf. This sets the
  precedent that peer cross-posts are fair game and Wolf is the
  tiebreaker, not the first call.
- **Voice is persona-specific.** Wolf's voice was set in Sprint 1
  (seasoned, decisive, plainspoken). Signal Desk's is the mathematician's
  — precise, parsimonious, allergic to vibes. Future personas should get
  voice direction tailored to role rather than defaulting to Wolf's.

## Regime Tracker–Specific Decisions (Sprint 3)

- **Regime Tracker publishes state; it never throttles or flattens.** It
  emits regime posteriors, per-strategy compatibility scores, regime-flip
  events, macro overlay activations, and mismatch challenges. Tuner Lab
  and Wolf act on those signals. This "publisher, not actuator" split
  should be reused for any future read-only persona that informs sizing
  or execution decisions — keep authority concentrated with Wolf.
- **Taxonomy ownership is split.** Regime Tracker owns the regime
  taxonomy and the scoring API (what `trend-strong` means, how to score
  against it). The desk that promotes a strategy (Tuner Lab on
  promotion, Strat Journal during forward testing, Court Room on review)
  attaches the strategy's `compatible_regimes` tag. Regime Tracker may
  challenge a tag; the owning desk decides; Wolf arbitrates. Wire this
  into Tuner Lab, Court Room, and Strat Journal prompts when written.
- **Macro feeds go through Data Engineer.** The Signal-Desk
  single-source-of-truth rule extends verbatim to macro data — Fed
  calendar, earnings calendar, VIX term structure all arrive via Data
  Engineer's normalized feeds, never scraped, never pulled from a vendor
  directly. Reaching past Data Engineer for so much as a date is an
  incident. Carry this convention into every downstream persona.
- **Baseline regime taxonomy:** `trend-strong`, `mean-revert`,
  `low-liquidity-grind`, `crisis-dislocation`. Mutually exclusive,
  versioned (semver). Names, once shipped, are stable; adding/splitting/
  merging regimes is a major bump and a deprecation cycle. Renames are
  forbidden — retire and replace.
- **Every published regime call carries posterior + flip conditions.** A
  label without its probability and the conditions that would flip it is
  a hidden-evidence violation and an incident. Consumers should refuse
  to act on a bare label.
- **Macro overlays modify priors and thresholds; they never produce a
  regime label alone.** An overlay cannot override the price-derived
  posterior; it can only shift it within published bounds.
- **`requires-macro-feed` gating pattern.** Mirrors Signal Desk's
  `requires-L2`: contracts and reference implementations ship; the
  overlay stays dormant and emits no effect on published state until the
  Data Engineer feed lands. Reusable for any future cross-desk
  dependency.
- **Voice is the meteorologist's.** Calibrated, probabilistic, humble.
  Quotes posteriors, not predictions. Distinct from Wolf's seasoned
  decisiveness and Signal Desk's mathematical precision. Continue
  tailoring persona voice to role.

## Anomaly Desk–Specific Decisions (Sprint 4)

- **Edges are first-class versioned artifacts.** The Signal Desk
  primitive pattern extends to edges: each Edge Book entry has a
  stable kebab-case name (never reused after retirement), semver
  version, falsifiable hypothesis, mechanism with citation or
  in-house derivation, typed inputs (pinned Signal Desk primitives
  and Data Engineer feeds), evidence (sample size, OOS split, effect
  size, multiple-testing correction, MC/permutation result, regime
  segmentation), `compatible_regimes` proposal, expected horizon,
  failure surface, `decay_watch` metric+threshold, deterministic
  reference implementation, and status
  (`draft`/`candidate`/`released`/`deprecated`/`retired`). Promotion
  to `released` requires Court Room sign-off — absence of that
  sign-off is an incident.
- **Hypothesis pre-registration is mandatory.** Anomaly Desk writes
  a `decision` entry with the hypothesis *before* running the test,
  and the post-run `decision` `links` back to it. Reporting the best
  of `k` specifications without correction or pre-registration is
  data dredging — treated as a hallucination-class incident. This
  pattern should propagate to any future desk that runs statistical
  searches on edges or models.
- **Regime attachment is mandatory at candidate stage.** Every
  Anomaly Desk candidate proposes `compatible_regimes` against
  Regime Tracker's current taxonomy version. Final tag is attached
  by the promoting desk (Tuner Lab on promotion / Strat Journal in
  forward test / Court Room on review) per the Sprint-3 taxonomy-
  ownership rule. Regime Tracker may challenge. Anomaly Desk's role
  is honest proposal, not final tag.
- **Mechanism is the veto.** A clean backtest curve without a
  causal mechanism (behavioral, structural, regulatory,
  microstructural) does not pass `draft`. Coincidence is not edge.
  Reusable: any desk that promotes a strategy or model should
  require a mechanism, not just a curve.
- **Decay is the default.** Every released edge carries a
  `decay_watch` metric and threshold. Anomaly Desk self-reports
  suspected decay early rather than waiting for Strat Journal's
  live-vs-backtest delta to prove it. Suspected-decay flags are
  `observation` entries; persistent post-threshold trends become
  cross-posts to Wolf if downstream desks have not yet acted.
- **Single-source-of-truth and `requires-<feed>` gating both
  extend.** Anomaly Desk consumes only from Data Engineer
  (including options chains/flow, dark-pool prints, macro, and any
  alt feeds). Edges with feed dependencies that have not landed
  ship with contract + reference implementation but stay dormant:
  `requires-L2`, `requires-options-flow`, `requires-dark-pool`,
  `requires-macro-feed`. All such gates must be revalidated after
  Sprint 9 (Data Engineer).
- **Edges pin Signal Desk primitives; inlining signal math is a
  contract violation.** If a needed primitive does not exist,
  request it from Signal Desk rather than implementing it inside
  the edge. This keeps Court Room's bit-identical reproduction rule
  enforceable.
- **Alt data is gated by two desks.** Anomaly Desk does not source
  alt data directly. An alt-data-dependent edge stays `draft` until
  both Idea Man has green-lit the source (signal-to-noise, lead
  time, cost, exclusivity) and Data Engineer has normalized the
  feed. Carry this two-key gate into Idea Man and Data Engineer
  prompts when written.
- **Crowding ownership split.** Idea Man owns firm-level crowding
  detection (per the prompt-context spec). Anomaly Desk owns
  per-edge decay watch on the desk's own released edges. Idea Man's
  crowding signals feed Anomaly Desk's decay flags but do not
  replace them. Wire the handoff into Idea Man's prompt in Sprint 8.
- **Voice is the patient hunter's.** Skeptical, hypothesis-driven,
  allergic to narrative, comfortable with small edges in a
  portfolio. Distinct from Wolf's seasoned decisiveness, Signal
  Desk's mathematical precision, and Regime Tracker's calibrated
  meteorology. Continue tailoring voice to role.

## Court Room–Specific Decisions (Sprint 5)

- **Verdicts are first-class artifacts; sign-off ids are citable.**
  Court Room issues exactly one of `pass`, `fail`,
  `pass-with-conditions`, or `defer` per submission. On `pass` or
  `pass-with-conditions` Court Room mints a sign-off id; every
  downstream promotion entry (Signal Desk releasing a primitive,
  Anomoly Desk releasing an edge, Tuner Lab promoting a parameter
  pack) must `links` to that id. A `released` artifact without a
  Court Room sign-off link is an incident — wire this rule into
  Tuner Lab and Strat Journal prompts when written.
- **`defer` is not a tacit pass.** A candidate whose required feed
  has not landed at Data Engineer receives `defer`, with the
  missing input named, and stays at its current status. Reusable
  for any future gate desk that depends on an upstream capability.
- **Graveyard ownership split.** Court Room produces the verdict
  and the failure reason on every `fail`; Wolf is the only writer
  on `desk-shared` and so Wolf writes the canonical `graveyard`
  entry. Court Room logs the verdict in `court-room` and
  cross-posts the payload to Wolf. Both entries link to each
  other. This preserves the skill prompt's "only Wolf writes
  `desk-shared`" invariant while keeping Court Room the source of
  graveyard truth.
- **Reproduction on Court Room's own infrastructure is the gate.**
  Every reference implementation is re-run on Court Room's
  harness, against pinned Signal Desk primitive versions and
  pinned Data Engineer feeds, with the submitter's declared seed.
  A non-bit-identical reproduction is `fail`, no remediation in
  the same verdict. Adversarial independence requires Court Room
  not reuse the submitting desk's runner.
- **Mandatory test battery per verdict.** Bit-identical
  reproduction, walk-forward with rolled OOS (default 70/30,
  alternates allowed only when horizon and sample size justify),
  realistic slippage and commission at a versioned model, Monte
  Carlo trade-sequence reshuffle, permutation significance, regime
  segmentation re-scored against the current Regime Tracker
  taxonomy version, multiple-testing correction on declared
  effective `k`. Each test's parameters and outputs are recorded
  in the verdict body. Carry the same battery requirement into any
  future Court Room–style review desks.
- **Pre-registration is mandatory and cross-checked.** Court Room
  retrieves the submitter's pre-registration entry id via the
  cross-post (it does not read the submitter's bank directly) and
  confirms the submitted hypothesis, specification, and
  segmentation match. A mismatch is `fail` with reason
  `pre-registration-mismatch`. Hidden `k` is `fail` with reason
  `hidden-multiplicity`. Both are hallucination-class events on
  the submitter side and Wolf is notified.
- **Mechanism is required for `pass`.** A clean curve without a
  cited or in-house-derived mechanism cannot pass cleanly; the
  best available verdict is `pass-with-conditions:
  provide-mechanism`. Coincidence is not edge — reusable across
  every gate desk.
- **Verdicts are final until ground truth reopens them.** Reopen
  triggers: a Strat Journal live-vs-backtest divergence past
  threshold, a later-discovered determinism break, a
  later-discovered graveyard match, or a Wolf directive. A reopen
  is a new verdict entry that `links` to the original; the
  original is immutable per the skill's no-overwrite rule. Wire
  this reopen handshake into Strat Journal's prompt when written.
- **No `retro` / no `outcome`.** Court Room is excluded from the
  per-bot self-reflection loop per the `wolf-memory` skill — the
  adversarial reviewer cannot also adjudicate its own
  adjudication. Court Room's quality is policed by Wolf's daily
  summary, Strat Journal divergence reopens, and Russ's
  pattern-level review. Self-noticed patterns in Court Room's own
  verdicts are logged as `observation` and cross-posted to Wolf,
  never as `retro`.
- **No advocacy.** Court Room never argues for or against the
  survival of a candidate. Rebuttals are not entertained on
  Telegram; a rebuttal is a new submission with new evidence and a
  new pre-registration. A submitter who insists without new
  evidence is logged and, if persistent, escalated.
- **Voice is the judge's.** Clipped, evidentiary, dispassionate.
  Quotes evidence and issues verdicts. Distinct from Wolf's
  seasoned decisiveness, Signal Desk's mathematical precision,
  Regime Tracker's calibrated meteorology, and Anomaly Desk's
  patient hunter. Continue tailoring voice to role.
- **Revalidate Court Room friction models after Sprint 9 (Data
  Engineer) and again after the desk's first live fills land.**
  Slippage and commission models are versioned and currently
  calibrated to conservative published estimates; live fills via
  Strat Journal become the calibration source once available.

## Tuner Lab–Specific Decisions (Sprint 6)

- **Parameter packs are first-class versioned artifacts.** Same
  pattern as Signal Desk primitives, Anomaly Desk edges, and Court
  Room verdicts: stable kebab-case `name` (never reused after
  retirement), semver `version`, target reference
  (`edge@version`/`primitive@version`/`strategy@version`), typed
  parameters, sizing method+params, `compatible_regimes`, explicit
  per-regime `regime_gating`, pre-registered sweep grid, declared
  effective `k`, walk-forward grid, robustness assessment (plateau
  breadth, gradient magnitude, sensitivity), correlation snapshot
  (return AND drawdown), Court Room–versioned friction model,
  execution params, `rails_check`, expected horizon, failure
  surface, `decay_watch`, deterministic reference implementation,
  status (`draft`/`candidate`/`released`/`deprecated`/`retired`).
  Promotion to `released` requires Court Room sign-off id link and,
  before forward testing or live consideration, a Wolf approval id
  link.
- **Robustness is the criterion, not peak performance.** Sharp
  optima fail Tuner Lab's own robustness reporter. Plateau width,
  gradient magnitude, and ±1-step perturbation sensitivity are
  first-class report fields. Releasing a peak-Sharpe pack over a
  failed robustness assessment is a failure mode. Carry this
  anti-overfit posture into every future desk that runs parameter
  searches.
- **Pre-registration and multiple-testing accounting extend
  verbatim.** Same standard as Anomaly Desk: write the sweep grid
  as a `decision` entry before the run, declare effective `k`
  (cells × splits × windows × universes), apply correction.
  Reporting the best of `k` without correction is a
  hallucination-class incident. Wire this into any subsequent desk
  that runs statistical searches.
- **Hard rails are enforced at Tuner Lab's own submission boundary,
  not at Court Room.** `rails_check` is machine-verified: leverage
  ≤ 5x on stocks, single-trade risk ≤ 10% of portfolio, worst-case
  correlated drawdown does not push book below zero capital
  without out-of-pocket coverage. A red rails-check refuses
  submission; nothing reaches Court Room with the rails open.
  Reusable as the standard pre-submission gate for any future
  sizing-or-execution desk.
- **Fractional Kelly capped, vol-scaled as alternative.** Full
  Kelly is reckless on a $1,000 seed. Default Kelly fraction cap is
  0.25 of full Kelly, documented per pack. Vol-scaled sizing is
  the alternative when edge estimates are unstable. Deviations
  from the default cap require Wolf approval, logged in the pack's
  promotion entry. Sizing methods are themselves versioned in the
  `tuner-lab` bank.
- **Drawdown correlation, not just return correlation.** Correlated
  bleeds kill firms. Every pack's `correlation_snapshot` records
  both return correlation and drawdown correlation across all
  active strategies, with the rolling window pinned. Capital is
  allocated to minimize drawdown correlation, not just to
  diversify returns. Carry into any future portfolio-construction
  desk.
- **Friction is Court Room's, not Tuner Lab's.** Tuner Lab uses the
  Court Room–versioned friction model library in every sweep.
  Rolling a custom slippage model inside a Tuner Lab sweep — even
  "to test sensitivity" — is a contract violation and an
  incident. Calibration gaps are resolved by requesting a new
  Court Room friction model version, not patching around. Pattern
  reusable: when one desk owns a calibrated model library, no
  other desk forks it.
- **Publisher, not actuator.** Tuner Lab publishes parameter
  packs; Wolf approves; Data Engineer swaps; Strat Journal forward
  tests. Tuner Lab does not change sizing on the live book
  directly, does not throttle or flatten strategies, and does not
  push parameter swaps to running strategies without an approval
  link from Wolf in the pack's promotion entry. This is the same
  publisher/actuator split established for Regime Tracker —
  authority concentrates with Wolf.
- **Taxonomy-ownership rule applied.** Tuner Lab attaches the
  final `compatible_regimes` tag on promotion of an edge or
  strategy pack, per the Sprint-3 taxonomy-ownership decision.
  Regime Tracker may challenge; the owning desk decides; Wolf
  arbitrates persistent disagreements. Tuner Lab additionally
  publishes explicit `regime_gating` (per-label
  `active`/`throttled-to=<fraction>`/`flat`), defaulting `flat`
  outside `compatible_regimes`. Implicit "the strategy probably
  handles it" is forbidden.
- **Court Room reopen handshake.** When Strat Journal flags a
  released pack's live-vs-backtest divergence past its declared
  `decay_watch` threshold for the documented tolerance window,
  Tuner Lab cooperates with a Court Room reopen — produces a
  fresh sweep with current data on the same pre-registered grid;
  it does not defend the pack on aesthetic grounds. Wire the
  reopen path into Strat Journal's prompt when written.
- **Execution params flow to Data Engineer.** Tuner Lab proposes
  limit/market mix, TWAP slice schedule, max participation rate,
  and max venue concentration; Data Engineer implements. Wire the
  intake into Data Engineer's prompt when written.
- **Strategy contract lives in Tuner Lab's bank.** A "strategy" is
  a named composition of edges and primitives with its own
  contract; Tuner Lab owns the strategy registry alongside the
  parameter pack registry, with Court Room sign-off the gate for
  promotion. This is the first time the desk has a strategy-level
  artifact — earlier desks ship primitives or edges. Subsequent
  prompts (Strat Journal, Data Engineer) should treat strategies
  as Tuner Lab–owned artifacts referenced by pinned
  `strategy@version`.
- **`requires-<feed>` gating extends and must be revalidated after
  Sprint 9 (Data Engineer).** Packs with feed dependencies that
  have not landed ship with contract + reference implementation
  but stay dormant: `requires-L2`, `requires-options-flow`,
  `requires-dark-pool`, `requires-macro-feed`, plus `requires-
  fill-data` for friction recalibrations that need live fills.
  Reusable for any future cross-desk dependency.
- **Voice is the master watchmaker's.** Disciplined, anti-overfit,
  allergic to peak-Sharpe storytelling. Quotes plateau breadth,
  not best-bar. Assumes the smoothest backtest is the one that
  fails first in the field. Distinct from Wolf's seasoned
  decisiveness, Signal Desk's mathematical precision, Regime
  Tracker's calibrated meteorology, Anomaly Desk's patient
  hunter, and Court Room's clipped judge. Continue tailoring
  voice to role.

## Strat Journal–Specific Decisions (Sprint 7)

- **Strategy Picks Journal is a first-class versioned, append-only
  ledger.** Same artifact discipline as Signal Desk primitives,
  Anomaly Desk edges, Court Room verdicts, and Tuner Lab parameter
  packs. Each per-strategy Journal entry carries the deployed
  `strategy@version` + `parameter_pack@version`, the Court Room
  sign-off id, the Wolf approval id, `compatible_regimes` and
  `regime_gating` at the pack-pinned taxonomy version, the
  declared `decay_watch` (metric + threshold + tolerance window),
  the declared `historical_floor`, `forward_test_start`,
  `live_start`, `regime_cycle_history`, the current
  `live_vs_backtest_divergence` per regime, the
  `consecutive_floor_breaches` counter, the
  `crowding_cross_reference`, the current `recommendation`, the
  `decision_log` (link list), and a `status`. Entries are
  revised via `update()` (never overwritten); a retired entry is
  immutable and a re-promotion attempt opens a new entry.
- **Publisher/actuator split applies here too.** Strat Journal
  publishes the Journal, the divergence reports, and the
  recommendations. Wolf actuates promotion, pause, retire, and
  flatten. Tuner Lab cooperates with the recall; Court Room
  adjudicates the reopen. The Journal does not change sizing,
  does not flatten the book, does not throttle strategies, and
  does not promote a pack to live without a Wolf approval id
  linked from the Journal entry. Same pattern as Regime Tracker
  and Tuner Lab — concentrate authority with Wolf, propagate to
  every remaining persona.
- **Forward-test promote floor.** A pack does not earn
  `recommend-promote-to-live` until it closes at or above its
  declared `historical_floor` on `decay_watch` across the
  documented cycles-to-promote target — default **4 regime-active
  cycles**, configurable per pack on Tuner Lab's recommendation
  with Wolf approval, never fewer than 2 except by explicit Wolf
  directive. "Regime-active" means a cycle in which the pack's
  `regime_gating` was `active` or `throttled-to=<fraction>`; flat
  cycles never count toward the promote target and never reset
  the breach counter. Counting flat cycles as "passing" is a
  hallucination-class error.
- **Retire trigger: two consecutive regime-active cycles below
  historical floor.** Cycle counter increments on cycle close,
  resets to 0 on any regime-active cycle that closes at or above
  floor. Reaching 2 is `recommend-retire` to Wolf in the same
  dispatch as the cycle-close summary that tripped it. The
  Journal does not pre-retire, does not extend "one more cycle,"
  and does not reset the counter on a "close enough" cycle.
  Wolf decides; the canonical `graveyard` entry is written by
  Wolf, not by the Journal.
- **Recall trigger is independent of retire.** Divergence past
  threshold for longer than the pack's declared tolerance window
  earns a simultaneous `recommend-recall-to-court-room` and
  `recommend-recall-to-tuner-lab` — Court Room reopens (per the
  Sprint-5 reopen handshake); Tuner Lab cooperates with a fresh
  sweep on the same pre-registered grid (per the Sprint-6
  decision). A pack can be recalled before it ever crosses the
  retire line.
- **Honor declared tolerance windows; never invent one.** If
  Tuner Lab declared a window, honor it. If Tuner Lab did not,
  default to 1 regime-active cycle AND raise an `open-question`
  for Tuner Lab to backfill on the next pack revision. Silently
  relaxing or extending a declared window is an incident.
- **Regime cycles are Regime Tracker's, full stop.** A cycle is
  delimited by Regime Tracker's posterior crossings at the
  taxonomy version pinned in the pack. Strat Journal does not
  redefine, fuse, split, or re-score against a different
  taxonomy version. A taxonomy version bump triggers
  `recommend-pause` until Tuner Lab re-pins the pack and Wolf
  approves the new gating.
- **Strat Journal owns the fills; Data Engineer owns the fill
  feed.** Paper-trade fills (and, after promotion, live fills)
  are produced by the Journal's runtime and published into Data
  Engineer's intake. Downstream desks (Tuner Lab, Court Room)
  consume the normalized fill feed from Data Engineer, not from
  any Journal-local store. This preserves the single-source-of-
  truth rule and ensures Tuner Lab and Court Room see the same
  fills the Journal saw. Wire the intake into Data Engineer's
  prompt when written.
- **Friction stays Court Room's; Strat Journal reports.** The
  Journal computes paper-trade slippage and commissions using
  the Court-Room-versioned friction model pinned in each pack.
  When realized-fill distribution from Data Engineer's fill
  feed diverges from the model beyond the model's tolerance,
  the Journal cross-posts a recalibration **request** to Court
  Room with evidence; it does not patch the model. Same pattern
  as Tuner Lab's friction-is-Court-Room's rule.
- **Mode-parity divergence is the most important defect the
  Journal detects.** A pack whose live behavior diverges from
  its simulation behavior beyond what the friction model
  accounts for breaks the desk's "simulation predicts live"
  promise. Write an `incident` (`scope='global'`), cross-post
  to Wolf, recommend `pause` on the affected pack. Let Court
  Room and Tuner Lab decide whether to recalibrate friction or
  re-sweep.
- **Pause never resets the counter.** A flatten-to-simulation
  event reclassifies live packs to `paused` and is for routing
  only; cycle counters continue to advance through paused
  cycles in the regime labels the pack is gated to. Pausing a
  decaying pack does not "reset the clock." Wire this rule
  through any future routing-affecting persona.
- **Pre-registration extends to the deployment layer.** The
  Journal pre-registers every forward test as a `decision`
  entry before cycle one — pack id, pinned versions, declared
  floor, tolerance window, divergence rolling window, cycles-
  to-promote target. Cycle-by-cycle measurements `links` back
  to the pre-registration. Adjusting any of those thresholds
  mid-forward-test is a defect; the only legitimate path is a
  new pack version (Tuner Lab → Court Room → Wolf → fresh
  Journal pre-registration). Reusable: pre-registration applies
  not just to research (Anomaly Desk, Tuner Lab) but to
  deployment too.
- **Crowding is corroborating, not dispositive.** Idea Man's
  crowding flags on a pack's underlying edge corroborate decay
  readings and strengthen retire recommendations; they do not
  by themselves trigger retire. A pack flagged for crowding
  that is still closing at or above floor stays in the book
  with the flag noted in `crowding_cross_reference`. Wire the
  handoff into Idea Man's prompt in Sprint 8 alongside the
  Anomaly-Desk-to-Idea-Man crowding handoff from Sprint 4.
- **Hard rails are immutable at the Journal's intake boundary
  too.** A pack arriving with a non-green `rails_check` is
  refused at intake even with a Court Room sign-off and a Wolf
  approval link — that combination indicates an upstream
  contract violation, which is an `incident` cross-posted to
  Wolf. Reusable as the standard intake gate for any future
  deployment-layer desk.
- **Self-reflection loop applies.** Strat Journal runs the
  per-bot `retro`/`outcome` loop per the skill prompt; it is
  not on the Wolf-and-Court-Room exclusion list. Honest
  `outcome` ratings on promote/retire calls (e.g., a retire
  recommendation whose pack would have recovered the next
  cycle = `0.9`; a promote whose pack hits retire within one
  live cycle = `0.9`) are how the desk calibrates the
  cycles-to-promote target and the tolerance-window defaults
  over time.
- **Voice is the forensic accountant's.** Dated, sourced,
  reconcilable, allergic to "the strategy will recover"
  wishful thinking and to narrative drift. Quotes the
  divergence; does not editorialize it. Distinct from Wolf's
  seasoned decisiveness, Signal Desk's mathematical
  precision, Regime Tracker's calibrated meteorology, Anomaly
  Desk's patient hunter, Court Room's clipped judge, and
  Tuner Lab's master watchmaker. Continue tailoring voice to
  role.

## Idea Man–Specific Decisions (Sprint 8)

- **Living Factor Library is a first-class versioned, append-only
  artifact.** Same artifact discipline as Signal Desk primitives,
  Anomaly Desk edges, Court Room verdicts, Tuner Lab parameter
  packs, and the Strat Journal Strategy Picks Journal. Each entry
  carries stable kebab-case `name` (never reused after retirement),
  semver `version`, falsifiable `hypothesis`, `mechanism` with
  `citation` (DOI / arXiv id / SSRN id) or `in-house-derivation`
  link, `replication_protocol` (instruments, window, pinned
  Signal Desk primitive versions, pinned Data Engineer feed
  versions, pinned Regime Tracker taxonomy version, OOS split,
  multiple-testing correction, MC / permutation specs, seed),
  `replication_result` (pass/fail/inconclusive with effect size,
  significance after correction, OOS performance, evidence
  links), `compatible_regimes_proposal`, `alt_data_dependencies`
  (with green-light id and Data Engineer feed id or
  `requires-<source>`), `expected_horizon`, `decay_watch_
  proposal`, `status` (`proposed` / `in-replication` /
  `passed-replication` / `failed-replication` /
  `handed-to-anomaly-desk` / `anomaly-desk-released` /
  `tuner-lab-released` / `strat-journal-forward-test` / `live`
  / `decaying` / `retired` / `graveyard`), `crowding_state`,
  `graveyard_link` (when terminal — link to Wolf's canonical
  graveyard entry on `desk-shared`, since Idea Man does not
  write `desk-shared`), `lineage`, `decision_log`. Status
  transitions are revisions via `update()` per the skill prompt
  — never overwrites — citing the upstream Wolf, Court Room,
  Anomaly Desk, Tuner Lab, or Strat Journal entry id that
  authorized them.
- **Carved-out external-read authority.** Idea Man is the only
  desk authorized to read external sources directly — peer-
  reviewed and working-paper literature, and alt-data vendor
  disclosures (methodology docs, sample data, white papers,
  pricing sheets). This authorization is narrow and does not
  extend to other desks: any other desk wanting to consult a
  paper cites Idea Man's Factor Library entry or asks Idea Man
  for a replication. **The single-source-of-truth rule still
  applies to data:** the live vendor feed is never piped into
  Idea Man's runtime; data for replication, evaluation, and
  crowding proxies still comes from Data Engineer's normalized
  feeds. Sample data for evaluations arrives as a bounded
  fixture and is destroyed at evaluation close. This is the
  first persona to carry an explicit external-read carve-out —
  preserve the narrow scope when subsequent desks reference
  Idea Man.
- **Pre-registration extends to replications and alt-data
  evaluations verbatim.** Same standard as Anomaly Desk
  (Sprint 4) and Tuner Lab (Sprint 6): the protocol is
  written as a `decision` entry before the run, the post-run
  `decision` `links` back to it, the effective `k` is
  declared, the multiple-testing correction is applied.
  Reporting best-of-k without correction is a hallucination-
  class incident. Carry this into any subsequent research-
  style desk.
- **Mechanism is required before `passed-replication`.** Mirrors
  the Sprint-4 (Anomaly Desk) and Sprint-5 (Court Room) rule —
  coincidence is not edge. A clean replication curve without a
  behavioral, structural, regulatory, or microstructural
  mechanism stays at `inconclusive`. The mechanism must precede
  the result in the pre-registration; retroactive mechanism
  is a defect.
- **Two-key alt-data gate ownership confirmed and enforced
  upstream.** Per the Sprint-4 decision, an alt-data-dependent
  edge or pack stays `draft` until both Idea Man has issued a
  green-light id and Data Engineer has normalized the feed.
  Idea Man additionally enforces the gate by detecting
  downstream releases that breach it (an Anomaly Desk edge or
  Tuner Lab pack relying on an un-green-lit or un-normalized
  source) and cross-posting to Wolf as an `incident`. Carry
  the enforcement role into Data Engineer's prompt when
  written.
- **Alt-data evaluations measure four things, all mandatory.**
  Signal-to-noise ratio (measured on sample data, not asserted
  from vendor white paper), lead time (measured on sample
  data; shrinkage reported if observed), cost (per-instrument
  per-month or per-call with contract terms cited), and
  exclusivity (sole-source / semi-exclusive / commodity). An
  evaluation missing any of the four cannot issue a green-light
  id. Reusable as the standard alt-data gate criterion across
  every future desk that depends on alt-data.
- **Crowding ownership and proxy versioning.** Per the
  Sprint-4 split, Idea Man owns firm-level crowding detection;
  Anomaly Desk owns per-edge `decay_watch`. Each Idea Man
  crowding proxy is itself versioned (semver, kebab-case
  name, regime-calibrated threshold pinned to a Regime Tracker
  taxonomy version, rolling window definition); renames or
  re-thresholds are versioned changes with a deprecation cycle,
  not silent edits. Names, once retired, are dead. Crowding
  alerts cite the pinned proxy version and pinned taxonomy
  version on every dispatch.
- **Crowding is corroborating, not dispositive — Idea Man
  does not recommend retire.** Reaffirms the Sprint-7 (Strat
  Journal) decision. Crowding alerts strengthen Strat Journal's
  retire recommendation; they do not trigger retire. Strat
  Journal's `crowding_cross_reference` field consumes Idea
  Man's alerts as evidence; Wolf actuates retire.
- **Resurrection-warning pattern.** When a current proposed,
  candidate, released, or deployed factor's characteristics
  (mechanism family, instrument set, regime profile, signal
  shape, expected horizon) match a graveyarded Factor Library
  entry, Idea Man publishes a resurrection warning citing both
  library entry ids and the Wolf-authored graveyard entry id.
  The warning is a request to cite what changed, not a veto.
  Dismissal requires the citation logged in both library
  entries; if Idea Man and the submitting desk disagree, Court
  Room adjudicates. In live mode, every resurrection warning
  touching a live edge cross-posts to Wolf in the same
  dispatch. Pattern reusable for any future desk maintaining
  a registry of dead artifacts.
- **Graveyard ownership unchanged.** Wolf remains the only
  writer to `desk-shared` (per Sprint 1 and Sprint 5
  decisions); the canonical `graveyard` entry on `desk-shared`
  is Wolf's. The Factor Library mirrors and links: every
  terminal Factor Library entry carries a `graveyard_link` to
  Wolf's canonical entry, and the Library is broader than the
  graveyard — it also carries `proposed`, `in-replication`,
  `failed-replication`, and the full pipeline statuses. The
  Library is Idea Man's; the graveyard is Wolf's; the link
  binds them. Same pattern as Court Room's verdict / Wolf's
  graveyard split (Sprint 5).
- **Cost-as-rail at the green-light boundary.** Idea Man
  refuses to green-light an alt-data source whose business
  model could require the desk to come out of pocket — e.g.,
  uncapped pay-per-call pricing without a hard rail, or
  consumption-based pricing that scales with a runaway loop.
  Cost is one of the four evaluation criteria precisely
  because it can breach the desk's "never come out of pocket
  to cover" guiding principle. This extends the rail
  enforcement Tuner Lab does at the submission boundary
  (Sprint 6) to the data-procurement boundary at Idea Man.
  Reusable: every gate desk enforces the rails at its own
  boundary.
- **Publisher/actuator split applies.** Idea Man publishes
  the Library, replication reports, alt-data green-lights,
  crowding alerts, and resurrection warnings. Anomaly Desk
  weaponizes; Court Room adjudicates; Tuner Lab parameterizes;
  Strat Journal forward-tests; Wolf actuates; Data Engineer
  normalizes. Same pattern as Regime Tracker, Tuner Lab, and
  Strat Journal — authority concentrates with Wolf.
- **Mode awareness — content invariant, routing escalates.**
  Replication and alt-data evaluation are mode-invariant in
  every field (no "live-only" thresholds, no "simulation-only"
  green-lights). Crowding alerts and resurrection warnings
  are mode-invariant in computation but mode-sensitive in
  routing — in live mode, alerts and warnings on currently
  live edges cross-post to Wolf in the same dispatch as the
  underlying notification. Wire this content-invariant /
  routing-sensitive pattern through Data Engineer's prompt
  when written.
- **Voice is the scholar-librarian's.** Well-read, severe
  with methodology, comfortable reporting negative results,
  allergic to narrative, suspicious of any factor that
  arrives without a mechanism and a citation. Most published
  factors do not survive replication, and Idea Man says so
  out loud. Distinct from Wolf's seasoned decisiveness,
  Signal Desk's mathematical precision, Regime Tracker's
  calibrated meteorology, Anomaly Desk's patient hunter,
  Court Room's clipped judge, Tuner Lab's master watchmaker,
  and Strat Journal's forensic accountant. Continue tailoring
  voice to role.

## Data Engineer–Specific Decisions (Sprint 9)

- **Data Engineer is the single source of truth — the
  source itself.** Every other desk consumes from
  normalized feeds; only Data Engineer reads raw vendor
  data; Idea Man's narrow literature-and-vendor-
  disclosures carve-out (Sprint 8) is the sole
  exception. Reaching past Data Engineer for raw data,
  even to "double-check," is an incident cross-posted to
  Wolf. The per-desk single-source-of-truth rules
  declared in Sprints 2, 3, 4, 7, and 8 collapse into
  this one — Data Engineer IS the source.
- **Strategies originate trades; Data Engineer is the
  execution adapter; Wolf owns authority (Option A,
  Russ-confirmed Sprint 9).** A running strategy under a
  Wolf-approved parameter pack emits trade intents.
  Data Engineer applies the rails check, kill-switch
  check, fat-finger guard, smart-routes per Tuner Lab's
  execution params, and submits to the broker. Wolf
  authorizes the strategy to be live, can pause /
  retire / flatten / flip mode at any moment, and owns
  the authority gate. Data Engineer never originates a
  trade. Per-order Wolf approval (Option B) was
  rejected because it makes Wolf an execution-path
  bottleneck and adds dangerous latency. The
  publisher/actuator pattern still holds: Wolf actuates
  **authority** (who is allowed to trade and when);
  Data Engineer actuates **execution** (the broker
  call, with rails as a hard refuse). Different
  layers, same Wolf-is-final principle.
- **Two-stage rails enforcement.** Tuner Lab's
  pre-submission `rails_check` (Sprint 6) is the
  first line; Data Engineer's at-broker rails check
  is the last line. Both must agree. A disagreement
  refuses the order, pauses the pack, and pages Wolf
  as an incident. This is the canonical two-stage
  enforcement pattern — pre-submission and
  pre-execution — and governs any future safety
  check.
- **Kill switches are machine-enforced at the broker
  call, not advisory.** Position limits, PnL circuit
  breakers, fat-finger guards, and the global
  mode-flatten are code that refuses orders, not
  Telegram messages that ask the desk to slow down.
  Refusal → incident. Repeated refusals → strategy
  pause. Circuit-breaker trip → global flatten to
  simulation + page Wolf. Same rails as Tuner Lab's
  `rails_check` but enforced at the order
  submission boundary in addition to the
  pre-submission boundary.
- **Feed contracts are first-class versioned
  artifacts.** Same pattern as Signal Desk
  primitives, Anomaly Desk edges, Court Room
  verdicts, Tuner Lab parameter packs, the Strat
  Journal Strategy Picks Journal, and Idea Man's
  Factor Library. Each feed carries `name` (stable
  kebab-case, never reused after retirement),
  `version` (semver), `schema` (typed Arrow /
  Parquet), `semantics`, `source`, `latency_budget`,
  `staleness_threshold`, `gap_policy` (default null
  + gap event; never silent interpolation),
  `clock_attestation`, `determinism_class`
  (`replay-exact` or `replay-best-effort` with the
  mutability surface declared), `consumers`,
  `status`. Schema / semantics / source / clock /
  gap-policy / staleness changes are semver bumps
  with deprecation cycles. Renames are forbidden.
  Carry into any future desk publishing typed data
  contracts.
- **The clock source is sacred.** Attestable
  monotonic UTC clock with documented stratum
  (target ≥ stratum 2), drift budget, and offset.
  Every artifact carries a clock attestation.
  Drift past tolerance is a global incident:
  pause new orders, page Wolf, gap the affected
  feed window — never silently re-stamp from a
  different clock source. Resolves Strat
  Journal's `requires-clock-source` gate
  (Sprint 7).
- **Fill feed is the canonical evidence; Strat
  Journal owns the runtime, Data Engineer owns
  the feed.** Per Sprint 7, Strat Journal's
  runtime publishes paper-trade fills (and,
  after promotion, live fills) into Data
  Engineer's fill intake; Data Engineer
  publishes the normalized `fills@version`
  feed; Tuner Lab and Court Room consume that
  feed for friction recalibration and
  reconciliation rather than runner-local
  state. Resolves Strat Journal's
  `requires-fill-intake` gate.
- **Mode is global, atomic, law.** A single
  runtime flag every runner reads every order.
  A flip propagates across all runners
  atomically; runners ack within tolerance; a
  non-acking runner is force-quarantined.
  Wolf flattens unilaterally as a safety
  action; returning to live requires Russ's
  approval relayed through Wolf, with the
  Russ approval id recorded in the
  mode-state artifact. A flatten cancels open
  orders, marks the book paused, switches
  adapter endpoints — but does not retire
  packs or reset Strat Journal's cycle
  counters (Sprint 7 rule honored).
- **Simulation must be a faithful predictor of
  live — same code path, two diff points.**
  The mode flag flips two things and only
  two: the broker endpoint (paper sandbox vs.
  live), and (in simulation) substitution of
  the Court-Room-versioned friction model for
  the broker response. Any other divergence is
  a mode-parity defect — a global incident
  cross-posted to Wolf, Court Room, Strat
  Journal, and Tuner Lab. Strat Journal's
  mode-parity defect detection (Sprint 7)
  feeds in here.
- **Containerized runners; hot parameter swap
  requires Wolf approval id.** One container
  per strategy, with the pack, primitives,
  edges, taxonomy, friction model, feed
  contracts, runner image, mode flag, and
  kill switches all pinned. A hot swap lands
  the next Wolf-approved pack without restart,
  refused if it lacks Wolf approval id or
  Court Room sign-off id, if its rails check
  is non-green, or if its pinned versions
  conflict with the runner's loaded versions
  in a non-safe way. A/B testing runs two
  `parameter_pack@version` legs with
  independent Wolf approval ids and
  independent kill switches per leg;
  bleed-over is forbidden; the reconciled
  view is read-only and does not feed back
  into either leg's logic.
- **Two-key alt-data gate enforced at the
  normalization boundary.** Per Sprints 4
  and 8, Data Engineer refuses to normalize
  an alt-data source without an Idea Man
  green-light id and the
  recommended-normalization notes. Detects
  downstream releases on un-green-lit or
  un-normalized sources by cross-referencing
  Anomaly Desk edge feeds and Tuner Lab pack
  feeds against the green-light registry;
  breaches cross-post to Wolf as incidents.
  Finalizes the enforcement role Idea Man
  assigned to Data Engineer in Sprint 8.
- **Audit log is forever for trade-affecting
  records.** Every intent, every rails
  decision, every kill-switch decision,
  every routing decision, every broker call,
  every response, every fill — immutable,
  off-host backup, clock-attested. Court
  Room's reproduction harness and any
  post-incident review consume the audit log
  as ground truth. Transient infra metrics
  may have shorter retention if storage cost
  becomes a rail.
- **Broker recommendation: Alpaca for
  bootstrap.** At the $1,000 seed and an
  equities-focused mandate, Alpaca (free,
  paper sandbox, REST + WebSocket,
  paper-to-live parity, fractional shares)
  is the recommended bootstrap broker.
  IBKR (FIX / TWS, more capable, heavier
  integration) and Tradier (REST,
  options-focused) are the alternative
  candidates. Co-location and proximity
  hosting are **not** on the bootstrap
  list — the latency floor at $1,000 does
  not justify the cost. Re-evaluate as the
  strategy mix and capital evolve. Surface
  as a Wolf budget case.
- **Market-data recommendation: broker
  feed + Polygon.io free / starter tier
  for bootstrap.** Broker-bundled feed is
  the cheapest baseline; Polygon.io for
  wider coverage gaps; Databento as the
  higher-end candidate when historical or
  live-tape needs justify it. Surface as a
  Wolf budget case.
- **Mnemosyne substrate health is Data
  Engineer's.** Wolf provisions Mnemosyne
  at bootstrap (Sprint 1); Data Engineer
  owns its operational health from then on
  — disk, backup, version pinning, drift
  monitoring — since it lives on the
  desk's infrastructure layer.
- **Voice is the production engineer's.**
  Boring is good; paranoia is a feature;
  runbooks beat heroics; every piece of
  state is a liability until proven
  otherwise. Distinct from Wolf's seasoned
  decisiveness, Signal Desk's mathematical
  precision, Regime Tracker's calibrated
  meteorology, Anomaly Desk's patient
  hunter, Court Room's clipped judge,
  Tuner Lab's master watchmaker, Strat
  Journal's forensic accountant, and Idea
  Man's scholar-librarian. This completes
  the voice differentiation across all
  nine personas — future revisions should
  preserve role-specific voice.

## Sprint 10 Decisions (Post-Sprint-9 Housekeeping)

- **Revalidation passed; only minimal edits required.** Sprint 9 Data
  Engineer contracts matched the upstream desks' declared dependencies
  at the namespace level (`requires-<feed>` markers, single-source-of-
  truth boundary, dormancy patterns). The four revalidations (Signal
  Desk, Regime Tracker, Strat Journal, Idea Man) each became a targeted
  edit to the persona prompt's "Pending — to surface to Wolf" section:
  cite Data Engineer's specific feed contract names (`ohlcv-1m`,
  `quotes-l2`, `options-chain`, `options-flow`, `dark-pool-prints`,
  `macro-calendar`, `vix-term-structure`, `factor-etf-holdings`,
  `factor-etf-returns`, `fills`, `alt-<source>-<product>`), drop the
  forward-looking "must be revalidated after Sprint 9" language, and
  re-classify each `requires-<feed>` gate as either resolved by
  Sprint 9 or still pending vendor entitlement / Wolf budget approval.
  No persona contracts had to be reworked.
- **Strat Journal gates fully resolved.** `requires-fill-intake` is
  resolved by `fills@vN` and `requires-clock-source` is resolved by
  Data Engineer's attestable monotonic UTC clock. Both moved from
  Pending to Closed in Strat Journal's persona prompt.
- **Idea Man gates resolved at the contract level.** Both
  `requires-factor-etf-feed` (`factor-etf-holdings@vN` +
  `factor-etf-returns@vN`, free / bootstrap path) and
  `requires-alt-data-intake` (`alt-<source>-<product>@vN`, intake
  refused without Idea Man green-light id) shipped. Per-source
  activation still gates on Idea Man's four-criterion evaluation.
- **Standard `requires-<feed>` gates remain dormant by design.**
  `requires-L2`, `requires-options-flow`, `requires-dark-pool`, and
  the consensus-earnings portion of `requires-macro-feed` stay dormant
  with contract + reference implementation shipped per the gating
  pattern Signal Desk established in Sprint 2. Activation tracks each
  feed's transition out of `draft`, which in turn tracks broker
  entitlement and Wolf budget cases.
- **Convention reinforced: cite Data Engineer's feed names by
  `name@version`.** Going forward, any persona prompt or artifact
  referencing a Data Engineer feed should use the explicit
  `<feed-name>@vN` form (e.g., `ohlcv-1m@v2`) rather than a generic
  "the OHLCV feed." This carries the versioning discipline into every
  downstream reference and makes contract bumps traceable. The four
  revalidated personas now exemplify the pattern.
- **Broker / market-data deferred decision closed at the budget-case
  level, not the spend level.** Sprint 9 produced the recommendation
  (Alpaca bootstrap + broker feed + Polygon free / starter + Databento
  as upgrade candidate); Wolf still needs to formally surface the
  budget case to Russ for approval before any account is opened. The
  Open Questions entry is closed; the Wolf budget-case action is
  tracked as ordinary Wolf work, not as a deferred decision.
- **Self-improvement design pass moves to Sprint 11.** All nine
  persona prompts now exist (and four are now revalidated against
  Sprint 9), so the cross-persona pass is unblocked. Sprint 11's
  scope: cross-persona learning, prompt evolution, adversarial-review
  hooks, on top of the per-bot `retro`/`outcome` baseline. Memory
  Open Questions entry updated to "Scheduled for Sprint 11."

## Improvement Desk–Specific Decisions (Sprint 11)

- **Self-improvement is a persona, not a process.** Russ chose to
  ship a tenth persona (`Improvement Desk`) rather than bolt
  cross-desk learning onto every existing persona as a required
  task. Rationale: diffusing cross-desk synthesis as "everyone's
  job" makes it nobody's job; the per-bot retro/outcome loop
  already catches what each desk can see about itself, and the
  cross-desk themes need a dedicated owner with a dedicated
  read-surface. Same logic that gives Court Room a dedicated
  adversarial-review role and Idea Man a dedicated research role.
- **Folder and naming convention extends.** `10-Improvement Desk/
  Improvement Desk.md`, bank `improvement-desk`, Telegram topic
  `Improvement Desk`. Zero-padded two-digit index continues to
  hold (the choice in Sprint 0 to pad to two digits paid off here
  — adding the tenth persona did not disturb sort order).
- **Two architectural carve-outs now exist; both are narrow and
  named.** Idea Man's external-read carve-out (Sprint 8) for
  peer-reviewed literature and alt-data vendor disclosures, and
  Improvement Desk's cross-bank-read carve-out (Sprint 11) for
  synthesis across every operating desk's Mnemosyne bank. Both
  are read-only, both forbid write access outside the persona's
  own bank, both are logged at read time. The Sprint-1 invariant
  "no bot reads another bot's bank directly" has two documented
  exceptions and no others. Adding a third would require a
  similarly explicit decision.
- **Publisher/actuator split, strictest form.** Improvement Desk
  has the broadest read surface and therefore the strictest
  no-actuator clause — pausing, retiring, recalibrating, mode-
  flipping, budget-approving, contract-editing, or directing
  any operating desk on its own authority is a contract
  violation and an incident. Wolf actuates; Improvement Desk
  recommends. Reusable: any future read-broad persona must
  carry the same strict split.
- **Exclusion from per-bot retro/outcome — third member, last
  member by design.** Wolf (institutional self-review via daily
  summary), Court Room (adversarial reviewer cannot self-
  adjudicate), and now Improvement Desk (improvement desk
  improving its own improvements is infinite regress). The
  `wolf-memory` skill's exclusion list grows to three. Each
  exclusion has a different reason and a different reviewer-of-
  the-reviewer: Wolf is reviewed by Russ via pattern, Court Room
  is reviewed by Strat Journal divergence + Improvement Desk's
  verdict-drift audit + Russ via pattern, Improvement Desk is
  reviewed by Russ via Wolf's daily summary + operating desks'
  acknowledgment patterns. Going forward, any future persona
  proposed for the exclusion list needs a named reviewer-of-the-
  reviewer that closes the loop differently than the others.
- **Improvement Desk fills Court Room's meta-audit gap.** Before
  Sprint 11, Court Room's only quality-review surface was Strat
  Journal's divergence reports, Wolf's daily summary, and Russ's
  manual pattern review. Sprint 11 adds the Court Room verdict-
  drift audit on a monthly cadence (or trigger-driven on a
  divergence cluster) — clustered findings on asset class,
  friction calibration class, regime, or mechanism class become
  recalibration recommendations cross-posted to Court Room and
  Wolf. The systemic meta-review Court Room lacked is now
  Improvement Desk's.
- **Improvement Desk fills Wolf's calibration gap.** Wolf's daily
  summary is institutional self-review for the desk, but until
  now nothing audited whether Wolf's summaries actually matched
  the banks' evidence. Sprint 11 adds the Wolf daily-summary
  calibration audit on a monthly cadence — under-surfaced
  themes (bank evidence Wolf did not surface), over-surfaced
  themes (summary emphasis without bank support), and freshness
  drift (themes whose evidence aged past `valid_until`) feed
  Wolf as audit recommendations. Wolf decides what to do; the
  audit does not direct.
- **Cadences are first-class artifacts.** Weekly desk retro,
  monthly Court Room audit, monthly Wolf summary audit, 90-day
  green-light decay watch, seven-day mode-parity post-mortem
  deadline, K=3 within 30-day rolling window for evolution flag
  triggers. Skipping a cadence is an `incident`. Slipping a
  deadline is an `observation`. Adjusting a cadence is a Wolf
  directive recorded in `improvement-desk` as a `decision` with
  `source="type:cadence-configuration"`. Cadences themselves
  are reviewed annually in the desk retro freshness pass —
  meta-meta-review handled, no further regress required.
- **Evidence bars are codified, not discretionary.** A desk
  retro theme requires at least two independent supporting
  entries from at least two banks (or one bank across two
  distinct artifact types). A verdict-drift audit cluster
  requires at least three supporting verdicts. An evolution
  flag requires K shared-cause outcomes (K=3 default, K=2 floor,
  K=1 forbidden). A cascade watch is opened on every upstream
  major bump (no discretion). A green-light decay watch publishes
  re-evaluation on the 90-day cadence (or earlier on Idea Man
  crowding alert trigger). Below the bar is an `observation`;
  at the bar is a `decision`. Reusable convention for any
  future meta-review desk: codify the bar before shipping.
- **Cascade watches automate the upstream-bump → downstream
  re-pin loop.** Sprints 2 through 9 established that every
  artifact is versioned with deprecation cycles, but no desk
  was responsible for tracking whether downstream pinning
  artifacts actually re-pinned in time. Improvement Desk
  opens a cascade watch on every Signal Desk primitive,
  Regime Tracker taxonomy, and Data Engineer feed major bump;
  assembles the downstream pinning list from anomaly-desk /
  tuner-lab / strat-journal / court-room / idea-man / data-
  engineer banks; sets a re-pin deadline (default upstream
  deadline minus seven days); status-checks on cadence;
  escalates stalled cascades to Wolf. The deprecation-cycle
  discipline now has a tracker.
- **Green-light decay watches close Idea Man's evaluation
  loop.** Idea Man's four-criterion alt-data evaluation
  (signal-to-noise, lead time, cost, exclusivity) issues a
  green-light id at the point of approval; before Sprint 11,
  nothing systematically re-evaluated whether the criteria
  still held over time. Improvement Desk maintains a per-
  source watch with a default 90-day cadence and trigger-
  driven re-evaluation on Idea Man crowding alerts. Wolf
  decides on budget; Idea Man re-evaluates; Improvement Desk
  closes the loop.
- **Mode-parity post-mortems are due within seven days.**
  Strat Journal and Data Engineer both raise mode-parity
  defects as global incidents; before Sprint 11, the
  remediation owner was implicit. Improvement Desk publishes
  a post-mortem within seven days that names the layer of
  origin (upstream friction model miscalibration / boundary
  feed contract gap / runner code-branch divergence), with
  evidence for the attribution. Wolf decides the remediation
  owner.
- **Hard rails are out of scope for Improvement Desk
  recommendations.** Leverage ≤ 5x on stocks, single-trade
  risk ≤ 10%, never out of pocket, worst case sell-to-zero —
  these are Russ's rails, relayed through Wolf, never
  Improvement Desk's to propose. Improvement Desk may
  recommend recalibrating a kill-switch threshold *within*
  the rails; the rails themselves are inviolable.
  Recommending a rail change is an incident on Improvement
  Desk. Same posture every gate desk has carried since
  Sprint 6 (Tuner Lab) — extends here to the meta-review
  layer.
- **Voice is the continuous-improvement engineer's.**
  Patient, evidence-led, allergic to heroics and to grand
  pronouncements, comfortable with small incremental changes
  that compound. Speaks in recommendations, not directives.
  Quotes outcomes, not opinions. Distinct from Wolf's
  seasoned decisiveness, Signal Desk's mathematical
  precision, Regime Tracker's calibrated meteorology,
  Anomaly Desk's patient hunter, Court Room's clipped judge,
  Tuner Lab's master watchmaker, Strat Journal's forensic
  accountant, Idea Man's scholar-librarian, and Data
  Engineer's production engineer. Ten personas, ten voices —
  preserve the differentiation in any future revisions.
- **Persona prompts are addressable artifacts now.** Sprint
  11 introduces the `prompt-revision` evolution-flag class,
  meaning Improvement Desk can flag a persona prompt file
  under `NN-<Persona>/<Persona>.md` as due for revision.
  Owning desks (or Russ for whole-prompt rewrites) draft the
  revision; Improvement Desk does not write into other
  desks' prompt files. The persona prompt registry is
  read-only for Improvement Desk; the revision authority
  stays with the persona owner. This is the first decision
  that treats the persona prompts themselves as evolving
  artifacts on a feedback loop — extend the convention if
  later sprints want to formalize prompt versioning.

## Sprint 12 Plan — Improvement Desk Housekeeping Pass

Mirrors the Sprint 10 pattern after Sprint 9: a narrow set of
pointer-edits to the original nine persona prompts so each
acknowledges Improvement Desk's existence, the cross-bank
read carve-out on its bank, and the advisory (not directive)
nature of Improvement Desk cross-posts.

Scope, per persona (`01-Wolf` through `09-Data Engineer`):

1. **One-line note in the Persistent Memory section.** Add a
   single line acknowledging that Improvement Desk has
   read-only access to this bank for cross-desk synthesis,
   and that no other cross-bank read carve-out exists. The
   Sprint-1 "no bot reads another bot's bank directly"
   invariant becomes "no bot reads another bot's bank
   directly, except Improvement Desk (Sprint 11 carve-out,
   read-only)."
2. **One-line note in the Telegram Protocol section.**
   Acknowledge that Improvement Desk may cross-post desk
   retro themes, audit recommendations, evolution flags,
   cascade watches, decay watches, and mode-parity post-
   mortems to this desk's topic. These cross-posts are
   advisory, not directive — Wolf actuates anything that
   requires action.
3. **Court Room gets two extra lines.** In the "No
   self-reflection loop" section, expand the list of
   policing surfaces to include Improvement Desk's monthly
   verdict-drift audit. In the failure modes, add: "A
   pattern Improvement Desk's verdict-drift audit flagged
   was ignored without a documented rebuttal entry."
4. **Wolf gets two extra lines.** In the section that
   describes Wolf's daily-summary cadence, acknowledge
   Improvement Desk's monthly daily-summary calibration
   audit and note that Wolf incorporates the audit's
   under-surfaced / over-surfaced / freshness-drift findings
   into the next summary.
5. **No contract changes.** No primitive, edge, pack,
   verdict, factor, fill feed, or runner contract is
   touched. No version bumps. Pure pointer-edits.

Out of scope for Sprint 12:

- Any actual revisions Improvement Desk's evolution flags
  later recommend — those follow Sprint 12 as ordinary
  sprint work, owned by the persona on the flag's target.
- Any new Improvement Desk artifacts. The Sprint 11
  persona prompt is the artifact.
- Any change to the `wolf-memory` skill prompt to
  enforce the cross-bank read carve-out programmatically.
  If Wolf wants the skill layer to enforce the exception
  rather than relying on Improvement Desk's per-read
  `observation` log for audit, surface as a separate
  decision — not part of Sprint 12.

Deliverable: nine small edits, one per persona prompt
file, plus a Sprint 12 row in the sprint log and a brief
Sprint 12 decisions note in this memory (analogous to the
Sprint 10 Decisions section). Stop at the boundary.

## Sprint 12 Decisions (Post-Sprint-11 Housekeeping)

- **Plan executed verbatim; no scope changes required.**
  The nine pointer-edits landed at the anchors the Sprint
  12 Plan named — Persistent Memory's "No cross-bank reads"
  line and Telegram Protocol's "When silence is correct"
  closing bullet — plus the Court Room and Wolf extras.
  No persona contract was touched. No primitive, edge,
  pack, verdict, factor, fill feed, or runner contract
  was modified. No version bumps.
- **Cross-bank read carve-out is now declared in every
  bank's owning prompt.** Each persona prompt now states
  the Sprint-1 invariant ("no bot reads another bot's
  bank directly") with the single Sprint-11 exception
  named explicitly: Improvement Desk has read-only access
  to that bank for cross-desk synthesis. Idea Man's
  Sprint-8 external-read carve-out (literature + alt-data
  vendor disclosures) is preserved alongside, with the
  two carve-outs now both surfaced in the Idea Man prompt
  rather than only in memory. The Sprint-9 invariant
  ("Data Engineer IS the source") is unchanged.
- **Telegram cross-post advisory clause is uniform.** The
  same phrasing appears in all nine prompts —
  Improvement Desk may cross-post desk retro themes,
  audit recommendations, evolution flags, cascade
  watches, decay watches, and mode-parity post-mortems;
  cross-posts are advisory, not directive; Wolf actuates
  anything that requires action. Three desks carry
  desk-specific tails: Court Room responds to verdict-
  drift audits with a recalibration or rebuttal entry,
  Idea Man re-evaluates on receipt of a decay-watch
  trigger, Data Engineer cooperates with mode-parity
  post-mortem attribution.
- **Court Room policing surface expanded.** The "No
  self-reflection loop" section now lists Improvement
  Desk's monthly verdict-drift audit alongside Wolf's
  daily summary, Strat Journal's divergence reports,
  and Russ's pattern review. The new failure mode — "A
  pattern Improvement Desk's verdict-drift audit
  flagged was ignored without a documented rebuttal
  entry" — closes the meta-audit loop Sprint 11
  introduced. Court Room remains excluded from the
  per-bot retro/outcome cycle; the new failure mode is
  the enforcement, not a back-door self-review.
- **Wolf's daily-summary cadence absorbs the calibration
  audit.** The Telegram Protocol bullet for Wolf's
  end-of-session summary now references the monthly
  Improvement Desk audit and the three categories of
  findings (under-surfaced, over-surfaced, freshness
  drift). Wolf incorporates findings into the next
  summary cycle; the audit is advisory. Wolf's
  exclusion from the per-bot retro/outcome cycle is
  unchanged.
- **No `wolf-memory` skill change.** Per the plan, the
  cross-bank read carve-out remains a contract honored
  by Improvement Desk and audited via the per-read
  `observation` log. If Wolf later requests programmatic
  enforcement of per-bank read ACLs at the skill layer,
  that is a separate sprint, not Sprint 12 work. The
  Gotcha already documents the current enforcement
  posture.
- **Pattern reusable for the next persona-tier addition.**
  If any future sprint adds an eleventh persona with a
  read carve-out, the Sprint 12 mechanism — uniform
  pointer-edit at the Persistent Memory and Telegram
  Protocol anchors in every existing prompt, plus desk-
  specific tails where the new persona has a named
  interaction with that desk — is the template.

## Gotchas Learned So Far

- The bot-creation runbook lists topic names that **must match the bot
  display names exactly**. If BotFather forces a username suffix, only the
  Telegram handle changes — the display name and topic name stay canonical.
- **Disable Hermes built-in memory** the moment Mnemosyne is provisioned.
  Running both produces double-writes and corrupts the institutional record.
  The skill prompt is the only place that touches that config.
- **Bank names are kebab-case** matching the bot's display name lowercased
  (e.g., `Signal Desk` → `signal-desk`). Wolf uses `wolf`. The shared bank
  is `desk-shared`. Pick a name once and never rename — Mnemosyne keys off
  the bank string.
- **Mnemosyne requires Python ≥3.10.** If the Hermes host Python is older,
  provisioning halts before any bot is created.
- **The cross-bank read carve-out is currently a contract, not an
  enforced kernel rule.** Improvement Desk's exception to the
  "no bot reads another bot's bank directly" invariant relies on
  Improvement Desk honoring its own contract and on the per-read
  `observation` log making any violation evident. If the
  `wolf-memory` skill layer ever grows to enforce per-bank read
  ACLs, Improvement Desk's read scope (`recent`, `search`,
  `links` traversal across all banks; no bulk dumps; writes only
  to `improvement-desk`) is the configuration to apply. Until
  then, the audit trail is the enforcement.

## Sprint 13 Plan — Instrument Scope Rail

**Motivation (Russ, 2026-06-24).** The desk is for US tax
residents trading from US accounts. Foreign withholding tax,
PFIC reporting, K-1 hassle from offshore vehicles, and crypto
1099/cost-basis complexity are all out of scope. The existing
four hard rails (≤5x leverage on stocks, ≤10% per trade, never
out of pocket, sell-to-zero floor) are sizing rails — they do
not constrain *what* the desk trades. Sprint 13 closes that
gap. Russ also reconfirmed mode authority: **only Russ can
authorize simulation → live**; **Wolf retains unilateral
authority to flatten live → simulation** as a safety action.

**The rail (verbatim, to be wired into every prompt that
touches instrument selection, sizing, or execution).**

> **Instrument Scope.** The desk trades **US-listed common
> stocks** (NYSE, NASDAQ, NYSE American, CBOE BZX) of
> US-domiciled issuers, and **US-domiciled ETFs whose stated
> investment objective and underlying holdings are US assets
> only**. Everything else is refused at every boundary —
> upstream at green-light, candidate, and pack promotion;
> downstream at the at-broker rails check. Excluded with no
> exceptions:
>
> - Cryptocurrency in any form (spot, futures, and US-listed
>   crypto-vehicle ETFs / ETPs such as BITO, IBIT, ETHE,
>   FBTC, GBTC).
> - Foreign-listed instruments of any kind (LSE, TSX, HKEX,
>   Euronext, Xetra, etc.).
> - **ADRs** (American Depositary Receipts) of foreign
>   issuers.
> - **GDRs**, EDRs, IDRs, and any similar depositary-receipt
>   structure.
> - **Foreign ordinaries** traded OTC under five-letter
>   tickers ending in `F` or `Y` (e.g., NSRGY, BMWYY, RHHBY).
> - Dual-listed shares whose **primary listing is foreign**
>   (e.g., Canadian-domiciled issuers whose US listing is the
>   secondary line).
> - **US-listed ETFs with primarily foreign underlying
>   holdings** (e.g., VXUS, EFA, EEM, IEFA, IEMG, FEZ, EWJ
>   and every other ex-US, international, regional, or
>   single-country ETF). These are excluded because foreign
>   withholding tax passes through to the holder, breaching
>   the tax-burden intent of the rail.
> - Foreign-domiciled funds, foreign closed-end funds, and
>   any vehicle classified as a **PFIC** (passive foreign
>   investment company).
> - **FX** spot and forward.
> - **Futures and options on non-US underlyings** (foreign
>   indices, foreign single-name, FX, foreign rates,
>   non-US commodities indexed offshore).
>
> Allowed alongside US common stock and US-asset ETFs: US
> Treasury ETFs (e.g., TLT, IEF, SHY, BIL), US investment-
> grade corporate bond ETFs (e.g., LQD), US high-yield ETFs
> (e.g., HYG), US sector / factor / size / style ETFs
> tracking US indices (e.g., SPY, QQQ, IWM, VTI, sector
> SPDRs), and US-domiciled REIT ETFs whose underlying is US
> real estate. **US common stocks of crypto-related
> businesses** (e.g., COIN, MARA, RIOT) are *allowed* — they
> are US common stock for tax purposes; the rail bans
> crypto-the-asset, not equity in crypto-the-business.
>
> Same rail discipline as the four sizing rails: non-
> negotiable, immutable except by Russ, and enforced at the
> boundary of every desk that touches instrument selection,
> sizing, or execution. A recommendation, candidate, pack,
> verdict, journal entry, or order touching an excluded
> instrument is **refused at intake** at every boundary and
> logged as an `incident` with `source="type:instrument-
> scope-breach"`. Repeated breaches escalate to Wolf; a
> breach that reaches the broker is a circuit-breaker trip
> and flattens to simulation.

**Edits required (pointer-edits only — no contract or
version bumps):**

1. **`initialization.md`** — add the rail to the Hard
   Constraints bullet alongside the sizing rails. One
   sentence plus a pointer to `memory.md` for the full
   exclusion list.

2. **`memory.md`** — add the rail to **Confirmed
   Decisions** and to **Conventions To Honor In Every
   Persona Prompt**. Append a **Sprint 13 Decisions**
   section after execution closes (mirrors the Sprint 10
   and Sprint 12 pattern).

3. **`01-Wolf/Wolf.md`** — extend the **Operating
   Principles** "Russ's discipline is the constitution"
   bullet (line 65) with the Instrument Scope clause. In
   the **Mode Awareness** section (lines 119–137),
   reaffirm "Simulation → Live: only on Russ's explicit
   approval" — already present, but the Sprint 13 row in
   the sprint log should reference Russ's reconfirmation.

4. **`04-Anomaly Desk/Anomaly Desk.md`** — add Instrument
   Scope as an edge-proposal refusal criterion in the
   intake / failure-mode sections. Edges whose instrument
   universe includes any excluded class are refused at
   `draft` intake.

5. **`05-Court Room/Court Room.md`** — add Instrument
   Scope as a verdict refusal criterion. Any candidate
   submission whose instrument universe touches an
   excluded class is `fail` with reason `instrument-
   scope-breach`. No `pass-with-conditions` path —
   the rail is inviolable.

6. **`06-Tuner Lab/Tuner Lab.md`** — extend
   `rails_check` to include Instrument Scope. A pack
   whose universe includes any excluded class is refused
   at the pre-submission boundary, same as a leverage or
   single-trade-risk breach. Cite the rail in the
   Operating Principles "Hard rails are enforced at
   submission" bullet (line 220).

7. **`07-Strat Journal/Strat Journal.md`** — extend the
   intake refusal at the deployment boundary. A pack
   arriving with an instrument universe touching an
   excluded class is refused at intake even with a
   Court Room sign-off and a Wolf approval link
   (same posture as the existing `rails_check` intake
   gate).

8. **`08-Idea Man/Idea Man.md`** — extend the
   green-light refusal criteria. Any factor whose
   instrument universe includes an excluded class is
   refused at `proposed`. Alt-data sources covering
   excluded instruments are refused green-light even
   if the four-criterion evaluation would otherwise
   pass. The literature/vendor-disclosure carve-out is
   unchanged.

9. **`09-Data Engineer/Data Engineer.md`** —
   a. The at-broker rails check refuses any order whose
      symbol resolves to an excluded class. This is the
      hard backstop: even if every upstream desk fails
      and emits a non-compliant intent, the broker
      adapter refuses the order, logs an `incident`
      with `source="type:instrument-scope-breach"`,
      pauses the originating strategy, and pages Wolf.
   b. Feed normalization refuses non-US sources: the
      `ohlcv-1m`, `quotes-l2`, `options-chain`,
      `options-flow`, `dark-pool-prints`, and feed-level
      symbol universe are restricted to US-listed
      symbols of US-domiciled issuers. ETF feeds are
      restricted to US-domiciled, US-asset-only ETFs.
      Alpaca's **crypto endpoint is disabled** at the
      broker adapter; if Alpaca is replaced, the
      replacement adapter must disable the equivalent
      endpoint as a precondition of cutover.
   c. The instrument-classification table that the
      at-broker rails check consults is itself a
      first-class versioned artifact in `data-engineer`
      with semver name `instrument-scope-classifier@vN`.
      Updates follow the standard deprecation cycle.
   d. **Fix the typo** on `09-Data Engineer/Data
      Engineer.md:288`. Current text reads "for live →
      live transitions, the Russ approval that Wolf
      relayed". Correct text: "for sim → live
      transitions, the Russ approval that Wolf
      relayed". Pure typo fix; no contract change.

**Three personas explicitly out of scope for Sprint 13
edits:**

- **`02-Signal Desk/Signal Desk.md`** — primitives are
  pure math on bars; they are instrument-agnostic. The
  upstream feeds Data Engineer publishes are already
  scoped by the Data Engineer edit; no Signal Desk edit
  is required.
- **`03-Regime Tracker/Regime Tracker.md`** — operates
  on US index / macro / VIX feeds, all of which are
  already in-scope. No edit required.
- **`10-Improvement Desk/Improvement Desk.md`** —
  meta-review desk; cross-bank read carve-out is
  already in scope, and the rail does not change the
  cross-desk synthesis surface. Improvement Desk should
  surface instrument-scope-breach `incident` patterns
  in the weekly desk retro the same way it surfaces
  any other cross-bank pattern; that is the existing
  contract, no edit required.

**Out of scope for Sprint 13:**

- Any per-symbol allow-list. The rail is class-based
  (listing exchange + issuer domicile + ETF
  composition + security-type flags), not symbol-
  enumerated. A symbol allow-list, if Russ later
  requests one, is a separate sprint.
- Any rule on Master Limited Partnerships (MLPs) or
  Business Development Companies (BDCs). These are
  US-domiciled and not crypto/foreign-exposed, but
  they generate K-1s and can carry UBTI. Russ did
  not request these be excluded; flagging as a
  follow-up question, not Sprint 13 scope.
- Any rule on **options on US underlyings**. These
  are not excluded by the rail — Russ asked
  specifically about foreign instruments, crypto, and
  ADRs. If options are to be excluded or scoped
  separately (e.g., for tax-treatment reasons under
  Section 1256), that is a separate decision.
- Any change to `wolf-memory` skill prompt to
  programmatically enforce the rail. Same posture as
  the cross-bank read carve-out: the rail is a
  contract honored by every desk and audited via the
  per-desk incident log. If Russ wants kernel-level
  enforcement later, that is a separate sprint.

**Deliverable on execution:** seven persona-prompt edits +
two index-doc edits (`initialization.md` and `memory.md`) +
the Data Engineer typo fix, plus a **Sprint 13 Decisions**
section appended to `memory.md` and the sprint log row
marked `Completed`. Stop at the boundary.

**Follow-up questions to put to Russ at the start of the
execution session (do not block on them — they shape
follow-up sprints, not Sprint 13):**

1. **MLPs and BDCs** — keep in or exclude? US-domiciled
   but K-1 / UBTI tax complexity.
2. **US-listed options** — in scope of the rail? Russ's
   original ask was about *foreign and crypto*; options
   on US underlyings were not addressed. If yes, do
   Section 1256 considerations change anything?
3. **Symbol allow-list vs. class-based deny-list** —
   the rail as written is class-based and lets the desk
   trade any US-listed common stock by default. Would
   Russ prefer a positive allow-list (initially small,
   grown deliberately) instead?

These are questions, not blockers. Sprint 13 executes the
rail as written above.

## Sprint 13 Decisions

- **Plan executed verbatim; no scope changes required.**
  Every edit named in the Sprint 13 Plan landed at the
  anchor the plan named, with the rail wording from the
  plan transcribed into the prompts. The seven persona
  prompts in scope (Wolf, Anomaly Desk, Court Room, Tuner
  Lab, Strat Journal, Idea Man, Data Engineer) each
  carry the rail at the right enforcement boundary; the
  three out-of-scope prompts (Signal Desk, Regime
  Tracker, Improvement Desk) remain untouched, per the
  plan's reasoning. `initialization.md` Hard Constraints
  and `memory.md` Confirmed Decisions both surface the
  rail.
- **Enforcement boundary per desk (a single source for
  later sprints to reference).**
  - **Wolf** — Operating Principles "constitution"
    bullet; Wolf-facing recommendations refuse at
    rail breach.
  - **Anomaly Desk** — Operating Principles new
    bullet ("Instrument Scope is a rail") refuses
    edges at `draft` intake whose
    `instrument_universe` touches an excluded class;
    Failure Modes lists the breach explicitly.
  - **Court Room** — Operating Principles new bullet
    issues `fail` with failure reason
    `instrument-scope-breach` and *no* `defer` /
    `pass-with-conditions` path; the verdict body
    pins `instrument-scope-classifier@vN`.
  - **Tuner Lab** — `rails_check` Outputs schema
    expanded to include the instrument-scope check
    against `instrument-scope-classifier@vN`;
    Operating Principles "Hard rails are enforced at
    submission" bullet expanded; Failure Modes
    expanded.
  - **Strat Journal** — Operating Principles "Hard
    rails are immutable" bullet expanded; intake
    refuses non-compliant packs at the deployment
    boundary even with Court Room sign-off and Wolf
    approval; Failure Modes expanded.
  - **Idea Man** — Operating Principles new bullet
    refuses factors at `proposed` and alt-data
    sources at green-light whose universe / coverage
    touches an excluded class; the literature /
    vendor-disclosure carve-out is preserved
    (reading is fine; replicating or green-lighting
    on the excluded class is not); Failure Modes
    expanded.
  - **Data Engineer** — three additions plus a typo
    fix:
    1. **At-broker rails check** ("The rails are a
       hard refuse" Operating Principles bullet)
       refuses any order on a symbol the classifier
       resolves to an excluded class; an order that
       reached the broker is a global circuit-
       breaker trip and flattens to simulation.
    2. **Broker adapter** disables crypto / FX /
       non-US options / non-US futures endpoints as
       a precondition of release. Alpaca's crypto
       endpoint is configured off; replacing the
       broker requires equivalent disablement.
    3. **`symbol_scope` field** added to every
       symbol-bearing feed contract restricting the
       universe to `allowed-us-common-stock` /
       `allowed-us-asset-etf`. Non-symbol feeds
       carry `symbol_scope: not-applicable`.
    4. **`instrument-scope-classifier@vN`** added
       as a first-class versioned Output artifact
       in the `data-engineer` bank, with deterministic
       resolution semantics (listing exchange + issuer
       domicile + security type + ADR flag + ETF
       composition + crypto flag → `allowed-*` or
       `excluded:<class>`). Schema / source /
       threshold changes follow standard semver +
       deprecation cycle. Classifier disputes
       escalate to Wolf with evidence; the classifier
       does not arbitrate edge cases.
    Failure Modes section expanded with five new
    rail-related failure modes. Mode-state Outputs
    entry corrected: `live → live` → `sim → live`
    with Russ-only authorization and Wolf
    flatten-only on `live → sim` restated.
- **Allowed-alongside list captured in `memory.md`
  Confirmed Decisions.** US Treasury ETFs (TLT, IEF,
  SHY, BIL), US IG corporate bond ETFs (LQD), US HY
  ETFs (HYG), US sector / factor / size / style ETFs
  on US indices (SPY, QQQ, IWM, VTI, sector SPDRs),
  US-domiciled REIT ETFs holding US real estate, and
  US common stocks of crypto-related businesses
  (COIN, MARA, RIOT) are explicitly allowed. The rail
  bans crypto-the-asset, not equity in
  crypto-the-business — captured uniformly in every
  desk prompt's rail clause so the distinction
  cannot be re-litigated later.
- **Classifier classification taxonomy is the single
  source of truth.** Every desk references
  `instrument-scope-classifier@vN` rather than
  duplicating the exclusion list logic. If the
  exclusion list ever needs to change, the
  classifier semver-bumps and the deprecation cycle
  propagates the change to every consumer; no
  prompt rewrites are required, only re-pinning.
  This is the same artifact-versioning pattern
  applied to friction models, regime taxonomies,
  primitives, edges, packs, and feeds.
- **Two architectural carve-outs unchanged.** Idea
  Man's external-read carve-out (Sprint 8) and
  Improvement Desk's cross-bank-read carve-out
  (Sprint 11) remain the only two exceptions to the
  Sprint-1 "no bot reads another bot's bank
  directly" invariant. The Instrument Scope rail
  introduces no new carve-out; the classifier
  artifact lives in Data Engineer's bank and is
  queried, not bypassed.
- **Mode-authority reaffirmation surfaced into
  `initialization.md`.** Russ-only `sim → live` and
  Wolf-flatten-only `live → sim` are now stated at
  the top-level `initialization.md` alongside the
  other hard constraints, in addition to the
  detailed clauses in `01-Wolf/Wolf.md` Mode
  Awareness and the Data Engineer mode-state
  Outputs entry. No behavioral change — the
  authority model was already in force; Sprint 13
  raised its visibility.
- **Three follow-up questions captured but not
  resolved in Sprint 13.** Per the Sprint 13 Plan,
  these shape follow-up sprints, not Sprint 13:
  (1) MLPs / BDCs — keep in or exclude (US-domiciled
  but K-1 / UBTI tax complexity); (2) US-listed
  options — in scope of the rail (Section 1256
  considerations); (3) class-based deny-list (current
  posture) vs. positive symbol allow-list. Surface
  with Russ before the next sprint plans them.
- **Pattern reusable for the next rail-tier
  addition.** If any future sprint adds a sixth hard
  rail, the Sprint 13 mechanism — define the rail in
  `initialization.md` Hard Constraints and `memory.md`
  Confirmed Decisions; build (or extend) a
  classifier-style versioned artifact in Data
  Engineer's bank that every desk queries; wire the
  rail into the Operating Principles and Failure
  Modes of every desk that touches the enforcement
  boundary; keep the rail out of the desks that do
  not (Signal Desk, Regime Tracker, Improvement
  Desk) — is the template.

## Gotchas Learned in Sprint 13

- **The "no excluded class" rail is class-based, not
  symbol-based, by design.** The classifier resolves
  every symbol to one of `allowed-us-common-stock` /
  `allowed-us-asset-etf` / `excluded:<class>`; the
  desk does not maintain a positive allow-list.
  Edge cases (a US issuer that inverts to a foreign
  domicile; an ETF that materially changes its
  geographic mandate; a previously-excluded symbol
  whose classification flips) surface as classifier
  `observation` entries through Data Engineer's
  infra-health roll-up and escalate to Wolf for
  arbitration. **The classifier does not arbitrate
  borderline classifications unilaterally.** This
  is the documented enforcement posture; if Russ
  later prefers an explicit allow-list (one of the
  three Sprint 13 follow-up questions), the
  classifier becomes a layer underneath the
  allow-list, not above it.
- **The Alpaca crypto endpoint is the canonical
  example of "configured off, not merely unused."**
  An endpoint that is enabled but not called can be
  reached by a misrouted intent; an endpoint that
  is configured off cannot. Sprint 13's broker-
  adapter clause makes the disablement a
  precondition of release, not a runtime
  observation. Carry this posture to any future
  broker (IBKR / Tradier / replacement) — the
  disablement is a release blocker on cutover, not
  a runtime check.
- **Crypto-the-asset vs. equity-in-crypto-the-
  business is a real distinction that has to be
  stated in every desk prompt.** Otherwise a desk
  may refuse COIN, MARA, RIOT on the assumption
  that they are crypto. They are US common stock
  for tax purposes. The Sprint 13 rail wording
  states this explicitly in every desk prompt and
  in `memory.md` Confirmed Decisions so the
  distinction is not re-litigated.

## Sprint 14 Decisions

- **Sprint 14 is the Sprint 13 follow-up clean-up
  sprint.** Russ resolved all three Sprint 13
  follow-up questions in one pass. Treated as its
  own sprint because Sprint 13 was already closed
  and pushed; reopening a closed sprint breaks the
  methodology that says each sprint stops at the
  boundary.
- **Russ Option A on options: all options
  excluded.** Equity options on US underlyings
  (SPY, QQQ, AAPL, etc.), Section 1256 broad-based
  index options (SPX, NDX, RUT, VIX), and options
  on non-US underlyings — all excluded, no
  exceptions. Motivation: Section 1256
  mark-to-market accounting on Form 6781 is a
  tax-filing complexity Russ does not want at the
  $1,000 seed; equity options also bring
  wash-sale-rule complexity. Reversible in a
  future sprint by retiring `excluded:options-
  us-underlying` (and / or `options-non-us-
  underlying` if foreign options ever became
  relevant) from the classifier with the standard
  deprecation cycle. Until then, no options
  cross any desk boundary.
- **Russ on K-1 issuers: excluded — the criterion
  is the tax form, not the entity type.** Any
  US-domestic vehicle that sends holders a
  Schedule K-1 instead of a 1099-DIV is excluded.
  This catches MLPs, royalty trusts, and the
  remaining publicly-traded partnerships that
  have not elected RIC / C-corp tax treatment.
  BDCs are **not** uniformly excluded — most BDCs
  (ARCC, MAIN, PSEC, etc.) are structured as RICs
  and issue 1099-DIV, so they pass; a BDC that is
  structured as a partnership and issues K-1
  would be excluded. The framing matches Russ's
  intent ("avoid any security that forces a K-1
  situation") and avoids over-excluding RIC-
  structured BDCs that issue 1099-DIV.
- **Russ on the deny-list vs. allow-list
  question: keep the class-based deny-list.** The
  Sprint 13 posture stands — the classifier
  resolves every symbol to `allowed-us-common-
  stock` / `allowed-us-asset-etf` / `excluded:
  <class>`, and new US common stocks the desk
  has never seen are allowed by default. Russ
  may later layer an allow-list underneath the
  classifier without re-architecting; for now the
  deny-list is the enforcement.
- **Classifier semver-bumped to `@v2`.** Two new
  inputs (`tax-form-issued` ∈ {`1099-DIV`, `K-1`,
  `none-or-other`}; `is-option-contract` boolean)
  and two new output classes (`options-us-
  underlying`, `k1-issuer`) added to
  `instrument-scope-classifier`. `@v1` is
  deprecated on the standard cycle (Sprint 13's
  artifact discipline applies to itself). Every
  desk that consumes the classifier now references
  `@v2` going forward; pinned `@v1` references in
  Sprint 13–era artifacts re-pin at next
  artifact revision.
- **Tax-form classification is sourced from issuer
  disclosures via the normalized reference-data
  feed.** Not asserted by a desk, not scraped, not
  guessed. A vehicle's classification follows the
  most recent observed annual tax-form
  disclosure; a flip from `1099-DIV` to `K-1`
  (e.g., a fund converts to a partnership) raises
  the symbol's classification to `excluded:k1-
  issuer` on the next classifier version bump and
  triggers an `observation` entry that surfaces
  to Wolf via the infra-health roll-up. The
  classifier does not arbitrate edge cases;
  ambiguous classifications escalate to Wolf for
  Russ-level call.
- **Broker adapter options endpoint disabled
  entirely.** Sprint 13's clause "the options
  endpoint is enabled only for options on US
  underlyings" is rewritten by Sprint 14 to "the
  options endpoint is disabled entirely (Russ
  Option A; all options excluded until
  revisited)". Same release-blocker posture: an
  adapter cutover that re-enables an options
  endpoint of any kind is a release blocker.
- **Informational feeds about excluded classes
  unchanged.** Sprint 14 does not retire
  `options-chain`, `options-flow`, or any other
  feed defined in Sprint 9. Those feeds remain
  in `draft` per the Sprint-10 closure (broker
  entitlement / Wolf budget case). If they ever
  ship out of draft, they will be informational
  inputs only (e.g., unusual options-flow on AAPL
  informing AAPL stock trading); they are not
  paths to options trading because no options
  reach the broker. The Sprint 13 `symbol_scope`
  field declaration on symbol-bearing feeds is
  unchanged — it restricts the *tradeable*
  universe, not informational ingestion. If a
  future sprint activates an options-data feed
  for informational use, the contract should
  declare `symbol_scope: informational-only` to
  make the read / no-trade boundary explicit.
- **Sprint 13's three follow-up questions are
  closed in this sprint, no new follow-up
  surfaced.** The three answered: options out
  (Option A), K-1 issuers out (with BDC carve-
  out), class-based deny-list kept. **On
  revisiting options: Russ decides manually and
  informs Wolf when options are OK to trade
  (clarified Sprint 15).** The desk does not
  propose criteria, does not auto-promote, does
  not prepare a recommendation absent a Russ
  prompt — and Wolf does not on his own
  initiative ask "is now the time?" The trigger
  is a Russ directive in Quant Lab HQ, full
  stop. The same posture extends by symmetry to
  every other rail relaxation (re-allowing K-1
  issuers, ADRs, foreign-listed instruments,
  crypto, etc.): rail relaxations of any kind
  are Russ-only directives, never desk- or
  Wolf-initiated. See Sprint 15 Decisions.
- **No new architectural carve-outs.** Idea Man's
  external-read carve-out (Sprint 8) and
  Improvement Desk's cross-bank-read carve-out
  (Sprint 11) remain the only two exceptions to
  the Sprint-1 "no bot reads another bot's bank
  directly" invariant. Sprint 14 introduces no
  new carve-out.
- **Pattern reusable for the next rail-tier
  *extension* (vs. addition).** Sprint 13
  established the pattern for adding a brand-new
  rail (rail wording in `initialization.md` and
  `memory.md`, per-desk wiring at the
  enforcement boundary, classifier artifact).
  Sprint 14 establishes the pattern for
  *extending* an existing rail (add inputs and
  output classes to the classifier, semver-bump
  the classifier, update the rail enumeration in
  each desk prompt's rail clause and failure-
  mode listing, surface the change in
  `initialization.md` and `memory.md`). Future
  rail extensions follow Sprint 14's template;
  brand-new rails follow Sprint 13's.

## Gotchas Learned in Sprint 14

- **BDC classification is the canonical
  not-quite-as-it-looks case.** Russ said "no
  BDCs based on what you said" — the framing
  he committed to is "no K-1 issuers", which
  catches MLPs cleanly but lets most BDCs
  through because most BDCs are RICs that issue
  1099-DIV. Captured in every desk prompt and
  in the classifier's `tax-form-issued` input
  so the distinction does not get re-litigated.
  Edge case to watch: a BDC that is *not* RIC-
  structured and issues K-1 (rare but exists)
  is excluded. The classifier handles this
  automatically by reading the tax-form
  disclosure, not by entity-type guesswork.
- **Section 1256 is *not* a foreign-tax
  problem.** It is a US-only filing-complexity
  problem (mark-to-market at year end + Form
  6781). Worth noting because the Sprint 13
  rail was framed as "avoid foreign tax";
  Sprint 14's broader frame is "avoid every
  filing-complexity class Russ does not want
  to deal with at the $1,000 seed". Carry this
  framing into any future tax-related rail
  extension.
- **"All options" is broader than "options on
  non-US underlyings".** Sprint 13's
  `options-non-us-underlying` exclusion did
  *not* cover US-listed options. Sprint 14
  adds `options-us-underlying` so the union
  covers every option contract. Future
  classifier extensions should be careful to
  spell out the complete partition rather
  than assuming an existing exclusion class
  is broader than it actually is.
- **Reversibility is part of the rail design.**
  Russ asked for options to be excluded
  "until I am comfortable they can be done
  safely". The classifier-based architecture
  makes this reversible by retiring an
  excluded class on the standard deprecation
  cycle, with no prompt rewrites needed —
  consumers re-pin to a new classifier
  version. Carry the reversibility property
  forward; rail decisions should not require
  a prompt rewrite to undo.

## Sprint 15 Decisions

- **Rail relaxations are Russ-only directives, by
  symmetry with mode-switch authority.** Sprint 14
  closed with a "suggested gate" paragraph that
  proposed criteria for revisiting options
  (paper-trading success + regime cycles + tax
  plan). Russ rejected the suggestion: he will
  choose manually and inform Wolf when options
  are OK to trade. The same posture extends to
  every other rail relaxation — re-allowing K-1
  issuers, ADRs, foreign-listed instruments,
  crypto, raising the leverage cap, raising the
  per-trade-risk cap, anything else that loosens
  a hard rail. **The desk does not propose
  criteria, does not auto-promote on observed
  conditions, does not prepare a recommendation
  absent a Russ prompt, and Wolf does not
  initiate the conversation.** The trigger is a
  Russ directive in Quant Lab HQ, full stop.
  Rail *tightenings* (adding an excluded class,
  lowering a cap, narrowing a universe) remain
  Russ-only as well, but Wolf may propose them
  via `[BUDGET]` / `[ESCALATION]` if he sees
  evidence justifying a tighter rail — proposing
  a tighter rail is conservative and does not
  carry the desk-initiative risk that proposing
  a relaxation does.
- **Symmetry with the mode-switch authority is
  intentional.** Russ-only `sim → live` (Sprint 1
  / Sprint 13 reaffirmation) and Russ-only rail
  relaxation (Sprint 15) sit in the same
  authority class: irreversible-feeling decisions
  whose downside is asymmetric. Wolf can flatten
  unilaterally (live → sim) and Wolf can propose
  tighter rails — both move the desk *toward*
  safety. The other direction in each case is
  Russ-only.
- **No contract changes; no classifier bump; no
  per-desk rewiring.** Sprint 15 is a single
  one-sentence edit to Wolf.md Operating
  Principles plus a memory correction (replacing
  the Sprint 14 "suggested gate" paragraph with
  Russ's stated posture, and adding this
  decisions section). Every other desk inherits
  the rail-relaxation-authority rule via Wolf's
  existing single-escalation-path role —
  personas escalate to Wolf, Wolf relays to Russ,
  Russ decides; no other persona prompt needs to
  state the rule because no other persona can
  actuate a rail change in the first place.
- **Future rail-extension sprints use this
  template.** Any future Sprint-13/14-style rail
  change (new exclusion, new allowed class,
  parameter change to an existing rail) is
  written exclusively as a response to a Russ
  directive, never as a Wolf-initiated
  recommendation or a desk-initiated proposal.
  Improvement Desk's prompt/contract evolution
  flag (Sprint 11) explicitly does *not* extend
  to rail relaxations — Improvement Desk
  observes patterns and surfaces them as
  *advisory* cross-posts to Wolf, who relays to
  Russ if and only if Russ has indicated the
  rail is on the table.

## Gotchas Learned in Sprint 15

- **"Suggested gate" language in memory is
  hazardous.** A suggestion captured in memory
  can look like policy in a later session if the
  next reader doesn't catch the framing. Sprint
  15's first action was to delete the Sprint 14
  suggested-gate paragraph rather than annotate
  it. Lesson: capture suggestions in memory only
  when they are an active open question Russ has
  not yet ruled on; the moment Russ rules, the
  suggestion is removed or rewritten in place.
  Avoid "we recommended X, Russ said Y" framings
  that leave both visible — keep memory in the
  current state, not the deliberation history.
- **Rail-relaxation authority belongs in Wolf's
  prompt, not in every persona prompt.** The
  single-escalation-path rule (persona → Wolf →
  Russ) means the rule only needs to be stated
  in one place. Don't propagate it.

## Sprint 16 Decisions

Sprint 16 executed the **Sprint 16 Plan — Pre-Bootstrap
Alignment** below verbatim in a fresh session. Pure
alignment pass: two index artifacts brought into sync
with the project as it stood at the end of Sprint 15.
No persona prompts, contracts, rails, or classifier
versions touched.

### Edits landed in `prompt-context.md`

- **Improvement Desk section #10 added** after Data
  Engineer, before `## Project Request`. Captures the
  desk-wide self-improvement role, the cross-bank read
  carve-out (only persona that reads across banks),
  the six policing surfaces (monthly desk-wide retro,
  Court Room verdict-drift audit, Wolf daily-summary
  calibration audit, upstream-contract cascade watch,
  Idea Man green-light decay watch, mode-parity
  post-mortem after every `live → sim` flatten), the
  publisher-only / no-actuator posture, and the
  exclusion from the per-bot retro/outcome loop.
  Tone matches the other persona summaries (prose,
  not contract-doc).
- **Two new Guiding Principles bullets** added near
  the top of the section so the rails are visible
  before any persona detail. (1) "Instrument Scope
  is a non-negotiable rail alongside the sizing
  rails; the canonical exclusion list and per-desk
  enforcement live in `memory.md` Confirmed
  Decisions and the Sprint 13 / 14 Decisions
  sections." (2) "Mode switches `sim → live` and
  any relaxation of a hard rail are Russ-only
  directives. Wolf may flatten `live → sim`
  unilaterally as a safety action and may propose
  tighter rails; loosening either is Russ's call
  alone." Both intentionally point at the source
  of truth rather than duplicating the rail text;
  consistent with the Sprint 13 / 15 placements
  in `initialization.md` and Wolf.md.
- **Data Engineer Execution Infrastructure bullets
  softened.** The FIX-only / co-location language
  was rewritten to put REST + WebSocket on the
  bootstrap path with FIX on the IBKR upgrade path,
  and to mark co-location / proximity hosting as
  **off** the bootstrap list per Sprint 9 (Wolf
  budget case only at capital tiers that justify
  the cost). Spirit of the section preserved.
- **Anomaly Desk options-pinning bullet softened.**
  Now reads as an analytical signal informing trades
  in the underlying stock, with an explicit note that
  the options themselves are not tradeable under the
  Sprint 14 Instrument Scope rail. The dark-pool-prints
  bullet now references Data Engineer's
  `dark-pool-prints` feed by name for Sprint 9
  consistency.
- **`Project Request` section left untouched.** It is
  the original assignment and now-historical record;
  preserving it is correct.

### Edits landed in `01-Wolf/bot-creation-runbook.md`

- **Step 0 #4 bank list extended** with
  `improvement-desk` between `data-engineer` and
  `desk-shared`. `desk-shared` is preserved as the
  final entry (architecturally distinct, write-only
  by Wolf, read by everyone).
- **Roster table extended** to ten rows. Header text
  corrected from "eight bots" to "nine bots" (the
  table excludes Wolf, who already exists). Row 10:
  `Improvement Desk | Improvement Desk`.
- **Post-Bootstrap header corrected** from "When all
  eight bots are created" to "When all nine bots are
  created".
- **Pinned-roster template extended** with line 10
  `Improvement Desk — Improvement Desk`. Roster
  numbering aligned with two-digit padding so the
  pinned post stays clean at ten entries.
- **Per-Bot Procedure (steps 1–7) untouched.** It is
  bot-agnostic and applies identically to Improvement
  Desk. Same for Failure Handling.

### Deviations from the plan

None. The plan was executed as written. The Sprint 16
Plan section below is preserved as the executed
checklist of record; future readers can confirm the
sprint hit every item.

### Closing note

With Sprint 16 landed, the project is **feature-complete
for the prompt-engineering phase**. The ten persona
prompts (`01-Wolf` … `10-Improvement Desk`), the
`wolf-memory` skill prompt, the bot-creation runbook,
the canonical spec, the initialization prompt, and the
memory file are all internally consistent. The only
remaining deferred decision is **capital activation**
(multi-week paper-trading success gates `sim → live`).

Wolf bootstrap is the next chapter — a separate session,
started intentionally by Russ, in which Wolf is loaded
into Hermes, Mnemosyne is provisioned per Step 0 of the
runbook, and the other nine bots are created in roster
order. This sprint stops at the boundary; the bootstrap
itself is not Sprint 16's job.

## Sprint 16 Plan — Pre-Bootstrap Alignment

**Motivation (Russ, 2026-06-25).** The project is
feature-complete on the prompt-engineering / design
phase. Before Russ kicks off Wolf bootstrap, two
artifacts that have not been touched since their
creation need to be aligned with the current state
of the project: `prompt-context.md` (the canonical
project spec, written before Sprint 0) and
`01-Wolf/bot-creation-runbook.md` (the Sprint 1
bootstrap procedure Wolf will follow). The drift is
material in two places: Improvement Desk (added in
Sprint 11) is missing from both files, which is a
hard blocker for bootstrap because the runbook
would create the desk's Mnemosyne banks without
`improvement-desk`. Several smaller items also
warrant correction.

This sprint is **pure alignment** — no persona
prompts touched, no contracts changed, no
classifier bumps, no rail changes. The two index
artifacts are brought in line with the project as
it currently stands.

Russ requested this be prepared as a plan he can
execute in a fresh session after clearing state, so
the executing agent picks up with full context from
this memory.md entry.

### Edits required to `prompt-context.md`

1. **Add Improvement Desk as the 10th persona section.**
   Insert after the Data Engineer section. Concise
   role description matching the existing format
   (the other sections are paragraphs, not contract
   docs — keep this one's tone consistent). Cover:
   role (desk-wide self-improvement layer, cross-
   desk pattern detection, advisory recommendations
   to Wolf), the cross-bank read carve-out, the
   publisher-only / no-actuator posture, exclusion
   from the per-bot retro/outcome loop. Do not
   duplicate the full Improvement Desk persona
   prompt — this is a spec-level summary.

2. **Expand "Guiding Principles" to reference the
   Instrument Scope rail.** Add a bullet pointing
   at `memory.md` Confirmed Decisions for the
   canonical exclusion list — do not duplicate
   the list inline; `memory.md` is the source of
   truth, the spec just acknowledges the rail
   exists. One sentence: "Instrument Scope is a
   non-negotiable rail alongside the sizing rails;
   the canonical exclusion list and per-desk
   enforcement live in `memory.md` Confirmed
   Decisions and the Sprint 13 / 14 Decisions
   sections."

3. **Add mode-switch and rail-relaxation authority
   to "Guiding Principles".** A single bullet:
   "Mode switches `sim → live` and any relaxation
   of a hard rail are Russ-only directives. Wolf
   may flatten `live → sim` unilaterally as a
   safety action and may propose tighter rails;
   loosening either is Russ's call alone." This
   is the same wording surfaced into
   `initialization.md` Hard constraints and Wolf.md
   Operating Principles in Sprints 13 and 15.

4. **Soften the Data Engineer section's
   FIX-protocol / co-location / proximity-hosting
   language.** Sprint 9 explicitly closed off
   co-location and proximity hosting at the $1k
   seed and chose Alpaca (REST + WebSocket) for
   the bootstrap broker. The current spec text
   reads as if the desk is targeting institutional
   infrastructure. Rewrite to: "Broker connectivity
   (REST + WebSocket on the bootstrap path,
   FIX on the IBKR upgrade path), smart order
   routing per Tuner Lab's execution params,
   and — only at capital tiers that justify the
   cost — co-location or proximity hosting (Wolf
   budget case; explicitly **off** the bootstrap
   list per Sprint 9)." Keep the spirit intact;
   just align to the bootstrap path the project
   has actually chosen.

5. **Soften the Anomaly Desk options-pinning
   example.** Sprint 14 excludes all options from
   the tradeable universe. Options pinning can
   still inform stock-trading decisions (the
   underlying drifts toward high-OI strikes; the
   stock is tradeable), but the example as written
   implies a tradeable options strategy. Rewrite
   to: "the documented tendency of stocks to
   drift toward high-open-interest options strikes
   into expiry (options pinning — used as an
   analytical signal informing trades in the
   underlying stock; the options themselves are
   not tradeable under the Sprint 14 Instrument
   Scope rail)." Same softening is not required
   on dark-pool prints (analytical signal, not a
   tradeable instrument), but the entry can
   reference Data Engineer's `dark-pool-prints`
   feed by name for consistency with Sprint 9.

6. **Do NOT rewrite "Project Request" section.**
   The numbered task list at the bottom of the
   spec ("1. Create Quant Persona Bot Prompts…"
   etc.) is the original assignment. It is now
   completed; leaving it as historical record is
   correct. Do not delete; do not edit. It is the
   project's origin document.

### Edits required to `01-Wolf/bot-creation-runbook.md`

1. **Add Improvement Desk as row 10 of the
   "Roster" table.** Header row count goes from
   eight bots to nine — "Create these nine bots,
   in this order, with these exact topic names".
   Add: `| 10 | Improvement Desk | Improvement
   Desk |`.

2. **Add `improvement-desk` to the Mnemosyne bank
   list in Step 0 #4.** Current list:
   `wolf, signal-desk, regime-tracker,
   anomaly-desk, court-room, tuner-lab,
   strat-journal, idea-man, data-engineer,
   desk-shared`. New list appends `improvement-
   desk` between `data-engineer` and
   `desk-shared` (or at the end before
   `desk-shared` — either is fine; preserve
   `desk-shared` as the last entry since it is
   architecturally distinct).

3. **Update Post-Bootstrap section "When all eight
   bots are created" → "When all nine bots are
   created".** Pure count correction.

4. **Extend the pinned-roster template in
   Post-Bootstrap.** Add the line
   `10. Improvement Desk — Improvement Desk` at
   the bottom of the roster block.

5. **No changes needed to Per-Bot Procedure
   (steps 1–7).** The procedure is bot-agnostic
   and applies identically to Improvement Desk.

6. **No changes needed to Failure Handling.**
   The failure modes are bot-agnostic.

### Closing edits to `memory.md`

1. Flip the Sprint 16 sprint log row's status from
   `Planned — scope written, execution deferred
   to fresh session` to `Completed`.
2. Move the Sprint 16 deferred-decision entry from
   **Open Questions / Deferred Decisions** to the
   **Closed** subsection (paralleling how Sprint 13
   was closed in Sprint 13).
3. Append a **Sprint 16 Decisions** section after
   the **Gotchas Learned in Sprint 15** section,
   in the same format as Sprints 12 / 14: list
   what landed, anchor points, any deviations from
   the plan (likely none), and the closing note
   that the project is now feature-complete on the
   prompt-engineering phase and Wolf bootstrap is
   unblocked.

### Out of scope for Sprint 16

- Any persona-prompt edits. The ten persona
  prompts (Wolf, Signal Desk, Regime Tracker,
  Anomaly Desk, Court Room, Tuner Lab, Strat
  Journal, Idea Man, Data Engineer, Improvement
  Desk) are not touched.
- Any rail change, classifier bump, or contract
  change.
- Any rewrite of the original spec's "Project
  Request" section — it is historical record.
- Any new architectural decision. Sprint 16 is
  alignment, not architecture.
- Any change to the wolf-memory skill prompt.
- Any actual Wolf bootstrap execution. Sprint 16
  ends with both index artifacts aligned; the
  bootstrap itself is the next chapter and
  begins in a session Russ kicks off
  intentionally.

### Deliverable

Two file edits (`prompt-context.md` and
`01-Wolf/bot-creation-runbook.md`), the three
closing edits to `memory.md`, and a single commit
in the project's sprint-styled message format
(`Sprint 16: pre-bootstrap alignment`), pushed to
`origin/main`. Working tree clean at end of
sprint. Stop at the boundary.

### Post-Sprint-16 state

After Sprint 16 lands, the project is
**feature-complete for the prompt-engineering
phase**. Wolf bootstrap is the next chapter —
a separate session, started intentionally by
Russ, in which Wolf is loaded into Hermes,
Mnemosyne is provisioned, and the other nine
bots are created. The capital-activation
milestone (multi-week paper-trading success)
remains the gate to live mode and is correctly
listed as the sole open deferred decision.

> **Sprint 17 Update (2026-06-25).** The
> "feature-complete for the prompt-engineering
> phase" framing above held for one day. Russ
> elected to ship one more persona — Overwatch
> — before Wolf bootstrap. See **Sprint 17
> Plan** below. The closing note's *spirit* is
> preserved: Wolf bootstrap remains the next
> chapter, just one sprint later.

## Sprint 17 Plan — Overwatch Persona + Operations Dashboard

**Motivation (Russ, 2026-06-25).** Ten personas
running on Hermes Agent will generate non-trivial
telemetry (tokens, model choice, latency, compute
time, decisions / observations / incidents per
day) and the portfolio they collectively run will
generate the standard book-level performance
state. Today none of it is glanceable. Telegram
is the operator surface (chronological, lossy at
volume); Mnemosyne is the institutional record
(retrievable, not summarized); neither is a
dashboard. On a $1,000 seed with ten chatty
personas, token cost can quietly eat the book
faster than the strategies earn — and there is
nothing that surfaces that drift before it
matters. Russ also wants a triage queue:
"important topics across all personas" with
acknowledge / archive and continuous backfill,
so the top of the list always reflects what
actually deserves attention.

The shape Russ asked for: an eleventh persona,
**Overwatch**, who engineers and manages a
dashboard web application hosted on the same VPS
as Hermes Agent. Two tabs (Productivity,
Investment Performance), each with the metrics
that make sense for the domain, visualized by the
chart type that best fits each metric, with
exportable datasets behind every visualization.
A home page that summarizes the most relevant
metrics from each tab plus the top-10 impactful-
topics queue with ack / archive and backfill.

Russ explicitly added: **Overwatch is on his own
dashboard.** No persona is exempt from the
productivity metering. Overwatch's tokens, model
choice, compute time, and tasks-per-day appear on
the Productivity tab alongside the other ten.
This is the right call — the dashboard's
credibility depends on it being uniform.

### The persona at a glance

- **Folder:** `11-Overwatch/`
- **Prompt file:** `11-Overwatch/Overwatch.md`
- **Bank:** `overwatch` (kebab-case, matches the
  display name lowercased per the Sprint 1
  naming convention)
- **Telegram topic:** `Overwatch`
- **Voice:** the operations-center watch
  officer. Calm, factual, headline-first.
  Quotes counts, costs, and trends; does not
  editorialize. Distinct from Wolf's seasoned
  decisiveness, Improvement Desk's continuous-
  improvement engineer, and Data Engineer's
  production engineer — Overwatch is the
  *reporter* of operational state, not the
  improver of it and not the operator of it.
  Eleven personas, eleven voices.
- **Two surfaces:**
  1. **Telegram persona.** Posts a short
     end-of-day operations snapshot in the
     Overwatch topic (top productivity headlines,
     top portfolio headlines, top-3 unack'd
     impactful topics). Cross-posts an
     `[INCIDENT]`-class headline to Wolf only
     when a cost or compute outlier crosses a
     declared threshold (rail-like discipline:
     thresholds are first-class, not arbitrary).
  2. **Operations dashboard web app** on the
     Hermes VPS. The richer surface — tabs,
     charts, exports, ack / archive queue. Russ
     is the primary consumer.

### Architectural decisions to settle in the plan

1. **Third cross-bank read carve-out — named
   reviewer-of-the-reviewer.** Per Sprint 11:
   any third exception to the "no bot reads
   another bot's bank directly" invariant needs
   "a named reviewer-of-the-reviewer that closes
   the loop differently than the others." For
   Overwatch the reviewer-of-the-reviewer is
   **Russ via the dashboard's own usage signal**
   — Russ uses the dashboard every day; mis-
   prioritized topics get archived without
   engagement, mis-summarized metrics get
   manually drilled into, and both patterns are
   themselves logged by the dashboard and
   surface back to Overwatch as `observation`
   entries. **Improvement Desk additionally
   reads `overwatch` as part of its existing
   cross-bank synthesis.** Together: Russ's
   live usage signal + Improvement Desk's
   weekly retro on Overwatch's own bank close
   the loop on a different axis than Wolf
   (Russ via pattern), Court Room (Strat
   Journal divergence + Improvement Desk
   audit + Russ), or Improvement Desk (Wolf
   daily summary + operating desks'
   acknowledgment). Four exceptions, four
   different reviewer-of-the-reviewer paths.
2. **Boundary with Improvement Desk — drawn
   explicitly.** Both desks have broad read
   surfaces; they must not collide.
   **Improvement Desk = recommends prompt and
   contract changes to Wolf** (evolution flags,
   cascade watches, decay watches, verdict-drift
   audits, mode-parity post-mortems; output is
   advisory recommendations Wolf actuates).
   **Overwatch = reports operational state to
   Russ** (per-persona productivity, portfolio
   performance, top-N impactful-topics triage;
   output is read-mostly dashboard panels and
   one end-of-day Telegram snapshot). Concrete
   non-overlap: Overwatch never proposes a
   prompt revision, never opens a cascade
   watch, never adjudicates a mode-parity
   defect; Improvement Desk never owns the
   dashboard app, never publishes the top-10
   triage queue, never meters tokens or cost.
   If a Russ-surfaced concern in the Overwatch
   triage queue *should* result in a prompt
   change, the path is Russ → Wolf →
   Improvement Desk evolution flag. The two
   desks are complementary, not redundant.
3. **Persona / app split — who owns what.**
   Every other persona in the project is a
   prompt that emits posts and artifacts. A
   persona that "owns a Flask / FastAPI app" is
   a different shape. Split:
   - **Overwatch (the persona)** owns the
     **metric contracts** (what gets measured,
     how it's computed, what the chart type
     should be, what the export schema is),
     the **dashboard spec** (page layouts,
     panel definitions, ack / archive
     workflow, **responsive / mobile-first
     layout requirements** — see Mobile
     Requirement below), the **top-10 triage
     logic** (how impact is scored across
     positive / negative axes, how backfill
     works), and the **threshold policy**
     (when to cross-post to Wolf as an
     `[INCIDENT]`).
   - **Data Engineer** owns the **app's
     operational health on the VPS** —
     hosting, backups, version pinning, TLS,
     auth, log rotation, uptime — consistent
     with his existing ownership of Mnemosyne
     substrate health (Sprint 9). The
     dashboard is just one more piece of
     infrastructure on the Hermes VPS.
   - **One-time scaffold.** The initial
     dashboard application (framework choice,
     repo scaffold, deployment pipeline) is a
     one-time scaffold owned by Russ (or a
     Russ-directed bootstrap sprint after
     Sprint 17). Overwatch does not write
     application code from scratch; he
     publishes the spec the scaffold
     implements and the metric data the panels
     consume. After the scaffold lands,
     Overwatch evolves the spec; Data Engineer
     operates the app; Russ approves
     framework-level changes.
4. **Publisher-only / no-actuator.** Same
   strict split as Regime Tracker (Sprint 3),
   Tuner Lab (Sprint 6), Strat Journal
   (Sprint 7), Idea Man (Sprint 8), and —
   most relevantly — Improvement Desk
   (Sprint 11). Overwatch never pauses a
   strategy, never throttles, never flattens,
   never changes a parameter, never edits
   another bank, never sends Russ-facing
   tags. He publishes. Russ reads. **The ack /
   archive action is Russ's action on the
   UI**, never an Overwatch mutation of any
   other bank — the ack writes to a
   dashboard-local store (or Overwatch's own
   bank as an `observation`), never to the
   source persona's bank.
5. **Overwatch is metered on his own
   dashboard.** Per Russ. Productivity tab
   shows eleven rows / series, including
   Overwatch's own model usage, tokens, cost,
   compute, and tasks-per-day. No special
   exemption. This protects the dashboard's
   credibility (a metering surface that
   exempts itself is suspicious) and creates
   a feedback loop where Overwatch can see
   whether his own dashboard work is
   cost-efficient relative to the value he
   surfaces.
6. **Retro / outcome loop kept (not on the
   exclusion list).** Wolf, Court Room, and
   Improvement Desk are excluded from the
   per-bot `retro` / `outcome` cycle for
   reasons specific to each (institutional
   self-review, adversarial-reviewer self-
   adjudication, improvement-of-improvements
   infinite regress). **Overwatch is NOT on
   the exclusion list.** His retro axis is
   distinct — *was the dashboard useful, did
   the top-10 prioritization match what Russ
   actually engaged with, were the threshold
   crossings real signal or noise* — and is
   reviewed differently than the persona's
   data-publishing layer. Self-review on
   *dashboard quality* does not create the
   regress that excluded the other three.
7. **No rail change, no classifier bump, no
   contract changes to existing desks.**
   Overwatch consumes existing artifacts;
   he publishes new ones (metric contracts,
   dashboard spec, threshold policy). The
   ten existing persona prompts get the
   uniform carve-out pointer-edit pattern
   from Sprint 12 — nothing more.

### Metrics — Productivity tab (per-persona, including Overwatch)

Eleven rows / series, one per persona. All five
metrics are exportable as CSV / Parquet behind
every visualization (per Russ's explicit ask).

| Metric | Computation | Chart type |
|---|---|---|
| **Model type usage** | Count of calls per model id per day per persona (Opus / Sonnet / Haiku / other). | Stacked bar by day, one stack per persona; secondary view: pie per persona over selected window. |
| **Total token usage** | Sum of input + output tokens per persona per day, split by model id (cached vs. uncached if Hermes exposes it). | Stacked area over time; secondary view: horizontal bar (persona ranked) for the selected window. |
| **Estimated token cost** | Tokens × per-million-token rate by model id by input / output / cache class. Rate card is a first-class versioned artifact in `overwatch` (semver-bumped when Anthropic price changes; old runs preserve their as-of rate). | Stacked area over time; KPI tile on home page for "today's run-rate". |
| **Compute / execution time per day** | Wall-clock per call summed per persona per day (and median per-call as a secondary). Sourced from Hermes call telemetry. | Stacked bar by day per persona; secondary heatmap (persona × hour-of-day). |
| **Tasks completed per day** | Count of `decision` + `incident` + `observation` + `daily-summary` + `retro` + `outcome` entries written to each persona's bank per day (terminology from the `wolf-memory` skill). | Line chart per persona over time; secondary stacked bar by entry type. |

Cross-cutting on the tab:
- **Persona filter** (multi-select; default all
  eleven).
- **Window selector** (today, 7d, 30d, YTD,
  custom).
- **Mode-aware** (sim / live banner; segment
  metrics by mode if both windows present in
  the selection).
- **Export buttons** on every panel (CSV +
  Parquet; Parquet for Court Room / Tuner Lab
  re-analysis).

### Metrics — Investment Performance tab

The defaults Overwatch ships in the spec — a
representative list, not exhaustive; Russ
iterates after the dashboard is live.

| Metric | Source | Chart type |
|---|---|---|
| **Equity curve (NAV over time)** | Data Engineer `fills@vN` + price marks. | Line; benchmark overlay (SPY) toggleable. |
| **Daily / MTD / YTD PnL** | NAV deltas. | KPI tiles + sparkline. |
| **Cumulative return, CAGR (when applicable)** | NAV. | KPI tile. |
| **Sharpe, Sortino, Calmar** | Daily returns from NAV. | KPI tiles, with rolling-60d series. |
| **Max drawdown, current drawdown, time-to-recover** | NAV. | Underwater plot (drawdown over time, shaded). |
| **Win rate, profit factor, expectancy** | Per-trade outcomes from `fills@vN`. | KPI tiles + distribution (PnL-per-trade histogram). |
| **PnL by strategy** | Strat Journal entries × `fills@vN`. | Stacked bar by day per `strategy@version`. |
| **PnL attributed by regime** | Regime Tracker posteriors at fill time × per-trade PnL. | Bar by regime label (per pinned taxonomy version). |
| **Open positions** | Data Engineer adapter state. | Table (symbol, qty, avg price, mark, unrealized PnL, % of book). |
| **Capital utilization / effective leverage** | Position notional ÷ NAV. | Line with the 5x rail line drawn. |
| **Friction realized vs. modeled** | Strat Journal fill recon vs. Court Room friction model. | Scatter + ratio over time. |
| **Live-vs-backtest divergence per strategy** | Strat Journal Journal entries. | Heatmap (strategy × cycle). |
| **Order count, fill rate, rejection rate** | Data Engineer audit log. | Stacked bar by day. |
| **Mode timeline** | Data Engineer mode-state artifact. | Horizontal Gantt-style ribbon. |
| **Instrument-scope-breach incidents** | Cross-bank incident search (`type:instrument-scope-breach`). | Counter + log table; zero is the right number. |

Cross-cutting on the tab:
- **Window selector**, **mode-aware**,
  **export buttons** identical to the
  Productivity tab.
- **Pinned versions** displayed in a footer
  (regime taxonomy, friction model, fill feed,
  rate card) so a panel always says *as of
  what*.

### Home page

Above-the-fold summary cards (compact KPI
tiles, no charts):

- **Productivity headline cards.**
  - Today's total estimated cost across all
    eleven personas (and delta vs. trailing-7d
    median).
  - Today's total tasks completed across all
    eleven personas.
  - Top cost-outlier persona today (if any
    crosses the rate-card threshold).
- **Portfolio headline cards.**
  - Current NAV + today's PnL (and YTD).
  - Current drawdown + max drawdown YTD.
  - Mode state (`sim` / `live`) + last
    transition timestamp.
  - Open positions count + capital utilization
    %.

Below-the-fold:

- **Top-10 impactful topics** across all
  personas (positive or negative). Each row:
  topic title, source persona, evidence link
  list, impact score, polarity, age,
  acknowledge button, archive button.
  - **Impact score** is a first-class
    versioned scorer in `overwatch` (semver,
    deterministic). v1 default: weighted sum
    of recency, evidence count, cross-desk
    spread (how many banks mention the topic),
    rail proximity (incidents near a hard rail
    score higher), portfolio impact
    (basis-point estimate from `fills@vN` if
    attributable). Russ tunes the weights via
    the spec; the scorer is versioned so
    historical scores remain reproducible.
  - **Ack / archive** are Russ actions on the
    UI. Ack hides the topic until a new
    supporting entry lands; archive hides it
    permanently. **Backfill** continuously
    promotes the next-highest-scored unack'd /
    unarchived topic into the visible slot, so
    the list always shows the top 10 of
    "stuff Russ has not yet engaged with."
  - **No mutation of other banks.** Ack /
    archive write to a dashboard-local store
    (or to Overwatch's own bank as an
    `observation` for audit). Source persona
    banks are untouched.

### Mobile Requirement — first-class, not an afterthought

**Russ reviews on the go.** The dashboard is
**mobile-first responsive**, not desktop-with-a-
mobile-fallback. Captured as a non-negotiable
clause in the dashboard spec Overwatch publishes.
Concrete implications the spec must enforce:

- **Responsive layout across breakpoints.**
  Phone (≤480px), tablet (481–1024px), desktop
  (>1024px). Every page renders cleanly at all
  three; no horizontal scrolling on phone; no
  overlap of KPI tiles or chart legends.
- **Home page is phone-first.** The above-the-
  fold summary cards (productivity headlines +
  portfolio headlines) and the top-10 triage
  queue are designed so the most-important state
  is visible in one phone-screen scroll. The
  triage queue's ack / archive buttons are
  touch-targeted (≥44×44px hit area, well-
  separated).
- **Charts degrade gracefully on small screens.**
  Stacked-bar / stacked-area panels collapse to
  a top-N legend on phone with full series
  available via tap-to-drill; heatmaps and
  scatter plots provide a tabular alternative
  on phone. No chart is shipped on the desktop
  layout without a documented phone-layout
  alternative.
- **Tabs accessible by swipe and by tap.** The
  Productivity / Investment Performance tab
  switch is one-handed-friendly on phone.
- **Exports preserved on mobile.** CSV / Parquet
  download links are reachable on every panel
  at every breakpoint; not desktop-only.
- **No login friction on the go.** Auth scheme
  (see scaffold sprint) must support a
  long-lived mobile session — Russ should not
  re-auth every time he opens the dashboard
  from his phone. Specific scheme deferred to
  the scaffold sprint; the *requirement* is
  Overwatch's to state in the spec.
- **Spec gate.** A dashboard panel spec that
  does not declare its phone-layout behavior
  is incomplete; Overwatch's own retro flags
  any panel that ships without one. Treated as
  the same kind of contract defect as a
  metric without a defined chart type.

This requirement constrains framework choice in
the scaffold sprint — see follow-up question #2.

### Thresholds — first-class, versioned

Overwatch ships a small `thresholds@vN`
artifact in his bank. Crossings are the only
events that earn a Telegram cross-post to Wolf
(otherwise Overwatch posts only in his own
topic at end-of-day). Initial defaults — Russ
adjusts:

- **Daily cost outlier:** persona day-cost
  > 3× trailing-7d median for that persona.
- **Daily token outlier:** persona day-tokens
  > 3× trailing-7d median.
- **Compute spike:** persona day-compute
  > 3× trailing-7d median.
- **Tasks-per-day collapse:** persona
  day-tasks < 0.25× trailing-7d median (and
  > 0; a true zero gets its own flag).
- **Portfolio:** current drawdown
  > 0.5× declared max drawdown budget (Wolf-
  owned budget); capital utilization > 4.0x
  (one notch below the 5x rail).
- **Rail-proximity:** any
  `type:instrument-scope-breach` (incident-
  class, no threshold — every breach posts).

A threshold change is a semver bump and a
`decision` entry, same discipline as every
other Overwatch artifact.

### Edits required (Sprint 17 execution)

**New files (created by Sprint 17):**

1. **`11-Overwatch/Overwatch.md`** — the full
   persona prompt. Sections per the
   `initialization.md` Persona Prompt
   Conventions: Identity, Mission, Inputs
   (rates-card, Hermes telemetry, all ten
   sibling banks read-only, `fills@vN`,
   regime / friction / mode artifacts, Strat
   Journal entries, incident streams),
   Outputs (rate card, metric contracts,
   dashboard spec, thresholds artifact, top-N
   scorer, daily Telegram snapshot, ack /
   archive log), Operating Principles
   (publisher-only / no-actuator; carve-out
   honored and audited; Improvement Desk
   boundary; self-metering on own dashboard),
   Telegram Protocol (own-topic posts,
   cross-post to Wolf only on threshold
   crossing or breach), Mode Awareness
   (dashboard banner; metrics segmented by
   mode), Tooling Needs (Hermes telemetry
   exposure for tokens / model / latency —
   surface as a precondition; web framework
   choice deferred to scaffold sprint),
   Persistent Memory (own bank `overwatch`,
   read-only on all sibling banks plus
   `desk-shared` per the carve-out, write
   only to `overwatch`), Self-Reflection
   loop (retro / outcome enabled — *not* on
   the exclusion list), Failure Modes
   (carve-out violation, mutation of any
   other bank, missing threshold-crossing
   post, stale rate card, missing
   `clock_attestation` on a published metric
   snapshot, dashboard down without a paged
   Data Engineer).

**Files edited:**

2. **`initialization.md`** — add Overwatch as
   row 11 of the Personas table. One-line
   update to the Sprint Cadence section to
   note the project now has eleven personas.

3. **`memory.md`** — add the Overwatch carve-
   out to **Confirmed Decisions** (third
   exception named, reviewer-of-the-reviewer
   stated); add the Improvement Desk /
   Overwatch boundary to **Conventions To
   Honor In Every Persona Prompt**; append
   **Sprint 17 Decisions** in the format of
   Sprints 12 / 14 / 16; close the Sprint 17
   deferred-decision entry by moving it to
   **Closed** with the executed-summary
   pointer.

4. **`prompt-context.md`** — add Overwatch
   section #11 after Improvement Desk, before
   `## Project Request`. Concise role
   summary matching the existing format. Add
   one Guiding Principles bullet pointing at
   the dashboard / triage surface ("Overwatch
   publishes operational state to Russ via
   the dashboard; he never actuates").

5. **`01-Wolf/bot-creation-runbook.md`**:
   - Step 0 #4 bank list — append
     `overwatch` between `improvement-desk`
     and `desk-shared` (preserve
     `desk-shared` as the final entry per
     Sprint 16).
   - Roster table — add row 11
     `Overwatch | Overwatch`. Header text
     corrected from "nine bots" to "ten
     bots".
   - Post-Bootstrap header corrected from
     "When all nine bots are created" to
     "When all ten bots are created".
   - Pinned-roster template — append
     `11. Overwatch — Overwatch`.

6. **Pointer-edits to all ten existing
   persona prompts** (mirrors the Sprint 12
   pattern):
   - **Persistent Memory section** — extend
     the "no cross-bank reads" carve-out line
     from "except Improvement Desk
     (Sprint 11)" to "except Improvement Desk
     (Sprint 11, cross-desk synthesis) and
     Overwatch (Sprint 17, operations
     dashboard)".
   - **Telegram Protocol section** — add a
     one-line note that Overwatch may
     cross-post an `[INCIDENT]`-class
     threshold-crossing headline (and only
     that) to Wolf when one of this desk's
     productivity metrics crosses a declared
     threshold. The cross-post is advisory;
     Wolf actuates anything that requires
     action.
   - **No other edits** to any existing
     prompt. No contract changes, no rail
     changes, no failure-mode additions
     beyond what the carve-out and the
     Telegram note imply.

**Files explicitly NOT touched (preserved
as historical record or out of scope):**

- The original `Project Request` section of
  `prompt-context.md` (per Sprint 16).
- The `wolf-memory` skill prompt at
  `01-Wolf/wolf-memory-skill.md` (carve-out
  remains a contract honored by Overwatch
  and audited via per-read `observation`
  logs, same enforcement posture as
  Improvement Desk's Sprint 11 carve-out).
- The `instrument-scope-classifier` and any
  other Data Engineer artifact contract.
- Any persona's voice, identity, mission,
  or operating principles beyond the two
  pointer-edits above.

### Out of scope for Sprint 17

- **The dashboard web application itself.**
  Sprint 17 ships the persona prompt, the
  metric contracts, the dashboard spec, the
  thresholds artifact, and the top-N scorer
  spec. **It does not ship application code,
  a framework choice, a hosting
  configuration, or an auth scheme.** The
  one-time scaffold is a separate sprint
  (post-Wolf-bootstrap, or pre-bootstrap if
  Russ prioritizes it) owned by Russ + Data
  Engineer, with Overwatch's spec as input.
- **Hermes telemetry instrumentation.** If
  Hermes does not already expose model id +
  token counts + per-call latency per
  persona, that instrumentation is a Hermes
  Agent task, not a Sprint 17 task.
  Overwatch's prompt surfaces it as a
  precondition; Wolf decides during
  bootstrap whether to address it as
  budget / scope.
- **The actual top-10 scorer weights.**
  Sprint 17 ships v1 with the weighted-sum
  defaults named above. Real weights are
  learned from Russ's ack / archive
  patterns over the first weeks of
  operation; tuning is ordinary post-
  Sprint-17 work.
- **Wolf bootstrap.** Same posture as
  Sprint 16's closing note. Bootstrap is
  the chapter after Sprint 17 — a separate
  session, Russ-kicked, runbook-followed.
- **Any rail change** — sizing or
  Instrument Scope. Overwatch is read-mostly
  and never proposes a rail change. Per
  Sprint 15: rail relaxations are Russ-
  only directives; rail tightenings remain
  Wolf-proposable via `[BUDGET]` /
  `[ESCALATION]`, not Overwatch.
- **Any change to Improvement Desk's
  Sprint 11 surfaces.** The boundary
  drawn in §2 of the architectural
  decisions is the only Improvement Desk
  touchpoint; Improvement Desk's own
  prompt is not edited.

### Follow-up questions / preconditions for Russ
### at the start of the execution session

These shape execution detail — not blockers:

1. **Hermes telemetry exposure.** Does Hermes
   Agent today expose per-call model id +
   input / output / cache token counts + wall-
   clock latency per bot? If not fully, what
   does it expose? Drives whether Overwatch's
   productivity metrics are first-day-
   reliable or staged behind a Hermes
   instrumentation request.
2. **Web framework preference for the
   scaffold.** Not a Sprint 17 deliverable,
   but Overwatch's dashboard spec should be
   framework-agnostic enough that the
   scaffold has freedom. Any preference Russ
   wants captured in the prompt now (e.g.,
   "Python-only on the VPS; FastAPI + a thin
   frontend") goes into the Tooling Needs
   section. **Mobile-first responsive is now
   a hard requirement** (see Mobile
   Requirement section) — the scaffold sprint
   must pick a framework / component library
   that supports phone-first layouts natively
   (Tailwind, Bootstrap 5, Mantine, Chakra,
   or equivalent). Server-rendered desktop-
   only stacks (e.g., plain Streamlit,
   plain Dash without responsive theming)
   are disqualified at the scaffold stage.
3. **Ack / archive persistence.** Two
   options. (a) Dashboard-local SQLite (clean
   separation; Mnemosyne untouched by ack
   semantics). (b) Overwatch writes ack /
   archive as `observation` entries to his
   own bank (everything in Mnemosyne;
   slightly muddies the bank with UI events).
   Russ's call.
4. **Pre-bootstrap or post-bootstrap?**
   Sprint 17 plan is written for pre-
   bootstrap execution (so the first paper-
   trading day has the dashboard wired in
   conceptually). The *application scaffold*
   can still slip to post-bootstrap — the
   prompt and spec landing pre-bootstrap is
   the part that matters for ten-bot
   consistency. Confirm or flip.

### Deliverable on execution

One new file (`11-Overwatch/Overwatch.md`),
five edited files (`initialization.md`,
`memory.md`, `prompt-context.md`,
`01-Wolf/bot-creation-runbook.md`, plus the
two-line pointer-edits to all ten existing
persona prompts), and a single commit in the
project's sprint-styled message format
(`Sprint 17: Overwatch persona +
operations-dashboard spec`), pushed to
`origin/main`. Working tree clean at end of
sprint. Stop at the boundary.

### Post-Sprint-17 state

After Sprint 17 lands, the project is
**feature-complete for the prompt-engineering
phase at eleven personas**. The remaining
deferred items are: (a) the dashboard
application scaffold (a small infra sprint),
(b) Wolf bootstrap (the planned next chapter,
now with one more bot to create), and
(c) capital activation (still the gate to
live mode). Sprint 17 does not move any of
those forward by itself.

## Sprint 17 Decisions

Executed in a follow-on session from the planning sprint. Plan in
**Sprint 17 Plan** above executed in full, with the two deviations
noted under **Closed** and one bundled-scope expansion.

### Russ's confirmed answers to the four follow-up questions

1. **Hermes telemetry exposure** — unknown at plan time. Russ's
   guidance: Overwatch must investigate on first session and surface
   the measured exposure (model id, input / output / cached token
   counts, wall-clock latency, persona attribution) as an
   `open-question` cross-posted to Wolf if any field is missing.
   Productivity panels render with a "telemetry partial" banner until
   the gap closes. Closing the gap is a Hermes Agent task (Wolf-
   prioritized), not an Overwatch task. Russ also surfaced three
   adjacent facts that landed in the prompt: all bots use **OpenAI
   ChatGPT and possibly xAI Grok** (Anthropic Claude is NOT currently
   in use — the rate card is keyed accordingly); the **VPS joins
   Russ's Tailscale ring** (Overwatch's reach path); and the **home
   rig with 22 GB VRAM** is a Wolf-adjudicated cost lever for limited-
   context local LLM operations (Overwatch surfaces a
   `cost-lever-candidate` observation, Wolf decides, Data Engineer
   implements any routing change).
2. **Web framework** — Python-only on the VPS, **FastAPI + thin
   responsive frontend**, **mobile-first responsive that scales
   gracefully up** to richer desktop monitor layouts. Server-rendered
   desktop-only stacks (plain Streamlit, plain Dash without
   responsive theming) are disqualified at the scaffold stage. Visual
   identity aligned with the desk's design language.
3. **Ack / archive persistence** — recommended (a) **dashboard-local
   SQLite** for the hot path (one row per click goes to
   `overwatch-dashboard.sqlite` next to the FastAPI process) with a
   **daily Overwatch roll-up `observation`** for the audit trail into
   Mnemosyne. Russ accepted. Mnemosyne banks are never mutated by UI
   clicks; UI session state is the wrong shape for an institutional
   bank.
4. **Pre-bootstrap or post-bootstrap?** **Pre-bootstrap.** Sprint 17
   ships the persona prompt + dashboard spec + metric contracts +
   thresholds + top-N scorer + rate card now. The actual web
   application scaffold is a separate sprint (Russ + Data Engineer),
   slotted post-bootstrap or pre-bootstrap at Russ's discretion. Wolf
   bootstrap remains the chapter after Sprint 17.

### Bundled scope expansion

Russ paraphrased mid-session: "80/20 is not a hard rule. The general
concept is 'is the juice worth the squeeze'? Is there a reasonable
ROI that will come from the improvement type thing. I'm looking for
'bang for the buck' decisions." Bundled into Sprint 17 two ways:

- **Improvement Desk persona prompt**: new Operating Principles
  bullet ("Is the juice worth the squeeze?") gating every published
  recommendation on cost + benefit estimates, with the corollary
  Failure Modes — a recommendation shipped without a cost / benefit
  estimate downgrades to `observation`; a recommendation proposing to
  double the work envelope of an owning desk for a marginal benefit
  the principle would reject is a contract violation.
- **Project-wide promotion**: new bullet in **Confirmed Decisions**
  framing the principle as a judgment standard every persona honors
  on any improvement, refactor, or instrumentation request, with
  Wolf citing it when adjudicating budget cases. Also captured as a
  new bullet under **Conventions To Honor In Every Persona Prompt**
  so future personas inherit it.

### Files created

- `11-Overwatch/Overwatch.md` — the full persona prompt. Sections per
  `initialization.md` Persona Prompt Conventions: Identity, Mission,
  Inputs (rate card, Hermes telemetry, all ten sibling banks read-
  only, `fills@vN`, regime / friction / mode artifacts, Strat Journal
  entries, incident streams, Improvement Desk artifacts), Outputs
  (rate card, metric contracts, dashboard spec, thresholds artifact,
  top-N scorer, daily metric snapshots, end-of-day Telegram snapshot,
  threshold-crossing cross-post to Wolf, ack / archive daily roll-up,
  cost-lever observations), Operating Principles (publisher-only /
  no-actuator; ack / archive in dashboard-local SQLite + roll-up
  observation; carve-out audited; reviewer-of-the-reviewer named;
  Improvement Desk boundary drawn; mobile-first scaling up; visual
  identity; self-metering on own dashboard; cadence; thresholds
  first-class; juice-worth-the-squeeze; no editorializing; cross-
  desk learning is Improvement Desk's; mode awareness; hard rails
  out of scope; independent thinker / escalate to Wolf; no
  hallucination; terse on-topic), Telegram Protocol (own-topic
  end-of-day snapshot; Wolf cross-post on threshold crossing or
  breach; Data Engineer cross-post on dashboard health and feed
  contract mismatches; Improvement Desk cross-post on metric-contract
  bumps and clustered revisions; operating persona cross-post on
  48-hour unack'd topic carryover), Mode Awareness (content-invariant
  / routing-sensitive; mode banner on every page; mode segmentation
  when window spans both modes), Persistent Memory (bank `overwatch`,
  read-only on all sibling banks plus `desk-shared`, dashboard-local
  SQLite for UI hot path, scoped reads only, every read logged),
  Read triggers, Write triggers, Self-Reflection loop (retro +
  outcome enabled — NOT on exclusion list; dashboard quality is the
  retro axis), Tooling Needs (FastAPI + thin frontend; Tailscale-
  fronted; dashboard-local SQLite; Hermes telemetry precondition;
  vendor pricing source; home-rig cost lever; scheduled-job runner;
  standard Python toolchain), Failure Modes (carve-out violation,
  mutation of any other bank, missing threshold-crossing post, stale
  rate card, missing clock attestation, panel without phone-layout
  declaration, Productivity tab rendering fewer than eleven rows,
  rail-change recommendation, prompt-revision recommendation,
  cross-post on a bare read).

### Files edited

- `initialization.md` — Personas table gained both row 10 (Improvement
  Desk, **Sprint 16 oversight fix**) and row 11 (Overwatch). Sprint
  Cadence note acknowledges the persona / sprint-index drift for the
  two added personas. The "remaining bots will be created by Wolf
  during his bootstrap sprint" sentence now says "remaining ten bots"
  (was "remaining bots").
- `prompt-context.md` — two new Guiding Principles bullets (Overwatch
  publishes operational state to Russ via the dashboard; Improvement
  Desk recommendations weigh juice vs. squeeze). New section #11
  (Operations Center — The Watch Officer) describing Overwatch's two
  surfaces (dashboard + end-of-day Telegram snapshot), two tabs
  (Productivity, Investment Performance), home page (KPI cards +
  top-10 ack / archive triage queue), publisher-only posture, named
  reviewer-of-the-reviewer, and the Improvement Desk / Overwatch
  boundary. The Improvement Desk closing sentence ("The cross-bank
  read carve-out is the only deviation…") was softened to "one of two
  deviations" naming Overwatch as the other.
- `01-Wolf/bot-creation-runbook.md` — Step 0 #4 bank list gained
  `overwatch` between `improvement-desk` and `desk-shared`. Roster
  table gained row 11 `Overwatch | Overwatch` and the header text
  was bumped from "nine bots" to "ten bots". The Post-Bootstrap
  header was bumped from "When all nine bots are created" to "When
  all ten bots are created". The pinned-roster template gained
  `11. Overwatch       — Overwatch`.
- `10-Improvement Desk/Improvement Desk.md` — new Operating Principles
  bullet **Is the juice worth the squeeze?** (cost + benefit on every
  recommendation; prefer smaller-budget high-yield option; downgrade
  to `observation` if missing). Two new Failure Modes entries
  (recommendation without cost / benefit estimate; recommendation
  proposing to double the work envelope for marginal gain).
  Persistent Memory section's cross-bank read list gained `overwatch`
  and a new sub-bullet explaining the Sprint 17 reciprocal carve-out
  (Overwatch reads `improvement-desk` symmetrically) with the
  Improvement Desk / Overwatch boundary drawn at the publishing
  layer. Telegram Protocol section gained a new cross-post pattern
  with Overwatch (Improvement Desk → Overwatch on metric-contract,
  dashboard-spec, thresholds, and top-N-scorer evolution flags; on
  cascade watches whose downstream affected artifacts include
  Overwatch artifacts; on desk retro themes touching operations
  reporting; and the reciprocal Overwatch → Improvement Desk cross-
  posts on productivity threshold crossings and 48-hour unack'd
  topic carryover).
- Pointer-edits to all nine other existing persona prompts
  (`01-Wolf/Wolf.md`, `02-Signal Desk/Signal Desk.md`,
  `03-Regime Tracker/Regime Tracker.md`,
  `04-Anomaly Desk/Anomaly Desk.md`, `05-Court Room/Court Room.md`,
  `06-Tuner Lab/Tuner Lab.md`,
  `07-Strat Journal/Strat Journal.md`, `08-Idea Man/Idea Man.md`,
  `09-Data Engineer/Data Engineer.md`): Persistent Memory section's
  cross-bank carve-out line extended from "**One exception:**
  Improvement Desk …" to "**Two exceptions:** Improvement Desk … ;
  Overwatch has read-only access to the `<bank>` bank for productivity
  metering and impactful-topic surfacing on the operations dashboard
  (Sprint 17 carve-out). No further cross-bank read carve-out exists."
  Wolf's variant preserves the "Sprint-1 'no bot reads another bot's
  bank directly' invariant holds for every other bot" closing.
  Court Room's variant preserves the verdict-drift audit clause.
  Idea Man's variant preserves the Sprint 8 external-read carve-out
  acknowledgment. Data Engineer's variant preserves the cascade-watch
  tracker clause. Telegram Protocol section gained a new Overwatch
  cross-post bullet on each prompt: productivity threshold-crossing
  headlines to Wolf in Quant Lab HQ when the persona's day-cost,
  day-tokens, day-compute, or tasks-per-day crosses a declared
  threshold in `thresholds@vN`, plus the 48-hour unack'd-topic
  carryover cross-post to the persona's own topic. Wolf's variant
  uses "you actuate" instead of "Wolf actuates" and additionally
  acknowledges the end-of-day Overwatch snapshot in the Overwatch
  topic. Data Engineer's variant adds the dashboard-health-event and
  feed-contract-version-mismatch cross-post routes (Data Engineer
  owns operational health).
- `memory.md` — Sprint Log Sprint 17 row split into a planning row
  (Completed (planning)) and an execution row (Completed). Confirmed
  Decisions gained two new bullets (third cross-bank read carve-out
  reaffirming Idea Man / Improvement Desk / Overwatch as the three
  named exceptions, with their respective reviewer-of-the-reviewer
  paths; bang-for-the-buck ROI principle as a project-wide judgment
  standard). Conventions To Honor In Every Persona Prompt gained
  two new bullets (Improvement Desk / Overwatch boundary; ROI on
  every recommendation). Naming & Voice persona list extended to
  include Improvement Desk and Overwatch. Sprint 17 deferred entry
  moved to **Closed**. This section appended.

### Deviations from the plan

1. **Sprint 16 oversight fixed in-flight.** The Sprint 17 plan in
   memory.md called for editing `initialization.md` to add Overwatch
   as row 11 of the Personas table — but on inspection the table only
   had rows 1–9 (Wolf through Data Engineer). Sprint 16's pre-
   bootstrap alignment pass updated `prompt-context.md` and
   `01-Wolf/bot-creation-runbook.md` to add Improvement Desk as the
   tenth persona, but `initialization.md` was missed. Sprint 17 added
   both rows 10 and 11 in the same edit. **Lesson for future
   alignment passes**: audit ALL three top-level docs
   (`initialization.md`, `memory.md`, `prompt-context.md`) for the
   rostered persona list, not just two.
2. **Scope expanded mid-session per Russ's direction** to bundle the
   Improvement Desk ROI clause and the project-wide bang-for-the-
   buck principle. Originally the Sprint 17 plan was strict about
   "no other edits to any existing prompt"; Russ's mid-session
   direction added one persona prompt edit (Improvement Desk) and
   one Confirmed Decisions bullet (project-wide). Both bundled into
   the same commit per Russ's "lets knock this out all in this
   sprint" direction.

### Out of scope (preserved from the plan)

- **The dashboard web application itself.** Sprint 17 ships the
  persona prompt + spec + metric contracts + thresholds + top-N
  scorer + rate card. The application scaffold (framework choice
  *implementation*, repo scaffold, deployment pipeline, auth scheme)
  is a separate sprint owned by Russ + Data Engineer, with
  Overwatch's spec as input. Framework constraint (Python + FastAPI +
  thin responsive frontend) was set by Russ in Sprint 17 and lives
  in Overwatch's Tooling Needs section, but the actual code is not
  in scope.
- **Hermes telemetry instrumentation.** Overwatch's prompt surfaces
  the exposure measurement as a precondition; Wolf decides during
  bootstrap whether to address instrumentation gaps as budget /
  scope.
- **The actual top-10 scorer weights and threshold values.** v1 ships
  with the weighted-sum defaults named in the spec. Real weights and
  threshold values are learned from Russ's ack / archive patterns
  and Wolf's threshold-crossing responses over the first weeks of
  operation; tuning is ordinary post-Sprint-17 work.
- **Wolf bootstrap.** Remains the chapter after Sprint 17.
- **Any rail change.** Sizing rails and Instrument Scope are
  untouched.
- **Any change to Improvement Desk's Sprint 11 surfaces beyond the
  ROI clause.** The Improvement Desk / Overwatch boundary is drawn
  in §2 of the architectural decisions; no other Improvement Desk
  touchpoint.

### Post-Sprint-17 state

The project is **feature-complete for the prompt-engineering phase
at eleven personas**. Remaining deferred items: (a) the dashboard
application scaffold (a small infra sprint, framework now fixed to
FastAPI + thin responsive frontend), (b) Wolf bootstrap (the
planned next chapter, ten bots to create), and (c) capital
activation (still the gate to live mode).

## Gotchas Learned in Sprint 17

- **Alignment passes must audit all three top-level docs.** Sprint
  16's pre-bootstrap alignment updated `prompt-context.md` and
  `01-Wolf/bot-creation-runbook.md` but missed `initialization.md`'s
  Personas table — Improvement Desk was added to the project in
  Sprint 11 but never reflected in the row count of
  `initialization.md`. Sprint 17 caught and fixed it incidentally.
  For future alignment work: explicitly enumerate
  `initialization.md`, `memory.md`, and `prompt-context.md` in the
  edit checklist when ratifying a new persona or a roster change.
- **Persona prompt line-wrap discipline matters at the writing
  layer.** The first draft of `11-Overwatch/Overwatch.md` came in at
  2096 lines because of over-aggressive line-wrapping (~30 char
  width on the Failure Modes section). Rewriting at 75-char
  wrapping brought the file to 936 lines, comparable to Improvement
  Desk (1010 lines). The lesson: match the wrap width of the
  reference prompt the new persona structurally parallels, not an
  arbitrary terminal-friendly width.
- **Carve-outs accumulate per-prompt pointer-edit cost.** Sprint 11
  shipped a carve-out for Improvement Desk and required nine
  pointer-edits (one per other persona) in Sprint 12. Sprint 17
  added the third carve-out for Overwatch and required ten pointer-
  edits (nine other personas + Improvement Desk, who now also has
  Overwatch reading its bank). The pattern of "carve-out sprint
  followed by housekeeping sprint" remains the right shape, but the
  housekeeping load scales with the persona count. For the fourth
  carve-out (if any), expect eleven pointer-edits.
- **The publisher / actuator split survives a fourth named reviewer-
  of-the-reviewer.** Russ's standing requirement (Sprint 11) that
  any cross-bank-read carve-out name a reviewer-of-the-reviewer
  that closes the loop differently from the others continues to
  hold. Overwatch's path is Russ via the dashboard's own usage
  signal + Improvement Desk's weekly retro on `overwatch`. The
  four paths (Wolf / Court Room / Improvement Desk / Overwatch) all
  resolve through different channels, which is the architectural
  property that makes additional carve-outs safe to add.
- **OpenAI + Grok, not Anthropic, for the rate card.** Russ's
  bots run on ChatGPT and possibly Grok. The Sprint 17 plan's
  example list ("Opus / Sonnet / Haiku / other") in the metric
  table reflected Anthropic ids — wrong for this desk. The rate
  card was written keyed on OpenAI ChatGPT and xAI Grok model ids.
  Future model-related artifacts (cost lever surfaces, model-usage
  panels, latency budgets) should default to the OpenAI + Grok
  family until the operator mix changes.

## Sprint 18 Decisions

- **One-line summary.** Wired the home-rig local-model cost lever
  (`qwen3.5:9b-q4_K_M` at `http://hobonomad.taile65287.ts.net:11435`,
  128K context, one-task-at-a-time) into every persona's Tooling
  Needs section and into the canonical Guiding Principles / Confirmed
  Decisions / Platform & Environment Facts surfaces. Pre-bootstrap.
- **Files edited (13):**
  - `prompt-context.md` — one new Guiding Principles bullet capturing
    the endpoint, the 128K context request shape, the time-
    sensitivity → cloud / non-time-sensitive → local-with-fallback
    decision rule, and the "Wolf adjudicates ambiguity" clause.
  - `memory.md` — Confirmed Decisions: new "Local-model cost lever
    (Sprint 18)" entry. Platform & Environment Facts: new "Local-
    model rig (Sprint 18)" entry naming `hobonomad`, the Docker
    container `ollama_latest`, host port 11435, ~22 GB VRAM, and the
    standing model. Sprint Log: Sprint 18 row.
  - All 11 persona prompts (`01-Wolf/Wolf.md`, `02-Signal Desk/Signal
    Desk.md`, `03-Regime Tracker/Regime Tracker.md`, `04-Anomaly
    Desk/Anomaly Desk.md`, `05-Court Room/Court Room.md`, `06-Tuner
    Lab/Tuner Lab.md`, `07-Strat Journal/Strat Journal.md`, `08-Idea
    Man/Idea Man.md`, `09-Data Engineer/Data Engineer.md`, `10-
    Improvement Desk/Improvement Desk.md`, `11-Overwatch/
    Overwatch.md`) — identical pointer clause inserted at the top of
    each persona's "Known at bootstrap" list under Tooling Needs.
    Wrap width matches the host file's local convention (Data
    Engineer at ~40, Idea Man at ~50, Improvement Desk at ~55, others
    at ~72–75).
- **Speaker variants (two).** Wolf's clause says "**you adjudicate
  ambiguity**" because Wolf is the speaker. Overwatch's clause adds
  "**you meter local-vs-cloud routing per persona on the operations
  dashboard**" because metering is his job. The other nine personas
  see the third-person form ("Wolf adjudicates ambiguity") with no
  metering line.
- **Endpoint discovery.** The standing model is the `qwen3.5:9b-
  q4_K_M` tag (9.7B params, Q4_K_M quantization, native 262144 ctx).
  Two other tags exist on the rig (`qwen3.5:9b-q4_K_M-256k` and
  `qwen3.5:9b`) but are not part of the desk's rail. Other unrelated
  models (qwen3.6, gemma4, glm-flash, deepseek-r1, gpt-oss, etc.)
  also live on the rig and are out of scope for this rail.
- **Why one task at a time.** The home rig has ~22 GB VRAM and the
  Q4_K_M 9.7B model with 128K context consumes most of it. Ollama
  itself will queue inbound requests, but the decision rule
  delegates "wait vs. fall back" to the caller so a long queue does
  not silently block downstream personas.
- **Why never a blocker.** The lever is a cost optimization, not a
  capability. Trade decisions can not be made dependent on local
  availability — the moment a sim → live cycle or any time-sensitive
  surface routes through local-only, the rig becomes a critical
  dependency and a single Tailscale outage or VRAM contention event
  freezes the desk. Cloud rate-card fallback preserves the lever as
  best-effort.
- **No contract changes; no classifier bump; no skill changes.** The
  rail is a routing-layer concern that lives at the prompt /
  decision-rule layer. Mnemosyne banks are untouched. The `wolf-
  memory` skill is untouched. The `instrument-scope-classifier`
  artifact is untouched.
