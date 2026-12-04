## Description

The repository documentation no longer matched the product. The root `readme.md` was empty at `HEAD`, the architecture document still used a Spanish filename with a preamble written for readers coming from JavaScript, and the senior technical proposal sat under `docs/` next to the design documents it critiques. This PR turns the repository front page into a product-facing README, moves the architecture document to an English filename, and relocates the historical proposal so the active design set stays separate from the analysis that preceded it.

The new README is written for the two audiences of the pipeline: the PYME that receives a supplier price list and the system that consumes the result. It states the validation promise, the three inputs (supplier Excel, PYME catalog, provider YAML), the four generated outputs, the `aprobado` / `sugerido` / `rechazado` decision model with its explicit no-auto-correction policy, the seven active rule IDs, the flat 15-column systems contract, the known limits and the quality evidence the project claims. It contains no installation section.

The rest of the change is structural. `docs/arquitectura.md` becomes `docs/architecture.md` with the JavaScript-comparison preamble removed and the body otherwise carried over. `docs/principal-propose.md` moves to `openspec/principal-propose.md` byte for byte. `docs/summary.md` drops the first-person opinion framing and keeps the problem analysis.

## Changes Made

**Documentation**

- `readme.md` — added a 121-line professional README (the file was 0 bytes at `HEAD`): thumbnail, product promise, problem table, inputs, four outputs, decision states, active rules, systems contract, known limits, quality section, docs map and author.
- `imgs/Miniatura_DataGuard.png` — added the README thumbnail, a 2384x1260 RGBA PNG of 1,884,081 bytes, referenced from the first line of `readme.md`.

**Documentation reorganization**

- `docs/architecture.md` — added the architecture document under an English filename, 94 lines versus the previous 100; the body is carried over and only the "Lectura previa para quien viene de JavaScript" section is removed.
- `docs/arquitectura.md` — deleted after the rename above.
- `openspec/principal-propose.md` — added the senior technical proposal at its new location, byte-identical to the deleted file (same SHA-256, 171 lines).
- `docs/principal-propose.md` — deleted; the content was moved, not rewritten.

**Content cleanup**

- `docs/summary.md` — 3 insertions and 11 deletions: the "Opinion Personal" heading becomes "El problema a solucionar", the first-person framing is removed, and the closing "Mi veredicto" section and its reuse-potential paragraph are dropped.

## Impact

- Documentation and assets only. `src/`, `tests/`, `config/` and `pyproject.toml` are untouched, so no rule, verdict, CLI output or JSON/CSV contract changes. Existing pipeline behavior is unaffected.
- Readers arriving at the repository now find a product-level README that describes the inputs, outputs and decision policy without requiring the design documents first.
- `docs/architecture.md` keeps the module map and dependency direction of the deleted `docs/arquitectura.md`; the only removed content is the JavaScript-oriented preamble.
- `docs/principal-propose.md` remains available at `openspec/principal-propose.md` with identical content, so no analysis is lost.
- Caveat: the docs map in `readme.md` still points to `docs/arquitectura.md`, which this PR deletes. That reference resolves only after it is updated to `docs/architecture.md`.

## Notes

- Verification: open `readme.md` in a Markdown preview and confirm `imgs/Miniatura_DataGuard.png` resolves; confirm `docs/architecture.md` and `openspec/principal-propose.md` are present and `docs/arquitectura.md` and `docs/principal-propose.md` are gone.
- Follow-up: update the `readme.md` docs map to `docs/architecture.md` and add `openspec/principal-propose.md` if the proposal should be listed there.
- The README omits installation and setup instructions by design; installation details are not part of the repository documentation.
- `tests/fixtures/sucio_validos.xlsx`, `tests/fixtures/sucio_devolucion.xlsx`, `tests/fixtures/sucio_resultado.json` and `tests/fixtures/sucio_resultado.csv` are generated CLI verification outputs left untracked and are not part of this PR.
- No code, tests or configuration were modified, so no test run is required to review this PR.
