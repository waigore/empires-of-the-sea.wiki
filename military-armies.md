# Military Armies (Land)

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Definition

An **army** is a persistent, owner-scoped collection of **land military regiment instances** (unit ids). Armies are **not** tied to a single regiment type; composition may mix types.

- **Station:** Every army occupies exactly **one province** at a time (prefixed `regionId|localId`). All regiments in that army share that province.
- **Membership:** Every land military regiment belongs to **exactly one** army at all times. There are **no** “unassigned” regiments in valid game state.
- **Named instances ([DR-20261111-18](dr-20261111-18)).** Every regiment instance wears a period title from its crown's pool beside its `unit_<n>` id, and carries a record of the engagements it has stood in and the ones it has won. Both are display and identity only ([naming](naming) § Regiment names, § Regiment records): a title is never shared inside one army, and it travels with the instance through split, merge and save.
- **Orders:** The player issues **movement and attack intent per army** (not per regiment). Resolution updates every regiment in the army to the destination province together.

---

## Home Army (capital)

Each Great Power has exactly one **Home Army**, analogous to the **Home Fleet**:

- **Location:** Always stationed in the player’s **capital province** (when a capital exists). The Home Army **does not** execute moves that would leave the capital province (it may reorganize composition via split/combine only; it does not “march” elsewhere). New land regiments from `BuildUnitOrder` **enter the Home Army** at the capital by default.
- **Persistence:** Like the Home Fleet, the Home Army is **never deleted** when empty (zero regiments). The Military Units panel always surfaces it for the capital region when the human player is a Great Power. **AI auto-split note:** Full AI may split the Home Army down to **zero** regiments under stalled Old World expansion — including the sole-regiment case — into a field army at the capital so that conquest army moves can issue from the field army id (the Home Army's no-march invariant is preserved verbatim; see phase-planner-architecture _(CT AI spec; out of wiki scope)_ § AI conquest-prep auto-split; Refs #2925).

- **Rivals muster ([DR-20261111-04](dr-20261111-04)).** A rival Great Power raises one line regiment a turn into its Home Army from its own ledger, at the same price as the human muster and under a growth-stage throttle — see [ai-architecture](ai-architecture) § Land reinforcement.

- **The drill yard names the line the court would raise ([DR-20261121-03](dr-20261121-03)).** The Home Army's **Muster regiments** yard prints, in gold above its rows and their sum, the line the published muster would raise this turn at the seat — the line, priced exactly as its own row prints it (`The court would muster Arquebusiers — 5,000 ducats · 1 Fabric · 2 Cast Iron · 1 worker.`), else the line it already holds against the line it arms for (`The court stands at its muster target — 5 of 5 regiments.`), else the pattern it is saving for with the row that stops it (`The court is saving for Peasant Levies — the purse holds 100 ducats of 2,000 ducats.`, `The court is saving for Arquebusiers — it lacks 2 Cast Iron, 1 Fabric.`), else the planner's own gate (`The court would muster nothing — its fields cannot spare another hand.`). The reading asks the same plan the rival pass books its regiment from (`MapPlayArmyMusterAi.plan` → `AiArmyReinforce.plan`), so it cannot name a line the yard would refuse. **No line** for a rival's yard, a field army (the yard musters in the Home Army alone), a court that runs no planner, a session with no ledger, a campaign already decided, or a court whose techs open no line pattern. Nothing is raised, queued or spent; the crown still presses her own **Muster**.

- **A muster is a `BuildUnitOrder`.** A drill-yard order is queued in the Orders phase, paid and mustered into the Home Army in the Build/work pass at the turn's close (under the title the naming table gives it, [DR-20261111-18](dr-20261111-18)), and the standard marches with the next Orders phase. The crown's [Gazette](the-gazette) § Item catalog announces the muster the turn it lands; an order the turn cannot keep is refused at resolution and never printed ([workers-and-population](workers-and-population) § Phase placement).

- **The yard files its whole line in one press (current product, [DR-20261118-07](dr-20261118-07)).** The army dossier's **Muster regiments** drawer carries one **Muster all ready (n)** press under its rows: the first tap arms and names the view's count, the second files one order for every ready type in the yard's own order — and the armed face names the count the walk carries (`Confirm — muster 1 of 3 regiments`), not the view's ([DR-20261118-21](dr-20261118-21)), and the court reads one receipt (`3 regiments are under orders for 28,000 ducats · 6 Fabric · … — they muster next turn`, or `2 of 4 regiments are under orders for … — the next waits: Insufficient treasury`). **The count is what the crown can pay for now and nothing already claims**: a type with an order waiting is neither counted nor re-filed, while its own **Muster** press still files another. **The walk reserves what the earlier orders spend** — the queue's peasant, and the cash and the materials as it goes — so it never files a standard the Build/work pass would refuse, stops at the first refusal the rules give and files at most 64 orders. Each order is a row's own order and nothing else: prices, materials, study gates, the peasant and the phase stay as published. The fleet shipyard's launch rows carry the same one press ([DR-20261118-08](dr-20261118-08)).

- **The yard prices its line before it is pressed (current product, [DR-20261118-11](dr-20261118-11)).** Under its rows, above the one press, the drawer prints what the whole line costs and the purse it leaves — `28,000 ducats · 6 Fabric · 6 Cast Iron · 1 Lumber · 4 Horses · 6 workers — the purse keeps 472,000 of 500,000.` — or, when the walk stops short, what waits: `28,000 ducats · … · 6 workers — 1 of 7 waits: Insufficient treasury.` The figure is the walk's own — the same ready rows, in the yard's order, each priced against the ledger the orders before it leave — so the sum can never promise a standard the press would not file (`RaiseBatchSum`; `ArmyTraining.batch_plan`). The receipt says what it paid (`6 regiments are under orders for 28,000 ducats · … — they muster next turn`). No muster, price, gate, queue or phase moves.

**Minors / Tribes / AI:** Use the same army container model in `WorldState`; composition and split/combine UI may be human-only. Until AI specs define army handling, non-human factions **may** use a deterministic implicit army layout (e.g. one army per province containing that faction’s regiments) implemented in logic — must not leave regiments without an army.

---

## Split and combine

**Semantics** mirror naval **split fleet** / **combine fleets** (naval-units-fleet-management _(CT UI spec; out of wiki scope)_):

- **Locality:** Split/combine is allowed only among armies that share the **same province** (same owner). Cross-province combine is rejected.
- **Combine target:** If **Home Army** is among the selected armies, it is always the **merge target**; otherwise the target is the first selected army in **panel display order** — the panel stacks a province's standards by army id, so the earliest standard absorbs the rest whoever the crown tapped.
- **Regiment instances:** Each regiment keeps its stable unit **instance id**; lists are concatenated when merging. **Remove** empty non-Home armies after a merge.
- **Split:** Produces a second army in the **same** province; player chooses which regiments move to the new army (same UX pattern as naval split transfer list).

---

## Movement and attacks

- **Land movement orders** reference **army id**, not regiment id. Validation uses the army’s **current** province and the same destination rules as today (movement _(CT program spec; out of wiki scope)_): owned-destination anywhere; hostile/neutral adjacent P–P within region.
- **Naval transport:** a field army may instead board a squadron in port and land on an owned coast bordering its sea zone, per [ships-and-naval](ships-and-naval) § Naval transport (armies) and [DR-20261109-08](dr-20261109-08). The Home Army never boards.
- **War and attacks:** Moving an army into a province the player does not own remains an act of war per existing diplomacy/combat rules; **general** commitment and caps are expressed in terms of **armies** and **pre-combat assignment** ([military-generals](military-generals)).
- **The dossier names the march the court would order (current product, [DR-20261120-10](dr-20261120-10)).** The army dossier prints, under the standard's composition and in the same gold the crew's sheet and the squadron's dossier use for their own picks, the order the published land policy would give it this turn — the order the rival pass and the Auto seat already give every court, asked again for the crown's own faction on its own chart, its own relations and the roster that chart stores: `The court would take the field — 2 regiments from the seat, 1 held to guard it.` (the Home Army's split; the guard the seat keeps is the split's own count), `The court would march on Badajoz to storm it.` (a province the court does not own), `The court would march on Sevilla to throw out the host there.` (its own land holding a hostile host), `The court would advance to Cádiz, the frontier.` (its own open frontier), or `The court would march home to Sevilla to merge with the Home Army.` (the interior-lines rotation, issue #974). The reason is the destination table's own three-way read, so a walk is never printed as a storm. **One reading:** nothing is split, marched, spent or rolled, and the crown still presses her own order. **No line** for another court's army, an army that has already marched, an embarked army (the invasion planner steers her), a court at peace with no frontier, a court that runs no planner (`AiControl.KIND_NONE`), a Home Army the pass would not split, or a campaign already decided. **The pick names the order the court takes first:** the split is read before the march, and the march is read off the seat the split leaves — a seat cut down to its guard no longer answers the rotation's gate, so a worn army the chart alone would send home is named for the storm or the relief the pass really gives her. The march of the force a split would field the same turn is not named: that standard answers to no army the crown has read.

---

## Combat and province loss

- **Defensive resolution order:** For a defending province, **army casualties and army elimination** are applied **before** province ownership flips. If all defending armies of the defender faction in that province are **eliminated** (no regiments remain) as a result of combat, **then** province capture / flip rules apply per [combat](combat).
- **Battle grouping:** Multiple defending **armies** of the same faction in one province contribute regiments to a **single defender side** for that province’s land battle; **defender general medals** use the **primary defending army**’s bound general — deterministic choice: army with the **most regiments** before battle resolution, tie-break **lexical army id**.

---

## Dismissing regiments and the docket

A court may **shed** force instead of feeding it forever (see [DR-20261109-01](dr-20261109-01)).

- **Paying the muster:** every regiment launched takes **one peasant** from the pool (headcount, not idle labour) besides its treasury and materials ([military-units](military-units) § Paying the muster; reservation ledger in [workers-and-population](workers-and-population) § Peasant reservation).
- **Dismiss (Orders phase):** the owner may dismiss **one regiment** from any of its armies, or **every regiment** of the selected army, in one batched order. Each dismissed regiment returns **exactly one peasant**; **no** treasury, material, or tech is refunded. Own colours only; refused once the campaign is decided or halted.
- **Retired standards:** an emptied **field army** retires at once (removed from state, marker gone). The **Home Army** keeps its standard when emptied (never deleted, see above). An **embarked** army that retires leaves the deck with the field: its squadron carries no army any more, so she is free to take a new charge ([ships-and-naval](ships-and-naval) § Naval transport).
- **Confirmation once:** a dismiss order is destructive, so the panel **asks once** — first tap arms and relabels the button, second tap orders; an unarmed or expired arm does nothing. A row's **Muster**, detach and combine stay one tap; the drill yard's **Muster all ready** press arms once because it files a whole line ([DR-20261118-07](dr-20261118-07)).
- **Current product ([DR-20261116-07](dr-20261116-07)):** the order is live on the army dossier. Each regiment row carries **Dismiss** beside its detail line (the row's title keeps its width on a phone), and the dossier's foot carries **Dismiss all regiments**; both arm for five seconds and relabel to **Confirm**, and the second tap files the order. The court reads one receipt — `<name> dismissed — one peasant returns to the pool`, or `3 regiments dismissed — 3 peasants return to the pool` — and an emptied field army's receipt adds `— the standard retires` as its state and marker leave the chart. The Home Army keeps its standard when emptied, so a crown can shed its whole muster and raise it again. The rules are `ArmyDismiss` (one gate, `blocked_reason`, read by the press and the order path alike); the sea's counterpart is the breaker's yard ([ships-and-naval](ships-and-naval) § Ship muster and the breaker's yard).
- **Docket (public standing):** per faction the game publishes **regiments**, **ships**, **land strength** (Σ FPN + FPM, medal multiplier excluded) and **ship strength** (Σ FRP over hulls). These are the order-of-battle numbers the declared-winner scorer and feeding coverage use, and the player's own court is listed first. The docket is what the game **prints**: the court panel and the declared-winner scorer read it whole, while a rival court reads another crown's **garrison and hull** terms only across its own chart ([DR-20261112-09](dr-20261112-09), [fog-and-exploration](fog-and-exploration) § Explorer vs Spy). Province counts are never fogged.

## The muster roll

The docket says what a crown **has**; the **muster roll** says **where each piece stands** ([DR-20261113-16](dr-20261113-16)).

- **One ledger, both charts.** The cartouche's **MUSTER** seal (`O`) opens the crown's own forces — every **Home Army**, **field army** and **squadron**, Old World and New World — one row each. The Ships and Troops plaques keep cycling one piece at a time; the muster roll shows them all.
- **Naming a row.** An army reads **Home Army** or **Field army**; a squadron reads by its kind and the **flagship** it already flies (`Squadron — Trinidad`). The ledger reads the name and never christens one.
- **Where it stands.** An army names the province it holds; the Home Army reads that it musters at the seat; an **embarked** army holds no province of its own, so it names the squadron that carries it and that squadron's station. A squadron names its port (`In port at Cádiz`) or its water (`At sea — Mar Caribe`).
- **What it carries.** An army's line is its regiments and strength; a squadron's line is its hulls, its **holds** and its strength. Both strengths are the resolver's own aggregation, so a ledger figure is never one a battle would not use (see § Combat, [ships-and-naval](ships-and-naval)).
- **Its standing this turn.** Home Army at the seat; a field army marched or held; an embarked army fights where it lands. A squadron prints its station — patrol, blockade, hold, beachhead — and whether it carries an army or civilians, or reads *Awaiting orders*.
- **Filters and Visit.** Chips narrow the view by chart and by kind, and every option stays listed at zero so a filter never hides its way back. A row's **Visit** (or a tap) opens that force's chart and dossier; an embarked army's Visit opens the squadron that carries it. Back sets the ledger aside first.
- **What it never does.** The muster roll is a **reading**. It marches nothing, musters nothing, docks nothing, spends nothing and adds no save field; opening it does not change the turn.
- **The hulls behind a squadron.** A squadron's line counts her hulls; the roll's own **The crown's navy ›** door (or `N`) opens the hull-by-hull reading — each hull's name, class, stat line, holds and station, squadron by squadron ([ships-and-naval](ships-and-naval) § The crown's navy, [DR-20261115-14](dr-20261115-14)).
- **The regiments behind an army.** An army's line counts its regiments; the roll's own **The crown's army ›** door opens the regiment-by-regiment reading ([DR-20261116-16](dr-20261116-16)). One heading per standard names the chart and kind (`OLD WORLD · HOME ARMY`), where it stands, what it is doing this turn, its strength and the food it eats a turn — its regiments' upkeep plus the staff of any field hospital train it carries, the same bill the dossier and the Consumption phase pay. One row per regiment reads its title, its kind chip (**FOOT** / **HORSE** / **GUNS**), its class, the catalogue's own line `FPN · FPM · RNG · DEF · MVR · food`, and its condition — health, chevrons and colours (`cited +5%`, `laurelled +10%`). The foot lead, then the horse, then the guns; inside a kind the heavier class, then the instance number. Chips narrow the chart and the kind, and **Visit** opens the standard that flies the colours, because a regiment has no marker of its own.

## Acceptance criteria

- Given a Great Power at game setup with a capital province, when the System initializes land forces, then the System ensures exactly one Home Army exists for that player, stationed at the capital province, and every land military regiment (if any) belongs to exactly one army.

- Given two armies of the same owner in the same province, when the player combines them legally, then the System merges all regiment ids into the merge target army, removes the source armies from state, and leaves every regiment referenced by exactly one army.

- Given one army in province P with at least two regiments, when the player splits off a non-empty subset into a new army, then the System creates a new army in P, moves only those regiments to it, and both armies remain in P.

- Given a Great Power’s Home Army at the capital, when the player issues a land move order for that army whose destination is not the capital province, then the System rejects the order (Home Army cannot leave the capital).

- Given the crown’s drill yard prints at least two ready types, when the player presses **Muster all ready** twice, then the System files one `BuildUnitOrder` per ready type in the yard’s order, reserves each order’s peasant, cash and materials, reads one receipt, and files no type whose order is already waiting; and before the second press the yard names the line’s ducats, materials and workers and the purse it leaves, and the receipt names what was paid.

- Given a non-Home army in province A, when the player issues a valid army move to province B, then the Movement phase updates every regiment in that army to province B and the army’s stationed province to B.

- Given the crown's army dossier is open on an army that has not marched, when the court's own read is printed, then the gold line under the composition names the order the published land policy would give that army this turn — the split with the standards the seat's guard keeps, or the march with the province the planner chose and its ground (a storm, a relief of an occupied province, the frontier, or the road home to merge) — and no figure is invented: every count, province and reason is the planner's own; and when the army has already marched, belongs to another court, is embarked, stands in a court at peace with no frontier, or the session runs no planner, the line is absent and the dossier prints nothing in its place.

- Given a land battle in province P where the defender’s armies are eliminated with no regiments remaining in P for that defender, when combat resolution completes, then the System applies province flip (if attacker wins) only after army elimination is fully applied for that engagement chain.

- Given multiple defending armies of the same faction in P before battle resolution, when the System selects the primary defending army for general medal purposes, then the System chooses the army with the greatest regiment count, breaking ties by smallest army id string.

- Given a Great Power holds armies in both charts and at least one squadron, when the player opens the muster roll (the **MUSTER** seal or `O`), then the System lists every own army and squadron in both regions with its standing, its composition and its strength read from the resolver's own aggregation, and places an embarked army under the squadron that carries it rather than under a province.

- Given the muster roll is open, when the player picks a chart chip and a kind chip, then the System shows only forces answering both filters, keeps every chip listed even at zero, and counts what is shown against the whole muster.

- Given the muster roll is open, when the player Visits a row, then the System opens that force's region, selects the force (the carrying squadron for an embarked army) and sets the ledger aside; opening the ledger changes no army, squadron, treasury or turn state.

- Given a Great Power holds armies in both charts with at least one regiment each, when the player opens **The crown's army** from the muster roll's door, then the System lists every own regiment in both charts under one heading per standard, each row reading its title, kind, class, catalogue stat line and condition (health, chevrons, colours), ordered foot then horse then guns and, inside a kind, the heavier class then the instance number; the chips narrow the chart and the kind and keep every option listed at zero; and **Visit** opens the standard that flies the colours without changing any army, regiment, treasury or turn state.
