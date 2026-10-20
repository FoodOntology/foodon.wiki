# Plant Template

Covers the plant side of FoodOn: apple, onion, walnut, and 100+ other species currently compiled. See the [FoodOn Templates](FoodOn-Templates) page for how this fits alongside the animal/seafood/fungus modules.

**On this page:**

- [The files](#the-files)
- [Adding a new species](#adding-a-new-species)
- [What a curator does when someone requests a term](#what-a-curator-does-when-someone-requests-a-term)
- [The two files you'll see after a run](#the-two-files-youll-see-after-a-run)
- [What's in TEST_RUN_RESULTS](#whats-in-test_run_results)
- [How to read mapping_table_output.tsv](#how-to-read-mapping_table_outputtsv)
- [Reusing an existing ID instead of making a new one](#reusing-an-existing-id-instead-of-making-a-new-one)

For the day-to-day run commands (test run → real run → commit), see the [README](https://github.com/FoodOntology/foodon/blob/master/src/ontology/imports/plant/README.md) in the `plant` folder itself. This page is everything else: what each file is, how to add a species, how the picklists work, and what a curator does day to day.

## The files

This looks like a lot at once, but in everyday use you'll really only ever edit one file by hand. Everything else either gets read automatically, or gets written automatically by the script, you just commit whatever changed afterward. The groups below sort them by what you actually need to do with each one.

### The one file you edit

- **`plants.tsv`** [plants tab](https://docs.google.com/spreadsheets/d/1zaF8gcZaU6_qejmh6NXPQoPXsi8vwmHCzCAK29VyDRM/edit#gid=1963371815). The species list, one row per species. When you add a new species, or add a new term for a species that's already there, this is the file you open and type into. See [Adding a new species](#adding-a-new-species) below for exactly what to fill in.

### Files you read, but never edit

- **`plant_parts.tsv`** [plant parts tab](https://docs.google.com/spreadsheets/d/1zaF8gcZaU6_qejmh6NXPQoPXsi8vwmHCzCAK29VyDRM/edit#gid=204973855). The reusable "parts" any species can have. One row = one part, written as a template, e.g. one row's label is `{organism} bulb`, where `{organism}` gets swapped for whichever species uses it (onion bulb, garlic bulb, shallot bulb...). You don't need to touch this; just know it's where the wording of each term actually comes from.
- **` menus.tsv`** [menus tab](https://docs.google.com/spreadsheets/d/1zaF8gcZaU6_qejmh6NXPQoPXsi8vwmHCzCAK29VyDRM/edit#gid=459684437). The master list of every part option you're allowed to pick in `plants.tsv`. You'll open this to copy an option's exact wording, not to change anything in it.

Both of these come straight from Google Sheets, re-downloaded fresh every time the script runs, so they're always current.

### Files the script updates for you

After a real run, the script writes to all of these on its own. You never fill these in by hand; you just commit whatever changed once the run is done, the same way the script tells you to each time.

- **`id_mapping_table.tsv`** Holds every FoodOn ID that's ever been given out, so a term that already has an ID gets that same ID again instead of a new one. A copy also lives on Google Sheets (the **Plant IDs** tab) for reference, but the script itself never reads from there, only from this local copy.
- **`id_integer.txt`** Just one number: the next FoodOn ID the script will hand out. It counts up by one every time a real run mints a brand-new ID. Never run `organism_parts.py` directly against this file by itself; always go through `run_organism_parts.sh` (see the README) so this number stays correct.
- **`plant_parts.ofn`** The finished ontology file, ready to open in Protégé. It doesn't exist until the first real run, and gets replaced every real run after that.
- **`species_added_log.tsv`** A simple record of when each species was first ever compiled, and who added it.
- **`plant_compile_history.tsv`** A running history, one new line every real run, of how many species and terms the Plant Template has produced over time.