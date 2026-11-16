# Auto mode

**Design intent.** Mid-campaign, the player may hand their own throne to the
same planners the rival courts run and watch the crown play itself: an AFK
continuation of a live campaign, and an honest window onto how the AI behaves
when it holds a player seat. Auto is a **player mode**, not a debug tool — the
campaign keeps its crown, its fog, its calendar, its saving and its defeat.

It is **not** the full-AI observer ([game-setup](game-setup) § Human/AI slot
assignment, [ai-architecture](ai-architecture) § Observer). The observer has no
human seat, seals saving, and advances whole turns at a debug pace. Auto keeps
the human seat, allows saving, and paces the crown's own passes so the results
stay watchable.

## The seat

| State | Who plays | Where it is read |
|-------|-----------|------------------|
| Court in hand | The player | default |
| **Armed** | The player, for this turn | `PlaySession.auto_armed` |
| **Held** | The AI, from the next turn | `PlaySession.auto_active` |

- **Arming** asks for the seat at the close of the turn the player is playing:
  press the AUTO plaque above the chart, choose ENABLE, then close the turn. The
  player's last turn is theirs; the AI takes the next one.
- **Discharging** releases the seat the same way: press DISABLE while Auto runs
  and the AI serves out the turn in flight, then the court answers again on the
  following turn. Both changes are told in the log.
- **End Turn** stays visible and disabled while the AI holds the seat: the paced
  driver presses the turn, not the court.

## Pacing

One tick spends **one of the crown's own passes**, in the order the rival passes
run for any court:

| Tick | Pass |
|------|------|
| 1 | The crown's crews work (civilians) |
| 2 | Expeditions (invasion planner) |
| 3 | Land orders (muster, field hospital, detachments, marches) |
| 4 | Voyages (colonisation planner) |
| 5 | Sails (naval planner) |
| — | Then the rest of the turn: rivals plan, battles resolve, upkeep and the new turn |

The speed seal cycles **PAUSE → 1× (1 s) → 2× (0.5 s) → 3× (0.25 s)**. Pause
freezes the sequence mid-turn; the queue holds and resumes where it stopped, and
a speed change applies to the next tick. A tick whose pass has nothing to do
still costs its second and says so, because a silent turn reads as a broken one.

Every order the pass actually resolved is a line in the **Auto action log**
(“Marches — Naples”, “Raises a regiment — Madrid”, “Crosses the Passage”), so a
turn is never a silent end-of-turn dump. Granularity is one pass per tick: a
court that marches three armies records three lines in one tick.

The plate under the cartouche prints the newest lines only — seven on the atlas
layout, four on a phone. A busy turn raises more than that, so the **LOG** seal
beside the pace opens the whole kept log: every line the session still holds,
oldest first, each turn under its own heading. The seal's caption counts what
the plate does not print (`LOG +12`), and the sheet **holds the clock** while it
is open, so the lines do not move under the reader; the seat resumes at its pace
when the sheet closes. The log keeps the last 40 lines, so a turn's first orders
are read after the plate has moved on.

## Drawing on the same planners

The seat runs the *published* planners, not a copy: `MapPlayCourt`'s planner
list is narrowed to the crown for one pass (`PlaySession.ai_stage_faction`), so
`MapPlayArmyAi`, `MapPlayFleetAi`, `MapPlayInvasionAi` and
`MapPlayColonisationAi` plan the crown exactly as they plan a rival
([ai-architecture](ai-architecture)). The crown's own ledger is the ledger the
seat reads, so it spends the purse the player sees and never a shadow copy.

What the seat does **not** do, by design:

- It does not **commission works, studies or market trades** on the crown's
  behalf. The crown's household still resolves every turn through its own ledger
  (income, works in progress, upkeep, consumption), exactly as before.
- It does not **declare war or sign treaties**. It answers decisions; it does
  not open them.

Those are the crown's own offices, left to the player. An autonomous war chest
and a self-directed college would change what the campaign *is*, not just who
presses the button.

## Read-only while it runs

The chart stays **pannable**, every marker and province still **selects**, and
the dossiers, ledgers, college, court and pause menu still **open** — the player
keeps watching. Every order they raise is refused: a march, a sail, a civilian's
work, a detachment, a muster, a market bid, a production row, a study, a funding
change, a diplomatic order, an estate order, a town upgrade. The pause menu and
saving stay live (see below).

## No interruptions

AFK must not stall on a modal.

- **Consent** — a call to arms, an intervention, a rival proposal — is answered
  in the crown's interest without opening the court: alliances are **honoured**
  (the crown joins its ally against the aggressor), and wars it did not choose
  and offers it did not ask for are **declined**. Each answer is logged.
- **Battles** involving the crown resolve as **Quick Battle** with the standing
  plan the player set ([quick-battle](quick-battle) § The crown's plan), and no
  plate is raised. The despatch line still reports the outcome.
- The campaign still ends: the crown can be defeated, win, or run out the
  calendar while the AI holds the seat.

## Saving and loading

Saving during Auto is allowed and carries the campaign, not the mode. **A load
always leaves Auto off**: the seat flags, the pace and the action log are live
session state and are never written to a slot
([campaign-persistence](campaign-persistence) § Snapshot contract).

## Implementation notes

| Module | Owns |
|--------|------|
| `MapPlayAuto` | The seat's lifecycle, pace, log, consent policy and the staged passes |
| `AutoBar` | The AUTO seal, badge, speed control, the LOG seal and the pacing tick |
| `AutoLogPlate` | The action-log plate and the whole-log sheet it opens |
| `AutoLogSheet` | Every kept log line, oldest first, turn by turn |
| `MapPlayTurn.auto_turn` | The driver's turn: consent answered, then the seat staged |
| `MapPlayTurnFinish.run / finish` | The turn opens on the seat and resumes after it |
| `MapPlayCourt.planning_factions` | Which courts a pass may plan (`ai_stage_faction`) |

The seat is derived state: nothing about Auto is saved, and no rule outcome is
decided in the driver — the planners and the rules modules own every outcome
(REQ-P2-03, REQ-P3-02).
