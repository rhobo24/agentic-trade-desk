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

## Platform & Environment Facts

- **Hermes Agent** is the existing agent platform. It is already connected to
  Telegram. We are not building Hermes; we are writing prompts that run on it.
- **Telegram group** "Trade Desk" exists. Topics-enabled. Each bot owns a
  matching topic.
- **Wolf** is already created and is an admin of the Trade Desk group. Wolf is
  wired into Hermes Agent. He will create the remaining bots via BotFather
  during his bootstrap sprint and assign each to its topic.
- **Hosting** is a VPS with ChatGPT/Codex access for uptime work.

## Open Questions / Deferred Decisions

- **Market data provider & broker:** Deferred. The Data Engineer persona
  (Sprint 9) will research the landscape and recommend. Until then, no
  feed/broker is assumed.
- **Capital activation:** $1,000 seed is committed but not enabled until
  multi-week paper-trading success is demonstrated.
- **Holistic self-improvement design pass:** Deferred to after all nine
  persona sprints. The per-bot `retro`/`outcome` loop in the skill prompt
  is the baseline. Revisit cross-persona learning, prompt evolution, and
  any adversarial-review hooks once we can see how the desks actually
  generate and consume lessons in practice.
- **Revalidate Signal Desk after Sprint 9 (Data Engineer).** Signal Desk's
  `requires-L2` primitives and the "consume only from Data Engineer"
  boundary depend on the feed shape Data Engineer ultimately ships. Once
  Data Engineer's prompt and feed contracts are defined, revisit Signal
  Desk's microstructure primitive contracts and adjust as needed.
- **Revalidate Regime Tracker after Sprint 9 (Data Engineer).** Regime
  Tracker's `requires-macro-feed` overlays (Fed/FOMC calendar, earnings
  calendar, VIX term structure) and any L2-driven regime models are gated
  on Data Engineer's normalized feeds. Revisit overlay contracts and
  model inputs once Data Engineer's prompt and feed contracts ship.
- **Revalidate Strat Journal after Sprint 9 (Data Engineer).** Strat
  Journal's `requires-fill-intake` (the contract by which it publishes
  paper-trade and live fills into Data Engineer's normalized fill feed)
  and `requires-clock-source` (the attestable, monotonic UTC clock the
  Journal stamps every fill against) are the most Journal-specific
  dependencies Data Engineer must ship. Without the fill-intake contract,
  Court Room cannot recalibrate friction and Tuner Lab cannot re-
  parameterize on realized fills. Revisit both contracts after Data
  Engineer's prompt ships, alongside the standard `requires-<feed>`
  gates (`requires-L2`, `requires-options-flow`, `requires-dark-pool`,
  `requires-macro-feed`).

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
  cover, worst case is "sell to zero"). These are non-negotiable and any
  persona involved in sizing or execution must respect them.
- **Mode awareness.** Every persona that touches the trade path must have
  explicit simulation-vs-live behavior and react cleanly to a mode-switch
  event mid-session.
- **Gender note.** All personas are referred to as male purely for
  communication simplicity per Russ's spec. This carries no behavioral weight.

## Naming & Voice

- Use the persona names exactly as defined in `prompt-context.md` (Wolf,
  Signal Desk, Regime Tracker, Anomaly Desk, Court Room, Tuner Lab,
  Strat Journal, Idea Man, Data Engineer).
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
