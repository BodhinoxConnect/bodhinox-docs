# Languages

**Status:** Finished and merged
**Pull request:** [#248](https://github.com/BodhinoxConnect/bodhinox_chat/pull/248), merged 2026-12-22 as `071258e7`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| fix-o | Language catch-up | M | Done | [#258](https://github.com/BodhinoxConnect/bodhinox_chat/pull/258) `9a469c57` |
| lang | Indian languages in the app | L | Done | [#248](https://github.com/BodhinoxConnect/bodhinox_chat/pull/248) `071258e7` |

## What was built

### fix-o: Language catch-up

### lang: Indian languages in the app
- **Closes:** the owner's request of 22 December: "need telugu, tamil, kannada, malayalam, major Indian languages should add in the app". Hindi is already complete and on.
- **Built:** - `src/lib/i18n/locales.ts`: `ALL_LOCALES = [...APP_LOCALES, 'hi', 'te', 'ta', 'kn', 'ml', 'mr', 'bn', 'gu', 'pa', 'ar', 'de', 'fr', 'zh']` (this is the picker order). `LOCALE_META` font union gains `telugu, tamil, kannada, malayalam, bengali, gujarati, gurmukhi`; `mr` uses `devanagari`; all eight are `ltr`.
- **Switch:** the existing `APP_EXTRA_LOCALES` (server only, read at run time). Unchanged, nobody sees a new language.
