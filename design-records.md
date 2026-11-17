# Design Records

Canonical store of **design clarifications** for Empires of the Sea. When Game rules or AI wiki text is unclear, contradictory, or underspecified, a record documents the chosen design before (or with) wiki + code updates.

See also: [Design Changelog](design-changelog) (newest-first index).

## ID scheme

`DR-YYYYMMDD-NN`

| Part | Meaning |
|------|---------|
| `YYYYMMDD` | UTC date the decision is recorded |
| `NN` | Sequence that UTC day (`01`, `02`, …); next free after existing IDs that day |

Examples: `DR-20261108-01`, `DR-20261108-02`, `DR-20261109-01`.

- **Sort order:** IDs sort chronologically as plain text (date, then sequence).
- **Wiki page:** one page per record, slug `dr-YYYYMMDD-NN` (lowercase), title `DR-YYYYMMDD-NN — Short title`.
- **Index:** list records **newest-first** in the table below; always add a matching [Design Changelog](design-changelog) line.

Do not reuse IDs. Do not renumber after publish.

## Record template

Each `dr-YYYYMMDD-NN` page must include:

| Section | Content |
|---------|---------|
| **Status** | `accepted` (default after ship) / `superseded by DR-…` |
| **Date** | UTC `YYYY-MM-DD` matching the ID |
| **Theme** | One short theme (batch related gaps under one theme when practical) |
| **Sources** | Wiki pages / sections that were unclear (and pages checked that did **not** already resolve it) |
| **Ambiguity** | What was unclear, contradictory, or missing |
| **Change** | The elucidated rule / AI behavior (precise; player- or AI-facing) |
| **Reasoning** | Why this design; **P5 first**, then P1–P4 as applicable (`REQ-P5-*` / `RUB-P5-*`) |
| **Impact** | Wiki pages edited; code/systems affected; player-visible effect |
| **Supersedes** | Prior `DR-…` if any (else none) |

## Index (newest first)

