# HUD toasts

> **Game rules — the despatch lane: what the crown is told, and when.**
> See [[Home]] for the full index. Decision: issue #1056.

## Purpose

The **despatch lane** is the small stack of plates under the cartouche. It is
the moment's voice, not a log. It carries three things only:

1. **The turn clock** — `Turn N — year`, with the market line when the clearing
   printed one. This is the calendar, not news.
2. **The crown's own orders** — a receipt or a refusal for something the player
   just pressed.
3. **Danger to the crown** — a threat that needs a fast reaction.

Everything else is **news**, and news reads on the [Gazette](the-gazette), the
court panel, a dossier or the sheet that owns the subject. Automatic
non-danger news is **Gazette-first**: it is not announced on the lane and then
announced again a turn later on the sheet.

The lane is the same on desktop and on a phone: one plate at a time on a
compact viewport, a short queue behind a battle plate
([DR-20261110-19](dr-20261110-19), [the-gazette](the-gazette) § Not the
Gazette).

## The inventory

Every toast the game can raise belongs to one of the four tables below. When a
change adds a toast, add its row here in the same change.

### 1. The turn clock (`MapPlayTurnFinish._follow_view`)

| Toast | Trigger |
|-------|---------|
| `Turn N — year` | Every End Turn, once the view is live |
| `Turn N — year. <market line>` | The same, when the clearing named a fill the crown took part in |

The market suffix is the shared market book's own line
([world-market](world-market)); the clock never carries another court's news.

### 2. Danger to the crown

| Toast | Source | Trigger |
|-------|--------|---------|
| Land battle line (siege, assault, casualties, medal) | `MapPlayLandTurn.resolve` | The human crown is attacker or defender. A Quick Battle plate replays the clash; the lane's copy is the plate's own line |
| `X falls to Y — its provinces change hands` | `MapPlayLandTurn.apply_capital_loss` | The fallen crown or its conqueror is the human crown |
| `X moves its court to Y` | `MapPlayLandTurn.apply_capital_loss` | The reassigned court is the human crown's |
| Sea battle line (winner, losses, withdrawal) | `MapPlayNavalTurn.resolve` | The human crown is attacker or defender, with or without the naval dispatch plate |
| `N regiments went down with a sunken squadron` | `MapPlayNavalTurn.resolve` | The drowned army was the crown's |
| `N civilians went down with a sunken squadron` | `MapPlayNavalTurn.resolve` | The drowned crew was the crown's |
| `N regiments went down with the sunk hulls — the deck could not hold them` / `N colonists went down with the sunk hulls — the deck could not hold them` | `MapPlayNavalTurn.reconcile_decks` (`NavalDeck.drown_news`) | A shortened deck drowned the crown's surplus; one line per kind, counted |
| Raid line (cargo taken, merchant hull sunk) | `MapPlayRaids._report` | The raid is the **incoming** one, on the crown's own cargo |
| Spy killed or turned (`−8 with …`) | `MapPlaySpies.resolve` | The spy was the crown's, or a rival's spy in the crown's land |
| `Civilian… lost with the province` / `… withdraws from …` | `MapPlayCivilians.settle_stranding` | The crew was the crown's |
| Victory-race warning | `MapPlayGazette.close_turn` | `VictoryStandings.warning` names a crown near its bar |
| Declaration, treaty or offer naming the crown | `MapPlayDiplomacyAi._announcements` | The act's target is the human crown |
| `X's army marches into Y` | `MapPlayArmyAi._report_march` | A rival host enters a crown province |
| `X's army storms ashore at Y` | `MapPlayInvasionAi._report_landing` | A rival host lands on a crown province |
| `X's fleet is sighted in the Y` | `MapPlayFleetAi._report_sighting` | A rival squadron enters charted water on the shown chart |
| `X's squadron at/in Y is read — N strength` | `MapPlayFleetIntel.refresh_visibility` | The crown's watch on a rival squadron closes, so her weight joins the plate |
| `The campaign is closed — …` | `MapPlayTurn.end_turn` | End Turn pressed on a decided campaign |
| Victory and calendar-close lines | `MapPlayCampaign.close_victory`, `close_calendar` | The age is decided |

Two rows are intel rather than danger: a sighting and a closed watch. They stay
because no sheet carries them, and a formal strength that appears on the plate
with no word would read as a hidden outcome (`REQ-P2-03`, `REQ-P5-06`). A sail's
own coast note is the order's acknowledgement, not news.

