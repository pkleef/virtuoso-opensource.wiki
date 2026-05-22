# RDF 1.2 Specification Enhancements Implemented
_Copyright 2026 OpenLink Software <support@openlinksw.com>_

## Introduction

This document describes the RDF 1.2 and SPARQL 1.2 enhancements implemented in OpenLink Virtuoso, covering triple terms, reified triples, annotation syntax, directional language-tagged strings, new built-in functions, and related parser and serialization updates.

## Implementation Notes

### Triple Terms (Core RDF 1.2 / RDF-star Feature)

Triple terms are the foundational RDF-star construct, allowing triples to appear as first-class values.

- Bare triple terms `<<( s p o )>>` — usable as object only, never as subject
- Asserted triple terms `<<{ s p o }>>` — distinct token pair `TRIPLE_TERM_ASSERT_L/R`
- Triple-term IRI minting via the `urn:rdf-star:triple:` namespace using `ttlp_make_triple_term_iri` and `rdf_star_tt_iri_from_values_qst`
- New parse-tree node `SPAR_TRIPLE_TERM` (1026) and SQL builtins: `rdf_triple_impl`, `rdf_triple_term_iri_impl`, `rdf_triple_subject_impl`, `rdf_triple_predicate_impl`, `rdf_triple_object_impl`, `rdf_triple_component_lex_impl`, `rdf_istriple_impl`

### Reified Triples

Reified triples allow a resource (IRI or blank node) to be associated with a triple term via `rdf:reifies`.

- Shorthand reified triple `<< s p o >>` — emits a reifier blank node and an `rdf:reifies` triple
- Explicit reifier `<< s p o ~id >>` (IRI or blank node) and anonymous reifier `<< s p o ~ >>`
- Two-step semantics: the reifier resource is the blank node or IRI; the triple term is the object of `rdf:reifies`
- New `rdf:reifies` uname constant and `rdfs:Proposition` class
- `RDF_12_VOCAB_INIT()` bootstraps the `rdfs:Proposition` class and `rdf:reifies` property in graph `urn:rdf12:vocab`

### Annotation Syntax (Turtle / SPARQL)

Annotation blocks provide a concise way to attach properties to a triple using an implicit reifier.

- Annotation blocks `{| ... |}` after a triple — emits an implicit reifier
- Bare reifier suffix `~iri` / `~_:bnode` / `~` after a triple object — combines with an optional annotation block
- New tokens: `ANNOTATION_L` (`{|`), `ANNOTATION_R` (`|}`), `TILDE` / `TILDE_L`

### Directional Language-Tagged Strings (`rdf:dirLangString`)

Text direction can now be explicitly associated with language-tagged string literals.

- New literal form `"text"@lang--ltr` / `"text"@lang--rtl` in Turtle; `"text"@lang~ltr` / `"text"@lang~rtl` in SPARQL
- Direction persisted in the language tag as `<lang>--ltr` or `<lang>--rtl`
- New tokens `DIR_LTR` / `DIR_RTL` and lexer state `TURTLE_DIR_AFTER_LANG`
- New `ttlp_obj_dir` field; `ttlp_triple_l_and_inf_prepare` gains an `o_dir` parameter

### New SPARQL 1.2 Built-in Functions

The following built-in functions are introduced to support triple terms, language direction, and value equality.

| Function | Internal Symbol | Notes |
|---|---|---|
| `hasLANG(literal)` | `SPAR_BIF_HASLANG` | |
| `hasLANGDIR(literal)` | `SPAR_BIF_HASLANGDIR` | |
| `LANGDIR(literal)` | `SPAR_BIF_LANGDIR` | |
| `STRLANGDIR(str, lang, dir)` | `SPAR_BIF_STRLANGDIR` | |
| `STRDIR(str, dir)` | `SPAR_BIF_STRDIR` | |
| `DIR(literal)` | `SPAR_BIF_DIR` | |
| `sameValue` / `SAMEVALUE` | `SPAR_BIF_SAMEVALUE` | Value-based equality, complementing `sameTerm` |
| `isTRIPLE(x)` / `ISTRIPLE` | `SPAR_BIF_ISTRIPLE` | |
| `TRIPLE(s, p, o)` | `SPAR_BIF_TRIPLE` | Triple-term constructor |
| `SUBJECT(tt)` / `PREDICATE(tt)` / `OBJECT(tt)` | `SPAR_BIF_TRIPLE_SUBJECT/PREDICATE/OBJECT` | Triple-term component accessors |
| `contains_token` / `format_number` | — | SPARQL 1.2 extras, marked `SSG_SD_SPARQL12` |
| `UNNEST(expr) AS ?var` | `SPAR_BIF_UNNEST` | |

### SPARQL 1.2 Prolog: VERSION Directive

- New tokens `VERSION_L` / `_AT_version_L`
- `@VERSION "1.2"` accepted in Turtle and SPARQL prologues
- Must appear before `BASE`; long (triple-quoted) string literals are disallowed in this context

### New RDF Datatypes Recognized

- `rdf:HTML` (`uname_rdf_ns_uri_HTML`)
- `rdf:JSON` (`uname_rdf_ns_uri_JSON`)

### RDF/XML Parser Extensions

- `rdf:parseType="Triple"` with `rdf:subject`, `rdf:predicate`, `rdf:object` child elements (`XRL_PARSETYPE_TRIPLE`)
- `rdf:annotation="IRI"` and `rdf:annotationNodeID="..."` attributes on property elements

### N-Quads / N-Triples 1.2 Extensions

- Triple terms accepted in object position (recursive via `nq_tt_object`)
- Direction tag suffix supported on language-tagged literals
- `@version` directive recognized

### Turtle / SPARQL Lexer Refinements

- BCP-47-conformant language tags: subtag length capped at 1–8 characters (previously unbounded)
- Stricter IRI validation: `<...>` body now rejects embedded `<`
- Tracking of long vs. short string literal form (`ttlp_last_string_is_long`, `sparp_string_literal_lexval`) — used to reject triple-quoted strings in the `VERSION` directive

### Configuration / Compiler Hooks

- New define `sparql12:show-triple-terms` (`"yes"` / `"no"`) controls whether internal SPARQL 1.2 triple-term helper variables are exposed in `SELECT *` results
- `SSG_SD_SPARQL12` service-description bit for the new built-in functions

### Result Serialization Updates

- New writers for triple-term lexical components in XML, JSON, TSV, and CSV result formats (`SPARQL_RESULTS_*_WRITE_TT_LEX_TERM`, `RDF_TTL_WRITE_SS_VALUE`)
- `RDF_TRIPLES_FOLD_TRIPLE_TERMS` and `RDF_TRIPLES_CANONICALIZE_GENERATED_REIFIERS` for canonical serialization
- `RDF_STAR_TT_VALUE_EQ`, `RDF_STAR_TT_OBJ_EQ`, `RDF_STAR_ORDER_KEY` for value-equality and ordering of triple-term IRIs
- `RDF_STAR_TT_CHECK_BARE` / `RDF_STAR_TT_CHECK_REIF` / `RDF_STAR_TT_MATCH` / `RDF_STAR_TT_GET_S/P/O` for runtime pattern matching against triple-term IRIs

## Validation Rules

The following constraints are enforced at parse and execution time.

- Blank nodes are forbidden as triple-term predicates
- Triple terms cannot be used as the subject of a triple in source documents
- `BIND` permits only bare triple terms `<<(s p o)>>`; reified and asserted forms are not allowed
- `VALUES` rejects literal or nested triple-term subjects, and any blank node inside a triple term
- Duplicate variables in a `VALUES` header are now rejected