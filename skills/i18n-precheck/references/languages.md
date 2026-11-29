# Language axis: Source notes and Target traits

Do not maintain N×M language-pair checklists. Instead, combine:
1. **Source notes** (assumptions baked into the source codebase), and
2. **Target traits** (requirements of each target language, merged when shipping to multiple locales).

---

## Quick mapping: target language -> traits

| Target locale(s) | Traits to activate |
|---|---|
| `ja` (Japanese) | `no-space-cjk`, `counters-particles` |
| `zh-Hans`, `zh-Hant` (Chinese) | `no-space-cjk`, `counters-particles` |
| `ko` (Korean) | `counters-particles` (+ check Korean font / word-level wrap) |
| `en` (English) | `text-expansion`, `plural-gender` |
| `fr`, `de`, `es`, `it`, `pt`, `pl`, `ru` (EFIGS / European) | `text-expansion`, `plural-gender` |
| `ar`, `he` (Arabic / Hebrew) | `plural-gender`, `rtl` |

When targeting multiple languages (e.g., `ja -> en, de, zh-Hans`), take the **union** of their traits.

---

## Axis 1: Source language notes

### `source: ja` (Japanese source -> overseas)

Japanese has no grammatical plural, no articles, and no grammatical gender, and uses fixed-width characters with no word spaces. Codebases written in Japanese first tend to have these blind spots:

- **Missing plural / gender / article plumbing (Blocker):** Because `"{Count}個の{Item}"` works for any number in Japanese, the code rarely uses CLDR plural rules or gender selectors. Flag formatted strings that embed a count + noun or an item name without a message-format plural/gender mechanism when targeting `plural-gender` languages.
- **Hardcoded Japanese strings (High):** Grep directly for Japanese characters in string literals (ignoring comments and logs) — this has much higher precision than English regexes:
  ```
  rg -n '"[^"]*[\p{Hiragana}\p{Katakana}\p{Han}][^"]*"' -g '*.{cs,cpp,h,gd,ts,tsx,js,jsx,py,lua}' . | rg -v 'Debug\.Log|UE_LOG|console\.|print\('
  ```
- **Manual line breaks (`\n`) and full-width spacing (Medium):** Japanese scripts often insert hard `\n` breaks or full-width spaces (`　`) to align text inside a box. These break word wrapping and layout in Latin/European scripts.
  ```
  rg -n '　|\\n' -g '*.{csv,json,po,yarn,ink,cs,gd}' .
  ```
- **Japanese-specific layout & text effects (Medium / Human check):** Look for vertical text components (縦書き), ruby/furigana markup (`<ruby>`, custom TMP tags), and character-count-based typewriter or truncation logic (`Substring(0, n)`, `maxVisibleCharacters` with fixed timing) that assumes Japanese character density.

### `source: en` (English source -> other languages)

- **Hand-rolled English plurals (Blocker):** `count == 1 ? "" : "s"` or `"(s)"` assumes English's two-category (`one`/`other`) rule and breaks both languages with more plural categories (Russian, Arabic) and languages with counters (`ja`, `zh`).
- **Space-dependent wrapping (Medium):** Default word wrap assumes spaces between words, which breaks `no-space-cjk` targets.
- **Hardcoded English UI strings (High):** Use the UI setter patterns in `references/checks.md` (check 4).

### `source: zh` (Chinese source -> `ja`, `ko`, and overseas)

Chinese has no grammatical plural, no articles, no grammatical gender, and no case particles, and uses fixed-width characters with no word spaces. Codebases written in Chinese first tend to have these blind spots:

- **Counters and units built in code (Blocker):** Patterns like `count + "个" + item`, `"获得" + name + "x" + count`, or `(n / 10000) + "万"` hardcode a Chinese counter or number unit. Counters differ by language and noun, `ja` writes `億` where Chinese writes `亿`, `ko` uses `만` / `억`, and `en` uses K / M / B. Keep the whole sentence in the string table and format large numbers through a locale-aware formatter.
- **Name-first templates with no particle handling (Blocker for `ko`):** Chinese attaches nothing to a name, so templates like `{name}加入了队伍` are common. In Korean the same sentence needs `이/가` chosen by the final consonant of `{name}`. See `counters-particles` below.
- **Hardcoded Chinese strings (High):** Grep for Han characters in string literals (ignoring comments and logs). In a Chinese-source project this has much higher precision than English regexes:
  ```
  rg -n '"[^"]*\p{Han}[^"]*"' -g '*.{cs,cpp,h,gd,ts,tsx,js,jsx,py,lua}' . | rg -v 'Debug\.Log|UE_LOG|console\.|print\('
  ```
- **Full-width punctuation and formats in code (Medium):** Labels joined with `"："`, code that splits or detects sentence ends on `，` / `。`, and hardcoded `年` / `月` / `日` date formats all assume Chinese conventions (`ko` writes `2026년 11월 28일`; `en` and EFIGS use `: ` and locale date formats).
  ```
  rg -n '"[：，。]"|"[年月日]"|\}[年月日]' -g '*.{cs,cpp,h,gd,ts,tsx,js,jsx,py,lua}' .
  ```
