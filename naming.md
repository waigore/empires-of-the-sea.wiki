# Naming and Historical Flavor

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Goals and Source of Truth

- Provide a **default, historically inspired ruleset** so that Great Powers, their capitals, and key provinces use recognisable real-world names.
- Align Great Power identities with the **leader definitions in the GDD**; the GDD determines **which Great Powers** appear in the default ruleset and their leader/country pairing.

---

## Naming Model

Per active ruleset, naming config defines:

- **Great Powers (GP):** Registry keyed by semantic id (e.g. `england`, `france`, `spain`). Game setup uses `selectedGreatPowerIds` to determine which powers appear; players (ordinal gp1, gp2…) are mapped to selected powers for naming. Each GP may have multiple **leader variants**; when multiple exist, setup config must specify which is chosen (`leaderVariantByGpId`). Province naming and leader display use the selected variant. Each entry has:
  - `id`: semantic id (e.g. `england`) mapped to:
    - `countryName` (e.g. `England`), `adjective` (e.g. `English`).
    - `capitalCityName` (e.g. `London`).
    - `leaderVariants`: list of `{ id, name, leaderKey, provinceNamePool? }`; first is default. Province pool comes from the chosen variant (or GP default when variant has none).
    - **Default map colour id:** semantic id is also the **colour identity** for that Great Power. GDD 09 defines a default RGB ownership colour per semantic id (e.g. `england` = red, `france` = dark blue). Tools such as dev tools present colour choices in terms of semantic ids; the runtime `Game` model and map view builders may re-key these colours to per-game `Player.id` values (e.g. `gp1`, `gp2`) during setup, but the source of truth for which colour “belongs” to which country remains the semantic id.
- **Minor Nations:** `displayName` (e.g. Italy, Germany) and **province name pool** (default: **5** names per minor). The default ruleset has **6** entries per **GDD 09b (Minor Nations)**.
- **Tribes:** `displayName` for New World peoples and **province name pool** (default: **5** names per tribe; historically inspired **Amerindian / indigenous** place or region names). The default ruleset has **10** entries per **GDD 09c (New World Tribes)**.
- **Sea zones:** Region-specific display-name presets for sea zones. `oldWorld` uses well-known European and nearby Atlantic/Mediterranean sea names; `newWorld` uses well-known North/South American sea names. Every preset also carries an **anchor** on the period chart (§ Sea-zone display names), so a generated zone wears the water it lies nearest. Sea-zone names are display-only and do not alter topology semantics.

All names are **ruleset-driven**; game logic only consumes resolved naming data.

