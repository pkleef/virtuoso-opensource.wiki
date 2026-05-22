# OpenLink Virtuoso: RDF 1.2 (RDF-star) and SPARQL 1.2 Implementation Notes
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

**Example — bare triple term as object in Turtle:**
```turtle
@prefix ex: <http://example.org/> .

ex:bob ex:believes <<( ex:alice ex:knows ex:carol )>> .
```

**Example — querying a triple term in SPARQL:**
```sparql
SELECT ?who WHERE {
  ex:bob ex:believes <<( ex:alice ex:knows ?who )>> .
}
```

**Example — asserted triple term (also stored as an asserted fact):**
```turtle
ex:bob ex:believes <<{ ex:alice ex:knows ex:carol }>> .
```

---

### Reified Triples

Reified triples allow a resource (IRI or blank node) to be associated with a triple term via `rdf:reifies`.

- Shorthand reified triple `<< s p o >>` — emits a reifier blank node and an `rdf:reifies` triple
- Explicit reifier `<< s p o ~id >>` (IRI or blank node) and anonymous reifier `<< s p o ~ >>`
- Two-step semantics: the reifier resource is the blank node or IRI; the triple term is the object of `rdf:reifies`
- New `rdf:reifies` uname constant and `rdfs:Proposition` class
- `RDF_12_VOCAB_INIT()` bootstraps the `rdfs:Proposition` class and `rdf:reifies` property in graph `urn:rdf12:vocab`

**Example — shorthand reified triple (anonymous reifier):**
```turtle
@prefix ex: <http://example.org/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

<< ex:alice ex:knows ex:carol >> ex:certainty "0.9"^^xsd:decimal .
```
This emits a blank node `_:b0` such that `_:b0 rdf:reifies <<( ex:alice ex:knows ex:carol )>>`.

**Example — explicit named reifier:**
```turtle
<< ex:alice ex:knows ex:carol ~ex:stmt1 >> .
ex:stmt1 ex:certainty "0.9"^^xsd:decimal .
```

**Example — querying the reifier:**
```sparql
SELECT ?reifier ?certainty WHERE {
  ?reifier rdf:reifies <<( ex:alice ex:knows ex:carol )>> .
  ?reifier ex:certainty ?certainty .
}
```

---

### Annotation Syntax (Turtle / SPARQL)

Annotation blocks provide a concise way to attach properties to a triple using an implicit reifier.

- Annotation blocks `{| ... |}` after a triple — emits an implicit reifier
- Bare reifier suffix `~iri` / `~_:bnode` / `~` after a triple object — combines with an optional annotation block
- New tokens: `ANNOTATION_L` (`{|`), `ANNOTATION_R` (`|}`), `TILDE` / `TILDE_L`

**Example — annotation block in Turtle:**
```turtle
ex:alice ex:knows ex:carol
    {| ex:certainty "0.9"^^xsd:decimal ;
       ex:source ex:DBpedia |} .
```
This is equivalent to emitting an implicit reifier blank node with `rdf:reifies <<( ex:alice ex:knows ex:carol )>>` and the two annotation triples attached to it.

**Example — querying annotation properties in SPARQL:**
```sparql
SELECT ?certainty ?source WHERE {
  ex:alice ex:knows ex:carol
      {| ex:certainty ?certainty ; ex:source ?source |} .
}
```

---

### Directional Language-Tagged Strings (`rdf:dirLangString`)

Text direction can now be explicitly associated with language-tagged string literals.

- New literal form `"text"@lang--ltr` / `"text"@lang--rtl` in Turtle; `"text"@lang~ltr` / `"text"@lang~rtl` in SPARQL
- Direction persisted in the language tag as `<lang>--ltr` or `<lang>--rtl`
- New tokens `DIR_LTR` / `DIR_RTL` and lexer state `TURTLE_DIR_AFTER_LANG`
- New `ttlp_obj_dir` field; `ttlp_triple_l_and_inf_prepare` gains an `o_dir` parameter

