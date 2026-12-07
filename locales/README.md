# Translation preparation / Příprava překladů

These dictionaries are **drafts only**. They are not imported by the website and must not be added to the language selector until complete and reviewed. Existing five languages and runtime remain unchanged.

- `drafts/en.reference.json`: snapshot of the English strings from the central and page-specific JS dictionaries, plus the 89 source descriptions and planned footer notice.
- `drafts/zh-CN.json`, `ru.json`, `ja.json`, `ar.json`: draft dictionaries, structurally identical to the reference. A JSON `null` explicitly means not translated yet. Non-null translations are machine-assisted drafts; no native-speaker review has been performed. Technical URL fields are copied unchanged.
- `drafts/manifest.json`: reference revision, direction, activation status and coverage. Arabic uses RTL when integrated.

## Terminology and completion

Preserve product names, IPA/DEB, URLs, file extensions, error codes, version requirements, placeholders such as `{tool}`, `{n}`, `{sources}`, and array order. Use standard Arabic, simplified Chinese, Japanese and Russian. Never fill missing strings with English merely to mark them complete. Keep catalog descriptions keyed by the original source ID. Reconcile this snapshot with the live registry and runtime strings before activation; audit inline HTML, other dynamic strings and page metadata separately. Complete source descriptions, longer guides, legal text and remaining UI strings before launch. The footer notice and translation-report link should be shown only in the footer, not in language settings. No translation API or new runtime dependencies are required.

## Current coverage

| Locale | Translated text | Missing text | Unchanged technical URL fields |
| --- | ---: | ---: | ---: |
| zh-CN | 371 | 504 | 5 |
| ru | 371 | 504 | 5 |
| ja | 371 | 504 | 5 |
| ar | 371 | 504 | 5 |