**current product source note:** Until ruleset JSON load/merge is implemented (tracked in #57), game setup resolves naming from the program-level `defaultNamingConfig` in `game data package`. This is the temporary current product source of truth for runtime naming data; see ruleset-config _(CT program spec; out of wiki scope)_.

The **default** minor nation and tribe identities and province name pools are defined in **GDD 09b (Minor Nations)** and **GDD 09c (New World Tribes)**. The default ruleset exposes 6 minors (ids `minor1`–`minor6`) and 10 tribes (ids `tribe1`–`tribe10`) in GDD order.

---

## Application During Game Setup

**Province naming is mandatory** for all factions (Great Powers, Minor Nations, Tribes). After the Naming phase of game setup completes, every province stored in the starting `WorldState` has a non-null, non-empty `Province.displayName`. During earlier pipeline steps or in tooling, `Province.displayName` MAY be absent or null, but game logic MUST treat a missing name at the end of setup as a bug.

Order: during game setup/map creation, after province assignment and after capital auto-choice, assign province names, faction display names, and sea-zone display names. All province ids used during naming (e.g. capital province id, owned-province lists) use the **prefixed** `regionId|localId` form per [world-model-identity](world-model-identity); naming logic must never look up provinces by bare local id.

- **Capital province:** Gets the faction’s capital name (`capitalCityName` for GPs; for minors and tribes, the capital province **always** receives the first entry of the province name pool when that string is still available; if it is already used in the same region by an earlier-assigned province, the System picks a substitute name using the same deterministic collision rules as for non-capital provinces).
- **Other provinces:** Names are chosen from the faction’s `provinceNamePool` in a **deterministic shuffle order** (same helper and seed family as today) so that:
  - Same seed ⇒ same names (deterministic, reproducible).
  - Different seed ⇒ different names across games.
  - **Without replacement across the region:** a pool string already assigned to any province in that region (including the assigning faction’s capital) is never assigned again to another province in the same region; the walk continues to the next shuffled pool candidate.
- **Faction display names:** Great Powers get `countryName` (e.g. England, France); Minor Nations and Tribes get `displayName` from the naming config. These are applied to the game’s players, minorNations, and tribes so UI can show human-readable faction names.
- **Sea-zone display names:** Every sea zone node in topology receives a non-empty display name keyed by prefixed id (`regionId|seaZoneLocalId`). **Implementation (chart geography, no shuffle):** each preset in the region list carries an **anchor** — where that water lies on the period chart, in chart-normalised coordinates (x: 0 west → 1 east, y: 0 north → 1 south). Sea-zone local ids are sorted, and each zone in that order takes the **nearest anchor** among the presets the region has not spent yet (`MapNaming.nearest_water`), so the northern water reads as the North Sea and the southern as the Mediterranean instead of the first zone on the map taking the first name in the list. A tie goes to the preset declared first, so the same chart always yields the same label. Every label is spent **once**: a second zone never repeats a water while an unspent preset is nearer, and **pairwise distinct** display names are required within a region. **The same generated topology must always yield the same display string for each prefixed sea-zone id** when setup runs again. Assignment does **not** use shuffle/permutation.

Pool sizes: default ruleset uses **10** names per Great Power and **5** per Minor Nation and Tribe. Tribes use historically inspired **Amerindian / indigenous** place or region names.

### Scope of naming

- **Great Powers and Minor Nations** start only in the Old World; province assignment assigns OW provinces only. **All** provinces owned by each GP or minor at setup are considered home and **must** be named (capital gets capital name, others from pool/fallback in deterministic order). No landmass or continent filter.
- **Tribes** start only in the New World; all provinces owned by each tribe at setup are considered home and must be named the same way.
- **Sea zones** are named per region graph node, not by merged water bodies. Each sea-zone node gets exactly one display name.

### Sea-zone list overflow fallback

When a region has more sea zones than unique preset names in that region list, setup must continue assigning names using deterministic suffixes derived from stable sea-zone ordering (for example appending a Roman or numeric ordinal). Overflow fallback must still produce non-empty names for all sea zones and must keep every label in the region distinct: the presets are spent again in declared list order with the next free ordinal — `Mar Báltico (2)`, `Mar Báltico (3)`, … — never repeating a label already on the chart.

### Provinces acquired during play

When a faction acquires a province during the game (e.g. conquest), that province already has a `displayName` from its previous owner or from setup. Naming is **not** re-run—the existing name is retained. Overseas/colony provinces are therefore not a separate naming case.

### Fallback when naming is missing or empty

When a faction has no matching entry in the naming config (e.g. tribe count > 10), or when the resolved capital name or pool is empty, game setup **must** assign a non-empty name via a **deterministic fallback** so that every province still ends setup with a non-null `Province.displayName`.

- **Configured-but-empty entries (hybrid fallback):**
  - If a Minor Nation or Tribe has a naming entry but its province name pool is empty, the **capital province** uses the faction `displayName` (e.g. `Italy`, `Aztec`) as its name.
  - In the same empty-pool case, **non-capital provinces** for that faction receive a deterministic prefix+ordinal form such as `\"Italy 1\"`, `\"Italy 2\"` or `\"Aztec Territory 1\"`, `\"Aztec Territory 2\"`, derived from a fallback prefix and deterministic ordering of owned provinces.
  - If any computed fallback string is empty, naming switches to the procedural algorithm below for that province.
- **No naming entry or unusable capital name (procedural fallback):**
  - When a faction has **no naming entry** at all (e.g. more tribes than configured ids) or when the chosen name for a province would be empty, the System uses a **procedural stub+suffix** algorithm: combine a **word stub** (e.g. Tan, Ver, Ash) with a **place suffix** (e.g. ton, ville, ford) using a RNG seeded from the naming seed and faction/province context so the same setup yields the same names.
- **Uniqueness (land provinces at end of setup):** After the Naming phase completes, **no two land provinces in the same region** (`oldWorld` or `newWorld`) may share the same `Province.displayName` string. **Within a single faction**, no two provinces owned by that faction at setup may share the same `Province.displayName` (this follows from global per-region uniqueness when combined with the fact that each province has exactly one display name). The in-memory set used for collision checks is **scoped per region** (Old World names do not block identical strings in the New World, and vice versa).
- **Procedural names:** All **procedurally generated** names (from the stub+suffix algorithm) are added to that region’s in-memory set; when generating a new procedural name, the implementation must ensure the name is not already in that set (re-roll or append ordinal until unique).
- **Ruleset strings vs procedural:** When no unused pool string remains for a province in that region, or when the capital’s configured string is already used in the region, the System assigns a non-empty name via **`generateUniqueProvinceName`** (or the hybrid prefix+ordinal path when the pool is empty), updating the same per-region set so the final name is unique in the region.

---

## Ship names

**Current product ([DR-20261111-07](dr-20261111-07)).** Every ship **hull** in
play bears a name beside its stable instance id and its catalog type
([ships-and-naval](ships-and-naval) § Ship instances). The name is display and
identity only: cost, stats, cargo, upkeep, combat and movement still read the
type and the instance id, so no rule outcome changes.

- **Pools.** One ten-name period pool per Great Power (Spain, England, France,
  Portugal, Netherlands, Sweden); a neutral generic pool for a Minor Nation, a
  Tribe, or any faction with no pool of its own.
- **When it is given.** At launch, at a scenario muster and on load: every hull
  that carries no name is christened then, in roster order. A hull keeps its
  name for the life of the save, and breaking a hull up releases its name.
- **How it is chosen.** A stable FNV-1a hash of `(owner, fleet id, hull instance
  id)` indexes the crown's pool, advanced past the names that squadron already
  flies; no RNG is drawn, so the same crown, squadron and hull always speak the
  same name after a reload. Once every pool name is in service the pick repeats
  with an ordinal (`Revenge II`, `Revenge III`, …, eight cycles), so a squadron
  never flies the same name twice.
- **Persistence.** Names are written with the fleet and restored with it,
  including across a merge. A save written before names existed is christened on
  load by the same arithmetic and keeps those names thereafter.
- **A merge settles a name the squadron already flies.** Two squadrons christen
  apart, so the hulls one of them brings can bear a name the squadron she joins
  already flies. The hull earlier in the receiving squadron's roster keeps that
  name and the joined hull is christened again past the names the squadron now
  bears — the same arithmetic, so the same merge always settles the same name
  and a reload speaks it. An ordinary merge changes no name, and a save that
  holds one name on two hulls is settled the same way on load.
- **Where it prints.** The fleet dossier's hull list (`Revenge — Carrack`), the
  launch and break-up despatches, and the break-up confirmation, which names the
  hull it will break.

---

## Regiment names

**Current product ([DR-20261111-18](dr-20261111-18)).** Every land regiment
**instance** wears a regimental title beside its stable `unit_<n>` id and its
catalog type ([military-armies](military-armies) § Definition). The title is
display and identity only: cost, stats, food, movement, combat and chevrons
still read the type and the instance id, so no rule outcome changes.

- **Pools.** One ten-title period pool per Great Power (Spanish tercios, English
  foot, French regiments, Portuguese tercos, Dutch and Swedish regiments); one
  neutral generic pool for a Minor Nation, a Tribe, or any faction without a
  pool of its own.
- **When it is given.** At a recruit into the Home Army, at a scenario muster
  and on load: every instance with no title is christened then, in roster order.
  A regiment keeps its title for the life of the save; a destroyed or dismissed
  regiment releases it.
- **How it is chosen.** A stable FNV-1a hash of `(owner, army id, unit instance
  id)` indexes the crown's pool, advanced past the titles the army already
  wears; no RNG is drawn, so the same crown, army and instance always speak the
  same title after a reload. Once every pool title is in service the pick
  repeats with an ordinal (`The Buffs II`, …, eight cycles).
- **Uniqueness.** Per army, not per crown: two armies of one crown may both wear
  `Tercio de Flandes`, but no army wears a title twice. A split or a merge
  carries each title with its instance, so a merge may seat two regiments of the
  same title — each keeps the one it was christened with.
- **Where it prints.** The army dossier's roster (`Coldstream Guards —
  Musketeers`), the muster and single-regiment detach despatches, and the
  battle aftermath's Mauled line, which names mauled survivors by title.

**The crown names its colours ([DR-20261113-05](dr-20261113-05)).** A crown may
give one of its own regiments a name of its own, from the dossier where its
other orders live.

- **When it is given.** The roster row carries **Name** beside Detach for an own
  army on land; the field opens prefilled with the title borne and is kept or
  cancelled. The name replaces the christened title in the same store, and it
  costs nothing: no march, no ducats, no phase, no general, no chevron.
- **What a title may hold.** 1–28 characters, with trailing and repeated spaces
  tidied and line breaks read as spaces. An empty name, an over-long name, or a
  name another colour of the **same army** already wears (compared without case)
  is refused with its reason and the colours keep the name they had. A name worn
  by a regiment of another army is no bar: titles stay unique per army.
- **What it does not touch.** Display and identity only, as the christening rule
  already says: strength, rank, casualties, chevrons, rest, upkeep, price,
  muster and every AI decision keep reading the type and the instance id.
- **Where it prints.** Everywhere the christened title printed, because each
  reads the army: the roster row, the muster and single-regiment detach
  despatches, and the aftermath's Mauled line.
- **What carries it.** A split, a merge and the save, exactly as the christened
  title travelled. A rival's colours carry no order, and an embarked army's
  dossier offers no orders, so a name is given on land.

## Regiment records

**Current product ([DR-20261111-18](dr-20261111-18)).** Every regiment keeps a
service record: the **engagements** it stood in and the **wins** its side took.
It is written in the one aftermath hook that both auto-resolve and Quick Battle
call, so both tally alike.

- **What counts.** Every engagement the regiment survives counts, whether the
  line held, broke or stood off; a victory or an advantage also credits a win (a
  standoff does not). Chevrons are awarded by their own rule
  ([combat](combat) § Regiment condition) and are unchanged.
- **What does not.** A destroyed regiment's record leaves with it, and a
  regiment that has never been blooded carries no line. No rule reads the record.
- **Where it prints.** The army dossier, under the regiment's condition:
  `3 engagements · 2 won`.

**Battle honours ([DR-20261112-02](dr-20261112-02)).** A winning side's
surviving regiments also bear the **province** they won — the colours keep the
fields, one entry per province, newest first.

- **What wins one.** An attacker victory or an advantage, or a defender
  victory: the same outcomes that award a chevron, and the same set — every
  survivor, line and reserve alike. A standoff, a mutual annihilation and an
  unopposed occupation add nothing, and a province already borne is not added
  twice (the engagement and the win are still counted).
- **What carries it.** A split, a merge, a dismissal and the save carry or drop
  the colours with the instance, as the title and the tally travel. Honours are
  stored as province ids, so a reload prints the chart's current names.
- **Where it prints.** After the tally: `4 engagements · 3 won · Évora ·
  Lisboa · +2 more` — the two newest colours by province name, then the count of
  the rest. The battle plate adds
  `Honours — España: Évora added to 3 colours` once the engagement is known.

**Citations and the despatch ([DR-20261112-10](dr-20261112-10)).** Every
engagement a regiment survives also writes one entry to its **despatch**: the
field it stood in, whether its side won it, and whether the colours were cited
there. The newest eight entries are kept; the tally still counts every one.

- **When it is cited.** A regiment is **cited** for a field it **won while
  mauled** — it ended the engagement under its full strength, the same set the
  aftermath counts as mauled. A clean win, a standoff, a mutual annihilation and
  a loss cite nobody. The citation count is monotone: the kept despatch rolls,
  the count does not.
- **The ladder.** `cited` from one citation, `laurelled` from three; a colours
  with none carries no word. **What it buys.** A citation multiplies the
  regiment's rank by `1.05` and a laurel by `1.10` ([combat](combat) § Strength;
  [DR-20261113-04](dr-20261113-04)), so a decorated colours holds the line and
  is the last of its equals to be broken.
- **Where it prints.** A second line under the record, for a regiment that has
  stood in a field: `Cited — Lisboa won · Évora lost · +3 earlier` — the
  decoration word (or `History`), the two newest fields by province name with
  whether each was won, then how many earlier fields the tally counts. The
  battle plate adds `Citations — España: 2 colours cited at Lisboa`, and no line
  when no colour bled.
- **What carries it.** The despatch travels with the title, the tally and the
  colours through a split, a merge, a dismissal and a save. Names are read from
  the chart when printed, so nothing is frozen into the save.

---

## General names

**Current product ([DR-20261112-03](dr-20261112-03)).** Every general in play
bears a period name beside his stable `general_<n>` id
([military-generals](military-generals) § Generals). The name is display and
identity only: the cap, binding, medals, deployment, morale aura and initiative
still read the id, so no rule outcome changes.

- **Pools.** One ten-name pool per Great Power (Spanish, English, French,
  Portuguese, Dutch and Swedish commanders); one neutral generic pool for a court
  with no pool of its own. Minor Nations and Tribes hold no generals.
- **When it is given.** At spawn, when a tech raises the cap, and on load: every
  commander with no name is christened then, in roster order. A general keeps his
  name for the life of the save; generals are never removed, so a name is never
  released.
- **How it is chosen.** A stable FNV-1a hash of `(owner, general id)` indexes the
  crown's pool, advanced past the names its other generals already bear; no RNG
  is drawn, so the same crown and general always speak the same name after a
  reload. Once all ten are in service the pick repeats with an ordinal
  (`Duke of Alba II`, …, eight cycles), so a crown never holds two of the same
  name — per crown, not per battle.
- **Persistence.** Names are written with the roster and restored with it. A save
  written before names existed keeps its ids and medals and is christened on load
  by the same arithmetic.
- **Where it prints.** The army dossier's commander block names every general
  with the medals he carries, then what a medal buys —
  `Coligny (2 medals) · Villars (0 medals)` over
  `Each medal: +1 line, +5% morale, +10 initiative` — under a commander's
  medallion. The land-battle despatch credits the winning general by name and his
  new count: `Coligny earns a medal (2 now)`.

---

## Acceptance Criteria

- Given a naming config for the active ruleset that defines Great Power, Minor Nation, and Tribe entries as described in this document  
  When the System loads naming data during game setup  
  Then the System validates that each Great Power id has at least one leader variant, that province name pools and capital names (when present) are non-empty strings, and that Minor Nation and Tribe entries provide at least one province name each, rejecting the ruleset if required naming data is structurally invalid.

- Given provinces have been assigned to factions during game setup per [game-setup](game-setup) and naming data has been loaded successfully  
  When the System assigns names in the Naming phase  
  Then every province receives a non-null `Province.displayName`; capital provinces receive the configured capital city name for their faction or the first entry from the province name pool **when that string is still unused in the region**, otherwise a deterministic substitute; non-capital provinces draw from their faction’s pool in shuffled deterministic order skipping strings already used in the region; identical seeds and inputs yield identical name assignments; every sea zone in each region receives a non-empty display name stored by prefixed sea-zone id; and land province display names are pairwise distinct within each of `oldWorld` and `newWorld` as required elsewhere in this document.

- Given a faction or province lacks a matching entry or usable name pool in the naming config (for example, when there are more tribes than configured entries or when a configured pool is empty)  
  When the System assigns names for that faction’s provinces  
  Then the System applies the deterministic fallback rules described here: for configured-but-empty entries, capital provinces may use faction `displayName` and non-capital provinces may use deterministic prefix+ordinal names; for factions with no usable naming entry or when a computed name would be empty, the System invokes the procedural stub+suffix algorithm to generate unique, reproducible names per province using a naming seed and faction/province context; in all cases, the System ensures that procedurally generated names are not reused across procedural names in the same game and still guarantees that every province ends the setup process with a non-empty `Province.displayName`.

- Given a generated region has more sea-zone nodes than entries in that region’s sea-name preset list  
  When the System assigns sea-zone display names during setup  
  Then the System assigns deterministic suffixed fallback names for overflow sea zones, keeps names non-empty, and still assigns a display name to every sea-zone node.

- Given a region topology includes at least one sea-zone node  
  When the System assigns sea-zone display names during setup  
  Then the System sorts local sea-zone ids and gives each zone the region preset whose chart anchor (x: 0 west → 1 east, y: 0 north → 1 south) lies nearest that zone’s centre among the presets not yet spent, breaking a tie by declared list order; a zone never repeats a water another zone already wears while an unspent preset lies nearer, so the northernmost water reads northern and the southernmost southern; every label in a region is distinct; the same topology yields the same label per prefixed sea-zone id on every run; and overflow past the preset list appends the next free ordinal (`… (2)`, `… (3)`) in declared list order (`test_map_generator.gd`).

- Given the Naming phase has completed for a game created from generated maps  
  When a tester collects `Province.displayName` for every **Old World** land province  
  Then the multiset of those strings has the same cardinality as the set of those strings (pairwise distinct display names across the Old World).

- Given the Naming phase has completed for a game created from generated maps  
  When a tester collects `Province.displayName` for every **New World** land province  
  Then the multiset of those strings has the same cardinality as the set of those strings (pairwise distinct display names across the New World).

- Given a single faction id `F` and a region `R` (`oldWorld` or `newWorld`)  
  When the tester lists all land provinces in `R` whose `ownerId` equals `F` after naming  
  Then the `displayName` values of those provinces are pairwise distinct.

- Given a locked full-init profile game (`GameSetupConfig` with six default Great Powers, six minor nations, ten tribes, 60 Old World provinces, 30 New World provinces, `minProvincesPerMinor` = 3) and setup `seed` = 42 produced by `runInitGame` with default map generation  
  When the tester counts Old World provinces owned by `minor4` whose `displayName` is exactly `Greater Poland`  
  Then that count is at most 1.

- Given a `GameSetupConfig` where at least one tribe owns more home provinces in the New World than there are distinct strings in that tribe’s configured `provinceNamePool`  
  When the Naming phase runs  
  Then every such province still receives a non-empty `Province.displayName`, and all New World land province display names remain pairwise distinct (procedural fallback covers the shortfall).

- Given a hull is launched into a squadron, mustered by a scenario, or loaded from a save  
  When the system christens it  
  Then the hull carries a non-empty name from its crown’s pool (the generic pool when the faction has none), the same crown, squadron and hull instance id always yield the same name, and the N hulls a squadron flies have N pairwise distinct names (`Revenge II` and later ordinals cover a pool in full service).

- Given a hull carries a name  
  When the campaign is saved and loaded, or the hull is merged into another squadron  
  Then it keeps that name; and when a save written before ship names existed is loaded, every hull is christened by the same rule and keeps that name thereafter.

- Given a hull is broken up at the breaker’s yard  
  When the order resolves  
  Then the despatch and the confirmation name that hull, and its name is released for a later launch.

- Given a regiment is recruited, mustered by a scenario, or loaded from a save  
  When the system christens it  
  Then it carries a non-empty title from its crown's pool (the generic pool when the faction has none), the same crown, army and instance id always yield the same title, the N regiments of one army wear N pairwise distinct titles (`The Buffs II` and later ordinals cover a pool in full service), and two armies of one crown may wear the same title.

- Given a regiment carries a title and a record  
  When the campaign is saved and loaded, the regiment is detached into a new army, or its army is merged into another  
  Then it keeps that title and that record; and when a save written before regiment titles existed is loaded, every regiment is christened by the same rule and its record starts at zero.

- Given a regiment carries a title its crown may change  
  When the crown keeps a new name from the dossier's roster  
  Then the name is tidied and replaces the title borne (1–28 characters); an empty, over-long or same-army duplicate name is refused with its reason and changes nothing; no strength, rank, casualty, chevron, upkeep or AI rule reads the name; and a split, a merge and a save carry it as the christened title travelled.

- Given a regiment survives an engagement  
  When the aftermath resolves in auto-resolve or Quick Battle  
  Then its record counts one engagement, a victory or an advantage also counts one win, a standoff counts no win, a destroyed regiment's record leaves with it, and the army dossier prints `<title> — <type>` with `<n> engagements · <m> won` once it has fought.

- Given a side wins an engagement at province `P`  
  When the aftermath attaches in auto-resolve or Quick Battle  
  Then every surviving regiment on that side bears `P` on its colours once (line and reserve alike), a standoff, a mutual annihilation and an unopposed occupation add no colour, a second win at `P` adds no second entry, the colours travel through a split, a merge and a save as province ids, and the army dossier prints the two newest colours by name with `+N more` for the rest.

- Given a regiment survives an engagement at province `P`  
  When the aftermath attaches in auto-resolve or Quick Battle  
  Then its despatch gains one entry naming `P` and whether its side won, the newest eight entries are kept while the tally still counts every engagement, an unopposed occupation writes no entry, and the despatch travels through a split, a merge, a dismissal and a save.

- Given a regiment wins an engagement at `P` and ends it under its full strength  
  When the aftermath attaches  
  Then it is cited for that field and its citation count rises by one; a clean win, a standoff, a mutual annihilation and a loss cite nobody, and the count never falls when the kept despatch rolls. One or two citations read `cited`, three or more read `laurelled`, and the dossier prints `Cited +5% — P won · <next field> lost · +N earlier` (`Laurelled +10%` at three, `History` with no percent when the colours bear none) while the battle plate prints `<side>: N colours cited at P (+5% each)` only when a colour was cited; the cited colours ranks `×1.05` (laurelled `×1.10`) in its side's line order and strength.


- Given a Great Power spawns a general, raises its cap by a tech, or loads a roster whose general carries no name  
  When the roster is read  
  Then the general bears a non-empty name from his crown's pool (the generic pool when the crown has none), the same crown and general id always yield the same name, a crown never holds two generals of the same name (`Duke of Alba II` and later ordinals cover a pool in full service), and a save written before names existed is christened on load with its medals intact.

- Given a general carries a name and medals  
  When the army dossier opens for his crown  
  Then the commander block names every general with his medal count and states what a medal buys (`+1 line, +5% morale, +10 initiative`), and when that general wins an engagement the land-battle despatch names him and his new count (`Coligny earns a medal (2 now)`).
