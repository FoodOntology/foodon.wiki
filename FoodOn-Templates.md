FoodOn has a reusable template system for generating ontology terms at scale: instead of hand-writing a term for every single species × part combination (apple, apple (raw), apple tree, apple tree material, etc.), a curator fills in a species list, picks which parts apply, and a script expands that into finished ontology terms automatically. One row in, many terms out.

The same underlying idea, a species list, a set of reusable part templates, and a script that combines them, is used across four modules, each covering a different kind of organism:

## Modules

- 🥩 **Animal Template** — cattle, poultry, game, and other livestock/wild animals.
- 🐟 **Seafood Template** — fish, shellfish, and other aquatic species.
- 🌱 **[Plant Template](Plant-Template)** — fruit, vegetables, grains, nuts, and other plants.
- 🍄 **Fungus Template** — mushrooms and other fungi. *(page not yet written)*

Each module's page covers: how to run a compile, what every file means, how to add a new species or term, and what to do with the review flags a compile produces.

## Shared ideas across every module

- **A species list + a part-template list + a picklist, combined by a script** (`organism_parts.py`, `src/ontology/scripts/`); one script handles all four modules, switched between them with a command-line flag.
- **A test run vs. a real run.** Test runs are free to repeat as many times as you like; nothing real changes. A real run hands out permanent FoodOn IDs.
- **A one-way ID counter** (`id_integer.txt`) that only a real run advances; never run the script directly against it outside the normal real-run path.
- **A manual ID-reuse mechanism**, for when a newly generated term turns out to already exist in FoodOn under a different ID or label, the script never detects this kind of duplicate on its own; it always takes a curator noticing it and recording the mapping.
