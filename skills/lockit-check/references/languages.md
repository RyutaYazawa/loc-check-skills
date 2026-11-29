# Language axis: Source notes and Target traits

Do not maintain N×M language-pair checklists. Instead, combine:
1. **Source notes** (context that tends to be missing when writing in the source language), and
2. **Target traits** (context required by each target language, merged when shipping to multiple locales).

---

## Quick mapping: target language -> traits

| Target locale(s) | Traits to activate |
|---|---|
| `ja` (Japanese) | `register-heavy`, `counters-particles`, `no-space-cjk` |
| `zh-Hans`, `zh-Hant` (Chinese) | `counters-particles`, `no-space-cjk` |
| `ko` (Korean) | `register-heavy`, `counters-particles` |
| `en` (English) | `text-expansion`, `plural-gender` |
| `fr`, `de`, `es`, `it`, `pt`, `pl`, `ru` (EFIGS / European) | `text-expansion`, `plural-gender`, `register-heavy` (for T/V formality: `tu`/`vous`, `du`/`Sie`, etc.) |
| `ar`, `he` (Arabic / Hebrew) | `plural-gender`, `rtl` |

When targeting multiple languages (e.g., `ja -> en, de, zh-Hans`), take the **union** of their traits.

---

## Axis 1: Source language notes

### `source: ja` (Japanese source -> overseas)

- **Omitted subjects and objects (High):** Japanese routinely omits subjects and objects ("好きだよ", "壊れた", "行ったよ"). English and European languages require explicit subjects/objects ("I/he/she", "you/it/them"). `speaker`, `listener`, and `scene` / `notes` are essential so the translator does not guess who did what to whom.
- **Pronouns, sentence endings, and dialects cannot be translated literally (High):** First-person pronouns (`俺`/`僕`/`私`/`わし`) and endings (`〜だぜ`/`〜ですわ`) carry personality, age, and social standing that have no 1:1 equivalent in English or EFIGS. The character voice sheet must describe **personality, age, social role, and relationships** (not just copy the Japanese catchphrase) so translators can build an equivalent voice.
- **Official romanization & wordplay in glossary (Medium / Info):** Instead of katakana readings, overseas translators need the **decided English/romanized spelling** for proper nouns, plus notes on whether a kanji name, pun, or ateji should be **transliterated** or **localized for meaning**.
- **Manual `\n` and Japanese character-count limits (Medium):** Hard `\n` line breaks embedded in Japanese dialogue break word wrapping in Latin scripts. A `max_length` measured in Japanese characters is misleading for `text-expansion` targets unless the unit (characters vs. pixel width vs. lines) is stated.

### `source: en` (English source -> other languages)

- **Hidden speaker, listener, and politeness (High for `register-heavy` targets):** English "You" and "Got it." hide age, gender, and formality. Without `speaker`, `listener`, and `scene`, Japanese/Korean/EFIGS translators must guess verb endings, pronouns, and T/V politeness.
- **Pronunciation / reading of proper nouns (Info for `ja`):** A glossary column with the decided reading of names reduces katakana variation, especially for fantasy names whose spelling omits short vowels.

### `source: zh` (Chinese source -> `ja`, `ko`, and overseas)

Chinese marks politeness mostly with a few words rather than grammar, marks aspect rather than tense, and drops subjects freely in dialogue. Lockits written in Chinese first tend to leave these gaps:

