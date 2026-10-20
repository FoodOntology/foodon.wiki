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
  <details>
  <summary>More detail: when does a species get added to this file?</summary>

  This file only ever looks at one thing: the exact text in `plants.tsv`'s `species` column.

  - Changing anything else about a species — a picklist, `anatomical_parent`, `taxon`, anything — never touches this file.
  - Turning `Compiled` to `FALSE` doesn't remove its row either. Once a species is logged here, it stays logged forever, even if it's later turned off and on again.
  - Renaming the `species` text is the one exception. The old name's row stays exactly as it was, and the new name gets logged as if it were a brand-new species. This also means a rename mints a brand-new FoodOn ID too, instead of reusing the old one, since that same text is what the ID lookup is based on.
  </details>

- **`plant_compile_history.tsv`** A running history, one new line every real run, of how many species and terms the Plant Template has produced over time.

  <details>
  <summary>More detail: what each column means</summary>

  Each row records:

  - the date
  - how many total species were compiled in that run
  - `terms_generated`: Every term that run produced, new or reused
  - `new_ids_minted`: Just the ones that got a brand-new FoodOn ID
  - `terms_reused`: The rest of the terms that reused an ID FoodOn already had.
  - who ran it: the contributor's ORCID.

  A rerun with nothing new to add still gets a row, with `new_ids_minted` at `0`. That's normal, not a bug. If a row like that isn't one you want kept (say, you were just double-checking something), it's fine to delete that one row by hand before committing — just never touch an earlier row that reflects a real compile.
  </details>

### Scratch files — you'll see these, but never touch or commit them

These get rewritten fresh every single time the script runs, test or real, so there's nothing to save. They're already set up so git ignores them.

- **`plant_compile_skip_log.txt`** and **`plant_curation_flags.txt`**: Two review notes the script writes after every run; one lists anything it couldn't generate, the other lists anything worth a second look. See [The two files you'll see after a run](#the-two-files-youll-see-after-a-run) below for the full explanation of each.
- **`TEST_RUN_RESULTS/`**: Everything a test run produces. See [What's in TEST_RUN_RESULTS](#whats-in-test_run_results) below.