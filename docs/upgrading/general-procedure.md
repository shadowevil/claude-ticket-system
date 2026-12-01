# 3. Upgrade to a newer release

*Sect. 3 of the upgrade guide, `../UPGRADING.md`: read its opening first, for `SRC`, `REPO`, `SCRATCH` and `CLI_DIR`. A bare "sect. N" here is that guide's sect. N, and its index names the file. `ADOPTING.md` is `../ADOPTING.md`, an index too.*

**From 1.5.0 on, on the maintainer's machine, use the viewer's one-click update instead (sect. 11);** this procedure is for copies before 1.5.0 (to the newest 1.5.x, follow sect. 10) and for copies without `update_source`.

This is the general procedure. For a copy on 1.0.0, follow sect. 4 instead: it adds the one-time steps of the move to config. Then go on to 1.2.0 with sect. 5. To 1.3.0, follow sect. 7: it moves your tags and tickets to numbered tags. From 1.3.0 to 1.3.1, follow this procedure with the 1.3.1 per-release note (`release-notes.md`).

**From a public clone.** The public repo publishes 1.3.1 and later, with release tags from `tickets-v1.3.1` on; older release trees are not published. `identify` still names an older copy's release (every manifest is published), so sect. 1 works as usual, but diff local changes against the clone's `payload/` (sect. 1). Then go straight to the clone's release:
- **1.3.0:** this procedure, with the clone as the release (step 2), and the per-release notes after 1.3.0.
- **1.2.0, 1.2.1 or 1.2.2:** sect. 7, with the clone's release in place of 1.3.0 (its step 2 takes the clone). Copy everything in the tool folder except `icons/`, and read the 1.2.1 and 1.2.2 notes and every note after 1.3.0.
- **1.0.0 or 1.1.0:** sect. 4 and 5 install 1.1.0's and 1.2.0's own files, which only the maintainer's source holds. Ask the maintainer for them (an issue, drafted for your user's OK) before you start.

Read the release's `CHANGELOG.md` entry first. It says whether the release is major, minor or patch, and lists any steps beyond these.

**The tool folder, in every release (B43): copy everything except `icons/`.** Your three icons are baked per project (`adapted`), and the release's say `XY`, so never copy `icons/`. Each per-release note (`release-notes.md`) names the files that actually changed, and copying just those is the other stated option. If you copied the folder whole by mistake, re-bake (step 6): `make_icons.py` redraws your `icon_text` and, from 1.2.0, your `icon_color`, both from `config.json`.

