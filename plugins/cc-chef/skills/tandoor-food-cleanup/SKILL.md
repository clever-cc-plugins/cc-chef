---
name: tandoor-food-cleanup
description: >
  Clean up the food and unit database of the user's Tandoor instance by
  merging duplicates group by group after approval. Invoke when the user says
  "clean up my Tandoor foods" or "Tandoor Zutaten aufräumen". Needs TANDOOR_URL and
  TANDOOR_API_TOKEN; merges and deletions cannot be undone. Do NOT use it to upload (export-recipe)
  or restructure a recipe (rework-recipe).
allowed-tools: Read, Write, Edit, Bash, Glob
argument-hint: "[optional: food or unit to start with]"
---

@../\_shared/tandoor-api.md **Read when:** always: the commands, the plan files and what a merge deletes

# Tandoor Food Cleanup

This skill cleans up the food and unit database of the user's Tandoor instance: duplicates are merged into one kept entry, details that sit in a food name move into the notes of the recipe ingredients that use it, and an alias keeps future imports clean. It follows `../_shared/skill-contract.md` (language, address form, tone and the framing line included); the steps below are its own work. Everything shown to the user is in the output language. All Tandoor access goes through `tandoor.py`; never use `curl`, never read or print the token, never edit a plan file by hand. In the commands below, `<tandoor>` stands for `python3 "${CLAUDE_SKILL_DIR}/../_shared/scripts/tandoor.py"`: write out the full command on every call, and never store it in a shell variable or put a variable assignment in front of it, because permission rules match a command by how it starts and would refuse it.

## Step 1: Check the connection

Run `<tandoor> check`. On exit 3 or 1, explain in one line why (the script's message), point to the setup in `tandoor-api.md` section 1, and stop. Do not ask for the token in the chat; if the user pastes one, do not repeat or store it and tell them to create a new one.

## Step 2: Backup advice

Before the first write, say in the user's language, in plain words: merges and deletions cannot be undone; a merge deletes the merged entry together with its nutrition values and unit conversions; nothing changes until they approve a group. Recommend a backup of the instance now (the database or the Tandoor export) and wait for a clear answer. Without a clear yes to go on, stop.

## Step 3: Read the database

Run `<tandoor> foods-report -o "<report.json>"` with the report in the system temp folder (for example `${TMPDIR:-/tmp}/cc-chef-foods-report.json`), never in the project. It prints only counts, plus how many declined groups it left out: tell the user that number, and add `--all` when they want to see those groups again (each is marked `declined`). Read the file with Read instead of printing it: it can hold thousands of entries. Delete the report and any plan files when the run ends.

## Step 4: Review in batches

Work through `groups` in the file's order (most recipes first), 5 groups per batch. For each group show: its id (`f1`, `u2`), the members with their recipe counts, whether a member has nutrition properties or an open-data origin, the entry the script suggests to keep and why (properties first, then open-data origin, then most recipes), and the confidence. `same` means an equal name core or plural. `maybe` means a near-identical spelling: never treat a `maybe` group as duplicates without the user's word on each one.

Also read the `polluted` list and the member names yourself. The script finds details after a comma, in brackets or as a leading quantity with a unit, but cannot find words like `gehackte Zwiebel` in every language. When a name holds preparation, a quantity or a qualifier that the script missed, say so and pass it by hand later with `--detail <id>=<text>`. When the script took something as a detail that is not worth a note, pass `--detail <id>=` (empty text) to move no note for that food. A `measure` in a `polluted` entry or a group member (`Knoblauchzehe`, `Kopf Weißkohl`) is a unit word inside the food name: groups already match on the plain name (`Knoblauch`) and suggest the entry without a measure as keep. The merge does not change the unit of the ingredients, so tell the user to check those recipes. A food with details or a measure in its name and no clean partner can be renamed instead: `--rename "<clean name>"` with the polluted food as `--keep` and an empty `--merge`. A merge keeps the plural name of the kept entry only. When the kept entry has none and a merged entry names one (or a name like `Knoblauchzehen` shows it), propose it to the user and pass the confirmed one with `--plural "<name>"`.

The user decides per group: approve (also with a different entry to keep), skip (decide later, the group comes back next run), not duplicates, or stop. Never approve for them.

Only when the user says the entries are not duplicates, run `<tandoor> group-decline "<report.json>" --group <id>[,<id>]` right away. Later runs leave the group out until a member joins it or is renamed. It is kept in `tandoor-declined-groups.json` in the project, the only file there that this skill writes. To take a decision back, run the same command with `--undo`, on a report made with `--all`.

## Step 5: One group at a time

For each approved group:

1. `<tandoor> group-plan "<report.json>" --kind food|unit --keep <id> --merge <id>[,<id>] [--detail <id>=<text>] [--rename "<name>"] [--plural "<name>"] -o "<plan.json>"`. It re-reads the entries from the instance; entries that vanished since the report are dropped.
2. `<tandoor> group-preview "<plan.json>"`. Show it in the user's language: the notes before and after per affected recipe ingredient, the merges, the aliases, and every warning in plain words (nutrition values and unit conversions that the merge deletes, recipes the token cannot see). With a problem the preview exits 1 and prints no code: explain it and offer to fix the group or skip it.
3. Ask for an explicit OK for exactly this plan. A changed answer means a new plan and a new preview.
4. On OK: `<tandoor> group-apply "<plan.json>" --confirm <code>` with the code from that preview. It moves the notes first, then merges, then adds the alias, and stops at the first failure. On a failure, say what was done and what failed, and offer to run `group-plan` again for the same group: a rerun continues without doubling a note.

A group the user skips or declines is never merged.

Entries that no recipe uses and that have no clean partner (a leftover such as `und Pfeffer`, or a broken unit) can be deleted instead of merged, because a merge would add an alias that changes later imports. Plan it with `<tandoor> group-plan "<report.json>" --kind food|unit --delete <id>[,<id>] -o "<plan.json>"`, never together with `--keep`. The script refuses entries that any ingredient or recipe still uses and foods that have child foods; preview, confirmation code and apply work as above. Say in the preview what goes with the entry: nutrition values, unit conversions, and aliases that stay and may create it again on a later import.

## Step 6: Summary after each batch

Say what happened in the batch: merged, renamed, aliases added, skipped, declined, failed. Offer to continue with the next 5 groups or to stop. Units go through the same steps with `--kind unit`; they have no notes to move.

## Step 7: Feedback

Use the contract's Step 5 (feedback and learnings), tag `[cc-chef:tandoor-food-cleanup]`. Qualifying observations are recurring cleanup preferences not already in context, such as a language's preparation words the script missed or a keep rule the user always overrides.
