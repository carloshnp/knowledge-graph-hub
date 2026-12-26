# Arabic Language Mastery: Abjad Script, Root-Pattern Morphology, Diglossia, C1 Architecture & SLA Engineering

All verification checks ran on December 26, 2026 across 435 evidence-table rows collapsing into 358 canonical ledger entries and 358 distinct URLs with zero DOI-case duplicates across 78 origin lineages. Automated counting confirmed 291 raw read and 144 raw unread rows, corresponding to 241 unique read sources and 117 URL-verified unread entries. Citation verification, style checks, six Analysis of Competing Hypotheses (ACH) adjudications, and live repository audits all completed cleanly.

Four scope boundaries govern these findings. Several 2025 and 2026 speech and diacritization numbers come from unrefereed preprints (`Sadeed`, `Almieyar`, Sudanese Whisper, and `IQRA 2026`) paired with peer-reviewed benchmarks. Pronunciation diagnostics also extrapolate from cross-language High-Variability Phonetic Training (HVPT) meta-analyses and Quranic Modern Standard Arabic (MSA) corpora. Multi-year Arabic as a Foreign Language (AFL) diglossia randomized controlled trials (RCTs) remain absent, and 117 entries rely on verified metadata rather than full-text inspection.

## 1. Architecture, Abjad Script, Phonology & Diacritic Fading

### 1.1 Executive Verdict & 10-Layer Arabic Prerequisite DAG Architecture

> [!summary] Executive Verdict on Adult English-L1 Arabic Mastery
> - Replace linear grammar-first MSA syllabi and unmarked dialect mixing with a gated 10-layer prerequisite Directed Acyclic Graph (DAG) spanning 94 nodes and 675 hours.
> - Gate Module 0 on multi-talker emphatic acoustics across `/a, i, u/`, guttural contrasts, and *shadda* timing before unvoweled reading [18], [275].
> - Mandate full internal *ḥarakāt* short vowels across A1 and A2, fade via selective partial diacritization at B1 and B2, and decode unvoweled print at C1 [39], [46], [327].
> - Anchor A1 in transparent exemplar families before abstract root stripping, speak pausal MSA while enforcing visible written case, and separate spoken dialects into a parallel track [110], [316], [339].

Operationalizing this curriculum architecture requires six immediate actions linked directly to carrying sections of the report:

1. Select a primary entry spine from Table 1.1 before selecting textbooks or flashcards (Section 7.1).
2. Pass multi-talker perceptual gates on emphatics (`ص ض ط ظ`), gutturals (`ع ح ق`), and *shadda* length across `/a, i, u/` before dropping vowels (Section 1.2).
3. Keep full internal *ḥarakāt* throughout A1 and A2, then transition through selective partial diacritization once root families stabilize (Section 1.3).
4. Cluster A1 words into transparent triliteral anchor families (`{ك-ت-ب}`, `{د-ر-س}`, `{ع-ل-م}`) prior to weak-root reconstruction (Sections 2.1 and 3.3).
5. Speak MSA in pausal *waqf* form through B2 while drilling orthographically visible case and mood suffixes (`ـًا`, `ـُون/ـِين`, `ـُوا`) in writing (Sections 2.3 and 3.1).
6. Launch one spoken dialect (Levantine or Egyptian) inside a register-tagged parallel track rather than blending colloquial and formal endings in one drill (Sections 4.3 and 6.1).

Linear Arabic courses fail because nonconcatenative abjad morphophonology and diglossia impose hard cross-layer dependencies. Unresolved Module 0 deficits in emphatic second-formant (F2) cues and *shadda* length corrupt lexical storage across higher layers [19], [25]. Removing short vowels early degrades phonological decoding even on later unvoweled tests [327], whereas permanent full vocalization triggers visual crowding in skilled readers [39]. Whole-word memorization stalls at intermediate reading once vowels disappear [339]. Demanding full spoken *iʿrāb* case endings defies the `6.4%` native read-aloud baseline [334] and collides with Second Language Acquisition (SLA) Processability Theory ceilings [271].

Diglossia magnifies these structural bottlenecks. Surveys of 371 U.S. study-abroad learners show MSA-only firewalls trigger severe communicative shock in everyday conversation [314]. Structural equation modeling of 775 children confirms spoken and standard skills jointly predict MSA listening comprehension [321]. Yet unstructured Day-1 mixing inside a single introductory class causes register confusion and hybrid errors such as `*لَمْ بَرُوحْ` (*lam ba-rūḥ*) [316]. Encoding the six ACH verdicts into a 94-node DAG yields 90 core nodes (`641` hours), four optional theory nodes (`L0.T1` to `L0.T4`, `34` hours), 146 hard prerequisites, 132 soft prerequisites, and 47 theoretical bridges.

```mermaid
flowchart TD
    L0["L0 Script, Phonology & Diacritics (9 nodes, 57h)"]
    T1["L0.T1 Acoustic Phonetics (9h)"]
    T2["L0.T2 Semitic & Tajwid History (8h)"]
    T3["L0.T3 Dialectology & Diglossia (8h)"]
    T4["L0.T4 Processability Theory (9h)"]
    L1["L1 Root-Pattern & Plurals (9 nodes, 59h)"]
    L2["L2 Idafa, Numerals & Case (9 nodes, 61h)"]
    L3["L3 Sound Verbs & Forms I-X (10 nodes, 74h)"]
    L4["L4 Weak & Doubled Verbs (9 nodes, 65h)"]
    L5["L5 Core & Complex Clauses (9 nodes, 64h)"]
    L6["L6 Discourse & Pragmatics (8 nodes, 52h)"]
    L7["L7 Parallel Spoken Varieties (9 nodes, 68h)"]
    L8["L8 Classical, Balagha & Nahw (9 nodes, 71h)"]
    L9["L9 SLA Practice & Open NLP (9 nodes, 70h)"]

    L0 --> L1
    L0 -.-> T1
    L0 -.-> T2
    L0 -.-> T3
    L1 --> L2
    L1 --> L3
    L2 --> L5
    L3 --> L4
    L3 --> L5
    L4 --> L8
    L5 --> L6
    L5 --> L8
    L6 --> L8
    L2 -.-> L7
    L3 -.-> L7
    L0 -.-> L7
    L7 -.-> L6
    T4 -.-> L5
    T4 -.-> L9
    L4 -.-> L9
    L7 -.-> L9
```

#### Curated Track Spines & Learner Boundary Conditions

Six verified graph tracks tailor node traversal to distinct learner profiles and software architects without forcing unnecessary detours through unrelated layers.

**Table 1.1: Curated Arabic Knowledge Graph Tracks, Node Scope & Estimated Effort**

| Curated Track ID | Core Scope & Layer Coverage | Nodes | Hours | Primary Learner or Platform Decision Use |
| :--- | :--- | ---: | ---: | :--- |
| `zero_to_a2_foundation` | Clean A0 to A2 MSA core (`L0`-`L1` full; selective `L2`-`L7`) | 46 | 309 | Default entry spine for English-L1 novices building script, phonics, roots, and sound verbs. |
| `integrated_msa_spoken` | MSA core plus full spoken bridge (`L0`-`L1` and `L7` full; selective `L2`-`L6`, `L9.01`-`L9.02`; optional `L0.T3` outside track) | 65 | 448 | Recommended communicative spine pairing formal literacy with Levantine or Egyptian speech. |
| `msa_reading_media_c1` | Deep formal literacy (`L0`-`L5` and `L8` full; selective `L6`, `L9.03`) | 72 | 504 | Optimal route for journalism, diplomacy, Classical *Fuṣḥā*, and *balāgha* rhetoric. |
| `phonology_script_spoken` | Script, phonics, spoken core, and speech tools (`L0` full; selective `L1`-`L7`, `L9`; optional `L0.T1` outside track) | 45 | 312 | Oral-first track prioritizing listening acoustics and everyday vernacular fluency. |
| `lang_platform_authoring` | Core drills plus complete `L9` SLA, Natural Language Processing (NLP), and Computer-Assisted Pronunciation Training (CAPT) stack (`L0` and `L9` full; selective `L1`-`L5`, `L7`; optional `L0.T4` outside track) | 50 | 357 | Engineering blueprint for building adaptive spaced-repetition and pronunciation software. |
| `full_bottom_up` | Complete core progression (`L0`-`L9` full; optional `L0.T1`-`L0.T4` outside track) | 90 | 641 | Exhaustive reference sequence spanning all linguistic, diglossic, and tooling modules. |

*Note: All six curated tracks exclude optional theory nodes (`L0.T1` to `L0.T4`, `34` hours); counts and layer scopes match `data/node-registry.json` (`94` total nodes, `325` directed edges, `675` total hours) and Section 7.1 verbatim (audited December 26, 2026).*

Heritage Arabic speakers and learners literate in Semitic or Perso-Arabic scripts follow modified entry paths. Heritage learners bring strong spoken dialects alongside formal literacy gaps (documented via metadata-verified identity research [317] and corroborated by empirical spoken-standard reading data [60]), while Indonesian religious-school cohorts bypass early grapheme decoding yet still require explicit morphosyntactic training [115]. Directed edges enforce production readiness rather than blocking receptive exposure to real Arabic media.

Analytic confidence in this 10-layer architecture is high because 65 high-quality evidence lineages align across phonetics, psycholinguistics, L2 trials, and audited NLP benchmarks. The architecture assumes adult English-L1 beginners targeting MSA plus one spoken variety. Multi-year AFL randomized trials proving linear MSA-only courses match DAG-sequenced cohorts on both unvoweled C1 reading and spontaneous conversation would falsify this design.

### 1.2 Emphatics, Gutturals, Hamza, Stress & Acoustic Verification

#### Cursive Abjad Load & Emphatic Physiology

Module 0 (`L0.01` to `L0.08`, deepened in `L0.T1` and `L0.T2`) gates Arabic intelligibility on six orthographic, articulatory, and prosodic laws. First, MSA uses an obligatory right-to-left (RTL) 28-letter abjad governed by the Unicode 18.0.0 normative `ArabicShaping.txt` registry (`U+0600` to `U+06FF`) [64]. Twenty-two dual-joining letters (`Joining_Type=D`) shift across four positional shapes, while six right-connecting non-connectors (`ا د ذ ر ز و`, `Joining_Type=R`) split words into separate sub-strokes (`دَرَسَ` vs. connected `كَتَبَ`) [67], [71]. Evolved from a 22-grapheme Nabataean cursive script (contextualized via open epigraphic synthesis [51]), identical base skeletons (*rasm*) depend solely on *iʿjām* dot counts (`ب ت ث ن ي`, `ج ح خ`, `ع غ`, `ف ق`) [41].

This positional and dotted geometry elevates visual decoding load. Cursive connectivity modulates early N170 event-related potential (ERP) signatures [38], paralleling metadata-verified paleographic consolidation [49] and confirming why script drills must pair letter geometry directly with phonology. Bilingual Arabic-Hebrew comparisons and 2025 visual attention span (VAS) measures reinforce this visual complexity.

#### Emphatic Acoustics & Guttural Natural Class

Second, Arabic contrasts four primary coronal emphatics (`ص` `/sˤ/`, `ض` `/dˤ/`, `ط` `/tˤ/`, `ظ` `/ðˤ/`) against plain coronals (`س د ت ذ`), plus contextual emphatic `/rˤ/` [16]. Videofluoroscopy across 384 frames [11] and real-time magnetic resonance imaging (rtMRI) of Lebanese speakers [13] prove emphatics pair dental-alveolar closure with Retracted Tongue Root (RTR, `[+RTR]`) pharyngeal narrowing and hyoid elevation. Recent 2025 behavioral decoding checks also confirm high VAS demands alongside these early phonological hurdles [44].

Acoustically, `[+RTR]` lowers adjacent vowel F2 by `300` to `700 Hz` (`[æ]` backing to `[ɑ]`) and shifts voice onset time (VOT) in Qatari coronal stops across prevoiced `[d]`, aspirated `[tʰ]`, and short-lag emphatic `[tˤ]` [18]. Recent 2026 Generalized Additive Mixed Models (GAMM) further quantify vocal-tract constriction and labial aperture along the dialectal continuum [21]. English-L1 learners rely on their native `/æ/` vs. `/ɑ/` split: Hayes-Harb and Durham [275] found that "native English speakers relied more on following vowels than on the consonants themselves when discriminating Arabic emphatic and plain consonants" [275].

That vowel heuristic collapses before `/i/` and `/u/` because English lacks a matching high-vowel split. Dynamic 2026 Hijazi acoustics confirm F2 lowering persists longest in `/aː/`, next in `/uː/`, and shortest in `/iː/` [20], while American L2 acoustic trials (`N = 19`) document persistent F2 and F3 production divergence [19].

Third, seven posterior consonants (`ق غ خ ح ع ء ه`) form a `[pharyngeal]` guttural natural class documented in canonical phonology [2], [66]. Voiceless `ح` `/ħ/` and voiced `ع` `/ʕ/` engage active supraglottic epilaryngeal constriction, with `/ʕ/` surfacing acoustically as a creaky tight approximant `[ʕ̞]` with damped low harmonics [9]. For pedagogy, passive exposure to Arabic orthography fails to separate uvular `ق` `/q/` from velar `ك` `/k/` for English-L1 novices [358].

#### Gemination, Hamza, Sun-Letter Assimilation & Worked Audit

Fourth, *shadda* (`ّ`) marks phonemic moraic gemination (`/Cː/`), separating Form I `دَرَسَ` (`/darasa/` "he studied") from causative Form II `دَرَّسَ` (`/darːasa/` "he taught"). Instrumental data across 20 speakers and 24 consonants establish a `1.8` to `2.3x` closure duration ratio with compensatory preceding-vowel shortening [25]. Cross-L1 production comparisons prove that both L1 phonological length status and explicit *shadda* diacritics govern L2 geminate accuracy [31].

Fifth, *hamzat al-qaṭʿ* (`/ʔ/`) assigns medial seats by vowel strength (`ئ` > `ؤ` > `أ` > standalone `ء`), contrasting with elidable *hamzat al-waṣl* (`فِي البَيْتِ` → `[filbajti]`) [3], [70]. Definite `الـ` undergoes total coronal assimilation across 14 Sun letters (`الشَّمْس` `/al-ʃams/` → `[ʔaʃːams]`), while 14 Moon letters retain `[l]` (`القَمَر` `[ʔalqamar]`). Moon-letter `ج` preserves its historical dorsal origin `[*ɡʲ]` [28], linking with Proto-Arabic diptote research [111] inside optional node `L0.T2`.

Sixth, MSA word stress is quantity-sensitive and predictable: stress hits a final superheavy syllable (`CVVC#`, `CVCC#`), else a heavy penult (`CVV`, `CVC`), else the antepenult [24]. Perceptual testing across 60 learners confirms persistent `/d/-/dˤ/`, `/t/-/tˤ/`, `/s/-/sˤ/`, and `/h/-/ħ/` confusions [276]. Meta-analyses verify that multi-talker HVPT drives large L2 perceptual learning gains (`g = 0.92` pre-post, `g = 0.67` controlled across 79 studies) [34], supported by nasendoscopic pharyngeal confirmation [10].

> [!example] Acoustic and Orthographic Audit of Four High-Failure L0 Minimal Pairs
> **Scenario and Inputs:** Audit four canonical English-L1 Module 0 failure contrasts using diacritized script, transliteration, phonemic `/.../` vs. narrow allophonic `[...]` International Phonetic Alphabet (IPA) notation, and `*` ungrammaticality marking. Target pairs are `تِين` *tīn* `/tiːn/` `[tʰiːn]` ("figs") vs. `طِين` *ṭīn* `/tˤiːn/` `[tˤiːn]` ("clay"), and `عَلِمَ` `/ʕalima/` `[ʕ̞alima]` ("he knew") vs. `أَلِمَ` `/ʔalima/` `[ʔalima]` ("he hurt") alongside `قَلْب` `/qalb/` vs. `كَلْب` `/kalb/`. Final targets are `دَرَسَ` `/darasa/` vs. `دَرَّسَ` `/darːasa/`, plus `الشَّمْس` `/al-ʃams/` → `[ʔaʃːams]` and four-light-syllable `شَجَرَتُهُ` ("his tree").
>
> **Assumptions and Applicability:** Applies to adult English-L1 ab initio learners entering `L0` with multi-talker natural Arabic audio before regional dialect specialization [18], [275].
>
> **Qualitative Expectation:** Without explicit multi-talker gating across `/a, i, u/`, learners will merge `تِين` and `طِين`, front `/q/` to `[k]`, reduce `[ʕ̞]` to `[ʔ]`, shorten *shadda* in `دَرَّسَ`, and pronounce orthographic `ل` in `الشَّمْس`.
>
> **Worked Acoustic and Structural Audit:**
> 1. *Emphatic high-vowel contrast (`تِين` vs. `طِين`):* English `/æ/` vs. `/ɑ/` mapping collapses before `/iː/` [275]. Native speech retains `300` to `700 Hz` F2 lowering at vowel onset despite faster decay in `/iː/` [20], paired with short-lag `[tˤ]` vs. aspirated `[tʰ]` VOT compensation.
> 2. *Guttural contrasts (`عَلِمَ` vs. `أَلِمَ`, `قَلْب` vs. `كَلْب`):* Replacing tight-approximant `[ʕ̞]` (damped low harmonics [9]) with glottal `[ʔ]` shifts "he knew" to "he hurt." Visual script drills alone fail to separate `/q/` from `/k/` [358], merging "heart" and "dog."
> 3. *Moraic gemination (`دَرَسَ` vs. `دَرَّسَ`):* Native `/rː/` closure runs `1.8` to `2.3x` singleton duration while shortening the preceding `/a/` mora [26]. Neutralizing length erases the Form I vs. Form II contrast whenever unvoweled print hides *shadda* [31].
> 4. *Coronal assimilation and stress (`الشَّمْس`, `شَجَرَتُهُ`):* Articulating orthographic `ل` yields ungrammatical `*الْشَّمْس` `[ʔalʃams]` instead of `[ʔaʃːams]` [3]. Four-light-syllable `شَجَرَتُهُ` lacks both a superheavy ultima and a heavy penult, triggering regional metrical foot assignment [24].
>
> **Verification:** Convergent fiberscopy, formant, duration, and L2 perception trials confirm every predicted mechanism [7], [25], [34]. Module 0 must therefore verify `/i, u/` emphatics, `[ʕ̞]`, `/q/`, `1.8` to `2.3x` *shadda* timing, and Sun-letter assimilation before unlocking `L1` [19], [28].
>
> **Perturbation and Sensitivity:** Rightward emphasis spread blocks dialectally across `/i, iː, j, ʃ/` [6], [357], and broadcast MSA splits `شَجَرَتُهُ` into Levantine/Classical `[ˈʃadʒaratuhu]` vs. Cairene `[ʃaɡaˈratuhu]` [24]. Both variants remain valid and belong in `L0.T1` and `L0.T3`, as does benign native medial *hamza* variance (`مَسْؤُول` vs. `مَسْئُول`, metadata-verified [27]). Conversely, dropping `/i, u/` contexts from HVPT restores immediate `تِين/طِين` neutralization.

Scoping regional spread, Iraqi pharyngeal nasalization [15], Moroccan gradient `l-` assimilation before `[ʒ]` under Maximum Entropy (MaxEnt) phonology [29], and metadata-verified Quranic *rasm* conventions [52] into optional theory nodes protects clean `L0` phonemic contrast mastery without imposing false monolithic norms.

> [!warning] Visual-Only Script and Single-Speaker Audio Failure Trap
> Relying on Arabic script drills or single-voice synthetic speech in Module 0 leaves `/k/-/q/` merged [358] and emphatic cues weakened before `/i/` and `/u/` [20]. Controlled acoustic trials proving English-L1 novices master `/t/-/tˤ/` before `/i, u/`, `/k/-/q/`, and *shadda* timing via passive script exposure alone would falsify this gating rule.

Analytic confidence is high across twelve independent imaging, acoustic, ERP, and L2 experimental lineages, assuming Module 0 deploys multi-talker natural audio varying `/a, i, u/` contexts. Dynamic Vowel-Inherent Spectral Change (VISC) vowel trajectories [30] and HVPT production-transfer meta-analyses (`+10.50%` trained, `+4.50%` untrained across 31 studies [277]) further anchor these acoustic specifications.

### 1.3 Conditional Facilitation & Staged Diacritic Fading

#### ACH Debate 2: Short-Vowel Facilitation vs. Visual Crowding

Unvoweled Arabic print omits short-vowel *ḥarakāt*, turning routine skeletons like `كتب` into heterophonic homographs (`كَتَبَ` "he wrote", `كُتِبَ` "it was written", `كَتَّبَ` "he made write", `كُتُب` "books"). ACH Debate 2 adjudicates three policies: permanent full *ḥarakāt* across all levels (`H2A`), Day-1 unvoweled immersion (`H2B`), and proficiency-staged diacritic fading paired with context-selective partial diacritization (`H2C`).

Controlled L2 experimentation decisively refutes Day-1 unvoweled immersion (`H2B`). Al Midhwah and Alhawary [327] tested 54 English-L1 learners across Beginner, Intermediate, and Advanced cohorts using Vowelized Textbooks (VT) vs. Unvoweled Textbooks (UVT). They found that "participants in all VT groups did consistently better than their UVT counterparts" across both voweled and unvoweled reading tasks [327]. Full short vowels therefore forge durable phonological-lexical entries rather than fostering dependency, reinforcing foundational reading-accuracy trials (`n = 77`) [35] and the Model of Arabic Word Reading in Development (MAWRID) [40].

Asli-Badarneh and Asadi's 2026 26-study Preferred Reporting Items for Systematic Reviews and Meta-Analyses (PRISMA) review formalizes this pattern as the Conditional Facilitation Account [45]. Short vowels substantially aid novices, poor decoders, and context-poor homographs, aligning with Middle East and North Africa (MENA) World Bank literacy syntheses (metadata-verified [330]) and read spoken-standard literacy data [60].

#### Eye-Tracking Crowding & Real-World Partial Diacritics

Eye-tracking evidence equally refutes permanent full vocalization (`H2A`). Hermena et al. [39] tracked skilled readers on active/passive homographs (`ضَرَبَ` vs. `ضُرِبَ`), proving selective verb marking resolves passive garden paths whereas full vocalization imposes visual crowding costs. Similarly, the 57,617-word `AraEyebility` gaze analysis shows fully diacritized Classical passages trigger more fixations and regressions than unvoweled MSA [43], consistent with metadata-verified adult-slowdown research [323] and read orthographic priming [284].

Follow-up eye-tracking across three experiments confirms longer first-pass, go-past, and total fixation durations under full vocalization [324], matching the underlying `AraEyebility` readability dataset [329] and metadata-verified consonant-vs.-vowel diacritic dissociation studies [285].

Real-world print taxonomies dismantle the voweled-versus-unvoweled binary and validate `H2C`. Boundary-paradigm experiments show skilled readers extract morphological roots parafoveally [279], while Hallberg documented six empirical partial-diacritization modes across modern typeset Arabic books [328]. ElNokrashy et al. [46] formalized Context-Contrastive Partial Diacritization (CCPD) and proved behaviorally that "partially marked text is often easier to read than fully marked text, and sometimes easier than plain text" [46].

**Table 1.2: ACH Debate 2 Adjudication Matrix for Arabic Short-Vowel Diacritic Policy**

| Diagnostic Evidence Lineage | H2A (Permanent Full *Ḥarakāt*) | H2B (Early Unvoweled Text) | H2C (Staged Fading + Selective Partial) | Operational Curriculum Verdict |
| :--- | :--- | :--- | :--- | :--- |
| English-L1 VT vs. UVT trial (`N = 54`, 3 levels) [327] | Consistent | Strongly refutes | Strong fit | Mandate full internal *ḥarakāt*, *shadda*, and *sukūn* in A1 and A2 (`L0` to `L2`). |
| Accuracy trials, `MAWRID`, and 26-study `PRISMA` review [40], [45] | Consistent | Strongly refutes | Strong fit | Model short-vowel benefit as conditional on lexical-morphological maturity. |
| Hermena eye-tracking and `AraEyebility` gaze audits [39], [43] | Strongly refutes | Consistent | Strong fit | Strip redundant full *ḥarakāt* before C1 to avoid oculomotor crowding. |
| Six print modes and `CCPD` behavioral trial [46], [328] | Strongly refutes | Weakens | Strong fit | Bridge B1 and B2 with selective passive and *shadda* partial diacritization. |

*Note: Adjudicated across nine high-quality empirical lineages (`0` unexplained inconsistencies for `H2C` vs. `2` strong refutations against `H2A`, and `2` strong refutations plus `1` weakening item against `H2B`); companion `WildDiacs` six-genre disambiguation audits [298] further anchor authentic partial print.*

#### Four-Stage Diacritic Fading Schedule & L2 Caveats

Implementing `H2C` across `L0.09` through `L8` drops unwritten case endings first while preserving lexical and passive cues until root-pattern priors mature. Table 1.3 demonstrates the four-stage transformation on a high-homography clause meaning "The student wrote the report, then the final report was written."

**Table 1.3: Four-Stage Progressive Diacritic Fading Schedule (`A1` to `C1`)**

| Stage & Layers | Arabic Orthographic Rendering | Diacritics Retained & Pedagogical Role | Disambiguation & Error Guardrail |
| :--- | :--- | :--- | :--- |
| **Stage 1: A1 (`L0` to `L1`)** | `كَتَبَ الطَّالِبُ التَّقْرِيرَ، ثُمَّ كُتِبَ التَّقْرِيرُ النِّهَائِيُّ` | Full internal *ḥarakāt*, *shadda*, *sukūn*, and final vowels; locks lexical phonology [327]. | Drills orthography rules banning illegal *alif* after `ة` (`*مَدِينَةًا` vs. `مَدِينَةً`) [3]. |
| **Stage 2: A2 to B1 (`L2` to `L3`)** | `كَتَبَ الطَّالِب التَّقْرِير، ثُمَّ كُتِبَ التَّقْرِير النِّهَائِيّ` | Internal stem vowels and *shadda* kept; unwritten final *iʿrāb* vowels dropped. | Matches pausal speech while keeping active `كَتَبَ` vs. passive `كُتِبَ` visible [328]. |
| **Stage 3: B2 (`L4` to `L6`)** | `كتب الطّالب التّقرير، ثمّ كُتِب التّقرير النّهائيّ` | `CCPD`-style selective passive `كُتِب` and *shadda* marks only [46]. | Eliminates passive garden paths without full-sentence visual crowding [39]. |
| **Stage 4: C1 (`L4`, `L8`)** | `كتب الطالب التقرير، ثم كتب التقرير النهائي` | Zero printed vowels; matches authentic unvoweled journalism and scholarship [298]. | Uses valency, animacy, and discourse priors (`تَقْرِير` cannot write) for passive recovery. |

