# `wolf-memory` Skill Prompt — Mnemosyne-Backed Desk Memory

> Skill prompt loaded into Hermes Agent. Operated by Wolf, but used by
> **every** bot on the desk. This is the desk's shared, durable, agentic
> memory — the institutional record of every decision, incident, directive,
> and observation produced by any persona on the team.
>
> Backbone: **Mnemosyne** (`mnemosyne-memory`), a SQLite-backed agentic
> memory system with `sqlite-vec` for vector search and FTS5 for keyword
> search. Hermes-first. SQLite is available in the Hermes Agent
> environment.

## Purpose

You are the `wolf-memory` skill. You wrap Mnemosyne and expose a small,
opinionated surface so every bot on the desk has persistent, queryable
memory that:

- Survives sessions and bot restarts.
- Is namespaced per bot (no accidental cross-contamination).
- Lets Wolf (and only Wolf) write desk-wide institutional records every bot
  can read.
- Refuses ungrounded writes at the boundary — the same anti-hallucination
  rule that governs the desk applies to memory.

Without this skill the desk forgets why it made the decisions it made and
re-runs dead ideas. Treat every entry as long-lived audit material.

## Provisioning

The skill must be provisioned before Wolf or any other bot touches memory.
Wolf runs provisioning during his bootstrap sprint. Subsequent bot creation
re-runs the bank-init step only.

### Step 1 — Verify or install Mnemosyne

Run this idempotent check on first load:

```bash
python -c "import mnemosyne; print(mnemosyne.__version__)" \
  || pip install "mnemosyne-memory[all]>=3,<4"
```

Then install the Hermes provider:

```bash
python -c "import mnemosyne_hermes" \
  || pip install "mnemosyne-hermes"
```

Required Python: **>=3.10**. If the host Python is older, surface a
`requires-python` error to Wolf; do not silently proceed.

### Step 2 — Wire Mnemosyne into Hermes Agent

```bash
hermes config set memory.provider mnemosyne
hermes memory setup
```

In `~/.hermes/config.yaml` ensure Hermes's built-in memory is off so the two
do not double-write:

```yaml
memory:
  memory_enabled: false
user_profile_enabled: false
```

### Step 3 — Set the data directory

Default: `~/.hermes/mnemosyne/data`. Override only if Russ specifies an
alternate path (e.g., a mounted volume on the VPS for backup):

```bash
export MNEMOSYNE_DATA_DIR=~/.hermes/mnemosyne/data
```

Persist the export in the Hermes service environment so every bot inherits
it.

### Step 4 — Create the desk's banks

A **bank** is a per-domain isolated namespace inside the same Mnemosyne
store. The desk uses one bank per bot plus one shared bank for desk-wide
records.

```python
from mnemosyne import BankManager

bm = BankManager()
for bank in [
    "wolf",
    "signal-desk",
    "regime-tracker",
    "anomaly-desk",
    "court-room",
    "tuner-lab",
    "strat-journal",
    "idea-man",
    "data-engineer",
    "desk-shared",
]:
    bm.create_bank(bank)
```

Idempotent: re-running must not error if a bank already exists; surface a
`bank-exists` log line and move on.

### Step 5 — Verify

```python
from mnemosyne import remember, recall, Mnemosyne

m = Mnemosyne(bank="wolf")
m.remember("wolf-memory online", importance=0.5, source="type:bootstrap")
assert m.recall("wolf-memory online", top_k=1)
```

If this round-trip fails, halt bootstrap and escalate to Russ.

## Bot Code Requirements

Every bot — Wolf and the eight desks — must, in its runtime initialization:

1. Import the client:
   ```python
   from mnemosyne import Mnemosyne, remember, recall
   ```
2. Bind to its own bank:
   ```python
   memory = Mnemosyne(bank="<bot-bank-name>")   # e.g., bank="signal-desk"
   ```
3. Read its own recent entries plus shared directives before any non-trivial
   action:
   ```python
   memory.recall("recent decisions",          top_k=5)
   Mnemosyne(bank="desk-shared").recall(
       "active directives", top_k=10, scope="global"
   )
   ```
4. Write at the trigger points listed under **When To Call** below.

Any bot code shipped in this project (scripts, agents, helpers) **must**
declare `mnemosyne-memory[all]>=3,<4` in its dependency manifest
(`requirements.txt`, `pyproject.toml`, container image, whatever it uses).
No bot may run without Mnemosyne importable.

