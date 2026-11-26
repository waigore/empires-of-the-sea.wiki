# AI Architecture

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Empires of the Sea AI (seed) is a **hybrid, deterministic** stack: characterful leaders using **only observable state**. What that means for force is fixed in [DR-20261112-09](dr-20261112-09): a rival reads another court's garrisons and hulls through its own chart (and a Spy's hold), never the published docket, so its war desire is scored against what it has seen. What it means for diplomacy's other world reads is fixed in [DR-20261113-03](dr-20261113-03): the commodity term behind war desire and the land behind an envoy chain count only provinces the court has charted, while ownership, province counts and the intervention risk stay published. Difficulty changes starting resources/modifiers, not the decision algorithm.

**current product:** the difficulty layer ([ruleset-config](ruleset-config) § Difficulty) scales a rival court's opening treasury and stockpile, and its strength in the field and at sea when it meets the human crown; every planner, score and tie-break in this page is difficulty-independent.

Design principles:

- Deterministic given seeds + state (replay-safe).
- Personality + hidden agenda bias goals and scores; they do not bypass legality.
- Separated concerns: **strategic goals** → **domain planners** → **orders**.

**Current product: money first at war (DR-20261113-19, narrowed by DR-20261113-22, banked by [DR-20261119-04](dr-20261119-04)).** A
court's wants are ordered, not equal: **the victory**, then **income** while it fights,
then everything it can defer. Income comes first because the victory cannot be bought
without it — a court that cannot pay for its next regiment cannot take a province, and a
court that cannot take a province never reaches the bar. Before its planners run, each
court reads one goal from its own ledger (`AiIncome`): at war the reserve it must hold is
the muster it is saving for while it stands under `army.regiment_target` (plus
`army.war_extra`), else its `economy.min_treasury` floor; **at peace the reserve is that
floor alone** — plus the price of the **next man** of the host its thinnest wall
prices while a wall stands above it ([DR-20261123-19](dr-20261123-19)) — so a court that is not fighting still funds studies, buys short inputs and
hires the builders, engineers and merchants whose works and deeds pay for the army it
will need — except that a peaceful court whose purse already holds the cheapest line's
own price keeps the war chest it sits on, so the regiment it is one payment short of
actually rises instead of being auctioned away the turn peace opens
([DR-20261114-14](dr-20261114-14)). **And a court that stands short of the bar with a
host under strength and a purse one line-cycle short of the chest banks at peace exactly
as at war ([DR-20261119-04](dr-20261119-04))**: the conquest shortfall is the trigger,
not the war — the buy-out keeps a court it cannot arm at peace, and a peace that never
banks never arms. **The host leg reads the peace-time stand
([DR-20261125-13](dr-20261125-13)):** `AiIncome.banking` compares the court's regiments
with `desired_regiments(config, false)` — the guard plus the thinnest wall ahead — because
`army.war_extra` is the increment the war itself pays for. A bank that read the war-time
target waited for the war it was holding: the measured seed-1500 court sat at `8 of 9`
from turn 5 to turn 200, refused every war, pact break and envoy rung on that line, and
dropped its own ninth regiment as out of reach; the peace-time read opens four Great
Power wars after turn 10 on the same seed. The purse leg (`bank_chest` plus the cheapest
line's price) and the win-bar gap are unchanged. **The ladder rides the valve** ([DR-20261125-02](dr-20261125-02)):
past the escalation bar the #603 re-route has answered and the fill the chest was
waiting for stands still, so the college's ordinary ladder prices against the chest the
bank holds until the fill recovers — the standing study keeps its Low pick the whole
time and the doors keep the invest floor (the deed's rung is the income investment the
flywheel leads with, [DR-20261124-10](dr-20261124-10)) — while a ladder that burned
~450 a turn against a fill of ~200 priced the bank's release bar at a purse the economy
never presents (issue #1488). While
that bank holds, the works trim to the farms, the line's own
feedstock and its surveys, the college's doors **and its ordinary ladder** read the
chest — the canonical reserve the income row stamps beside the goal's re-routable one
(`bank_chest`), so a fill that peaks inside the #603 wobble is still a fill the bank
holds — the colony chain's paid rungs read the
chest, while the deed's rung is an income investment and leads from the purse
above the court's cash floor, for the court's own deed partner alone
([DR-20261124-10](dr-20261124-09), issue #1383) —
a new war waits behind the same bank (the declaration leads again the
turn the host's own price stands, `AiDiplomacyGates.war_block`), the fleetless
rebuild chest waits behind the line, the farmhand hires read the
cash floor — the pool the levy needs is the bank's own provision — and the **town link
keeps**: a province's estates pay only once its town reaches the capital under the Town
rule, so the first unroaded step of the walk from an off-network owned town
(`AiTownRoads.steps`) and any order on a crop the bank already keeps are the bank's own
provisioning too, not optional works. The timber roads, the towns and the ports wait.
And a **phoney front holds no coin** ([DR-20261119-09](dr-20261119-09)): the market's
speculative top-up re-opens while every crown war the court holds is phoney — past its
grace with no attack inside the pointless window — so a war the diplomacy pass is
already eroding to its peace (#999) does not starve the very chest the bank is filling;
a war being fought keeps the slot shut as published. **The college honors the chest too**
([DR-20261119-12](dr-20261119-12), issue #1059): while the bank holds, the provision
crews — the Builder and the Engineer the ration estates and their roads need — keep the
works purse, and every other crew (Explorer, Merchant, Spy) reads the standing purse, so
the chart the empire grows does not burn the fill the muster waits for (`AiCivilianHire.REASON_BANK`);
the standing study carries the cheapest unfinished grain/meat cap study the court already holds
(`AiResearchPlanner._ration_study`, a slot-row swap that cancels no progress); and the
worker-recruit ladder hires to the muster's own labour floor — the levy's own pool
(`army.min_peasants` plus the levy's hand) or the muster's floor, whichever stands
higher (`AiArmyReinforceLine.labour_floor`: the workshop's pair joins while the raw
is in store) — not `economy.worker_target`, every hire paying the ration the muster's own gate plans
with, so the farms outgrow the mouths instead of feeding a pool the muster cannot
spare; one floor, read from the muster's own home, so a court arming for its
storm is never one hand short of the muster it banks for (issue #1432,
[DR-20261124-13](dr-20261124-13)). **The pace is every court's ([DR-20261125-12](dr-20261125-12),
issue #1516):** the store slack (`MapPlayEconomyLarder.fed_slack`) is the
famine's read alone, the harvest slack (`harvest_reading`: this turn's own figure,
else the pass's note) is the land's pace, and the muster's own provision — the
farmhand a pooled-below-the-floor court buys for its levy — is the one hire
allowed past the land. The no-reading sentinel is `-2` alone
(`AiEconomyRecruitment.has_reading`), so a deficit of two or more holds the hire
instead of reading as "no reading". Below the reserve the court reads **earn**: its income planners lead (Passage
voyages, market sales, extraction works, prizes), the auction bids only the surplus above
the reserve, and a Passage voyage may open even on a
war footing — an army already fighting on its own soil is never detached and one
regiment keeps the seat. **The stand-down is a choice, not a rule, and it splits**
([DR-20261123-17](dr-20261123-17), issue #1384): the **deferrable purchases** — a war, a
pact break, an envoy rung, the auction's speculative bids, imports above the works floor,
the court's own taste crew beyond the region's asks — keep standing down, but the
**income investments** lead, because they are what fills the chest. The college's ladder
and its door studies price against the court's own cash floor (`economy.min_treasury`,
`AiIncome.invests`'s invest floor), never the chest, so the study a banked court funds is
the published preset above the floor it keeps — the freeze measured a 45,000-ducat storm
chest filling at ~170 ducats a turn while the court saved by doing nothing, and the
retune keeps the college learning while the chest fills. The region's own asks
(`AiCivilianTargets.region_targets`) are income investments the same way: an Explorer,
Builder or Engineer the work itself calls for keeps the works purse while the court banks
(`AiCivilianHire.training_order`), and the court's own taste beyond them
(`AiStaffTaste.raises`) is the spending that waits. A banked court's objective ledger
prices its study on the same floor it leads from, never against a number the planner
would not spend. Research keeps the one bounded exception: when even the invest floor
cannot pay the cheapest preset, the first slot keeps a **standing study** at Low while the court
can pay it above half its own cash floor, so a court saving for a regiment still learns
([DR-20261113-24](dr-20261113-24)); the ledger prices that study on its own one-slot
budget, never as a 0-gold `funded` row, and a study the purse cannot fund at all reads
`blocked` with the bar it failed (issue #590). **At war the army outranks the
ladder** ([DR-20261126-01](dr-20261126-01), issue #1518): while the war is open the
ladder prices against the money goal's own reserve — the storm host the enemy's wall
prices — and only the standing study keeps learning below it, because the invest
floor's split burned the chest the host was saving for (measured 176–214 ducats a
turn at war with the purse pinned under a 2,200 chest for 195 turns). Defence is untouched
(a hostile host on its own land keeps the
Home Army home). At or above the reserve the court reads **spend** and plays as
published. The goal is a priority, not a legality gate: every order still passes its own
rules check, and the observer prints `earning` / `spending` beside the war footing.
Hiring and new wars are **not** deferred by the goal: the proxy measured a peace-time
freeze at 882 against 3,135 (DR-20261113-22). The commitment the reserve holds back can
be a **hull** as readily as a regiment: a court at war with no fighting hull, or fewer
than the courts it fights, saves the cheapest warship its techs open (`AiNavy`), and the
muster spends only what stands above that chest — but only once the court can already
fill it: a yard price it is still short of waits behind the army, so unlocking a
warship never starves the line
([DR-20261114-06](dr-20261114-06), [DR-20261114-11](dr-20261114-11)). The hull's own
**material row** is kept back
from the sale and bid for the way the next regiment's cloth is, so the chest a
court saves for a sloop is not refused at the slip for want of its timber and
cloth ([DR-20261114-09](dr-20261114-09)).

**Current product: the deferred-aim escalation (DR-20261114-14).** The reserve
is a spend floor in every planner, so an aim the court cannot reach froze ten
planners one after another (#490 → #578 → #594 → #598). The objective ledger now
tracks one thing per aim — how many turns it has been **deferred without its
shortfall shrinking** (`AiDeferral`; the records ride the save) — and when that
stall passes `ledger.escalate_turns` the escalation answers instead of another
per-planner patch. The acting lever is the money goal's **re-route**: a war
chest the court has stalled on drops out of the reserve (the cash floor and the
reachable hull chest remain), so the studies, imports, hires and worker
training it was holding shut lead again; the moment the shortfall starts
shrinking the chest resumes and the court banks for its regiment as published.
**The shrinking is measured from the episode's own floor
([DR-20261125-01](dr-20261125-01))**: past the escalation bar the valve has
answered, so a shortfall that falls back above the best the stall has seen —
the court spending its margin under the re-route — resets the record's low
water to the current gap, and the fill's recovery from that dip restarts the
stall. The chest re-arms on the fill's first true progress: the re-route is a
**damper** — the fill pauses, the income investments lead, the fill resumes,
the chest closes, the muster fires — not a one-way latch. Without the reset the
low water is a monotone historic best a spend-down can never beat, and a chest
that once stood high never re-arms (issue #1484: the reserve re-routed at t38
and never returned — 1,162 re-routed court-turns, no muster after turn 4, the
age frozen at peace). A stall that passes `ledger.blocked_turns` names itself
in the trace — a
`blocked` row with its reason (`muster out of reach N turns`, `purse under half
the cash floor`, `the court presses its war`) — instead of another silent
deferred line. One rule, read once, everywhere the reserve is read.

**Current product: court charts (DR-20261110-21).** Every planner reads only its
own court's chart — in the whole-game observer the former human slot included,
which charts like any rival rather than reading the screen's own region table,
so its New World expeditions can actually grow their chart
([DR-20261114-14](dr-20261114-14)). An overseas voyage lands on a charted coast and sails charted
water, taking one blind step into an uncharted adjacent zone when no charted
route exists; an invasion needs a charted hostile or Tribe coast; an idle
Explorer first
surveys a known-but-not-fully-charted province, then prospects, then marches
toward the nearest unexplored chart. `ResearchState.revealed` comes from the
court's own chart and prospected set, so a discovery tech is earned by
exploring. Difficulty never widens a chart, and garrisons and hull counts remain
the published reading. In the field the level is one factor shared by every rival
and never applied to the human, so two rivals meeting each other are scaled by
the same factor and their ratio is the published one ([DR-20261111-23](dr-20261111-23)).

## Architecture / implementation

**Hybrid stack (conceptual):**

1. **Behavior / goals** — choose a strategic posture for the turn (expand, consolidate, trade, war prep, …).
2. **Utility domain planners** — economy, military/naval, diplomacy, research, civilians each score candidates.
3. **Order emission** — legal, budgeted orders enter the shared order pipeline.

**Per-AI turn pipeline (seed):** build AI view/config → select goals → run planners (often phase-gated) → merge/suppress orders → emit dialogue/mood as needed.

**Seeding:** global game seed → per-AI `aiSeed` → derived seeds (agenda, dialogue, tactical RNG). Same seeds ⇒ same choices.

**Notable strategic policies (seed):** victory-aware military pressure; colonial expansion paths; observer/full-AI goal phases for long campaigns. Details of phase gating and colonial pressure live in [phase planner architecture](phase-planner-architecture) and [dispatch](phase-planner-dispatch).

**Current product — war footing (DR-20261113-15).** Before its planners run,
each court reads one footing for the turn: `fronts` (at war with two or more
Great Powers), `war` (one) or `peace`. Six dispatch slots follow from it: a court
on a war footing opens no new colonisation voyage (an expedition already afloat
keeps sailing) and no new Tribe envoy chain (a chain already opened keeps its next
step, DR-20261116-11), it hires no new expansion crew — no Explorer and no
Merchant, the two crews that serve those two doors, while the Builders, Engineers
and Spies the front needs keep hiring (DR-20261116-15), and it opens no
**speculative market top-up**: the court bids only the rows this turn's
commitments already claim plus food, while its sales stay open as the income the
front is paid from (DR-20261117-01); an overstretched court
takes any white peace it is offered
instead of refusing it, that same court opens no war it cannot win — the
declare-war slot closes against a Great Power it does not outmatch and its order
goes to the next aim, while a crown it *does* outmatch and a war on a Minor or
Tribe stay open — and it opens no new commerce station, keeping its hulls on its
own water while a station already posted keeps its post (DR-20261117-01). The soft
priority weight vector and the
treasury-recovery reweighting stay seed; see
[phase planner architecture](phase-planner-architecture) § Playable slice.

**Current product — the deed partner (DR-20261116-17).** A court warms one Minor
and no more. `AiMerchantWork.deed_seller` names the court's **cheapest** priced
deed across every region it has charted (no war, no boycott, no signed deed),
once per court per turn, and the land-envoy nudge prices an overture to that
Minor alone: warmth is the same scale that bars a declaration, so warming every
charted Minor closed the conquest path outright (#724 round 3) and the owner's
call on #840 is one targeted partner per court. While the court holds the tech,
has a named seller, holds no embassy with it and the chain has a legal rung, the
chain takes the court's **one** diplomacy order ahead of a **Minor or Tribe**
war (`AiDiplomacyPlanner._opens_deed_chain`) — a Great Power front is never
deferred, and the chain's own embassy ends the preference. The turn trace names
the court's `deed_seller`, the observer row prints its `deeds`, and the market
reading counts `frr_fills`, so the deed gate is read off the run.

**Current product — victory pressure (DR-20261114-04).** A court that can see the
bar presses for it. `AiVictoryPressure` reads the court's Old World holdings
against the bar that crown must clear (`VictoryRules.threshold_for`, so the human
crown's level still moves its own bar) and names a stage: `far`, `near` from
`victory.pressure_start` per-mille of the bar, or `at_bar`. A court that is
`near` or `at_bar` arms up for the finish — its muster target rises by
`victory.pressure_regiments`, so it keeps raising line regiments past the
published target — and its military, naval and expansion aims carry
`victory.pressure_boost` per-mille more weight in the objective ledger. The press
reaches the **war aim** as well (DR-20261115-04): the court's war desire against
a court that holds at least one Old World province — the land the bar counts —
carries `victory.pressure_war` points (30), so a crown that can see the bar opens
the war that takes the provinces it still needs instead of standing at peace
beside the land it has not got; the factor is named `victory_press` in the turn
trace, a target with no Old World land earns no term, and nothing about
declaration legality moves. The
reading rides the turn trace and the observer card (`pressing` beside the
standing). No rule moves: the muster still spends through `ArmyTraining` at the
published price, and the extra target is the registry's own knob.

Research planner picks tech slots using personality research weights and economy/military needs. A rival fills every empty `ResearchState` slot after its economy resolves: candidates score `10 × weight(domain(category)) + research weight + need_weight × shortfall + war_bonus` (military/naval only, at war), where shortfall is the stock deficit on the commodities the tech caps (capped at 10); higher score wins, then earlier era, then tech id. **The door the court walked up to is taken first** ([DR-20261114-05](dr-20261114-05)): a chain with a charted Tribe is only as open as its next stage, so the study that stage needs (`DiplomacyCatalog.tech_needed` — Diplomatic Expertise for a Minor/Tribe embassy) is moved to the front of the candidate list from the turn the chain opens, and the rest of the ranking is untouched. `research.funding_index` sets the base preset, shifted by the court's research weight; dead caps are skipped, and the shared `ResearchTurn` charges the rival's own treasury. The preset steps down to what the purse carries above the reserve, and when the reserve cannot fund the cheapest preset the first slot keeps one **standing study** at Low above half the court's cash floor, so a war-time court still learns ([DR-20261113-24](dr-20261113-24)). **The deed door is buyer-gated** ([DR-20261116-17](dr-20261116-17)): a court that does not hold Merchant Companies and has a charted Minor or Tribe offering a deed at the published price studies that tech as a **door** — after the navy and Tribe doors, which keep their precedence — so the Merchant the chain serves is hired instead of the study sitting unchosen forever. A court with nothing to buy spends no slot on it. Discovery techs stay gated until rivals have a reveal source they do not yet have. See [DR-20261109-20](dr-20261109-20). **A ration cap reads the land too ([DR-20261125-12](dr-20261125-12), issue #1516):** a ration commodity's shortfall is the larger of the store's and the harvest's — a court whose granary is full of market grain and whose land still lands too little studies the cap that would let the farms grow, instead of reading no need at all. The slack rides `context["harvest_slack"]` into `AiResearchScores.candidates`/`pick`/`row`/`score_for`/`_shortfall`, and `-2` (no reading) keeps the store's own short. **One home for the door chain ([DR-20261121-01](dr-20261121-01)):** the navy, Tribe and deed doors are walked by `MapPlayEconomyCourtBook.door`, so a court's own research plan and the crown's college (which names the study it would open, [tech-tree](tech-tree) § Research Model) cannot read two different chains.

**Land reinforcement (Empires of the Sea).** Rival Great Powers keep their order
of battle alive from their own ledgers. At the open of each end-of-turn land
pass, before any split or march, a court may raise **one** line regiment —
light, regular or heavy infantry, the strongest `FPN + FPM` it can build today,
then the newer era, then the lowest id — into its Home Army at its capital
through the same `ArmyTraining.recruit` the human drill yard uses, paying the
same treasury, material inputs and one peasant. The muster is throttled by the
growth stage: a court musters only while under `army.regiment_target` (5)
regiments, plus `army.war_extra` (4) at war, and only if it still holds
`army.min_treasury` (200 ducats) and `army.min_peasants` (1) free hands for
the levy to draw (issue #1355 — the retuned floor names the hands the levy may
draw, the fields keep the rest). A court at war arms up past its peace target;
a poor court builds its economy first.

*The wall's host is a target, not a purse ([DR-20261123-19](dr-20261123-19)).* A
court that can see a wall arms for it **before it declares**: the thinnest wall it
does not own — priced with the **battery its holder mounts**
(`AiStormGate.threshold` over the campaign's own tech table,
`AiConfig.wall_techs`, noted each turn by the map layer), the same read
`ArmyStorm` resolves a storm with, so a Minor Nation's Wood wall prices the Royal
floor (51) and a crown's own emplaced line the top of the ladder (59) — raises the
muster target at peace as at war (`AiArmyReinforceHost.target`: the guard, or the
wall's host when it is larger). **At war the wall the court fights leads the
read** ([DR-20261126-01](dr-20261126-01), issue #1518): the host is sized on the
thinnest wall among the provinces of the courts it is at war with
(`MapPlayStormWall.ahead`), the same wall the storm gate prices the march with —
a peaceful court keeps the map-wide read. The host is sized and raised on the **cheapest
line** the court's techs open (`AiArmyReinforceLine.storm_line`): a levy's 3
strength for 2,000 ducats is more strength per ducat than an arquebusier's 6 for
5,000, and the wall counts strength. The purse keeps the **next man** of that
host, never the whole host (`AiArmyReinforceChest.storm_line_hold`), so a filled
bank is paid out into the men it was saved for instead of freezing the court
behind a price it never crosses. A caller with no table keeps the top of the
ladder and a court with no reading keeps the published target. No wall,
threshold, gun or price moves.

The host it raises needs a war it can walk into: while a court is
overstretched it keeps the front on a crown whose land touches its own — the one
war the field army can prosecute — and settles the fronts it cannot reach
([DR-20261119-16](dr-20261119-16)).

*Re-fielding the host ([DR-20261118-22](dr-20261118-22)).* The guard is a
condition, not a lifetime lock: while the Home Army stands at or above the
court's muster target, the split cuts a fresh field force even while another
stands, and the musters refill the seat. And the rotation: while the Home Army
holds mass above the guard, the smallest standing field army marches home on
interior lines and folds into the Home Army through the published
`ArmyRoster.combine` — the Home Army is always the merge target — so the next
split re-fields a full-strength replacement. Below target the published lock
stands: a court still building its army keeps the mass at home.

*The stranded host walks home ([DR-20261121-15](dr-20261121-15)).* An army standing on
ground its own court does not hold has no interior lines, so the land pass gives
it the walk the rules already allow the crown: the province beside it that
shortens the road to its seat, read on a breadth-first field over its own land and
unclaimed wilderness, the lower province id on a tie — own land is the seat's
own distance and always wins. The rotation is read first — the seat one march away still folds the host
into the Home Army — and the walk answers only when no attack, defence, staging or
rotation order does, so a beaten army is never parked on ground it never took. At
peace the walk still runs; foreign land is no step, because a march into it is a
war the attack branch already prices.

*The crown reads the muster ([DR-20261121-03](dr-20261121-03)).* The plan this
pass books — the line, its footing, the larder and harvest gates, the hull's
chest and row, the victory pressure and the conquest bank — is one call
(`MapPlayArmyMusterAi.plan` → `AiArmyReinforce.plan`), and the crown's own drill
yard reads it: the Home Army's **Muster regiments** block prints, in gold, the
line the published muster would raise (or its target, the purse or stores it is
saving, or the gate that holds it). A reading, never an order — the pass books
exactly the plan it always booked, and the crown still presses her own Muster.

*Provisioning.* A court under its target holds the material row of the line it
is **saving for** — the strongest pattern its purse could pay for today, else the
cheapest line its techs and fields open — even while the muster itself is still
illegal, so a war chest one levy short still keeps the fabric that levy needs.
The same war chest is read as a floor by every discretionary spend (worker
training, civilian training, deeds, the auction and the study), not just the
auction, so a court saving for a muster cannot spend itself one ducat short of
it. The war chest is only kept once the purse already holds the cheapest line's
own price: a poorer court keeps its ordinary cash floor and grows — research and
works first — instead of freezing every spend behind a muster it cannot reach.

*The harvest the muster plans with ([DR-20261116-14](dr-20261116-14)).* The growth gate
reads the **harvest**, not the pantry: a court whose own ration harvest cannot
carry one more ration arms no further while its Builders lead the ration
estates (the provision premium), so the army it desires is provisioned before
it is raised; the muster trace names the gate (`the harvest cannot carry one
more ration`), and no reading keeps the published store gate.

*The slot and the hand ([DR-20261116-10](dr-20261116-10)).* While a line is due
the seat guard claims **no** per-turn regiment slot — the muster's regiment *is*
the Home Army — so the muster's own claim prices the seat's garrison and the
deferred-aim escalation reads a true stall instead of a phantom one. Behind that
un-latch, a court at war under its target with the line's material row in store
and the war chest in hand keeps `army.min_peasants` (1) **plus the levy's own
hand** in the fields, so worker training never makes the muster illegal — one
head above the floor, so a levy that drew the pool to its head cannot strand
the next muster with an empty pool (issue #1355); a court
that is not arming trains freely under the published last-peasant throttle.

*The workshop's pair ([DR-20261123-12](dr-20261123-12)).* While the court still
stands under its worker target and its stores carry the raw a build-input
recipe spends (wool or timber, two units), the muster's labour floor holds the
**pair of hands one labour-2 run spends above the levy's own** — three free
peasants beside a floor of 1 — because a pool the muster drafts to zero can
run no recipe at all, and the court it starves can neither weave the cloth the
muster and the yard both wait for nor hire the hands back: every build input
in the world is a labour-2 run, a peasant recruit costs fabric ×2, and a pool
that cannot run a recipe can never refill itself. A court at its worker
target, or holding no recipe's raw, drafts as published (issue #1375).

*One floor, not two ([DR-20261124-13](dr-20261124-13)).* The conquest bank's
hire ladder reads this same figure: while the court banks, its pool target is
the levy's own pool or the muster's labour floor, whichever stands higher —
so a court arming for its storm hires the hands that muster needs and is
never pinned one hand short of it (issue #1432).

*The seat.* The Home Army always stands in the court's capital
([military-armies](military-armies) § Home Army). When a lost capital
reassigns the court, the Home Army moves with it; a court whose Home Army died
with the old seat reforms an empty one at the new, because the standard is
never deleted. Either way the muster can land again at once.

The pool it draws on is thinned by rival worker training, which
keeps one peasant in the fields exactly so this muster can continue
([DR-20261111-06](dr-20261111-06), [workers-and-population](workers-and-population)
§ Rival training throttle). A rival with no resolved ledger musters nothing, the human court
is never mustered for, and each muster is one `reinforce` trace entry. See
[DR-20261111-04](dr-20261111-04).

**Field hospital trains (Empires of the Sea).** Right after the muster and
before any split or march, a court at war equips **one** field hospital train a
turn when its own ledger can spare it (`AiHospitalTrainWork`). It runs the same
`HospitalTrain.check` the crown's dossier runs — own ground, not embarked, not
empty, **Organised Regiments**, 2 lumber + 1 fabric — and pays from its own
stockpile. Tents go to the **wornest field army** (never the Home Army, which
heals at its seat) standing where the ground's rest share is worse than the
train's 40%, under 80% of paper strength, and the court must hold the price
**twice over** so its yards keep a working stock. A court at peace pitches none.
The act is silent to the crown, lands in the turn trace as `hospital_train` and
reads in the observer panel as `field hospitals`. See
[DR-20261112-08](dr-20261112-08).

**Naval policy (Empires of the Sea).** A court at war sails each sea‑going squadron that can still move onto the weakest hostile squadron it can reach in one zone — a sortie out of an adjacent port, or a pursuit from an adjacent sea zone — so the contested zone is fought in the same turn's naval combat, but only in water its own chart holds: a hull in uncharted water is neither seen nor hunted, and a blockade is posted only on a charted coast (DR-20261110-23). The **home squadron** puts to sea for the same two jobs — its sortie is what makes those hulls sea-going ([DR-20261109-17](dr-20261109-17)) — but keeps the harbour while a hostile squadron is afloat in the water beside the seat, so a fight it declines never becomes a raid that abandons the port. A squadron **holds station** when no reachable hostile squadron sits within its caution margin (`naval.caution_margin_pct`, default 120% of its own side strength): that is the [ships-and-naval](ships-and-naval) § Fleet missions **Defend** behaviour. When no reachable squadron can be fought, a **warship-bearing** squadron instead works the enemy's trade: it sails one legal step toward the nearest charted hostile coast — a coast whose seat holds a laden merchant home fleet first — and takes a **blockade** there, so the raid skims cargo and may sink one merchant hull ([DR-20261111-17](dr-20261111-17)); the prize is landed in that rival's own ledger, so a war between two crowns bites on both sides ([DR-20261111-20](dr-20261111-20)). A squadron with neither a fight nor a trade coast to work — a merchant-only squadron included — sails home. **The crown reads the pick on its own dossier** ([DR-20261120-04](dr-20261120-04)): the fleet dossier's mission block prints, in gold, the order this policy gives the selected squadron — the water she would enter, the strength the court counted there, the leg toward a hostile coast, or the harbour she would return to, with the holds-first and no-new-raid reasons where they apply — asked of the same call the rival pass makes, for the crown's own faction, chart, footing and roster. It is a reading: nothing is ordered, moved or spent, and a rival's squadron, one that has sailed, an expedition and a court with no planner carry none. **The crown also reads the claim on her own slip** ([DR-20261121-02](dr-20261121-02)): the fleet dossier's Shipyard drawer names the hull the yard would lay down, or the hull the chest is saved toward with the study that opens her or the purse that is filling — the same `AiNavy.due` / `laying` / `saving_type` gates the rival pass lays its own hull from and the chest is held by — and nothing is launched, queued or spent. A court at war that keeps **no holds in port at its seat** sends a hold-carrying squadron home first and keeps it there: it gives up any station it holds, hunts nothing and raids nothing, because without those holds it imports nothing ([DR-20261114-08](dr-20261114-08)) — while a home squadron with a hostile beside the seat still sorties (defence first), an expedition's hulls are never recalled, and a court with another berth ashore is untouched. A sunk merchant hull lowers the rival's holds; `AiCargoPlanner` sees the shortfall and lays down a replacement when its purse allows. A court **at peace** has no station to keep: every unengaged squadron sails home one legal step a turn and docks at its own harbour — its seat when the seat still has a harbour, otherwise the lowest-id harbour it holds — and a squadron reaching the seat merges into the home squadron, hulls and holds preserved. A squadron holding a station (patrol, blockade, beachhead) or carrying an army or civilians keeps its post. Rival movement obeys the same `NavalMovement` legality as the player's, never reveals fog **to the human**, charts the zone it enters for its own court, and earns a sighting report only in a sea zone the human already charts. **An overstretched court opens no new commerce station** ([DR-20261117-01](dr-20261117-01)): a court at war with two or more Great Powers keeps its hulls on its own water — a squadron with no fight to pick sails home instead of working a hostile coast, and the order carries `overstretched: no new raid` — while a station already posted keeps its post and a court at one front raids as published. See [DR-20261110-30](dr-20261110-30).

**Overseas invasions (Empires of the Sea).** With no hostile province on its own
border — or with one, when the court is on **earn** and cannot pay for its next
regiment, **unless the court presses for the bar it must clear**: inside
`victory.pressure_start` of the published 31 the earn lift stands down, because
the gold is no longer the impasse and the host that would cross the Passage is
the host that storms the land the bar counts ([DR-20261119-14](dr-20261119-14),
issue #995) — a court with a lawful far shore — a declared enemy's coast, or a
Tribe's, which needs no declaration — detaches as many of the Home Army's weakest
regiments as an idle squadron can carry (one keeps the seat, and a host already
standing on the court's own land is never detached) — and a **field** army too
large for the only idle squadron is cut down to the hulls, one hull carrying one
regiment, so a court with two hulls lands a two-regiment beachhead instead of
keeping the whole host at home; the boarding step takes the biggest force that
fits the largest idle squadron — docks the squadron
at the army's harbour, boards it, sails to the Passage, crosses, and marks a
**Beachhead** on the best coast the army can storm
(`military.attack_margin_pct` over the walls and defenders, then province score,
then lowest id). The landing fights the following turn; with no stormable coast
the troops go ashore on the court's own nearest colony. One legal step a turn
through `NavalTransport`, `NavalMovement`, `FleetSortie` and `WarpTravel`, and a
squadron carrying troops is left to this planner rather than the pursuit
policy. See [DR-20261110-02](dr-20261110-02).

**Minor and Tribe defence (Empires of the Sea).** Minor Nations and Tribes submit no orders and never attack ([factions](factions)). At peace they hold. When a hostile army stands on one of their provinces they detach a relief column from the Home Army — one regiment keeps the seat — and march it onto an invaded province through `ArmyMovement`. The seat is relieved first, then the lowest province id; only one column exists at a time, and the column only enters land the faction owns. See [DR-20261109-15](dr-20261109-15).

**Full-AI observer (Empires of the Sea).** An empty human slot set is a
whole-game observer ([game-setup](game-setup) § Human/AI slot assignment): every
Great Power — the former human slot included — runs the shipped planners through
the same order pipeline, with the standard new-game start and no human-only
rules. No consent decision queues, land battles auto-resolve, a fallen AI crown
is removed like any rival, and the campaign is **Endless** by default (the
observer's `--historical` flag opts into the calendar cap;
[DR-20261111-02](dr-20261111-02)). One merged trace per resolved turn drives a live
dashboard and a headless JSON export; the per-crown metrics contract (provinces
and victory progress, power and rank, forces, ledger, wars and last-turn orders)
is fixed by [DR-20261109-21](dr-20261109-21). A tap on a charted province
opens the observer's **province sheet** — the court that holds it, the ground,
the town, the estates, the wall, the ward and the host standing there, each in
the dossier's own words — and it is a reading only: the observatory has no seat,
so no tap orders a march, a muster or a work ([DR-20261117-11](dr-20261117-11)).
The dashboard's **order feed** prints every row of the newest whole turns,
newest first, and scrolls — it never picks which orders a watcher may read. Its
window is a **row budget**: whole turns back from the newest, capped at 120 rows
with a two-turn floor, so a lean turn buys more history than a crowded one and a
turn busier than the budget still prints whole; the caption names the span
(`T12–T17`) and the rows held. The window takes a share of a tall screen and
keeps its 128-point minimum on a landscape handset
([DR-20261117-12](dr-20261117-12)).

**Colonisation voyages (Empires of the Sea).** A rival with no civilian in the
other region musters its colonist at its **own harbour** — the seat when the
seat has a port, else its lowest-id port province — sends a free squadron there,
takes an idle Explorer aboard — or a Builder when it already holds ground across
the water, or a **Merchant once its Explorer is ashore** — sails one zone per
turn, crosses at a Passage and lands on the first legal coast. The crew the next
voyage carries is one reading (`VoyageRead.voyage_kind`): Builder on crown
ground (a purchased deed counts), Merchant while an Explorer of the court is
ashore there, Explorer while nobody has landed, and **Engineer** once that
ground has no port to root its network ([DR-20261123-23](dr-20261123-23)). The
crew the voyage will board waits at the harbour instead of taking work and walks
there when it stands elsewhere, and the expedition aim stays priced while a crew
is still to send, so the chain runs past the first landing; the muster reads the
idle squadron a court owns when the claim has given up on the hull. The squadron docks only where
the crown owns land and the colonist boards only in that port province, so the
crew's own policy holds an idle crew at the muster port instead of marching it
off to survey or sign a deed; a court with no port plans no voyage. One colonist
of each kind is abroad at a time (#1127). Explorers may land anywhere; Builders
need crown land. **A colonist ashore where the crown holds no land cannot sail
on:** it founds nothing and cannot board again (boarding needs a squadron in
port, docking needs a crown port), so the ledger reads `colonise.new_world`
**blocked** with that reason (the Explorer is ashore with no crown land) and
prices no hull and no colonist, instead of funding a voyage the planner will
never order (#602) — unless the claim crew still stands ready at home, in which
case the voyage is still to sail. A Merchant ashore keeps the voyage alive: the
deeds it buys are what founds the colony. `CivilianVoyage`, `NavalMovement` and
`WarpTravel` own every
gate, and the ordinary civilian planner prospects or improves once the colonist
is ashore. With the colonist ashore the empty squadron crosses home one legal
step a turn, so the court's hulls are not stranded across the water; a squadron
carrying a colonist or an army, and any squadron in the home region, is left to
the naval policy. **Every court's landing reads the treasury once its chart
crosses the Passage** ([DR-20261123-21](dr-20261123-21), extending
[DR-20261123-15](dr-20261123-15)): the workshop's appetite carries a `riches`
weight (`economy.riches_route_weight`) as soon as the court's own chart holds a
charted New World sea zone, so a `spend` court weighs the ground worth surveying
beside its crops — every prospectable tile (swamp, hills, peak, desert) carries
the weight and nothing else does, so the landing prefers that ground without
ever naming a deposit before that court's own survey lands (the fog rule,
[DR-20261111-26](dr-20261111-26)). A raw the workshop is short of always leads
the bet — its shortfall is shifted above every weight — the sailing follows the
same read (a zone fronting prospectable ground comes first), and only the
Explorer carries its own extra bet: a Builder lands to work crown ground and a
Merchant to sign deeds. A court that has never charted the New World reads no
riches weight, and a weight of 0 keeps the published walk. See
[DR-20261109-22](dr-20261109-22), [DR-20261111-05](dr-20261111-05),
[DR-20261114-03](dr-20261114-03).

**Explorer survey ground (Empires of the Sea).** A mineral is hidden until the
court's own Explorer surveys it, so a deed to a rich tile is only reachable by a
court that has dug that tile first — and no rival Explorer ever dug foreign
ground, which left every gold, silver, gem and diamond deed to a player. An idle
Explorer now reads the court's own unsurveyed ground **first**, then the charted
ground of a Minor Nation or Tribe whose deed the court could sign: the seller is
a Minor or Tribe, the court holds an **embassy** with it, and neither war nor
boycott stands in the way — the gates the deed itself answers (`LandPurchase`),
restated as a survey gate (`AiExplorerWork.deed_ground`). The gate reads the
seller, the footing and the bond only, never the deposit, so no plan can price a
mineral before its survey; and a caller that publishes no court keeps the
published own-land walk tile for tile. The Merchant's deed score then adds the
cash a rich tile clears, the same `RICHES_CASH` reading a mine's next level
takes, so a rich deed outranks a crop deed of the same published price. **The deed's priced reads answer
the same rule** (`AiMerchantWork.deed_known`): a crop prices at once, a deposit only after the court's own
survey, so the aim the ledger funds, the chain it opens and the crew it hires name no unseen mineral. See
[DR-20261123-11](dr-20261123-11), [DR-20261123-16](dr-20261123-16), [DR-20261119-05](dr-20261119-05),
[DR-20261111-26](dr-20261111-26).

**Builder estate valuation (Empires of the Sea).** An idle Builder prices an
estate from the same `ImprovementLedger` rows the player's ESTATES ledger
renders — one read per region per court per turn — instead of from the tile
shape. Its next level earns the shortage weight (`civilian.need_target`) only
when the town, road and technology caps would actually gather more; a level a
cap holds back is worth the base `civilian.improvement_weight` alone, and an
estate still off the crown network keeps its shortage weight because the road
that links it is the Engineer's order. A town's score adds `UNLOCK_VALUE` (20)
per estate level its province would gather once the town is fully developed,
beside the manufactures priced by [DR-20261110-18](dr-20261110-18), so a seat or
colony whose town caps its estates raises the town first and the lifted levels
after. **A mine pays cash, not tons** ([DR-20261123-15](dr-20261123-15)): a
prospected riches estate adds `base price × gain × RICHES_CASH / 100` to its
score — one point per hundred ducats the next level clears to the treasury,
beside the tons it gathers. The premium leads a crop nobody is short of and
never a raw the workshop wants, and it is paid only on an estate row the ledger
already holds, so nothing prices a deposit before the court's own survey lands.
See [DR-20261111-10](dr-20261111-10).

**Town-per-province roads (Empires of the Sea).** Every province town must reach
the capital network before its Town rule connects the estates beside it. An idle
Engineer ranks the first unroaded tile on the shortest owned-land path from each
unconnected town to that network; the candidate is validated by `CivilianWork`
like any player order. Town roads outrank incidental works but not a court's own
fort when invaded, nor a hospital while the court is at war
([DR-20261111-16](dr-20261111-16)). See [DR-20261109-22](dr-20261109-22).

**Province hospitals (Empires of the Sea).** An idle Engineer also raises
province hospitals — the rest tempo and battle-wear relief of
[combat](combat) § Regiment condition — in every owned province with a town
whose hospital is below level 2. The order is `build_hospital` on the town tile,
validated by `CivilianWork` with the player's own tech gates and prices; a
province with no town is never offered, and a town another Engineer reserved
this turn waits. Score is `civilian.hospital_weight` (30) + 25 at war + 15 for
the seat + 5 per town level, ties by row-major tile then action name, so a court
heals its seat first and its best-developed towns after. See
[DR-20261111-16](dr-20261111-16).

**Minor regiment parity (Empires of the Sea).** After movement and before combat,
the strongest Great Power's buildable land-regiment era becomes every Minor
Nation's effective level. Minor land regiments upgrade in place to the best
same-category type at or below that era; nothing downgrades, and Tribes stay at
level 1 ([factions](factions) § Minor military parity). See
[DR-20261109-22](dr-20261109-22).

**World-market participation (Empires of the Sea).** A rival sells tradeable
stock above its reserve and this turn's production inputs — at most three types,
ten units each — then bids short build inputs with the cargo holds the colonies
left. Imports are capped per crown (three bid types, six with Trade Fairs, five
units each) and the court keeps a £500 floor. Sells spend no holds; every order
clears through `WorldMarket`. See [DR-20261109-22](dr-20261109-22).

**Cargo routes (Empires of the Sea).** A rival's holds live in merchant hulls in
port at its seat, so each turn it walks up to two idle merchant squadrons home
— docking when the harbour borders their zone, otherwise one `AiSeaRoute` step
— and, when colonial tonnage plus a four-hold trade allowance still outrun the
projected berths, lays down one merchant hull through `FleetYard` while keeping
£1,500 in the purse. Warships, moved fleets and squadrons carrying armies or
colonists keep their course, and no step enters water held by a squadron the
court is at war with. See [DR-20261110-26](dr-20261110-26).

**Merchant land purchase (Empires of the Sea).** A rival Merchant buys only the
tile it stands on: a charted Minor Nation or Tribe province's resource tile with
an embassy, no war with the seller, a prospected mineral where the resource needs
one, and a price (15 × base) its treasury covers. With no legal deed underfoot it
walks one `CivilianMovement` step toward the nearest one, through its own chart
only. A court trains one Merchant after its earlier slots are filled, when
Merchant Companies is researched and a buyable deed is on offer; the completion
debit is charged to that crown's own ledger, never the human's. A court that could
buy land values the next Consulate/Embassy with that Minor or Tribe higher and
offers it even with little improve-relations desire; war scoring is unchanged.
See [DR-20261110-31](dr-20261110-31).

## Related

- [AI personalities](ai-personalities)
- [Hidden agendas](hidden-agendas)
- [Phase planner architecture](phase-planner-architecture)
- [Phase planner dispatch](phase-planner-dispatch)
- [Economy planner](economy-planner)
- [Civilian work planner](civilian-work-planner)