*Note: Progressive schedule anchored in modern print modes [328], passive eye-tracking disambiguation [39], and `CCPD` behavioral results [46].*

One empirical caveat governs pacing. Controlled crowding eye-tracking sampled skilled L1 Arabic readers [39], [43], whereas English-L1 learners retained vowelized-textbook gains into advanced university tiers [327]. L2 curricula must therefore fade diacritics more gradually than L1 schools, preserving on-demand hover vocalization across B1 and B2 rather than forcing an abrupt drop. Analytic confidence is high for both A1-A2 facilitation and skilled-reader crowding, and moderate for the exact B1-to-B2 L2 transition trigger pending dedicated L2 eye-tracking RCTs. Controlled B2-C1 L2 eye-tracking trials proving fully diacritized MSA news yields faster reading with equal comprehension versus `CCPD` or unvoweled prose, or unvoweled ab initio cohorts matching VT peers [327] on novel-word decoding, would falsify `H2C`.

## 2. Root-and-Pattern Morphology, Nominal Constructs, Numerals & Case Architecture

### 2.1 Root-and-Pattern Templatic Morphology, Broken Plurals & Exemplar-to-Root Priming

#### Dual-Route Mental Lexicon & ACH Debate 4

Arabic word formation interleaves discontinuous triliteral (`ف-ع-ل`, *f-ʿ-l*) or quadriliteral (`ف-ع-ل-ل`) consonantal roots (*al-jadhr*, `الجَذْر`) with prosodic word-pattern templates (*al-wazn*, `الوَزْن`) encoding category, valency, voice, and number [3]. In 2026, Payne proved that Arabic's bounded three-to-four radical length makes left-to-right autosegmental association First-Order (FO) logically definable via parallel relational transductions [128]. Fassi Fehri's 2026 Distributed Morphology (DM) monograph likewise demonstrates empirical advantages for root-based lexical syntax over stem-only derivations [112].

This nonconcatenative structure anchors ACH Debate 4 among Day-1 pure abstraction (`H4A`), whole-word frequency-only storage (`H4B`), and a frequency-anchored exemplar-to-root hybrid with explicit guardrails (`H4C`). Building on classic three-tier autosegmental theory (verified via metadata [78]), cross-modal and masked priming shows consonantal roots and patterns act as abstract morphemes independent of semantics [86]. Clinical aphasia metathesis errors confirm that phonetically silent underlying glides (`و/ي`) resurface as overt consonants [89]. Magnetoencephalography (MEG) recordings further show that pattern semantic typicality modulates early temporal-lobe lexical access [288], decisively refuting whole-word-only storage (`H4B`).

Empirical L2 studies prove this decomposition requirement applies directly to adult learners. Testing 71 AFL learners across three tiers plus 24 native controls, Hansen [339] found unvoweled reading stalls after the intermediate tier unless learners extract root-pattern structure to replace omitted vowels. Neural priming localization confirms distinct morphemic brain responses [170], complementing metadata-verified auditory root-tracking MEG evidence [90].

#### Limits of Day-1 Pure Abstraction

Equally strong evidence refutes Day-1 pure abstraction (`H4A`). Although advanced English-L1 learners genuinely acquire abstract root decomposition [340], Arabic morphemic decomposition scales with root and pattern productivity (verified via metadata [338]), leaving sparse A1 vocabularies unable to triangulate abstract templates. Non-Semitic loanwords bypass root stripping via linear whole-word orthographic coding [337]. Masked priming experiments in 2024 also prove pure non-morphological orthographic similarity facilitates Arabic recognition without shared roots or patterns [284].

Critical consonant-bias reviews (verified via metadata [82]) and universal reading models [286] reinforce this dual-route view. Computer-Assisted Language Learning (CALL) verb diagnostics expose false root extraction (`قَالَ` → `*ق-ا-ل` instead of `{ق-و-ل}`; `اِتَّصَلَ` → `*ت-ص-ل` instead of `{و-ص-ل}`) when learners strip weak stems prematurely [341]. High-frequency derived forms also exhibit pervasive semantic opacity (`قَبِلَ` "accept", `قَبَّلَ` "kiss", `قَابَلَ` "meet", `اِسْتَقْبَلَ` "welcome"), defeating mechanical compositional deduction [3].

**Table 2.1: ACH Debate 4 Adjudication Matrix for Root-and-Pattern Sequencing**

| Diagnostic Evidence Lineage | H4A (Day-1 Abstraction) | H4B (Whole-Word Only) | H4C (Exemplar-to-Root Hybrid) | Operational Curriculum Verdict |
| :--- | :--- | :--- | :--- | :--- |
| L1 priming, aphasia glides, and `MEG` typicality [86], [89], [288] | Consistent | Strongly refutes | Strong fit | Teach roots and *awzān* explicitly as cognitive lexical units across `L1` to `L3`. |
| L2 reading stall and L2 discontinuous root sensitivity [115] | Consistent | Strongly refutes | Strong fit | Require root-pattern extraction before B2 unvoweled reading begins. |
| Loanword linearity and orthographic masked priming [284], [337] | Strongly refutes | Consistent | Strong fit | Anchor A1 in transparent exemplars alongside whole-word loanword guardrails. |
| `CALL` false root stripping and Form I-X opacity [3], [341] | Strongly refutes | Consistent | Strong fit | Defer weak-root *iʿlāl* to `L4` and flag semantically opaque verbs explicitly. |

*Note: Evaluated across twelve high-quality psycholinguistic, clinical, and L2 lineages (`0` unexplained inconsistencies for `H4C` vs. `2` strong refutations each against `H4A` and `H4B`).*

#### Broken Plurals, Deflected Agreement & L1 Decoding Guardrails

Four `L1` (`L1.01` to `L1.09`) structures operationalize exemplar-to-root progression. Form I verbal nouns (*maṣdar*) are lexically unpredictable across over 40 templates (`دِرَاسَة`, `كِتَابَة`), whereas derived Forms II through X follow deterministic templates (`تَفْعِيل`, `مُفَاعَلَة`, `إِفْعَال`, `تَفَعُّل`, `تَفَاعُل`, `اِنْفِعَال`, `اِفْتِعَال`, `اِفْعِلَال`, `اِسْتِفْعَال`) [3], mapped across 23,333 links in `Derivational ChainBank` [126]. Broken plurals (*jamʿ al-taksīr*) map singular stems onto iambic `CVCVV` templates (`مَكْتَب` → `مَكَاتِبُ`, `طَالِب` → `طُلَّابٌ`) [80], acquired concurrently with sound plurals by Egyptian children aged `1;7` to `3;7` [117].

Probabilistic neighborhood accounts (verified via metadata [91]) align with synchronic broken-plural prosodic spread [80] in showing speakers generalize templates from singular CV shape. Across nominal concord, MSA mandates feminine-singular deflected agreement on all non-human plurals (`كُتُبٌ كَبِيرَةٌ` `/kutubun kabiːratun/`, never `*كُتُبٌ كَبِيرُونَ`), while preserving strict concord on human plurals and non-human duals (`كِتَابَانِ جَدِيدَانِ`). Extending Gender-Number-Rationality (GNR) across over one million Arabic Treebank (ATB) pairs, Zaina, Khalifa, and Habash [129] modeled "plural-to-unit and unit-to-members shifts" via lexeme-level Aggregation (AGG), reducing agreement error by `38%` [129]. Learners must also master Sound Feminine Plural Accusative=Genitive syncretism (`رَأَيْتُ الطَّالِبَاتِ`, never `*رَأَيْتُ الطَّالِبَاتَ`) [134] and `-hu/-hi` clitic harmony (`فِي بَيْتِهِ`, never `*فِي بَيْتُهُ`), scaled across `CAMeL Morph MSA` [125].

**Table 2.2: Diagnostic L1 Morphological Decoding & Agreement Guardrails**

| L1 Target Mechanism | Well-Formed Diacritized MSA & IPA | Ungrammatical (`*`) Learner Trap | Pedagogical Guardrail (`L1` Action) |
| :--- | :--- | :--- | :--- |
| Transparent family `{ك-ت-ب}` | `كَتَبَ`, `كِتَابٌ`, `مَكْتَبٌ`, `كَاتِبٌ`, `مَكْتُوبٌ` | `*م-ك-ت` (parsing prefix `مَـ` as radical) [341] | Store 250 to 300 transparent derivatives before abstract servile stripping. |
| Non-Semitic loanwords | `بَرْنَامَجٌ` `/barnaːmadʒun/`, `دِيمُقْرَاطِيَّةٌ` | Blind triliteral stripping on borrowings [337] | Tag loanwords as whole-word orthographic entries in A1 decks. |
| Broken plural & deflection | `كُتُبٌ كَبِيرَةٌ` `/kutubun kabiːratun/` ("big books") | `*كُتُبٌ كَبِيرُونَ`; `*طَالِبُونَ` for `طُلَّابٌ` [3] | Pair iambic plural templates with categorical non-human f.sg. concord [129]. |
| Oblique fem. pl. & clitics | `رَأَيْتُ الطَّالِبَاتِ` `/raʔajtu tˤtˤaːlibaːti/`; `فِي بَيْتِهِ` | `*رَأَيْتُ الطَّالِبَاتَ`; `*فِي بَيْتُهُ` [3], [134] | Drill Sound Fem. Pl. `-āti` syncretism and `/i, iː, aj/` `-hi` harmony. |

*Note: Phonemic `/.../` transcriptions follow normative MSA; emphatic vowel backing (`[tˤɑːlɪbaːtɪ]`) applies per Section 1.2.*

Two empirical boundaries calibrate `L1`. Cross-modal L2 priming [340] sampled advanced learners, leaving the exact A1 family density needed for spontaneous root abstraction unmeasured, while classic prosodic circumscription and neighborhood generalization (metadata-verified [79], [87]) operate probabilistically rather than as a single English-style default. Spoken varieties such as Najdi also condition deflected plural agreement on verbal aspect rather than MSA's categorical non-human rule [97]. Analytic confidence is high for the dual-route mental lexicon and MSA deflected agreement, and moderate for the exact A1-to-A2 transition threshold. Controlled A1 trials proving Day-1 weak-root *iʿlāl* and all-10-*awzān* abstraction beats exemplar clustering followed by A2 root extraction would falsify `H4C`.

### 2.2 Idafa Construct Chains, Diptotes, Nominal Frames & Reverse Numeral Polarity

#### Definiteness, *Iḍāfa* Construct Chains & Diptote Reversion

English-L1 transfer breaks four high-frequency Layer 2 (`L2.01`, `L2.02`, `L2.04` to `L2.09`) domains because English relies on analytic *of* possession, pre-head modifiers, overt present *is*, and linear numeral concord. Arabic separates Definite (`Definite=Def`), Indefinite (`Ind`), and Construct (`Cons`) states [133], enforcing complementary distribution between `الـ` and *tanwīn* (`*الكِتَابٌ` is ungrammatical) [3]. Inside a true *iḍāfa* construct chain (`مُضَاف + مُضَاف إِلَيْهِ`), the head strips `الـ`, *tanwīn*, and dual or plural `-n`, governs an obligatory Genitive annex, inherits definiteness leftward, and blocks intervening adjectives (`كِتَابُ الطَّالِبِ الجَدِيدُ`, never `*الكِتَابُ الطَّالِبِ` or `*كِتَابُ الجَدِيدُ الطَّالِبِ`) [99], [123]. Phase-based Determiner Phrase (DP) syntax derives this adjacency and post-chain adjective case concord via `N` to `D` movement and Agree [123].

True *iḍāfa* contrasts sharply with false adjectival *iḍāfa* (`الإِضَافَة غَيْر الحَقِيقِيَّة`), where a modifying adjective or participle governing a definite noun takes `الـ` on a definite head (`الطَّالِبُ الحَسَنُ الوَجْهِ` "the handsome-faced student"; `الطَّالِبُ الطَّوِيلُ القَامَةِ` "the tall student") [105]. Linguistic Data Consortium (LDC) treebank guidelines codify this across 10 subclasses spanning True *Iḍāfa* Constructions (TIC), False *Iḍāfa* Constructions (FIC), and Grammatical *Iḍāfa* Constructions (GIC) covering quantifiers, numerals, and nominal *ẓurūf* [105], paralleling descriptive modern Arabic usage [74].

Arabic diptotes (*mamnūʿ min al-ṣarf*: ultimate broken plurals `مَدَارِسُ`, elatives `أَكْبَرُ`, color `أَحْمَرُ`, and many proper names) take zero *tanwīn* and collapse Genitive into `-a` when indefinite and non-construct (`فِي مَدَارِسَ كَثِيرَةٍ`, never `*فِي مَدَارِسٍ`) [3]. Adding `الـ` or placing a diptote in construct head position restores Genitive `-i` immediately (`فِي المَدَارِسِ`, `فِي مَدَارِسِ المَدِينَةِ`), echoing Proto-Arabic morphosyntax where feminine `-at` itself originated as a diptote [111].

#### Verbless Frames, Elatives & Reverse Numeral Polarity

Present-tense Arabic nominal sentences (`جُمْلَة اسْمِيَّة`) take zero overt copula (`الطَّقْسُ جَمِيلٌ`; English-calqued `#الطَّقْسُ يَكُونُ جَمِيلًا` is pragmatically infelicitous for neutral present states), front predicates before bare indefinite subjects (`فِي الغُرْفَةِ طَالِبٌ`), and negate via `لَيْسَ` plus an Accusative predicate (`لَيْسَ الطَّقْسُ بَارِدًا`, never `*لَيْسَ الطَّقْسُ بَارِدٌ`) [3], [100]. Between two definite phrases, a third-person pronoun of separation (*ḍamīr al-faṣl*: `مُحَمَّدٌ هُوَ المُدِيرُ`) marks equational predication with syntax distinct from verbal `كَانَ` [107]. True prepositions (`حُرُوف الجَرّ`) likewise separate from Accusative nominal *ẓurūf* that shift to Genitive after prepositions (`مِنْ تَحْتِ الطَّاوِلَةِ`), while root-derived synthetic elatives (`أَفْعَلُ مِنْ`) stay masculine singular and yield to periphrastic `أَكْثَرُ + Acc tamyīz` on participles and colors [113].

**Table 2.3: Diagnostic L2 Nominal-Syntax Contrasts Separating Grammaticality (`*`) & Register (`#`)**

| L2 Nominal Frame | Well-Formed MSA Form & Phonemic IPA | Ill-Formed (`*`) or Infelicitous (`#`) Transfer | Governing Structural Law |
| :--- | :--- | :--- | :--- |
| True vs. False *Iḍāfa* | `كِتَابُ الطَّالِبِ الجَدِيدُ`; `الطَّالِبُ الحَسَنُ الوَجْهِ` | `*الكِتَابُ الطَّالِبِ`; `*كِتَابُ الجَدِيدُ الطَّالِبِ` | True `TIC` strips `الـ` and bars intrusion; adjectival `FIC` takes `الـ` on definite heads [105]. |
| Diptote reversion | `فِي مَدَارِسَ كَثِيرَةٍ` → `فِي المَدَارِسِ` `/fiː lmadaːrisi/` | `*فِي مَدَارِسٍ`; `*فِي مَدَارِسِ كَثِيرَةٍ` [3] | Indefinite non-construct diptotes take Gen `-a` (no *tanwīn*); `الـ` or construct restores `-i`. |
| Verbless clause & `لَيْسَ` | `الطَّقْسُ جَمِيلٌ`; `مُحَمَّدٌ هُوَ المُدِيرُ`; `لَيْسَ الطَّقْسُ بَارِدًا` | `#الطَّقْسُ يَكُونُ جَمِيلًا`; `*لَيْسَ الطَّقْسُ بَارِدٌ` [100] | Zero present copula; `PRON` separates definite equals [107]; `لَيْسَ` assigns Acc predicate. |
| Elatives & *ẓurūf* | `القَاهِرَةُ أَكْبَرُ مِنْ دِمَشْقَ`; `مِنْ تَحْتِ الطَّاوِلَةِ` | `*القَاهِرَةُ كُبْرَى مِنْ دِمَشْقَ`; `*أَحْمَرُ مِنْ` [113] | Comparative `أَفْعَلُ مِنْ` stays invariable m.sg.; color/derived stems require `أَكْثَرُ/أَشَدُّ + Acc`. |

*Note: Asterisk (`*`) marks MSA syntactic or morphological ungrammaticality; hash (`#`) marks pragmatic or register infelicity in neutral present assertions.*

Arabic cardinal numerals combine singular-keyed reverse gender polarity with multi-tier case switching. Alqarni reanalyzes `3` to `10` polarity under Distributed Morphology as morpheme polarity triggered by singular count-noun morphology [108], explaining why masculine singular `جُنَيْهٌ` ("pound") requires feminine `خَمْسَةُ جُنَيْهَاتٍ` despite its sound feminine plural (`*خَمْسُ جُنَيْهَاتٍ` is ungrammatical) [3].

For compound numerals `11` to `19`, Al-Bataineh proves they form phrasal copulative compounds licensed by inherent Accusative inside Numerically Quantified Phrases (NQPs) [122]. That analysis resolves why indeclinable `-a -a` numeral subjects still trigger Nominative clausal agreement while assigning Accusative singular to the counted noun.

**Table 2.4: MSA Cardinal Numeral Polarity & Counted-Noun Case-Switching Table (`1` to `100+`)**

| Range | Gender Polarity (Keyed to Singular!) | Counted Noun (*Maʿdūd*) | Diacritized Example & IPA | Classic L2 Trap (`*`) & Rule |
| :--- | :--- | :--- | :--- | :--- |
| **`1` to `2`** | Matches singular gender | Sg. (`1`) / Dual (`2`), clause case | `كِتَابٌ وَاحِدٌ` `/kitaːbun waːħidun/` | Postnominal agreeing adjective. |
| **`3` to `10`** | **Reverse** of singular gender [108] | Genitive Plural (*iḍāfa*) | `ثَلَاثَةُ كُتُبٍ`; `خَمْسَةُ جُنَيْهَاتٍ` | Reject `*ثَلَاثُ كُتُبٍ` and `*خَمْسُ جُنَيْهَاتٍ`. |
| **`11` to `12`** | Both digits **match** singular | Accusative Singular | `أَحَدَ عَشَرَ كِتَابًا` `/ʔaħada ʕaʃara kitaːban/` | `11` indecl. `-a -a`; `12` declines dual `اثْنَا/اثْنَيْ`. |
| **`13` to `19`** | Units **reverse**, tens **match** | Accusative Singular | `خَمْسَةَ عَشَرَ كِتَابًا` `/xamsata ʕaʃara kitaːban/` | Indeclinable `-a -a` inherent Acc `NQP` [122]. |
| **`20` to `99`** | Tens invariant; units `1-2`/`3-9` | Accusative Singular | `عِشْرُونَ كِتَابًا` `/ʕiʃruːna kitaːban/` | Reject `*عِشْرُونَ كُتُبٍ`; tens decline `ـُونَ/ـِينَ`. |
| **`100` to `1000+`** | `مِئَة/أَلْف` gender-invariant | Genitive Singular (*iḍāfa*) | `مِئَةُ كِتَابٍ` `/miʔatu kitaːbin/` | Reject `*مِئَةُ كُتُبٍ`; last two digits rule above `100`. |

*Note: Synthesized from normative MSA grammar [3] and formal Distributed Morphology numeral syntax [108]; `11` to `19` inherent Accusative follows Al-Bataineh's `NQP` framework.*

Register variation qualifies two rules cleanly. Journalistic MSA increasingly permits coordinated shared-genitive *iḍāfa* heads (`قِيَادَةُ وَإِدَارَةُ المَشْرُوعِ`) despite classical purist objections [74], while spoken varieties level `3` to `10` reverse polarity and drop `11` to `19` endings (contextualized via metadata-verified dialect syntax [75], [109]). Curricula anchor `L2` in normative written MSA while tagging journalistic shared-head constructs in `L8` and dialectal leveling in `L7`. Analytic confidence is high across seven high-quality syntax and treebank lineages, falsifiable only if prestige MSA corpora showed double-definite *iḍāfa* heads or unreversed `3` to `10` numeral gender were grammatical.

### 2.3 Three-Case Irab vs. Pausal Spoken MSA & Orthographically Visible Case

#### ACH Debate 3: Native *Iʿrāb* Reality vs. Written Cue Validity

ACH Debate 3 adjudicates whether an Arabic curriculum should drill full non-pausal spoken *iʿrāb* (`الإِعْرَاب` `/alʔiʕraːb/`) from A1 (`H3A`), abolish case and mood completely (`H3B`), or pair pausal spoken MSA (*waqf*) with orthographically visible and receptive case mastery (`H3C`). Empirical native-speaker data decisively refute Week-1 full spoken *iʿrāb* (`H3A`). In a 2024 read-aloud study of 18 skilled native readers, Hallberg and Wennerholm [334] documented only `6.4%` of prescriptively expected Case and Mood Inflections (CMI) alongside roughly `20%` normative error. They concluded that "reading without CMI may be a more appropriate benchmark for reading proficiency than is reading with CMI" [334]. Processability Theory (PT) confirms adult learners proceduralize inter-phrasal inflection very late [271], while visual-world eye-tracking (`18` L1 vs. `40` L2 speakers) proves delayed real-time L2 inflectional prediction [335].

Unscripted formal spoken MSA corpus analysis reinforces this ceiling: native speakers produce endings sporadically under covert constraints favoring enclitic stems and lexicalized `-an` while dropping endings on `al-`-nouns and adjectives [333]. Longitudinal L2 Arabic PT studies [272] and cross-L1 morphosyntax monographs (verified via metadata [273], triangulated with offline agreement testing [118]) confirm persistent spoken omission despite classroom drilling.

Controlled eye-tracking and written MSA syntax equally decisively refute total case abolition (`H3B`). Tracking 29 native Arabic readers, Hallberg and Niehorster [110] found replacing Nominative `-ūn` with oblique `-īn` on sound masculine plural subjects caused zero gaze penalty, whereas omitting indefinite Accusative `ـًا` (`-an`) on direct objects significantly disrupted reading and increased regressions. Their finding confirms that "only some forms of case marking are required in the grammar used by readers for parsing written text" [110]. Abolishing case and mood also breaks written grammaticality wherever inflection alters consonant or long-vowel letters (`*لَمْ يَكُونُ`, `*لَنْ يَكْتُبُونَ`, `*لَمْ يَمْشِي`) [3] and triggers agent-patient reversals on Object-Verb-Subject (OVS) clauses (`شَاهَدَ الطَّالِبَ الأُسْتَاذُ` "The professor saw the student").

**Table 2.5: ACH Debate 3 Adjudication Matrix for Spoken vs. Written *Iʿrāb* Policy**

| Diagnostic Evidence Lineage | H3A (Full Spoken *Iʿrāb* A1+) | H3B (Abolish *Iʿrāb*) | H3C (Pausal Speech + Visible/Receptive) | Operational Curriculum Verdict |
| :--- | :--- | :--- | :--- | :--- |
| Native read-aloud (`N = 18`: `6.4%` CMI, `~20%` error) [334] | Strongly refutes | Consistent | Strong fit | Make pausal *waqf* spoken MSA the realistic A1 to B2 oral default. |
| Unscripted formal spoken MSA corpus selectivity [333] | Strongly refutes | Neutral | Strong fit | Teach covert speaking norms (`-an` adverbs, enclitics) over uniform endings. |
| `PT` bottlenecks and visual-world eye-tracking (`N = 58`) [272], [335] | Strongly refutes | Consistent | Strong fit | Protect A1 to B1 working memory from unwritten short case vowels aloud. |
| Eye-tracking (`N = 29`: null `-ūn/-īn` vs. Acc `ـًا` cost) [110] | Weakens | Strongly refutes | Strong fit | Mandate A2 written production and parsing of indefinite Accusative `ـًا`. |
| Written mood/case letters and `OVS` fronting syntax [3] | Consistent | Strongly refutes | Strong fit | Drill visible dual/plural/Five-Noun/jussive orthography plus `OVS` parsing. |

*Note: Adjudicated across five high-quality empirical lineages (`0` unexplained inconsistencies for `H3C` vs. `3` strong refutations plus `1` weakening item against `H3A`, and `2` strong refutations against `H3B`).*

#### Eight-Subclass Orthographic Triage & Register Boundaries

Executing `H3C` in `L2.03` requires triaging all eight Arabic nominal declensional classes [143] plus visible verbal mood suffixes by orthographic salience, reflecting how Arabic case and focus interact selectively across formal and spoken varieties [119]. Learners drill visible consonant and long-vowel markers productively from A2 while defaulting unwritten final short vowels to pausal *waqf* in A1 to B2 conversation.

**Table 2.6: Eight-Subclass Nominal & Verbal *Iʿrāb* Orthographic Triage Chart (`H3C`)**

