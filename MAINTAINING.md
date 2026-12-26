# Adding and updating units

Each unit is one file, `data/<unit>.json`. `tools/build.py` turns it into `scripts/<unit>.py` and
the table in README.md. Edit only the data. Python 3.9 or newer, nothing to install.

**This repo is public. Only note IDs and lecture names go in it:** no card text, slides, PDFs,
decks or extracted lecture text. Keep working files outside the repo.

## Data format

```json
{
 "title": "OSFM NSS Neuroanatomy",
 "tag_prefix": "JHU_RC_Sort::M1::OSFM::NSS::Neuroanatomy::",
 "updated": "2026-12-26",
 "source": "RC's set",
 "accuracy_note": "How the notes were matched, and what was not checked.",
 "lectures": {
  "01_Neuroanatomy_Overview": [1479351793884, 1479351805802]
 }
}
```

- **File name:** lowercase with underscores, such as `nss_neuroanatomy.json`. It names the script.
- **`tag_prefix`:** `JHU_RC_Sort::<Year>::<Block>::<Course>::<Unit>::`. It can't be the same as, or
  inside, another unit's, because each script clears everything under its own prefix.
- **`updated`:** the day the data last changed.
- **`accuracy_note`:** one line, shown in the README. Say how many notes were checked against
  slides and how many were not. Don't claim a check nobody did.
- **`lectures`:** names use letters, digits, `_` and `-`. Start with the two-digit lecture number so
  they sort. Leave out lectures with no notes, and don't renumber the rest.

## Add a unit

1. Create `data/<unit>.json`. Copy the IDs with code, never by retyping. If they are in an older
   script with a `LECTURES = {...}` block, this prints them as JSON without running the script:

   ```bash
   python3 -c 'import ast,json,sys; print(json.dumps(next(ast.literal_eval(n.value) for n in ast.parse(open(sys.argv[1], encoding="utf-8").read()).body if isinstance(n, ast.Assign) and n.targets[0].id == "LECTURES"), indent=1))' old_script.py
   ```

2. Build and check:

   ```bash
   python3 tools/build.py
   ```

   ```bash
   python3 tools/build.py --check
   ```

3. Compare the lecture and note counts in the README table with your source.
4. Run the new script in your own Anki (see [AGENTS.md](AGENTS.md)). Look at the counts, spot-check
   a few cards per lecture, then run it again to confirm the result is the same.
5. Read `git diff`, stage files by name (not `git add .`), and commit the data, script and README
   together.

## Update a unit

1. Edit the lectures in `data/<unit>.json`. Lectures can be renamed, added or removed: the script
   clears the unit's old tags before adding the new ones.
2. Change `updated`, and `accuracy_note` if its numbers changed.
3. Follow steps 2 to 5 above.

Don't change `tag_prefix` or rename the file once people have used it. The new script would not
clear tags under the old prefix, so they would have both sets. If you must, tell them to run the
old script's undo first.

## What `--check` catches

Invalid data, repeated IDs within a lecture, overlapping prefixes, scripts or a README table that
don't match the data, and scripts with no data file. It can't tell whether a card is in the right
lecture. The same note in two lectures is allowed.
