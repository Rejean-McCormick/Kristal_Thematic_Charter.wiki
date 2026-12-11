# Kristal integration

The semantic reference is distinct from the documentary corpus and the derived annotations.

```mermaid
flowchart TD
 K[Kristal - Thematic Charter] --> I[Thematic indexer]
 M[Mediateque - source references] --> I
 I --> C[Catholica index]
 I --> F[Fictional corpus index]
 I --> E[Encyklopedia index]
```

| Component | Responsibility |
|---|---|
| Kristal | Concept identities, definitions and versioned semantic authority after admission |
| Médiathèque | Source references, artifacts and documentary versions |
| Index database | Passage-to-theme associations, review and statistics |

## Existing native workspace contract (proposed)

| Property | Value |
|---|---|
| Workspace | `kristal.local-workspace/3.2.0` |
| State model | `kristal.state/9.0` |
| Profile | `open` |
| Slug | `charte-universelle` |
| State ref | `urn:kristal:state:charte-universelle` |
| Proposed native model | `thematic_concept_catalog` |
| Proposed artifact | `urn:kristal:charte-universelle:referentiel-thematique` |
| Logical contract | `charte-universelle.referentiel-thematique` |
| Contract version | `0.1.0` |
| Payload | `koa-charter-draft/0.1` |
| Commitment profile | `kristal.logical/jcs-sha256-v1` (via `compute-json-jcs`) |

The repository's English name is a presentation choice; no migration of the internal state ref or contract is assumed. Local D/T identifiers are not globally unique or admitted KQ/KP identities. v11 is opt-in and not enabled in the delivered proposal. SKOS mapping is a future, separately reviewed representation.

## Workspace paths

Relative to `charte-universelle/`:

- `derived/proposals/charte-universelle-v0.1.json`: French candidate payload.
- `canon/state.index.json`: initially empty of artifacts in the delivered package.
- `docs/02_NATIVE_MODEL.md`: proposed logical model.
- `docs/06_VALIDATION.md`: validation and owner admission procedure.
- `sources/source-catalog.json`: provenance and conceptual references.
- `tests/validate_charte.py`: structural domain tests.

Generated views, runtime indexes and annotations remain derived. The wiki is documentation, not an additional authority.
