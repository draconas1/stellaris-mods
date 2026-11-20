# Cybernetic Creed Synod (CCS)

Mod-specific context. See the root `CLAUDE.md` for general rules (including the no-content-generation limit) and `steam-description.bbcode` for the intended feature set. Targets 4.5.2, in active development.

## Activation: two country flags

| Flag | Meaning |
|---|---|
| `cybernetic_creed_general` | Set by the regular vanilla "united creeds" decision. Setting it automatically removes most of the individual creed buildings and factions. |
| `cybernetic_creed_ccs` | Set by this mod's new choice: the combined **synod**, as opposed to the vanilla united creeds. |

The synod is active when **both** flags are present. `cybernetic_creed_general` alone is vanilla united creeds, and the mod must not change that behaviour. Anything that should only apply to the synod must test for `cybernetic_creed_ccs` too.

## Vanilla overrides

These replace vanilla files or events, so they must **track the vanilla definitions as closely as possible** (re-diff against the game files after every game update). Change only what is listed here.

Follows the root "Vanilla overrides" naming convention. Vanilla files: `events/origin_events_machine_age.txt`, `common/buildings/20_machine_age_buildings.txt`, `common/pop_faction_types/00_machine_age_traditionalist.txt`, `common/random_names/00_pop_faction_names.txt`.

| File | Overrides | Permitted change |
|---|---|---|
| `cyber-creed-synod/events/00_origin_events_machine_age_override.txt` | vanilla event `machine_age.1010` | Adds the new synod choice (this is the only change to 1010). Also `machine_age.1020`: restrict it to a single choice, as it is the only one that makes sense for the synod. |
| `cyber-creed-synod/common/buildings/z_20_machine_age_buildings_override.txt` | `building_the_sanctum_of_augmentation`, `building_the_united_sanctum_of_augmentation` | Hidden/destroyed under the synod (the synod uses the `ccs_` versions). Otherwise identical to vanilla. The individual creed buildings are not overridden: their vanilla `potential` already excludes `cybernetic_creed_general`, which the synod sets. |
| `cyber-creed-synod/common/pop_faction_types/z_00_machine_age_traditionalist_override.txt` | vanilla cybernetic creed factions | Only the `potential` triggers change. |
| `cyber-creed-synod/common/random_names/z_00_pop_faction_names_override.txt` | vanilla faction names | Unverified purpose. |

Notes on the faction override:
- Most of the factions are the initial, **pre-situation** factions. Their clause for when they stop being viable was updated so they also end under the synod.
- `cyber_creed_general` is a **post-situation** faction, normally enabled by the general planet flag. It has to be disabled when `cybernetic_creed_ccs` is also set.

Keep the `z_` prefix: it controls load order against the vanilla file of the same type.

## Mod's own content

| Path | Contents |
|---|---|
| `cyber-creed-synod/common/buildings/ccs_buildings.txt` | synod buildings |
| `cyber-creed-synod/common/decisions/ccs_decisions.txt` | planet dedication decisions etc. |
| `common/pop_faction_types/ccs_faction_{construction,labor,research,war}.txt` | the synod's factions |
| `cyber-creed-synod/common/inline_scripts/ccs` | shared script fragments (faction demands, multi-creed building maluses) |
| `cyber-creed-synod/common/on_actions`, `common/scripted_triggers/`, `common/script_values/`, `common/static_modifiers/` | `ccs_*` support files |
| `cyber-creed-synod/events/ccs_events.txt` | mod events |

Prefix new keys with `ccs_` to stay unique.
