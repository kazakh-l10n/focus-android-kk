# Focus for Android Kazakh translation review

## Compare and translate

- Edit Kazakh resources in `translation/` in place. Match each resource to the same relative path in `source/` and read the English XML comments.
- Compare entry keys across the requested scope, including files untouched by the latest sync. Parse Android XML (`strings.xml`) with Python's `xml.etree.ElementTree`, checking `<string name="...">`, `<plurals name="...">` (and their `<item quantity="...">` children), and skipping entries marked `translatable="false"`.
- Translate source-only entries into Kazakh. Insert each entry with its relevant source comments beside the corresponding entries in English source order. If the entire Kazakh file is absent, check whether the path belongs to the Pontoon catalog and whether the download succeeded before creating the localized file. Flag any catalog mismatch or obsolete resource for review.
- For an existing key, review changes in English meaning and add any missing `<item>` quantity in `<plurals>`. When a sync reverts a reviewed translation, compare the previous wording with the current English entry before restoring it. Leave unrelated translations intact.
- Work in batches of 50 entries, ordered by relative path and then English source order. Count each `<string>` or `<plurals>` entry once.

## Style and verification

- Follow `../translate/data/locales/kk/rules.md` and `../translate/data/locales/kk/glossary.po`. Use «Интернет» for “Internet”, «веб» for the Web, «мәселелерді шешу» for general troubleshooting, «адрес» for “address”, «курсор» for “cursor”, and «қол жеткізу» for the verb “access”. Use «өшіру» for “remove” and «сөндіру» for “disable”.
- Preserve `name` attributes, `quantity` values, format placeholders (`%s`, `%d`, `%1$s`, `%2$d`, etc.), inline markup and `<xliff:g>` tags, Android XML escapes (`\'`, `\"`, `\n`, `&amp;`, `&lt;`, `&gt;`), and significant line breaks. Keep UTF-8 and LF line endings.
- Parse the edited XML files to confirm well-formedness and a `<resources>` root element. Verify inserted entries have matching keys, required placeholders, and no duplicate `name` attributes, and run `git diff --check -- translation/`. Report any remaining missing entries and the last entry reviewed when work is incomplete.
