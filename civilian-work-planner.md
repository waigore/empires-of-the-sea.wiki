# Civilian Work Planner

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Picks **which work order** each idle civilian performs (explore, prospect, build improvement, road/port/fort, rail, spy missions, merchant tasks) from the legal candidate set.

## Architecture / implementation

**Per-unit paths:** each civilian type has its own scorer over `suggestWorkOrders` candidates.

**Heuristics (seed):**

- **Builders** — feedstock and growth-stage targets; avoid thrash via move reservation; relocate toward fabric feedstock when militarizing.
- **Engineers / rail** — connectivity-aware roads/rails/ports; score by network value.
- **Explorers** — unexplored / prospect gaps.
- **Spies** — presence, counter-spy, court-report value under current spy rules.

Connectivity-aware development biases targets that unlock capital connectivity ([capital and connectivity](capital-and-connectivity)). Tunable scoring parameters exist for GA/profiles.

Orchestrator may force civilian work on when extraction feedstock emergencies are active (economy H8 wiring).

### Playable slice

`AiCivilianPlanner` issues one `CivilianWork`-validated order per idle rival
civilian: Builders improve the resource furthest below
`civilian.need_target` or finish a town whose manufactures pay more (priced at
base prices on raw the crown actually gathers — overseas, only the tons the
holds landed; `civilian.town_upgrade_weight`, [DR-20261110-18](dr-20261110-18)),
Engineers first link each province town to the capital
network and then build resource roads, a province port, (at war) a capital
fort, or a province hospital — the seat first, then the best-developed towns,
and at war that triage build outranks the town sweep (`civilian.hospital_weight`,
[DR-20261111-16](dr-20261111-16)). **A ward is priced against the larder that
must carry it** ([DR-20261116-10](dr-20261116-10)): the court's harvest, less every mouth
the consumption phase already feeds, must still cover one ward's ration (2 food
a turn per level) before the Engineer raises another ward — a court whose slack
is under that raises none, because the wards it already keeps would strike its
own workforce into famine ([combat](combat) § Regiment condition). **The same
slack provisions the army the court desires**
([DR-20261116-14](dr-20261116-14)): a muster-due court whose slack is at or
under zero leads its Builders to the ration estates, so the food income for the
larger army is grown before that army is raised. Explorers prospect and walk toward minerals,
and Rail Builders upgrade roads. A Builder's candidates come from the estates
ledger (`ImprovementLedger`) the player reads, so a level the town, road or
technology cap will not pay earns no shortage premium, and a town that is
capping its own province's estates is worth the estate levels it unlocks —
raised before the estates it holds back ([DR-20261111-10](dr-20261111-10)).
Rivals also send an idle Explorer or Builder by squadron to the other
region ([DR-20261109-22](dr-20261109-22)). Each rival musters one Explorer,
Builder and Engineer at its capital, and its **staff is the work it can see**
([DR-20261115-01](dr-20261115-01)): each region it holds computes per-type
targets from its own queue — prospecting digs and uncharted own provinces for
Explorers, estates whose next level gathers for Builders, the province network
for Engineers — and hires in the published order until the work is covered,
with one Explorer kept free while a voyage is pending. There is no
`civilian.max_civilians` cap; the hire price is the bound. A court with Merchant
Companies and a buyable Minor or Tribe deed also trains one Merchant
(`civilian.merchant_weight`), which walks to the deed it may sign and buys it
with an embassy, no war and a prospected mineral
([DR-20261110-31](dr-20261110-31)). See [DR-20261109-14](dr-20261109-14);
scoring and ties: [DR-20261109-19](dr-20261109-19).

**Plan, then spend.** The pass is split: `MapPlayCivilianAi.plan_all` decides
what every region's crews will do, priced on a ledger the economy turn hands in,
and `apply` carries those plans out through the same `CivilianWork` rules the
human's orders use. The economy turn plans the regions *before* it stages a
sale, so the materials the works will spend are kept back from the market
([economy planner](economy-planner) § Reservations,
[DR-20261113-14](dr-20261113-14)).

## Related

- [Civilian build planner](civilian-build-planner)
- [Civilian units (game)](civilian-units)
- [Growth stage planner](growth-stage-planner)
- [Fog and exploration (game)](fog-and-exploration)
