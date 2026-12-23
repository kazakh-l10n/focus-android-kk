# Focus for Android Kazakh translation review

`translation/` holds the Kazakh Android XML resource files (`strings.xml`) exported by Pontoon for Focus for Android (`kk/focus-for-android`). `source/` holds matching English files from Mozilla’s `android-l10n` main branch. Each directory preserves the Pontoon resource paths.

## Sync from Pontoon

Run from this directory with Python 3.10 or later. Downloads are public and use only the Python standard library. Install `requests` for uploads with `python -m pip install -r requirements.txt`.

```powershell
git status --short -- source translation
python download.py --sync
git diff --stat -- source translation
```

Preserve local work before syncing because changed downloads replace local copies. `--sync` fetches every resource listed for Kazakh Focus for Android and its matching English source directly from `mozilla-l10n/android-l10n`. It leaves byte-identical files untouched and reports obsolete files without deleting them. Check for failed downloads before committing the sync as the baseline for the next review.

Pass a resource path to sync just that file, or use `--no-source` to refresh only the Kazakh tree. Running `python download.py` without a mode fills in missing files.

## Review new and changed messages

1. Compare corresponding paths and entry keys (`<string name="...">` and `<plurals name="...">`) in `source/` and `translation/`. Check the whole scope under review, since an English key can be missing from a file that did not change in the latest sync.
2. Translate each English entry that has no Kazakh counterpart. Add it to the corresponding Kazakh file in source order and copy any XML comments that explain it. If an existing `<plurals>` entry is missing a quantity item, add it under the same name. Review entries whose English wording changed, and use Git history to check any reviewed wording that the sync replaced.
3. Follow the Kazakh style guide, glossary, and batch workflow in [AGENTS.md](AGENTS.md). Check the edited files for valid XML, matching keys, no duplicate names, and preserved placeholders, escapes, and markup. Run `git diff --check -- translation/`.
4. Commit the reviewed Kazakh changes separately from the sync. Use that review commit or the affected resource paths when uploading.

`python download.py --list` shows counts of pending suggestions in Pontoon. Use the Unreviewed filter to review them in the editor. [Pontoon’s Kazakh Focus for Android editor](https://pontoon.mozilla.org/kk/focus-for-android/)

Note: Focus for Android shares common strings with Android-Components, which live in the Firefox for Android Pontoon project (`../firefox-for-android-kk`).

## Upload reviewed translations

Run in the terminal where `PONTOON_PAT` is set. Pass one or more resource paths to upload the current working-tree copies. To select files added or modified anywhere under `translation/` since the sync, use `--base` with the sync commit. Add new files to Git so the comparison can see them.

```cmd
python upload.py mozilla-mobile/focus-android/app/src/main/res/values/strings.xml --dry-run
python upload.py mozilla-mobile/focus-android/app/src/main/res/values/strings.xml
python upload.py --base BASE_REV --dry-run
python upload.py --base BASE_REV
```

Use `--commit REV` to select translation files added or modified by one commit and upload the versions stored in that commit. Merge commits are compared with their first parent. Include resource paths to upload only those files from the selected commit.

```cmd
python upload.py --commit REV --dry-run
python upload.py --commit REV
```

The script uploads the complete contents of each selected file. Pontoon requires translator rights and either replaces the current approved translation or approves a matching suggestion. This includes entries that changed in Pontoon after the local export. Each response reports updated entries, unchanged entries, and unknown keys. If Pontoon reports an unknown key, check the resource path and key against the current Pontoon resource before retrying.

The script appends one JSON record per upload attempt to `pontoon-upload.jsonl`, including the resource, UTC timestamp, HTTP status, and Pontoon's JSON response when available. For failed uploads or unexpected responses, it also shows and logs up to 4,096 characters of the response body, the content type, and any request IDs it receives. Git ignores the log, and dry runs leave it alone.

If an upload stops, find the failed resource in the terminal output or the log. Reuse the same selection with `--resume-from` to retry that file and continue through the remaining files.

```cmd
python upload.py --base BASE_REV --resume-from mozilla-mobile/focus-android/app/src/main/res/values/strings.xml
```

[REST API and authentication](https://pontoon.mozilla.org/docs/dev/api/) · [Downloading translations](https://pontoon.mozilla.org/docs/localizer/translate/) · [Mozilla’s Android l10n repository](https://github.com/mozilla-l10n/android-l10n)
