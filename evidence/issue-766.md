# Evidence — issue #766

- Issue: https://github.com/waigore/empires-of-the-sea/issues/766
- PRs: none yet (the lever is the owner's published-economy decision)
- Platform(s) exercised: headless desktop (macOS arm64, Godot 4.7.2)

## Expected

From the issue: the world's Minor/Tribe food supply must feed the courts'
rations, so that on seed 1500 / Standard / 200 turns

- court stores no longer collapse to strike levels (no whole-workforce strike
  after t20) and purses unpin from ~100;
- `reinforce` rows in turns 41–160 are non-zero for at least three courts;
- the Minor/Tribe book's food supply meets measured court demand (Deal Book
  trace);
- no rules outside the food/larder surface change; muster legality identical.

## Method

Two measured runs and one throwaway probe, all on this tree with `origin/main`
at `f2c31ffa`:

```text
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --runs=1 --ai=full --out=<dir>
```

- **base** — unmodified tree.
- **larder** — option 3 prototyped: the opening grain larder sized on every
  starting mouth (`initialGrainTurns` × 21 = 420, was 120).
- **larder + navy 1** — the same, plus `ShipEconomy.FOOD_UPKEEP_PER_SHIP`
  2 → 1 (option 2's naval row).

A throwaway `tools/probe766.gd` (not committed) replayed the same campaign and
dumped, per crown per turn: treasury, stock, worker tiers, regiments, hulls,
extraction, market imports and `AiArmyReinforce.fed_slack`. Its 40-turn reading
is the demand/supply arithmetic below.

## The world arithmetic (probe, turns 20 / 40)

Own food output is `grain + meat` from the crown's connected estates; mouths are
army food upkeep + hulls × 2 + worker rations.

| Crown | own food (t20) | mouths (t20) | balance | own food (t40) | mouths (t40) | balance |
|---|---|---|---|---|---|---|
| Spain | 16 | 25 | −9 | 16 | 25 | −9 |
| England | 16 | 14 | +2 | 26 | 11 | **+15** |
| France | 11 | 24 | −13 | 11 | 24 | −13 |
| Portugal | 18 | 20 | −2 | 5 | 15 | −10 |
| United Provinces | 5 | 19 | −14 | 0 | 10 | −10 |
| Sweden | 16 | 21 | −5 | 16 | 21 | −5 |
| **world** | **82** | **123** | **−41** | **74** | **106** | **−32** |

Against that world gap the Minor/Tribe book carries **26** food units a turn
(`market.minor_offers` in the observer stream), and grain is a true scarcity
signal, not a capped one: the base run's grain price runs 40 → 137 → 20 → 97 →
118 against a base of 50 and a 10× ceiling of 500, so the ceiling never binds.

## Proof

### Runs

| run | result | `reinforce` t41–160 (six courts) | purses t100 → t160 | grain price t22 / t160 |
|---|---|---|---|---|
| base | France, military victory, t199 | 0 | England 1470 → 1275; Spain 182 → 152; France 104 → 158; Sweden 2714 → 4646; Portugal 24 → 24; UP 96 → 96 | 137 / 97 |
| larder | no winner in 200 turns | 0 | Spain 337 → 381; England 274 → 318; France 199 → 189; Portugal 3645 → 554; Sweden 316 → 171 | 31 / 188 |
| larder + navy 1 | no winner in 200 turns | 0 | France 397 → 296; Spain 368 → 271; England 311 → 242; Portugal 3644 → 501; Sweden 256 → 238 | 31 / 191 |

Stores stay at the subsistence level in all three (stock 2–49 units a crown at
t100/t160), so the strike never ends: the larder only defers the same collapse.

### The number that decides it

A court's **net purse movement** between t100 and t160 is the revenue reading:

- larder run: Spain +0.7, England +0.7, France −0.2, Sweden −2.4, Portugal
  −51.5 ducats a turn.
- The cheapest muster line costs **2,400** (Peasant Levies' 2,000 + the 400
  floor). At ~+1 ducat a turn a court needs **2,400 turns** to hold it.

So the famine is not what holds the muster shut: even with the larder full and
the naval ration halved, no court's income reaches a chest. Any lever that only
moves food supply changes the *strike* reading, not the *muster* reading — and
both supply levers tested (option 1 by the earlier pass, option 3 here) lose the
campaign resolution the base tree has (France t199).

## What the decision must buy

To land `reinforce` rows inside t41–160 a lever has to give a peaceful court
close to **+12 ducats a turn net** (2,400 over the ~200 campaign turns), or
lower the reservable muster price, or both. Food rows cannot supply that: the
world gap is 32–41 units a turn and cheaper food only turns a purchase into a
smaller purchase.

Options priced on this reading (for the owner's pick):

1. **Revenue per holding** (the issue's option 4, "a court-side production
   income"): +1 ducat per owned Old World province a turn is +10–27 a turn —
   the only candidate measured here that clears the +12 bar with room, and it
   does not touch price discovery.
2. **Muster price / reserve**: keeping the published regiment price but
   reserving a reachable share of it (the reserve, not the price) would let the
   chest fill from ~+1 a turn; it moves no published cost table at all.
3. **Food supply** (options 1–3): measured twice, both rejected — the strike
   clears, the muster does not, and the resolution is lost.

## Notes

- The probe is a throwaway; its 40-turn JSONL is not committed. Re-running it
  needs only the `--ai=full` boot the observer already performs.
- No code change shipped from this pass: every candidate lever needs a
  published-table decision first. #766 stays `todo` for that pick.
