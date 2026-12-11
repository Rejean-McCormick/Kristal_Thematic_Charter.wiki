# Governance and validation

## Current status

The supplied workspace contains an AI-assisted editorial proposal, not an admitted or independently qualified semantic standard. Structural checks do not establish completeness, institutional endorsement or semantic validity. No publication or activation is asserted by this documentation.

## Governance rules

- Preserve state references, semantic ownership, source provenance and logical contracts.
- Keep proposals and derived indexes separate from canonical artifacts.
- Require explicit owner admission; never promote generated content automatically.
- Preserve IDs across wording changes and document merges, splits and retirements.
- Review external mappings separately; do not assert exact equivalence without evidence.
- Require the applicable independent qualification and owner authorization before public synchronization, publication or activation.

## Local checks

From the existing workspace:

```powershell
py -3 tests/validate_charte.py
py -3 tools/kristal.py check .
```

Only after an explicit owner decision, follow the existing `docs/06_VALIDATION.md` admission procedure. It copies the reviewed candidate into `canon/domain/`, validates it, registers its logical artifact, checks the workspace and builds v9. Do not overwrite an existing admitted artifact. A build is not publication or activation. The source payload retains its candidate status even if admitted as a pilot; that admission is not proof of universal validity.

## Semantic pilot

Choose diverse biblical, theological, fictional and secular passages. Review theme fit, boundaries, missed concepts and disagreements. Preserve source locators and charter version. Revise the charter only when evidence warrants a change; do not create new concepts merely to make a classification exhaustive.
