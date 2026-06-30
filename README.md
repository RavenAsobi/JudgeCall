# Judge Call

Judge Call is a native Android, fully offline reference app for authorized Flesh and Blood Comprehensive Rules, Tournament Rules and Policy, Procedure and Penalty Guide, Rules Updates, Release Notes, and Errata Bulletins. It contains no network search, AI Q&A, API key, or OpenAI integration.

- Package: `com.ravenasobi.judgecall`
- Stack: Kotlin, Jetpack Compose Material 3, MVVM, Room, SQLite FTS, kotlinx.serialization
- Requirements: Android 8.0 (API 26) or later; target SDK 36

Judge Call is an unofficial reference tool. Official LSS documents and tournament officials’ rulings prevail.

## Branding and source documents

Place the maintainer logo at `branding/logo.png` and the FAB token artwork at `branding/POWER.png`, `DEFENSE.png`, `HEALTH.png`, `INTERLLECT.png`, and `RESOURCE.png`, then run `python tools/generate_icons.py`. Document tokens `{p}`, `{d}`, `{h}`, `{i}`, and `{r}` render using those files.

Add authorized `.txt` or `.md` rules under `source_docs/rules/`, Release Notes under `source_docs/release_notes/`, and Errata Bulletins under `source_docs/errata_bulletins/`. Preserve source titles, versions, section numbers, and official URLs. The app never invents missing reference material.

Build the deterministic corpus with:

```powershell
python tools/build_corpus.py
```

The builder detects text and Markdown automatically, extracts headings and rule section identifiers, and generates `app/src/main/assets/corpus.json`. Each chunk contains the original `content`, `contentFormat`, Markdown-cleaned `plainTextContent`, and `searchableText`. It reports totals by source type and format after each run.

## Search and Markdown

Search uses a safe parameter-bound FTS query for broad recall, followed by `SearchRanker` field-aware scoring. Qualified document/section matches rank first, followed by exact and prefix section matches, title, heading, full phrase, all-token, and partial-token matches. FTS5 `bm25` order contributes a small tie-break bonus and never decides the result alone. Rule-number queries use `sectionId` directly instead of relying only on FTS.

Markdown files are rendered by a native Compose renderer in detail pages. It supports headings, bold, italic, unordered and ordered lists, block quotes, inline code, fenced code blocks, links, and FAB inline token icons. This avoids a WebView or network dependency, follows Material colors in dark mode, and preserves navigation and selectable code. Search snippets use cleaned plain text; `.txt` sources retain normal text rendering.

Room schema version 2 adds the format/plain/search fields. `MIGRATION_1_2` preserves existing chunks, marks `.md` sources, and safely seeds the new text fields. A changed bundled corpus hash then performs the normal transactional refresh and FTS rebuild; no destructive migration is used.

## Test, build, and install

```powershell
python tools/generate_icons.py
python tools/build_corpus.py
python -m unittest discover -s tools/tests
./gradlew clean
./gradlew test
./gradlew :app:assembleDebug
```

The Gradle APK is at `app/build/outputs/apk/debug/app-debug.apk`. The project also copies the deliverable to `outputs/judge-call-debug.apk`.

Install on a connected device with:

```powershell
adb install -r outputs/judge-call-debug.apk
```

The repository and query parser are tested against section IDs, qualified CR/TRP/PPG lookups, phrases, hyphenated terms, Markdown data, ranking precedence, and punctuation-only or otherwise dangerous inputs.