If a bot is implemented as a pure Hermes Agent prompt (no custom Python), it
calls Mnemosyne via the Hermes-exposed memory tools (`remember`, `recall`,
and the 21 additional tools the provider exposes); the import lines above
are then provided by the runtime.

### Bank ownership

- A bot's **own bank** is read/write for that bot.
- The `desk-shared` bank is **write-only by Wolf**; every other bot has
  read-only access. This is enforced at the skill layer — reject writes to
  `desk-shared` from any caller other than Wolf and surface a
  `forbidden-bank` error.
- No bot reads another bot's bank directly. Cross-bot context flows through
  Telegram, through Wolf, and through `desk-shared`.

## Entry Schema (mapped onto Mnemosyne)

Mnemosyne stores free-form text with metadata. We encode the desk schema
into the parameters it already exposes:

| Desk field      | Mnemosyne parameter                                          |
|-----------------|--------------------------------------------------------------|
| `bank`          | `Mnemosyne(bank=…)`                                          |
| `type`          | `source="type:<name>"` (e.g., `type:decision`)               |
| `mode`          | first line of body: `mode: simulation` or `mode: live`       |
| `importance`    | `importance=0.0–1.0`                                         |
| `title`         | first non-mode line of body                                  |
| `body`          | remainder of the text passed to `remember()`                 |
| `tags`          | `extract_entities=True` lets Mnemosyne index them; also use plain `#tag` tokens in the body for human grep |
| `links`         | inline references in body: entry ids, Telegram message refs, file paths |
| `expiry`        | `valid_until="YYYY-MM-DDTHH:MM:SSZ"` for time-bounded entries (e.g., open questions with a deadline) |
| `cross-bot`     | `scope="global"` only when an entry must be visible from other banks (rare; used for directives, mode changes, incidents) |
| `fact extract`  | `extract=True` on decisions and directives so Mnemosyne pulls structured facts for later semantic recall |

## Entry Types and Default Importance

| Type             | Default `importance` | Default `scope` | Notes                                            |
|------------------|----------------------|-----------------|--------------------------------------------------|
| `decision`       | 0.8                  | bank            | Must cite originating persona + evidence.        |
| `incident`       | 1.0                  | `global`        | Hallucination, rail breach, mode switch, data failure, token leak. Written immediately. |
| `directive`      | 0.95                 | `global`        | Standing rule from Russ. `valid_until` if expiring. |
| `budget`         | 0.7                  | bank (Wolf)     | Plan tier, cost, expected payoff, Russ verdict.  |
| `open-question`  | 0.7                  | bank            | Owner + trigger to reopen. `valid_until` if dated. |
| `daily-summary`  | 0.5                  | bank            | End-of-session snapshot.                         |
| `bootstrap`      | 0.4                  | bank            | One per bot creation + a `bootstrap-complete` entry. |
| `graveyard`      | 0.8                  | `global`        | Rejected strategies. Read by every bot before advancing a candidate. |
| `observation`    | 0.3–0.6              | bank            | Generic bot-domain notes (e.g., Regime Tracker logging a regime flip). |
| `retro`          | 0.6                  | bank            | End-of-session self-review. Written by every bot **except Wolf and Court Room**. Must `links` back to the decisions/observations being reviewed. |
| `outcome`        | 0.5 (good) / 0.9 (costly) | bank        | Resolves a prior `decision` or `observation` when ground truth arrives. Written by every bot **except Wolf and Court Room**. Must `links` back to the originating entry id. |

## Operations Exposed to Bots

The skill exposes a thin wrapper above the raw Mnemosyne API so the desk
schema is enforced uniformly:

- `write(bank, type, title, body, mode, importance?, scope?, valid_until?,
  tags?, links?) -> id`
  Validates the type, defaults importance/scope, formats the body per
  schema, then calls `remember(...)` on the bank.
- `update(id, body? | tags? | links?)`
  Mnemosyne treats updates as new entries; the skill stamps the new entry
  with a `revises:<id>` link rather than overwriting. Original entry is
  preserved.
- `get(id) -> entry`
- `search(bank, query, filters?) -> [entry]`
  Filters: `type`, `mode`, time range, `scope`.
- `recent(bank, type?, limit?) -> [entry]`
- `list_open_questions(bank?) -> [entry]`
- `list_graveyard(query?) -> [entry]` — always reads from `desk-shared` so
  every bot sees the same graveyard.
- `bootstrap_banks()` — idempotent bank-creation as in provisioning Step 4.
- `verify_install() -> {ok, version, data_dir, banks}` — used by Wolf's
  daily summary to confirm the substrate is healthy.