| ID | Title | Theme | Status |
|----|-------|-------|--------|
| [DR-20261118-11](dr-20261118-11) | The raise yards price their whole line before the crown signs | The shipyard's and the drill yard's one press: one wrapped line above it prints the walk's own sum and the purse it leaves (`19,500 ducats · 4 Lumber · 3 Fabric · 3 workers — the purse keeps 500 of 20,000.`), or how many ready rows wait and why, and the receipt says what was paid — `RaiseBatchSum.plan` walks the same gate the filing walk files, so the sheet can never promise a line the press would refuse; nothing a line costs moves | accepted |
| [DR-20261118-10](dr-20261118-10) | The bench score is the AI's measure; the full-AI campaign is observation | **Owner decision:** the ai-bench subject score is the only gate an AI change answers to; the full-AI campaign is observation (courts compete, some starve, that is the game working); no published-number lever for a losing court, and future AI changes run the bench scorer only | accepted |
| [DR-20261118-09](dr-20261118-09) | The muster rail names each craft's work and the study a hire waits on | The province dossier's TRAIN CIVILIANS rail: one line under every craft's price prints what it does (the roster's Role column) and, until the study lands, `· needs Merchant Companies` / `· needs Early Steam Engine` in crimson with the press greyed out and the same sentence on its tooltip — the gate read once (`CivilianHire.locked_tech`) and shared with the order that refuses the hire; nothing a hire costs moves | accepted |
| [DR-20261118-08](dr-20261118-08) | The shipyard lays down its whole slip in one press | The fleet dossier's **Launch all ready (n)** press: one `BuildUnitOrder` per ready hull type in the yard's order, each validated against the ledger the earlier orders leave (the queue reserves the peasant; the walk draws cash and materials down), stopping at the first refusal, one receipt; `batch_ready` keeps a hull already under orders out of the count, while a single row's Launch stays one tap; nothing away from the capital port; nothing a launch costs moves | accepted |
| [DR-20261118-07](dr-20261118-07) | The drill yard raises its whole line in one press | The army dossier's **Muster all ready (n)** press: one `BuildUnitOrder` per ready type in the yard's order, each validated against the ledger the earlier orders leave (the queue reserves the peasant; the walk draws cash and materials down), stopping at the first refusal, one receipt; `batch_ready` keeps a standard already under orders out of the count, while a single row's Muster stays one tap; nothing a muster costs moves; the fleet shipyard's launch rows are the named follow-up | accepted |
| [DR-20261118-05](dr-20261118-05) | The deed names what it buys, not only its price | The Merchant's land purchase: one dim line under the 15× price prints what the deed keeps — `Deed: your bid fills first on 1 grain / turn, and a rival's buy pays you a share · Genoa's town rises to L2` — the book's own per-tile unit, the first right of refusal and the town level `MinorTownGrowth` develops, and no unit clause on ground the seller never works; the crew's sheet names the holder; the sealed relation score stays sealed; nothing a deed costs moves | accepted |
| [DR-20261118-06](dr-20261118-06) | The town names what the level pays, not only what it costs | The Builder's `upgrade_town` row and the towns sheet print the level's own payoff under the price — `L2 pays 1 manufacture per 4 raw its own estates deliver · the Garments works need a level-2 town`, `L3 pays no manufacture — it is the road to L4`, `L4 pays 2 manufactures per 4 raw its own estates deliver · the Rum works need a level-4 town` — off the bonus table and the recipe catalogue's `min_town` gate; the works clause names the gate, never that this town opens it; a finished town and one already raising price nothing; nothing a town costs moves | accepted |
| [DR-20261118-04](dr-20261118-04) | The college names what a study opens, not only its price | The college ledger: every AVAILABLE row prints, under its era and RP, what the study opens in the catalog's own phrases (`Improves: extraction cap Timber 2.`) — or, for an advance that only opens the road, the advances it leads to (`Unlocks: research paths to …`); the road stays the chart's reading; printed, never a hover; nothing a study costs moves | accepted |
| [DR-20261118-03](dr-20261118-03) | The worker roster names the price and the ration, not only the rank | Ledger WORKERS tab: one dim line under every tier row prints the price one head pays (`Recruit 200 ducats · Paper ×2`) and then the clause that matters — the studies a locked tier waits on (`needs Apprentice Workers and Sugar Refining`), the validation reason that stops a payable row, or what the tier eats (`eats 1 grain + 1 meat and Refined Sugar a turn`); printed, never a hover; nothing a hire costs moves | accepted |
| [DR-20261118-02](dr-20261118-02) | The ration outranks the crew bank, and the bench's baseline courts run their own economy | AI market / bench wiring: a starving court whose purse cannot hold the crew price bids its whole purse on food (the #925 margin zeroed it and the workforce struck forever), and the bench's baseline courts route their footing through their own planner again (the #853 typed call crashed their whole economy pass — every score since was measured against rivals that could not buy) | accepted |
| [DR-20261118-01](dr-20261118-01) | The drill yard names the regiment, not only its price | Army | accepted |
| [DR-20261118-01](dr-20261118-01) | The drill yard names the regiment, not only its price | Army dossier: every **Muster regiments** row prints the roster's own catalogue line plus the strength its FPN + FPM make (`Heavy infantry · FPN 12 · FPM 10 · RNG 6 · DEF 6 · MVR 4 · 22 strength · 3 food`) under its price — on a study-locked type too; nothing a muster costs moves | accepted |
| [DR-20261117-15](dr-20261117-15) | The yard names the hull, not only her price | Fleet dossier: every **Shipyard** launch row prints the hull's own combat line and her holds (`FRP 2 · RNG 1 · ARM 1 · HULL 2 · MV 2 · 3.6 strength · 3 holds for the world market`) under her price — the words THE CROWN'S NAVY prints for a hull afloat, on a study-locked hull too; nothing a launch costs moves | accepted |
| [DR-20261117-14](dr-20261117-14) | The battle plate fits the screen it is given | Quick Battle: the frame gives the painted field back on a short screen (`BODY_MIN` 96, `BODY_SHARE` 0.30) so Skip and Continue stay on a landscape handset, the wing chips grow up to 1.5× on a short plate, and the Battle Simulator stacks into one scrolling column below 900 points with wrapping round doors | accepted |
| [DR-20261117-13](dr-20261117-13) | A capital opens behind a wall, and the fort line lifts it once | Every **Old World capital** (GP and Minor) opens at **Wood (1)**, advanced starts included; a **Great Power's** Mine Engineering / Modern Forts lifts its own capital to **Stone / Modern** once at the unlock; Minors never; a granted advanced-start tech does not spend it; a siege downgrade is not restored | accepted |
| [DR-20261117-12](dr-20261117-12) | The observatory's feed keeps the turns a watcher can read | Full-AI observer: the order feed's window is a **row budget** over whole turns (120 rows, a two-turn floor) instead of a fixed two turns, its caption names the span (`T12–T17`) and the rows held, and its own window grows with the screen (0.3 of the height, 128–320 points) | accepted |
| [DR-20261117-11](dr-20261117-11) | The observatory reads the province it taps | Full-AI observer: a tap on a charted province opens a **read-only province sheet** — holder, ground, town, roads, wall, ward, the owner's estates and the host standing there, every word the survey's, the lens's and the dossier's own — re-read each turn; the observatory's taps order nothing | accepted |
| [DR-20261117-10](dr-20261117-10) | The railroad is pressed where the court plans it | The province dossier: a **RAILROADS** block names every crown road tile that can still go rail — the estate it serves, its transport, one **Lay railroad** press — and sends the nearest idle Rail Builder onto that tile at the published price and wait; a rail pick's `Follow` door lands on the same row | accepted |
| [DR-20261117-09](dr-20261117-09) | The pick carries the door that can press it | Civilian sheet: a pick naming ground away from the crew gains one `Follow` press — the estates ledger for an estate, the province dossier for a road — that frames the ground and opens the surface that can press it, ordering nothing; a pick underfoot, a march and every order the sheet itself presses carry no door | accepted |
| [DR-20261117-08](dr-20261117-08) | The line breaks wing by wing | Quick Battle: the deployed line is dealt into `LEFT`/`CENTER`/`RIGHT` — horse on the flanks, foot and guns in the centre — a blow falls on one wing (the fullest for a volley, the thinnest for a charge), a wing that loses its last regiment breaks and the flank beside it is taken at ×1.2 (×1.35 from both sides), with a garrison holding no wings at all | accepted |
| [DR-20261117-07](dr-20261117-07) | The court's pick is drawn on the chart | Civilian build planner: with the survey reading open, the ground each pick names wears a **dashed gold ring** with a plotted point at its centre — one ring per ground, a dotted step from the crew where the pick is off its own tile — and no mark on uncharted ground, for a crew at work or for a crew this chart does not hold; the SURVEY KEY gains its footer line | accepted |
| [DR-20261117-06](dr-20261117-06) | The court's pick is named on the crew's own sheet | Civilian sheet: a crew of the crown that waits for orders carries the work the published pass would give it next, in the crown's gold — `The court would raise the lumber camp — L2 pays 2 timber / turn (+1).` — priced by the ledger that sells the work (the estates line, the transport a road lands, the wall's soak, the ward's rest), a march named where no work is legal, and nothing ordered by the line | accepted |
| [DR-20261117-05](dr-20261117-05) | Every raise prices what it buys, not only what it costs | The crown's walls, hospitals and transport orders: every row names the level it buys — the wall's soak and battery, the ward's rest, wear and ration, and the transport a road, harbour or railroad lands (`Transport 2 — an estate here gathers up to 2 a turn`) — with no line where there is no raise | accepted |
| [DR-20261117-04](dr-20261117-04) | Every court hires the crew its leader leans on | Civilian build planner: each archetype carries a **staff weight vector** — a type weighted 3 is one crew more than the region's own work asks (explorer, navigator → Explorer; fortifier, defender → Engineer; industrial trader → Builder; merchant → Merchant while a deed is open; tactician → Spy), taken **ahead of** the published queue once the first Builder and Engineer stand, never through a shut war footing and never at a price the published hire would not pay; the trace names the crew and `(the court's taste)` — measured: bench **2081.31 → 2124.60**, provinces 19 → 21 | accepted |
| [DR-20261117-03](dr-20261117-03) | The estates ledger prices the raise it offers | The estates ledger: every row names what its next level gathers (`L2 pays 2 timber / turn (+1)`, ration doubling included) or the cap that holds it flat (`adds nothing — the road's transport holds this estate`), names the survey or the road a raise still waits on, and prints no line for a finished estate or one a Builder is on | accepted |
| [DR-20261117-02](dr-20261117-02) | The colonies are read as a roll, and their bar is on the row | Diplomacy: the court carries **COLONIES ›** — every colony the crown may know with the court that bought it, its capital and provinces, the subsidy it takes and the courts the suzerain's boycott has shut to it, narrowed by chart and reading with one **Visit** to the colony's seat | accepted |
| [DR-20261117-01](dr-20261117-01) | The dispatch table is complete: no top-up at war, no new raid when overstretched | The fifth and sixth dispatch slots: `trade.market` closes on a **war footing** — a court at war bids only the rows its commitments already claim plus food, and keeps its sales — and `navy.missions` closes on the **overstretched** footing — no new commerce station, hulls stay on their own water, a posted station keeps its post; both print their reason on the turn trace | accepted |
| [DR-20261116-17](dr-20261116-17) | The deed path opens buyer-gated, and warmth is aimed at one seller | The Merchant's deed path (Container 5.1): the study door opens on a **priced deed** (`merchant_companies` is studied only by a court that has one to sign), the land-envoy nudge goes to the court's **cheapest deed partner alone** (the owner's warmth-targeting call on #840 — warming every charted Minor closed the conquest path, #724 round 3), the chain takes the court's one diplomacy order over a **Minor or Tribe** war while it is walking (never a Great Power front), and one Merchant is hired ahead of the second Builder; the trace names the seller, the row prints the deeds and the market reading counts first-right fills — measured: deeds from t37, 20 FRR fills, England wins on t179 | accepted |
| [DR-20261116-16](dr-20261116-16) | The crown's army is read regiment by regiment | The muster roll: a second door opens THE CROWN'S ARMY — every regiment, standard by standard, with its kind, class, catalogue stat line, health, chevrons and colours, ordered foot then horse then guns and narrowed by chart and kind, with a **Visit** to the standard | accepted |
| [DR-20261116-15](dr-20261116-15) | A court at war hires no new crew | The footing's fourth dispatch slot: `expansion.crews` closes on a war footing, so a rival court at war hires **no new Explorer or Merchant** — the two crews that serve the voyage and the Tribe chain its own footing has already shut (`at war: no new crew`) — while Builders, Engineers and Spies (the front's own staff) keep hiring and a crew already hired keeps its work; the economy trace names the closed hire and the diplomacy trace's `holds` carries the slot | accepted |
| [DR-20261116-14](dr-20261116-14) | The desired army is provisioned before it is raised | The #807 follow-up: the bench scores the **earned flow** (a saved war chest is income, not idling; baseline re-recorded 1904.52), the economy pass notes each court's **food slack** (harvest less every mouth), the muster's growth gate plans with the harvest (a land that cannot carry one more ration arms no further, and the trace names it), and a muster-due court with slack at or under zero leads its Builders to the ration estates (the provision premium) — Spain and Sweden never strike after t20 for the first time in the family's record, and the bench reads **2153.73 (+13 %)** | accepted |
| [DR-20261116-13](dr-20261116-13) | Two squadrons in one station fold into one | Naval: the fleet dossier's **Combine the squadron** drawer appends one squadron's hulls to another's in the same station — instance ids, types and names keep, the target keeps the station, two armies or an army and colonists are refused, the home fleet keeps her own door, and the combined squadron is as ready as the slower of the two | accepted |
| [DR-20261116-12](dr-20261116-12) | A hull leaves the squadron as a command of her own | Naval: the fleet dossier's **Split the squadron** drawer detaches one hull into a squadron of her own in the same station — her instance id, catalog type and name keep, the passengers stay aboard the squadron she left, the home squadron keeps the seat, and the new command takes no station and inherits the source's readiness | accepted |
| [DR-20261116-09](dr-20261116-09) | The court that cannot pay leads with what pays | Treasury recovery reweights the rank: the money goal joins the posture vector — a court on `earn` scales its income domains (`economy`, `expansion`) up and the studies and crews it can defer down (`research`, `civilian`), with the army, the fleet and the court untouched and two registry keys owning both per-mille readings | accepted |
| [DR-20261116-10](dr-20261116-10) | Feed the courts, un-latch the muster | The destitute-economy bundle (issue #807): a Great Power's grain and meat estates yield **2 per effective level** (never the Minor/Tribe book), a rival Engineer raises **no ward** while the court's larder slack is under the ward's ration, the seat guard claims **no regiment slot** while a line is due and a legal muster keeps `army.min_peasants` + its own hand in the fields; the #766 fallback dial was **turned and measured off** — the halved ration rows are a measured regression, so the published ration stands | accepted |
| [DR-20261116-11](dr-20261116-11) | A court at war opens no new Tribe chain | The footing's third dispatch slot: `expansion.tribe_chain` closes on a war footing, so a court at war opens no **new** envoy chain (`at war: no new chain`), the study that would open its next link is no door it owes, and the ledger prints the closed aim with that reason — while a chain already opened keeps its next step; `AiPhasePlanner.closed_slots` prints the slots a footing holds shut and the turn trace carries them as `holds` | accepted |
| [DR-20261116-08](dr-20261116-08) | The crown sets every ready row in one press | The PRODUCTION tab: one **Queue all ready (n)** press under the MANUFACTURED heading — one run on every ready row in the page's order, each capped by the same allowance the row's **+** reads, armed once with the count on its face, filed as one intent, one repaint and one receipt | accepted |
| [DR-20261116-07](dr-20261116-07) | The crown sheds a regiment, or the whole standard | Dismissal: the published land order ships — **Dismiss** on every own regiment row and **Dismiss all regiments** at the dossier's foot, each armed once and relabelled to **Confirm**, one peasant returned per regiment with no refund, an emptied field army's standard retired and the Home Army's kept, and one receipt naming what left | accepted |
| [DR-20261116-06](dr-20261116-06) | The crown raises every ready estate in one press | The estates ledger: a **Ready** reading and one **Raise all ready (n)** press under the chips — the first tap arms with the count, the second files every buildable estate the view prints in the sheet's own order, the walk stops at the first refusal the rules give, and one receipt names what was raised and what still waits | accepted |
| [DR-20261116-05](dr-20261116-05) | The crown reads the crossing before it strands a harvest | Naval reading: the MARKET tab's `CROSSING` line names the tonnage the overseas estates yield, the tonnage the home fleet's holds land and the tonnage left on the far shore, with the cap and the step that would land the rest on the page | accepted |
| [DR-20261116-04](dr-20261116-04) | The town's works open the second-stage rows | Production: a row may declare `min_town`, read as the crown's best town in any province — a presence test like the hand gate; **garments** (fabric ×2, two turns) open at a level-2 town, **rum** (refinedSugar ×2, two turns) at a level-4 one, both priced from their own recipe and named on the row itself | accepted |
| [DR-20261116-03](dr-20261116-03) | The crown raises what is ready in one press | The raise sheets: the towns, walls and hospitals each carry **Raise all ready (n)** under their chips — the first tap arms with the count, the second files every `READY` row the view prints in the sheet's own order, the walk stops at the first refusal the rules give, and one receipt names what was raised and what still waits | accepted |
| [DR-20261116-02](dr-20261116-02) | The crown's hospitals are read as one sheet | Hospitals: the realm ledger's **Hospitals ›** door opens THE CROWN'S HOSPITALS — every province that can carry a ward, the ward that heals there today, whether its staff ate, the next level's price, wait and study, the ration the whole staff eats and one **Raise** press that files the order | accepted |
| [DR-20261116-01](dr-20261116-01) | The crown's walls are read as one sheet | Fortification: the realm ledger's **Walls ›** door (or `V`) opens THE CROWN'S WALLS — every province that can carry a fort, the wall that meets an attack today, the next level's price, wait and study, the Engineer at work, and one **Raise** press that files the order | accepted |
| [DR-20261115-19](dr-20261115-19) | The pact binds, and the break opens the war | Diplomacy: a binding NAP/alliance war gate, the Break NAP order (−20/−3, −50/−10 with an alliance) with its one-turn war lock, duty joins clearing treaties, Join Empire's open offer and gated acceptance, and the rival courts that sign, lock, break, wait and declare | accepted |
| [DR-20261115-18](dr-20261115-18) | The spread reads the whole book, and prices cap at 10 × base | World market: Minor/Tribe auto-offer quantity joins `totalOffer_new`, and the price band gains a 10 × base ceiling beside the 30 % floor | accepted |
| [DR-20261115-17](dr-20261115-17) | The sea is read as one chart, not a dossier at a time | Naval reading: the chart's fifth reading — one slip per sea zone the crown's sail stands in, its hulls, strength and station, the hostile sail sharing the water and the battle the turn resolves there | accepted |
| [DR-20261115-16](dr-20261115-16) | The world is funded: a resource on 30% of the land, a purse that seeds the chain | World generation and the opening economy: the resource placement rate (30% of land, forest guarantee first, multi-region cap binding), the published starting purse 20,000 ducats and the turn-50 advanced start 40,000 — so a court has ground to extract, a Minor/Tribe book to buy from and cash for its income chain | accepted |
| [DR-20261115-15](dr-20261115-15) | The college's tree is a chart, not a list | Research ledger: the college's TREE tab is replaced by a full-screen **TECH TREE** sheet — all 113 advances as nodes laid out by prerequisite depth, prerequisite edges drawn, the selected advance's ancestor road lit, and its effect text printed with the goal door | accepted |
| [DR-20261115-14](dr-20261115-14) | The crown's navy is read hull by hull | Naval reading: the fleet dossier's **The crown's navy ›** door (or `N`) opens THE CROWN'S NAVY — every hull the crown floats, squadron by squadron, with her class, the catalog's own stat line, her holds and her station, narrowed by chart and hull kind, each row a **Visit** to her squadron | accepted |
| [DR-20261115-13](dr-20261115-13) | The crown's bids spend what its waiting orders leave | World market: the bid budget is `treasury − the turn's waiting build orders` (`MarketBudget`), the validator reads it, and the MARKET tab prints it | accepted |
| [DR-20261115-12](dr-20261115-12) | The crown's towns are read as one sheet | Town development: the realm ledger's **Towns ›** door (or `B`) opens THE CROWN'S TOWNS — every town, its level, what the next level costs and waits on, who is free to raise it, and one **Raise** press that files the Builder's order | accepted |
| [DR-20261115-11](dr-20261115-11) | The crown's commanders are read as a pool | Land command: the army dossier's **Commanders** door (or `G`) opens THE CROWN'S COMMAND — every general and his medals, what they buy in the field, the cap and the road of studies that raises it | accepted |
| [DR-20261115-10](dr-20261115-10) | The crown reads its own eyes | Espionage reading: the court's **EYES ›** door (or `I`) opens THE CROWN'S EYES — every spy and the duty its posting earns, every Great Power shadowed or unobserved, and whether the counter-espionage screen is up | accepted |
| [DR-20261115-09](dr-20261115-09) | The crown reads its own land | Presentation: a whole-empire **province ledger** — every province the crown holds in both charts, one row each, with its place, works, garrison and crown link, narrowed by chart and reading, each row a **Visit** | accepted |
| [DR-20261115-08](dr-20261115-08) | The college shows the whole tree, not only its two ends | Research ledger: a TREE tab lists every advance by branch, each row naming what still stands between the crown and it, and the chips print the road the goal walks | superseded by DR-20261115-15 |
| [DR-20261115-07](dr-20261115-07) | The crown's people are read by who waits for orders | Empire roster: an ORDERS chip row (`All orders / Idle / At work`) narrows the civilians to the crews that wait, each chip counting what the other filters leave | accepted |
| [DR-20261115-06](dr-20261115-06) | The archive is read one class at a time | History screen: the Gazette's archive gains a class filter with a tally per class, and the walk steps only through the pages that hold the class | accepted |
| [DR-20261115-05](dr-20261115-05) | The whole race is printed, not only the crown's line | Victory reading: the Gazette's **The age** tab prints every Great Power's Old World holdings against its own bar, the leader and the crown's row, the calendar and the bar rule | accepted |
| [DR-20261115-04](dr-20261115-04) | The press reaches the war aim | AI victory pressure: a court at the bar carries `victory.pressure_war` into its war desire against a court holding the Old World land the bar counts | accepted |
| [DR-20261115-03](dr-20261115-03) | The boycott bars the deal, not only the price | Trade diplomacy: the world-market matcher bars a boycotted court from trading with the issuer's colony Tribes, both orders carrying | accepted |
| [DR-20261115-02](dr-20261115-02) | The rival plan reads the bench | AI economy: the production plan and the filler court read `ProductionWorkshop.room`, so no rival asks for a run the phase refuses | accepted |
| [DR-20261115-01](dr-20261115-01) | A refusal is information: the peace wait doubles | AI diplomacy: each refused white peace doubles the pair's peace-offer wait up to `peace_refusal_cap`, and the refusal book rides the save | accepted |
| [DR-20261114-14](dr-20261114-14) | One arbiter for the aims a court cannot reach | The deferred-aim escalation: one stall tracker, one reserve re-route, honest blocked rows, and the standing study priced on its own budget | accepted |
| [DR-20261114-13](dr-20261114-13) | A crown suing for peace opens no war it cannot win | Phase plan: the footing publishes its dispatch (`opens(phase, slot)`); the declare-war slot closes on the overstretched footing against a crown the court does not outmatch | accepted |
| [DR-20261114-12](dr-20261114-12) | The workshop holds three pieces | Production: a slow row's bench holds three units — a fourth run waits for a landing, and the ledger names the full bench | accepted |
| [DR-20261114-11](dr-20261114-11) | A hull chest the court cannot fill waits behind the muster | AI money goal: the yard's price is a chest only once the court can fill it; until then the army it can raise comes first | accepted |
| [DR-20261114-10](dr-20261114-10) | A luxury is slow work | Production: cigars and fur hats take two turns — a cigar ages and a fur hat cures — while refined sugar stays quick | accepted |
| [DR-20261114-09](dr-20261114-09) | A court keeps the timber and cloth its hull is laid with | Rival economy: the hull's material row is reserved and bid for like the next regiment's, so a saved chest is not refused at the slip | accepted |
| [DR-20261114-08](dr-20261114-08) | A court at war keeps the holds its imports pass through | AI naval policy: the squadron carrying a court's only cargo holds sails home and gives up its station, so a rival at war can still import | accepted |
| [DR-20261114-07](dr-20261114-07) | A luxury is a trained hand's work | Production: cigars need an apprentice, fur hats a journeyman; the row names the hand it waits for | accepted |
| [DR-20261114-06](dr-20261114-06) | A court saves for the hull it means to lay | AI money goal: the yard's price is a chest like the next muster's, so a rival that lost — or never had — a fleet can rebuild it | accepted |
| [DR-20261114-05](dr-20261114-05) | A court studies the door its own chain needs | AI research: the study that opens the next link of a Tribe envoy chain is taken first | accepted |
| [DR-20261114-04](dr-20261114-04) | A court that can see the bar presses for it | AI phase plan: victory-aware military pressure — a court within two-thirds of the bar storms at a thinner margin and ranks its war aims higher | accepted |
| [DR-20261114-03](dr-20261114-03) | The expedition comes home, and a small squadron lands what it can carry | AI naval policy: a colonisation squadron returns once its colonist is ashore, and an overseas invasion carries the force its hulls can hold | accepted |
| [DR-20261114-02](dr-20261114-02) | A colony is bought, not stormed | AI diplomacy: a charted Tribe is drawn into the empire by the envoy chain, and is not a war target while that chain stands | accepted |
| [DR-20261114-01](dr-20261114-01) | A colonial war leaves a memory too | AI diplomacy: weariness and the truce read a Minor Nation or Tribe pair | accepted |
| [DR-20261113-26](dr-20261113-26) | The expedition is a ledger claim | AI objective ledger: the voyage is one parent with funded children, and a parent is only as ready as they are | accepted |
| [DR-20261113-25](dr-20261113-25) | A war leaves a memory | AI diplomacy: weariness ends an unprofitable war, and an unfought one leaves a 30-turn truce | accepted (crown-only scope superseded by DR-20261114-01) |
| [DR-20261113-24](dr-20261113-24) | A court at war still studies | AI research: one standing study survives the war chest | accepted |
| [DR-20261113-23](dr-20261113-23) | The home squadron puts to sea for the trade war | Rival naval policy: the seat's squadron sorties to work an enemy coast, and keeps the harbour while a hostile is beside it | accepted |
| [DR-20261113-22](dr-20261113-22) | Money first at war, growth at peace | AI priority: the war chest is held at war; a court at peace keeps earning its own | accepted |
| [DR-20261113-21](dr-20261113-21) | A delivered order is news | Gazette: the crown's own Build/work deliveries print the turn they land | accepted |
| [DR-20261113-20](dr-20261113-20) | A rival's weight waits for the watch to close | Intel: a sighted rival's strength is earned by watching her across a turn | accepted |
| [DR-20261113-19](dr-20261113-19) | Money first: the court earns before it spends | AI priority: income outranks every want but the victory | accepted |
| [DR-20261113-18](dr-20261113-18) | Each crown's leader marks a different trade | Leaders: one historical primary bonus per Great Power | accepted |
| [DR-20261113-17](dr-20261113-17) | The sea's battles are read on the water | Presentation: a resolved sea fight told on a plate, hull types and all | accepted |
| [DR-20261113-16](dr-20261113-16) | The crown reads its own muster | Presentation: one ledger for every army and squadron the crown holds | accepted |
| [DR-20261113-15](dr-20261113-15) | The court reads its war footing before it picks a fight | AI phase plan: the war footing and the two dispatches it opens | accepted |
| [DR-20261113-14](dr-20261113-14) | The sale waits for the crew | Economy planner: the market reserves what the crews' works will spend | accepted |
| [DR-20261113-13](dr-20261113-13) | Spices are riches, never traded | World market: spices follow Imperialism II riches rules | accepted |
| [DR-20261113-12](dr-20261113-12) | English is the only supported language | Localization: English-only product scope | accepted |
| [DR-20261113-11](dr-20261113-11) | The Dutch court ships | Dialogue: the third tongue, and what a dropped file buys without code | superseded by DR-20261113-12 |
| [DR-20261113-10](dr-20261113-10) | The prompt answers in the reader's tongue | Dialogue: the consent prompts' words, keyed like the court's lines | superseded by DR-20261113-12 (keys remain) |
| [DR-20261113-09](dr-20261113-09) | The reader picks the tongue, and Spanish ships | Dialogue: the picker, its record and the second tongue | superseded by DR-20261113-12 |
| [DR-20261113-08](dr-20261113-08) | A court keeps the cloth for the regiment it is raising | Growth stage: the military fabric reservation and the bid that feeds it | accepted |
| [DR-20261113-07](dr-20261113-07) | A sea zone is named for the water it lies on | Naming: the chart's waters answer to their geography | accepted |
| [DR-20261113-06](dr-20261113-06) | The court speaks French | Dialogue: the French words behind every authored line, keyed and guarded | superseded by DR-20261113-12 |
| [DR-20261113-05](dr-20261113-05) | The crown names its colours | Naming: a player-given title for one of his regiments | accepted |
| [DR-20261113-04](dr-20261113-04) | A citation is half a chevron, a laurel a whole one | Land combat: what the colours' stand buys in the line | accepted |
| [DR-20261113-03](dr-20261113-03) | A court treats only with land it has charted | Rival fog: the diplomacy planner's commodity need and envoy-chain nudge read its own chart | accepted |
| [DR-20261113-02](dr-20261113-02) | One piece at a time | Production: per-unit staggered completion inside one batch | accepted |
| [DR-20261113-01](dr-20261113-01) | The court's words are a script, and every line has a key | Dialogue authorship: a Yarn runtime and a locale key per line | accepted |
| [DR-20261112-11](dr-20261112-11) | A run that takes two turns | Production: multi-turn recipes, the workshop between phases | accepted |
| [DR-20261112-10](dr-20261112-10) | The crown names the colours that bled | Naming: citations, the decoration ladder and a regiment's despatch | accepted |
| [DR-20261112-09](dr-20261112-09) | A docket is read, not published | Rival fog: each court reads another's garrisons and hulls through its own chart | accepted |
| [DR-20261112-08](dr-20261112-08) | A rival's surgeons march too | Land tempo: rival courts pitch field hospital trains from their own ledger | accepted |
| [DR-20261112-07](dr-20261112-07) | The train marches with the standard | Land tempo: an army's own field hospital train, its rest and its rations | accepted |
| [DR-20261112-06](dr-20261112-06) | Every court inherits the Passage chart | Advanced start: the New World chart is per court and holds the S–S lanes from the Passage | accepted |
| [DR-20261112-05](dr-20261112-05) | The age's race is read while it can still be lost | Victory: Old World holdings against each crown's bar, in the court panel and the turn's despatch | accepted |
| [DR-20261112-04](dr-20261112-04) | A hospital keeps a staff, and the staff eats | Land tempo: hospital rations and the unstaffed ward | accepted |
| [DR-20261112-03](dr-20261112-03) | Every commander bears a name | Naming: the crown's generals, their medals and the despatch that credits them | accepted |
| [DR-20261112-02](dr-20261112-02) | The colours bear the fields the crown won | Naming: battle honours on a regiment's record | accepted |
| [DR-20261112-01](dr-20261112-01) | A deed raises the Minor's town | Minor/Tribe town development: a purchased tile lifts the province town | accepted |
| [DR-20261111-28](dr-20261111-28) | The age is won on the crown's own bar | Difficulty: the level's percentage reaches the victory bar | accepted |
| [DR-20261111-27](dr-20261111-27) | Every hidden agenda pulls on a decision | Hidden agendas: the traits the planners read | accepted |
| [DR-20261111-26](dr-20261111-26) | Prospect uncovers a hidden mineral | Prospecting: uncover hidden minerals on prospectable terrain | accepted |
| [DR-20261111-25](dr-20261111-25) | A rival's navy fights at the campaign's difficulty | Difficulty: the level's strength table reaches the sea | accepted |
| [DR-20261111-23](dr-20261111-23) | The load row and the charge name the difficulty | Difficulty: reading the fixed layer before a load and on the crown's charge | accepted |
| [DR-20261111-22](dr-20261111-22) | A thin capital province's grain farms are levelled, not regenerated | Setup: guaranteed grain farms stay on legal ground | accepted |
| [DR-20261111-21](dr-20261111-21) | The college goal stays with the campaign | Research: ledger goal persistence and its legacy default | accepted |
| [DR-20261111-20](dr-20261111-20) | A rival's blockade pays the rival | Raids: rival-on-rival interception and the ledger a prize lands in | accepted |
| [DR-20261111-19](dr-20261111-19) | A rival lets a veiled word slip | Dialogue: the `agenda` beats, their cadence and their evidence gate | accepted |
| [DR-20261111-18](dr-20261111-18) | Every regiment bears a name and a record | Naming: regiment titles, service records and their surfaces | accepted |
| [DR-20261111-17](dr-20261111-17) | The raid sinks a merchant hull | Raids: civilian hull losses and AI trade predation | accepted |
| [DR-20261111-16](dr-20261111-16) | A rival raises its own hospitals | Rival engineer policy: province hospitals on both sides of the court | accepted |
| [DR-20261111-15](dr-20261111-15) | The line and the reserve | Land combat: the deployment slice, reserve immunity and the plate line | accepted |
| [DR-20261111-14](dr-20261111-14) | A rival opens the New World's courts | Diplomacy: rival GP–Tribe first contact and the court it unlocks | accepted |
| [DR-20261111-13](dr-20261111-13) | The home fleet takes her own back | Home fleet: the join order, one squadron per seat, and the reports | accepted |
| [DR-20261111-12](dr-20261111-12) | Hospitals set the recovery and attrition tempo | Province hospital: rest share and battle wear | accepted |
| [DR-20261111-11](dr-20261111-11) | A colony's goods clear to its suzerain first | World market: the favoured trading partner (R7.1) | accepted |
| [DR-20261111-10](dr-20261111-10) | A rival Builder builds where the crown can gather | Rival civilian policy: estate valuation and the town cap | accepted |
| [DR-20261111-09](dr-20261111-09) | The slot says how the age will end | Campaign length: the load row names it | accepted |
| [DR-20261111-08](dr-20261111-08) | The court minds the crown's studies, its seat and its flag | Dialogue: `event` beats for the crown's own turn | accepted |
| [DR-20261111-07](dr-20261111-07) | Every hull bears a name | Naming: ship names, pools and persistence | accepted |
| [DR-20261111-04](dr-20261111-04) | A rival raises its own men | AI: rival land regiment mustering | accepted |
| [DR-20261111-06](dr-20261111-06) | A rival trains and keeps its kine | AI: rival worker training throttle | accepted |
| [DR-20261111-05](dr-20261111-05) | A rival's expedition musters at its own harbour | Rival fog: crossing and the New World claim | accepted |
| [DR-20261111-03](dr-20261111-03) | The court reads the standing | Diplomacy panel: the relative power line on every Great Power row | accepted |
| [DR-20261111-02](dr-20261111-02) | The crown chooses how the age ends | Campaign length: Historical calendar versus an open age | accepted |
| [DR-20261111-01](dr-20261111-01) | The court answers the field | Dialogue: `event` beats on battle results | accepted |
| [DR-20261110-35](dr-20261110-35) | The crown's charge opens the age | Dialogue: the `game_start_intro` gate before the first turn | accepted |
| [DR-20261110-34](dr-20261110-34) | Three scripts and a deterministic enemy | Quick Battle: plan action tables and the opposing script | accepted |
| [DR-20261110-33](dr-20261110-33) | The crown's plan is the only hand | Quick Battle: stance ownership, scope and persistence | accepted |
| [DR-20261110-32](dr-20261110-32) | A Minor town's manufactures go to market | Minor/Tribe town manufacturing offers | accepted |
| [DR-20261110-31](dr-20261110-31) | A rival's merchant walks to the deed and signs it | Rival civilian policy: Merchant land purchase | accepted |
| [DR-20261110-30](dr-20261110-30) | A peaceful navy comes home to its harbour | Rival naval policy: returning to port at peace | accepted |
| [DR-20261110-29](dr-20261110-29) | The auction opens: orders, first refusal and profit shares | World-market matching engine | accepted |
| [DR-20261110-28](dr-20261110-28) | Watching is not seeing: what a watched court's page may print | Gazette knowledge tiers: public, charted and shadowed news | accepted |
| [DR-20261110-27](dr-20261110-27) | Three gates, broken ground and a sally before the wall | Siege depth: gates and breach, sortie, lane terrain, town-tile forts | accepted |
| [DR-20261110-26](dr-20261110-26) | A rival routes its cargo home | Cargo transport: merchant routes home and one hull launched | accepted |
| [DR-20261110-25](dr-20261110-25) | The spy writes what only the spy can see | Court dossier depth: spy evidence, build notes, full sheet | accepted |
| [DR-20261110-24](dr-20261110-24) | The line's stats decide the field | Quick Battle tactical-stat aggregation (FPN/FPM) | accepted |
| [DR-20261110-23](dr-20261110-23) | The navy sails only charted water | Rival naval policy: sight, sorties and blockade stations | accepted |
| [DR-20261110-22](dr-20261110-22) | Guns answer guns on the auto-resolve path | Auto-resolved sieges: emplaced gun loss and the fort downgrade | accepted |
| [DR-20261110-21](dr-20261110-21) | A rival sees only what it charts | Rival fog: every court explores its own chart | accepted |
| [DR-20261110-20](dr-20261110-20) | A deed is a stake a crown defends | Intervention: purchased land as investment protection | accepted |
| [DR-20261110-19](dr-20261110-19) | Regiments take wounds and win chevrons | Land combat depth: per-regiment health and experience | accepted |
| [DR-20261110-18](dr-20261110-18) | A colonial town manufactures from the tons that land | Overseas town manufacturing and the AI's town valuation | accepted |
| [DR-20261110-17](dr-20261110-17) | Re-equipping in place: the researched tech is the whole price | Late military tech effects: in-place upgrades and the attack treasury | accepted |
| [DR-20261110-16](dr-20261110-16) | A court that cares protests, and the declarer's own pen | Intervention: the AI's third answer | accepted |
| [DR-20261110-14](dr-20261110-14) | The Gazette: imperial news at the turn's open | Turn-start Gazette, watchlist, and news archive | accepted |
| [DR-20261110-15](dr-20261110-15) | The rival works the whole court menu | AI diplomacy: every court order is a candidate | accepted |
| [DR-20261110-13](dr-20261110-13) | The raid takes cargo, never a hull | Trade and transport raids, both directions | accepted |
| [DR-20261110-12](dr-20261110-12) | The difficulty layer: rival stores and the rival's edge in the field | Ruleset difficulty layer | accepted |
| [DR-20261110-11](dr-20261110-11) | Siege lanes in Quick Battle: the wall, the sortie and the gun | Siege wall lanes and gun loss | accepted |
| [DR-20261110-10](dr-20261110-10) | Trade words on the world price: pacts, boycotts, subsidy steps | Trade diplomacy against the shop-counter market | accepted |
| [DR-20261110-09](dr-20261110-09) | Deeds yet to run and spices in the crown's hand | Purchased-land deeds and crown-held spices | deed arm superseded by DR-20261110-29; spices by DR-20261113-13 |
| [DR-20261110-08](dr-20261110-08) | The courts sell direct: Minor and Tribe market offers | Minor/Tribe market offers | accepted |
| [DR-20261110-07](dr-20261110-07) | The spy's despatch: what a shadowed court reveals | Spy court reports | accepted |
| [DR-20261110-06](dr-20261110-06) | The chart opens mid-age: advanced starts in this product | Advanced start presets | accepted |
| [DR-20261110-04](dr-20261110-04) | The court speaks: voiced outcomes and envoy moods | Court dialogue and moods | accepted |
| [DR-20261110-03](dr-20261110-03) | The spy's quiet trade: presence and stolen research | Spy presence reveal and research share | accepted |
| [DR-20261110-02](dr-20261110-02) | Rivals take the war across the water | AI amphibious campaigns | accepted |
| [DR-20261110-05](dr-20261110-05) | The dossier reads acts, not intentions | Court dossier evidence weights | accepted |
| [DR-20261110-01](dr-20261110-01) | The capital chart: the player seats the court | Capital-choice phase | accepted |
| [DR-20261109-23](dr-20261109-23) | The court chronicle: outcomes, not numbers | Diplomatic history in the court panel | accepted |
| [DR-20261109-22](dr-20261109-22) | Rival colonisation, town roads, parity and market trade | Deferred AI behaviours | accepted |
| [DR-20261109-21](dr-20261109-21) | The full-AI observer: drive loop, campaign bound and metrics | Full-AI observer | accepted |
| [DR-20261109-20](dr-20261109-20) | Rivals fill their research slots | AI research selection and funding | accepted |
| [DR-20261109-19](dr-20261109-19) | Rival planner scores and ties | AI economy and civilian planner arithmetic | accepted |
| [DR-20261109-18](dr-20261109-18) | Town development and production depth | Town development, transport caps, town manufacturing | accepted |
| [DR-20261109-17](dr-20261109-17) | Colonists sail, colonies ship: overseas civilians and cargo | New World colonisation | accepted |
| [DR-20261109-16](dr-20261109-16) | Stations, interception, retreat and cargo raids | Naval missions | accepted |
| [DR-20261109-15](dr-20261109-15) | Minor and Tribe home defence | Reactive land defence for Minor Nations and Tribes | accepted |
| [DR-20261109-14](dr-20261109-14) | Rival economies and civilian work | AI economy and civilian planners | accepted |
| [DR-20261109-13](dr-20261109-13) | A beachhead is one squadron's landing site | Amphibious invasion | accepted |
| [DR-20261109-12](dr-20261109-12) | The home squadron follows the court | Squadrons in a port that changes hands | accepted |
| [DR-20261109-11](dr-20261109-11) | A captured port: the squadron sorts out, never taken in harbour | Squadrons in a port that changes hands | accepted |
| [DR-20261109-08](dr-20261109-08) | Naval transport: armies sail with the squadron | Naval transport of land armies | accepted |
| [DR-20261109-07](dr-20261109-07) | Rival peace offers to the human court | AI peace proposals | accepted |
| [DR-20261109-06](dr-20261109-06) | AI court proposals: overtures and alliances the human answers | AI court proposals | accepted |
| [DR-20261109-05](dr-20261109-05) | Great Power defeat: terminal fall ends that crown | Great Power defeat | accepted |
| [DR-20261109-04](dr-20261109-04) | Voyages into the New World: landfall, exploration, and what never crosses | New World visibility | accepted |
| [DR-20261109-03](dr-20261109-03) | Merchant cargo: the home fleet pays the freight | Merchant cargo and world-market imports | accepted |
| [DR-20261109-02](dr-20261109-02) | A captured capital: the court moves, or the crown falls | Capital loss and reassignment | accepted |
| [DR-20261109-01](dr-20261109-01) | Shedding armies and squadrons: muster, dismissal, breaker's yard | Muster and dismissal | accepted |
| [DR-20261108-06](dr-20261108-06) | Intervention sampling and the human consent gate | Intervention | accepted |
| [DR-20261108-05](dr-20261108-05) | Pace, calendar cap and the campaign-complete plate | Campaign end conditions | accepted |
| [DR-20261108-04](dr-20261108-04) | Forts on the province and the auto-resolve siege | Sieges | accepted |
| [DR-20261108-03](dr-20261108-03) | Decided campaigns and refused loads | Campaign persistence | accepted |
| [DR-20261108-02](dr-20261108-02) | Campaign persistence: snapshot contract | Campaign persistence | accepted |
| [DR-20261108-01](dr-20261108-01) | AI diplomacy planner selection and human-court hand-off | AI diplomacy planner | accepted |

When adding a record: create `dr-YYYYMMDD-NN.md`, prepend a row here, prepend a [Design Changelog](design-changelog) entry, and update the clarified Game rules / AI pages.