- **Omitted subjects and generic pronouns (High):** Dialogue often drops the subject or object ("吃了吗", "走了", "交给我"). `他` is also used when gender is unknown, and `他们` for mixed groups. `speaker`, `listener`, and `scene` / `notes` are needed so the translator does not guess who did what, or the gender of a character referred to only by pronoun.
- **Register is lexical, not grammatical (High for `register-heavy` targets):** Apart from `您`, a few set phrases, and titles, a polite line and a casual line use the same grammar, and `你` says nothing about the relationship. Japanese and Korean translators must choose a speech level (敬語 / 반말, 존댓말) for every speaker -> listener pair. The character voice sheet needs **how each main character addresses each other main character**, not only their personality.
- **Address terms and titles (Medium):** Kinship, sect, and rank terms (`师兄`, `师父`, `前辈`, `道友`, `大人`, `殿下`) carry relationship and register. The glossary should record the decided rendering per target language (e.g., `ja` 兄弟子 / 師匠, `ko` 사형 / 사부, or a romanized form) so it stays consistent across translators.
- **Names: reading vs. transliteration (Medium):** Chinese names can be rendered into `ja` as on'yomi kanji (with simplified characters converted, e.g., `剑` -> `剣`, `龙` -> `竜`/`龍`) or as pinyin-based katakana, and into `ko` as Sino-Korean readings (`장삼`) or pinyin-based Hangul. Both are common in games. The glossary should state the decided convention and the decided form of each proper noun per target language.
- **Aspect, not tense (Medium):** `了`, `过`, and `在` mark aspect, and many lines carry no time marker at all. Flashbacks, prophecies, quest logs, and item lore need a `scene` or `notes` entry stating when the events take place, so tense can be chosen for `ja` and `plural-gender` targets.
- **Idioms, wordplay, and slang (Medium / Info):** Four-character idioms (成语), two-part allegorical sayings (歇后语), homophone puns (谐音梗), and internet slang should be flagged in `notes` with the intended meaning and whether to keep the flavor or localize for meaning.
- **Character-count limits (Medium):** Chinese is among the densest scripts, so a limit measured in Chinese characters is usually too tight for `ja`, `ko`, and `text-expansion` targets. State the unit (characters vs. pixel width vs. lines) and the actual box constraint.
- **Simplified and Traditional (Info):** If the source is `zh-Hans` and `zh-Hant` is also a target, character conversion (e.g., OpenCC) is not a full localization: vocabulary differs by region (`软件` / `軟體`, `视频` / `影片`). Treat `zh-Hant` as its own target in the lockit.

### Other source languages

Apply the core checks in `references/checks.md`, and flag any source-specific ambiguities (dropped pronouns, idioms, untranslatable wordplay) that need a `notes` column or glossary entry.

---

## Axis 2: Target traits

### `register-heavy` (`ja`, `ko`, and EFIGS T/V formality)

- **Speaker & listener columns (High):** Required on dialogue rows to choose first/second-person pronouns, verb endings, honorifics (`ja`, `ko`), or formal/informal second person (`tu`/`vous`, `du`/`Sie`, `tú`/`usted`).
- **Character voice sheet (High):** Must cover how each main character speaks and **how they address each other main character** (relationship matrix or pairwise notes).
- **Shared lines (Medium / High):** One line spoken by a group (`guard`, `villager`) or addressed to different listeners needs either a neutral-register note or per-gender/per-register variants.

### `plural-gender` (`en`, EFIGS, `ru`, `ar`, ...)

- **Variables sheet needs grammatical metadata (Medium / High):** For every placeholder, list example values plus **singular/plural**, **countable/uncountable**, **grammatical gender** (for EFIGS/Russian/Arabic agreement), and **capitalization** (whether it can start a sentence).
- **Shared lines & player gender (Medium):** Lines referring to the player or spoken by mixed-gender NPCs may need gender variants in French, German, Spanish, Polish, Russian, or Arabic (adjectives and past participles inflect for speaker or listener gender).

### `counters-particles` (`ja`, `zh`, `ko`)

- **Counters (`ja`, `zh`) (Medium):** For countable item placeholders (`{Count} {Item}`), the variables sheet should list example values and the counter word (`本`, `個`, `枚`, etc.) or confirm that full sentences are localized rather than assembled from fragments.
- **Particles (`ko`) (Medium):** Note which placeholders are dynamic names/nouns followed by Korean particles (`은/는`, `이/가`, `을/를`) so the pipeline/translator knows whether batchim-aware formatting is supported.

### `text-expansion` (`en`, `fr`, `de`, `es`, `it`, `pt`, `pl`, `ru`, ...)

- **Length limits & UI references (Medium):** Fixed-box UI strings need `max_length` calibrated for expanded Latin/Cyrillic text (or pixel width + line count) and UI screenshots. If the table only records Japanese character counts, flag it so the team states the actual box constraint.

### `no-space-cjk` (`ja`, `zh-Hans`, `zh-Hant`)

- **Glyph width & line-break rules (Medium):** Fixed UI boxes sized for English can clip wider CJK glyphs; include `max_length` and UI screenshots. Document which line-breaking rule the engine uses (auto ICU/kinsoku vs. translator-inserted U+200B vs. strict character limit) in the lockit README.

### `rtl` (`ar`, `he`)

- **UI references & mixed-direction placeholders (Medium):** Screenshots and notes on placeholders containing numbers or Latin brand names help translators handle BiDi ordering cleanly.
