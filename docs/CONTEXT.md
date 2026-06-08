# Context

## Domain Terms
- Vision: the Hackaton2026 project name. Specific domain terms TBD.

## Architecture Vocabulary
- Module: interface plus implementation.
- Interface: everything callers must know.
- Depth: leverage behind a small interface.
- Seam: where behavior can vary without editing callers.
- Adapter: concrete implementation at a seam.
- Locality: change, test, and debug in one place.

## Principles
- Prefer deep modules over pass-through wrappers.
- The interface is the test surface.
- Use narrow caller-owned interfaces across layers.
- Do not add compatibility paths without an active caller and documented reason.