| Declension or Mood Class | Orthographically Visible (Unvoweled Print) | Diacritized Contrast (Nom / Acc / Gen or Mood) | A2 to B2 Production & Speech Policy (`H3C`) |
| :--- | :--- | :--- | :--- |
| **1. Triptote Sg. & Broken Pl.** | Indefinite Accusative **`ـًا`** *alif* seat only | `كِتَابٌ` / **`كِتَابًا`** / `كِتَابٍ` | **Mandatory written `ـًا`** [110]; pausal *waqf* (`[kiˈtaːb]`) aloud; parse `OVS`. |
| **2. Diptote** (*mamnūʿ*) | Zero *tanwīn*; zero Acc *alif* | `مَدَارِسُ` / `مَدَارِسَ` / `مَدَارِسَ` (def. `-i`) | Never write `*مَدَارِسًا`; apply re-triptotization in formal `L8` reading [3]. |
| **3. Sound Feminine Plural** | Invariant `ـات` in unvoweled print | `طَالِبَاتٌ` / `طَالِبَاتٍ` / `طَالِبَاتٍ` | Enforce Acc=Gen `-āti(n)` in vocalized drills; pausal `[-aːt]` aloud [134]. |
| **4. Dual** (*al-muthannā*) | **Fully visible** (`ـان` vs. `ـين`, construct `ـا/ـي`) | `طَالِبَانِ` / `طَالِبَيْنِ` / `طَالِبَيْنِ` | **Mandatory written and spoken contrast** from A2 (`-ān` vs. `-ayn`). |
| **5. Sound Masculine Plural** | **Fully visible** (`ـون` vs. `ـين`, construct `ـو/ـي`) | `المُعَلِّمُونَ` / `المُعَلِّمِينَ` / `المُعَلِّمِينَ` | **Mandatory written MSA**; note oblique `-īn` tolerance in reading [110]. |
| **6. Five Nouns** (*khamsa*) | **Fully visible** long vowels in construct | `أَبُوهُ` / `أَبَاهُ` / `أَبِيهِ` (`ذُو/ذَا/ذِي`) | **Mandatory written and spoken contrast** when singular and construct [3]. |
| **7. Defective** (*manqūṣ*) | **Visible** `ي` drop in indef. Nom/Gen vs. `ـيًا` | `قَاضٍ` / `قَاضِيًا` / `قَاضٍ` (def. `القَاضِي`) | **Mandatory written spelling** (`قَاضٍ` vs. `قَاضِيًا`) at B1 (`L4.06`). |
| **8. Shortened** (*maqṣūr*) | Invariant `ـى` (`ـا` with suffixes) | `المُسْتَشْفَى` (invariant `/aː/`) | Zero case-ending burden; track *alif maqṣūra* orthography only. |
| **9. Verbal Mood Letters** | **Fully visible** `ن`-drop & weak truncation | `يَكْتُبُونَ` → `لَمْ يَكْتُبُوا`; `يَمْشِي` → `لَمْ يَمْشِ` | **Mandatory A2/B1 production**; blocks `*لَمْ يَكْتُبُونَ` and `*لَمْ يَمْشِي`. |

*Note: Triaged from normative MSA declension grammar [3] and native eye-tracking cue validity [110].*

> [!warning] Register Boundary and OVS Misparsing Trap
> Adopting pausal *waqf* in A1 to B2 speech never permits dropping visible case in writing. Omitting indefinite Accusative `ـًا` disrupts native parsing [110], dropping jussive letters yields ungrammatical MSA (`*لَمْ يَكُونُ`, `*لَمْ يَمْشِي`), and liturgical Quranic recitation, legal reading, classical poetry, and formal broadcasts still require categorical spoken *iʿrāb* in `L8` [74].

Head-to-head classroom RCTs comparing `H3C` against `H3A` under equal instructional hours remain scarce, yet native read-aloud baselines [334] already falsify `H3A`'s claim that fluent spoken MSA requires uniform vocalization. High analytic confidence supports `H3C` across five high-quality corpus, eye-tracking, and SLA lineages (including metadata-verified L2 PT and morphosyntax monographs [167], [171]). Controlled longitudinal AFL trials proving obligatory Week-1 spoken *iʿrāb* beats `H3C` on spontaneous fluency and attrition, or showing zero-case learners match `H3C` peers on B2-C1 journalism with `OVS` clauses (`شَاهَدَ الطَّالِبَ الأُسْتَاذُ`), *ḥāl* accusatives, and jussive conditionals, would falsify this architecture.

## 3. Verbal Inflection, Moods, Negation, Derived Forms I-X and Weak-Root Morphophonology

### 3.1 Sound Conjugation, Aspect, Mood, Negation and Internal vs. Periphrastic Passive

Modern Standard Arabic (MSA) organizes finite verbs around two stems rather than a three-way English tense split [3]. The suffix-inflected perfective (`المَاضِي`, *al-māḍī*, `كَتَبَ` *kataba* `/kataba/`, "he wrote") and prefix-suffix imperfective (`المُضَارِع`, *al-muḍāriʿ*, `يَكْتُبُ` *yaktubu* `/jaktubu/`, "he writes") span 13 person-number-gender slots encoding relative tense and aspect [148]. Generative analyses demonstrate that the imperfective acts as an unmarked default stem lacking inherent tense until external particles parameterize it [100], [152]. Form I sound roots follow six lexical stem-vowel ablaut classes (`a-u`, `a-i`, `a-a`, `i-a`, `u-u`, `i-i`), unified by guttural lowering and the Guerssel-Lowenstamm apophonic chain [166]. Early second-language (L2) comprehension of the perfective interacts directly with these aspectual and morphological cues [178].

Analytical auxiliaries build fine temporal and modal contrasts onto this bipartite core. Future `سَـ` (*sa-*) and `سَوْفَ` (*sawfa*) select the Indicative imperfective, while `كَانَ` (*kāna* `/kaːna/`) constructs past progressive and pluperfect clauses. Grammaticalized `قَدْ` (*qad* `/qad/`) splits cleanly between assertive perfect (`قَدْ كَتَبَ`, "he has already written") and epistemic possibility (`قَدْ يَكْتُبُ`, "he may write") [181]. Imperfective verbs mark Indicative (`-u`), Subjunctive (`-a`), and Jussive (`-∅`), deleting final `-n` on the Five Verbs (`الأَفْعَال الخَمْسَة`) while leaving feminine plural `-na` invariant (`يَكْتُبْنَ`) [143]. Sentential negation fuses tense and mood onto negative heads via tense checking: `لَا` selects Indicative present, `لَمْ` carries past tense on the Jussive, `مَا` negates perfectives, and `لَنْ` replaces future markers on the Subjunctive [151]. Prohibitive `لَا` governs second-person Jussives, whereas `لَيْسَ` negates nominal clauses.

Imperatives derive deterministically from second-person Jussives in three steps. Delete prefix `تَـ`/`تُـ` and output the stem directly when its onset is voweled (`دَرِّسْ` `/darris/`) [3]. For vowelless `#CC-` onsets, prefix prosthetic *hamzat al-waṣl* (`اُـ` before Form I `u`-stems, `اِـ` elsewhere), except Form IV, which restores non-eliding *hamzat al-qaṭʿ* `أَـ` (`أَكْرِمْ` `/ʔakrim/`, connected `[waʔakrim]`). Open computational lexicons verify these sound paradigms exhaustively, spanning `135,232` fully diacritized verb rows in `UniMorph ara_atb` [134] and deterministic rules in `Qutrub` [192]. English reliance on unitary *not* with *do*-support triggers systematic English-L1 transfer errors on fused negation, Five-Verb `-n` deletion, and unvoweled passives.

**Sound Verb Tense-Mood Negation, Imperative and Passive Contrast Matrix**

| Construction | Grammatical MSA (Script, Translit., IPA) | English-L1 Trap (`*` vs. `#`) | Curriculum & Register Decision |
| :--- | :--- | :--- | :--- |
| Present negation | `لَا يَكْتُبُ` (*lā yaktubu* `/laː jaktubu/`, Indicative) | `*لَا ذَهَبْتُ` | Restrict `لَا` strictly to Indicative present or habitual frames [3]. |
| Past negation | `لَمْ يَكْتُبْ` (*lam yaktub* `/lam jaktub/`, Jussive); `مَا كَتَبَ` | `*لَمْ كَتَبَ`, `*لَا كَتَبَ` | Teach `لَمْ` as carrying past tense on the default stem [151]. |
| Future negation | `لَنْ يَكْتُبَ` (*lan yaktuba* `/lan jaktuba/`, Subjunctive) | `*لَنْ سَيَكْتُبَ` | Replace `سَـ`/`سَوْفَ` completely with `لَنْ` plus Subjunctive [189]. |
| Five-Verb drop | `لَمْ يَكْتُبُوا` (*lam yaktubū* `/lam jaktubuː/`) | `*لَمْ يَكْتُبُونَ` | Drill `-n` deletion and silent *alif* after `أَنْ`, `لَنْ`, `لَمْ` [188]. |
| Imperative rule | `اُكْتُبْ` (`u`-stem *waṣl*, `[waktub]`), `اِجْلِسْ`, `أَكْرِمْ` (*qaṭʿ*) | `*اِكْتُبْ`, `*اَكْرِمْ` | Derive from second-person Jussive; isolate Form IV *qaṭʿ* early [125]. |
| Passive voice | `كُتِبَ التَّقْرِيرُ` (`/kutiba ttaqriːru/`) vs. `تَمَّتْ كِتَابَةُ التَّقْرِيرِ` | `#كُتِبَ التَّقْرِيرُ مِنْ قِبَلِ اللَّجْنَةِ` | Separate Classical passive, media `تَمَّ`, and `#مِنْ قِبَلِ` [176]. |

*Note: Examples trace `{ك-ت-ب}`, `{ج-ل-س}`, and Form IV `{ك-ر-م}` across L3.01 to L3.06; `*` marks ungrammatical MSA and `#` marks purist-contested journalistic calques (documented across descriptive and corpus studies).*

Passivization highlights a sharp tension between unvoweled legibility and classical norms. The internal vocalic passive (`المَبْنِي لِلْمَجْهُول`, *al-mabnī li-l-majhūl*) imposes perfective `u-i` (`فُعِلَ`, `كُتِبَ` `/kutiba/`) and imperfective `u-a` (`يُفْعَلُ`, `يُكْتَبُ` `/juktabu/`), remaining blocked on intransitive Forms VII and IX [187]. Because vowel melodies disappear in ordinary print (`كتب التقرير` looks identical in active and passive), modern media shifts heavily toward unambiguous periphrastic `تَمَّ` (*tamma*) plus verbal noun (*maṣdar*) and agentive `مِنْ قِبَلِ` (*min qibali*, "by") [74].

Empirical Jordanian newspaper audits show purist stylists still censure agentive `مِنْ قِبَلِ` on internal passives (`#قُتِلَ مِنْ قِبَلِ`) as a European calque [176]. Early Christian Arabic manuscripts likewise verify mood retention across strong and weak stems [188], while a `150,000`-word Jordanian child corpus tracks separate acquisition trajectories for verbal and verbless negation [184].

Spoken Arabic varieties diverge further by replacing productive vocalic passives with lexical affixal `in-` and `t-` templates [155]. Metadata-verified reference grammars document these competing classical, journalistic, and dialectal passive domains cleanly [73].

> [!warning] Register Tagging and Sound-First Sequencing Boundary
> Explicit register tags separate ungrammatical `*` mood and negation violations from purist-contested `#` agentive passives and spoken `t-` mediopassives [175]. High analytic confidence backs completing sound triliteral conjugation in L3.01 to L3.06 before weak-root alternations in L4, consistent with tense typology [146] and metadata-verified modern reference descriptions [73]. Controlled L2 trials showing Day-1 weak-plus-sound verb paradigms or abolished mood negation improve B1 accuracy would falsify this staging.

### 3.2 Derived Verb Forms II to X, Form VIII Assimilation and Semantic Opacity

Derived Verb Forms II through X (`الأَوْزَان`, *al-awzān*, `فَعَّلَ` to `اِسْتَفْعَلَ`) compress Arabic's core valency architecture around regular templates [3]. Forms II (`فَعَّلَ` `/faʕʕala/`) and IV (`أَفْعَلَ` `/ʔafʕala/`) drive causative and intensive expansion, supporting full ditransitive double-object alternations on transitive roots [174]. Form III (`فَاعَلَ` `/faːʕala/`) encodes associative action, while Forms V through VIII derive reflexive, reciprocal, and mediopassive counterparts [193]. Form IX (`اِفْعَلَّ`) marks inchoative colors or defects, and Form X (`اِسْتَفْعَلَ`) conveys requestative or estimative meaning. Unlike lexically varied Form I verbal nouns, Forms II through X yield deterministic *maṣdar*s and `مُـ`-prefixed participles, linked across `23,333` entries in the `Derivational ChainBank` [126]. Spontaneous child corpora (`n = 133`, ages `2;6` to `8;0`) confirm morphological transparency and semantic complexity jointly pace verb-pattern emergence [173].

Deterministic assimilation inside Form VIII (`اِفْتَعَلَ` `/ʔiftaʕala/`) obscures unvoweled roots whenever curricula omit explicit drills. Because infix `-t-` contacts the first root consonant (`C1`), emphatics `ص`, `ض`, `ط`, and `ظ` force emphatic `ط` (`/tˤ/`, `اِصْطَبَرَ` `/ʔisˤtˤabara/`, `اِضْطَرَّ` `/ʔidˤtˤarra/`) [143]. Voiced coronals `د`, `ذ`, and `ز` voice `-t-` to `د` (`/d/`, `اِزْدَادَ` `/ʔizdaːda/`), while initial glides `و` and `ي` plus lexicalized `أَخَذَ` assimilate totally into `تّ` (`/tt/`, `اِتَّصَلَ` `/ʔittasˤala/`, `اِتَّخَذَ` `/ʔittaxaða/`) [194]. Quadriliterals (`فَعْلَلَ` Iq and `تَفَعْلَلَ` IIq) also remain actively productive, spanning over `250` Kuwaiti Arabic verbs for expressive reduplication and loanwords [190]. Adolescent writing across three scripts (`n = 78`) further shows orthography shapes derived verb-pattern richness [182].

**Derived Verb Valency Cascade, Semantic-Opacity Guardrail and Form VIII Assimilation**

| Pattern Category | Arabic Teaching Forms (Diacritized, IPA) | Ungrammatical (`*`) or False Guess | Curriculum Tagging Decision |
| :--- | :--- | :--- | :--- |
| Transparent `{ع-ل-م}` | `عَلِمَ` I → `عَلَّمَ` II → `تَعَلَّمَ` V → `أَعْلَمَ` IV → `اِسْتَعْلَمَ` X | Overextending compositional rules | Anchor initial L3.07 to L3.09 drills on transparent clusters [125]. |
| Opaque `{ق-ب-ل}` | `قَبِلَ` ("accept"), `قَبَّلَ` ("kiss"), `قَابَلَ` ("meet"), `أَقْبَلَ` ("approach"), `اِسْتَقْبَلَ` ("welcome") | False guess (*"cause to accept"*) | Tag opaque lemmas (`اِشْتَغَلَ` "work") for whole-word storage [86]. |
| Form VIII `-t-` rules | `صَبَرَ` → `اِصْطَبَرَ` (`/ʔisˤtˤabara/`), `ضَرَبَ` → `اِضْطَرَبَ`, `زَادَ` → `اِزْدَادَ`, `وَصَلَ` → `اِتَّصَلَ`, `أَخَذَ` → `اِتَّخَذَ` | `*اِصْتَبَرَ`, `*اِوْتَصَلَ`, `*اِزْتَادَ` | Drill emphatic, voiced, and glide assimilation before lookup [194]. |
| Quadriliterals Iq/IIq | `تَرْجَمَ / يُتَرْجِمُ` (`/tardʒama/`, "translate"); `تَدَهْوَرَ` (`/tadahwara/`) | Forcing 3-radical stripping | Teach `فَعْلَلَ` and `تَفَعْلَلَ` explicitly in L3.10 [190]. |

*Note: Covers sound Forms II through X and quadriliterals (L3.07 to L3.10), separating regular morphophonological derivation from lexicalized semantic opacity (documented across reference grammars, MEG studies, and Derivational ChainBank).*

Traditional textbooks frequently over-promise Form I-to-X semantic predictability, inducing false guesses on lexicalized stems like `قَابَلَ` ("meet/interview") or `اِشْتَغَلَ` ("work"). Experimental evidence cleanly separates template structure from semantic transparency. Magnetoencephalography (MEG) recordings show derivational pattern typicality modulates early temporal-lobe access [288], and cross-modal priming confirms proficient L2 learners decompose derived Arabic words [340]. Publisher metadata on Arabic priming further links decomposition strength to root and pattern productivity [338]. Meanwhile, spoken varieties prune Classical Forms IV and IX, shifting causatives onto Form II and anticausatives onto Form VII or labile stems [74], [156].

Vowel-lengthening Forms III and VI retain distinct associative and reciprocal argument frames across MSA [157]. Because Forms IV, VIII, and X interact tightly with weak glides (`أَقَامَ`, `اِخْتَارَ`, `اِسْتَفَادَ`), L3.07 through L3.10 establish sound patterns first before handing weak stems to L4.08 and dialectal shifts to L7 [135]. High analytic confidence supports teaching transparent clusters while tagging opaque lemmas explicitly. Controlled vocabulary trials showing mechanical Form-label semantic deduction beats explicit transparent-versus-opaque tagging on unseen B1-B2 journalism would falsify this design.

### 3.3 Weak, Doubled and Hamzated Morphophonology and Unvoweled Reconstruction

Weak, doubled, and hamzated verbs (`الأَفْعَال المُعْتَلَّة`, *al-afʿāl al-muʿtalla*, L4.01 to L4.09) look irregular only when taught as disconnected tables. MSA's ban on non-pausal superheavy `*CVVC` closed syllables (L0.08) and Obligatory Contour Principle (OCP) constraints compress all seven triliteral classes into four deterministic laws [2], [164]. Whenever a consonant-initial suffix or Jussive *sukūn* closes a hollow syllable, its medial long vowel shortens (`قَالَ` `/qaːla/` → `قُلْتُ` `/qultu/`, `لَمْ يَقُلْ` `/lam jaqul/`). Whenever a consonant-initial suffix hits a doubled stem (`C2 = C3`), the geminate splits (`مَرَّ` `/marra/` → `مَرَرْتُ` `/marartu/`). Assimilated `C1 = و` roots drop `و` in `i`-imperfectives (`وَصَلَ` → `يَصِلُ` → `صِلْ`), and defective `C3 = و/ي` roots truncate final glides in the Jussive (`لَمْ يَمْشِ` `/lam jamʃi/`). Clinical aphasia data confirm silent glides resurface in metathesis errors [89], while metadata-verified morphology debates underlying glides against lexical phonological indices [83].

Missing short vowels and *shadda* collapse elided weak roots into identical two-consonant skeletons in print. Self-paced reading (`n = 41` adult L2 learners, 44 sentences) shows omitted *ḥarakāt* systematically trigger verb garden paths [116]. Large Language Models (LLMs) fail the same inflections across over `600,000` instances in `YallaMorph`, stumbling on weak and cliticized verbs [131]. By contrast, deterministic engines in `CAMeL Morph` (over `100,000` lemmas generating roughly `1.45` billion analyses) [125] and `Qutrub` [192] map strong and weak paradigms reliably.

**Seven-Class Weak, Doubled and Hamzated Morphophonological Rule Matrix**

| Root Class (Arabic) | Core Teaching Forms & IPA | Ungrammatical Trap (`*`) | Prosodic Law & Unvoweled Cue |
| :--- | :--- | :--- | :--- |
| Hamzated (`المَهْمُوز`) | `آمَنَ` (`/ʔaːmana/`), `سُئِلَ`, `خُذْ`/`كُلْ`/`مُرْ` | `*أَأْمَنَ`, `*إِئْمَان` | `ʔV+ʔØ` coalesces long; seat rank `i > u > a > Ø` [3]. |
| Doubled (`المُضَاعَف`) | `مَرَّ` → `مَرَرْتُ` (`/marartu/`), `لَمْ يَمُرَّ`, `مُهْتَمّ` (AP=PP) | `*مَرَّتُ`, `*أَحَبَّتُ` | Split before consonant suffix; eye-tracking tracks geminates [172]. |
| Assimilated (`المِثَال`) | `وَصَلَ` → `يَصِلُ` → `صِلْ` (`/sˤil/`), `يُوصَلُ`, `اِتَّصَلَ` | `*يَوْصِلُ`, `*اِوْتَصَلَ` (`*ت-ص-ل`) | Drop `و` in `i`-imperfective; test `C1=و` on `اتـ` [341]. |
| Hollow (`الأَجْوَف`) | `قَالَ` → `قُلْتُ` (`/qultu/`), `لَمْ يَقُلْ`, `قِيلَ` (passive), `مُخْتَار` | `*قَالْتُ`, `*لَمْ يَكُونْ` (`*ق-ا-ل`) | Bimoraic `*CVVC` shortening; `ي` marks passive [177]. |
| Defective (`النَّاقِص`) | `لَمْ يَمْشِ` (`/lam jamʃi/`), `قَاضٍ`/`قَاضِيًا`, `مُسْتَشْفًى` | `*لَمْ يَمْشِي`, `*مَرْمُوي` | Truncate final glide in Jussive; *manqūṣ* keeps `ي` in Accusative [143]. |
| Doubly Weak & Irregulars | `وَقَى` → `قِ` (`/qi/`), `نَوَى`, `رَأَى/يَرَى`, `جَاءَ/تَعَالَ`, `أَتَى` | `*اِوْقِ`, `*يَرْأَى` | Combine `C1` and `C3` rules (`قِ`); store irregulars whole [192]. |
| Unvoweled `لم يعد` Audit | `لَمْ يَعُدْ` (`ع-و-د`), `لَمْ يَعِدْ` (`و-ع-د`), `لَمْ يَعُدَّ` (`ع-د-د`) | Single-root blind guess | Disambiguate 2-consonant Jussive via clause valency [179]. |

*Note: Summarizes L4.01 through L4.09, covering Form VIII active-passive participle (AP=PP) syncretism (`مُخْتَار`, `مُهْتَمّ`), defective *manqūṣ* vs. *maqṣūr* nouns, and unvoweled homograph parsing (2022 to 2026 empirical and computational basis).*

Unvoweled prose decoding relies on a deterministic two-consonant reconstruction heuristic paired with clause valency. When prefix stripping leaves a two-consonant stem such as `لم يعد`, readers test hollow `{ع-و-د}` (`لَمْ يَعُدْ`, "did not return / no longer"), assimilated `{و-ع-د}` (`لَمْ يَعِدْ`, "did not promise"), defective truncation, and doubled `{ع-د-د}` (`لَمْ يَعُدَّ`, "did not count") against complement syntax [135]. Testing `C1 = و` first on Form VIII `اتـ` prevents Computer-Assisted Language Learning (CALL) errors like extracting `*ت-ص-ل` from `اِتَّصَلَ` or `*ق-ا-ل` from `قَالَ` [341]. Recent phonological work confirms nonconcatenative morphological domains actively constrain Egyptian Arabic vowel alternations [180], and hybrid rule-plus-Transformer models outperform pure neural architectures on morphophonological mapping [179].

Ultra-high-frequency irregulars (`رَأَى/يَرَى`, `جَاءَ/تَعَالَ`, `أَتَى`) and Form VIII participle syncretisms (`مُخْتَار`, `مُهْتَمّ`) still require whole-exemplar storage, as indexed in metadata-verified reference grammars [73] alongside neuropsychological root evidence [88]. Teaching the four prosodic laws with underlying root identities (`{ق-و-ل}`, `{ب-ي-ع}`) nonetheless powers root-indexed dictionary search and predicts shortening cleanly across Forms I, IV, VII, VIII, and X.

> [!warning] Post-Sound Prerequisite Gate and Pedagogical Falsifier
> High analytic confidence gates L4 behind mastered sound Forms I through X (L3) and MSA syllable weight (L0.08), matching stronger priming on verbal than nominal patterns [185] and unified apophonic rules [166]. Controlled SLA trials showing rote whole-paradigm weak-verb memorization matches explicit shortening and two-consonant reconstruction rules on unseen jussives and unvoweled disambiguation would falsify this staging.

## 4. Clause Syntax, Syndetic Discourse, Cultural Pragmatics and Diglossia Integration

### 4.1 Core and Complex Clause Syntax: VSO/SVO, Kana/Inna, Relatives, Hal and Conditionals

Complex Modern Standard Arabic (MSA) clause syntax (L5.01 to L5.09) centers on six asymmetries absent from English [3], codified across Universal Dependencies (UD) annotations in `UD_Arabic-PADT` [191]. Unmarked Verb-Subject-Object (VSO) clauses restrict finite verbs to singular gender-only concord with lexical subjects (`كَتَبَ الطُّلَّابُ` *kataba ṭ-ṭullābu* `/kataba tˤtˤullaːbu/` `[ˈkataba tˤtˤulˈlaːbu]`), whereas Subject-Verb-Object (SVO) clauses require full person, gender, and number concord (`الطُّلَّابُ كَتَبُوا`). Head-movement `V`-to-`T` raising accounts for this split by deleting `[Number]` on `T` in VSO without disabling agreement [208]. In nominal predication, `كَانَ` (*kāna* `/kaːna/`) and her sisters assign Nominative subject plus Accusative predicate (`كَانَ الطَّقْسُ بَارِدًا`). Complementizer `إِنَّ` (*inna* `/ʔinna/`) carries an uninterpretable Accusative Case probe that inverts the frame (`إِنَّ الطَّقْسَ بَارِدٌ`) and bans an immediate finite verb [207].

Subordination creates four further English-L1 transfer traps across relatives, complements, conditionals, and adverbial accusatives. Definite relative heads require inflecting `الَّذِي` (*alladhī*) plus an obligatory resumptive pronoun (`الضَّمِير العَائِد`, *al-ḍamīr al-ʿāʾid*) in object and oblique slots, separating base-generated true resumption from movement-derived apparent resumption [202]. Indefinite heads instead enforce an obligatory zero-relativizer (`كِتَابٌ قَرَأْتُهُ` `/kitaːbun qaraʔtuhu/`, "a book I read"). Irrealis `أَنْ` (*ʾan*) governs Subjunctive verbs while factual `أَنَّ` (*ʾanna*) selects nominal clauses [74]. Three-way conditionals (`إِذَا`, double-jussive `إِنْ`, counterfactual `لَوْ`) mandate `فَـ` before nominal, imperative, or `سَوْفَ` apodoses, as indexed in metadata-verified relational conditional studies [206] alongside `UD` Arabic specifications [250]. Circumstantial *ḥāl* (`الحَال`), cognate, causal, and specifying accusatives (*mafʿūl muṭlaq*, *li-ajlihi*, *tamyīz*), and polarity exceptions (`إِلَّا`, `غَيْر`, `سِوَى`) complete L5.

**Six-Pattern Contrastive MSA Clause Syntax Audit for English-L1 Transfer**

