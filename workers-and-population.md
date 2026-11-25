# Workers and Population

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Workers as Separate Population Model

**Workers are a separate population model** — they are not map units. Civilian units (Explorer, Builder, Engineer, etc.) deploy, move, and work on terrain; workers are industrial labour in the capital, assigned to production, and never appear on the map.

Per Imperialism II 02-economy: workers "in your city" supply labour for industry. They consume food and luxuries directly from the player's stockpile.

---

## Worker Tiers

| Tier | Labour/turn | Food | Luxury (trained only) |
|------|-------------|------|------------------------|
| **Peasant** | 1 | 1 grain or meat | None |
| **Apprentice** | 4 | 1 grain + 1 meat | Refined sugar |
| **Journeyman** | 6 | 1 grain + 1 meat | Cigars |
| **Master** | 8 | 1 grain + 1 meat | Fur hats |

---

## Recruiting, Training, and Disbanding

Source of truth for worker pool changes outside of military / naval builds and consumption strikes. Values below are the **authoritative SPEC** values for v1; the program-level worker action catalog (`game data package`) MUST match them exactly.

### Costs (v1, program-level catalog, authoritative)

| Target tier | Action(s) | Stockpile / treasury cost | Worker pool cost |
|-------------|-----------|---------------------------|------------------|
| Peasant | Recruit | `fabric` × 2 | — |
| Apprentice | Recruit or train | treasury **200** + `paper` × 2 | 1 peasant consumed |
| Journeyman | Recruit or train | treasury **500** + `paper` × 5 | 1 peasant consumed |
| Master | Recruit or train | treasury **1000** + `paper` × 10 | 1 peasant consumed |

**Treasury** values are **ducats** (integer), the same treasury field used by `BuildUnitOrder` costs. For non-peasant tiers, **recruit and train share this exact cost row** — there is no separate "recruit non-peasant" cost row.

### Recruit

- **Peasant:** Pay `fabric` × 2 from the stockpile; add **+1 peasant** to the pool. No worker consumed.
- **Apprentice / Journeyman / Master:** Pay the treasury + paper amounts above and consume **1 peasant** from the pool; add **+1** of the target tier. Requires the tech gate for that tier to be unlocked (see Tech gates).
- **UI (Empires of the Sea):** the ledger's `WORKERS` tab lists every tier with `RECRUIT`, which files **one** order. A tier the crown can pay for more than once also carries one **batch press** under its row — `Recruit ×N · <whole price>` — that files **N** orders in one press, N being the tightest of the free peasants, the treasury and the paper the cost row asks per head. A batch that stops short names the limit that stopped it, and the queue reads the batch as one line. Each order in a batch is the published `RecruitWorkerOrder` and pays its own cost in Build / work, so a batch is never a discount and never a promise the crown cannot keep. **Every row also names its own deal on the sheet** ([DR-20261118-02](dr-20261118-02)): one dim line under the row prints the price one head pays (`Recruit 200 ducats · Paper ×2`), then the clause that matters — the two studies a locked tier waits on (`needs Apprentice Workers and Sugar Refining`, from the Tech gates table below), the validation reason that stops a payable row (`insufficient treasury`), or what one worker of the tier eats (`eats 1 grain + 1 meat and Refined Sugar a turn`). The line is printed, not a hover, so a phone reads the deal before the press; the control's tooltip keeps the same words.

**The tab names what the court would recruit** ([DR-20261122-01](dr-20261122-01)). Under the `LARDER` block and above the tier rows, one gold line prints the workers the crown's own economy pass would buy this phase — `The court would recruit 3 Peasants and 1 Apprentice this phase.` Each tier comes in the ladder's own order with the count the plan books, three tiers named and the rest counted (`… and 1 more`), and every tier the plan buys leads with `▸` before its name, so the head is found among four rows instead of being pressed blind. The sentence that says what that mark means stands directly under the line — `A ▸ marks the tier the court would recruit this phase.` — because the tab keeps no footer, and a phone would drop one anyway ([DR-20261123-08](dr-20261123-08)). The reading is the `recruitment_orders` call the phase books, through one home (`MapPlayEconomyCourt.recruit_orders`) over the same larder slack, muster hand and harvest pace the phase reads, so the tab cannot name a head the close would refuse and cannot disagree with what the crown's Auto seat does on the same turn.

