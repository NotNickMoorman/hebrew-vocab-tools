# Verb-Categorization

A Python module for classifying Hebrew verb roots, generating conjugation paradigms, detecting irregular forms, and producing Anki-ready memorization tools — organized by verb category.

---

## Background

Hebrew verbs are built on **triliteral roots** (three consonants). The behavior of a verb in any given form is determined by three interacting modifiers:

| Modifier            | What It Controls                                                                                                                                  |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Binyan (Stem)**   | Semantic type (simple, intensive, causative, reflexive) and voice (active, passive)                                                               |
| **Aspect**          | Finite (Qatal, Yiqtol, Imperative, Cohortative, Jussive, VavQatal, VavYiqtol), Non-finite (Infinitive Construct, Infinitive Absolute, Participle) |
| **Agreement (PGN)** | Person (1st/2nd/3rd), Gender (M/F/Unspecified), Number (Singular/Plural)                                                                          |

### The 7 Binyanim

| Binyan                | Type                  | Voice               |
| --------------------- | --------------------- | ------------------- |
| Paal (פָּעַל)         | Simple                | Active              |
| Niphal (נִפְעַל)      | Simple                | Passive / Reflexive |
| Piel (פִּעֵל)         | Intensive / Factitive | Active              |
| Pual (פֻּעַל)         | Intensive / Factitive | Passive             |
| Hiphil (הִפְעִיל)     | Causative             | Active              |
| Hophal (הֻפְעַל)      | Causative             | Passive             |
| Hithpael (הִתְפַּעֵל) | Reflexive / Iterative | Active              |

Mnemonic: **PaNi-PiPu-HiHu-Hith**

---

## Verb Classification Taxonomy

### Strong Verb

All three radicals behave normally across all paradigms. Learn once, generalize everywhere.

### Single-Defect Weak Verbs

One radical causes predictable, rule-governed changes. Learnable by paradigm.

| Class           | Defect                         | Key Behavior                                       |
| --------------- | ------------------------------ | -------------------------------------------------- |
| I-Aleph         | First radical א                | Vowel irregularities; weakly articulated           |
| I-Nun           | First radical נ                | Nun drops before affixes in many forms             |
| I-Yod           | First radical י                | Contraction / glide loss                           |
| I-Guttural      | First radical א ה ח ע          | Reduced shewa → vowel change; no dagesh forte      |
| II-Vav (Hollow) | Middle radical ו               | Long vowel replaces middle radical                 |
| II-Yod (Hollow) | Middle radical י               | Long vowel contraction in middle position          |
| II-Guttural     | Middle radical א ה ח ע         | A-class vowel preference; compensatory lengthening |
| III-Aleph       | Final radical א                | Final vowel shift; unstable ending                 |
| III-He          | Final radical ה                | He drops or weakens; final vowel shifts            |
| III-Guttural    | Final radical ח ע              | Final vowel change; no dagesh                      |
| Geminate        | 2nd and 3rd radicals identical | Doubling reduction; simplified clusters            |

### Multi-Defect Weak Verbs

Two or more defects interact. Paradigm-based learning ceases to be efficient — memorize case by case.

---

## Project Plan

### Phase 1 — Root Classifier

**Goal:** Accept a triliteral root and return its classification and defect profile.

- [ ] Implement `classify_root(root)` — returns `(classification, [defect_types])`
- [ ] Handle edge cases: biconsonantal roots, roots with ר or other quasi-gutturals
- [ ] Build test suite with a representative sample of BHS roots
- [ ] Load and parse a root list from BHS/CATSS source data

**Output:** A structured data object per root — e.g.:

```python
{
  "root": "כתב",
  "classification": "Strong",
  "defects": [],
  "positions": {"I": "I-strong", "II": "II-strong", "III": "III-strong"}
}
```

---

### Phase 2 — Conjugation Chart Generator

**Goal:** For any given root + classification, generate a full conjugation table across all binyanim and aspects.

- [ ] Implement conjugation rules for the Strong verb paradigm (baseline)
- [ ] Layer in single-defect transformations per class
- [ ] Flag forms that deviate from the expected paradigm as irregular
- [ ] Output: structured table (JSON / CSV) keyed by Binyan × Aspect × PGN

---

### Phase 3 — Irregularity Detection

**Goal:** Compare a verb's actual attested forms (from BHS data) against the predicted paradigm and surface discrepancies.

- [ ] Import attested form data from CATSS morphological database
- [ ] Diff attested vs. predicted for each root
- [ ] Tag discrepancies with a confidence score and note
- [ ] Build a report of roots with unexpected behavior

---

### Phase 4 — Anki Export

**Goal:** Generate Anki-compatible decks sortable by verb class.

- [ ] Design card template fields: Root, Classification, Binyan, Aspect, PGN, Form, Gloss, Notes
- [ ] Export to `.csv` (importable into Anki) and optionally `.apkg`
- [ ] Support deck filtering by: verb class, binyan, aspect, defect type
- [ ] Allow user to pass a custom root list for targeted deck generation

---

### Phase 5 — CLI / Workflow Interface

**Goal:** Make all tools accessible via a simple command-line interface.

- [ ] `classify <root>` — print classification and defect profile
- [ ] `conjugate <root>` — print conjugation table
- [ ] `export <filter>` — export Anki deck for a given category
- [ ] `report <root>` — show attested forms and any irregular flags

---

## Reference

- Hebrew Verb Information (working notes): https://docs.google.com/document/d/e/2PACX-1vQlXNaq_53FBMnhbAFj5iqI7IAeQFQ1EdotJFFjXpgAECu8UZBk9Miu7TH4kwZNOReZ1VSEHN-KWN7u/pub
- BHS morphological data via CATSS
- Brown-Driver-Briggs (BDB) lexicon