- **Chinese default font (Medium / High):** The default or first-fallback font is usually a Simplified Chinese font, often subset to GB2312 or a commercial font to save size. Subsets and many commercial Chinese fonts lack kana and Hangul, and a full SC font shows Chinese glyph shapes to Japanese players. Check font coverage and fallback order for every CJK target (see `no-space-cjk`).
- **Character-level wrapping and truncation (Medium):** Chinese-first projects often enable per-character wrapping and truncate by character count (`Substring(0, n) + "…"`). This splits Korean words (eojeol) and Latin words mid-word, and character-count limits set for Chinese are usually too tight for other languages.

### Other source languages

Apply the core checks in `references/checks.md`, check for hardcoded literals in the source script, and note any source-language assumptions (fixed word order, manual line breaks, missing plural/gender plumbing).

---

## Axis 2: Target traits

### `no-space-cjk` (`ja`, `zh-Hans`, `zh-Hant`)

- **Locale-specific fonts (Medium / High):** A font without CJK glyphs renders boxes ("tofu"). A single pan-CJK font shows wrong regional glyph shapes (e.g., Chinese forms of `直`, `骨`, `令`, `角`, `刃` to Japanese players, or vice versa). Each CJK locale needs its own font asset or locale-ordered fallback chain (e.g., `Noto Sans JP` before `SC`/`TC`/`KR` for `ja`; `Noto Sans SC` first for `zh-Hans`; `Noto Sans TC` first for `zh-Hant`). Check font licenses (Noto is OFL; many commercial CJK fonts require game distribution licenses).
- **Line breaking & kinsoku (Medium):** Space-only word wrap never breaks or overflows; naive character wrap puts closing punctuation (`。`, `、`, `」`, `，`) at the start of a line. Use Unicode/ICU line breaking (UAX #14) with kinsoku rules (Unity TMP `Line Breaking for Asian Languages`, Unreal ICU `AutoWrapText`, Godot `AUTOWRAP_WORD_SMART`, CSS `line-break: strict`), or explicitly support U+200B zero-width space and document the rule for translators.
- **Glyph width & IME (Human check):** CJK glyphs are wider than Latin; fixed-width UI can clip vertically or horizontally. Text input fields must support IME composition.

### `text-expansion` (`en`, `fr`, `de`, `es`, `it`, `pt`, `pl`, `ru`, ...)

- **UI expansion (Medium / Human check):** Translating from Japanese (or concise English) into English or European languages expands text by **1.5x to 2.5x** (German, French, Russian, and Spanish expand the most; e.g., `攻撃` -> `Attack` / `Angreifen`). Flag fixed-width buttons, single-line HUD labels without auto-sizing/ellipsis, and tight tables.
- **Word-boundary line breaking (Medium):** The opposite of `no-space-cjk`. If a Japanese-first project set `ARBITRARY` (Godot), `AllowPerCharacterWrapping` (Unreal), or CSS `word-break: break-all`, Latin words will split mid-word. Ensure word-boundary wrapping is active for Latin/Cyrillic locales.
- **Diacritics & Cyrillic glyphs (Medium):** A Japanese-focused font often covers basic ASCII only and misses accented Latin (`é`, `ü`, `ß`, `ñ`, `ç`, `ł`) or Cyrillic characters. Verify glyph coverage for every target locale.
- **Number, date, and currency formatting (Human check):** Hardcoded `YYYY/MM/DD`, `¥`, or comma/decimal separators (`1,000.5` vs `1.000,5`) need locale-aware formatting.

### `plural-gender` (`en`, EFIGS, `ru`, `ar`, ...)

- **CLDR plural categories (Blocker):** English has 2 (`one`, `other`), Russian/Polish have 3–4, Arabic has 6 (`zero`, `one`, `two`, `few`, `many`, `other`). Sentences with counts must go through CLDR plural rules (Unity Smart Format `{count:plural:...}`, Unreal `{Count}|plural(...)`, Godot `tr_n()`, ICU MessageFormat / `ngettext`), not string concatenation or `if (count == 1)`.
- **Grammatical gender & agreement (Blocker / High):** In French, German, Spanish, Italian, Russian, etc., adjectives, articles, and past participles change with the gender of the noun or character (`{Player}`, `{Item}`). Strings like `"{Item} is ready"` or `"Welcome, {Name}"` may need gender/select formatting (`|gender(...)` in Unreal, ICU `select`).

### `counters-particles` (`ja`, `zh`, `ko`)

- **Counters (`ja`, `zh`) (Blocker if built in code):** CLDR has only `other`, but counted nouns require a noun-specific counter (e.g., Japanese `剣 3 本` vs `ポーション 3 個`; Chinese `3 把剑` vs `3 瓶药水`). Keep the full sentence in the string table and record counters in the variables sheet (`lockit-check`).
- **Postposition particles (`ko`) (Blocker if built in code):** Korean particles (`은/는`, `이/가`, `을/를`, `과/와`) change depending on whether the preceding variable ends in a final consonant (batchim). Code or formatting helpers must handle batchim selection when inserting dynamic names (`{Name}`), or the sentence structure must avoid bare variable + particle concatenation.

### `rtl` (`ar`, `he`)

- **BiDi & RTL layout (High / Medium):** Check whether the engine's text shaper supports right-to-left rendering and Arabic contextual letter shaping (Unity TMP RTL / RTLTMPro, Unreal Slate BiDi, Godot `TextServerAdvanced` + `layout_direction`, CSS `dir="rtl"` and logical properties `margin-inline-start`).
- **UI mirroring (Human check):** Progress bars, directional icons, dialogue alignment, and mixed LTR/RTL strings (numbers, Latin proper nouns inside Arabic) need explicit verification.
