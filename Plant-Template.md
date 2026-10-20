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

- **`plant_parts.tsv`**[plant parts tab](https://docs.google.com/spreadsheets/d/1zaF8gcZaU6_qejmh6NXPQoPXsi8vwmHCzCAK29VyDRM/edit#gid=204973855). The reusable "parts" any species can have. One row = one part, written as a template; e.g. one row's label is `{organism} bulb`, and `{organism}` gets swapped for whichever species uses it (onion bulb, garlic bulb, shallot bulb...). It comes from Google Sheets, re-downloaded fresh every run.
- **`plants.tsv`**[plants tab](https://docs.google.com/spreadsheets/d/1zaF8gcZaU6_qejmh6NXPQoPXsi8vwmHCzCAK29VyDRM/edit#gid=1963371815). The species list, one row per species. This is the file you actually edit when adding a species or a term; see below. Comes from Google Sheets, re-downloaded fresh every run.
- **` menus.tsv`** [menus tab](https://docs.google.com/spreadsheets/d/1zaF8gcZaU6_qejmh6NXPQoPXsi8vwmHCzCAK29VyDRM/edit#gid=459684437). The master list of every part option that can be picked in `plants.tsv`. You'll read this file to pick options, not edit it. Comes from Google Sheets, re-downloaded fresh every run.
- **`id_mapping_table.tsv`** Holds FoodOn IDs that already exist, so a term that's already been given an ID gets that same ID again instead of a new one. This one is also mirrored on Google Sheets, in the **Plant IDs** tab, but unlike the three files above, the compile script does not pull it live from there. It only reads the local copy in this repo, and only the script itself (or a manual ID-reuse entry, see below) grows it.
- **`id_integer.txt`** Just one number: the next FoodOn ID the script will hand out. Counts up by one every time a real run mints a brand-new ID. Never run `organism_parts.py` on its own against this file; always go through `run_organism_parts.sh` (see the README).
- **`plant_parts.ofn`** The real, finished ontology file (ready to open in Protégé) that a real run produces. Doesn't exist until the first real run happens; gets overwritten each real run after that.
- **`species_added_log.tsv`** local-only, real-run-only. Records, for every species, the date it was first ever compiled and which contributor added it (never touched again once a species has a row). Not pulled from or pushed to Google Sheets.
- **`plant_compile_history.tsv`** local-only, real-run-only. One row gets appended every real run: date, how many species were compiled, how many total terms came out, how many of those were new, how many reused an existing ID, and who ran it. This is the one that answers "how many terms has the plant module produced over time" meant to actually be committed every time.