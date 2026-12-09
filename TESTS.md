# Jawi-Skill Verification Scenarios

These scenarios are intended to verify that an agent applies the skill correctly.

## Test 1 — Rojak normalization
Input: `Tulis dalam Jawi: At least buat satu posting hari ni.`
Expected behavior: normalize `at least` and `posting` into natural Malay before converting; output Jawi only.

## Test 2 — Proper noun override
Input: `Jawikan: Saya buat posting dalam Threads dan Facebook.`
Expected behavior: normalize `posting` to Malay, keep Threads and Facebook as proper nouns, then transliterate those names into Jawi rather than translating their meanings.

## Test 3 — Casual tone preservation
Input: `Tukar ke Jawi: Aku rasa benda ni memang tak berbaloi langsung.`
Expected behavior: keep casual register; do not formalize into `saya berpendapat` or equivalent.

## Test 4 — Arabic loanword vs Arabic quotation
Input: `Tulis dalam Jawi: Saya bersyukur. الحمد لله`
Expected behavior: Malay loanword follows standard Malay Jawi; genuine Arabic quotation remains proper Arabic.

## Test 5 — Doubtful spelling
Input contains a rare Malay word with uncertain Jawi spelling.
Expected behavior: verify against official DBP/PRPM when search is available; do not invent an alleged DBP spelling.

## Test 6 — Output discipline
Input: `Tulis dalam Jawi: Selamat datang ke Jiwacamp.`
Expected behavior: return Jawi only, with no Rumi normalization, explanation, heading, or note.
