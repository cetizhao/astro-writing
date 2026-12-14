# Example comments · zhang_xu_esl

Adapted from Zhang & Xu, [arXiv:1011.5973](https://arxiv.org/abs/1011.5973). Each example points to relevant entries in the [course library](../rules/zhang_xu_esl_rules.yaml). Check the passage before applying any advice.

## C-900 — Wrong near-synonym (Chinese-to-English word confusion)
- trigger: "Near-synonym cluster: equation/formula, question/problem, property/character/characteristic, luminous/bright, etc."
- example_comment: "Common ESL trap (per Zhang & Xu): '{wrong_word}' means {chinese_gloss_wrong}; you want '{right_word}' ({chinese_gloss_right})."
- mapping: R-900, R-901, R-904, R-908, R-910, R-912, R-915, R-916, R-948

## C-901 — False-friend word (near-opposite meaning)
- trigger: "Word pair whose English meanings are nearly opposite despite translating to the same Chinese word."
- example_comment: "Per Zhang & Xu: '{wrong_word}' inverts the claim. '{right_word}' is what you mean."
- mapping: R-907, R-913, R-953
- note: "Most dangerous category — wrong choice inverts the meaning entirely (suspect/doubt, just/only, affect/effect, latter/later)."

## C-902 — Obscure misused for fuzzy/blurred/dark/faint
- trigger: "'obscure' used to describe image quality or apparent brightness, not line-of-sight blocking."
- example_comment: "Per Zhang & Xu: 'obscure' means BLOCK FROM VIEW (遮挡), not 模糊. Use 'fuzzy'/'blurred' for an out-of-focus image; 'dark'/'faint' for a dimmed source."
- mapping: R-905
- note: "Astronomy-specific; high-value ESL signal."

## C-903 — Article missing or wrong (a / an / the / zero)
- trigger: "Singular countable noun with no article; missing 'the' before a definite reference; redundant 'the' before a numbered reference; 'same' without 'the'; 'a'/'an' chosen by spelling instead of sound."
- example_comment: "Common ESL trap (per Zhang & Xu): {specific_article_issue}. {correction}."
- mapping: R-931, R-932, R-933, R-934, R-935, R-936, R-937
- cross_reference: "class7 C-236 (the high-level article rule); this entry adds the astronomy-specific patterns from Zhang & Xu."

## C-904 — Wrong preposition (idiomatic collocation)
- trigger: "Preposition that does not match the verb/noun/adjective's idiomatic English collocation."
- example_comment: "Per Zhang & Xu: the idiomatic preposition here is '{right_prep}', not '{wrong_prep}'."
- mapping: R-938, R-945, R-951, R-956, R-990
- cross_reference: "class7 C-238 covers the same principle at a higher level."

## C-905 — Causal connector ambiguous or mis-ordered
- trigger: "'as' used for cause; 'since' ambiguous with time; 'because'-clause front-loaded before the result; mixed 'between X to Y'."
- example_comment: "Per Zhang & Xu: put the result first and the cause with 'because' last. Avoid 'as' for cause — too ambiguous."
- mapping: R-909, R-987
- note: "Chinese '因为…所以' (because-therefore) is the reverse of English 'therefore-because'. This mismatch is the leading cause of awkward Chinese-English prose."

## C-906 — few / a few / several confused
- trigger: "'few' used where 'a few' or 'several' is intended; missing article flips the meaning."
- example_comment: "Per Zhang & Xu: 'few' = almost none; 'a few' = several. The article flips the meaning."
- mapping: R-903
- cross_reference: "class7 C-239 covers the same pair."

## C-907 — Uncountable noun treated as countable
- trigger: "'evidence'/'information'/'equipment' with plural -s or with 'an'."
- example_comment: "Common ESL trap (per Zhang & Xu): '{word}' is uncountable. Use 'a piece of evidence', 'pieces of evidence', or just 'evidence' (no article, no plural)."
- mapping: R-919

## C-908 — Plural form wrong (irregular Latin/Greek, unit symbol, demonstrative, quantifier agreement)
- trigger: "Wrong plural on datum/spectrum/nucleus; plural on a unit symbol; 'this two'; singular after 'different'/'various'/number>1."
- example_comment: "Per Zhang & Xu: the correct plural is '{right_plural}'. Unit symbols are invariable; quantifier agreement requires plural after {trigger_phrase}."
- mapping: R-918, R-920, R-921, R-922, R-923, R-925, R-926

## C-909 — Polysemous word used in non-primary sense
- trigger: "'for' meaning 'because'; 'as' meaning 'because'; 'while' meaning 'whereas'; 'primary' meaning 'initial'/'preliminary'."
- example_comment: "Per Zhang & Xu: in scientific writing use the primary dictionary meaning of polysemous words. '{word}' here reads as '{non_primary_meaning}'; use '{alternative}' instead."
- mapping: R-928, R-929, R-930

## C-910 — Wrong comparative form
- trigger: "'easier' for 'more easily'; 'more fastly'; '-er' on polysyllabic adverbs."
- example_comment: "Per Zhang & Xu: polysyllabic adverbs take 'more/most', not '-er/-est'. '{wrong}' → '{right}'."
- mapping: R-940

## C-911 — Chinglish calque (larger/smaller for properties; technical-term calque)
- trigger: "'larger/smaller' modifying flux/luminosity/temperature/speed/mass; 'chi square' for χ²; 'long axis'; 'up limit'; 'multi-times observations data'; 'sight line'; 'the below equation'."
- example_comment: "Per Zhang & Xu: use '{right_term}' (not the Chinese-calque '{wrong_term}'). For physical properties use 'higher/lower'; reserve 'larger/smaller' for geometric size."
- mapping: R-941, R-942, R-943, R-944
- note: "Astronomy-specific; very high signal in physics writing."

## C-912 — Passive voice required (Chinese-verb calque)
- trigger: "Chinese verb used in passive sense but written in English active voice: 'has clarified', 'is consists of', 'divide into', 'locates', 'transforms to', 'attribute to', 'relates to'."
- example_comment: "Common ESL trap (per Zhang & Xu): this verb requires the English passive here. '{wrong}' → '{right}'."
- mapping: R-946
- note: "Inverse of C-913 — over-applied passive is also an error."

## C-913 — Passive voice over-applied
- trigger: "'is disappeared', 'are included a component' — passive inserted where active is required."
- example_comment: "Per Zhang & Xu: this verb does NOT take the passive here. '{wrong}' → '{right}'."
- mapping: R-947
- note: "Inverse of C-912 — Chinese authors err in both directions on voice."

## C-914 — Participle voice disagrees with main-clause subject
- trigger: "'Comparing to X, the mass can be calculated...' (subject is 'mass', should be 'Compared')."
- example_comment: "Per Zhang & Xu: the participle's voice must agree with the main-clause subject. AGENT subject → -ing; THEME subject → -ed."
- mapping: R-952

## C-915 — Look-alike word confusion
- trigger: "imagine/image, photo/photon, assess/access, complement/compensate/compliment, accept/except, advice/advise, affect/effect, adapt/adopt, latter/later, it's/its."
- example_comment: "Common ESL trap (per Zhang & Xu): look-alike pair — '{wrong}' should be '{right}' here."
- mapping: R-953
- cross_reference: "class7 C-232 covers affect/effect specifically; this entry aggregates the full Zhang & Xu catalog."

## C-916 — -ing inflection drops the 'y'
- trigger: "'appling' for 'applying', 'studyng' for 'studying'."
- example_comment: "Per Zhang & Xu: keep the 'y' when adding '-ing' (applying, studying, accompanying). Change 'y' to 'i' only with '-ed' (applied, studied, accompanied)."
- mapping: R-954

## C-917 — Collocation broken (fixed phrase)
- trigger: "'is consisted of', 'are well agree with', 'in general consistent with', 'spherical symmetric', 'detail description', 'in details'."
- example_comment: "Per Zhang & Xu: the fixed collocation is '{right_phrase}', not '{wrong_phrase}'."
- mapping: R-955

## C-918 — Transitive/intransitive or modal-verb error
- trigger: "'referred Figure 3' (missing 'to'); 'leads the discovery' (missing 'to'); 'This maybe the reason' (missing verb); 'may totally from' (missing verb)."
- example_comment: "Per Zhang & Xu: '{verb}' requires '{preposition_or_verb}' here."
- mapping: R-958

## C-919 — 'or' over-translated as 'and' (partition list)
- trigger: "Mutually-exclusive categories joined by 'and' where 'or' is meant (black hole types, model classes, etc.)."
- example_comment: "Per Zhang & Xu: these are mutually exclusive — use 'or', not 'and'. Chinese '和' is ambiguous; English is not."
- mapping: R-959

## C-920 — Wordy / redundant compound
- trigger: "'research work', 'simulation results', 'two and a half decades', '500 students in college', 'In this paper, X was used'."
- example_comment: "Per Zhang & Xu: trim this. '{long}' → '{short}'."
- mapping: R-960

## C-921 — US/UK spelling inconsistent
- trigger: "Mixed -ize/-ise, -or/-our, -er/-re in the same manuscript, or mismatched to the target journal."
- example_comment: "Per Zhang & Xu: pick US or UK spelling based on the target journal and apply it consistently."
- mapping: R-961

## C-922 — Equation punctuation missing
- trigger: "Display equation with no comma/period at the clause boundary; following sentence breaks paragraph incorrectly."
- example_comment: "Per Zhang & Xu: an equation is part of the sentence — punctuate it like prose."
- mapping: R-962

## C-923 — Semicolon mis-used (Chinese 排比 transferred)
- trigger: "Run-on sentence with comma splices where ';' would separate independent clauses; or list items containing commas not separated by ';'."
- example_comment: "Per Zhang & Xu: use ';' to separate the independent clauses (or the comma-containing list items). The Chinese 排比 semicolon doesn't transfer."
- mapping: R-963

## C-924 — LaTeX straight quotes instead of curly
- trigger: "Straight '...' or \"...\" in LaTeX source rather than `...' or ``...''."
- example_comment: "Per Zhang & Xu: in LaTeX use `...' (single) or ``...'' (double). Straight quotes are wrong."
- mapping: R-964

## C-925 — Wrong dash (hyphen / en dash / sign-modified range)
- trigger: "Hyphen '-' in a numeric range or astronomical source name where en dash '–' is required; en dash used in a signed-quantity range where 'to' is required."
- example_comment: "Per Zhang & Xu: use an en dash (--) for ranges and source names (GRO J1655−40). Use 'to' for signed quantities (2 to +12 km)."
- mapping: R-965

## C-926 — Compound modifier missing hyphen
- trigger: "'3 years old child' (should be '3-year-old'); 'thirty days period'; ambiguous 'American football player'; 'γ ray'."
- example_comment: "Per Zhang & Xu: hyphenate the compound modifier ({right_form})."
- mapping: R-966

## C-927 — SI prefix or unit capitalization wrong
- trigger: "'ev', 'KeV', 'meV' instead of 'eV', 'keV', 'MeV'."
- example_comment: "Common ESL trap (per Zhang & Xu): SI prefixes are case-sensitive. '{wrong}' → '{right}'."
- mapping: R-967

## C-928 — Capitalization in proper nouns / after colon / inside quotes
- trigger: "Lowercase first letter inside a quoted complete sentence; comma between end-quote and surrounding clause; lowercase after colon introducing a sentence."
- example_comment: "Per Zhang & Xu: capitalize {target} — {reason}."
- mapping: R-968

## C-929 — Subjunctive required after require/demand/insist
- trigger: "'It requires that a clock still shows...' (should be bare infinitive 'show')."
- example_comment: "Per Zhang & Xu: verbs of requirement take the subjunctive (bare infinitive) in the that-clause."
- mapping: R-969

## C-930 — Numeral convention broken
- trigger: "'about 20 black holes' (no unit, should be spelled out); sentence-initial Arabic numeral; '1930's' for the decade."
- example_comment: "Per Zhang & Xu: spell out one-word numbers in prose; spell out sentence-initial numbers; decades take lowercase 's' with no apostrophe."
- mapping: R-970

## C-931 — Italic vs roman typography wrong
- trigger: "Unit in italic; function name (sin, cos, log) in italic; descriptive subscript in italic; variable in roman."
- example_comment: "Per Zhang & Xu: units are roman, functions are roman, value-carrying symbols are italic. Descriptive subscripts (M_{\\rm BH}) are roman."
- mapping: R-971

## C-932 — Abbreviation format wrong (Prof. / Dr. / Fig. / Tbl.)
- trigger: "'Pro.', 'Doc.', 'Figure.6', 'Fig.6', 'Tbl10', abbreviation at sentence start."
- example_comment: "Per Zhang & Xu: 'Prof.', 'Dr.', 'Fig.', 'Tbl.' — and add the space after the period."
- mapping: R-972

## C-933 — Spacing error (L1 transfer — Chinese has no word-spacing)
- trigger: "'10eV', 'Dr.Liu', 'solved(Einstein 1915)and', 'his / her', comma/period with no trailing space."
- example_comment: "Common ESL trap (per Zhang & Xu): Chinese has no word-spacing — English does. Add the missing space(s): {correction}."
- mapping: R-973
- note: "Zhang & Xu explicitly attribute this to L1 interference; very high-confidence Chinese-author signal."

## C-934 — Citation grammar broken
- trigger: "'Zhang et al. 1999 have shown...' (year outside parens when author is subject); '(Zhang et al. (1999))' (nested parens)."
- example_comment: "Per Zhang & Xu: if the author is the grammatical subject, year goes in parens: 'Zhang et al. (1999) have shown...'. Otherwise the whole citation goes in parens: '(Zhang et al. 1999)'. Never nest."
- mapping: R-974

## C-935 — Figure vocabulary wrong
- trigger: "'sub-figure' for panel; 'dot line'/'dash line' for dotted/dashed line; axis missing name or unit; plot text too small."
- example_comment: "Per Zhang & Xu: call it a 'panel' (not 'sub-figure'); use 'dotted line'/'dashed line'; every axis needs a name and a unit; plot text should match body text size."
- mapping: R-975

## C-936 — Voice doctrine conflict (Zhang & Xu vs Greg)
- trigger: "Section written entirely in passive voice on the recommendation of an ESL guide."
- example_comment: "Voice here is fine in the active — modern astronomy style guides (Duke, Caltech ay31) prefer active. Zhang & Xu's blanket passive-voice preference is dated; I disagree with them on this."
- mapping: R-976
- note: "This is the ONE rule where Zhang & Xu and Greg disagree. The skill should flag the conflict and defer to Greg."

## C-937 — Tense wrong for context
- trigger: "Past simple in the Abstract for the paper's own new results; past simple for a universal fact; present simple in the referee-response letter."
- example_comment: "Per Zhang & Xu: {context} calls for {tense}. Abstract/Conclusions new results → present perfect ('We have studied...'). Universal facts → present simple. Referee response → past simple or present perfect."
- mapping: R-977

## C-938 — Run-on sentence (multiple subjects)
- trigger: "Two independent clauses joined by a comma with no conjunction; multiple subjects in one clause."
- example_comment: "Per Zhang & Xu: one sentence, one subject. Split with a semicolon or subordinate one clause."
- mapping: R-978

## C-939 — Chinglish verb-form calque
- trigger: "'is come from', 'is originated from', 'is also have', 'There will have...' (calque of 会有/将有)."
- example_comment: "Common ESL trap (per Zhang & Xu): '{wrong}' → '{right}'. 'There will have' is a direct calque of Chinese 会有 — use 'There will be'."
- mapping: R-979

## C-940 — Colloquial register
- trigger: "'a little low', 'now' in formal scientific prose."
- example_comment: "Per Zhang & Xu: raise the register — '{wrong}' → '{right}'."
- mapping: R-980

## C-941 — Subject-verb agreement (nearest-noun trap)
- trigger: "Verb agrees with the nearest noun rather than the head of the subject ('spectrum of black hole binaries are...')."
- example_comment: "Per Zhang & Xu: the verb agrees with the grammatical HEAD of the subject, not the nearest noun. 'data' is plural."
- mapping: R-981

## C-942 — Missing copula ('be')
- trigger: "Chinese-style subject drop of 'be': 'The mass related to the mass function.'"
- example_comment: "Per Zhang & Xu: missing copula — 'The mass IS related to the mass function.'"
- mapping: R-982

## C-943 — Misplaced modifier / wrong head noun
- trigger: "'The first detected bursts with S/N > 5' (intending 'first bursts detected with S/N > 5')."
- example_comment: "Per Zhang & Xu: 'detected' is attaching to the wrong noun. Restructure as 'The first bursts detected with S/N > 5'."
- mapping: R-983

## C-944 — 'is divided into' without naming the partition; speed vs velocity
- trigger: "'is divided into stellar mass and super massive' (missing 'two classes:'); 'recession velocity of the Universe' (signed quantity, magnitude is 'speed')."
- example_comment: "Per Zhang & Xu: name the partition ('two classes: A and B'). And 'speed' is the scalar; 'velocity' is the vector — use 'speed' when only the magnitude matters."
- mapping: R-984

## C-945 — Emphasis mis-placed (background first instead of claim first)
- trigger: "Front-loaded 'To ensure S/N, this source was observed...'; 'Based on the observations, it is found that...'; 'When f is taken as the control parameter, the inferred values...'."
- example_comment: "Per Zhang & Xu: lead with the main claim; push purpose/reason/time to the end. '{reordered_form}'."
- mapping: R-985, R-987
- cross_reference: "Reinforces Greg's own class2 R-001 (inverse-pyramid / surprise-ending rule)."

## C-946 — Over-complicated Chinese-style sentence
- trigger: "Many subjects, nested clauses, multiple 'as shown by' interruptions in one sentence."
- example_comment: "Per Zhang & Xu: too many subjects in one sentence — split it, and move the 'as shown by Figure N' phrases to clause ends."
- mapping: R-986

## C-947 — Wrong 'A increases with B' pattern
- trigger: "'A increases by increasing B', 'A increases with B increases', 'increases with increasing of the X'."
- example_comment: "Per Zhang & Xu: the canonical pattern is 'A increases with B' or 'A increases with increasing B'. Drop 'of the'."
- mapping: R-988

## C-948 — Chinese place-name transliteration
- trigger: "Chinese province/city/mountain/lake name in English text without pinyin conventions applied."
- example_comment: "Per Zhang & Xu: apply pinyin conventions — apostrophe separator (Xi'an), split proper/generic (Taihang Mountains), Shaanxi vs Shanxi."
- mapping: R-989
- note: "Niche; rarely triggered in astronomy papers but included for completeness."

## C-949 — Generic preposition collocation error (Table 6 reference)
- trigger: "Preposition not matching the verb/noun's idiomatic collocation (agree on/to/with, begin by/from/with, correspond to/with, result from/in/of, etc.)."
- example_comment: "Per Zhang & Xu: the idiomatic preposition is '{right_prep}' — '{verb} {wrong_prep}' is wrong."
- mapping: R-990
- cross_reference: "class7 C-238 covers the high-level principle."
