# Diplomacy Planner

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Full AI scores and emits **diplomatic orders**: overtures, alliances, breaks, wars, peace, boycotts, interventions—always inside legal diplomacy rules from [diplomacy](diplomacy).

## Architecture / implementation

**Scoring:** each order type has a base utility adjusted by relation, threat, personality thresholds, hidden-agenda modifiers, and colony/overseas profit signals.

**War desire:** computed score gated by agenda max-relation thresholds and target bonuses (weaker neighbor / ally for backstabber). Improve-relations desire is the peaceful counterpart. A weak target's wardens are priced in: every Great Power a declaration would call to the victim's aid — embassy holders and deed holders alike — costs −8, capped at −24 ([DR-20261110-20](dr-20261110-20)), so a Minor Nation or Tribe whose land a crown has bought is the harder war.

**War memory:** the score carries the pair's history ([DR-20261113-25](dr-20261113-25), [DR-20261114-01](dr-20261114-01), `AiWarMemory`). **Weariness** — past `12` turns at war a court loses `1` desire a turn (`diplomacy.war_weariness`), and takes a white peace it would otherwise refuse, so a war that takes nothing ends; a court whose reading of the balance is clearly superior against a **Great Power** never tires. **Pointless-war erosion** ([DR-20261118-27](dr-20261118-27)) — past the grace, a war with no attack on the enemy's ground for `4` turns (`diplomacy.pointless_window`) erodes `10` desire a turn (`diplomacy.pointless_step`) from the first quiet turn, because an outmatch is not a benefit and the victory press is not a prosecution; an attack restarts the window, so the exemption now covers a war being **prosecuted**, not a stronger court standing still. **Truce** — a peace that ended an **unfought** war (under `6` turns) holds the pair `40` below its desire for `30` turns, so the 4-turn declaration cooldown cannot be spent re-declaring with the desire that just failed. A war actually prosecuted ends in a settlement and leaves no truce. All three read **every** pair, colonial ones included: strength against a Minor or Tribe is the precondition for a landing, not evidence of one, so a colonial war still wears. All three lower desire, never legality; the candidate trace carries `memory: -N` and `pointless: -N`.

**Reading the chart:** the unit terms of the score are the court's own reading of the docket ([DR-20261112-09](dr-20261112-09)), and the commodity term — +5 per target commodity the attacker holds none of, capped at +15 — counts only provinces that court has charted at `fogged` or better ([DR-20261113-03](dr-20261113-03)). An unseen colony therefore adds nothing to the need. Ownership, province counts and the intervention risk stay published; difficulty never widens the reading.

**Overture policies (seed):** decay-aware timing; embassy-kickback valuation; favoured-trading-partner competition.

**Colony awareness:** overseas profit and purchase-land opportunities bias economic diplomacy; war/conquest targets can inherit feedstock-acquisition biases from the economy planner. The deed nudge behind an overture reads charted land only, so a court opens an envoy chain where it has seen a resource worth buying, not across an uncharted sea ([DR-20261113-03](dr-20261113-03)). **A Tribe it can buy is preferred to one it can storm** ([DR-20261114-02](dr-20261114-02)): a charted Tribe at peace, nobody's colony, whose next envoy stage the purse covers, lifts that step by `20` (`35` for `Join Empire`) even below `improve_min_desire`, and the court declares no war on a Tribe while the ambition stands or a chain is already held — a declaration would clear what the court has paid for, and a Tribe's provinces never count toward victory ([factions](factions) § Tribe).

**Candidates:** enumerate legal orders only; treasury-side costs consulted so diplo spend does not bankrupt parallel trade/build plans.

**Money first (current product):** a court that cannot pay for the muster it is saving for
declares no new war, whatever its war desire says — a war it cannot fund only costs it
armies. The gate reads the same goal as every other spender (`AiIncome`, DR-20261113-19)
and blocks declarations only, never peace, treaties or offers. A caller that publishes no
order of battle for the court leaves the published rules unchanged.

**Buy out of the crown wars (current product, [DR-20261118-20](dr-20261118-20)):** the
planner's own purse leg. A court at war with a fellow Great Power that cannot re-arm —
on an overstretched footing (`fronts`) or with a purse under the price of its next
muster (`army.min_treasury` plus `AiArmyReinforce.cheapest_line_price`, while the
court stands under its war-target regiments) — composes the white peace to that crown
itself, even while the victory press holds the desire above the peace bar: a war it
cannot pay for is a peace it takes while it saves for the army that can. Minor and
Tribe wars are colonial business and are never bought out; the pair's peace-offer
cooldown and the answering court's stance are unchanged. The re-declaration side
honors the pair's truce: while a bought peace's truce window stands, no new crown war
opens on that pair ("the pair's truce holds"), so a peace bought at turn *t* is not
re-declared at *t+1*.

**Treaties, not stalls (current product, [DR-20261115-19](dr-20261115-19)):** with the binding pact shipped, the planner's war and treaty slots read the same lifecycle the player's panel does. A war the rules refuse because the pair holds a non-aggression pact or an alliance is a **break candidate** in the peaceful slot (`warDesire − 10`), not a permanent block; the break clears an alliance too, waits out the one-turn lock, and the next free order is the declaration. The pact rung itself is scored as a **peace lock** (+8 when war desire is low against a peer) and stands down when the court is already in the declare band. Join Empire to a Great Power is priced by the target's plausible answer (near-defeat or a ≥ 2× published power gap): an accept-likely rung gains +30 and a doomed rung is not offered. The backstabber's betrayal pull runs at full weight under an alliance and at half under a bare pact.

**The break waits for the host, then leads ([DR-20261119-09](dr-20261119-09)):** a court that stands short of the win bar with its host still under strength is banking for the line that takes the provinces it needs — and a break its war could not follow spends the relation cascade for nothing, so while that bank holds the break candidate reads `the court is banking for its army`. **The host it waits for is the peace-time one ([DR-20261125-13](dr-20261125-13)):** `AiIncome.banking` measures the host against `desired_regiments(config, false)`, the guard raised by the thinnest wall ahead, never the war-time target — `army.war_extra` is the increment the war itself pays for, so a bank that waited for it waited for the war it was holding. Measured on seed 1500 before the fix: Portugal broke its pact with Spain at turn 4 at desire 73 and then sat at desire 80 with `the host line 8 of 9` for 195 turns, while its own ledger dropped the ninth regiment as out of reach — zero Great Power declarations in the run. On the peace-time read the same seed opens four Great Power wars after turn 10 (England→Portugal t32/t78/t100, Portugal→Spain t76) and breaks four pacts. The purse leg still holds: a court whose chest is not yet in the purse, or whose host is under its peace stand, banks as published. Once the host stands (the bank released, the gap holding), the break on a pact-bound Great Power takes the one order before any petty war beside it: the war ban lifts the next turn, and the banked host marches on the big holder behind it. A Great Power war that needs no break still leads; a court with no gap to clear keeps the published order; a frozen baseline's income row carries no gap, so the shared planner never leads it to a break.

Trace should expose top candidates and the winner per slot for debugging ([turn trace interpretation](turn-trace-interpretation)).

## Related

- [Hidden agendas](hidden-agendas)
- [AI personalities](ai-personalities)
- [Diplomacy (game)](diplomacy)
- [Phase planner architecture](phase-planner-architecture)
- [Treasury planner](treasury-planner)
