# gUFO-Unicode Collation Algorithm

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/uax10#`. Turtle prefix `uax10`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

## Edition

Unicode Technical Standard #10, Unicode Collation Algorithm, Version 18.0.0, Revision 55, 2026-08-31. Editors Ken Whistler and Markus Scherer. Pinned in `references/tr10-55.html` (this version: `https://www.unicode.org/reports/tr10/tr10-55.html`).

The previous revision is Version 17.0.0, 2025-08-13 (`tr10-53`). It is a citation in `ontology/references.ttl`. This ontology models 18.0.0 only. No corrigendum is incorporated. The Shift-Trimmed variable-weighting option is not a current option.

Definitions in the Turtle are original wording. `uax10:specQuote` is declared and unused. The pinned HTML is the edition the gate re-extracts. It is not copied into the Turtle.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/tr10-55.html          pinned UTS #10, Version 18.0.0
ontology/foundational.ttl        Phase 1 spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl   Phase 1 examples. Empty
ontology/collation.ttl           Phase 2 collation model
ontology/collation-abox.ttl      Phase 2 examples, including one negative shape in the catalog
ontology/references.ttl          citation record. Not loaded by the reasoner
ontology/clauses.ttl             leaf manifest
ontology/coverage.ttl            one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv          requirement rows from that extraction
cq/                              competency-question catalogs the gate executes
docs/clause-map.md               clause to phase map, written before any class
```

The spine imports gUFO and markup only. Incorporated documents are citations. See `docs/clause-map.md`.

## Event-B

Collation is a procedure: an input is normalized, a collation element array is built, a sort key is formed, and two keys are compared. Those steps, and the later steps that merge keys, tailor a table, preprocess, fold, search, and tie-break, are Camille text under `eventb/`. `eventb/behavior-coverage.ttl` is the sentence registry. The ontology does not import it. A phase that the collation module does not name as a class is machine state in the development that needs it. Rodin saves are not committed. The `eventb` workflow discharges the proofs.
