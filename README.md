<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-on-dark.svg">
  <img src="assets/logo-on-light.svg" alt="FunDive Ocean Data" width="560">
</picture>

# FunDive Ocean Data

**The shared dive-site and species catalogs behind FunDive's crowdsourced
ocean-data projects.**

Every record in the four community projects is keyed on a dive site, and
Almanac sightings are keyed on a species:

- [Almanac](https://github.com/fundive/almanac): conditions and wildlife
- [Bathymetry](https://github.com/fundive/bathymetry): 3D seafloor maps
- [Coral Tracker](https://github.com/fundive/coral-tracker): coral health
- [Trash Tracker](https://github.com/fundive/trash-tracker): marine trash

Ocean Data holds one copy of each catalog, so that a site or a species means
the same thing in all four records:

- **Dive sites:** every place divers record observations, with names in each
  supported language, an optional location, and matching so the same site
  entered twice, or in two languages, becomes one.
- **Species:** one entry per organism, keyed on its scientific name, with any
  number of common names per language. A diver can record at the finest level
  they can honestly reach ("a ray", or *Mobula alfredi*), and a sighting filed
  in Chinese, English or Japanese counts as the same animal.

It is not a homepage feature of its own. It exists to serve the other four
projects and the [FunDive](https://github.com/fundive/fundive) deployments that
contribute to them.

## Status

**Planning.** Both catalogs work today, but inside FunDive: as the
`dive_sites`, `taxa` and `taxon_names` tables, in each shop's own database.
This repository is where they move to. It will hold:

- the schema and migrations for the central catalog database;
- the API the four projects and FunDive deployments read from, and through
  which divers propose new sites and species;
- review, so new entries are checked and duplicates merged before they are
  shared;
- open-data exports of both catalogs.

**Seed data.** [`seed/dive-sites-taiwan.json`](seed/dive-sites-taiwan.json)
is the starting point for the dive-site catalog: the nineteen Taiwan dive sites
the Fun Divers Taiwan website lists, each with its English, Traditional Chinese
and Japanese names, region, coordinates, shore or boat entry and a one-line
description. The same list seeds FunDive's local development database.

One design question comes first: the dive-site catalog is shop data as well.
A shop's events point at its dive sites, so each shop either keeps its local
sites linked to their central entries, or reads the central catalog directly.

## Documentation

- [docs/data-model.md](docs/data-model.md): what Ocean Data records today, as built inside FunDive
- [docs/roadmap.md](docs/roadmap.md): the move to this repository's central database, and the open design questions
- [CONTRIBUTING.md](CONTRIBUTING.md): license, sign-off, and where changes go today

## Hosting

The central database will be run by the FunDive project, and
[Fun Divers Taiwan](https://www.fundiverstw.com), the Taipei dive shop that
field-tests FunDive, has agreed to cover its hosting costs. It does not exist
yet. The hosting account is to be held by the project, with the shop as the
paying party: paying for hosting does not make the shop the owner of the
project or its data, and it owns no copyright in either.

## License

Copyright (C) 2026 Eric Odle and FunDive contributors

The code is free software under the **GNU Affero General Public License,
version 3 or later** (`AGPL-3.0-or-later`); see [LICENSE](LICENSE). The license
for the published data is still to be decided.

Contributions are welcome. Commits are signed off under the
[Developer Certificate of Origin](https://developercertificate.org/)
(`git commit -s`), as in the main FunDive repository.
