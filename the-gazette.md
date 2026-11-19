# The Gazette

> **Game rules — the turn-start Gazette and its archive.**
> See [[Home]] for the full index. Decision: [DR-20261110-14](dr-20261110-14).

## Purpose

The **Gazette** is the human crown's news sheet. It collects **news of interest**
from the last resolved turn and presents each item in **thick imperial /
colonial prose**. It is the campaign's public voice for what matters to the
player — not a second chronicle, spy despatch, or toast channel.

Calendar stamps use [turn-time-mapping](turn-time-mapping) (`Year Y (Turn N)`).

**The state of the age.** The live sheet also prints, at its foot, the race for
the military victory: the crown's **Old World** holdings against its own bar,
the leader and the calendar, read from the same numbers the victory check acts
on ([victory](victory) § Victory Check, [DR-20261112-05](dr-20261112-05)). A
past sheet in the archive carries no standing.

## When it appears

- **First open:** at the **start of turn 2** and every later turn. Turn 1 never
  opens a Gazette (nothing has resolved yet).
- **Source turn:** the Gazette shown at the start of turn *T* narrates the
  resolved events of turn *T − 1*.
- **Empty sheet:** if that prior turn produced no qualifying items, the sheet is
  **filed but not raised**; the history screen still records an empty entry for
  that turn so the archive has no gaps.
- **The sheet:** the Gazette auto-opens as **the one full-screen sheet every bar
  door uses** — a dim wash that takes the pointer, the door's own whole room,
  one dismiss (or the back gesture) clears it. The news is read on the sheet,
  not skimmed beside the chart ([DR-20261119-10](dr-20261119-10); `REQ-P1-05`,
  `REQ-P1-07`, `REQ-P5-06`). Phone and desktop share the same path
  (`REQ-P5-07`).

## Classes

Every item belongs to exactly one class. Classification is exclusive, in this
order:

1. **Our court (player events)** — the human Great Power is a party to the
   event (war, peace, battle, capture, raid, tech finished, treasury shock, and
   the rest of the player catalog below).
2. **World** — a public epoch-scale fact that does **not** already qualify as
   Our court (GP–GP war or peace between others, a Minor absorbed or a Tribe
   colonized, a Great Power's terminal fall, first contact with a people when
   that contact is public knowledge).
3. **Courts of interest** — an event whose parties include at least one
   **watched** court and none of the human crown, drawn from the same kind of
   acts those courts do (diplomacy, land and sea battles, provinces taken or
   lost), **at the tier of knowledge the crown holds** (§ What the crown can
   know).

Display order on the plate and in the history screen: **World**, then **Our
court**, then **Courts of interest**. Within a class, resolution order for that
turn. **No hard cap** — every qualifying item is printed.

## Courts of interest (watchlist)

- **Seed (initial):** every faction the human crown holds an **Embassy**,
  **NAP**, **formal alliance**, or **war** with is on the watchlist when the
  campaign begins (and is re-seeded onto the list when such a bond is first
  formed, if the player has not already removed that court).
- **Player edit:** the human may **add** or **remove** any discovered faction
  (Great Power, Minor, or Tribe) on a watchlist editor reachable from the
  Gazette and from the history screen. Removals stick even if Embassy/war
  remains; additions stick after peace.
- **Persistence:** the watchlist is saved with the campaign
  ([campaign-persistence](campaign-persistence)).

## What the crown can know ([DR-20261110-28](dr-20261110-28))

Watching a court does not confer sight. Every item prints at the tier of
knowledge the human crown holds at turn close:

| Tier | Items | Gate |
|------|-------|------|
| **Public** | A court's diplomatic acts | Both parties nameable by the crown; no chart, no spy |
| **Charted** | A watched court's land and sea battles, and the provinces it took or lost | The crown's own chart holds that province or sea zone at `fogged` or better |
| **Shadowed** | A rival court's finished technologies | Never on the sheet — a spy's court report and the court dossier ([DR-20261110-25](dr-20261110-25)) |

- **No numbers for another court.** A watched court's battle line names the
  place, the winner and the beaten side (and the holder of the water after a
  withdrawal) but never prints its losses in regiments or hulls. The crown's own
  battles, captures and losses always print their numbers — on a won field and a
  kept sea as well as a lost one, both sides' dead in the crown's own voice
  (`2 of our regiments are lost`), and never a zero for a side that left nobody
  ([DR-20261119-07](dr-20261119-07)).
- **Withheld means absent.** A battle in uncharted water, or a study no spy
  witnessed, adds no line; a turn with nothing left to print is archived as an
  empty sheet.
- **Charting and shadowing are the paths.** `explore` and a squadron's voyage
  chart a place ([fog-and-exploration](fog-and-exploration)); a Spy in a rival's
  land earns that court's reports ([civilian-units](civilian-units) § Spy).

## Item catalog (v1 — full, not deferred)

