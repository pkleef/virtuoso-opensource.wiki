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