**Example — directional string literals in Turtle:**
```turtle
ex:book ex:title "The Lord of the Rings"@en--ltr .
ex:book ex:titleAr "سيد الخواتم"@ar--rtl .
```

**Example — filtering by direction in SPARQL:**
```sparql
SELECT ?title WHERE {
  ?book ex:title ?title .
  FILTER (LANGDIR(?title) = "rtl")
}
```

---

### New SPARQL 1.2 Built-in Functions

The following built-in functions are introduced to support triple terms, language direction, and value equality.

| Function | Notes |
|---|---|
| `hasLANG(literal)` | Returns true if the literal has a language tag |
| `hasLANGDIR(literal)` | Returns true if the literal has a language tag with a direction |
| `LANGDIR(literal)` | Returns the direction component of a language tag (`"ltr"` or `"rtl"`) |
| `STRLANGDIR(str, lang, dir)` | Constructs a directional language-tagged string |
| `STRDIR(str, dir)` | Constructs a string with a direction |
| `DIR(literal)` | Returns the base direction of a literal |
| `sameValue` / `SAMEVALUE` | Value-based equality, complementing `sameTerm` |
| `isTRIPLE(x)` / `ISTRIPLE` | Returns true if the argument is a triple term |
| `TRIPLE(s, p, o)` | Triple-term constructor |
| `SUBJECT(tt)` / `PREDICATE(tt)` / `OBJECT(tt)` | Triple-term component accessors |
| `contains_token` / `format_number` | SPARQL 1.2 extras, marked `SSG_SD_SPARQL12` |
| `UNNEST(expr) AS ?var` | Unnests a list-valued expression into rows |

**Example — constructing and decomposing a triple term:**
```sparql
SELECT ?s ?p ?o WHERE {
  BIND (TRIPLE(ex:alice, ex:knows, ex:carol) AS ?tt)
  BIND (SUBJECT(?tt)   AS ?s)
  BIND (PREDICATE(?tt) AS ?p)
  BIND (OBJECT(?tt)    AS ?o)
}
```

**Example — value equality with `sameValue`:**
```sparql
# sameValue treats numeric 1 and "1"^^xsd:integer as equal;
# sameTerm would return false for different lexical forms.
SELECT ?x WHERE {
  ?s ex:count ?x .
  FILTER (sameValue(?x, 1))
}
```

**Example — directional language functions:**
```sparql
SELECT ?title WHERE {
  ?book ex:title ?title .
  FILTER (hasLANGDIR(?title) && LANGDIR(?title) = "rtl")
}
```

**Example — `UNNEST`:**
```sparql
SELECT ?tag WHERE {
  ex:article ex:tags ("rdf" "sparql" "linked-data") .
  UNNEST(ex:tags) AS ?tag .
}
```

---

### SPARQL 1.2 Prolog: VERSION Directive

- New tokens `VERSION_L` / `_AT_version_L`
- `@VERSION "1.2"` accepted in Turtle and SPARQL prologues
- Must appear before `BASE`; long (triple-quoted) string literals are disallowed in this context

**Example — VERSION directive in a SPARQL query:**
```sparql
@VERSION "1.2"
BASE <http://example.org/>
PREFIX ex: <http://example.org/>

SELECT ?tt WHERE {
  ?s ex:believes ?tt .
  FILTER isTRIPLE(?tt)
}
```

---

### New RDF Datatypes Recognized

- `rdf:HTML` (`uname_rdf_ns_uri_HTML`)
- `rdf:JSON` (`uname_rdf_ns_uri_JSON`)

**Example:**
```turtle
ex:page ex:content "<p>Hello <b>world</b></p>"^^rdf:HTML .
ex:item ex:data    "{\"key\": \"value\"}"^^rdf:JSON .
```

---

### RDF/XML Parser Extensions

