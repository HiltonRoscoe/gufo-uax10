# Clause map

Unicode Technical Standard #10, Unicode Collation Algorithm, Version 18.0.0, Revision 55, 2026-08-31. Editors Ken Whistler and Markus Scherer. Pinned in `references/tr10-55.html`.

Version 17.0.0, 2025-08-13, is a citation. This ontology models 18.0.0. No corrigendum is incorporated.

The spine imports gUFO and markup only. A collation element is an ordered list of weights. It is not a character-model collation unit, and UTS #10 does not cite the Character Model, so there is no `markup:alignsWith` triple.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| Unicode Standard, Version 18.0.0 | Citation | `ontology/references.ttl` |
| UAX #15, UAX #29, UAX #44 | Citation | `ontology/references.ttl`. No normalization-form class and no character-property class |
| UTS #35, LDML Part 5, CLDR | Citation | `ontology/references.ttl`. The CLDR root table is a tailoring. Its rows are not copied |
| ISO/IEC 14651:2025 | Citation | `ontology/references.ttl`. The Common Template Table is not a class in this namespace |
| CAN/CSA Z243.4.1, UTS #18, UTN #5 | Citation | `ontology/references.ttl` |
| UTS #10 Version 17.0.0, 2025-08-13 | Citation, different edition | `ontology/references.ttl` |

The publication individual is a `markup:NormativePublication`. It is not a `markup:Recommendation` and not a `markup:InternationalStandard`. No second publication kind is declared.

A class names the gUFO particular, then the stereotype. The algorithm is an abstract individual. A conformant implementation is a Kind of `gufo:FunctionalComplex`. The four steps are events. A conformance requirement is a constraint. Weights are abstract individuals, not qualities. Example integers in the A-box are not default-table rows.

| Phase | Module | What it holds |
|---|---|---|
| P1 | `ontology/foundational.ttl` | Spine. No domain class |
| P2 | `ontology/collation.ttl` | Weights, tables, the four steps, and the conformance clauses |

Leaf ids are the extractor ids of the pinned HTML. The HTML has no heading `id` attributes, so the id is the slug of the heading text. Heading 3.8.1 is the same level as 3.8, so its extractor parent is section 3. Heading 7.5 is nested under 7.4, so its extractor parent is 7.4. A parent opening is also a leaf when it states a normative definition: 1.9, 2, 3.3, 4, 6, 6.1, 7, 7.4, 8, 11, and 11.2.