A plan that buys none names the gate its own figures show, in the order the planner weighs them: the target the pool already holds (`the court would recruit no worker this phase — its pool already stands at the 10 it keeps`), the larder (`… its larder cannot feed another mouth`) or the bank a bar-short court keeps (`… it banks its purse for the army its bar still needs`). A refusal the sheet cannot read — the purse's floor, the levy's hand, a locked tier's study — stays the tier rows' own crimson line and is never re-invented in gold. Nothing is recruited, paid or demoted by the reading, and no save field moves.

### Train (peasant → higher tier only)

- Converts exactly **one peasant** into **one** worker of a higher tier (apprentice, journeyman, or master) per queued order.
- **No direct tier-to-tier training.** To upgrade a journeyman to master, the player must **disband** that journeyman to a peasant (immediate, see Disband) and then queue **train master** for that peasant.
- **Model-layer note:** at the model layer, "train" is expressed as a `RecruitWorkerOrder` with `targetTier ∈ {apprentice, journeyman, master}` (a peasant is consumed per the cost row); there is **no** separate `TrainWorkerOrder` type. UI may render "Recruit" and "Train" as distinct controls per tier but emits the same order type.

### Disband

- Immediately decrements the chosen trained tier by **1** and increments **peasants** by **1**. Strict per-tier demotion to peasant (journeyman → peasant, apprentice → peasant, master → peasant). Disband does not skip tiers in any other way.
- **Not queued in Build / work;** applies on player action during the **Orders** phase.
- **No refund** of prior train / recruit costs (treasury, paper, fabric).
- **UI (Empires of the Sea):** the ledger's `WORKERS` tab lists every tier with `RECRUIT`, and a trained tier whose pool holds at least one worker also offers `DISBAND`. The control is inert (with the reason in its tooltip) when the tier is empty, the peasant row never offers it, and the toast names the demotion with no refund.

### Phase placement

- **`RecruitWorkerOrder` resolves in Build / work (phase 12)** **before** `BuildUnitOrder` (military, naval, civilian) per turn-resolution-phase-details _(CT program spec; out of wiki scope)_ § Build / work.
- **Same-turn labour:** Build-phase worker actions affect **next turn** Production only (Consumption → Production already ran earlier in the turn). The phase sequence is **not** reordered to support same-turn labour from new recruits.
- **A starving court's own seat sheds force ([DR-20261124-09](dr-20261124-09)).** The rival pass and the Auto seat read the coming close's larder every plan turn: a strike is per-turn, so a court that would leave the pool unfed for a second turn running sheds the mouths its harvest cannot carry — an empty hull through the breaker's yard, then the thinnest colours through Dismiss — each returning one peasant, until its bill fits under the land. A court that can still pay does not shed: lock-recovery buys the ration out of the whole purse first ([treasury-planner](treasury-planner) § Modes).
- **The hand eats, the wheel waits.** The crown's Build/work pass drains before its Consumption, so a recruit hired in the Orders phase is in the pool and eats with the court at that turn's close — it simply turns no wheel until the next Production phase. The phase report names the deferral (`arriving`, `labour_next_turn`), and a hand that strikes for its ration defers nothing, because it had no labour to give.
- **Disband** is not a queued order; it applies immediately on player action during the Orders phase. After disband, the player may queue `RecruitWorkerOrder(targetTier: …)` for the new peasant in the same Orders phase.
- **Completion is news.** A `RecruitWorkerOrder` that resolves is announced on the crown's [Gazette](the-gazette) that turn, naming the tier trained — the same beat every `BuildUnitOrder` gets. An order the turn cannot keep is refused at resolution and never printed.

### Peasant reservation

At order validation and UI affordance, the System MUST reject any new recruit / train / military build / naval build order that would exceed the **available** peasants computed from:

`availablePeasants = pool.peasants − sum(pending peasant consumes from queued worker actions + queued military / naval builds)`

**Civilian builds do not consume peasants.** Order suggestion APIs and AI planners MUST respect the same reservation rule.

### Tech gates

| Target tier | Required techs |
|-------------|----------------|
| Peasant | — |
| Apprentice | `apprentice_workers` and `sugar_refining` |
| Journeyman | `trained_journeymen` and `cigar_production` |
| Master | `master_artisans` and `hat_production` |

Tech ids reference [tech-tree-labour-economy](tech-tree-labour-economy) and [tech-tree-new-world](tech-tree-new-world). Locked tiers cannot be recruited or trained.

### Strike workers

