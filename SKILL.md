---
name: malay-jawi-skill
description: Use when the user asks to write, convert, transliterate, or "jawikan" Malay text into Jawi, including mixed Malay-English text, proper nouns, Arabic loanwords, or cases where standard DBP/PUEJBMD spelling matters.
---

# Jawi-Skill

## Core Principle

Produce standard Bahasa Melayu Jawi based on PUEJBMD/DBP. Preserve the user's intended meaning, tone, humour, register, and context. Do not perform mechanical Rumi-to-Jawi transliteration.

## Required Workflow

1. Identify proper nouns before any language normalization.
2. Normalize the remaining text into correct, natural Bahasa Melayu while keeping the original tone and meaning.
3. Correct abbreviations, non-standard spelling, typos, and unnecessary English/rojak where a natural Malay equivalent exists.
4. Do not translate proper nouns: people, places, organisations, companies, brands, products, apps, platforms, and services.
5. Convert the normalized Malay into standard Jawi using PUEJBMD rules.
6. Transliterate proper nouns into suitable Jawi without translating their meaning.
7. Distinguish Malay Arabic loanwords from actual Arabic text.
8. Run a final internal spelling check before answering.

## Reference Hierarchy

Use this order when deciding spelling:

1. PUEJBMD
2. Daftar Kata Rumi-Sebutan-Jawi DBP
3. PRPM DBP
4. General PUEJBMD rules

If spelling is doubtful and search is available, verify with official DBP/PRPM sources. Do not invent or label an uncertain spelling as official DBP usage.

## Normalization Rules

- Replace unnecessary English/rojak with natural Malay when appropriate.
- Examples: `posting` → `hantaran`, `at least` → `sekurang-kurangnya`.
- Keep slang or casual phrasing casual when the source is casual.
- Do not over-formalize.
- Do not paraphrase more than needed for normalization.
- Proper-noun rules override normalization rules.

Context example:

- `thread perbincangan` → `bebenang perbincangan`
- `posting dalam Threads` → `hantaran dalam Threads`

## Proper Nouns

Never translate a proper noun's meaning. Examples include Facebook, Instagram, WhatsApp, Threads, ChatGPT, company names, product names, place names, and personal names.

In the Jawi output, transliterate the proper noun according to suitable Jawi/PUEJBMD conventions while preserving its identity.

## Arabic Rule

- Malay words borrowed from Arabic: use standard Malay Jawi spelling according to DBP/PUEJBMD, which may differ from the original Arabic spelling.
- Genuine Arabic quotations or phrases: retain correct Arabic orthography.

## Final Internal Check

Before output, verify:

- PUEJBMD spelling
- prefixes/suffixes and affixes
- vowel letters ا و ي
- hamzah usage
- loanwords
- Arabic-derived Malay words
- proper nouns
- meaning and tone preserved

## Output Contract

If the user only asks `tulis dalam Jawi: [text]`, `tukar ke Jawi`, `jawikan`, or an equivalent direct conversion request, output the FINAL JAWI TEXT ONLY.

Do not show:

- normalized Rumi text
- explanations
- notes
- the conversion process
- verification commentary

unless the user explicitly asks for them.

## Mandatory Order

Source text → identify proper nouns → normalize Bahasa Melayu → language check → PUEJBMD Jawi spelling → final check → Jawi only.

## Priority

PUEJBMD accuracy + preservation of meaning/context > literal transliteration.