### 3. The crown's own orders

| Group | Source | What it answers |
|-------|--------|-----------------|
| Army orders | `MapPlayArmies`, `MapPlayArmyMuster` | Muster, march, board, rename, split, merge, dismiss, train, field hospital, battle plan: receipt or refusal |
| Navy orders | `MapPlayFleets`, `MapPlayFleetSplit`, `MapPlayFleetCombine`, `MapPlayFleetYard`, `MapPlayFleetMissions`, `MapPlayFleetIntel` | Sail, dock, land, station, split, combine, launch, scrap, chart a coast: receipt or refusal |
| Crew orders | `MapPlayCivilians`, `MapPlayCivilianVoyage`, `MapPlayTraining`, `MapPlayRecruits` | March, begin/cancel work, board, land, sortie, hire: receipt or refusal |
| Works and deeds | `MapPlayImprovements`, `RaiseLedgerPanel`, `MapPlayCivilians._settle_purchase` | Raise, road, rail, batch receipt; a signed deed and its level; a purchase the purse could not close |
| Court acts | `MapPlayDiplomacy`, `MapPlayDiplomacyConsent`, `LedgerOrders`, `EconomyController.report_research` | Offer, answer, alliance, aid, study verdict, order refusal |
| The chart | `MapPlayInput`, `RegionBriefing`, `MapPlayWarp`, `MapPlayFocus` | A tap's answer, a chart's briefing, a crossing, an empty lens reading |
| Muster roll | `CivilianRosterPanel` | Find an idle crew: the refusal, or the crew it names |
| Home fleet | `MapPlayHomeMerge.join` | The one-tap merge and its refusal |
| Load repair | `MapPlayHomeMerge.repair` | A legacy save whose stray squadron rejoined the home fleet |

### 4. The ledger's trouble cut (`EconomyController.resolve_turn`)

The resolved turn speaks only when it asks the crown to act:
`LedgerReportText.turn_summary(report, true)` prints the blockaded coast, the
strikers, an unstaffed ward, an unfunded research slot. **The larder's warning
speaks a turn early** (`LarderRead.warning`, [DR-20261119-11](dr-20261119-11)):
when the closed phase fed every mouth and the next would not, one line names the
shortfall and the hands it takes — `The larder runs short — 2 food; 1 worker
will strike at the next close, masters first.` A phase that already struck keeps
the line to itself, because its summary names its strikers. A quiet turn says
nothing on the lane; the harvest, the deliveries and the finished studies read
on the ledger sheet and the Gazette.

## Off the lane

| Quiet news | Where it reads |
|------------|----------------|
| Regiments re-equipped with a new pattern | Army dossier, muster roll |
| The capital's wall rose (fort tech unlocked) | Province sheet, walls ledger |
| Build/Work completions: a survey's find, a road, a rail, a port, a town, a wall, a ward | The chart, the crew's panel, the province sheet's deposits |
| First contact with a people | The Gazette — World page |
| The spy court despatch (up to eight lines per shadowed court) | The court panel's **COURT REPORTS** ([civilian-units](civilian-units) § Spy) |
| A rival's battles, falls and court moves | The Gazette — World and Courts of interest |
| Diplomacy between two other courts | The Gazette — World |
| A rival's port verdicts (re-mooring, sortie, scuttle) | The chart; the Gazette where a province changed hands |
| Prizes the crown's own stations took | The Gazette — Our court |
| The turn's harvest, deliveries and studies | The economy sheet; the Gazette's treasury and study lines |

## Where this page wins

The policy here is newer than the toast deliveries some earlier decisions
named. A spy court digest stays in the court panel and is no longer a toast
([DR-20261110-07](dr-20261110-07) § Delivery), and the despatch lane's copy of
anything the Gazette prints is withdrawn. The rules those pages define — the
digest's lines, its masking, the Gazette's classes — are unchanged.

## Maintenance

- A new toast needs a row above and a set: clock, danger, order, or trouble.
  A toast that does not fit one of those is news and belongs on a sheet.
- Danger copy names the crown's own stake ("our regiments", "the capital").
  A rival-only event never takes the lane.
- Removing a toast must leave its news readable somewhere; name that sheet in
  the row's commit.