- `rdf:parseType="Triple"` with `rdf:subject`, `rdf:predicate`, `rdf:object` child elements (`XRL_PARSETYPE_TRIPLE`)
- `rdf:annotation="IRI"` and `rdf:annotationNodeID="..."` attributes on property elements

**Example — triple term in RDF/XML:**
```xml
<rdf:Description rdf:about="http://example.org/bob">
  <ex:believes rdf:parseType="Triple">
    <rdf:subject rdf:resource="http://example.org/alice"/>
    <rdf:predicate rdf:resource="http://example.org/knows"/>
    <rdf:object rdf:resource="http://example.org/carol"/>
  </ex:believes>
</rdf:Description>
```

**Example — annotation in RDF/XML:**
```xml
<rdf:Description rdf:about="http://example.org/alice">
  <ex:knows rdf:resource="http://example.org/carol"
            rdf:annotation="http://example.org/stmt1"/>
</rdf:Description>
```

---

### N-Quads / N-Triples 1.2 Extensions

- Triple terms accepted in object position (recursive via `nq_tt_object`)
- Direction tag suffix supported on language-tagged literals
- `@version` directive recognized

**Example — triple term in N-Triples:**
---

### Turtle / SPARQL Lexer Refinements

- BCP-47-conformant language tags: subtag length capped at 1–8 characters (previously unbounded)
- Stricter IRI validation: `<...>` body now rejects embedded `<`
- Tracking of long vs. short string literal form (`ttlp_last_string_is_long`, `sparp_string_literal_lexval`) — used to reject triple-quoted strings in the `VERSION` directive

---

### Configuration / Compiler Hooks

- New define `sparql12:show-triple-terms` (`"yes"` / `"no"`) controls whether internal SPARQL 1.2 triple-term helper variables are exposed in `SELECT *` results
- `SSG_SD_SPARQL12` service-description bit for the new built-in functions

---

### Result Serialization Updates

- New writers for triple-term lexical components in XML, JSON, TSV, and CSV result formats (`SPARQL_RESULTS_*_WRITE_TT_LEX_TERM`, `RDF_TTL_WRITE_SS_VALUE`)
- `RDF_TRIPLES_FOLD_TRIPLE_TERMS` and `RDF_TRIPLES_CANONICALIZE_GENERATED_REIFIERS` for canonical serialization
- `RDF_STAR_TT_VALUE_EQ`, `RDF_STAR_TT_OBJ_EQ`, `RDF_STAR_ORDER_KEY` for value-equality and ordering of triple-term IRIs
- `RDF_STAR_TT_CHECK_BARE` / `RDF_STAR_TT_CHECK_REIF` / `RDF_STAR_TT_MATCH` / `RDF_STAR_TT_GET_S/P/O` for runtime pattern matching against triple-term IRIs

---

## Validation Rules

The following constraints are enforced at parse and execution time.

- Blank nodes are forbidden as triple-term predicates
- Triple terms cannot be used as the subject of a triple in source documents
- `BIND` permits only bare triple terms `<<(s p o)>>`; reified and asserted forms are not allowed
- `VALUES` rejects literal or nested triple-term subjects, and any blank node inside a triple term
- Duplicate variables in a `VALUES` header are now rejected

**Example — invalid usage (blank node as predicate):**
```turtle
# INVALID: blank node as predicate inside a triple term
ex:bob ex:believes <<( ex:alice _:b0 ex:carol )>> .
```

**Example — invalid usage (triple term as subject):**
```turtle
# INVALID: triple term in subject position
<<( ex:alice ex:knows ex:carol )>> ex:certainty "0.9"^^xsd:decimal .
```

**Example — invalid BIND usage:**
```sparql
# INVALID: reified form inside BIND
BIND (<< ex:alice ex:knows ex:carol >> AS ?t)

# VALID: bare triple term inside BIND
BIND (<<( ex:alice ex:knows ex:carol )>> AS ?t)
```