| Clause id | Title | Phase | Status | Class |
|---|---|---|---|---|
| `unicode-technical-standard-10` | Unicode® Technical Standard #10 | P2 | recorded |  |
| `summary` | Summary | P2 | recorded |  |
| `status` | Status | P2 | recorded |  |
| `contents` | Contents | P2 | recorded |  |
| `1-1-1-collation-order-and-code-chart-order` | 1.1.1 Collation Order and Code Chart Order | P2 | encoded | `CodePointOrder` |
| `1-2-canonical-equivalence` | 1.2 Canonical Equivalence | P2 | encoded | `CanonicalEquivalence` |
| `1-3-contextual-sensitivity` | 1.3 Contextual Sensitivity | P2 | encoded | `Contraction` |
| `1-4-customization` | 1.4 Customization | P2 | encoded | `Tailoring` |
| `1-5-other-applications-of-collation` | 1.5 Other Applications of Collation | P2 | recorded |  |
| `1-6-merging-sort-keys` | 1.6 Merging Sort Keys | P2 | encoded | `SortKeyMerge` |
| `1-7-performance` | 1.7 Performance | P2 | recorded |  |
| `stable-sort` | Stable Sort | P2 | encoded | `StableSort` |
| `deterministic-comparison` | Deterministic Comparison | P2 | encoded | `DeterministicComparison` |
| `1-9-the-unicode-collation-algorithm` | 1.9 The Unicode Collation Algorithm | P2 | encoded | `UnicodeCollationAlgorithm` |
| `1-9-1-goals` | 1.9.1 Goals | P2 | recorded |  |
| `1-9-2-non-goals` | 1.9.2 Non-Goals | P2 | recorded |  |
| `2-conformance` | 2 Conformance | P2 | encoded | `ConformantImplementation` |
| `2-1-basic-conformance-requirements` | 2.1 Basic Conformance Requirements | P2 | encoded | `ConformanceRequirement` |
| `2-2-additional-conformance-requirements` | 2.2 Additional Conformance Requirements | P2 | encoded | `LegacyCharacterSetComparison` |
| `3-1-collation-weights-elements-and-levels` | 3.1 Collation Weights, Elements, and Levels | P2 | encoded | `CollationElement`, `CollationWeight`, `CollationLevel` |
| `3-2-ignorables` | 3.2 Ignorables | P2 | encoded | `IgnorableCollationElement` |
| `3-3-mappings` | 3.3 Mappings | P2 | encoded | `CollationElementMapping` |
| `3-3-1-simple-mappings` | 3.3.1 Simple Mappings | P2 | encoded | `SimpleMapping` |
| `3-3-2-expansions` | 3.3.2 Expansions | P2 | encoded | `Expansion` |
| `3-3-3-contractions` | 3.3.3 Contractions | P2 | encoded | `Contraction` |
| `3-3-4-many-to-many-mappings` | 3.3.4 Many-to-Many Mappings | P2 | encoded | `ManyToManyMapping` |
| `3-4-collation-element-tables` | 3.4 Collation Element Tables | P2 | encoded | `CollationElementTable` |
| `3-5-input-matching` | 3.5 Input Matching | P2 | encoded | `InputMatch` |
| `3-6-sort-keys` | 3.6 Sort Keys | P2 | encoded | `SortKey` |
| `3-7-1-equality` | 3.7.1 Equality | P2 | encoded | `LevelEquality` |
| `3-7-2-inequality` | 3.7.2 Inequality | P2 | encoded | `LevelLessThan` |
| `3-7-3-notation-for-collation-element-comparison` | 3.7.3 Notation for Collation Element Comparison | P2 | encoded | `LevelEquality`, `LevelLessThan` |
| `3-7-4-notation-for-string-comparison` | 3.7.4 Notation for String Comparison | P2 | encoded | `StringOrdering` |
| `3-8-parametric-settings` | 3.8 Parametric Settings | P2 | encoded | `ParametricSetting` |
| `3-8-1-backward-accents` | 3.8.1 Backward Accents | P2 | encoded | `BackwardAtLevel` |
| `4-variable-weighting` | 4 Variable Weighting | P2 | encoded | `VariableWeighting` |
| `4-1-examples-of-variable-weighting` | 4.1 Examples of Variable Weighting | P2 | recorded |  |
| `4-2-interleaving` | 4.2 Interleaving | P2 | encoded | `VariableWeightInterleaving` |
| `5-well-formedness-of-collation-element-tables` | 5 Well-Formedness of Collation Element Tables | P2 | encoded | `WellFormednessCondition` |
| `6-default-unicode-collation-element-table` | 6 Default Unicode Collation Element Table | P2 | encoded | `DefaultUnicodeCollationElementTable` |
| `6-1-contractions-in-ducet` | 6.1 Contractions in DUCET | P2 | encoded | `DucatContraction` |
| `6-1-1-rearrangement-and-contractions` | 6.1.1 Rearrangement and Contractions | P2 | encoded | `LogicalOrderExceptionContraction` |
| `6-1-2-omission-of-generic-contractions` | 6.1.2 Omission of Generic Contractions | P2 | encoded | `GenericContractionOmission` |
| `6-2-weighting-considerations-in-ducet` | 6.2 Weighting Considerations in DUCET | P2 | encoded | `DefaultUnicodeCollationElementTable` |
| `6-3-overall-order-of-ducet` | 6.3 Overall Order of DUCET | P2 | encoded | `DucatWeightBand` |
| `6-4-exceptional-grouping-in-ducet` | 6.4 Exceptional Grouping in DUCET | P2 | recorded |  |
| `6-5-tailoring-of-ducet` | 6.5 Tailoring of DUCET | P2 | recorded |  |
| `6-6-default-values-in-ducet` | 6.6 Default Values in DUCET | P2 | encoded | `MinimumWeightAtLevel` |
| `6-7-tibetan-and-well-formedness-of-ducet` | 6.7 Tibetan and Well-Formedness of DUCET | P2 | recorded |  |
| `6-8-stability-of-ducet` | 6.8 Stability of DUCET | P2 | encoded | `DucatVersionStability` |
| `7-main-algorithm` | 7 Main Algorithm | P2 | encoded | `CollationRun` |
| `7-1-normalize-each-string` | 7.1 Normalize Each String | P2 | encoded | `StringNormalization` |
| `7-2-produce-collation-element-arrays` | 7.2 Produce Collation Element Arrays | P2 | encoded | `CollationElementArrayFormation` |
| `7-3-form-sort-keys` | 7.3 Form Sort Keys | P2 | encoded | `SortKeyFormation` |
| `7-4-compare-sort-keys` | 7.4 Compare Sort Keys | P2 | encoded | `SortKeyComparison` |
| `7-5-rationale-for-well-formed-collation-element-tables` | 7.5 Rationale for Well-Formed Collation Element Tables | P2 | encoded | `WellFormednessCondition` |
| `8-tailoring` | 8 Tailoring | P2 | encoded | `Tailoring` |
| `8-1-parametric-tailoring` | 8.1 Parametric Tailoring | P2 | encoded | `ParametricTailoring` |
| `8-2-tailoring-example` | 8.2 Tailoring Example | P2 | recorded |  |
| `8-3-use-of-combining-grapheme-joiner` | 8.3 Use of Combining Grapheme Joiner | P2 | encoded | `ContractionBreaker` |
| `8-4-preprocessing` | 8.4 Preprocessing | P2 | encoded | `Preprocessing` |
| `9-1-1-eliminating-level-separators` | 9.1.1 Eliminating Level Separators | P2 | recorded |  |
| `9-1-2-l2-l3-in-8-bits` | 9.1.2 L2/L3 in 8 Bits | P2 | recorded |  |
| `9-1-3-machine-words` | 9.1.3 Machine Words | P2 | recorded |  |
| `9-1-4-run-length-compression` | 9.1.4 Run-Length Compression | P2 | recorded |  |
| `9-2-large-weight-values` | 9.2 Large Weight Values | P2 | recorded |  |
| `9-3-1-contiguous-weight-ranges` | 9.3.1 Contiguous Weight Ranges | P2 | recorded |  |
| `9-3-2-leveraging-unicode-tables` | 9.3.2 Leveraging Unicode Tables | P2 | recorded |  |
| `9-3-3-reducing-the-repertoire` | 9.3.3 Reducing the Repertoire | P2 | recorded |  |
| `9-3-4-memory-table-size` | 9.3.4 Memory Table Size | P2 | recorded |  |
| `9-4-avoiding-zero-bytes` | 9.4 Avoiding Zero Bytes | P2 | recorded |  |
| `9-5-avoiding-normalization` | 9.5 Avoiding Normalization | P2 | recorded |  |
| `9-6-case-comparisons` | 9.6 Case Comparisons | P2 | recorded |  |
| `9-7-incremental-comparison` | 9.7 Incremental Comparison | P2 | recorded |  |
| `9-8-catching-mismatches` | 9.8 Catching Mismatches | P2 | recorded |  |
| `9-9-handling-collation-graphemes` | 9.9 Handling Collation Graphemes | P2 | recorded |  |
| `9-10-sorting-plain-text-data-files` | 9.10 Sorting Plain Text Data Files | P2 | recorded |  |
| `10-1-1-handling-ill-formed-code-unit-sequences` | 10.1.1 Handling Ill-Formed Code Unit Sequences | P2 | encoded | `IllFormedCodeUnitSequence` |
| `10-1-2-unassigned-and-other-code-points` | 10.1.2 Unassigned and Other Code Points | P2 | encoded | `UnassignedCodePointWeight` |
| `10-1-3-implicit-weights` | 10.1.3 Implicit Weights | P2 | encoded | `ImplicitWeight` |
| `10-1-4-trailing-weights` | 10.1.4 Trailing Weights | P2 | encoded | `TrailingWeight` |
| `10-1-5-reserved-weights` | 10.1.5 Reserved Weights | P2 | encoded | `ReservedWeight` |
| `10-1-6-hangul-collation` | 10.1.6 Hangul Collation | P2 | encoded | `HangulSyllableCollation` |
| `10-2-tertiary-weight-table` | 10.2 Tertiary Weight Table | P2 | encoded | `TertiaryWeight` |
| `11-searching-and-matching` | 11 Searching and Matching | P2 | encoded | `SearchingAndMatching` |
| `11-1-collation-folding` | 11.1 Collation Folding | P2 | encoded | `CollationFolding` |
| `11-2-asymmetric-search` | 11.2 Asymmetric Search | P2 | encoded | `AsymmetricSearch` |
| `11-2-1-returning-results` | 11.2.1 Returning Results | P2 | encoded | `SearchResult` |
| `12-1-allkeys-file-format` | 12.1 Allkeys File Format | P2 | recorded |  |
| `format` | Format | P2 | recorded |  |
| `testing` | Testing | P2 | recorded |  |
| `a-1-1-forcing-a-stable-sort` | A.1.1 Forcing a Stable Sort | P2 | encoded | `StableSort` |
| `a-2-deterministic-sort` | A.2 Deterministic Sort | P2 | encoded | `DeterministicSort` |
| `a-3-1-avoid-deterministic-comparisons` | A.3.1 Avoid Deterministic Comparisons | P2 | encoded | `DeterministicComparison` |
| `a-3-2-forcing-deterministic-comparisons` | A.3.2 Forcing Deterministic Comparisons | P2 | encoded | `DeterministicComparison` |
| `a-4-stable-and-portable-comparison` | A.4 Stable and Portable Comparison | P2 | encoded | `PortableComparison` |
| `appendix-b-synchronization-with-iso-iec-14651` | Appendix B: Synchronization with ISO/IEC 14651 | P2 | recorded |  |
| `acknowledgements` | Acknowledgements | P2 | recorded |  |
| `references` | References | P2 | recorded |  |
| `uca-18-0-0-from-uca-17-0-0-or-earlier` | UCA 18.0.0 from UCA 17.0.0 (or earlier) | P2 | recorded |  |
| `uca-13-0-0-from-uca-12-1-0-or-earlier` | UCA 13.0.0 from UCA 12.1.0 (or earlier) | P2 | recorded |  |
| `uca-10-0-0-from-uca-9-0-0-or-earlier` | UCA 10.0.0 from UCA 9.0.0 (or earlier) | P2 | recorded |  |
| `uca-9-0-0-from-uca-8-0-0-or-earlier` | UCA 9.0.0 from UCA 8.0.0 (or earlier) | P2 | recorded |  |
| `uca-8-0-0-from-uca-7-0-0-or-earlier` | UCA 8.0.0 from UCA 7.0.0 (or earlier) | P2 | recorded |  |
| `uca-7-0-0-from-uca-6-3-0-or-earlier` | UCA 7.0.0 from UCA 6.3.0 (or earlier) | P2 | recorded |  |
| `uca-6-3-0-from-uca-6-2-0-or-earlier` | UCA 6.3.0 from UCA 6.2.0 (or earlier) | P2 | recorded |  |
| `uca-6-2-0-from-uca-6-1-0-or-earlier` | UCA 6.2.0 from UCA 6.1.0 (or earlier) | P2 | recorded |  |
| `uca-6-1-0-from-uca-6-0-0-or-earlier` | UCA 6.1.0 from UCA 6.0.0 (or earlier) | P2 | recorded |  |
| `uca-6-0-0-from-uca-5-2-0-or-earlier` | UCA 6.0.0 from UCA 5.2.0 (or earlier) | P2 | recorded |  |
| `uca-5-2-0-from-uca-5-1-0-or-earlier` | UCA 5.2.0 from UCA 5.1.0 (or earlier) | P2 | recorded |  |
| `revision-55` | Revision 55 | P2 | recorded |  |
