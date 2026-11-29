# Ocean Data: data model today

The two catalogs the community projects share, as built today inside the main
FunDive application ([github.com/fundive/fundive](https://github.com/fundive/fundive)).
Every shop that runs FunDive has these tables in its own database. Nothing has
moved to this repository's central database yet; see [roadmap.md](roadmap.md).

FunDive documentation: the `dive_sites` section of
[data-model.md](https://github.com/fundive/fundive/blob/main/docs/data-model.md)
and [wildlife-taxa.md](https://github.com/fundive/fundive/blob/main/docs/wildlife-taxa.md)
(also at [fundive.github.io/fundive](https://fundive.github.io/fundive/)).

## Dive-site catalog

### `dive_sites`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | uuid | Primary key |
| `name` | text | English name, the fallback everywhere. Unique per kind, ignoring case |
| `name_zh_tw`, `name_ja` | text | Traditional Chinese and Japanese names, optional |
| `kind` | text | `dive` or `adventure` |
| `region` | text | Optional grouping, e.g. "Long Dong Area" |
| `notes` | text | Entry, parking, hazards; staff-facing |
| `latitude`, `longitude` | numeric | Optional, both or neither |
| `verified` | boolean | Staff have confirmed the place and its spelling |
| `created_by` | uuid → `auth.users` | Who added it |
| `active` | boolean | `false` retires a site: its history stays, but it is no longer offered |

`dive_site_aliases` holds other spellings a place answers to (never
displayed), so a search finds it under any of them.

Functions: `create_dive_site` (any signed-in diver adds a place; it is live at
once and unverified), `find_similar_dive_sites` (matches a typed name against
every name in every language and the aliases, so a form can offer an existing
place before a duplicate is created), and, for admins, `verify_dive_site` and
`merge_dive_sites` (moves a duplicate's records onto the place kept, and keeps
its names as aliases). Any signed-in user can read the catalog. Migrations:
`20260820000000_almanac_by_dive_site`, `20260827300000_crowdsourced_dive_sites`.

Every record in the four community projects points at a dive site, and so do a
shop's own events (`events.site_id`). That second use is why moving the
catalog here needs a design decision first; see [roadmap.md](roadmap.md).

### Seed data

[`seed/dive-sites-taiwan.json`](../seed/dive-sites-taiwan.json): 19 Taiwan
dive sites as listed on the Fun Divers Taiwan website, each with English,
Traditional Chinese and Japanese names, region, coordinates, shore or boat
entry and a one-line description. FunDive loads the same list into its local
development database (`supabase/seeds/dive-sites-taiwan.sql`, on branch
`modular-ocean-features`, [pull request #1](https://github.com/fundive/fundive/pull/1),
not yet merged).

## Species catalog

- **`taxa`**: one row per organism, keyed on its scientific name (unique,
  ignoring case, and shaped for its rank: two words for a species, one
  capitalized word above it). Ranks: phylum, class, subclass, superorder,
  order, family, genus, species, chained through `parent_id`. A synonym is kept
  with `accepted_id` pointing at the accepted name. Status: `pending`,
  `approved` or `rejected`.
- **`taxon_names`**: common names, any number per taxon, each tagged with its
  language; within one language a name points at exactly one taxon.

Divers propose a missing taxon by scientific name (`propose_taxon`, which
returns an existing entry instead of creating a duplicate); staff approve,
reject or merge proposals (`moderate_taxon`, `save_taxon`, `delete_taxon`,
`set_taxon_name`, `delete_taxon_name`). Signed-in users read all approved
entries; a pending proposal is visible only to its author and staff.
FunDive seeds about 100 Indo-Pacific taxa with English, Japanese and
Traditional Chinese names. Migrations: `20260909100000_wildlife_taxa`,
`20260909110000_seed_wildlife_taxa`, and later catalog additions through
`20260909140000`.

Today only the Almanac's sightings point at the species catalog. The Coral
Tracker records colonies by growth form, not species.
