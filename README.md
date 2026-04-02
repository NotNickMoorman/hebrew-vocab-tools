# Hebrew Vocab Tools

A collection of Python-based scripts for analyzing the Hebrew biblical text and generating language acquisition aids. Tools are designed around data from the **BHS** (Biblia Hebraica Stuttgartensia) and **BDB** (Brown-Driver-Briggs Hebrew and English Lexicon) and are intended to integrate with spaced-repetition platforms such as **Anki**.

---

## Modules

### 1. `Kinesthetic-Visual-Dictionary/`

Automatically compiles multi-sensory learning aids for Hebrew lemmas. Each entry pairs a lemma with an ASL sign (kinesthetic) and a representative icon (visual), formatted for export into Anki or similar tools.

**Entry fields:**

- Lemma
- Triliteral Root
- Sign (American Sign Language)
- Visual (icon from a free icon library)
- English Gloss

**Supported workflows:**

- Full Corpus Master Dictionary (all lemmas from BHS/BDB)
- Small Selection Dictionary (a defined subset of lemmas)
- Personal Word-Input Dictionary (user-provided list)

---

### 2. `Verb-Categorization/`

Classifies all Hebrew verbs from the BHS or BDB by their root type (strong vs. weak), sources conjugation paradigms for each category, and flags forms that behave unexpectedly.

**Goals:**

- Classify triliteral roots as strong, single-defect weak, or multi-defect weak
- Generate conjugation charts per binyan and verb class
- Detect and flag irregular forms
- Produce Anki-ready memorization decks sortable by verb category

See [`Verb-Categorization/README.md`](Verb-Categorization/README.md) for the full project plan.

---

## Data Sources

| Source | Description                                                                               |
| ------ | ----------------------------------------------------------------------------------------- |
| BHS    | Biblia Hebraica Stuttgartensia — the standard critical edition of the Hebrew Bible        |
| BDB    | Brown-Driver-Briggs Hebrew and English Lexicon — primary reference for lemmas and glosses |
| CATSS  | Computer Assisted Tools for Septuagint Studies — morphologically tagged Hebrew/Greek text |

---

## Stack

- **Language:** Python 3
- **Target output:** Anki-compatible CSV / JSON
- **Text encoding:** Unicode (UTF-8) with full support for Hebrew script and vowel pointing

---

## Repository Structure

```
Hebrew Vocab Tools/
├── README.md
├── Kinesthetic-Visual-Dictionary/
│   └── README.md
└── Verb-Categorization/
    └── README.md
```
