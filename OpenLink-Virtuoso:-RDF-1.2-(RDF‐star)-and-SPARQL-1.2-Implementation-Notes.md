# OpenLink Virtuoso: RDF 1.2 (RDF-star) and SPARQL 1.2 Implementation Notes
_Copyright 2026 OpenLink Software <support@openlinksw.com>_


## Implementation Notes

This document describes the RDF 1.2 and SPARQL 1.2 enhancements implemented in OpenLink Virtuoso,
covering triple terms, reified triples, annotation syntax, directional language-tagged strings,
new built-in functions, and related parser and serialization updates.

---

## Table of Contents

- [Triple Terms](#triple-terms-core-rdf-12--rdf-star-feature)
- [Reified Triples](#reified-triples)
- [Annotation Syntax (Turtle / SPARQL)](#annotation-syntax-turtle--sparql)
- [Directional Language-Tagged Strings](#directional-language-tagged-strings-rdfdirlangstring)
- [New SPARQL 1.2 Built-in Functions](#new-sparql-12-built-in-functions)
- [SPARQL 1.2 Prolog: `VERSION` Directive](#sparql-12-prolog-version-directive)
- [New RDF Datatypes Recognized](#new-rdf-datatypes-recognized)
- [RDF/XML Parser Extensions](#rdfxml-parser-extensions)
- [N-Quads / N-Triples 1.2 Extensions](#n-quads--n-triples-12-extensions)
- [Turtle / SPARQL Lexer Refinements](#turtle--sparql-lexer-refinements)
- [Configuration / Compiler Hooks](#configuration--compiler-hooks)
- [Result Serialization Updates](#result-serialization-updates)
- [Notable Validation Rules Enforced](#notable-validation-rules-enforced)
- [References](#references)

---

## Triple Terms (core RDF 1.2 / RDF-star feature)

A *triple term* is a triple used as a term in another triple. Virtuoso models a
triple term internally as a minted IRI under the namespace
`urn:rdf-star:triple:`, and exposes it to the parser via the
`SPAR_TRIPLE_TERM` (node code `1026`) parse-tree node.

Two surface forms are supported:

| Form                  | Syntax            | Where allowed                                  |
| --------------------- | ----------------- | ---------------------------------------------- |
| **Bare** triple term  | `<<( s p o )>>`   | Object position only — never as subject        |
| **Asserted** triple term | `<<{ s p o }>>` | Object position; also asserts the inner triple |

Tokens: `TRIPLE_TERM_ASSERT_L` (`<<{`) / `TRIPLE_TERM_ASSERT_R` (`}>>`).

IRIs are minted by the C helpers `ttlp_make_triple_term_iri` /
`rdf_star_tt_iri_from_values_qst`.

### Inserting a triple with a bare triple-term object

```turtle
@prefix ex:   <http://example.org/> .
@prefix prov: <http://www.w3.org/ns/prov#> .

# "Alice said that Bob knows Carol" — the inner triple is referenced but
# NOT asserted into the graph.
ex:alice prov:wasDerivedFrom <<( ex:bob ex:knows ex:carol )>> .
```

### Inserting with an asserted triple-term object

```turtle
@prefix ex:   <http://example.org/> .
@prefix prov: <http://www.w3.org/ns/prov#> .

# Both rows enter the store: the outer prov:wasDerivedFrom row AND
# the inner (ex:bob ex:knows ex:carol) triple.
ex:alice prov:wasDerivedFrom <<{ ex:bob ex:knows ex:carol }>> .
```

### Querying triple terms with SPARQL

```sparql
PREFIX ex:   <http://example.org/>
PREFIX prov: <http://www.w3.org/ns/prov#>

# Match anything whose provenance is a triple term about ex:bob.
SELECT ?who ?p ?o
WHERE {
  ?who prov:wasDerivedFrom <<( ex:bob ?p ?o )>> .
}
```

### New SQL builtins for triple terms

These can be called directly from SQL or from a SPARQL `bif:` function call:

| Builtin                            | Purpose                                          |
| ---------------------------------- | ------------------------------------------------ |
| `rdf_triple_impl(s, p, o)`         | Build a triple-term IRI from three components.    |
| `rdf_triple_term_iri_impl(...)`    | Low-level triple-term IRI minting.                |
| `rdf_triple_subject_impl(tt)`      | Extract the subject of a triple-term IRI.         |
| `rdf_triple_predicate_impl(tt)`    | Extract the predicate of a triple-term IRI.       |
| `rdf_triple_object_impl(tt)`       | Extract the object of a triple-term IRI.          |
| `rdf_triple_component_lex_impl(...)` | Extract a triple-term component as a lex value. |
| `rdf_istriple_impl(x)`             | Returns 1 iff `x` is a triple-term IRI.           |

```sql
-- Inspect a triple term from SQL
SELECT id_to_iri (rdf_triple_subject_impl (iri_to_id (?, 0))) AS subj
  FROM (SELECT 'urn:rdf-star:triple:...your-hash...' AS x) tmp;
```

---

## Reified Triples

A *reifier* names a triple so that statements can be made about that naming.
Virtuoso supports the RDF 1.2 reifier syntax and translates each form into a
two-step pattern:

1. The reifier itself (a blank node, an IRI, or anonymous) — a `urn:rdf-star:reifier:` IRI in canonical form.
2. A triple `<reifier> rdf:reifies <triple-term-IRI>`.

The `rdf:reifies` property and the `rdfs:Proposition` class are bootstrapped by
the `RDF_12_VOCAB_INIT()` SQL routine into the graph `urn:rdf12:vocab`.

| Surface form           | Meaning                                                       |
| ---------------------- | ------------------------------------------------------------- |
| `<< s p o >>`          | Shorthand: emit a *generated* blank-node reifier.             |
| `<< s p o ~iri >>`     | Explicit reifier — name the reifier with `iri`.               |
| `<< s p o ~_:b >>`     | Explicit reifier — use blank node `_:b`.                      |
| `<< s p o ~ >>`        | Anonymous reifier (one-off, no name reusable elsewhere).      |

### Shorthand reified triple

```turtle
@prefix ex:    <http://example.org/> .
@prefix dct:   <http://purl.org/dc/terms/> .
@prefix xsd:   <http://www.w3.org/2001/XMLSchema#> .

# A bnode reifier is generated and connected via rdf:reifies to the
# inner triple term. We can then make further statements about that reifier.
<< ex:alice ex:knows ex:bob >> dct:created "2026-05-22"^^xsd:date .
```

### Explicit reifier (IRI)

```turtle
@prefix ex:  <http://example.org/> .
@prefix dct: <http://purl.org/dc/terms/> .

# Reuse the same reifier IRI across multiple statements.
<< ex:alice ex:knows ex:bob ~ex:claim1 >> dct:source     ex:emailThread42 .
<< ex:alice ex:knows ex:bob ~ex:claim1 >> dct:created    "2026-05-22" .
```

### Explicit reifier (blank node)

```turtle
@prefix ex:  <http://example.org/> .
@prefix dct: <http://purl.org/dc/terms/> .

<< ex:alice ex:knows ex:bob ~_:r1 >> dct:source ex:emailThread42 .
_:r1 dct:created "2026-05-22" .
```

### Anonymous reifier

```turtle
@prefix ex:  <http://example.org/> .
@prefix dct: <http://purl.org/dc/terms/> .

# No reusable name — the reifier is a one-off fresh blank node.
<< ex:alice ex:knows ex:bob ~ >> dct:created "2026-05-22" .
```

### The `rdf:reifies` vocabulary

The bootstrap routine inserts this into `urn:rdf12:vocab`:

```turtle
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

rdf:reifies rdf:type         rdf:Property ;
            rdfs:domain      rdfs:Resource ;
            rdfs:range       rdfs:Proposition ;
            rdfs:isDefinedBy rdf: ;
            rdfs:label       "reifies" ;
            rdfs:comment     "The subject reifies the object triple term." .
```

### Querying a reifier

```sparql
PREFIX ex:   <http://example.org/>
PREFIX rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dct:  <http://purl.org/dc/terms/>

# Find the source attached to every reifier of (ex:alice ex:knows ex:bob).
SELECT ?reifier ?source
WHERE {
  ?reifier rdf:reifies <<( ex:alice ex:knows ex:bob )>> ;
           dct:source  ?source .
}
```

---

## Annotation Syntax (Turtle / SPARQL)

Annotation blocks let you attach metadata to the *most recently written* triple
without explicitly naming a reifier. They desugar to a generated reifier plus
`rdf:reifies` triple plus the annotation properties.

New tokens: `ANNOTATION_L` (`{|`), `ANNOTATION_R` (`|}`), `TILDE` / `TILDE_L`.

### Annotation block — `{| ... |}`

```turtle
@prefix ex:  <http://example.org/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:alice ex:knows ex:bob {| dct:created "2026-05-22"^^xsd:date ;
                            dct:source  ex:emailThread42       |} .
```

This is equivalent to:

```turtle
@prefix ex:    <http://example.org/> .
@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix dct:   <http://purl.org/dc/terms/> .
@prefix xsd:   <http://www.w3.org/2001/XMLSchema#> .

ex:alice ex:knows ex:bob .
_:r1     rdf:reifies <<( ex:alice ex:knows ex:bob )>> .
_:r1     dct:created  "2026-05-22"^^xsd:date .
_:r1     dct:source   ex:emailThread42 .
```

### Reifier suffix on the object — `~iri`, `~_:b`, `~`

```turtle
@prefix ex:  <http://example.org/> .
@prefix dct: <http://purl.org/dc/terms/> .

# Bind a named reifier without an annotation block.
ex:alice ex:knows ex:bob ~ex:claim1 .

# Bind a blank-node reifier.
ex:alice ex:knows ex:bob ~_:r2 .

# Bind an anonymous reifier (no name).
ex:alice ex:knows ex:bob ~ .
```

### Combining a reifier suffix and an annotation block

```turtle
@prefix ex:  <http://example.org/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:alice ex:knows ex:bob ~ex:claim1 {|
    dct:created "2026-05-22"^^xsd:date ;
    dct:source  ex:emailThread42
|} .
```

### Annotations in SPARQL queries

The same `{| ... |}` syntax can appear in SPARQL graph patterns:

```sparql
PREFIX ex:   <http://example.org/>
PREFIX dct:  <http://purl.org/dc/terms/>

SELECT ?who ?friend ?createdOn
WHERE {
  ?who ex:knows ?friend {| dct:created ?createdOn |} .
}
```

---

## Directional Language-Tagged Strings (`rdf:dirLangString`)

A `dirLangString` literal carries both a language tag and a base text
direction. Virtuoso persists the direction in the language tag itself, so the
internal representation is e.g. `ar--rtl` or `en--ltr`.

| Format               | Direction                       |
| -------------------- | ------------------------------- |
| Turtle `"…"@lang--ltr` / `"…"@lang--rtl` | Direction encoded in tag       |
| SPARQL `"…"@lang~ltr` / `"…"@lang~rtl`   | Direction via `~ltr` / `~rtl`  |

Implementation notes:

- New lexer tokens `DIR_LTR` / `DIR_RTL` and lexer state `TURTLE_DIR_AFTER_LANG`.
- New parse-tree field `ttlp_obj_dir`; `ttlp_triple_l_and_inf_prepare` gained
  an `o_dir` parameter.
- Datatype: `<http://www.w3.org/1999/02/22-rdf-syntax-ns#dirLangString>`.

### Insert with Turtle

```turtle
@prefix ex: <http://example.org/> .

# Arabic, right-to-left
ex:doc1 ex:title "مرحبا بالعالم"@ar--rtl .

# English, left-to-right
ex:doc1 ex:title "Hello, world"@en--ltr .
```

### Query with SPARQL

```sparql
PREFIX ex:  <http://example.org/>

# Note SPARQL uses `~ltr` / `~rtl`, NOT `--ltr` / `--rtl`.
SELECT ?doc
WHERE {
  ?doc ex:title "مرحبا بالعالم"@ar~rtl .
}
```

### Inspecting direction with new BIFs

See [New SPARQL 1.2 Built-in Functions](#new-sparql-12-built-in-functions) for
`DIR()`, `LANGDIR()`, `hasLANGDIR()`, `STRLANGDIR()` and `STRDIR()`.

---

## New SPARQL 1.2 Built-in Functions

| Function                       | Internal code                 | Notes                                         |
| ------------------------------ | ----------------------------- | --------------------------------------------- |
| `hasLANG(literal)`             | `SPAR_BIF_HASLANG`            | Boolean — does the literal carry a lang tag?  |
| `hasLANGDIR(literal)`          | `SPAR_BIF_HASLANGDIR`         | Boolean — does it carry a direction?          |
| `LANGDIR(literal)`             | `SPAR_BIF_LANGDIR`            | Returns `"ltr"` / `"rtl"` / unbound.          |
| `STRLANGDIR(str, lang, dir)`   | `SPAR_BIF_STRLANGDIR`         | Build a `dirLangString` literal.              |
| `STRDIR(str, dir)`             | `SPAR_BIF_STRDIR`             | Build a directional plain string.             |
| `DIR(literal)`                 | `SPAR_BIF_DIR`                | Direction component (`"ltr"` / `"rtl"`).      |
| `sameValue` / `SAMEVALUE`      | `SPAR_BIF_SAMEVALUE`          | Value-based equality (vs. term-based).        |
| `isTRIPLE(x)` / `ISTRIPLE`     | `SPAR_BIF_ISTRIPLE`           | Is `x` a triple-term IRI?                     |
| `TRIPLE(s, p, o)`              | `SPAR_BIF_TRIPLE`             | Construct a triple-term IRI.                  |
| `SUBJECT(tt)`                  | `SPAR_BIF_TRIPLE_SUBJECT`     | Extract subject of a triple term.             |
| `PREDICATE(tt)`                | `SPAR_BIF_TRIPLE_PREDICATE`   | Extract predicate of a triple term.           |
| `OBJECT(tt)`                   | `SPAR_BIF_TRIPLE_OBJECT`      | Extract object of a triple term.              |
| `contains_token`               | `SPAR_BIF_CONTAINS_TOKEN`     | SPARQL 1.2 extra.                             |
| `format_number`                | `SPAR_BIF_FORMAT_NUMBER`      | SPARQL 1.2 extra.                             |
| `UNNEST(expr) AS ?var`         | `SPAR_BIF_UNNEST`             | Expand an array/list expression into rows.    |

`sameValue` complements `sameTerm` by providing value-based equality.
`contains_token` and `format_number` are SPARQL 1.2 extras and are flagged in
service descriptions as `SSG_SD_SPARQL12`.

### `isTRIPLE` / `TRIPLE` / `SUBJECT` / `PREDICATE` / `OBJECT`

```sparql
PREFIX ex:   <http://example.org/>
PREFIX prov: <http://www.w3.org/ns/prov#>

SELECT ?statement ?s ?p ?o
WHERE {
  ?subject prov:wasDerivedFrom ?statement .
  FILTER (isTRIPLE(?statement))
  BIND (SUBJECT(?statement)   AS ?s)
  BIND (PREDICATE(?statement) AS ?p)
  BIND (OBJECT(?statement)    AS ?o)
}
```

Build a triple term inline:

```sparql
PREFIX ex: <http://example.org/>

SELECT (TRIPLE(ex:alice, ex:knows, ex:bob) AS ?stmt) WHERE {}
```

### `hasLANG` / `hasLANGDIR` / `LANGDIR` / `DIR`

```sparql
PREFIX ex:  <http://example.org/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?title ?lang ?dir
WHERE {
  ?doc ex:title ?title .
  FILTER (hasLANGDIR(?title))
  BIND (LANG(?title)   AS ?lang)
  BIND (LANGDIR(?title) AS ?dir)   # -> "ltr" or "rtl"
}
```

### `STRLANGDIR` / `STRDIR`

```sparql
PREFIX ex:  <http://example.org/>

# Mint a directional language-tagged string.
SELECT (STRLANGDIR("مرحبا", "ar", "rtl") AS ?greeting) WHERE {}

# Mint a directional string without a language tag.
SELECT (STRDIR("Hello", "ltr") AS ?greeting) WHERE {}
```

### `sameValue` vs. `sameTerm`

```sparql
PREFIX ex:  <http://example.org/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

# sameTerm distinguishes by lexical form + datatype; sameValue compares values.
SELECT ?same1 ?same2
WHERE {
  BIND (sameTerm("1"^^xsd:integer, "1.0"^^xsd:decimal) AS ?same1)  # false
  BIND (sameValue("1"^^xsd:integer, "1.0"^^xsd:decimal) AS ?same2) # true
}
```

### `contains_token` / `format_number`

```sparql
PREFIX ex: <http://example.org/>

SELECT ?doc
WHERE {
  ?doc ex:body ?body .
  FILTER (contains_token(?body, "quantum"))
}
```

```sparql
PREFIX ex:  <http://example.org/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT (format_number(12345.678, "###,##0.00") AS ?pretty) WHERE {}
```

### `UNNEST`

```sparql
PREFIX ex: <http://example.org/>

# Expand an array-valued expression into rows.
SELECT ?tag
WHERE {
  ?doc ex:tags ?tags .
  UNNEST(?tags) AS ?tag
}
```

---

## SPARQL 1.2 Prolog: `VERSION` Directive

- New tokens: `VERSION_L`, `_AT_version_L`.
- `@VERSION "1.2"` accepted in the Turtle / SPARQL prolog.
- **Long (triple-quoted) string literals are rejected after `VERSION`.**
- Must appear **before** `BASE`.

### Turtle

```turtle
@version "1.2" .
@base    <http://example.org/> .
@prefix  ex:  <http://example.org/> .

ex:doc1 ex:title "Hello"@en--ltr .
```

### SPARQL

```sparql
VERSION "1.2"
BASE   <http://example.org/>
PREFIX ex:  <http://example.org/>
PREFIX prov: <http://www.w3.org/ns/prov#>

SELECT ?s WHERE { ?s prov:wasDerivedFrom <<( ex:bob ex:knows ex:carol )>> }
```

---

## New RDF Datatypes Recognized

| Datatype      | Internal uname                  |
| ------------- | ------------------------------- |
| `rdf:HTML`    | `uname_rdf_ns_uri_HTML`         |
| `rdf:JSON`    | `uname_rdf_ns_uri_JSON`         |

### Example

```turtle
@prefix ex:  <http://example.org/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

ex:page ex:body    "<p>Hello <em>world</em></p>"^^rdf:HTML .
ex:page ex:payload "{\"a\":1,\"b\":[2,3]}"^^rdf:JSON .
```

---

## RDF/XML Parser Extensions

Two new parser features are recognized by the RDF/XML parser
(`XRL_PARSETYPE_TRIPLE`):

### `rdf:parseType="Triple"`

A `Triple`-typed property element takes the form

```xml
<?xml version="1.0"?>
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns:ex="http://example.org/"
         xmlns:prov="http://www.w3.org/ns/prov#">

  <rdf:Description rdf:about="http://example.org/alice">
    <prov:wasDerivedFrom rdf:parseType="Triple">
      <rdf:subject   rdf:resource="http://example.org/bob"/>
      <rdf:predicate rdf:resource="http://example.org/knows"/>
      <rdf:object    rdf:resource="http://example.org/carol"/>
    </prov:wasDerivedFrom>
  </rdf:Description>

</rdf:RDF>
```

### `rdf:annotation` / `rdf:annotationNodeID`

Attach a reifier to a property element:

```xml
<?xml version="1.0"?>
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns:ex="http://example.org/"
         xmlns:dct="http://purl.org/dc/terms/">

  <rdf:Description rdf:about="http://example.org/alice">
    <!-- Named reifier IRI -->
    <ex:knows rdf:annotation="http://example.org/claim1"
              rdf:resource="http://example.org/bob"/>

    <!-- Or a blank-node reifier -->
    <ex:knows rdf:annotationNodeID="r2"
              rdf:resource="http://example.org/carol"/>
  </rdf:Description>

  <rdf:Description rdf:about="http://example.org/claim1">
    <dct:created>2026-05-22</dct:created>
  </rdf:Description>

</rdf:RDF>
```

---

## N-Quads / N-Triples 1.2 Extensions

The N-Triples / N-Quads parsers gained three things:

1. **Triple terms** in object position, recursively (`nq_tt_object`).
2. **Direction tags** on language-tagged literals (`--ltr` / `--rtl`).
3. **`@version`** directive recognition.

### N-Triples 1.2 — triple-term object

```nt
@version "1.2" .
<http://example.org/alice> <http://www.w3.org/ns/prov#wasDerivedFrom> <<( <http://example.org/bob> <http://example.org/knows> <http://example.org/carol> )>> .
```

### N-Triples 1.2 — directional language tag

```nt
<http://example.org/doc1> <http://example.org/title> "مرحبا بالعالم"@ar--rtl .
<http://example.org/doc1> <http://example.org/title> "Hello"@en--ltr .
```

### N-Quads 1.2 — graph + triple term

```nq
<http://example.org/alice> <http://www.w3.org/ns/prov#wasDerivedFrom> <<( <http://example.org/bob> <http://example.org/knows> <http://example.org/carol> )>> <http://example.org/provenanceGraph> .
```

---

## Turtle / SPARQL Lexer Refinements

- **BCP-47-conformant language tag**: subtag length is now capped at 1–8
  characters (previously unbounded). Tags like `"…"@a` and `"…"@ab-cd-ef`
  are accepted; tags exceeding 8 characters per subtag are rejected.
- **Stricter IRI validation**: the body of `<…>` rejects embedded `<`. An
  IRI like `<http://bad/<oops>` now errors out at parse time instead of
  being silently accepted.
- **Long vs. short string literal tracking** (`ttlp_last_string_is_long`,
  `sparp_string_literal_lexval`): used to reject triple-quoted strings
  immediately after the `VERSION` directive.

```turtle
@prefix ex: <http://example.org/> .

# OK: lang subtag length within 1-8.
ex:a ex:label "hi"@en .
ex:b ex:label "salut"@fr-CA .

# Rejected by the lexer:
#   ex:c ex:label "x"@thissubtagistoolong .
#   ex:d ex:p     <http://bad/<oops> .
```

---

## Configuration / Compiler Hooks

### `sparql12:show-triple-terms`

Controls whether internal SPARQL 1.2 triple-term helper variables are exposed
in `SELECT *` result sets. Default: hidden (`"no"`).

```sparql
# Make every implicit triple-term helper var visible in SELECT *.
DEFINE sparql12:show-triple-terms "yes"
PREFIX ex: <http://example.org/>

SELECT * WHERE {
  ?s ex:knows ?o {| ?p ?meta |} .
}
```

The value must be exactly `"yes"` or `"no"`; any other value raises a parse
error from `sparql_core.c:1019`.

### `SSG_SD_SPARQL12` service-description bit

The bit `0x8000` in the service description marks the new BIFs (`STRDIR`,
`DIR`, `ISTRIPLE`, `contains_token`, `format_number`, etc.) so SPARQL 1.2
clients can negotiate feature availability.

---

## Result Serialization Updates

- **New writers** for triple-term lexical components in XML, JSON, TSV, CSV
  result formats: `SPARQL_RESULTS_*_WRITE_TT_LEX_TERM`,
  `RDF_TTL_WRITE_SS_VALUE`.
- **Canonicalization procedures**:
  - `RDF_TRIPLES_FOLD_TRIPLE_TERMS` — collapse equivalent triple-term IRIs.
  - `RDF_TRIPLES_CANONICALIZE_GENERATED_REIFIERS` — canonicalize generated
    bnode reifier IRIs for deterministic output.
- **Value-equality / ordering helpers**:
  - `RDF_STAR_TT_VALUE_EQ`
  - `RDF_STAR_TT_OBJ_EQ`
  - `RDF_STAR_ORDER_KEY`
- **Runtime pattern-matching** against triple-term IRIs:
  - `RDF_STAR_TT_CHECK_BARE`
  - `RDF_STAR_TT_CHECK_REIF`
  - `RDF_STAR_TT_MATCH`
  - `RDF_STAR_TT_GET_S` / `RDF_STAR_TT_GET_P` / `RDF_STAR_TT_GET_O`

### Loading and querying — end-to-end

```sql
-- Step 1: Bootstrap RDF 1.2 vocabulary (rdf:reifies, rdfs:Proposition)
RDF_12_VOCAB_INIT ();

-- Step 2: Load Turtle 1.2 content with reifiers and annotations
ttlp ('
@prefix ex:  <http://example.org/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:alice ex:knows ex:bob {| dct:created "2026-05-22"^^xsd:date |} .
', '', 'http://example.org/g1');

-- Step 3: SPARQL query that pulls the annotation back out
SPARQL
PREFIX ex:   <http://example.org/>
PREFIX rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dct:  <http://purl.org/dc/terms/>
SELECT ?r ?createdOn
FROM <http://example.org/g1>
WHERE {
  ?r rdf:reifies <<( ex:alice ex:knows ex:bob )>> ;
     dct:created ?createdOn .
};
```

---

## Notable Validation Rules Enforced

- **Blank node forbidden** as a triple-term predicate.
- **Triple terms cannot be used as a triple subject** in source documents —
  they appear in object position only.
- **`BIND` permits only bare triple terms** `<<( s p o )>>`; reified or
  asserted forms (`<< s p o >>`, `<<{ s p o }>>`) are rejected.
- **`VALUES` rejects literal or nested-triple-term subjects**, and any blank
  node inside triple terms.
- **Duplicate variable in `VALUES` header** is now rejected.
- A **bare triple term** `<<( s p o )>>` cannot stand as a top-level
  standalone statement — it must be the object of an outer triple.

### Examples of rejected input

```sparql
# Rejected: triple term as subject
PREFIX ex: <http://example.org/>
SELECT * WHERE { <<( ex:a ex:b ex:c )>> ex:p ?o . }

# Rejected: reified form inside BIND
PREFIX ex: <http://example.org/>
SELECT ?x WHERE { BIND (<< ex:a ex:b ex:c >> AS ?x) }

# Rejected: blank node inside a triple term inside VALUES
PREFIX ex: <http://example.org/>
SELECT * WHERE {
  VALUES ?tt { <<( _:b ex:p ex:o )>> }
  ?s ?p ?tt .
}

# Rejected: duplicate variable in VALUES header
PREFIX ex: <http://example.org/>
SELECT * WHERE { VALUES (?a ?a) { (ex:x ex:y) } }
```

## References

- RDF 1.2 Concepts: <https://www.w3.org/TR/rdf12-concepts/>
- RDF-star: <https://www.w3.org/2021/12/rdf-star.html>