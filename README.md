---
language:
  - en
  - hi
  - mr
size_categories:
  - 1K<n<10K
task_categories:
  - translation
configs:
  - config_name: sentences
    data_files:
      - split: evaluation
        path: data/sentences.parquet
  - config_name: documents
    data_files:
      - split: evaluation
        path: data/documents.parquet
  - config_name: glossary
    data_files:
      - split: evaluation
        path: data/glossary.parquet
---

# longform-en-hi-mr

Hugging Face: https://huggingface.co/datasets/andibot/longform-en-hi-mr

Sentence-aligned English→Hindi and English→Marathi translation pairs over five
long-form documents, with paragraph, position and document metadata.

## Structure

| Config | Rows | Unit |
|---|---:|---|
| sentences | 1,770 | one source unit with both target columns |
| documents | 5 | one document per row |
| glossary | 368 | one concept per row, with Hindi and Marathi forms |

One row per source unit. Two target columns: `hi_text` and `mr_text`. Every row
carries `doc_id` and `sent_idx`, so sorting by `sent_idx` within a `doc_id`
reconstructs the full document.

## Columns

**sentences**: `doc_id`, `sent_idx`, `para_idx`, `rel_pos`, `src_text`,
`hi_text`, `mr_text`, `src_word_count`, `is_dialogue`.

**documents**: `doc_id`, `title`, `collection`, `gutenberg_id`, `split`,
`n_sentences`, `n_paragraphs`, `n_words`, `src_sha256`.

**glossary**: `entry_id`, `source_term`, `category`, `hi_recommended`,
`mr_recommended`, `doc_ids`, `review_status`.

## Split

One split, `evaluation`, containing all five documents. Nothing is trained on
this data, so there is no train/validation/test division.

## Scope

Five long-form literary documents, 45,731 English words total. The two target
columns are independent translation lanes and are reported separately.

## Orthographic note

Devanagari nukta is written decomposed (base letter + U+093C) throughout the
targets and glossary, never precomposed. Nukta letters are composition-excluded,
so NFC does not repair a precomposed/decomposed mix. Preserve this convention
when editing: exact-string glossary adherence depends on it.

Licence: English sources are public domain (Project Gutenberg). Target licence
pending confirmation.
