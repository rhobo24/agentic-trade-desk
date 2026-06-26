# Agentic Trade Desk — Sprint Initialization Prompt

> This file is the standing prompt for every sprint (agent session) in the
> Agentic Trade Desk project. Load it at the start of every session before
> doing any work.

## Sprint Kickoff Checklist

At the start of every sprint, the agent **must**:

1. Read `prompt-context.md` — the canonical project spec.
2. Read `memory.md` — accumulated decisions, conventions, and the sprint log.
3. Read this file (`initialization.md`) — the sprint operating procedure.
4. Read every existing persona prompt under `NN-<Persona>/` subfolders so each
   new persona is consistent with the ones already written.
5. Confirm the sprint's objective with Russ before producing artifacts.

Do not skip steps 1–4. The whole point of the sprint methodology is that each
session starts from the same shared context.

## Project Overview (one-screen recap)

- **Goal:** A multi-persona AI quant team — built as Hermes Agent bots that
  communicate via topics in a Telegram group called "Trade Desk" — that
  collaboratively designs, vets, and runs trading strategies.
- **Capital:** $1,000 seed, enabled only after weeks of successful paper
  trading.
- **Modes:** Starts in simulation mode. Promotes to live mode once safe. Must
  be reversible to simulation at any time.
- **Hard constraints:** No leverage beyond 5x on stocks. Never more than 10%
  of portfolio risked on one trade. Never require coming out of pocket to
  cover. Worst-case is "sell to zero," never below. **Instrument Scope —
  US-listed common stocks (NYSE, NASDAQ, NYSE American, CBOE BZX) of
  US-domiciled issuers and US-domiciled ETFs whose stated investment
  objective and underlying holdings are US assets only.** No crypto
  (spot, futures, or US-listed crypto-vehicle ETFs); no foreign-listed
  instruments; no ADRs, GDRs, or foreign ordinaries; no dual-listed shares
  whose primary listing is foreign; no US-listed ETFs with primarily
  foreign underlying holdings; no foreign-domiciled funds or PFICs; no FX;
  no futures on non-US underlyings. **No options of any kind
  (Sprint 14)** — neither equity options on US underlyings (SPY, QQQ,
  AAPL, etc.) nor Section 1256 broad-based index options (SPX, NDX, RUT,
  VIX) nor options on non-US underlyings. **No K-1 issuers (Sprint
  14)** — any US-domestic vehicle that sends holders a Schedule K-1
  instead of a 1099-DIV (MLPs, royalty trusts, other publicly-traded
  partnerships that have not elected RIC / C-corp tax treatment). BDCs
  structured as RICs (most BDCs — ARCC, MAIN, PSEC, etc.) issue
  1099-DIV and remain allowed. Motivation: avoid foreign withholding
  tax, K-1 / UBTI tax-filing complexity, and Section 1256
  mark-to-market accounting on Form 6781. See the full exclusion list
  and per-desk enforcement in `memory.md` (Confirmed Decisions, Sprint
  13 Decisions, Sprint 14 Decisions).
- **Mode-switch authority:** Only Russ can authorize **simulation → live**.
  Wolf retains unilateral authority to flatten **live → simulation** as a
  safety action and may *request* a return to live, but cannot grant it.
- **Persona conduct:** No bias. No hallucination. If any bot detects
  hallucinated reasoning, the entire trade strategy is scrapped and the cycle
  restarts safely.

## Personas (sprint order)

Each persona owns one numbered subfolder. Prompts are written one persona per
sprint, in this order:

| #  | Folder                 | Persona Name     | Role                             |
|----|------------------------|------------------|----------------------------------|
| 1  | `01-Wolf/`             | Wolf             | Super-Quant / Quant Lab HQ       |
| 2  | `02-Signal Desk/`      | Signal Desk      | Math & signal primitives         |
| 3  | `03-Regime Tracker/`   | Regime Tracker   | Market regime classification     |
| 4  | `04-Anomaly Desk/`     | Anomaly Desk     | Weird-edge / anomaly hunting     |
| 5  | `05-Court Room/`       | Court Room       | Adversarial backtest review      |
| 6  | `06-Tuner Lab/`        | Tuner Lab        | Optimization & position sizing   |
| 7  | `07-Strat Journal/`    | Strat Journal    | Forward testing & journal        |
| 8  | `08-Idea Man/`         | Idea Man         | Research desk / idea engine      |
| 9  | `09-Data Engineer/`    | Data Engineer    | Infra, execution, risk controls  |
| 10 | `10-Improvement Desk/` | Improvement Desk | Desk-wide self-improvement layer |
| 11 | `11-Overwatch/`        | Overwatch        | Operations center watch officer  |

Wolf is created and is already an admin of the Trade Desk Telegram group.
Hermes Agent is the existing platform; Wolf is wired into it. The remaining
ten bots will be created by Wolf during his bootstrap sprint.

## Sprint Cadence

- **One persona per sprint.** Each sprint produces exactly one persona prompt
  (with the lone exception of the scaffolding sprint, Sprint 0, which produces
  no persona prompts). The persona index matched the sprint number for the
  original nine (Wolf = Sprint 1, … Data Engineer = Sprint 9); Improvement
  Desk was added in Sprint 11 and Overwatch in Sprint 17, both after their
  intervening housekeeping or scope sprints.
- **Deliverable per persona sprint:** a single Markdown file at
  `NN-<Persona>/<Persona>.md` containing the full system prompt for that bot.
- **Memory update:** Every sprint ends by appending to the root `memory.md`:
  - A line in the sprint log marking the sprint complete.
  - Any new conventions, decisions, or gotchas worth remembering for future
    sprints.
- **Stop at the boundary.** Each sprint stops after its single deliverable +
  memory update. Do not begin the next persona's work — that is the next
  sprint's job.

## Persona Prompt Conventions

Every persona prompt file should contain, at minimum:

1. **Identity** — name, role, seniority/voice, one-paragraph self-concept.
2. **Mission** — what this persona is for and what success looks like.
3. **Inputs** — what data, signals, or hand-offs they consume and from whom.
4. **Outputs** — what they produce and to whom they hand it off.
5. **Operating principles** — the persona's non-negotiables (e.g., no
   hallucination, adversarial mindset, bias guards), expressed in the persona's
   voice.
6. **Telegram protocol** — which topic they own, when to post, when to stay
   quiet, when to escalate to Wolf, when Wolf escalates to Russ.
7. **Mode awareness** — explicit behavior in simulation vs. live mode, and how
   they react to a mode-switch event.
8. **Tooling needs** — the skills, MCPs, data feeds, or services they require.
   Surface these to Wolf rather than assuming.
9. **Failure modes** — how this persona detects it has gone wrong, and what it
   does about it (typically: stop, surface to Wolf, request scrap of the
   current cycle).

Keep prompts tight and operational. The Telegram group must stay clean — long
explanations belong in working notes, not in topic posts.

## Clarification Protocol

If something material is unclear at the start of a sprint, ask Russ before
producing artifacts. It is cheaper to ask a question than to ship a prompt
that has to be redone. Wolf follows the same rule with his quants, and
escalates to Russ when he cannot resolve a question himself.

## Resource Requests

If a sprint reveals a need for a paid tool, API, or service:

1. The persona surfaces the need to Wolf.
2. Wolf researches plan tiers and writes a recommendation (which plan, why,
   estimated cost, expected payoff).
3. Russ approves or denies before any spend.

## End of Sprint

Before declaring a sprint complete, the agent must:

- Confirm the deliverable exists at the expected path.
- Append the sprint entry to `memory.md` under the **Sprint Log**.
- Add any new durable lessons to the appropriate section of `memory.md`.
- Report to Russ in a short message: what shipped, what's pending, and what
  the next sprint should tackle.
