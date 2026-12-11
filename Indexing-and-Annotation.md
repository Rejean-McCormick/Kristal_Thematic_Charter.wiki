# Indexing and annotation

Index meaningful passages rather than isolated words. Use a stable edition or source representation and a locator appropriate to the medium: paragraph, verse, page, issue, scene or timestamp. Multiple assignments are allowed; no assignment is required when the evidence does not fit.

## Minimum annotation fields

| Field | Meaning |
|---|---|
| `corpus_id` | Corpus identity |
| `source_ref` | Documentary reference identifying the work/edition or representation |
| `passage_locator` | Reproducible location within that source |
| `theme_id` | Local concept identifier |
| `charter_version` | Version used in classification |
| `justification` | Why this passage concerns the theme |
| `review_status` | Review state of the association |
| `context_scope` | Required when multiple continuities, universes, historical frames or perspectives must be distinguished |

Consumers also retain the charter `state_ref` (`urn:kristal:state:charte-universelle`) to scope `theme_id`. Provenance must be preserved. These are logical fields, not a deployed database schema.

## Complementary axes (deferred)

| Axis | Question |
|---|---|
| Thematic | What is discussed? |
| Axiology | What is valued? |
| Psychology | What is experienced? |
| Normativity | What should be done? |
| Stance | How does a voice evaluate the subject? |

Voice attribution is also deferred as a dedicated field, but distinctions between speaker, narrator and quoted claims are already required for responsible interpretation. Mention is not endorsement.

## Example (illustrative, not a validated record)

In Matthew 6:24, a reading of the passage may support T10.02 (Wealth) and T13.01 (God) through its contrast between service to God and wealth. The source edition and justification must be provided before indexing an actual record. A title or topic alone cannot prove a passage-level association.

For the first pilot, record references and locators instead of copying entire documents. Respect access and copyright conditions. Uncertain or out-of-grid cases should be retained for review, not forced into a theme.