Workers on food or luxury strike may still be **recruited** or **trained** if the cost row is met. **Rationale:** strike is a per-turn labour state (not a worker-state flag); recruit / train acts on **pool counts**, not on individual worker objects, so adding a strike gate would require new per-worker tracking and would surface no v1 gameplay benefit (matches Imperialism II behaviour).

**The famine order ([DR-20261125-11](dr-20261125-11)).** A strike is per-turn, so a court that strikes should bend out of it. Two turns unfed is a famine, not a pantry, and an Auto court then sheds the mouths **nothing can pay for** — at most two a close (an empty hull through the breaker's yard first, then the thinnest colours through Dismiss). The order reads four numbers and prints them: the bill the close will eat, the harvest the court's own land lands, the store the granary holds and the purse. The granary covers the bill first, then the purse buys the rest at the market's cheapest food — the lock-recovery's own buy ([treasury-planner](treasury-planner) § Modes) — and only the gap left after both is shed. So a court with grain in store, or with ducats to buy it, keeps its army; a court that truly cannot pay loses a rank at a time and says `Larder: bill 8 · harvest 2 · store 0 · purse 0` before `Dismisses 2 regiments — 2 peasants return to the fields`. Each shed mouth returns one peasant to the pool ([military-armies](military-armies) § Dismissing regiments).

### Order rejection reasons (validation)

`RecruitWorkerOrder` may be rejected with one of:

- `Insufficient workers` — not enough peasants given the reservation ledger above.
- `Insufficient materials` — insufficient fabric or paper in the stockpile.
- `Insufficient treasury` — insufficient ducats for the tier's treasury cost.
- `Required technology not unlocked` — the target tier's tech gate is not satisfied.

### Military and naval construction

Regiments and ships continue to consume **1 peasant** per build (headcount, not idle labour) as specified in [military-units](military-units) and [ships-and-naval](ships-and-naval). These peasant consumes count toward the reservation ledger above. The reverse holds too: a dismissed regiment or a hull sent to the breaker's yard returns **one peasant** each, with no material or treasury refund ([military-armies](military-armies) § Dismissing regiments, [DR-20261109-01](dr-20261109-01)).

---

## Consumption and Production

- **Phase order:** Consumption runs **before** Production in turn resolution (after Extraction and Riches-to-treasury). Production uses the stockpile **after** food and luxury deductions, and labour from **idle** workers only (see below).
- Workers consume food and luxuries from the player stockpile during the Consumption phase (implementation: central stockpile; transported-then-warehouse ordering is not modelled separately).
- **Food strike:** If a worker’s required food cannot be met, that worker **stays in the WorkerPool** but is **on strike** for labour that turn (no partial labour for a shortfall). There is no grace period and **no removal** from the pool for missing food.
- **Worker food priority (high to low):** Masters → Journeymen → Apprentices → Peasants. Within a tier, workers are fed in full units only: as many as possible receive a full ration; the rest are on strike for food.
- **Luxury strike:** A trained worker who did **not** receive food consumes **no** luxury that turn. Among food-fed trained workers, luxury is assigned and deducted **all-or-nothing** per worker (up to one unit per worker per tier, capped by stockpile). Workers who are food-fed but do not receive a luxury unit are **on strike** for labour (same as food strike for productivity).
- **Idle (labour):** A worker who is food-fed and, if trained, received their tier luxury assignment for that turn. Only idle workers count toward **available labour** for Production.
- **The WORKERS ledger forecasts the larder** before the phase runs: the store's food and the luxuries the pool wants, every appetite the phase pays (the army, the navy, the wards and the recruits already under orders), and the tier a shortfall strikes first — Masters before Peasants. The reading is the phase's own deduction order over copies, so asking never spends a ration, and it sits on the tab rather than in a hover hint (touch parity, `REQ-P5-07`).
- **The turn's close warns a turn early ([DR-20261119-11](dr-20261119-11)):** when the phase that just closed fed every mouth but the next would not, the court hears one line on the despatch lane — `The larder runs short — 2 food; 1 worker will strike at the next close, masters first.` — while it can still hire, feed or sell. The figure is the same dry run the tab prints (the ledger's own projection, so one turn never prints two larders), a luxury is named in the good's own label when the food covers the pool, and a phase that already struck keeps the line to itself because its own summary names the strikers. A covered larder says nothing.
- Production uses labour: one labour per resource input consumed by a recipe (e.g. 2 timber → 1 lumber = 2 labour).
- **Military/naval build costs** that consume a peasant from the pool use **headcount**, not idle labour (food strikers remain draftable).
- Total food demand = workers + navy + army + hospital staffs.
- **The harvest a rival plans with ([DR-20261116-14](dr-20261116-14), [DR-20261125-12](dr-20261125-12)):** a rival court's growth gates read the **harvest**, not the pantry — the ration food its own estates carry, less every mouth the consumption phase feeds. A court whose harvest cannot carry one more ration arms no further (its muster trace names it) and leads its Builders to the ration estates, so the food income for the army it desires is provisioned before that army is raised; the hire's own pace reads the same slack, so the pool grows no mouth the land cannot carry (issue #1516).
- **Navy food:** Each ship in the player's fleets consumes **2 food units** per turn (same grain/meat abstraction as military upkeep; a ration trim was prototyped and measured a regression — the trim stays off, [DR-20261116-10](dr-20261116-10)); see [ships-and-naval](ships-and-naval) § Ship food upkeep). Deduction order for the Consumption phase: **land military regiments first**, then **navy (all owned ships in all fleets)**, then **workers** (with worker starvation and luxury deduction unchanged), then the **hospital staffs** — 2 food per hospital level, whole staffs only, the seat's ward first ([combat](combat) § Regiment condition; [DR-20261112-04](dr-20261112-04)). Any `ship_type_id` present in fleet state that is **not** in `ShipEconomyCatalog` is invalid data: the System **must fail** turn resolution (session error) rather than ignore or silently skip.
- **Naval combat:** Navy feeding shortfall uses the **same morale multipliers** as land military feeding shortfall for that player (see turn-resolution-phase-details _(CT program spec; out of wiki scope)_ § Consumption): effective naval strength in sea battles is scaled by that multiplier derived from `fullyFedShips / totalShips` for the turn. **The squadron names it ([DR-20261124-15](dr-20261124-15)):** the fleet dossier prints, under its strength line, `Rations · the whole fleet fed · sea battles fight at full morale` or `Rations · 60% of the hulls fed · sea battles fight at 0.75 morale` — the share of the crown's hulls the last Consumption fed and the band every sea battle reads, off its own ledger's `navy_feeding`. The ladder is `ArmyModifiers`' own, so the army's band and the navy's can never name different morale; a rival's squadron prints none, because her larder is not the crown's to read, and neither does a session with no ledger. Nothing moves: no hull eats more or less and no battle's outcome changes. **The band reaches the odds too ([DR-20261125-07](dr-20261125-07)):** the dossier's zone share folds the same rations in, so a fleet fed short reads the water it would actually lose rather than an even one its larder cannot hold.

---

## Rival training throttle

A rival Great Power trains through the same rows as the human, but it holds no player judgement to spend a pool back, so the [economy planner](economy-planner) keeps two floors. They bound the rival only; the human worker tab may still train away its last peasant.

- **One peasant stays in the fields.** A training that consumes a peasant (apprentice, journeyman, master; a peasant recruit consumes none) is never planned while the pool holds **one or no** peasants. A court at two may train down to one and no further, so it can still muster and grow.
- **The purse keeps `economy.min_treasury` (500 ducats) while the court could train again next turn.** If a trained-tier row the court's own techs open could still be paid out of the purse above 500, no training that would leave less than 500 behind is planned. If no such row is payable, the one training the purse affords is taken and the reserve does not block it. Materials are never reserved; Production refills them in the same turn.
- **Order:** up to `economy.max_recruits` (1) rows a turn, highest tech-gated tier first, each checked against both floors before it is planned — the plan ends one row early rather than abandoning a row. A court at or over `economy.worker_target` (10) plans nothing.
- **The store feeds, the land paces** ([DR-20261125-12](dr-20261125-12), issues #1059 and #1516). The hire reads two ledgers as two figures. The **store** the Consumption phase leaves once the army, the navy and every worker have eaten (`fed_slack`) is the famine's own read: a court with no ration spare hires no mouth, whatever its land lands. The **harvest** slack is the land's pace, which no hire past the muster's floor may pass. The pace is **every** court's, not only the one banking for its conquest — a court that grows past its land buys every dinner on the market, and the measured seed 1500 run turned a thin harvest into nine mouths and nine strikers for the rest of the age. The muster's own provision is the one exception: while the pool cannot carry the levy's floor (`army.min_peasants` plus the levy's hand), the banking court's farmhand is bought past the land, because the store still covers that mouth and the army is what the court banks for; while the bank holds and the pool carries that floor, the trained tiers wait for the muster to stand. The no-reading sentinel is **`-2` alone** — "no harvest to count", and the figure a court the pass has not noted hands back — so every other value is a reading, and a deficit of two or more now holds a hire the old `>= -1` test waved through. A caller with no reading, or no bank, keeps the published ladder exactly, and the #489 fed-slack gate stands behind the pace either way.

The crown reads the same ladder on its own tab, in gold above the tier rows
([DR-20261122-01](dr-20261122-01)), asked for her own seat rather than a
rival's.

See [DR-20261111-06](dr-20261111-06), [DR-20261119-12](dr-20261119-12),
[DR-20261122-01](dr-20261122-01).

## Relations

- **Player** → **WorkerPool** (or Population): per-player worker counts by tier.
- Workers consume from Player stockpile. Workers supply labour to production.

---

## Implementation

Data structures in economy-models _(CT program spec; out of wiki scope)_. Worker model distinct from Unit; workers live in economy (TDD 04), not unit model (TDD 05). Config is program-level (no JSON rulesets).

**Current scope:** Food and luxury consumption, land military and navy upkeep order, and worker **strike** rules (no removal for missing food) are implemented in `economy_consumption.dart` and `worker_economy.dart` (peasant 1 food unit, trained 2 food units — one grain and one meat; a ration trim was prototyped and measured a regression, [DR-20261116-10](dr-20261116-10); order land military → navy → workers; worker food priority Masters→Peasants; `WorkerIdleCounts` / `ConsumptionResult.idleLabour`; `resolveProduction` takes post-consumption `idleLabour`). Navy: 2 food units per ship per turn from catalog after land military, before workers. **Luxury consumption:** trained workers deduct tier luxury only when food-fed and assigned a unit; shortage of luxury zeros labour for that tier for that turn.

**Recruit / train / disband (v1):** Costs and semantics in the § Recruiting, Training, and Disbanding section above are authoritative; the worker action cost catalog lives in `game data package` at program level (no JSON rulesets in v1). `RecruitWorkerOrder` is a new order type validated in the order engine and applied in Build / work **before** `BuildUnitOrder`. Disband is not a queued order; it is applied immediately during the Orders phase by `GameService` (or equivalent) and persists with the player's `WorkerPool`.

---

## Luxury consumption (in scope)

- **Commodity per tier:** Apprentice → 1 refinedSugar; Journeyman → 1 cigars; Master → 1 furHats. Commodity ids per [commodity-catalog](commodity-catalog).
- **Deduction:** After worker food allocation, the System deducts luxury only for workers who become **idle** (food-fed and assigned a unit). Count per tier = min(food-fed count for that tier, stockpile quantity). Food-unfed trained workers incur **no** luxury deduction.
- **Order:** Masters, then Journeymen, then Apprentices (each tier uses its own commodity).
- **Labour effect:** Effective labour for Production is derived from `WorkerIdleCounts` after Consumption (see Implementation). UI/AI preview uses `effectiveLabourForWorkers` / `previewWorkerIdleLabour` with the same rules, including land military and navy food first when regiment and ship counts are provided.

---

## Acceptance Criteria

- Given a player owns one or more fleets whose `shipTypeIds` entries are all present in `ShipEconomyCatalog` and the player has a non-negative integer quantity of grain and meat in the central stockpile  
  When the System executes the Consumption phase for that player after land military upkeep  
  Then the System deducts **2 food units per ship** (from grain and meat per the same rules as military upkeep) for every ship in those fleets before deducting worker food, and does not reduce any stockpile commodity quantity below zero except by those deductions.

- Given a player's fleet lists a `ship_type_id` that is not a key in `ShipEconomyCatalog`  
  When the System executes the Consumption phase for that player  
  Then the System fails turn resolution with an error (invalid fleet data).

- Given a player has a WorkerPool with non-negative integer counts for each worker tier and a central stockpile as described in [stockpiles-and-production](stockpiles-and-production)  
  When the System executes the Consumption phase for that player  
  Then the System deducts food from the stockpile for military upkeep first (when applicable), then allocates worker food in priority order **Masters, Journeymen, Apprentices, Peasants**, assigns full rations only (no fractional workers fed), leaves all worker headcounts unchanged, and records **idle** vs **on strike** for labour per the food and luxury rules above.

- Given a player has at least one food-fed trained worker in a tier and a non-negative stockpile quantity of that tier's luxury commodity (refinedSugar, cigars, or furHats respectively)  
  When the System executes the Consumption phase for that player  
  Then the System deducts up to one unit of that luxury per food-fed worker of that tier, not exceeding the food-fed count or the stockpile quantity (e.g. 2 food-fed apprentices and 1 refinedSugar → deduct 1 refinedSugar), and deducts **no** luxury for workers who were not food-fed.

- Given a worker remains in the WorkerPool after Consumption but is **on strike** (insufficient food for a full ration for that worker, or for trained tiers insufficient luxury assignment after food)  
  When the System executes the Production phase for that player  
  Then the System counts that worker's labour contribution as **zero** for that turn while the WorkerPool headcount is unchanged, and Production uses the post-Consumption stockpile and **WorkerIdleCounts** (or equivalent) for the labour budget.

- Given a Great Power player has at least `2` fabric in the stockpile  
  When the System resolves a queued `RecruitWorkerOrder(targetTier: peasant)` for that player in the Build / work phase  
  Then the System deducts `2` fabric from the stockpile, increments `pool.peasants` by `1`, and no stockpile quantity or worker pool count becomes negative.

- Given a Great Power player has at least `1` peasant in `pool.peasants`, `apprentice_workers` and `sugar_refining` in `techUnlocked`, treasury ≥ `200` ducats, and `paper` ≥ `2` in the stockpile  
  When the System resolves a queued `RecruitWorkerOrder(targetTier: apprentice)` for that player in the Build / work phase before any `BuildUnitOrder`  
  Then the System deducts `200` ducats from treasury, deducts `2` paper from the stockpile, decrements `pool.peasants` by `1`, and increments `pool.apprentices` by `1`.

- Given a Great Power player has at least `1` peasant, `trained_journeymen` and `cigar_production` in `techUnlocked`, treasury ≥ `500` ducats, and `paper` ≥ `5` in the stockpile  
  When the System resolves a queued `RecruitWorkerOrder(targetTier: journeyman)` for that player in the Build / work phase  
  Then the System deducts `500` ducats from treasury, deducts `5` paper from the stockpile, decrements `pool.peasants` by `1`, and increments `pool.journeymen` by `1`.

- Given a Great Power player has at least `1` peasant, `master_artisans` and `hat_production` in `techUnlocked`, treasury ≥ `1000` ducats, and `paper` ≥ `10` in the stockpile  
  When the System resolves a queued `RecruitWorkerOrder(targetTier: master)` for that player in the Build / work phase  
  Then the System deducts `1000` ducats from treasury, deducts `10` paper from the stockpile, decrements `pool.peasants` by `1`, and increments `pool.masters` by `1`.

- Given a Great Power player has `pool.peasants == P` and a set of pending orders in `currentOrders` that would consume `R` peasants in total (worker recruit / train + military / naval builds, excluding civilian builds) such that `R == P`  
  When the player attempts to queue another order that consumes a peasant  
  Then the System rejects the new order with reason `Insufficient workers` and `pool.peasants` is unchanged.

- Given a Great Power player has `pool.journeymen ≥ 1`  
  When the player applies a disband action for one journeyman during the Orders phase  
  Then the System immediately decrements `pool.journeymen` by `1`, increments `pool.peasants` by `1`, does not enqueue any order in `currentOrders`, and does not refund any prior treasury, paper, or fabric cost.

- Given a Great Power player is in the Orders phase, holds `pool.journeymen ≥ 1`, has `master_artisans` and `hat_production` in `techUnlocked`, treasury ≥ `1000` ducats, and `paper` ≥ `10` in the stockpile  
  When the player applies disband on one journeyman and then queues `RecruitWorkerOrder(targetTier: master)`, then ends the turn  
  Then after Orders the journeyman count is `−1` and peasants `+1` (immediate), and after Build / work the master count is `+1`, peasants is `−1` (returning to its pre-disband value), treasury is `−1000` ducats, and paper is `−10`.

- Given a Great Power player does not have the target tier's required techs in `techUnlocked`  
  When the player or AI attempts to queue or suggest a `RecruitWorkerOrder` targeting that tier  
  Then the System rejects the order with reason `Required technology not unlocked` and does not modify treasury, stockpile, or worker pool.