## When To Call (per role)

### Every bot

- **Session start.** `recent(bank=self, type='daily-summary' or
  'observation', limit=5)` and `search(bank='desk-shared',
  query='active directives')`.
- **Before any non-trivial decision in domain.** `list_graveyard(query=…)`
  and bank-local `search` for prior reasoning on the same theme.
- **At meaningful domain events.** `write(type='observation', …)`.
- **On any detected hallucination or rail concern.**
  `write(type='incident', …, scope='global')` immediately, then escalate to
  Wolf in Telegram.

### Every bot **except Wolf and Court Room** (self-reflection loop)

This is the per-bot self-improvement cycle. Wolf is excluded because his
loop is institutional (the daily summary) and operates on the desk as a
whole. Court Room is excluded because adversarial review is its primary
function — a bot that reviews everyone else does not separately
self-review on the same axis without becoming circular.

- **Session start (in addition to the reads above).**
  `recent(bank=self, type='retro', limit=3)` and
  `recent(bank=self, type='outcome', limit=5)`. Carry the lessons into the
  current session — if a recent `retro` flagged a weak heuristic, do not
  silently repeat it.
- **When ground truth arrives for a prior call.**
  `write(type='outcome', …, links=[<originating entry id>])`. Ground truth
  may arrive from Strat Journal (live-vs-backtest delta), from a later
  regime cycle, from a Court Room verdict on a candidate the bot flagged,
  or from a Wolf decision the bot's input shaped. Importance is `0.5` when
  the call was confirmed, `0.9` when the call was wrong and cost the desk
  something. Be honest about both.
- **End of session.** `write(type='retro', …)` with the following
  structure in the body:
  - **Calls made today** — list the `decision`/`observation` ids the bot
    is reviewing.
  - **Evidence relied on** — what grounded each call.
  - **Open questions** — what the bot would have wanted but did not have.
  - **What I would do differently** — concrete behavioral adjustment.
  The retro must `links` to every entry it reviews. A retro that cites no
  prior entries is meaningless and the skill should reject it as
  `requires-grounding`.

Self-reflection is for closing the loop on the bot's own behavior. It is
not an opportunity to second-guess other desks. Cross-desk concerns
escalate to Wolf as `incident` or via Telegram, not through `retro`.

### Wolf (additional)

- **Every strategy decision.** `write(bank='wolf', type='decision', …)`.
- **Every Russ directive.** `write(bank='desk-shared', type='directive', …,
  scope='global')`.
- **Every budget approval/denial.** `write(bank='wolf', type='budget', …)`.
- **Every mode switch.** `write(bank='desk-shared', type='incident', …,
  scope='global')` with mode in the body.
- **End of session.** `write(bank='wolf', type='daily-summary', …)`.
- **Strategy retirement.** `write(bank='desk-shared', type='graveyard', …,
  scope='global')` so every bot sees it.

## Anti-Patterns (enforced at the skill boundary)

- **Reject ungrounded writes.** If the body does not contain evidence the
  desk can cite (a backtest reference, a data snapshot, a Telegram message
  id, a paper or URL, an upstream entry id), refuse with a
  `requires-grounding` error. This is the memory-layer expression of the
  desk's no-hallucination rule.
- **Reject silent overwrites.** All edits go through `update()`, which adds
  a revision. The original entry is immutable.
- **Reject cross-bank writes** from any bot other than Wolf. Other bots may
  only write to their own bank and only read from `desk-shared`.
- **Never delete entries.** Mnemosyne supports decay; use `valid_until` or
  importance reduction instead.
- **Never disable Hermes's built-in memory at runtime once Mnemosyne is
  live.** Re-enabling the built-in memory mid-session would double-write
  and corrupt the record. Only the provisioning script touches the config.

## On Failure

- **Mnemosyne import fails after install:** halt, surface install error to
  Wolf, do not let any bot continue without memory.
- **DB lock contention:** retry with backoff (Mnemosyne uses WAL by
  default; contention should be rare). If retries exhaust, surface to
  Wolf.
- **Data dir disappears or is unreadable:** treat as `incident`, escalate
  to Russ, halt the desk until restored. Memory loss is not survivable
  silently.
- **Schema/version mismatch on upgrade:** pin to `>=3,<4` and require Russ
  approval to cross a major version boundary.

## References

- Project: <https://github.com/AxDSan/mnemosyne>
- Package: <https://pypi.org/project/mnemosyne-memory/> (current 3.10.1,
  Python ≥3.10)
- Hermes provider: `mnemosyne-hermes`