Structured events only; prose is a template over the structured payload. New
kinds may be added later by amending this page; **nothing listed here is
deferred**.

### World

- GP–GP declaration of war or peace (human not a party)
- Minor Nation absorbed (Join Empire) or Tribe colonized
- Great Power terminal fall
- First contact with a people, when that contact is public to the viewing crown

### Our court

- The crown's wars, peaces, alliances formed or broken, overtures, calls to
  arms, interventions, aid, subsidies, boycotts, and favoured pacts
- Land and sea battles the crown fought (including sieges and Quick Battle
  outcomes the rules already report)
- Provinces the crown took or lost
- Technologies the crown finished
- Treasury shocks the turn summary already names (deed income, large grants,
  and comparable named ledger events)
- Raids the crown suffered or took as prize ([ships-and-naval](ships-and-naval)
  § Trade and Transport Interception)
- Every Build/work delivery of the crown's own orders, printed on the turn the
  order **resolves** — not the turn it was placed: a worker whose training
  finished, a civilian engaged at the capital, a regiment mustered into the
  Home Army, a hull launched onto the home fleet
  ([workers-and-population](workers-and-population) § Phase placement). One
  thick-voice line per delivery names the tier or unit (and the capital, for a
  civilian, regiment or hull); a hull keeps the name it was christened with. An
  order the turn could not keep is spoken to the court in the moment, never
  printed here ([military-armies](military-armies) § Home Army,
  [civilian-units](civilian-units) § Training,
  [ships-and-naval](ships-and-naval) § Ship muster and the breaker's yard)

### Courts of interest

For each watched court that is not the human crown: that court's own diplomatic
acts (public), the land and sea battles it fought and the provinces it took or
lost (charted, no casualty numbers), at the tiers above. A watched court's
finished technologies are **not** on the sheet; they are a spy's finding
([DR-20261110-28](dr-20261110-28)).

## Prose

Every printed line uses a **thick imperial voice** (period gazette rhetoric —
majesty, the glove cast, prizes taken — not a dry ledger restatement). One
register for all three classes. Templates fill only PlayerView-safe names and
public map names; they never invent rules outcomes.

## PlayerView and masking

- Undiscovered parties read **Unknown faction**, matching the court chronicle
  ([diplomacy](diplomacy) § Diplomatic History).
- Fog-hidden military detail never becomes news: a battle or capture appears
  only when the viewing crown is a party, owns the place, or holds it on its own
  chart at `fogged` or better. A watched court's casualty counts never appear.
- Relation scores, hidden agendas, and private stockpiles never appear.
- Tiers and their gates: § What the crown can know
  ([DR-20261110-28](dr-20261110-28)).

## History screen

- The Gazette and **every prior turn's sheet** are readable in a **history
  screen** (newest first, same class order and prose).
- The history is **unbounded** within a campaign and **saved** with it.
- Opening history is the same sheet as the turn-start news, one tab back, raised
  on demand from the cartouche's GAZETTE seal ([DR-20261119-10](dr-20261119-10)).
- **Read by class ([DR-20261115-06](dr-20261115-06)).** The screen carries a
  reading filter — **All news · The world · Our court · Courts of interest** —
  each chip tallying the lines of that class the whole archive holds. `All news`
  is the archive as filed, quiet turns included; a class filter walks only the
  sheets that hold a line of the class and prints only those lines, in the
  sheet's own class order and prose. The walk counts the pages it walks
  (`<n> of <m>`), a filter that matches nothing says so, and the filter is the
  reader's — it is not saved with the campaign.

## Not the Gazette

| Channel | Role |
|---------|------|
| Court chronicle | Pair-scoped diplomatic history in the court panel |
| Spy court reports | Last-turn despatch under a shadowed crown's chronicle |
| HUD toasts | The turn clock, the crown's own order acks, and danger — never routine news ([hud-toasts](hud-toasts)) |

The Gazette **selects and narrates**; it does not replace those channels. It is
the **first** home for automatic news: the despatch lane does not announce a
turn's work and the sheet repeat it at the next turn's open. The lane speaks
only for the clock, the crown's own orders, and news that needs a fast reaction
— the policy and the full inventory live on [hud-toasts](hud-toasts).

## Current product

Defined by [DR-20261110-14](dr-20261110-14), with its masking sentence resolved
by [DR-20261110-28](dr-20261110-28), its archive's reading by
[DR-20261115-06](dr-20261115-06) and its sheet by
[DR-20261119-10](dr-20261119-10). Implementation follows this page in full:
the full-screen sheet from turn 2, three classes, seed + editable watchlist, uncapped
sheets in World → Our court → Courts of interest order, thick imperial templates,
a persisted history screen read by class, and the three knowledge tiers — the
crown's own news with numbers, a watched court's battles only where its own chart
reaches and without casualty counts, and no rival study without a spy.