| Clause Pattern | Grammatical MSA (Script, Translit., IPA) | English-L1 Trap (`*`) | Syntactic Rule & Empirical Anchor |
| :--- | :--- | :--- | :--- |
| VSO vs. SVO | `كَتَبَ الطُّلَّابُ` (`/kataba tˤtˤullaːbu/`) vs. `الطُّلَّابُ كَتَبُوا` | `*كَتَبُوا الطُّلَّابُ`, `*الطُّلَّابُ كَتَبَ` | VSO limits lexical concord to gender; OVS tracks subject position [230]. |
| `كَانَ` vs. `إِنَّ` | `كَانَ الطَّقْسُ بَارِدًا` vs. `إِنَّ الطَّقْسَ بَارِدٌ` (`/ʔinna tˤtˤaqsa baːridun/`) | `*إِنَّ كَتَبَ الطَّالِبُ`, `*إِنَّ الطَّالِبُ مُجْتَهِدًا` | Opposite Nominative/Accusative frames; verb ban; `إِنَّ` after `قَالَ` [76]. |
| Relative clauses | `الكِتَابُ الَّذِي قَرَأْتُهُ` vs. `كِتَابٌ قَرَأْتُهُ` | `*كِتَابٌ الَّذِي قَرَأْتُهُ`, `*المَدِينَةُ الَّتِي أَسْكُنُ فِي` | Indefinite zero-relativizer; ban overt preposition stranding; Accessibility Hierarchy [245]. |
| `أَنْ` vs. `أَنَّ` | `أُرِيدُ أَنْ أَذْهَبَ` (`/ʔuriːdu ʔan ʔaðhaba/`) vs. `أَعْتَقِدُ أَنَّهُ يَذْهَبُ` | `*أَعْتَقِدُ أَنَّ يَذْهَبُ` | Irrealis `أَنْ` selects Subjunctive; factual `أَنَّ` needs noun phrase or clitic [251]. |
| Conditionals | `إِنْ تَجْتَهِدْ فَسَوْفَ تَنْجَحُ` (`/ʔin tadʒtahid fasawfa tandʒaħu/`) | `*إِنْ تَجْتَهِدْ سَوْفَ تَنْجَحُ` | Enforce `فَـ` before `سَوْفَ` or imperatives; doubling unconditionals [238]. |
| Exception (`إِلَّا`) | `جَاءَ الطُّلَّابُ إِلَّا خَالِدًا` (`/dʒaːʔa tˤtˤullaːbu ʔillaː xaːlidan/`) | `*جَاءَ الطُّلَّابُ إِلَّا خَالِدٌ` | Complete affirmative forces Accusative; Connected vs. Free split [240]. |

*Note: Contrasts isolate English-L1 ungrammatical (`*`) errors across L5.01 to L5.09; OVS stands for Object-Verb-Subject (documented across generative syntax and UD treebanks).*

Developmental acquisition evidence explains why premature subordination drills stall without L2 and L3 mastery. Processability Theory (PT, L0.T4) places inter-phrasal `كَانَ`/`إِنَّ` governance at Stage 4 and subordinate relatives plus subjunctive moods at Stage 5 [271], aligning with cross-L1 developmental findings summarized in metadata-verified SLA monographs [171]. Visual-world eye-tracking (`18` L1 versus `40` L2 speakers) confirms delayed real-time L2 morphosyntactic prediction [335]. Bilingual code-switching experiments further show Egyptian Arabic-English speakers converge on unified optimization for grammatical resumption [229], while connected-versus-free exceptive syntax extends systematically across varieties [205].

Three empirical nuances qualify strict MSA prescriptions. Spoken dialects neutralize VSO singular concord and drive diglossic transfer even in Saudi Najdi preschoolers retelling MSA stories (`n = 29`, ages 4 to 6) [244]. Modern journalism extends `إِذَا` across classical `إِنْ` domains, as recorded in metadata-verified reference descriptions [73], and Standard Arabic permits covert preposition stranding in comparatives despite banning overt stranding [237].

> [!warning] Developmental Prerequisite Gate and Clause-Syntax Falsifier
> High analytic confidence gates L5 behind mastered L2 case, L3 moods, and L4 hollow verbs (`كَانَ`, `صَارَ`, `مَا زَالَ`), including VSO First Conjunct Agreement indexed via bibliographic metadata [200] alongside empirical L2 agreement stages [272]. Controlled SLA experiments proving English-L1 learners acquire indefinite zero-relatives, obligatory object resumption, and `إِنَّ` case inversion accurately through unguided input alone would falsify contrastive L5 scaffolding.

### 4.2 Syndetic Discourse Cohesion, Cultural Duʿāʾ Pragmatics and Media MSA

Grammatically accurate B1-B2 English-L1 learners routinely write pragmatically infelicitous (`#`) Arabic paragraphs because English favors asyndetic punctuation and overt subject pronouns. Standard Arabic achieves cohesion through radical syndetic sentence and paragraph chaining (`وَ`, `فَـ`, `ثُمَّ`, `أَمَّا...فَـ`, `كَمَا أَنَّ`, `حَيْثُ إِنَّ`), as indexed in metadata-verified discourse studies [209] and read reference grammars [3]. Left-periphery Clitic Left-Dislocation (CLLD, `الاشْتِغَال`, `هٰذَا الكِتَابُ قَرَأْتُهُ أَمْسِ`) pairs a fronted Nominative topic with an obligatory clitic [203]. Exhaustive focus `إِنَّمَا` highlights clause-final constituents, while pro-drop economy marks repeated neutral pronouns (`#أَنَا ذَهَبْتُ وَأَنَا...`) as redundant.

Reported speech, modality, prepositional valency, and media prose widen this discourse divide. Unlike English past backshifting, Arabic obeys a Non-Sequence-of-Tense (Non-SOT) relative parameter anchoring embedded verbs to the reported event time [148]. Backshifting *"she said she was tired"* into `#قَالَتْ إِنَّهَا كَانَتْ مُتْعَبَةً` changes meaning to pluperfect *"she had been tired earlier"* rather than simultaneous `قَالَتْ إِنَّهَا مُتْعَبَةٌ`. Deontic `يَجِبُ أَنْ` remains impersonal (`*أَجِبُ`) opposite inflecting `يَسْتَطِيعُ`, prepositional verbs flip polarity (`رَغِبَ فِي` "desire" versus `رَغِبَ عَنْ` "shun"), and journalistic MSA relies on analytical `قَامَ بِـ` and `تَمَّ` nominalizations [74], paralleling dialectal motion light verbs [216].

**B1-B2 Discourse Cohesion, Non-SOT and Cultural Pragmatics Diagnostics**

| Discourse Law | Target Arabic (Script, Translit., IPA) | Ungrammatical (`*`) vs. Infelicitous (`#`) | Pedagogical & Register Rule |
| :--- | :--- | :--- | :--- |
| Syndetic topic | `أَمَّا الاقْتِصَادُ فَقَدْ شَهِدَ نُمُوًّا` (`/ʔammaː liqtisˤaːdu faqad ʃahida numuwwan/`) | `*أَمَّا الاقْتِصَادُ شَهِدَ`; `#` asyndetic prose | Enforce obligatory `فَـ` and sentence-initial `وَ`/`فَـ` chaining [3]. |
| Non-SOT tense | `قَالَتْ إِنَّهَا مُتْعَبَةٌ` (`/qaːlat ʔinnahaː mutʕabatun/`) | `#قَالَتْ إِنَّهَا كَانَتْ مُتْعَبَةً` (pluperfect shift) | Anchor indirect tense to reported speech time, not utterance time [148]. |
| Preposition polarity | `أَبْحَثُ عَنْ`; `رَغِبَ فِي` ("desire") vs. `رَغِبَ عَنْ` ("shun") | `*أَبْحَثُ لِـ` (English *look for* calque) | Store verb plus governing preposition as one lexical entry [74]. |
| *Duʿāʾ* root-echo | `نَعِيمًا` → `اللّٰهُ يُنْعِمُ عَلَيْكَ`; `صَحَّتَيْن` → `عَلَى قَلْبَك`; `اللّٰه يَعْطِيك العَافِيَة` → `اللّٰه يْعَافِيك` | Bare `#شُكْرًا` ("thanks") breaks reciprocity | Drill consonantal root-echo blessing pairs across social routines [212]. |
| Analytical media | `قَامَتِ الوِزَارَةُ بِإِصْدَارِ القَرَارِ` (`/qaːmati lwizaːratu biʔisˤdaːri lqaraːri/`) | `#` literal *"stood by issuing"* | Parse `قَامَ بِـ` and `تَمَّ` plus *maṣdar* as analytical verbs [216]. |

*Note: Separates syntactic ungrammaticality (`*`) from pragmatic and register infelicity (`#`) across L6.01 through L6.08 (documented across discourse syntax, Non-SOT theory, and Arabic politeness studies).*

Interpersonal facework depends equally on formulaic *duʿāʾ* (blessing) reciprocity and embodied hospitality routines. Documentation of `300` Saudi Aseer politeness formulas (210 body-part metaphors and 90 devotion expressions) confirms how deeply kinship norms govern replies [232]. Spoken discourse markers like `طَيِّب` (*ṭayyib*) and `خَلَاص` (*khalāṣ*) also shift stance systematically through pitch contours [233], showing why monolingual MSA pragmatics misses authentic multidialectal L2 agency [320].

Regional corpora reinforce explicit register tagging between L6 prose and L7 interaction. In Jordanian social-media talk, `422` tokens of `إِنُّو` (*ʔinno*) split cleanly between inflected complementizers (`259` tokens) and uninflected discourse markers (`163` tokens) [241], while Jordanian speakers deploy off-record indirectness to protect social face [228]. Metadata-verified written grammars likewise catalog formal cohesive conventions [73].

> [!warning] Pragmatic Divergence Confidence and Classroom Sequencing Limit
> Religious *duʿāʾ* greetings anchor social solidarity [215], while Iraqi `da-` and Upper Egyptian `ʕan-` prefixes mark discourse coherence [239]. Confidence is high for structural and pragmatic divergence from English, yet moderate for optimal L2 instructional sequencing pending controlled trials. Cross-cultural judgment studies showing native Arabs rate asyndetic prose, backshifted reported speech, and bare `شُكْرًا` replies to blessings as equally natural would falsify this framework.

### 4.3 Diglossia Continuum, Four-Pole Spoken Profiles and Parallel Integration

Historical dialectology refutes myths that spoken Arabic (*al-ʿĀmmiyya*) "degenerated" from Classical *Fuṣḥā* [58], [59]. Arabic spans a five-level continuum linking Classical prose, MSA, Educated Spoken Arabic (ESA), urban colloquial, and rural vernaculars. Adjudicating three diglossia models, Shiri's study-abroad survey (`N = 371`) refutes pure MSA firewalls (`H1A`): immersion triggers rejection of MSA-only training because street MSA (`#كَيْفَ حَالُكَ؟ أُرِيدُ أَنْ أَذْهَبَ إِلَى السُّوقِ الآنَ`) causes communicative shock [314]. Structural Equation Modeling (SEM) across `775` Palestinian children confirms Spoken and Standard skills co-predict MSA listening comprehension [321].

Unstructured Day-1 mixing inside one course (`H1B`) fails separate empirical checks. Hallberg's Gothenburg Parallel Text-based Approach (PTA) critique documents novice confusion and hybrid errors (`*لَمْ بَرُوحْ`) when MSA and vernacular morphosyntax blend without boundaries [316]. Alrwaita and colleagues (`n = 32` diglossic adults versus `38` monolinguals) found zero executive-function switching advantage, refuting effortless-switching claims [318]. Classroom teacher-talk audits expose unresolved regional mismatch [319], echoed in metadata-verified curricular reviews [313]. Register-compartmentalized parallel integration (`H1C`) resolves both failures: L0 to L6 stay clean MSA, while L7 supplies a register-tagged bridge pairing one active pole (Levantine or Egyptian) with fieldwork-grounded pan-dialectal rules [236].

**Diglossia Pedagogy Competing-Hypothesis Matrix (H1A vs. H1B vs. H1C)**

| Diagnostic Evidence | H1A (Firewall) | H1B (Mixing) | H1C (Parallel) | Decision Impact |
| :--- | :---: | :---: | :---: | :--- |
| Survey (`N = 371`) [314] & H/L split (metadata) [54] | Strongly refutes | Consistent | Strongly consistent | Eliminates pure MSA firewalls before speech readiness. |
| Child SEM (`n = 775`) [321] & `MADARTB` (`5,000` trees) [248] | Inconsistent | Consistent | Strongly consistent | Confirms shared spoken-standard lexical and clausal base. |
| Gothenburg PTA [316] & Integrated model (metadata) [226] | Consistent | Strongly refutes | Strongly consistent | Mandates register separation to block `*لَمْ بَرُوحْ`. |
| Null switching (`n = 32` vs. `38`) [318] & teacher-talk [319] | Neutral | Strongly refutes | Strongly consistent | Supports one active pole plus four-pole reception. |

*Note: Evaluates H1A, H1B, and H1C across L7 and L0.T3; H1C incurs zero inconsistencies versus two strong refutations against H1A and H1B (1959 to 2026 basis).*

MSA-to-dialect bridging succeeds because `70%` to `80%` of spoken roots remain cognate with MSA [253], and multi-dialect parsing confirms macro-clausal alignment despite local divergence [234]. Guided by Badawi's five-level continuum (indexed via metadata [55]) and comparative four-pole syntax (indexed via metadata [75]), a six-step strip-and-reattach rule converts MSA into vernacular speech. Learners strip *iʿrāb*, generalize SVO plural concord, map `الَّذِي` to `إِلِّي`, convert `أَنْ` plus Subjunctive to bare imperfectives, and attach regional aspect prefixes plus Jespersen negation (`مَا` → `مَا...ـش` → `-š`) [220].

**Four-Pole Spoken Arabic Bridge Matrix Across Six High-Diagnostic Features**

| Feature | MSA (*Fuṣḥā*) | Levantine (*Shāmī*) | Egyptian (*Maṣrī*) | Gulf (*Khalījī*) | Maghrebi (*Dārija*) | Bridge Rule & Trap |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `/q/`, `/dʒ/` | `[q]`, `[dʒ]` | `[ʔ]`/`[ɡ]`, `[ʒ]` | `[ʔ]`/`[ɡ]`, `[ɡ]` | `[ɡ]`, `[dʒ]`/`[j]` | `[q]`/`[ɡ]`, `[ʒ]` | Decode shifts; script hides speech [354]. |
| Interdentals | Retained | `[t, d, dˤ]` / `[s, z, zˤ]` | `[t, d, dˤ]` / `[s, z, zˤ]` | Retained (`[ðˤ]`) | `[t, d, dˤ]` | Track stop mergers vs. MSA loans [225]. |
| Genitive | *Iḍāfa* | `تَبَع` | `بِتَاع` | `حَقّ / مَال` | `دْيَال / نْتَاع` | Keep *iḍāfa* for kinship; add linkers [249]. |
| `b-` & aspect | `Ø`, `سَـ` | `بِـ` realis, `عَمْ`, `رَحْ` | `بِـ` realis, `حَـ` | `Ø`, **`بِـ` irrealis** | `كَـ/تَـ`, `غَادِي` | Never read Gulf `b-` as realis [222]. |
| Participle | Adjectival | `أَنَا مَاكِل` | `أَنَا عَارِف / شَايِف` | `أَنَا مَاكِل` | `أَنَا شَايْف` | Licenses verbal Case as resultative [223]. |
| Negation | `لَمْ/لَنْ/لَيْسَ` | `مَا`/`مَا...ـش`; `مُو` | `مَا...ـش`; `مِشْ` | `مَا`; `مُب/مُو` | `مَا...ـش`; `مَاشِي` | Split verb vs. nominal; ban `*لَمْ بَرُوحْ` [243]. |

*Note: Compares MSA with four spoken poles across L7.01 to L7.09, highlighting opposite Gulf vs. Levantine/Egyptian `b-` polarity and active participle resultatives (fieldwork, nanosyntax, and audio benchmarks).*

National labels mask deep internal variation. Qatari speech stratifies by urban, Bedouin, and gender profiles (`255` speakers) [62], while Yemeni `māshī` negation varies significantly by class and gender ($p < 0.05$) [247]. Algerian treebanks capture Arabic-French code-switching [252], diglossic distance shapes early decoding [37], and heritage speakers bring asymmetric oral-literacy profiles noted in metadata-verified identity research [317].

> [!warning] Moderate Causal Calibration and Active-Dialect Scope Falsifier
> Confidence is high that MSA firewalls fail, spoken and Standard skills co-predict reading (`n = 112`) [60], and continuous Arabic Level of Dialectness (ALDi) metrics track regional style [235]. Confidence in parallel compartmentalization's exact advantage remains moderate pending multi-year randomized trials, and active Gulf or Maghrebi learners [246] must expand L7 beyond reception. Controlled trials proving four-semester MSA-only cohorts match parallel cohorts after four weeks, or proving unmarked blending yields zero `*لَمْ بَرُوحْ` hybrids with equal essay accuracy, would falsify H1C.

## 5. Classical vs. Modern Standard Arabic, Arabic Rhetoric (*Balāgha*) and the Classical Metalanguage Bridge

### 5.1 Classical vs. Modern Standard Arabic Splits, Compound Connectors and Unvoweled Multi-Clause Parsing

#### Six Structural Splits Separating Classical Arabic from Modern Standard Arabic

Reaching C1-C2 autonomy across diplomatic journalism and Classical heritage prose (*Fuṣḥā al-turāth*) requires separating six structural divergences between Classical Arabic (CA) and Modern Standard Arabic (MSA) (*Fuṣḥā al-ʿaṣr*) [74]. Treating both prestige varieties as one flat register causes learners to misread Classical false friends, stall on archaic oath and exclamative clauses, and garden-path across unvoweled paragraphs [39].

Classical Arabic and contemporary MSA share one templatic morphological engine, yet clause packaging, passive voice, and lexical semantics diverge systematically across genres [143]. Contemporary Jordanian press audits confirm that modern newsroom style relies heavily on light-verb passives and contested agentive phrases [176]. The table below maps all six divergences directly to C1-C2 reading and composition decisions.

**Six Structural and Lexical Splits Separating Classical Arabic from Modern Standard Arabic**

| Structural Domain | Classical Arabic Prototype | Modern Standard Arabic Shift | C1-C2 Operational Decision |
|:---|:---|:---|:---|
| Default word order | Strict Verb-Subject-Object (VSO) backbone (`كَتَبَ القَاضِي الرِّسَالَةَ` *kataba l-qāḍī r-risālata* `/kataba lqaːdˤiː rːisaːlata/`) with singular-verb concord [143]. | Expanding Subject-Verb-Object (SVO) news leads (`القَاضِي كَتَبَ الرِّسَالَةَ`) with full post-subject concord. | Parse pre-subject verbs as gender-only singular (`كَتَبَ العُلَمَاءُ`) and reject plural VSO (`*كَتَبُوا العُلَمَاءُ`). |
| Passive voice and agent | Agentless internal vocalic passive (`وُقِّعَتِ المُعَاهَدَةُ` `/wuqːiʕati lmuʕaːhadatu/`) barring overt agents [187]. | Periphrastic `تَمَّ` (*tamma*) + *maṣdar* (`تَمَّ تَوْقِيعُ المُعَاهَدَةِ`) and calqued `مِنْ قِبَلِ` (*min qibali* `/min qibali/`). | Decode `تَمَّ` + *maṣdar* as unambiguous passive, and flag `#قُتِلَ مِنْ قِبَلِ` as purist-contested in formal essays. |
| Clause connectors | Paratactic syndesis (`وَ`, `فَـ`, `ثُمَّ`, `إِذْ`) and circumstantial *ḥāl* clauses [3]. | Diplomatic multi-word prepositions (`فِي ظِلِّ`, `بِنَاءً عَلَى`, `بِغَضِّ النَّظَرِ عَنْ`, `مِنْ شَأْنِهِ أَنْ`) governing genitives or subjunctives [259]. | Unpack stacked nominalized *iḍāfa* preambles back into underlying verb-argument propositions before translating. |
| Oaths and exclamatives | Energetic *nūn* (`وَاللّٰهِ لَأَكْتُبَنَّ` `/walːaːhi laʔaktubanːa/`), exclamatives (`مَا أَجْمَلَ السَّمَاءَ!`), `نِعْمَ/بِئْسَ`, 3-case `لَا سِيَّمَا`, and `لَوْلَا` [143], [260]. | Energetic *nūn* fossilized to oaths; modality shifts to lexical verbs (`يُمْكِنُ أَنْ`, `يَجِبُ أَنْ`). | Contrast pharyngealized `[wɑɫːɑːhi]` after `/a/` with light `[bilːæːhi]` after `/i/`, and parse `لَوْلَا` as counterfactual. |
| Coordinated *iḍāfa* heads | Strict single-head construct with resumptive pronoun (`بَيْتُ زَيْدٍ وَحَدِيقَتُهُ` *baytu Zaydin wa-ḥadīqatuhu*) [73]. | Shared-genitive coordination common in wire copy (`قِيَادَةُ وَإِدَارَةُ المَشْرُوعِ`). | Accept shared-genitive *iḍāfa* in journalistic reading while marking it `#` in classical composition. |
| Semantic false friends | Concrete pre-modern senses (`سَيَّارَةٌ` `/sajːaːratun/` "caravan", `جَرِيدَةٌ` "palm branch", `قِطَارٌ` "camel train") [50]. | Academy-repurposed modern senses ("car", "newspaper", "train") and abstract `-iyya` coinages [74]. | Cross-check classical *adab* and Quranic lexemes against pre-modern glosses rather than modern news meanings. |

*Note: Register markers (`*` ungrammatical, `#` purist-contested) verified on 2026-12-26 against read descriptive grammars and metadata-verified monographs cited per row.*

Diplomatic prose compounds these splits through multi-word prepositional complexes such as `فِي ظِلِّ` (*fī ẓilli* `/fiː ðˤilːi/`, narrow `[fiː ðˤɨlːi]`, "in light of") and `مِنْ شَأْنِهِ أَنْ` (*min shaʾnihi ʾan* `/min ʃaʔnihi ʔan/`, "apt to" + subjunctive) [3]. Metadata-verified corpus extraction by Lancioni maps these diplomatic phrases across contemporary prose [259], while pre-Islamic epigraphic and historical evidence traces Arabic lexical evolution from early concrete terms to Academy neologisms [51].

Classical rhetorical holdovers pull in the opposite direction. Exclamatives (`مَا أَفْعَلَهُ!`, `أَفْعِلْ بِهِ`), praise and blame verbs (`نِعْمَ الرَّجُلُ زَيْدٌ`), three-case `لَا سِيَّمَا`, and counterfactual `لَوْلَا` remain active in high-register commentary [143]. Metadata-verified Semitic reconstruction by Testen further explains how the oath prefix `لَـ` (*lām al-qasam*) licenses the energetic `-anna/-an` suffix across solemn Classical clauses [260].

#### Four-Cue Unvoweled Passive Parsing Protocol

Unvoweled print turns internal vocalic passives into a severe C1 reading hazard because sound stems hide voice completely (`ضرب` maps to active `ضَرَبَ` `/dˤaraba/` or passive `ضُرِبَ` `/dˤuriba/`). Eye-tracking research proves native Arabic readers default strongly to active parses on unvoweled homographs and incur regressive garden-path fixations until downstream cues force passive reanalysis [39].

Boundary-paradigm eye-tracking confirms skilled readers also extract root and pattern morphology parafoveally before fixating a word [279]. Applying four deterministic structural cues resolves every hidden passive in the unvoweled journalistic clause `وقد شكلت لجنة في ظل تصاعد الأزمة، كما قيل إن التقرير شوهد وسئل الخبراء` (vocalized: `وَقَدْ شُكِّلَتْ لَجْنَةٌ فِي ظِلِّ تَصَاعُدِ الأَزْمَةِ، كَمَا قِيلَ إِنَّ التَّقْرِيرَ شُوهِدَ وَسُئِلَ الخُبَرَاءُ`) [3]:

1. **Valency and animacy mismatch:** Unvoweled `شكلت لجنة` pairs a transitive Form II verb with one inanimate feminine noun (`لَجْنَةٌ` "committee") and no direct object, rejecting active `*شَكَّلَتْ لَجْنَةٌ` and forcing passive `شُكِّلَتْ لَجْنَةٌ` `/ʃukːilat ladʒnatun/` ("a committee was formed").
2. **Hollow medial-`ي` skeleton leak:** Unvoweled `قيل` visibly displays medial `ي`, exposing passive `قِيلَ` `/qiːla/` ("it was said") against active `قَالَ` (`قال`).
3. **Form III medial-`و` skeleton leak:** Unvoweled `شوهد` shifts medial *alif* to `و`, signaling passive `شُوهِدَ` `/ʃuːhida/` ("was seen") rather than active `شَاهَدَ` (`شاهد`).
4. **Medial-hamza seat shift:** Unvoweled `سئل` moves the glottal stop from *alif* in active `سَأَلَ` (`سأل`) onto a *yāʾ*-seat `ئ`, visually revealing passive `سُئِلَ` `/suʔila/` ("were asked").

Analytic confidence in these six structural splits and the four-cue passive protocol is high, supported by convergent read grammars, newsroom passive audits, and eye-tracking experiments [39], [74], [176]. Prescriptive C2 editors still reject shared-genitive *iḍāfa* and agentive `مِنْ قِبَلِ` despite wire-service currency, and specialized prepositional and Semitic chapters remain metadata-verified [259]. This staging assumes learners enter C1 after mastering weak verbs and complex clauses; controlled C1 comprehension diagnostics showing news-only readers parse Classical oaths, exclamatives, and hidden passives at parity without contrastive instruction would falsify it.

### 5.2 Arabic Rhetoric (*ʿIlm al-Balāgha*) and Quranic/Literary Bridges

Decoding persuasive editorials, classical poetry, and Quranic prose requires treating *ʿilm al-balāgha* (`عِلْمُ البَلَاغَةِ` `/ʕilm albalaːɣa/`, "the science of contextual eloquence") as an operational pragmatic system rather than surface ornament [3]. Its classical triad - *ʿilm al-maʿānī* (pragmatic word order), *ʿilm al-bayān* (figurative compression), and *ʿilm al-badīʿ* (acoustic and semantic patterning) - governs how formal Arabic encodes focus and inference, as framed in Abdul-Raof's metadata-verified pragmatic synthesis [261].

Because four foundational *balāgha* studies and the proverb survey below were verified via publisher metadata and abstracts, every grammatical illustration in the decoding matrix pairs those frameworks with read primary linguistics and annotated corpus evidence [143], [265], [301].

**Tripartite *ʿIlm al-Balāgha* and Quranic/Literary Decoding Matrix for C1-C2 Readers**

