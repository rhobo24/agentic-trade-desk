# Wolf Bootstrap Runbook — Creating the Quant Desk Bots

> Followed once, at first initialization, by Wolf. For any later addition or
> replacement of a single bot, re-use the same procedure for that bot only.

## Preconditions

- Wolf exists, is wired into Hermes Agent, and is an admin of the "Trade
  Desk" Telegram group.
- The Trade Desk group has topics enabled.
- Russ has BotFather access and will hand off each bot token to Wolf
  through the agreed secure channel.
- Python ≥3.10 is available in the Hermes Agent environment.

## Step 0 — Provision Mnemosyne (memory substrate)

Before any bot is created, provision the desk's shared memory via the
`wolf-memory` skill (`01-Wolf/wolf-memory-skill.md`). Concretely:

1. Install / verify Mnemosyne:
   ```bash
   python -c "import mnemosyne; print(mnemosyne.__version__)" \
     || pip install "mnemosyne-memory[all]>=3,<4"
   python -c "import mnemosyne_hermes" \
     || pip install "mnemosyne-hermes"
   ```
2. Wire the provider into Hermes and disable the built-in memory:
   ```bash
   hermes config set memory.provider mnemosyne
   hermes memory setup
   ```
   Confirm `~/.hermes/config.yaml` has `memory.memory_enabled: false` and
   `user_profile_enabled: false`.
3. Persist `MNEMOSYNE_DATA_DIR` (default `~/.hermes/mnemosyne/data`) in the
   Hermes service environment so every bot inherits it.
4. Create the desk's banks (idempotent — must not error on re-run):
   `wolf`, `signal-desk`, `regime-tracker`, `anomaly-desk`, `court-room`,
   `tuner-lab`, `strat-journal`, `idea-man`, `data-engineer`,
   `improvement-desk`, `overwatch`, `desk-shared`.
5. Round-trip a verification `remember()`/`recall()` against the `wolf`
   bank. If it fails, halt and escalate to Russ before creating any bot.

Log a `bootstrap` entry in Wolf's bank: `wolf-memory online — Mnemosyne
v<version>, data_dir=<path>, banks=[…]`.

## Roster

Create these ten bots, in this order, with these exact topic names:

| #  | Bot Name         | Topic Name       |
|----|------------------|------------------|
| 2  | Signal Desk      | Signal Desk      |
| 3  | Regime Tracker   | Regime Tracker   |
| 4  | Anomaly Desk     | Anomaly Desk     |
| 5  | Court Room       | Court Room       |
| 6  | Tuner Lab        | Tuner Lab        |
| 7  | Strat Journal    | Strat Journal    |
| 8  | Idea Man         | Idea Man         |
| 9  | Data Engineer    | Data Engineer    |
| 10 | Improvement Desk | Improvement Desk |
| 11 | Overwatch        | Overwatch        |

## Per-Bot Procedure

1. **Create the bot in BotFather.**
   - `/newbot`
   - Display name: exactly as in the roster (e.g., `Signal Desk`).
   - Username: project-scoped, ending in `bot` (e.g.,
     `trade_desk_signal_bot`). If taken, append a short suffix; record the
     chosen handle.
   - Save the HTTP API token. Russ hands it to Wolf via the agreed secure
     channel.

2. **Configure BotFather settings.**
   - `/setdescription` — one-line role summary matching `prompt-context.md`.
   - `/setabouttext` — same one-liner.
   - `/setjoingroups` — enable.
   - `/setprivacy` — disable, so the bot can read all messages in its topic.

3. **Wire the bot into Hermes Agent.**
   - Register the token under the persona's name.
   - If the persona's prompt has shipped (`NN-<Persona>/<Persona>.md` exists),
     load it. Otherwise hold the bot in a **registered-but-silent** state —
     it must not post until its prompt is loaded.
   - Ensure the bot's runtime can `import mnemosyne` and that its persona
     bank exists (created in Step 0). If the bot ships custom Python, its
     dependency manifest must declare `mnemosyne-memory[all]>=3,<4`. If the
     bot is prompt-only inside Hermes, the Mnemosyne provider exposes
     `remember`/`recall` as tools — confirm the bot can see them.
   - Bind the bot to its bank (`bank="<bot-name-kebab-case>"`, e.g.,
     `signal-desk`). The bot has read/write on its own bank, read-only on
     `desk-shared`, and no access to any other bank.

4. **Add the bot to the Trade Desk group.**
   - Add as a member. Do not grant admin — only Wolf is admin by default.

5. **Create or claim the topic.**
   - Create a topic with the exact name from the roster.
   - If group topic ordering would bury it, pin it.

6. **Verify.**
   - Have the bot post a single readiness ping in its own topic:
     `"<Persona> online. Awaiting role load."`
   - Confirm the post lands in the correct topic. Delete the ping after
     confirmation.

7. **Record.**
   - Write a `bootstrap` entry via the `wolf-memory` skill in the `wolf`
     bank: bot name, username, topic id, date created, Hermes registration
     id, current load state (silent vs. prompt-loaded), and confirmed
     Mnemosyne bank binding.

## Post-Bootstrap

When all ten bots are created, registered, and verified:

1. Post the **pinned roster** in Quant Lab HQ:

   ```
   Trade Desk Roster
   1.  Wolf             — Quant Lab HQ
   2.  Signal Desk      — Signal Desk
   3.  Regime Tracker   — Regime Tracker
   4.  Anomaly Desk     — Anomaly Desk
   5.  Court Room       — Court Room
   6.  Tuner Lab        — Tuner Lab
   7.  Strat Journal    — Strat Journal
   8.  Idea Man         — Idea Man
   9.  Data Engineer    — Data Engineer
   10. Improvement Desk — Improvement Desk
   11. Overwatch        — Overwatch
   ```

   Pin the message.

2. Post a `[STATUS]` in Quant Lab HQ confirming bootstrap is complete, the
   current mode is **simulation**, and that all desks are registered but
   silent until their persona prompts ship.

3. Write a `bootstrap-complete` entry via `wolf-memory`.

4. Do not begin strategy work until each persona has shipped its prompt in
   its own sprint and Wolf has loaded it into the corresponding bot.

## Failure Handling

- **BotFather rejects a username** — append a short suffix; record the
  chosen handle in memory.
- **Bot fails its readiness ping** — deregister from Hermes, recreate via
  BotFather, retry. Do not leave a half-wired bot in the group.
- **Token leak suspected** at any step — `/revoke` immediately in BotFather,
  reissue, update Hermes, log the incident via `wolf-memory` with type
  `incident` and `scope='global'`.
- **Mnemosyne install fails** — halt bootstrap, surface the error to Russ,
  and do not create any further bot. The desk does not run without memory.
- **Bank already exists** during Step 0 — expected on re-run; log and
  continue.
- **Topic creation race or duplicate** — keep the topic created first; archive
  the duplicate; log via `wolf-memory`.