1. **File the upgrade.** Per the skill ("File on a peer project's board", step 6), file the release as a request on your board, and set it `in_progress` (a copy on 1.6.1 or later needs its goals first: `tickets.py goal add <id> "<title>" --step "<title>"`, then the status): on the maintainer's machine, the maintainer's announcement; elsewhere, the release you take from GitHub. The provenance line names `Ticket Master` either way, such as `Requested by Ticket Master (GitHub release <new>) on <YYYY-MM-DD>.`, because that is the name the optional hooks look for (the default of `config.json`'s `source_of_truth_session`). With the hooks installed, T2 then logs the copy as tied to it.
   **Check:** `python <CLI_DIR>/tickets.py list --active` shows it `in_progress`.
2. **Get the release.** With a clone, bring it to the new release (`git -C <SRC> pull`), and call `<SRC>/payload/` `PAYLOAD`. On the maintainer's machine (or in a clone, for 1.3.1 and later, if you prefer an export), export it:
   ```bash
   python <SRC>/tools/release.py export <new> <SCRATCH>/ts-<new>
   ```
   and call the export's `payload/` folder `PAYLOAD`. The export reads the release's tag, `tickets-v<new>`, so it works only once that tag exists.
   **Check:** `PAYLOAD/../VERSION` reads `<new>`.
3. **Back up** the files you will replace, the way your project requires.
   **Check:** your backup lists the tool folder, the schema, the rules doc and the skill.
4. **Stop the viewer:** `python <CLI_DIR>/serve.py --stop`.
   **Check:** it prints `stopped the ticket viewer (pid N)`, or that nothing was recorded.
5. **Replace the tool folder, except `icons/`:** copy every file and folder of `PAYLOAD/src/tools/tickets/` except `icons/` (`lib/` included) over `REPO/<CLI_DIR>/`, or just the files the release's per-release note names. Delete any file the release removed; its changelog lists them. Nothing is edited after the copy: `config.json` carries your values.
   **Check:** `REPO/<CLI_DIR>/lib/marked/marked.umd.min.js` exists, and `icons/` is unchanged (`git status` shows nothing under it).
6. **Icons: leave them, unless the release's note says to re-bake.** Step 5 kept yours. Re-bake with `python <CLI_DIR>/make_icons.py` only when the note says the drawing or the colour logic changed (1.1.0, 1.2.0), when you changed `icon_text` or `icon_color`, or when you copied `icons/` by mistake and have the release's `XY` icons. `make_icons.py` takes both values from `config.json`: your `icon_text` (by default the id prefix without its hyphen) and, from 1.2.0, your `icon_color` (by default `#007acc`). Icons that were made any other way are not restored: take them from your backup.
   **Check:** nothing changed under `icons/`, or three `wrote icons/...` lines with your icon text (and, from 1.2.0, your colour).
7. **Merge the schema and the rules doc:**
   - Your `ticket.schema.json` keeps your enums. Take any other change the changelog lists.
   - Your `tickets.md` keeps your project text. From a release that ships `release.py merge-doc` (B61), merge it with one command and review the diff:
     ```bash
     python <SRC>/tools/release.py export <old> <SCRATCH>/ts-<old>
     python <SRC>/tools/release.py merge-doc PAYLOAD/dot-claude/docs/tickets.md <REPO>/.claude/docs/tickets.md --base <SCRATCH>/ts-<old>/payload/dot-claude/docs/tickets.md --out <SCRATCH>/tickets.md
     ```
     `<old>` is the release you run now (your skill's version row); `--base` is its rules doc, the one your doc was ported from. With a clone, `git -C <SRC> show tickets-v<old>:payload/dot-claude/docs/tickets.md` gives the same file. `--out` must be a new file: the command refuses to write over any of its inputs.
     **The base is the release your copy runs now**, never the one before the new release: a 1.3.x copy upgrading to 1.4.2 uses `--base` from its own 1.3.x export. A wrong base makes the release's older changes look like yours, or yours like the release's.
     It is a three-way merge (diff3, from 1.4.2), line hunk by line hunk, of your doc and the new release's doc against the base:
     - first the values (`<NAME>`, `<PREFIX>`, `<FIRST>`, `<PORT>`, `<CLI_DIR>`, `<REPO>`, `<SCRATCH>`) are filled into the release's and the base's text, from `--set NAME=value`, then your `config.json` (found from the doc's place, or `--config`), then what your doc shows, then (`<REPO>` only) where your doc sits;
     - a free-text placeholder (`<AREAS>`, `<AUTHORS>`, `<NEIGHBOURS: ...>`, `<DESIGN_DOC: ...>`, `<PEER>`, ...) is filled with the text you wrote in its place where a line around it shows it. Where you rewrote such a line and the release changed nothing on it but the placeholder itself (the same line with the placeholder, or its old wording, swapped), your line is kept; any other release change around it, or a placeholder line the release added next to your edit, is a conflict;
     - the content of a `<!-- project:begin <name> -->` ... `<!-- project:end <name> -->` pair the release also has is yours; a pair only you have is your text like any other. The porting note between `template:begin`/`end` is dropped;
     - then each hunk: text only you changed (an edit, an added line, a deleted line) is yours; text only the release changed is the release's; a change you both made alike is taken once; **text you both changed differently, or changed next to each other, is a conflict block** with both versions. Lines of the two sides are never mixed inside a hunk.

     A conflict block in the merged doc looks like this:
     ```text
     <<<<<<< project
     your lines
     ||||||| base 1.4.0
     the base release's lines, with your values
     =======
     the new release's lines, with your values
     >>>>>>> release 1.4.2
     ```
     Resolve each one by hand: write the text you want (often the release's lines with your addition put back, or yours with the release's new rule added), then delete the four marker lines and the base lines. Either side may be empty: an empty project side means you deleted that text and the release changed it. A line of yours that should survive every upgrade belongs inside a `project:begin`/`end` pair of your own.

     It prints each value and where it came from, `NOTE` lines (what it filled, your blocks it kept, how many changes of yours it kept and of the release's it took), and `LOOK` lines: each conflict with its merged line numbers and your and the release's line numbers, a value with no source, a free-text place the release brought in that has no text of yours, a changed template note.
     **Stale versions (B70).** It also checks the text of yours it keeps for `x.y.z` versions other than the release's: a LOOK for each line naming the `--base` release (an intro still saying "we run its release 1.3.0"), a NOTE for any other version. Lines that are the release's own text, versions right after other software's name ("Python 3.13.1") and longer dotted numbers (an IP address) are skipped. The release's version is the `VERSION` file of the export its doc sits in; for a doc outside an export give `--release-version <x.y.z>`, else a NOTE says the check was skipped. Text inside a conflict block is checked by `--check-resolved` below, once you have resolved it.
     **Exit 0 means no conflicts and no LOOK.** No line of yours is dropped: each is in the merged doc, or is the base's own text that the release changed. Every release change is taken, except where the release changed nothing but a placeholder itself on a line you rewrote: there your line stands. Exit 2 means at least one LOOK; your lines are kept then too, inside the conflict blocks. Exit 1 is an error, and nothing is written: **no `--base`** (it is required: `give --base <the rules doc of the release you run now>`), an unbalanced marker, conflict marker lines (`<<<<<<<`, `|||||||`, `>>>>>>>`) left in your doc from an earlier merge, `--out` naming an input, no `--out` (and no `--check-resolved`), a `--release-version` that is not `x.y.z`, or `--check-resolved` naming your doc itself.
     **What to expect.** Where you left the release's text alone, you get the release's changes. Where you rewrote or added lines next to text the release changed, expect a conflict there; that is the merge refusing to guess, not a fault. A doc you reworked heavily gets several.
     Diff `<SCRATCH>/tickets.md` against your doc, resolve every conflict, then copy the file over your doc. A heading you renumbered counts as a line you changed: your number is kept unless the release changed that heading too.
     **Check the resolution before copying it over (B70).** Taking your side of a conflict can drop a release rule. Run the same command with `--check-resolved <SCRATCH>/tickets.md` in place of `--out`: it redoes the merge in memory, writes nothing, and LOOKs at conflict marker lines left in the resolved doc, at each conflict's release lines the resolved doc no longer holds (listed under the conflict's number and release lines), and at stale versions in its text, as above. Exit 0 means none; exit 2 means read each LOOK and confirm the line was meant to go, or put it back.

     ```bash
     python <SRC>/tools/release.py merge-doc PAYLOAD/dot-claude/docs/tickets.md <REPO>/.claude/docs/tickets.md --base <SCRATCH>/ts-<old>/payload/dot-claude/docs/tickets.md --check-resolved <SCRATCH>/tickets.md
     ```
     **`<REPO>`:** it is read off your doc or taken from where the doc sits. If a LOOK says it has no value, or a NOTE shows a scratch path (you merged a copy outside `<REPO>/.claude/docs/`), run it again with `--set REPO=<the absolute repository path>`.
     Without `merge-doc` (a release before it), take the rule changes the changelog lists by hand.

   **Check:** `python <CLI_DIR>/tickets.py validate` passes on your existing tickets; the merged doc holds no `<<<<<<<`, `|||||||`, `=======` or `>>>>>>>` line; and `merge-doc` run again on the installed doc, with the new release's doc as `--base` too, exits 0 and writes a file identical to it. Before copying the resolved doc over yours, `merge-doc --check-resolved` on it exited 0, or you confirmed each of its LOOKs.
8. **The skill:**
   - Take `PAYLOAD/dot-claude/skills/tickets/SKILL.md`.
   - Put your Settings rows back in, and set the version row to `<new>`.
   - **Replace a scratch row that points at a temp folder** rather than keep it (B54): if your "Scratch for body files" row names the harness's scratchpad or a system temp folder (`AppData\Local\Temp`, `%TEMP%`, `/tmp`), set it to the release's wording, `.claude/scratch/<role>/<task>/` inside the project, git-ignored. Change your rules doc's `<SCRATCH>` wording and any CLI example that names the temp folder to match, and make sure `.gitignore` has `.claude/scratch/` (`ADOPTING.md` step 9).
   - Have a separate read-only agent review it.
   - Install it only after a pass.

   **Check:** the review passed.
9. **The hooks,** if you installed them: sect. 6.
10. **Verify:**
    - `python <CLI_DIR>/tickets.py validate` passes;
    - start the viewer again (`python -u <CLI_DIR>/serve.py --foreground` as a background task), and `/api/health` answers with your marker;
    - the page shows your tickets under the same title as before;
    - run `identify` again: the new release's block shows every product file matching, the icons `adapted` (`yours: adapted per project, not compared`), and the skill `settings-only`.
11. **Commit** in your repo, the way your project does.
12. **Tell the maintainer** the version you now run, and close the upgrade ticket on that evidence (from 1.6.1, `done` is refused until every step is done: `tickets.py step done <id> G1 S1`). If a step failed, say which, and what you saw.