| Rhetorical or Literary Domain | Authentic Arabic Illustration (Diacritized + IPA) | Pragmatic or Morphosyntactic Mechanism | C1-C2 Decoding Rule |
|:---|:---|:---|:---|
| `عِلْمُ المَعَانِي` (*al-Maʿānī*: fronting and assertion) | `عَبَدْنَاكَ` (neutral) → `إِيَّاكَ نَعْبُدُ` `/ʔijːaːka naʕbudu/` ("You alone we worship"); `زَيْدٌ قَائِمٌ` → `إِنَّ زَيْدًا لَقَائِمٌ` [143]. | Constituent fronting (`تَقْدِيم وَتَأْخِير`) encodes exhaustive focus; `إِنَّ` and `لَـ` escalate assertion against listener doubt [261]. | Preserve exclusivity, assertion escalation, and rhetorical interrogation (*istifhām inkārī*) rather than flattening them. |
| `عِلْمُ البَيَانِ` (*al-Bayān*: tropes and *kināya*) | Condensed simile `زَيْدٌ أَسَدٌ` ("Zayd is a lion"); *kināya* `كَثِيرُ الرَّمَادِ` `/kaθiːru rːamaːdi/` ("abundant in ashes" → generous) [74]. | Separates *ḥaqīqa* (literal) from *majāz* (figurative), *istiʿāra* (metaphor), and *kināya*, where literal truth coexists with implied meaning [262]. | Check idiomatic noun phrases for dual literal-plus-metonymic *kināya* sense before assuming lexical obscurity. |
| `عِلْمُ البَدِيعِ` (*al-Badīʿ*: sound and antithesis) | *Jinās* paronomasia `السَّاعَةُ` ("Hour of Judgment" vs. "hour of time"); *ṭibāq* antithesis `ضَحِكَ / بَكَى` [3]. | Organizes sound echo (*sajʿ*, *jinās*) and semantic polarity (*ṭibāq*, *muqābala*) across al-Sakkākī's scholastic framework [263]. | Track recurring consonantal roots and antonym pairs to decode compressed poetry and editorial headlines. |
| Quranic *iltifāt* and Uthmani *rasm* (`MAQAM`) | Third-to-second-person shift `مَالِكِ يَوْمِ الدِّينِ` → `إِيَّاكَ نَعْبُدُ`; Uthmani `الصَّلَوٰة` vs. *Imlāʾī* `الصَّلَاة` `/asˤːalaːh/` [265], [301]. | Sudden person, number, or tense shifts (*iltifāt*) refocus attention; 7th-century Hijazi *rasm* preserves diptote `-at` [111]. | Map Uthmani *rasm* systematically onto *Imlāʾī* spelling using `MAQAM`'s `22`-feature morphosyntactic inventory. |
| Classical *amthāl* proverbs (`الأَمْثَالُ`) | `الصَّيْفَ ضَيَّعْتِ اللَّبَنَ` `/asˤːajfa dˤajːaʕti lːabana/` ("In summer you [fem.sg] squandered the milk") [143]. | Extreme *ḥadhf* ellipsis and frozen historical inflection retain feminine `-ti` even when addressing men [266]. | Parse proverbial gender mismatches as fossilized citation morphology, never as ungrammatical agreement (`*`). |

*Note: Concrete grammatical analyses verified in read primary studies; secondary theoretical monographs and proverb surveys verified via publisher metadata and abstracts (2026-12-26).*

Two read empirical studies anchor this literary bridge directly. Abdel Haleem proved in *BSOAS* that Quranic *iltifāt* (`الالْتِفَاتُ` `/alʔiltifaːt/`) obeys systematic Classical Arabic rhetorical refocusing rules rather than grammatical inconsistency [265]. Epigraphic analysis of the Quranic consonantal skeleton (*rasm*) likewise demonstrates that archaic feminine diptote `-at` reflects 7th-century Hijazi phonology [111].

In 2026, the `ArabicNLP` benchmark `MAQAM` annotated the entire Quran across `22` lexical, inflectional, and clitic features in both Uthmani (`الرَّسْمُ العُثْمَانِيُّ`) and standard *Imlāʾī* (`الإِمْلَائِيُّ`) scripts while measuring Quranic-to-MSA transfer [301]. Metadata-verified research on Hijazi reading traditions contextualizes how oral *qirāʾāt* overlay *ʿArabiyya* phonology onto that *rasm* [52], while Harb's metadata-verified study frames classical *balāgha* around cognitive wonder (*taʿajjub*) [264]. Combining these tools equips C1 readers for classical commentary and contemporary prestige op-eds alike [74].

> [!warning] Guard Against C1 Literalism and Pseudo-Error Flagging
> Readers trained solely on literal B2 prose routinely mistake exhaustive object fronting (`إِيَّاكَ نَعْبُدُ`), Quranic *iltifāt* person shifts, frozen feminine proverb verbs (`ضَيَّعْتِ`), and Uthmani *rasm* (`الصَّلَوٰة`) for grammatical or spelling errors (`*`). Treat each as intentional rhetorical or historical encoding, reserving `*` strictly for true syntactic violations; metadata-verified *tajwīd*-to-IPA acoustics further ground oral recitation norms [53].

Analytic confidence is high for these concrete linguistic structures, anchored in read *iltifāt* evidence [265], `MAQAM`'s `22`-feature orthography bridge [301], and Hijazi diptote *rasm* [111]. Secondary monographs on *balāgha*, proverbs, and Hijazi traditions remain metadata-verified and prioritized for full-text inspection in a second pass. This bridge assumes solid B2 clause competence; comprehension assessments showing C1 readers decode formal editorials, classical poetry, and *iltifāt* at native-comparable accuracy without explicit rhetorical or Uthmani instruction would falsify it.

### 5.3 Modern Functional Framing vs. Classical *Naḥw/Ṣarf* Metalanguage Bridge

#### Competing Hypotheses for Arabic Grammatical Framing

Arabic curriculum designers confront a sharp pedagogical choice, adjudicated via Analysis of Competing Hypotheses (ACH). They can teach traditional *naḥw/ṣarf* theory (*ʿāmil* governor and virtual *taqdīr* parsing) from A1 (`H5A`), erase indigenous Arabic terminology completely (`H5B`), or deploy transparent modern functional framing at A1-B2 with selective Arabic concepts followed by a C1 *naḥw/ṣarf* bridge (`H5C`).

Read historiography refutes total erasure (`H5B`). Carter proved that Sībawayhi's 8th-century *al-Kitāb* grounded *naḥw* and evaluative acceptability (*ḥasan* well-formed versus *qabīḥ* ill-formed) in rigorous early Islamic legal-functional methodology [267]. Descriptive MSA grammars confirm that native concepts like `جُمْلَة اسْمِيَّة` (zero-copula topic-comment), `إِضَافَة` (*iḍāfa*), and `ف-ع-ل` templates clarify Arabic structure far better than English calques [3].

Conversely, acquisition science and curriculum audits refute Week-1 scholasticism (`H5A`). Processability Theory (PT) demonstrates that adult learners proceduralize morphosyntax incrementally across lexical, phrasal, clausal, and subordinate tiers [271], while visual-world eye-tracking (`18` native versus `40` L2 Arabic speakers) proves explicit rules cannot bypass real-time inflection bottlenecks [335]. Metadata-verified cross-L1 research [171] and Ryding's metadata-verified Arabic as a Foreign Language (AFL) teacher guide [344] reinforce that deductive *ʿāmil* formalism imposes extraneous load on beginners.

**Analysis of Competing Hypotheses Matrix for Arabic Grammatical Framing (Debate 5)**

| Diagnostic Evidence Stream | `H5A` (Classical *Naḥw* A1+) | `H5B` (Pure Western Framing) | `H5C` (Functional A1-B2 + C1 Bridge) | Operational Adjudication Impact |
|:---|:---:|:---:|:---:|:---|
| Sībawayhi's dependency rigor and monolingual lexicon necessity (`المُعْجَم الوَسِيط`) [268] | `+` | `--` | `++` | Refutes `H5B`: C1 learners cannot read monolingual dictionaries without native *naḥw/ṣarf* labels. |
| Explanatory superiority of `ف-ع-ل` templates and `إِضَافَة` over English calques [3] | `+` | `-` | `++` | Weakens `H5B`: retain seven core Arabic structural concepts from A1 onward. |
| PT developmental hierarchy and delayed online L2 inflectional eye-tracking [271], [335] | `--` | `+` | `++` | Refutes `H5A`: deductive governor labels cannot bypass staged proceduralization and working-memory bottlenecks. |
| Century-long *taysīr al-naḥw* reform and AFL textbook friction (metadata-verified) [345] | `-` | `+` | `++` | Weakens `H5A`: virtual *ʿāmil/taqdīr* metaphysics imposes extraneous cognitive load at A1-B1. |

*Note: ACH scores follow Heuer's refutation logic (`--` strongly incompatible, `-` inconsistent, `+` consistent, `++` strongly consistent). `H5C` records zero inconsistencies versus `1 --` (read PT and eye-tracking evidence) / `1 -` against `H5A` and `1 --` / `1 -` against `H5B` (2026-12-26).*

Owens mapped medieval *ʿāmil/maʿmūl* governance, *iʿrāb/bināʾ* inflectionality, and *qiyās* analogy directly onto modern dependency syntax [268]. Meanwhile, metadata-verified teacher-perception research by Salvaggio documents persistent classroom tension between deductive *naḥw* habits and communicative L2 goals [346].

#### Twelve-Term Monolingual Dictionary and Grammar Bridge

Under `H5C`, instruction across `L0` through `L6` applies transparent functional framing while keeping seven indigenous concepts (`إِضَافَة`, `مُبْتَدَأ/خَبَر`, `ف-ع-ل` `أَوْزَان`, `مَصْدَر`, `حَال`, `تَمْيِيز`, and `مَمْنُوع مِن الصَّرْف`) and deferring governor metaphysics until C1 (`L8.08`). Metadata-verified historiographies of the Arabic linguistic tradition contextualize how *naḥw* and *ṣarf* organize monolingual reference entries [270], and mastering the twelve terms below removes bilingual-glossary dependency [3].

**Twelve-Term C1 Monolingual Dictionary and Reference Grammar Bridge**

| Native Arabic Term (Diacritized + IPA) | Functional Linguistic Equivalent | Monolingual Dictionary and C1 Parsing Role |
|:---|:---|:---|
| `مَرْفُوع / مَنْصُوب / مَجْرُور / مَجْزُوم` `/marfuːʕ/` | Nominative-Indicative / Accusative-Subjunctive / Genitive / Jussive | Maps the four classical *iʿrāb* states across nouns and imperfective verbs [268]. |
| `فِعْل لَازِم` vs. `مُتَعَدٍّ بِحَرْف` `/mutaʕadːin biħarf/` | Intransitive vs. prepositional transitive verb | Decodes obligatory verb-preposition government (`رَغِبَ فِي` vs. `عَنْ`) [3]. |
| `مَبْنِيّ لِلْمَجْهُول` `/mabnijːun lilmadʒhuːl/` | Passive voice (lit. "built for the unknown") | Flags internal passive stems in classical lexicons and commentaries [143]. |
| `مَصْدَر صِنَاعِيّ` `/masˤdarun sˤinaːʕijːun/` | Abstract `-iyya` nominalization ("artificial *maṣdar*") | Identifies modern abstract coinages (`حُرِّيَّة`, `إِنْسَانِيَّة`) in contemporary references [74]. |
| `مُبْتَدَأ وَخَبَر` `/mubtadaʔun waχabar/` | Topic and predicate in a nominal clause | Anchors zero-copula clause parsing and `إِنَّ/كَانَ` case reassignment [267]. |
| `نَعْت وَمَنْعُوت` `/naʕtun wamanʕuːt/` | Attributive adjective and modified head noun | Separates post-nominal agreement from construct *iḍāfa* chains [3]. |
| `فِعْل أَجْوَف / نَاقِص / مُضَاعَف` `/ʔadʒwaf/` | Hollow / defective / doubled verb | Locates weak-root morphophonological tables in native *ṣarf* manuals [143]. |
| `مَمْنُوع مِن الصَّرْف` `/mamnuːʕun mina sˤːarf/` | Diptote (barred from *tanwīn* and indefinite `-i`) | Explains `-a` genitives on indefinite plural and proper-noun entries [3]. |
| `عَامِل وَمَعْمُول` `/ʕaːmilun wamaʕmuːl/` | Syntactic governor and governed dependent | Unlocks traditional *iʿrāb* commentary trees at C1 without overloading A1 [268]. |
| `إِعْرَاب وَبِنَاء` `/ʔiʕraːbun wabinaːʔ/` | Variable case-mood inflection vs. indeclinability | Separates declinable stems from invariable particles and perfective verbs [267]. |
| `قِيَاس وَسَمَاع` `/qijaːsun wasamaːʕ/` | Productive analogical rule vs. lexical exception | Explains regular Forms II-X versus lexicalized Form I *maṣdar* entries [269]. |
| `تَمْيِيز وَحَال` `/tamjiːzun waħaːl/` | Accusative specification vs. circumstantial adverbial | Disambiguates indefinite `-an` adverbials in unvoweled classical narratives [143]. |

*Note: Compiled from read dependency analyses, classical/MSA reference grammars, and metadata-verified historiography cited per row (2026-12-26).*

Overall causal confidence in `H5C`'s exact classroom advantage over early *naḥw* instruction is calibrated to **moderate**, even though structural confidence in Sībawayhi's dependency theory [267] and L2 online processing constraints [335] is high. That calibration reflects the absence of head-to-head AFL framing randomized controlled trials (RCTs), as textbook audits such as Facchin's remain metadata-verified reviews [347]. Multi-semester AFL RCTs holding communicative contact hours constant and proving Week-1 *ʿāmil/taqdīr* instruction beats functional framing with selective Arabic terms on A1-B1 speaking and reading would falsify `H5C`.

## 6. Arabic Second Language Acquisition Science, Open Natural Language Processing Datasets and Local Speech Architecture

### 6.1 Processability Theory, High-Variability Phonetic Training, Readability Corpora and Memory Scheduling

#### Four-Pillar Empirical Practice Architecture

Adult English-L1 Arabic mastery requires coordinating four empirical practice mechanisms rather than relying on isolated flashcards. Arabic's nonconcatenative morphology, emphatic acoustics, and unvoweled print defeat single-modality study, stalling learners on real-time verbal prediction [335] and consonant perception before high vowels (`تِين` `/tiːn/` versus `طِين` `/tˤiːn/`) [275]. Aligning perception, morphosyntactic output, graded reading, and spaced recall with each mechanism's proven cognitive strength turns declarative rules into procedural fluency.

Processability Theory (PT) models second-language acquisition as a five-stage Lexical-Functional Grammar (LFG) hierarchy rising from lemmas through lexical affixes, phrasal agreement, inter-phrasal syntax, and subordinate clauses [271]. Cross-L1 longitudinal syntheses verified via publisher metadata show that English-L1 learners frequently acquire Stage 4 subject-verb concord alongside or before Stage 3 noun-adjective (`N-Adj`) gender [171]. Offline judgment tasks confirm equal `N-Adj` sensitivity across L1 groups without time pressure [118], proving English-L1 drills must frontload `N-Adj` gender and non-human plural deflection early.

Auditory perception cannot rely on script alone. Passive exposure to unfamiliar Arabic orthography failed to teach native English learners the velar-uvular `/k/`-`/q/` contrast (`كَلْب` `/kalb/` versus `قَلْب` `/qalb/`) [358]. Multi-talker High-Variability Phonetic Training (HVPT) closes this perceptual gap by varying speakers, word positions, and all three vowel contexts (`/a, i, u/`).

For reading, a controlled trial of `54` English-L1 learners proved vowelized textbooks outperform unvoweled textbooks on speed, accuracy, and comprehension even on unvoweled tests [327]. Yet an earlier `95`-participant study (`71` AFL learners plus `24` native controls) showed word recognition stalls past intermediate tiers without morphological root-pattern extraction [339]. Modern readability, frequency, and Free Spaced Repetition Scheduler (`FSRS`) memory benchmarks organize all four practice pillars cleanly in the table below.

**Four-Pillar Empirical Benchmarks for Adult Arabic Acquisition and Memory Scheduling**

| Practice Pillar | Primary Empirical Benchmark and Key Metrics | Operational Scheduling Role |
|:---|:---|:---|
| Perceptual HVPT | `79`-study meta-analysis: `Hedges' g = 0.92` (`k = 96` pre-post) and `g = 0.67` (`k = 32` controlled) [34]; acoustic production improves with proficiency yet retains formant gaps [19]. | Drill minimal pairs across multiple talkers and `/a, i, u/` contexts (`15.0%` of weekly study). |
| Production HVPT and geminates | `31`-study meta-analysis: `+10.50%` trained and `+4.50%` untrained speech transfer [277]; advanced English learners still diverge on *shadda* timing [31]. | Pair auditory discrimination with immediate vocal shadowing on emphatics, pharyngeals, and *shadda*. |
| PT-gated output drills | Arabic PT progression [272] plus `58`-participant visual-world eye-tracking (`18` L1 vs. `40` L2) showing delayed online inflection prediction [335]. | Run timed oral transformation drills on `N-Adj` gender, non-human plurals, *iḍāfa*, and `OVS/VSO` (`25.0%`). |
| Graded readability (`BAREC`) | `Findings ACL 2025`: `69,441` sentences (`1M+` words) across `19` readability levels at `81.8%` Quadratic Weighted Kappa (QWK) [300]; `CCPD` selective diacritics [46]. | Progress smoothly from A1 vocalized micro-texts to C1 unvoweled journalism (`35.0%`). |
| Lexical frequency (`SUBTLEX-AR`) | `120M` movie subtitle tokens plus `40M` newspaper tokens (`160M` total) indexed by lemma, root, and pattern [282]. | Control lexical coverage alongside metadata-verified `5,000`-lemma frequency lists [280]. |
| Spaced recall (`FSRS-6/7`) | `9,999` Anki collections (`349,923,850` reviews): `FSRS-6` (`0.3460` Log Loss, `0.0653` Root Mean Square Error [RMSE], `0.7034` Area Under the Curve [AUC]) beats `FSRS-5` (`0.3561`), `DASH` (`0.3682`), and `ACT-R` (`0.4033`) [290]. | Cap daily reviews at $\le 25.0\%$ of study hours with same-root sibling burying enabled. |

*Note: Empirical metrics verified on 2026-12-26 from peer-reviewed SLA studies, readability corpora, and the live-audited `FSRS` benchmark cited per row.*

Companion findings sharpen this practice calibration. A `60`-learner study confirmed persistent pharyngeal and emphatic confusion across study-abroad and at-home cohorts [276], while the metadata-verified `5.8`-billion-word `arTenTen` web corpus supports authentic collocation mining [281]. Built on the metadata-verified Difficulty-Stability-Retrievability (DSR) stochastic optimization framework [289], `34`-parameter `FSRS-7` reaches `0.3363` to `0.3401` Log Loss and `0.7167` to `0.7243` AUC, tracking the neural Gated Recurrent Unit (`GRU`, `0.3328`) ceiling closely.

#### Worked Weekly Pacing and FSRS-6/7 Workload Audit

Arabic roots cluster tightly into derived families (`{ك-ت-ب}` generating `كَتَبَ`, `كِتَاب`, `مَكْتَب`, `كَاتِب`, and `مَكْتُوب`). Reviewing siblings consecutively creates short-term priming illusions without building independent retrieval, so same-root sibling burying and a strict `25.0%` spaced-repetition cap are essential.

> [!example] Weekly Pacing and FSRS-6/7 Retention-Target Audit (A2-to-B1 Adult Learner)
> **Scenario and Inputs:** An employed English-L1 learner at A2-to-B1 commits `10` hours (`600` minutes) per week across four blocks. Block 1 allocates `90` minutes (`15.0%`) to multi-talker HVPT across `/a, i, u/` emphatic, guttural, and geminate pairs (`تِين` `/tiːn/` vs. `طِين` `/tˤiːn/`, `دَرَسَ` vs. `دَرَّسَ`) [34], [275]. Block 2 assigns `150` minutes (`25.0%`) to PT-gated explicit drills and timed oral output on `N-Adj` gender, non-human plurals, *iḍāfa*, and `OVS/VSO` [272], [335]. Block 3 dedicates `210` minutes (`35.0%`) to `BAREC` graded reading with `SUBTLEX-AR` frequency control and `CCPD` selective diacritics [46], [282], [300]. Block 4 caps `FSRS-6/7` review at `150` minutes (`25.0%`) at desired retention $R = 0.90$ with `{ك-ت-ب}` sibling burying [290].
>
> **Assumptions and Applicability:** Cross-L2 HVPT transfer [34] and observational `FSRS` review benchmarks [290] generalize to self-paced adult digital tutoring. Sibling burying separates same-root cards across sessions, and new-card intake stays steady inside the `150`-minute cap.
>
> **Qualitative Expectation:** Capping recall at `25.0%` protects `60.0%` (`360` minutes) for `BAREC` extensive reading [300] and timed oral output [335]. Raising desired retention from $R = 0.90$ to $R = 0.95$ should compress intervals nonlinearly and crowd out reading time [290].
>
> **Step-by-Step Computation:** Applying `(baseline - candidate) / baseline` on the `349.9`-million-review benchmark [290] verifies that `FSRS-6` (`0.3460`) lowers Log Loss by `6.03%` versus `DASH` (`0.3682`) and `14.21%` versus `ACT-R` (`0.4033`). Likewise, `FSRS-7` (`0.3363` to `0.3401`) lowers Log Loss by `15.67%` to `16.61%` versus `ACT-R`. Under the canonical `FSRS` power-law forgetting curve, interval $t(R)$ at constant stability $S$ obeys:
>
> $$
> R(t, S) = \left(1 + \frac{19}{81}\frac{t}{S}\right)^{-0.5} \implies \frac{t(R)}{S} = \frac{81}{19}\left(R^{-2} - 1\right)
> $$
>
> Setting $R = 0.90$ gives $t(0.90) = 1.0000\,S$, sustaining the `150.0`-minute (`25.0%`) recall ceiling [290].
>
> **Verification:** Weekly shares sum exactly (`90 + 150 + 210 + 150 = 600` minutes = `100.0%`). All relative Log Loss reductions check cleanly, and `FSRS-7` (`0.3363`) sits within `1.05%` (`0.0035` absolute Log Loss) of the neural `GRU` ceiling (`0.3328`) [290].
>
> **Sensitivity and Perturbation:** Raising desired retention from $R = 0.90$ to $R = 0.95$ compresses the interval to $t(0.95) = 0.4606\,S$, an exact `53.94%` cut [290]. At constant stability, review frequency rises by `2.17x` (and `2.48x` under `FSRS-6`'s flatter default decay $w_{20} = 0.1542$). Even under `2.17x`, weekly recall jumps from `150.0` to `325.7` minutes (`54.3%` of total study), adding `+175.7` minutes that slashes `BAREC` reading from `210.0` down to `34.3` minutes (`5.7%`) [300]. Even with a `15%` lapse reduction, net recall still needs `276.8` minutes (`46.1%`), breaching the `25.0%` ceiling by `+126.8` minutes and confirming $R = 0.90$ as the sustainable operating point.

Analytic confidence is high for individual component benchmarks - `FSRS-6/7` calibration [290], `BAREC` readability grading [300], and cross-L2 HVPT gains [34] - yet calibrated to **moderate** overall for integrated digital Arabic effect sizes. Multi-year Arabic-exclusive digital randomized trials combining all four pillars remain absent, echoing gaps noted in metadata-verified cross-L1 syntheses [273]. Controlled Arabic SLA trials proving unburied root-family cards or flashcard-only Spaced Repetition Systems (SRS) match sibling-buried `FSRS` plus `BAREC` reading and timed output on spontaneous accuracy and reading latency would falsify this schedule.

### 6.2 Live-Audited Open Arabic Datasets and Morphological/Diacritization Natural Language Processing Stack

#### Live-Audited Arabic Open NLP and Dataset Bill of Materials

Direct repository, byte-count, and license audits conducted on `2026-12-26` confirm that a deterministic, commercially permissive offline Arabic backbone is immediately buildable. Swapping legacy `GPL v2` databases inside `CAMeL Tools v1.6.0` [69] for `CAMeL Morph MSA v1.0` (`CC BY 4.0`) [125] delivers over `100,000` lemmas and `1.45` billion morphological analyses while eliminating copyleft lock-in. The Bill of Materials (BOM) below audits twelve open assets verbatim, reporting Case-Ending (CE) Diacritic Error Rate (DER) and Word Error Rate (WER) where diacritization benchmarks apply.

**Live-Audited Open Arabic NLP, Dataset and Diacritization Bill of Materials (2026-12-26)**

| Asset and Verified Version | Exact Audited Counts, Sizes and Benchmarks | Verified License | Engineering Role and License/Error Mitigation |
|:---|:---|:---|:---|
| `CAMeL Tools v1.6.0` (`2026-06-08`) [69] | Modular suite; `dialectid-default` (`282.3` MB, `25` cities + MSA, unavailable on Windows); legacy `r13` DBs. | `MIT` code; `r13` DBs `GPL v2`. | Core Python NLP runtime; swap legacy `r13` DBs for `CAMeL Morph` in commercial builds. |
| `CAMeL Morph MSA v1.0` [125] | `84,959,404` bytes (`84.96` MB); `>100K` lemmas, `~1.45B` analyses, `~535M` diacritizations, `~36%` lower Out-Of-Vocabulary (OOV) than the Standard Arabic Morphological Analyzer (SAMA). | `MIT` code; `CC BY 4.0` data. | Permissive morphological generator for Forms I-X, weak roots, and Classical-origin paradigms. |
| `unimorph/ara_atb` [134] | `49,352,399` bytes (`49.35` MB); `801,890` diacritized rows, `11,676` lemmas, `418,010` forms, `566` bundles (`340,819` N; `325,839` ADJ; `135,232` V) + `.gloss`. | `CC BY-SA 3.0` | Ready-to-ingest inflection tables; omits non-`Al+` clitics (`بِـ`, `وَ`), requiring `CAMeL Morph` for clitic drills. |
| `UD_Arabic-PADT r2.19` (`2026-11-10`) [191] | `7,664` sentences (`6,075` train / `909` dev / `680` test), `242,056` surface tokens, `282,384` syntactic words, `15,302` lemmas, `24,904` forms. | `CC BY-NC-SA 3.0` | Research-only Universal Dependencies (UD) evaluation; quarantine strictly from commercial bundles. |
| `BAREC` (`Findings ACL 2025`) [300] | `69,441` sentences (`1M+` words) graded across `19` readability levels (`81.8%` QWK). | `CC BY 4.0` / open research | Drives A1-C1 graded extensive reading and automated text-difficulty routing. |
| `MAQAM` (`ArabicNLP 2026`) [301] | Full Quran annotated with `22` lexical, inflectional, and clitic features in Uthmani and *Imlāʾī* scripts. | Open research | Gold-standard morphosyntactic reference for `L8` Classical and Quranic tracks. |
| `Tatoeba Arabic` (live `2026-12-26`) [296] | `69,146` MSA (`ara`) sentences; sparse dialects (`2,471` `arq`, `1,615` `arz`, `284` `ajp`, `160` `apc`, `126` `afb`). | `CC BY 2.0 FR` | Open MSA `i+1` seed pool; too sparse for dialect courses and requires vocalization review. |
| `PyArabic v0.6.16` [70] | Pure-Python script utilities (sun/moon checks, diacritic stripping, *hamza* normalization). | `GPL v3.0` | Offline data-prep helper; quarantine from closed commercial runtimes. |
| `Mishkal v1.10` [294] | CPU rule/collocational vocalizer; fresh MSA `10.80%` No-CE → `16.48%` CE DER (`40.22%` → `60.84%` WER). | `GPL v3.0` | Legacy CPU baseline only; unacceptable syntactic *iʿrāb* error rate and copyleft license. |
| `CATT-ED` (`ArabicNLP 2024`) [299] | Fresh March 2024 MSA: `6.99%` No-CE → `8.62%` CE DER (`28.48%` → `34.19%` WER); beats `GPT-4-turbo` (`8.11%` → `9.52%` CE DER). | Open research / `CC BY 4.0` | Top neural core-word diacritizer; filter case endings or human-verify A1-B1 learner texts. |
| `WildDiacs` (`ACL 2024`) [298] | Six-genre partial-diacritic disambiguation exploiting real-world sparse marks inside `CAMeL`. | Open research / `CC BY 4.0` | Preferred analyze-and-disambiguate backbone aligning NLP output with authentic partial print. |
| `CCPD` (`ArabicNLP 2024`) [46] | Context-Contrastive Partial Diacritization targeting only context-sensitive ambiguity points. | Open research / `CC BY 4.0` | Ideal B1-B2 fading layer marking hidden passives and *shadda* without visual crowding. |

*Note: All versions, byte sizes, counts, and license tags audited directly from primary repositories, manifests, and peer-reviewed papers on 2026-12-26.*

Metadata-verified Arabic NLP foundations explain why finite-state morphological modeling stays essential alongside neural tools [169], and companion assets broaden coverage across two layers:

- `CAMeL Morph` pairs directly with its `23,333`-link `Derivational ChainBank` [126], `Qutrub` verb conjugation [192], and `UD_Arabic-NYUAD` dependency trees [251].
- The published `CAMeL Tools` architecture [291] aligns cleanly with `UniMorph 4.0` schema conventions [292] and `Living Arabic` multi-dialectal glossaries [253].

#### Case-Ending Diacritization Collapse and Licensing Quarantine

Two verified hazards govern production deployment. First, commercial builds must quarantine copyleft `GPL v2`/`GPL v3.0` packages (`r13` DBs, `PyArabic`, `Mishkal`) and non-commercial corpora (`UD_Arabic-PADT` `CC BY-NC-SA 3.0`) [191], anchoring runtime delivery on `MIT` and `CC BY 4.0` assets [69], [125]. Developers must also isolate `unimorph/ara_atb`'s `CC BY-SA 3.0` share-alike tables from closed proprietary redistribution and quarantine `PyArabic` inside offline prep scripts [70].

Second, Classical benchmark headlines conceal severe syntactic CE failure on fresh modern prose. Classical `Tashkeela` spans `75` million pre-modern book words [297], masking genre shift. On the contamination-free March 2024 MSA `CATT` benchmark across `13` systems, leading `CATT-ED` jumped to `8.62%` CE DER and `34.19%` WER [299]. On that clean test set, `GPT-4-turbo` hit `9.52%` CE DER and `38.31%` WER, exposing contamination behind its `0.55%` score on `2017` WikiNews [299].

The unrefereed `2025` arXiv preprint `Sadeed` corroborated this failure mode on Classical text: scoring case endings raised corrected-Fadel error from `0.75%` DER (`1.71%` WER) to `1.14%` DER (`2.63%` WER) while exposing Abbad/Fadel train-test leakage [348]. Meanwhile, legacy `Shakkala` relies on unmaintained TensorFlow `2.9` with an unspecified license [295].

General-purpose Large Language Models (LLMs) also struggle with nonconcatenative inflection, guiding two concrete pipeline guardrails:

- The `YallaMorph` benchmark documents persistent LLM breakdowns on weak and cliticized Arabic verbs [131], reinforcing why `WildDiacs` morphological disambiguation outperforms blind neural generation [298].
- Rule-plus-Transformer residual hybrids substantially reduce morphology-to-phonology mapping errors [179], pairing cleanly with `CCPD` selective vocalization [46] and human review on A1-B1 texts.

Analytic confidence in these audited counts, license traps, and MSA case-ending error ceilings is high because every figure was verified directly on `2026-12-26`, with the `Sadeed` preprint [348] explicitly flagged as unrefereed. An independent contamination-free MSA diacritizer benchmark reaching $< 1.0\%$ CE DER and $< 3.0\%$ CE WER on unseen news prose without morphological analyzer constraints, or a license closure on `CAMeL Morph`, would falsify these guardrails.

### 6.3 Multidialectal Speech Recognition, Local Text-to-Speech and Decoupled 68-Phoneme Pronunciation Training

#### Multidialectal Speech Recognition, Local Text-to-Speech and Phoneme-Level Pronunciation Evidence

Adjudicating Arabic Computer-Assisted Language Learning (CALL) speech pipelines via Analysis of Competing Hypotheses (ACH) compares plug-and-play neural automation (`H6A`) and total rejection (`H6B`) against a decoupled local hybrid (`H6C`). Live code inspections and `2024` to `2026` peer-reviewed speech benchmarks decisively refute `H6A` across Text-to-Speech (TTS), Automatic Speech Recognition (ASR), and Computer-Assisted Pronunciation Training (CAPT).

Local offline Arabic TTS engines fail `L0` multi-talker HVPT requirements. `Piper v1.9.2` (`GPL v3.0`) routes Arabic through `espeak-ng`, which severely misreads unvoweled text unless diacritized upstream [302]. Both `Piper` and `Meta MMS-TTS` ship only a single formal speaker voice and carry licensing restrictions audited in the table below, keeping natural multi-talker recordings mandatory for `L0` phonics and confining vocalized TTS strictly to supplemental `L2`-`L8` reading audio.

Multidialectal ASR fails even more sharply. Although `faster-whisper v1.2.1` runs cleanly under an `MIT` license [306], an `Interspeech 2025` study proved MSA Whisper pre-training fails to transfer to regional spoken Arabic [350]. The audit table below separates peer-reviewed and live-verified local TTS, dialect ASR, and `68`-phoneme Mispronunciation Detection and Diagnosis (MDD) ceilings cleanly from unrefereed `2026` arXiv preprints.

**Audited Local TTS, Multidialectal ASR and 68-Phoneme MDD Failure Bounds (2024 to 2026)**

| System or Benchmark (Status) | Audited Quantitative Failure Bound | Operational Architectural Implication |
|:---|:---|:---|
| `Piper ar_JO-kareem` ONNX voice (live audit) [303] | Single male Jordanian speaker (`63.2` MB); upstream `arabicttstrain` dataset has unspecified GitHub license. | Unsuitable for multi-talker `L0` HVPT; verify dataset license before commercial bundling. |
| `Meta MMS-TTS ara` (live audit) [304] | Single formal religious-read voice under non-commercial `CC BY-NC 4.0`. | Quarantine from commercial platforms; cannot teach dialectal or multi-talker contrasts. |
| `WhisperX v3.8.6` default aligner (live audit) [307] | `BSD 2-Clause` engine hardcoding `"ar"` alignment to unvoweled `wav2vec2-large-xlsr-53-arabic` (`39.59%` WER / `18.18%` Character Error Rate [CER]). | Outputs unvoweled letters only, erasing short vowels and *shadda*; ban from CAPT alignment. |
| `Casablanca` 8-Dialect ASR (peer-reviewed `EMNLP 2024`) [309] | Exposes steep zero-shot regional WER disparities across Algerian, Egyptian, Emirati, Jordanian, Mauritanian, Moroccan, Palestinian, and Yemeni speech. | Require regional dialect adaptation for shadowing transcription rather than generic MSA models. |
| `NADI 2025` Shared Task (peer-reviewed `ArabicNLP`) [349] | `93.89%` baseline → `35.68%` best WER (`12.20%` CER); spoken diacritization `88%` → `55%` WER. | Generic ASR collapses on dialect speech; confine tuned ASR strictly to shadowing transcripts. |
| Algerian Whisper Audit (peer-reviewed `ArabicNLP 2026`) [351] | `60.1%` → `31.3%` overall WER; `44.0%` Arabic-French code-switching WER; $< 50\%$ named entities intact. | Code-switched Maghrebi speech breaks standard ASR and entity recovery. |
| Levantine `SHAMS` (peer-reviewed `ArabicNLP 2026`) [354] | `1,300` utterances across `5` Levantine varieties proving diacritized script still hides spoken phonology. | Orthographic transcripts cannot substitute for phonetic transcription in dialect CAPT. |
| `Almieyar` 17-Dialect Benchmark (unrefereed `2026` arXiv preprint) [352] | Zero-shot `GPT-4o` `35.0%` WER; `Whisper-Large-v3` `49.5%` WER across `17` regional varieties. | Corroborates peer-reviewed regional WER ceilings against zero-shot deployment. |
| Sudanese Whisper Audit (unrefereed `2026` arXiv preprint) [353] | `67.38%` WER; `10.8` to `12.7` normalization WER swing; corrupted mirror kept `85/3,547` (`2.40%`) aligned rows. | Audit corpus alignment and orthographic normalization before interpreting dialect WER. |
| `Wav2Vec2-BERT` Connectionist Temporal Classification (CTC) vs. `Qwen3-ASR-1.7B` (`ArabicNLP 2026` + `IQRA` preprint) [311], [356] | `Wav2Vec2-BERT` CTC beats LoRA `Qwen3-ASR-1.7B` (`0.6702` F1 / `0.0445` Phoneme Error Rate [PER]); `IQRA 2026` reaches `0.7201` F1 vs. `0.4414` baseline. | Reject autoregressive Speech LLMs whose priors smooth over errors; deploy `68`-phoneme Self-Supervised Learning (SSL) CTC. |

*Note: Peer-reviewed ACL/EMNLP/ArabicNLP/Interspeech benchmarks and live repository audits (2026-12-26) explicitly separated from unrefereed 2026 arXiv preprints cited per row.*

Cross-country `17`-dialect coverage models confirm regional generalization remains brittle across Arab speech families [310]. Because standard Arabic ASR strips short vowels, *shadda*, and plain-versus-emphatic contrasts, the `2025` arXiv preprint `QuranMB.v1` introduced `68`-phoneme MSA MDD inventories [355]. Peer-reviewed `ArabicNLP 2026` comparisons confirm non-autoregressive SSL `Wav2Vec2-BERT` CTC outperforms Large Audio-Language Models (LALMs) like `Qwen3-ASR-1.7B` because autoregressive priors rewrite learner errors into fluent text.

**Analysis of Competing Hypotheses Matrix for Arabic Diacritization, ASR and CAPT (Debate 6)**

| Diagnostic Evidence Stream | `H6A` (Plug-and-Play Neural) | `H6B` (Reject Automation) | `H6C` (Decoupled Hybrid) | Operational Engineering Impact |
|:---|:---:|:---:|:---:|:---|
| Fresh MSA CE diacritization (`CATT-ED` `8.62%` DER / `34.19%` WER; `Mishkal` `60.84%` WER) [294], [299] | `--` | `-` | `++` | Refutes `H6A`: ban blind full-*iʿrāb* vocalizers; pair `CAMeL Morph` with `CCPD`. |
| Multidialectal ASR collapse (`31.3%` to `67.38%` WER across `NADI`, Algerian, `Almieyar`) [349], [351], [352] | `--` | `+` | `++` | Refutes `H6A`: restrict dialect-tuned ASR strictly to shadowing transcription. |
| Unvoweled `XLSR-53` (`39.59%` WER) and `Wav2Vec2-BERT` CTC beating `Qwen3-ASR-1.7B` (`0.6702` F1) [308], [311], [356] | `--` | `-` | `++` | Refutes `H6A` and `H6B`: anchor CAPT on `68`-phoneme SSL-CTC alignment. |
| Asymmetric emphatic `F2` drop (`300` to `700 Hz`) and `1.8` to `2.3x` moraic *shadda* timing [20], [25] | `--` | `-` | `++` | Refutes `H6A`: pair CTC with direct acoustic formant and duration checks. |
| Live-audited permissive morphology (`CAMeL Morph` `CC BY 4.0`, `UniMorph` `801K` rows, `CCPD`) [46], [125], [134] | `0` | `--` | `++` | Refutes `H6B`: deterministic open Arabic NLP tooling is immediately deployable. |

*Note: ACH adjudication yields zero unexplained inconsistencies for `H6C` versus `4 --` against `H6A` and `1 --` / `3 -` against `H6B` (audited 2026-12-26).*

#### Decoupled Local Speech Architecture and Worked Four-Token Diagnostic

Safe Arabic CALL therefore strictly decouples multi-talker HVPT audio, vocalized supplemental TTS, dialect-tuned shadowing ASR, and advisory `68`-phoneme acoustic Digital Signal Processing (DSP) CAPT, as shown below.

```mermaid
flowchart LR
    NAT["Multi-Talker Natural Audio (6+ Voices)"] --> HVPT["L0 HVPT Minimal Pairs (/a, i, u/)"]
    TXT["Arabic Lesson Text"] --> MORPH["CAMeL Morph CC BY 4.0 + CATT/WildDiacs"]
    MORPH --> CCPD["CCPD Partial Diacritics (B1-B2 Reading)"]
    MORPH --> TTS["Vocalized Local TTS (L2-L8 Audio Only)"]
    SPK["Learner Speech Input"] --> ASR["Dialect-Tuned faster-whisper (Shadowing Only)"]
    SPK --> CTC["68-Phoneme Wav2Vec2-BERT SSL-CTC"]
    SPK --> DSP["Acoustic DSP (F2 Drop, Pharyngeal, Shadda Ratio)"]
    CTC --> ADV["Advisory Visual CAPT Coaching (Non-Gating)"]
    DSP --> ADV
```

Instrumental phonetics explains why `68`-phoneme CTC still requires direct acoustic measurement. Coronal emphatics (`ص ض ط ظ`) lower adjacent vowel second formant (`F2`) by `300` to `700 Hz` across vowel-dependent windows [20], while Lebanese timing studies confirm geminates hold `1.8` to `2.3x` singleton duration with compensatory preceding-vowel shortening [25]. The four-token diagnostic below shows how `H6C` prevents silent false passes.

> [!example] Four-Token Local Arabic CAPT Diagnostic and Domain-Shift Sensitivity Audit
> **Scenario and Inputs:** An English-L1 intermediate learner records four local diagnostic targets. Targets `1` and `2` test emphatic `طِين` `/tˤiːn/` ("clay") mispronounced as plain `*تِين` `/tiːn/` ("figs") and geminate `دَرَّسَ` `/darːasa/` ("he taught") reduced to singleton `*دَرَسَ` `/darasa/`. Targets `3` and `4` test unvoweled passive `كتب التقرير` (`كُتِبَ التَّقْرِيرُ` `/kutiba tːaqriːru/`) read aloud as active `*كَتَبَ` plus an Algerian or Levantine code-switched phrase. We compare `WhisperX` (`XLSR-53` `39.59%` WER) [308], `Qwen3-ASR-1.7B` (`0.6702` F1) [311], and `H6C` (`68`-phoneme `Wav2Vec2-BERT` CTC plus acoustic DSP).
>
> **Assumptions and Applicability:** Acoustic thresholds rely on native emphatic `300` to `700 Hz` `F2` drops and short-lag Voice Onset Time (VOT) [18], [275] plus `1.8` to `2.3x` moraic *shadda* duration ratios [25]. Phoneme scoring assumes `QuranMB` `68`-phoneme MSA MDD generalizes imperfectly to non-Quranic L2 speech.
>
> **Qualitative Expectation:** Unvoweled `XLSR-53` [308] and autoregressive `Qwen3-ASR-1.7B` [311] should falsely pass tokens `1` to `3` via orthographic normalization and linguistic priors while collapsing on token `4`. Conversely, `H6C` should flag tokens `1` to `3` explicitly and divert token `4` away from MSA CAPT.
>
> **Step-by-Step Analysis:**
> 1. *Emphatic collapse (`طِين` → `*تِين`):* `WhisperX` maps plain `/tiːn/` onto expected prompt text or swaps lexical items, while `Qwen3-ASR-1.7B` priors smooth over the subtle stop error [308], [311]. `H6C` `68`-phoneme CTC catches plain `/t/` directly. Parallel DSP flags missing `300` to `700 Hz` `F2` lowering and aspirated `[tʰ]` VOT [18], [275].
> 2. *Geminate loss (`دَرَّسَ` → `*دَرَسَ`):* Unvoweled `XLSR-53` strips *shadda* completely so both tokens map to `درس` [308]. `H6C` CTC flags singleton `/r/` while rate-normalized DSP measures a `1.1x` consonant ratio failing the `1.8` to `2.3x` moraic target [25], [31].
> 3. *Hidden passive vocalization (`كُتِبَ` → `*كَتَبَ`):* Unvoweled character CTC treats active and passive identically (`كتب`) [308]. `H6C` `CCPD` prints the passive *ḍamma* (`كُتِبَ`) on the prompt [46] while `68`-phoneme CTC flags `/a-a/` replacing `/u-i/` [39], [355].
> 4. *Code-switched dialect utterance:* Zero-shot `Whisper-Large-v3` (`49.5%` WER) [352] and fine-tuned Algerian models (`44.0%` code-switched WER) [351] corrupt entities and dialect phonology. `H6C` routes this clip strictly to dialect shadowing transcripts without automated pronunciation grading.
>
> **Verification:** Every failure bound matches live-audited and peer-reviewed evidence: `XLSR-53` `39.59%` WER [308], `Wav2Vec2-BERT` CTC beating `Qwen3-ASR-1.7B` (`0.6702` F1) [311], and `IQRA 2026`'s `0.7201` F1 ceiling [356].
>
> **Sensitivity and Perturbation:** Because public `68`-phoneme MDD benchmarks (`QuranMB.v2`) evaluate Quranic MSA rather than spontaneous English-L1 speech, domain shift directly limits gating reliability [355]. From `IQRA 2026`'s `0.7201` F1 ceiling [356], a relative drop of just `16.68%` (`0.1201` absolute F1) crosses below the `0.60` F1 reliability floor. A `-20%` domain-shift drop yields `0.5761` F1 and a `-25%` drop yields `0.5401` F1, mandating that phoneme flags remain advisory alongside visual `F2` trajectories and duration-ratio meters.

Real-time Magnetic Resonance Imaging (rtMRI) of Cairene pharyngealization [357], fricative cue-weighting research [26], and dialectal Grapheme-to-Phoneme (`DialG2P`) modeling [61] reinforce this advisory boundary. Asymmetric coarticulatory spread across vowel boundaries means binary phone labels can misattribute plain-emphatic borders unless paired with visual formant traces.

> [!warning] Never Use Single-Speaker TTS for L0 HVPT or Hard Pass/Fail CAPT Gating
> Deploying single-speaker `Piper ar_JO` (`kareem`) or `MMS-TTS` for `L0` emphatic minimal pairs risks speaker overfitting and unlicensed commercial bundling. Equally, gating learner advancement on $\le 0.72$ F1 Quranic-proxy MDD models risks misgrading authentic L2 accents; mandate natural multi-talker audio for `L0` HVPT and advisory visual feedback for CAPT.

Analytic confidence is high for the failure mechanisms refuting `H6A` across peer-reviewed ASR and MDD benchmarks [311], [349], [351]. Live repository and model-card audits corroborate those ceilings across local TTS and alignment engines [302], [307]. Overall confidence in end-to-end `68`-phoneme CTC plus `F2` CAPT accuracy on spontaneous Western-L1 speech is calibrated to **moderate** pending open L2 learner corpora, with `2026` arXiv preprints (`Almieyar` [352] and `IQRA 2026` [356]) transparently flagged as unrefereed. A zero-shot multilingual ASR or Speech LLM scoring $< 5\%$ WER on unseen dialectal code-switching alongside $\ge 0.95$ phoneme F1 on L2 emphatic, pharyngeal, and geminate errors without `68`-phoneme CTC or formant checks would falsify `H6C`.

## 7. Multi-Entry Roadmaps, Upstream Lang-Site Blueprint & Epistemic Governance

### 7.1 Multi-Entry Roadmaps: Zero-to-A2 Foundation, Integrated MSA+Spoken & Reading/Media C1

Partitioning the `94`-node (`675`-hour) Arabic Language Knowledge Graph into six topologically valid tracks resolves the core divergence among adult learners. The full registry contains `90` core curriculum nodes spanning Layers `L0` through `L9` (`641` hours) alongside `4` optional Semitic linguistics and Second Language Acquisition (SLA) theory nodes (`L0.T1` through `L0.T4`, `34` hours). Automated verification over all `325` directed edges (`146` hard prerequisites, `132` soft prerequisites, and `47` theoretical bridges) confirms zero broken hard prerequisites in every track.

Linear one-size-fits-all Arabic sequences impose avoidable attrition across divergent proficiency goals. Requiring a formal journalism or diplomatic reader to finish nine spoken regional dialect modules (`L7`, `68` hours) needlessly delays unvoweled Common European Framework of Reference (CEFR) C1 reading. Conversely, forcing a communicative learner through nine Classical *al-Fuṣḥā* (`الفُصْحَى` `/alfusˤħaː/`) and rhetoric (*ʿilm al-balāgha*, `عِلْمُ البَلَاغَةِ` `/ʕilmu lbalaːɣati/`) modules (`L8`, `71` hours) compounds diglossic frustration documented among study-abroad cohorts [314]. Compared against `full_bottom_up` (`641` hours), the three primary tracks save between `137` and `332` structured hours while preserving `L0` Abjad gating, `L1` root-pattern foundations, `L3` and `L4` verbal mechanics, and staged diacritic fading [327].

**Curated Arabic Knowledge Graph Track Matrix and Weekly Pacing Benchmarks**

| Curated Track | Nodes / Hours | Hours Saved | 10h/Week Pace | Layer Distribution & Operational Scope |
|:---|---:|---:|---:|:---|
| `full_bottom_up` | 90 / 641h | Baseline | 64.1 weeks | All core layers (`L0` 9/57h, `L1` 9/59h, `L2` 9/61h, `L3` 10/74h, `L4` 9/65h, `L5` 9/64h, `L6` 8/52h, `L7` 9/68h, `L8` 9/71h, `L9` 9/70h); excludes optional theory `L0.T1` to `L0.T4` (4/34h). |
| `zero_to_a2_foundation` | 46 / 309h | 332h (44 nodes) | 30.9 weeks | `L0` 9/57h, `L1` 9/59h, `L2` 7/46h, `L3` 8/60h, `L4` 5/33h, `L5` 5/35h, `L6` 2/13h, `L7` 1/6h; beginner spine to A2 Modern Standard Arabic (MSA) and diglossia orientation. |
| `integrated_msa_spoken` | 65 / 448h | 193h (25 nodes) | 44.8 weeks | `L0` 9/57h, `L1` 9/59h, `L2` 7/46h, `L3` 9/67h, `L4` 7/49h, `L5` 7/50h, `L6` 6/38h, `L7` 9/68h, `L9` 2/14h; register-compartmentalized parallel MSA plus spoken dialect fluency. |
| `msa_reading_media_c1` | 72 / 504h | 137h (18 nodes) | 50.4 weeks | `L0` 9/57h, `L1` 9/59h, `L2` 9/61h, `L3` 10/74h, `L4` 9/65h, `L5` 9/64h, `L6` 7/46h, `L8` 9/71h, `L9` 1/7h; formal literacy through unvoweled media, Classical *Fuṣḥā*, and *balāgha*. |
| `phonology_script_spoken` | 45 / 312h | 329h (45 nodes) | 31.2 weeks | `L0` 9/57h, `L1` 5/33h, `L2` 6/40h, `L3` 5/35h, `L4` 4/30h, `L5` 2/15h, `L6` 2/12h, `L7` 7/52h, `L9` 5/38h; pronunciation, script decoding, spoken Levantine/Egyptian fluency, and phonetic drills. |
| `lang_platform_authoring` | 50 / 357h | 284h (40 nodes) | 35.7 weeks | `L0` 9/57h, `L1` 8/54h, `L2` 5/35h, `L3` 8/61h, `L4` 6/44h, `L5` 2/15h, `L7` 3/21h, `L9` 9/70h; software specification uniting core drills with the full `L9` SLA and NLP stack. |

*Note: All node counts, per-layer hour allocations, and zero-broken-hard-prerequisite checks were computed mechanically from `data/node-registry.json` on 2026-12-26; pacing reflects 10 structured hours per week excluding concurrent extensive reading and conversation.*

At `10` structured hours per week, `zero_to_a2_foundation` (`309` hours, roughly `31` weeks) spans four sequential phases. Learners complete full `L0` script and phonics (`57` hours) and `L1` to `L2` morphology and nominal syntax (`105` hours), followed by `L3` to `L4` verbal cores (`93` hours) and `L5` to `L7` clause and diglossia entry (`54` hours). Early full short-vowel *ḥarakāt* (`الحَرَكَات` `/alħarakaːt/`) build durable lexical-phonological entries that transfer directly onto unvoweled reading [327]. That progression mirrors Processability Theory (PT) lexical-to-phrasal stages [271].

Communicative learners follow `integrated_msa_spoken` (`448` hours, roughly `45` weeks). After the shared `L0` to `L2` core (`162` hours), the third phase consolidates `L3` through `L5` MSA morphosyntax (`166` hours). The fourth phase pairs `L6` pragmatics and `L9` High-Variability Phonetic Training (HVPT) with the complete `L7` dialect bridge (`120` hours combined). Explicit register separation prevents pragmatically infelicitous formal street speech (`#مَاذَا تُرِيدُ أَنْ تَأْكُلَ؟` *mādhā turīdu ʾan taʾkula?*, `/maːðaː turiːdu ʔan taʔkula/`) without producing ungrammatical hybrid blends (`*لَمْ بَرُوحْ`) seen in mixed novice classrooms [316].

Formal literacy learners pursue `msa_reading_media_c1` (`504` hours, `50` to `51` weeks). Following `L0` (`57` hours), the second phase masters complete `L1` to `L4` morphology (`259` hours), and the third links `L5` and `L6` discourse with `L9.03` diacritic fading (`117` hours). The closing phase finishes all nine `L8` Classical, *balāgha*, and indigenous *al-naḥw* (`النَّحْو` `/anːaħw/`) and *al-ṣarf* (`الصَّرْف` `/asˤːarf/`) nodes (`71` hours). Graded reading aligns with nineteen-level BAREC readability [300] and SUBTLEX-AR subtitle frequencies [282].

Structured track budgets exclude the extensive reading, audio listening, and spaced repetition hours needed to automatize `5,000` lemmas contextualized by the metadata-verified Buckwalter-Parkinson frequency spine [280]. Heritage speakers, framed via metadata-verified Hillman [317], require a placement branch skipping `L0` phonics for `L2` to `L8` literacy. Cross-linguistic transfer effects framed in metadata-verified Alhawary [171] and corroborated by read developmental data [272] further warrant early English-L1 gender-agreement contrasts. Confidence is high for the verified DAG topology and zero-broken-prerequisite structure, with moderate precision on pacing variance. Cohort telemetry showing learners who bypass `L0` phonics or `L4` weak verbs match compliant peers on unvoweled B2 to C1 comprehension and oral intelligibility would falsify this staging [314].

### 7.2 Upstream Blueprint for a Blue-Book + Kumon + Phonics Lang-Site Platform

Monolithic flashcard platforms degrade Arabic acquisition by collapsing Abjad phonics, descriptive morphology, selective diacritic fading, timed production, and long-term scheduling into one queue. That coupling violates conditional diacritic facilitation [46], exemplar-to-root staging [89], and root-sibling spacing hygiene [290]. The `lang_platform_authoring` track (`50` nodes, `357` hours) compiles schema-v3.0 `arabic-language-graph.json` (`math_enabled: false`, `require_equations: false`) into five decoupled local-first subsystems.

These five subsystems bind directly to schema-v3.0 fields (`atomic_subconcepts[].formula`, `canonical_pseudocode`, `failure_modes_and_pitfalls`, `mastery_checkpoints`, and typed `edges`). A Module 0 natural-audio Phonics and HVPT gate [34] precedes a Blue-Book descriptive reference [3] and a Kumon Processing Instruction (PI) timed drill engine backed by open lexicons [125]. A client-side `fsrs-rs` WebAssembly (WASM) scheduler enforces root-sibling burying [290], while an offline Arabic Natural Language Processing (NLP) and advisory `68`-phoneme Computer-Assisted Pronunciation Training (CAPT) layer handles partial vocalization and acoustic checks [298], [311].

Verified node `L4.05` (*Hollow Medial-Weak Verbs (Ajwaf, C2=و/ي) & Closed-Syllable Vowel Shortening*, `9` hours, present in all `6` tracks, `11` directed edges) illustrates this software contract end to end. Hollow verbs (*ajwaf*, `أَجْوَف` `/ʔadʒwaf/`) undergo deterministic vowel shortening because MSA prohibits medial superheavy `*CVVC` syllables [177], yet trigger severe L2 garden-path reading errors [116] and large language model generation failures [131].

**Schema-v3.0 to Runtime Platform Contract on Verified Node L4.05 (Hollow Verbs, 9 Hours, 11 Edges)**

| Platform Subsystem | Bound Schema Fields | Deterministic Runtime Behavior on `L4.05` | Grounding & License Guardrail |
|:---|:---|:---|:---|
| 1. DAG Prerequisite Gate | `edges` (`6` in, `5` out) & `tracks` (`6/6`) | Enforces incoming hard prereqs `L4.01` and `L0.08`, soft prereqs `L3.06`, `L3.08`, `L3.09`, and bridge `L1.01` before unlocking `L4.07`, `L4.08`, `L4.09`, `L5.02` (`كَانَ`, `صَارَ`, `مَا زَالَ`), and `L6.08`. | Prevents skipped syllable-weight gating; links hollow stems to clinical aphasia glide resurfacing [89]. |
| 2. Blue-Book Reference | `atomic_subconcepts[].formula`, `canonical_pseudocode`, `failure_modes_and_pitfalls` | Renders monospace paradigms (`قَالَ` *qāla* `/qaːla/` → `قُلْتُ` *qultu* `/qultu/`, `بَاعَ` → `بِعْتُ`, `خَافَ` → `خِفْتُ`, jussive `لَمْ يَقُلْ` `/lam jaqul/`, `لَمْ يَكُنْ`, passive `قِيلَ` `/qiːla/`, `أُرِيدَ`) plus `*`-ungrammatical traps (`*قَالْتُ`, `*لَمْ يَقُولْ`, `*لَمْ يَكُونْ`, `*ق-ا-ل`) [3]. | Explicitly separates `*` ungrammaticality from `#` register misfires; targets empirical CALL errors [341]. |
| 3. Kumon Timed Engine | `mastery_checkpoints` + lexicon bindings | Generates timed hollow inflection sprints from `CAMeL Morph MSA v1.0` (`CC BY 4.0`, `1.45B` analyses) [125] with `CCPD` hover-faded diacritics [46], avoiding LLM weak-verb errors [131]. | Quarantines legacy GPL v2 `r13` databases (`CAMeL Tools` [69]) and `CC BY-NC-SA 3.0` `UD_Arabic-PADT` [191] out of commercial builds. |
| 4. `fsrs-rs` WASM Scheduler | Root-tagged recall items | Schedules active retrieval via `FSRS-6/7` [290] while burying sibling cards sharing roots `{ق-و-ل}` or `{ك-و-ن}` across days to block priming illusions and strengthen predictive retrieval [335]. | Prevents artificial within-session root priming while preserving timed production fluency. |
| 5. Advisory CAPT Overlay | Multi-talker audio + `L9.09` acoustic checks | Pairs `Wav2Vec2-BERT` Connectionist Temporal Classification (CTC) [311] with vowel-duration ratios verifying long `[qaːla]` versus shortened `[qultu]` and moraic geminates [25]. | Keeps automated feedback strictly advisory; bans single-speaker TTS for `L0` minimal-pair drills [302]. |

*Note: All 11 edges, 9-hour budget, and 6-track memberships for `L4.05` match `data/node-registry.json` verbatim on 2026-12-26; open dataset and engine licenses reflect live audits on that date.*

> [!warning] Asynchronous Attrition and Share-Alike Packaging Risks
> Porting lab and classroom SLA gains [39], [277], [327] into a self-paced web tool carries real conversational attrition risk: learners can pass timed `L4.05` sprints while stalling on live *duʿāʾ* pragmatics (`L6`) and dialectal speech (`L7`). Architects must also note that `CC BY-SA 3.0` share-alike terms on `unimorph/ara_atb` [134] restrict closed proprietary lexicon redistribution, while GPL-3.0 tools (`PyArabic` [70], `Mishkal` [294]) belong strictly in offline developer scripts.

Pairing MIT-licensed `CAMeL Tools` (`v1.6.0`) [69] with `WildDiacs` partial-diacritic filtering [298] and `CAMeL Morph` [135] yields an auditable, commercially permissive pipeline. Analytic confidence is high for schema-v3.0 field alignment, `L4.05` edge topology, and live-audited licenses. Overall confidence in end-to-end digital learning efficacy is calibrated to moderate because no multi-year randomized A/B test yet evaluates this complete integrated Arabic web stack [34]. Telemetry showing below `20%` completion on interactive oral drills, or zero transfer to live American Council on the Teaching of Foreign Languages (ACTFL) Oral Proficiency Interview (OPI) and unvoweled C1 scores, would falsify this portability model.

### 7.3 Corpus Governance, Key Assumptions (A1-A8) & Falsifier Triggers

Ongoing governance rests on a deterministic mechanical audit verified on `2026-12-26` across the six domain evidence files and global citation ledger. Collapsing cross-file duplicates yields contiguous, case-unique canonical URLs partitioned cleanly into independent Origin Clusters, with zero discovery-only or unlabelled entries.

**Deterministic Corpus Audit and Read-Status Reconciliation (Verified 2026-12-26)**

| Audit Dimension | Verified Metric | Exact Breakdown & Epistemic Governance Boundary |
|:---|:---|:---|
| Source Table & Canonical URLs | `435` rows → `358` canonical IDs | `72`, `72`, `71`, `75`, `75`, and `70` raw rows collapse `77` cross-file duplicates across `51` anchors into IDs `1` through `358` (`0` URL or DOI-case duplicates). |
| Independent Origin Clusters | `78` clusters (`358/358` synced) | `65` High (`314` IDs, `87.7%`), `12` Medium (`37` IDs, `10.3%`), and `1` Low group (`7` unrefereed self-study portals, `2.0%`, strictly excluded from standalone warrants). |
| Read-Status Reconciliation | `291/144` raw; `241/117` unique | `66.9%` raw read (`67.3%` unique read) versus `33.1%` raw unread (`32.7%` unique URL-verified unread); `0` discovery-only and `0` unlabelled rows. |

*Note: Counts reconcile automated source-table parsing against `research/sources-ledger.json` and `research/synthesis-matrix.md` on 2026-12-26.*

Durable graph maintenance separates stable Arabic linguistics from evolving learner demographics, cross-domain CAPT extrapolations, license shifts, and unrefereed 2025 to 2026 arXiv preprints (`Sadeed` [348], `Almieyar` [352], `IQRA 2026` [356]). Independent peer-reviewed MSA diacritization and 68-phoneme pronunciation benchmarks corroborate every directional warning raised in those preprints [299], [311]. Eight explicit Key Assumptions (`A1` through `A8`) link objective falsifier thresholds directly to deterministic schema revisions.

**Key Assumptions Check (A1 to A8), Quantitative Falsifier Signposts, and Deterministic Schema Revision Triggers**

| ID | Load-Bearing Assumption | Quantitative Falsifier Signpost | Affected Layers | Deterministic Fallback Patch |
|:---|:---|:---|:---|:---|
| `A1` | English-L1 transfer profile governs `L0` to `L6` diagnostics [19], [115], [327]. | Intake exceeds `35%` heritage or Semitic/Perso-Arabic-script L1 learners [317]. | `L0`, `L1`, `L7` | Branch a heritage literacy track bypassing `L0` phonics into `L2` to `L8` unvoweled morphosyntax. |
| `A2` | MSA plus Levantine or Egyptian active dialect and 4-pole receptive bridges generalize broadly [58], [248], [314]. | Demand exceeds `30%` for active Gulf (`b-` irrealis [222]) or Maghrebi fluency. | `L7` | Expand `L7` comparative profiles into full parallel productive Gulf and Maghrebi Kumon tracks. |
| `A3` | Lab and classroom SLA gains port cleanly to asynchronous web tutoring [34], [46], [290]. | Telemetry drops below `20%` oral/pragmatic completion or yields null OPI transfer [39]. | `L6`, `L7`, `L9` | Require live tutor conversation gates and peer *duʿāʾ* role-plays before B1+ unlocks. |
| `A4` | Cross-L2 `HVPT` and Quranic MSA `68`-phoneme MDD generalize to English-L1 speech [25], [275], [355]. | Phonetician audit finds CTC `F1 < 0.60` or acoustic F2 correlation `r < 0.70` [356]. | `L0`, `L9` | Lock CAPT permanently to advisory F2-trajectory and duration-ratio visual overlays. |
| `A5` | Error bounds in 2025 to 2026 arXiv preprints hold under peer review [348], [353], [356]. | Camera-ready peer-reviewed versions shift WER or F1 metrics by `> 10` percentage points [299]. | `L9` | Patch `L9` benchmark tables and numeric ceilings while retaining hybrid error-aware guardrails. |
| `A6` | `FSRS-6/7` root-sibling burying plus timed output builds real-time inflection speed [290], [335]. | Controlled Arabic trial shows unburied flashcards match sibling-buried timed sprints. | `L1`, `L4`, `L9` | Relax sibling-burying constraints in `fsrs-rs` and simplify card-generation dependencies. |
| `A7` | Permissive licensing stays cleanly isolated from GPL and NC datasets [125], [191], [296]. | License shift on `CAMeL Morph` or legal audit rejecting `CC BY-SA 3.0` derivative bundling. | `L9` | Restrict copyleft scripts (`PyArabic`, `Mishkal`) offline and serve strictly permissive JSON [70], [294]. |
| `A8` | Single-speaker local TTS (`Piper ar_JO`, `MMS-TTS`) cannot replace multi-talker `L0` audio [34], [303], [358]. | Open multi-talker TTS ($\ge 6$ voices) clears $\ge 95\%$ intelligibility with `300` to `700 Hz` F2 shifts and `1.8` to `2.3x` geminates [25]. | `L0`, `L9` | Promote verified multi-talker open TTS to supplementary `L0` drill synthesis alongside natural baselines. |

*Note: All eight assumptions and thresholds were frozen on 2026-12-26 against the 358-entry canonical ledger; zero headline verdicts depend on preprints or metadata-verified works without read primary corroboration.*

Analytic confidence in this governance framework is high because every corpus count, Origin Cluster boundary, and revision signpost is mechanically verified. Crossing any trigger in `A1` through `A8` executes a versioned schema update rather than silent epistemic drift, including expanding active Maghrebi negation drills (`n-...-u` [243]) under `A2`. Because `117` canonical entries remain URL-verified via scholarly metadata rather than full-text body reads, transparent tracking of those paywalled classics anchors future audit passes.

## Suggested PDFs/articles for a possible second research pass

The fifteen priority paywalled monographs, reference grammars, and edited-volume chapters tabulated below were verified via scholarly publisher metadata, abstracts, and Digital Object Identifier (DOI) records during this pass. Where referenced across Sections 1 through 7, these works were cited strictly for metadata-verified conceptual and bibliographic framing alongside read primary empirical corroboration, with full-text body consultation deferred to a focused second research pass.

**Priority Metadata-Verified Monographs and Studies for Second-Pass Full-Text Extraction**

| Priority Work & Authors | Year | Ledger ID | Targeted Full-Text Extraction Scope for Second Pass |
|:---|---:|---:|:---|
| Badawi, Carter, Gully & Awad, *Modern Written Arabic: A Comprehensive Grammar* (2nd ed.) | 2015 | [73] | Audit marginal media MSA *iḍāfa*, passive *min qibali*, and conditional attestations (`L2` to `L8`). |
| Brustad, *The Syntax of Spoken Arabic: Moroccan, Egyptian, Syrian, and Kuwaiti Dialects* | 2000 | [75] | Extract comparative four-pole participle, negation, and genitive tables (`L7`). |
| McCarthy, *A Prosodic Theory of Nonconcatenative Morphology* | 1981 | [78] | Cross-check autosegmental tier diagrams against computational root models (`L1`). |
| Mansouri, *Agreement morphology in Arabic as a second language* | 2005 | [167] | Extract implicational matrices for Stage 3 versus Stage 4 agreement (`L0.T4`). |
| Alhawary, *Arabic Second Language Acquisition of Morphosyntax* | 2017 | [171] | Extract cross-L1 English versus French/Spanish gender and concord error rates (`L5`). |
| Alhawary, *Arabic Second Language Learning and Effects of Input, Transfer, and Typology* | 2019 | [273] | Audit input-frequency and transfer effects refining Processability pacing (`L0.T4`). |
| Al-Batal (ed.), *Arabic as One Language: Integrating Dialect in the Arabic Language Curriculum* | 2017 | [226] | Compare integrated rubrics and proficiency data against parallel-track critiques (`L7`). |
| Younes, *The Integrated Approach to Arabic Instruction* | 2014 | [274] | Inspect classroom syllabus ratios and register-transition exercises (`L7`). |
| Hillman, *Negotiating the Identity Label of Arabic Heritage Language Learner* | 2019 | [317] | Extract heritage placement criteria informing the `A1` heritage literacy branch. |
| Buckwalter & Parkinson, *A Frequency Dictionary of Arabic: Core Vocabulary for Learners* | 2014 | [280] | Cross-check `5,000`-lemma dispersion thresholds against `SUBTLEX-AR` and `BAREC` (`L9.03`). |
| Lancioni, *Automatic Extraction of Prepositions in a Corpus of Modern Standard Arabic Written Texts* | 2011 | [259] | Extract compound-preposition collocation distributions for diplomatic prose (`L8.02`). |
| Abdul-Raof, *Arabic Rhetoric: A Pragmatic Analysis* | 2006 | [261] | Audit complete *ʿilm al-maʿānī*, *al-bayān*, and *al-badīʿ* taxonomies (`L8.05`, `L8.06`). |
| Wahba, *A Historical Overview of Arabic Grammar Instruction* | 2022 | [345] | Extract primary archival timelines of twentieth-century *taysīr al-naḥw* reforms (`L8.08`). |
| Salvaggio, *Teachers' Pedagogical Perception and Arabic Grammar Teaching* | 2022 | [346] | Inspect quantitative instructor survey tables on classical *naḥw* versus functional framing. |
| Facchin, *Arabic Grammar Materials* | 2022 | [347] | Audit textbook comparisons of grammatical metalanguage density across AFL series. |

*Note: All 15 entries carry verified canonical global ledger IDs and publisher DOI/URL records in `research/sources-ledger.json` (read status: URL-verified unread as of 2026-12-26) and represent the highest-leverage full-text targets for a follow-on pass.*

## Sources

[2] https://doi.org/10.1093/oso/9780199257591.001.0001 - The Phonology and Morphology of Arabic
[3] https://doi.org/10.1017/cbo9780511486975 - A Reference Grammar of Modern Standard Arabic
[6] https://doi.org/10.1162/002438999554066 - The Directionality of Emphasis Spread in Arabic
[7] https://doi.org/10.1177/002383098803100205 - The Emphatic and Pharyngeal Sounds in Hebrew and in Arabic
[9] https://doi.org/10.1017/s0025100306002787 - The 'tight approximant' variant of the Arabic 'ayn
[10] https://doi.org/10.1080/14015430600576253 - The contribution of supraglottic laryngeal adjustments to voice: Phonetic evidence from Arabic
[11] https://doi.org/10.1159/000235644 - A Videofluoroscopic Study of the Emphatic Consonants in Jordanian Arabic
[13] https://doi.org/10.21437/interspeech.2012-581 - Emphatic segments and emphasis spread in Lebanese Arabic: a real-time magnetic resonance imaging study
[15] https://doi.org/10.1159/000487806 - Nasalisation in the Production of Iraqi Arabic Pharyngeals
[16] https://doi.org/10.5334/gjgl.1002 - The phonology and micro-typology of Arabic R
[18] https://doi.org/10.1177/0023830920986821 - Voice and Emphasis in Arabic Coronal Stops: Evidence for Phonological Compensation
[19] https://doi.org/10.1016/j.heliyon.2023.e13401 - Arabic emphatic consonants as produced by English speakers: An acoustic study
[20] https://doi.org/10.1121/10.0047188 - Vowel-dependent temporal patterns of emphatic coarticulation in Saudi Hijazi Arabic
[21] https://doi.org/10.1515/lingvan-2024-0197 - Estimating the location and degree of constriction and labial aperture in emphatics in Jordanian Arabic
[24] https://doi.org/10.1002/9781444335262.wbctp0124 - Word Stress in Arabic
[25] https://doi.org/10.1515/lp-2014-0009 - Geminate timing in Lebanese Arabic: the relationship between phonetic timing and phonological structure
[26] https://doi.org/10.1121/1.4922514 - Acoustic cue weighting in the singleton vs geminate contrast in Lebanese Arabic: The case of fricative consonants
[27] https://doi.org/10.1075/cilt.72.15par - Orthographic Variation in Modern Standard Arabic: The Case of the Hamza
[28] https://doi.org/10.1075/sal.3.08fre - Arabic jim and the class of Sun Letters
[29] https://doi.org/10.7275/amphonology.3041 - Variable and Exceptional Assimilation of the Definite Article [l-] in Moroccan Arabic
[30] https://doi.org/10.1515/phon-2023-0013 - Dynamic specification of vowels in Hijazi Arabic
[31] https://doi.org/10.1177/00238309241267876 - An Investigation of Language-Specific and Orthographic Effects in L2 Arabic geminate production by Advanced Japanese- and English-speaking learners
[34] https://doi.org/10.1017/s0272263125100879 - High variability phonetic training (HVPT): A meta-analysis of L2 perceptual training studies
[35] https://doi.org/10.1023/a:1025034220924 - Reading in Arabic Orthography: The Effect of Vowels and Context on Reading Accuracy of Poor and Skilled Native Arabic Readers in Reading Paragraphs, Sentences, and Isolated Words
[37] https://doi.org/10.1017/s0142716403000225 - Linguistic distance and initial reading acquisition: The case of Arabic diglossia
[38] https://doi.org/10.1007/s10548-012-0241-2 - How Does Arabic Orthographic Connectivity Modulate Brain Activity During Visual Word Recognition: An ERP Study
[39] https://doi.org/10.1037/xhp0000032 - Processing of Arabic diacritical marks: Phonological-syntactic disambiguation of homographic verbs and visual crowding effects
[40] https://doi.org/10.1177/0022219417720460 - MAWRID: A Model of Arabic Word Reading in Development
[41] https://doi.org/10.3758/s13428-020-01353-z - Matrices of the frequency and similarity of Arabic letters and allographs
[43] https://doi.org/10.3390/jemr18040030 - Eye Movement Patterns as Indicators of Text Complexity in Arabic: A Comparative Analysis of Classical and Modern Standard Arabic
[44] https://doi.org/10.3389/fpsyg.2025.1628051 - The influence of visual attention on letter recognition and reading acquisition in Arabic
[45] https://doi.org/10.1007/s10936-026-10297-y - The Vowelization Effect in Arabic Reading: A Systematic Review and the Conditional Facilitation Account
[46] https://aclanthology.org/2024.arabicnlp-1.8 - A Context-Contrastive Inference Approach To Partial Diacritization
[49] https://doi.org/10.1163/9789004385856 - The Development of the Arabic Scripts: From the Nabatean Era to the First Islamic Century According to Dated Texts
[50] https://doi.org/10.1515/9780748645299 - The Arabic Language (2nd ed.)
[51] https://doi.org/10.5281/zenodo.3744503 - Pre-Islamic Arabic
[52] https://doi.org/10.1163/9789004506251 - Quranic Arabic: From its Hijazi Origins to its Classical Reading Traditions
[53] https://doi.org/10.1093/jss/fgv035 - A Verified Arabic-IPA Mapping for Arabic Transcription Technology, Informed by Quranic Recitation, Traditional Arabic Linguistics, and Modern Phonetics
[54] https://doi.org/10.1080/00437956.1959.11659702 - Diglossia
[55] https://doi.org/10.1075/z.22.09bad - Educated Spoken Arabic: A Problem in Teaching Arabic as a Foreign Language
[58] https://doi.org/10.1093/oso/9780198701378.001.0001 - Arabic Historical Dialectology: Linguistic and Sociolinguistic Approaches
[59] https://doi.org/10.1017/9781316863060 - Arabic Sociolinguistics
[60] https://doi.org/10.1002/rrq.598 - Diglossic and Orthographic Features of Reading Comprehension in Standard Arabic: The Primacy of the Spoken Language
[61] https://aclanthology.org/2025.arabicnlp-main.38 - DialG2P: Dialectal Grapheme-to-Phoneme. Arabic as a Case Study
[62] https://aclanthology.org/2025.arabicnlp-main.18 - Capturing Intra-Dialectal Variation in Qatari Arabic: A Corpus of Cultural and Gender Dimensions
[64] https://www.unicode.org/Public/UCD/latest/ucd/ArabicShaping.txt - Unicode Character Database 18.0.0: ArabicShaping.txt
[66] https://phoible.org/languages/stan1318 - PHOIBLE 2.0: Standard Arabic Phonological Inventory (stan1318)
[67] https://en.wiktionary.org/wiki/Appendix:Arabic_script - Appendix:Arabic script
[69] https://github.com/CAMeL-Lab/camel_tools - CAMeL Tools: Open-Source Python Toolkit for Arabic NLP
[70] https://github.com/linuxscout/pyarabic - PyArabic: Arabic Language Manipulation Library for Python
[71] https://github.com/mpcabd/python-arabic-reshaper - python-arabic-reshaper: Contextual Positional Shaping Engine for Arabic
[73] https://doi.org/10.4324/9781315856155 - Modern Written Arabic: A Comprehensive Grammar (2nd ed.)
[74] https://press.georgetown.edu/Book/Modern-Arabic - Modern Arabic: Structures, Functions, and Varieties (Revised Edition)
[75] https://press.georgetown.edu/Book/The-Syntax-of-Spoken-Arabic - The Syntax of Spoken Arabic: A Comparative Study of Moroccan, Egyptian, Syrian, and Kuwaiti Dialects
[76] https://doi.org/10.1017/cbo9780511691775 - The Syntax of Arabic
[78] https://www.jstor.org/stable/4178233 - A Prosodic Theory of Nonconcatenative Morphology
[79] https://doi.org/10.1007/bf00208524 - Foot and word in prosodic morphology: The Arabic broken plural
[80] https://doi.org/10.1075/cilt.168 - The "Broken" Plural Problem in Arabic and Comparative Semitic: Allomorphy and analogy in non-concatenative morphology
[82] https://doi.org/10.1007/s11525-023-09409-4 - The roots of consonant bias in Semitic languages: a critical review of psycholinguistic studies of languages with non-concatenative morphology
[83] https://doi.org/10.1007/s11525-016-9278-3 - Weak radicals, weak suppletion, and phonological indices in Semitic
[86] https://doi.org/10.1080/23273798.2015.1048258 - Structure, form, and meaning in the mental lexicon: evidence from Arabic
[87] https://doi.org/10.1080/01690960143000245 - A re-examination of the default system for Arabic plurals
[88] https://doi.org/10.1162/002438900554497 - The Mental Representation of Semitic Words
[89] https://doi.org/10.1162/ling.2008.39.2.221 - On the Mental Representation of Arabic Roots
[90] https://doi.org/10.1016/j.bandl.2015.04.006 - Non-linear processing of a linear speech stream: The influence of morphological structure on the recognition of spoken Arabic words
[91] https://doi.org/10.1080/23273798.2014.899377 - Learnability and generalisation of Arabic broken plural nouns
[97] https://doi.org/10.16995/glossa.9834 - When Agreement isn't Agreement: Deflected Agreement in Najdi Arabic as Aspect
[99] https://doi.org/10.1111/1467-9582.00042 - Arabic Modifying Adjectives and DP Structures
[100] https://doi.org/10.1093/oso/9780195119947.001.0001 - The Feature Structure of Functional Categories: A Comparative Study of Arabic Dialects
[105] https://aclanthology.org/L16-1567 - Explicit Fine grained Syntactic and Semantic Annotation of the Idafa Construction in Arabic
[107] https://doi.org/10.1163/18776930-00801005 - The Pronominal Copula in Arabic
[108] https://doi.org/10.1162/ling_a_00385 - No Gender Polarity in Arabic Numeral Phrases
[109] https://doi.org/10.1162/ling_a_00240 - Word Order Variation in Lebanese Arabic DPs: In Support of Low Numerals
[110] https://doi.org/10.1007/s11145-020-10040-6 - Parsing written language with non-standard grammar: An eye-tracking study of case marking in Arabic
[111] https://doi.org/10.1163/15700585-12341474 - The Feminine Ending -at as a Diptote in the Quranic Consonantal Text and Its Implications for Proto-Arabic and Proto-Semitic
[112] https://doi.org/10.1075/lfab.21 - The New Arabic Lexicon and its Words: Root-based and templatic morphosyntax
[113] https://doi.org/10.1075/lfab.20.16fas - Arabic comparatives, gradation, and variation
[115] https://doi.org/10.17507/jltr.1702.12 - Morphological Processing of L2 Arabic by Indonesian Speakers
[116] https://doi.org/10.3389/fpsyg.2024.1333112 - L2 Arabic learners' processing of Arabic garden-path sentences: a consistent reading pattern
[117] https://doi.org/10.1075/arli.00010.gha - Acquisition of noun plurals in Egyptian-Arabic speaking children: Using language corpora to inform language milestones
[118] https://doi.org/10.1075/arli.00009.ala - No effect of L1 on learners' sensitivity to noun-adjective agreement patterns in an explicit judgment task
[119] https://doi.org/10.1075/arli.00003.cam - On the interplay between case and focus in Classical and dialectal Arabic systems
[122] https://doi.org/10.3390/languages9050185 - Arabic Compound Numerals: New Insights on Case, Agreement, and Quantification
[123] https://doi.org/10.47012/jjmll.17.1.6 - Move and Agree in Arabic Construct State: A Phase-based Analysis
[125] https://aclanthology.org/2024.lrec-main.240 - Camel Morph MSA: A Large-Scale Open-Source Morphological Analyzer for Modern Standard Arabic
[126] https://aclanthology.org/2025.abjadnlp-1.9 - A Derivational ChainBank for Modern Standard Arabic
[128] https://aclanthology.org/2026.scil-main.9 - A Logical Analysis of Autosegmental Approaches to Root-and-Pattern Morphology in Arabic
[129] https://aclanthology.org/2026.arabicnlp-main.7 - Beyond Gender, Number, and Rationality: Modeling Extended Arabic Morpho-Syntactic Agreement with Aggregation
[131] https://aclanthology.org/2026.findings-emnlp.2035 - YallaMorph: A Benchmark for Evaluating Arabic Morphological Generation in Large Language Models
[133] https://universaldependencies.org/u/feat/Definite.html - Universal Dependencies Feature Specification: Definite (Construct State Cons)
[134] https://github.com/unimorph/ara - UniMorph Modern Standard Arabic (arb) Inflectional Paradigms
[135] https://github.com/CAMeL-Lab/camel_morph - CAMeL Morph Open-Source Arabic Morphological Modeling Toolkit
[143] https://archive.org/details/grammarofarabic01casp - A Grammar of the Arabic Language, Vol. 1 (3rd ed.)
[146] https://doi.org/10.1017/cbo9781139165815 - Tense
[148] https://doi.org/10.1075/la.182 - Key Features and Parameters in Arabic Grammar
[151] https://doi.org/10.1075/sal.2.07sol - Splitting Neg: The morphosyntax of sentential negation in Cairene Egyptian Arabic revisited
[152] https://doi.org/10.1163/18776930-00701004 - The Arabic Imperfective
[155] https://doi.org/10.3366/word.2013.0043 - Passive formation in Palestinian and Standard Arabic: Lexical vs. syntactic operations
[156] https://doi.org/10.1163/18776930-01002003 - Verb innovation in Hebrew and Palestinian Arabic: The interaction of morpho-phonological and thematic-semantic criteria
[157] https://doi.org/10.1075/sfsl.63 - The Arabic Verb: Form and meaning in the vowel-lengthening patterns
[164] https://doi.org/10.1353/lan.2003.0116 - Greenberg's Asymmetry in Arabic: A Consequence of Stems in Paradigms
[166] https://doi.org/10.1515/tlr-2016-0006 - The apophonic chain and the form of weak and strong verbs in Palestinian Arabic
[167] https://doi.org/10.1075/sibil.30.06man - Agreement morphology in Arabic as a second language
[169] https://doi.org/10.1007/978-3-031-02139-8 - Introduction to Arabic Natural Language Processing
[170] https://doi.org/10.1162/jocn.2009.21273 - Arabic Morphology in the Neural Language System
[171] https://doi.org/10.12987/9780300159158 - Arabic Second Language Acquisition of Morphosyntax
[172] https://doi.org/10.1111/flan.12644 - Attention to verbal morphology in L2 Arabic reading: An eye-movement study
[173] https://doi.org/10.3389/fpsyg.2023.1127640 - Emergence of verb-pattern morphology in young Arabic speakers: morphological and semantic features
[174] https://doi.org/10.16995/glossa.9110 - Argument structure hierarchies and alternations in causative and double object constructions
[175] https://doi.org/10.32473/sal.52.1and2.129536 - Medio-passive in Moroccan Arabic: Diachronic change and synchronic structuring
[176] https://doi.org/10.17507/tpls.1410.26 - Misuses and Abuses of Standard Arabic Passive Voice in the News of the Jordanian Newspapers
[177] https://doi.org/10.36892/ijlts.v5i3.489 - Full Vowel/Schwa Alternations in the Perfective of Moroccan Arabic Hollow Verbs
[178] https://doi.org/10.31470/2309-1797-2024-36-2-6-37 - L2 Comprehension of the Arabic Perfective: Semantically- or Morphologically-driven?
[179] https://aclanthology.org/2024.arabicnlp-1.22 - Picking Up Where the Linguist Left Off: Mapping Morphology to Phonology through Learning the Residuals
[180] https://doi.org/10.1017/s0952675725100134 - Non-concatenative morphological domains constrain phonotactics: a case study of Egyptian Arabic
[181] https://doi.org/10.30564/fls.v7i10.11232 - Grammaticalization of the Particle Qad in Arabic
[182] https://doi.org/10.29038/eejpl.2025.12.1.tal - Arabic verb patterns and macrostructure in adolescent narratives: A comparative analysis across writing systems
[184] https://doi.org/10.31470/2309-1797-2025-38-1-41-76 - Developmental Trajectories of Verbal and Verbless Negation in Jordanian Arabic
[185] https://doi.org/10.48448/bf41-ak95 - Morphological Structure in the Arabic Mental Lexicon: Productivity and Priming Effects in Nominal and Verbal Patterns
[187] https://doi.org/10.11647/obp.0516.01 - Passivisation in Semitic: Case Studies from Hebrew, Aramaic and Arabic
[188] https://doi.org/10.11647/obp.0517.06 - Chapter 6. Morphosyntax: Verbal Mood (in A Multipolar Approach to Early Christian Arabic)
[189] https://doi.org/10.33806/ijaes1207 - An Analysis of Verbal Case Markers in Modern Standard Arabic
[190] https://doi.org/10.62229/roar_xxi/11 - The Formation of Quadriliteral Verbs in Kuwaiti Arabic Dialects
[191] https://github.com/UniversalDependencies/UD_Arabic-PADT - Universal Dependencies Arabic-PADT Treebank
[192] https://github.com/linuxscout/qutrub - Qutrub: Open-Source Arabic Verb Conjugator Engine (Python)
[193] https://corpus.quran.com/documentation/verbforms.jsp - Quranic Grammar: Verb Forms (I-XII) & Verbal System Documentation
[194] https://en.wiktionary.org/wiki/Appendix:Arabic_verbs - Appendix:Arabic verbs
[200] https://doi.org/10.1075/cilt.289.15sol - On agree and postcyclic merge in syntactic derivations: First conjunct agreement in standard Arabic
[202] https://doi.org/10.1162/002438901750372504 - Resumption, Movement, and Derivational Economy
[203] https://doi.org/10.1162/002438998553888 - Minimality, Reconstruction, and PF Movement
[205] https://doi.org/10.1075/sal.3.02sol - On the syntax of exceptive constructions in Egyptian Arabic
[206] https://doi.org/10.1163/057053910x12625688929183 - Pour une approche relationnelle de la conditionnelle en arabe litteraire moderne
[207] https://doi.org/10.5539/ells.v9n1p70 - The Syntactic Status of Arabic Clauses Introduced by inna: A Minimalist Study
[208] https://doi.org/10.16995/glossa.5731 - Feature deletion by head movement - A new solution to agreement asymmetries in Modern Standard Arabic
[209] https://doi.org/10.1075/cilt.72.13alb - Connectives as Cohesive Elements in a Modern Expository Arabic Text
[212] https://doi.org/10.1017/s0047404500006989 - The structure and use of politeness formulas
[215] https://doi.org/10.1515/pr-2015-0004 - The role of religion in shaping politeness in Moroccan Arabic: The case of the speech act of greeting
[216] https://doi.org/10.1075/sal.4.08oua - The syntax of motion light verbs in Jordanian and Moroccan Arabic
[220] https://doi.org/10.1111/j.1467-968x.2007.00189.x - Jespersen's cycle in Arabic and Berber
[222] https://doi.org/10.5617/jais.4588 - The Role of the "B"-prefix in Gulf Arabic Dialects as a Marker of Future, Intent and/or Irrealis
[223] https://doi.org/10.1075/sal.5.07hal - Participles in Syrian Arabic
[225] https://doi.org/10.1093/oso/9780198701378.003.0003 - The formation of the Egyptian Arabic dialect area
[226] https://doi.org/10.2307/j.ctv1fj85jd - Arabic as One Language: Integrating Dialect in the Arabic Language Curriculum
[228] https://doi.org/10.1515/pr-2022-0047 - Off-record indirectness in Jordanian Arabic
[229] https://doi.org/10.3389/flang.2024.1426275 - Resumptive pronouns and code-switched A-bar dependencies: investigating the effects of optimization strategies in Egyptian Arabic/English bilinguals
[230] https://doi.org/10.37376/sjuob.v37i2.7119 - Feature Distribution and Word Order Variation in Arabic Clauses: A Minimalist Account
[232] https://doi.org/10.33948/jrlt-ksu-4-1-3 - Cultural Courtesies: Decoding Politeness Formulas in the Aseer Dialect of Arabic
[233] https://doi.org/10.32996/jpda.2024.3.2.1 - Intonational Meanings of Discourse Markers in Spoken Colloquial Arabic
[234] https://aclanthology.org/2024.arabicnlp-1.16 - Out-of-Domain Dependency Parsing for Dialects of Arabic: A Case Study
[235] https://aclanthology.org/2024.arabicnlp-1.79 - NADI 2024: The Fifth Nuanced Arabic Dialect Identification Shared Task
[236] https://doi.org/10.11647/obp.0410 - A Grammar of Jordanian Arabic
[237] https://doi.org/10.1075/sal.14.05hal - A- and A'-dependencies in Standard Arabic
[238] https://doi.org/10.1075/sal.14.06sim - Doubling unconditionals in Arabic
[239] https://doi.org/10.1075/sal.14.07adn - Imperfect verbal prefixes as discourse markers
[240] https://doi.org/10.18860/ijazarabi.v9i1.36874 - Connected And Free Exceptive Constructions In Najdi Arabic
[241] https://doi.org/10.3390/languages10090205 - A Syntactic and Pragmatic Analysis of the Colloquial Expression inno 'That' in Jordanian Arabic: Evidence from Social Media Conversation
[243] https://doi.org/10.1017/cnj.2026.10042 - The nanosyntax of Moroccan Arabic negation
[244] https://doi.org/10.17507/jltr.1706.18 - Diglossic Influence on Standard Arabic Production: Word Order and Verb Agreement in Narratives by Saudi Najdi Preschool Children
[245] https://doi.org/10.33806/ijaes1192 - Relativization in Arabic, Chinese, and English: Syntactic Contrast and Pedagogical Insights within the Accessibility Hierarchy Framework
[246] https://doi.org/10.3390/languages11100203 - Gender and the Functional Distribution of Codeswitching in Maghreb Arabic-French-English Trilingual Interaction: An Exploratory Study
[247] https://doi.org/10.33508/bw.v14i1.8190 - Negation and tag question variation in Al-Mahweet Arabic: The sociolinguistics of Mashi in rural and urban contexts
[248] https://arxiv.org/abs/2610.28823 - A Parallel Multi-Dialect Arabic Dependency Treebank
[249] https://aclanthology.org/2026.abjadnlp-1.1 - ArabicDialectHub: A Cross-Dialectal Arabic Learning Resource and Platform
[250] https://universaldependencies.org/ar/index.html - Universal Dependencies for Arabic (v2 Morphosyntactic & Syntactic Guidelines)
[251] https://github.com/UniversalDependencies/UD_Arabic-NYUAD - UD_Arabic-NYUAD: NYU Abu Dhabi Arabic Universal Dependencies Treebank
[252] https://github.com/UniversalDependencies/UD_Maghrebi_Arabic_French-Arabizi - UD_Maghrebi_Arabic_French-Arabizi: Algerian Arabic-French Code-Switching UD Treebank
[253] https://www.livingarabic.com - Living Arabic Project (Lughatuna): Multi-Dialectal & Classical Arabic Dictionary
[259] https://doi.org/10.1163/9789004206427_010 - Automatic Extraction of Prepositions in a Corpus of Modern Standard Arabic Written Texts
[260] https://doi.org/10.1163/9789004348424 - Parallels in Semitic Linguistics: The Development of Arabic la- and Related Semitic Particles
[261] https://doi.org/10.4324/9780203965399 - Arabic Rhetoric: A Pragmatic Analysis
[262] https://doi.org/10.2307/1595297 - On the Genesis of the haqiqa-majaz Dichotomy
[263] https://doi.org/10.2307/604474 - Controversy in a Tradition of Commentary: The Academic Legacy of Al-Sakkaki's Miftah Al-Ulum
[264] https://doi.org/10.1017/9781108780483 - Arabic Poetics: Aesthetic Experience in Classical Arabic Literature
[265] https://doi.org/10.1017/s0041977x00003621 - Grammatical Shift for Rhetorical Purposes: Iltifat and Related Features in the Qur'an
[266] https://doi.org/10.1163/9789004275997 - The Book of Proverbs and Arabic Proverbial Works
[267] https://doi.org/10.5913/2016581 - Sibawayhi's Principles: Arabic Grammar and Law in Early Islamic Thought
[268] https://doi.org/10.1075/sihols.45 - The Foundations of Grammar: An Introduction to Medieval Arabic Grammatical Theory
[269] https://doi.org/10.1163/ej.9789004168138.i-338 - The Legacy of the Kitab: Sibawayhi's Analytical Methods within the Context of the Arabic Grammatical Theory
[270] https://doi.org/10.4324/9780203444153 - Landmarks in Linguistic Thought Volume III: The Arabic Linguistic Tradition
[271] https://doi.org/10.1075/sibil.15 - Language Processing and Second Language Development: Processability Theory
[272] https://doi.org/10.1075/aral.18.2.04man - The acquisition of subject-verb agreement in Arabic as a second language
[273] https://doi.org/10.2307/j.ctvcb5c6q - Arabic Second Language Learning and Effects of Input, Transfer, and Typology
[274] https://doi.org/10.4324/9781315740614 - The Integrated Approach to Arabic Instruction
[275] https://doi.org/10.1111/flan.12217 - Native English Speakers' Perception of Arabic Emphatic Consonants and the Influence of Vowel Context
[276] https://doi.org/10.3390/languages9030077 - Learners' Perceptions of Arabic Consonant Contrasts: Gender and Learning-Context Effects
[277] https://doi.org/10.1017/s0142716424000195 - Does perceptual high variability phonetic training improve L2 speech production? A meta-analysis of perception-production connection
[279] https://doi.org/10.1371/journal.pone.0254745 - Parafoveal processing of orthographic, morphological, and semantic information during reading Arabic: A boundary paradigm investigation
[280] https://doi.org/10.4324/9780203883280 - A Frequency Dictionary of Arabic: Core Vocabulary for Learners
[281] https://doi.org/10.1016/j.jksuci.2014.06.009 - arTenTen: Arabic Corpus and Word Sketches
[282] https://doi.org/10.3758/s13428-024-02560-8 - SUBTLEX-AR: Arabic word distributional characteristics based on movie subtitles
[284] https://doi.org/10.3758/s13423-024-02563-8 - Are the early stages of orthographic processing universal? Insights from masked priming with Semitic words
[285] https://doi.org/10.1016/j.jml.2024.104533 - The differential effects of consonant and vowel diacritics in Arabic
[286] https://doi.org/10.1017/s0140525x11001841 - Towards a universal model of reading
[288] https://doi.org/10.1162/nol.a.24 - Semantic Typicality of Affixes Facilitates Word Processing: MEG Evidence From Arabic
[289] https://doi.org/10.1145/3534678.3539081 - A Stochastic Shortest Path Algorithm for Optimizing Spaced Repetition Scheduling
[290] https://github.com/open-spaced-repetition/srs-benchmark - SRS Benchmark (FSRS-6 / FSRS-7 Evaluation Suite)
[291] https://aclanthology.org/2020.lrec-1.868 - CAMeL Tools: An Open Source Python Toolkit for Arabic Natural Language Processing
[292] https://arxiv.org/abs/2205.03608 - UniMorph 4.0: Universal Morphology
[294] https://github.com/linuxscout/mishkal - Mishkal (`v1.10`): Open-Source Arabic Text Vocalization Software
[295] https://github.com/Barqawiz/Shakkala - Shakkala: Deep Learning Arabic Text Vocalization
[296] https://tatoeba.org/en/sentences/show_all_in/ara/none - Tatoeba Open Multilingual Arabic Sentence Corpus
[297] https://doi.org/10.1016/j.dib.2017.01.011 - Tashkeela: Novel corpus of Arabic vocalized texts, data for auto-diacritization systems
[298] https://aclanthology.org/2024.acl-long.792 - Arabic Diacritics in the Wild: Exploiting Opportunities for Improved Diacritization
[299] https://aclanthology.org/2024.arabicnlp-1.21 - CATT: Character-based Arabic Tashkeel Transformer
[300] https://aclanthology.org/2025.findings-acl.842 - A Large and Balanced Corpus for Fine-grained Arabic Readability Assessment (BAREC)
[301] https://aclanthology.org/2026.arabicnlp-main.11 - MAQAM: A Richly Annotated Corpus for Quranic Arabic Morphological Analysis and Disambiguation
[302] https://github.com/OHF-Voice/piper1-gpl - Piper TTS (`piper1-gpl`, `v1.9.2`): Fast Local Neural TTS Engine
[303] https://huggingface.co/rhasspy/piper-voices - Piper Voices Repository (`ar_JO` `kareem` Low/Medium ONNX Models)
[304] https://huggingface.co/facebook/mms-tts-ara - Massively Multilingual Speech (MMS): Arabic Text-to-Speech (`facebook/mms-tts-ara`)
[306] https://github.com/SYSTRAN/faster-whisper - faster-whisper (`v1.2.1`): CTranslate2 Whisper Inference Engine
[307] https://github.com/m-bain/whisperX - WhisperX (`v3.8.6`): Time-Accurate ASR with Forced Phoneme Alignment
[308] https://huggingface.co/jonatasgrosman/wav2vec2-large-xlsr-53-arabic - Fine-Tuned XLSR-53 Large Wav2Vec2 Model for Arabic ASR
[309] https://aclanthology.org/2024.emnlp-main.1211 - Casablanca: Data and Models for Multidialectal Arabic Speech Recognition
[310] https://aclanthology.org/2025.acl-long.1427 - Dialectal Coverage And Generalization in Arabic Speech Recognition
[311] https://aclanthology.org/2026.arabicnlp-main.12 - Using LALMs for Pronunciation Error Detection in Arabic
[313] https://doi.org/10.1093/applin/amy044 - Mahmoud Al-Batal (ed.): Arabic as One Language: Integrating Dialect in the Arabic Language Curriculum
[314] https://doi.org/10.1111/flan.12058 - Learners' attitudes toward regional dialects and destination preferences in study abroad
[316] https://doi.org/10.33063/diva-484185 - A parallel text-based approach for teaching Standard and Vernacular Arabic
[317] https://doi.org/10.46538/hlj.16.3.2 - "I'm a Heritage Speaker of the Damascene Dialect of Arabic": Negotiating the Identity Label of Arabic Heritage Language Learner
[318] https://doi.org/10.3390/languages7040312 - Is There an Effect of Diglossia on Executive Functions? An Investigation among Adult Diglossic Speakers of Arabic
[319] https://doi.org/10.5070/l2.49058 - Teacher Talk in Multidialectal Classrooms
[320] https://doi.org/10.5070/l2.53189 - Multidialectal Practices in L2 Arabic Pragmatics Research: Methodological Implications
[321] https://doi.org/10.1044/2025_jslhr-24-00837 - What Predicts Listening Comprehension in Standard Arabic? The Interdependence of Linguistic and Metalinguistic Skills in Spoken and Standard Arabic
[323] https://doi.org/10.4236/ce.2013.44036 - Reading in Arabic: New Evidence for the Role of Vowel Signs
[324] https://doi.org/10.1371/journal.pone.0259987 - Does diacritics-based lexical disambiguation modulate word frequency, length, and predictability effects? An eye-movements investigation of processing Arabic diacritics
[327] https://doi.org/10.1111/modl.12642 - Arabic Diacritics and Their Role in Facilitating Reading Speed, Accuracy, and Comprehension by English L2 Learners of Arabic
[328] https://doi.org/10.1163/15700585-12341640 - Variation in the Use of Diacritics in Modern Typeset Standard Arabic: A Theoretical and Descriptive Framework
[329] https://doi.org/10.3390/computation13050108 - AraEyebility: Eye-Tracking Data for Arabic Text Readability
[330] https://doi.org/10.1596/35917 - Advancing Arabic Language Teaching and Learning: A Path to Reducing Learning Poverty in the Middle East and North Africa
[333] https://lup.lub.lu.se/search/publication/8524489 - Case Endings in Spoken Standard Arabic: Statistics, norms, and diversity in unscripted formal speech
[334] https://doi.org/10.1075/wll.00086.hal - Morphological optionality in Arabic informal reading aloud
[335] https://doi.org/10.3390/languages10020025 - The Predictive Processing of Number Information in L1 and L2 Arabic Speakers
[337] https://doi.org/10.1016/j.cognition.2010.11.013 - Words with and without internal structure: What determines the nature of orthographic and morphological processing?
[338] https://doi.org/10.1080/01690965.2010.521022 - Productivity and priming: Morphemic decomposition in Arabic
[339] https://doi.org/10.1111/j.1540-4781.2010.01094.x - Word Recognition in Arabic as a Foreign Language
[340] https://doi.org/10.1075/ml.12.1.02fre - L2 processing of Arabic derivational morphology
[341] https://doi.org/10.4018/978-1-60960-741-8.ch022 - Morphological Analysis of Ill-Formed Arabic Verbs for Second Language Learners
[344] https://doi.org/10.1353/book62533 - Teaching and Learning Arabic as a Foreign Language: A Guide for Teachers
[345] https://doi.org/10.4324/9781003034209-2 - A Historical Overview of Arabic Grammar Instruction
[346] https://doi.org/10.4324/9781003034209-7 - Teachers' Pedagogical Perception and Arabic Grammar Teaching
[347] https://doi.org/10.4324/9781003034209-9 - Arabic Grammar Materials
[348] https://arxiv.org/abs/2504.21635 - Sadeed: Advancing Arabic Diacritization Through Small Language Model
[349] https://aclanthology.org/2025.arabicnlp-sharedtasks.99 - NADI 2025: The First Multidialectal Arabic Speech Processing Shared Task
[350] https://doi.org/10.21437/interspeech.2025-2260 - Overcoming Data Scarcity in Multi-Dialectal Arabic ASR via Whisper Fine-Tuning
[351] https://aclanthology.org/2026.arabicnlp-main.26 - What WER Hides: A Closer Look at Algerian Code-Switched ASR
[352] https://arxiv.org/abs/2609.35564 - Almieyar: A Culturally Grounded Benchmark for Multi-Dialect Arabic Speech Recognition
[353] https://arxiv.org/abs/2611.35185 - What Is in a WER? Reproducible Evaluation of Whisper for Sudanese Arabic
[354] https://aclanthology.org/2026.arabicnlp-main.8 - SHAMS: An Audio-Grounded Pronunciation Benchmark for Levantine Arabic
[355] https://arxiv.org/abs/2506.07722 - Towards a Unified Benchmark for Arabic Pronunciation Assessment: Quranic Recitation as Case Study
[356] https://arxiv.org/abs/2606.24086 - A Fusion-Aware Two-Stage Framework for Mispronunciation Detection and Diagnosis in Low-Resource Modern Standard Arabic
[357] https://doi.org/10.1075/sal.10.01her - Articulatory and acoustic correlates of pharyngealization and pharyngealization spread in Cairene Arabic
[358] https://doi.org/10.1017/s0142716414000411 - Native English speakers learning Arabic: The influence of novel orthographic information on second language phonological acquisition
