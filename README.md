# TSON Conformance Test Suite

A language-agnostic collection of test vectors for validating TSON implementations against the
[TSON specification](https://tson.io). Each vector is a real `.tn` input document paired with a TSON
sidecar stating the expected outcome. Any implementation, in any language, runs this corpus by
reading the `.tn` file, running its own lexer/parser/resolver over it, and comparing against the
sidecar.

- **[RUNNER.md](RUNNER.md)** — normative: what a runner must do. Read this before writing one.
- **[`schemas/`](schemas)** — normative: the shape of a sidecar, one real TSON schema per layer.
  Every sidecar imports its own with `!!import`.
- **[COVERAGE.md](COVERAGE.md)** — generated: what the corpus currently covers, and so what it does not.

This file is neither. It explains why the corpus is shaped the way it is.

**`.tn`, not `.tn1`:** the spec reserves `.tn1` as a positive stability claim for the eventual, frozen
"TSON version 1" release — not yet reached, since the spec itself is still a pre-release, 2026-revision-
series draft. [TSON-DATA] §7.1 states the rule: `.tn` "makes no stability claim: it is the extension of
the 2026 revision series", while `.tn1` "MUST NOT be used before that release". This suite's own vectors
use `.tn` for as long as that remains true.

## Spec revision, and how to consume this repo

The corpus states what **one** spec revision settles. `REVISION` names it — currently `33` — and the
repository is tagged per revision (`rev-33`, `rev-34`, …) at the last commit that targets it. A vector
encodes a revision's behaviour, so a revision bump can legitimately move a vector's expected outcome;
that is a corpus change, not a regression in whoever was passing before.

**Consume this repo at a pinned commit, never at a branch.** An implementation that tracks `main` goes
red when a vector is added upstream, with no change of its own — which has already happened to a
consumer here. Pinning makes the bump a deliberate commit: fetch the corpus at a fixed SHA, and move
the pin when you are ready to answer whatever it now asks. Both current implementations do this with a
small `scripts/fetch-references.sh`.

## Layout

```
tests/
  class1/                      the data-format processor ([TSON-DATA] §1.5)
    lexer/{valid,invalid}/                 §7.1, §7.2, §7.3
    parser/{valid,invalid,schema-document}/  §2, §3, §7.4, §7.5
    resolver/valid/                        §4
    vocabulary/valid/                      §5.5
    reader/{valid,invalid}/                §2.5, §2.6, §2.8, §2.9
    identity/{valid,invalid}/              §2.2.1
  class2/                      the schema-aware processor ([TSON-SCHEMA] §1.3)
schemas/                       one sidecar schema per layer
  fixtures/                    schemas the link layer's vectors import
```

Top-level grouping is by **conformance class**, because the spec defines exactly two and an
implementation claims one: a Class 1 processor runs `class1/` and skips `class2/` without having to
know which layers happen to be Part 2.

Below that, grouping is by **processing layer**. The layers are *not* [TSON-DATA] §8.1's four error
categories, and an earlier revision of this file wrongly said they were. §8.1's categories are
`lexer`/`parser`/`resolver`/`validation`; the layers are stages of a pipeline. They cross: the reader
and identity layers raise `resolver` errors, and `class2/validate` raises `parser`, `resolver` and
`validation` ones. That is why every error vector writes its category out rather than leaving it to be
inferred from a directory.

`resolver` has no `invalid/` bucket: base type resolution (§4) never rejects a token, it always
resolves to *something* — worst case, string.

### The vocabulary layer

A built-in annotation names the type a library declares under that name (§5.1): the kernel's, or a data-format
library's. The corpus states the kernel's names and none of the libraries': the value forms of
`!uuid`, `!date`, `!hostname`, `!int32` and the rest are each library's own rules, tested where the format is
implemented, and so is how each implementation's module adapts that library to TSON. What the layer holds is
the kernel's own names, which belong to no library: today `!text`, which reads a token as its text whatever
base type resolution would make of it.

### The reader layer

The other layers stop below the readers. §1.2 leaves a set of rules to no tier at all: the token stream
and the structural parser both decline to dedupe fields or keys, resolve an empty brace, or interpret
token text. So §2.5's unique field names, §2.6's key identity, §2.8's empty brace and §2.9's
absent-key restriction have nowhere else to be tested from outside an implementation — a
`parser/invalid/` vector cannot fail on `{ a: 1  a: 2 }`, because the parser accepts it by design.

This is the layer where a Class 1 document gets its verdict, and the first that can. §2.6's own
"a processor that decodes values compares decoded values" is the clearest case: `{ 0xFF => 1  255 => 2 }`
has two textually distinct keys and one decoded one, so only a reader can see the duplicate.

An `error` vector here states `category: resolver`, and its subject **must parse** — that is what makes
it a reader-layer vector rather than a parser-layer one, and `RUNNER.md` requires a runner to check it.

### The identity layer

[TSON-DATA] §2.2.1's canonical identity is how a schema is named, and every processor computes it: a
reference must name the same identity at every implementation, or a document resolves at one and not at
another. An identity vector's subject is a header and an empty body. Its first directive is either
`!!id`, a document's own name, or `!!import`, a reference to another, and both are read alike: as a schema
reference, which may name its identity in any spelling of it: a host's other label form or ASCII case, an
IPv6 address uncompressed, or a path in its URI spelling. A schema reference is an IRI reference,
constrained: `http` or `https` with a host, or an absolute path written bare or after `file:`, with no
userinfo, port or fragment, and no query but one `sha256=` pin of 64 lowercase hex digits. A `valid` vector
states the canonical identity: the host's canonical text plus the path, with no scheme and no query. An
`error` vector states `category: resolver`, for a reference that is no schema reference.

The host is IDNA2008's, so whether a name beyond US-ASCII is valid depends on the Unicode version. Every
vector here uses characters that Unicode 12.0 already assigned, so its verdict is the same at every later
version.

### The Class 2 layers

A Class 2 processor resolves a schema, links it, and validates data against it, and the three layers are
those three answers.

**`schema/` needs no invented expectation format.** [TSON-SCHEMA] §1.3 makes producing a resolved schema
value a MUST and §8 fixes its serialization, so a valid vector's subject is a schema document and its
expected side is the resolved output that document denotes, written in the spec's own §8 form. A runner
reads that output with its own reader, under the subject's imports, before comparing, which makes the
expected side validated data rather than a transcript of whoever wrote it.

The expected side is carried as a multi-line token rather than modelled field by field. Modelling it
would restate meta.tn inside a sidecar schema and leave two statements of one shape to drift; a
multi-line token escapes nothing, so this stays inside the conservative subset RUNNER.md rule 2 states.

**A parametric record's resolved output is an ordinary record**, so a `schema/` subject may declare
one and state it. A parametric record (§5.10) is a `!meta.record` carrying `parameters`, read against
`record`'s own vocabulary as any record is, each parameter written where it stands as its name, a
reference value looked up in the record's `parameters` before the namespace. Read back, it binds the
value the resolver built, so the two sides compare as values like any other entry. A declaration naming
an application of one is the closed `!meta.record`, without `parameters`, stating on its key the
application it closes as `@meta.application`; a construction (`set<text>`, `meta.ref<order>`) states its
constructor and carries none.

**A type written at a slot stays there.** Sugar or an applied constructor at a type slot (`tags: [text]`,
`set<text>`) resolves in place to the construction it denotes, held in the untagged wrapper
`meta.type_inline`: `type: { of: !meta.array { element_type: text } }`. Nothing is added to the schema
for it, so the expected side holds only the entries the subject declares, and the two sides compare as
written.

**`link/` states individual facts** about the linked namespace rather than a whole document: what
§2.2.3's import closure binds, what §5.4 derives for a choice, what §8.2's `subtypes` index holds,
which type names a reference over a constructor admits, derived at link and never written.
Linking derives a handful of things and merges a namespace, and a vector exercising one of them should
not have to write out every entry of the libraries it imports to say so.

**A Class 2 vector needs the kernel alone.** What a data-format library declares, which facet values its
constructors find coherent, which way a facet may move under refinement and what a facet makes its reader refuse are
that library's own rules, tested where the library is implemented, as its value forms are (the vocabulary layer). The
mechanisms those rules ride on, import closures, field groups, member sets, folded names and choice disjointness, are
stated here over the kernel's own types. The exceptions are the vectors about core.tn and policy.tn themselves.

**`validate/` is where §8.1's `validation` category finally has vectors** — it is "reserved for data
checked against a successfully loaded schema", which is exactly what a subject here is. The expected side
of a failure is the neutral half of a diagnostic and only that: the category, and the RFC 6901 pointer
into the *data*. Never a message, never a position, and never a schema pointer — where in a schema a
constraint is written is an implementation's choice of route, and two conforming processors legitimately
name different ones.

### The fifth outcome

`reader/refused/`, `class2/schema/refused/` and `class2/validate/refused/` are the buckets that are not a
verdict on the document. §8.2's name-hygiene
mechanisms — skeleton distinctness, `Identifier_Status`, and the restriction level — refuse a document
*without making it invalid*, and §8.1 gives that its own outcome, which MUST NOT be reported in any of
the four error categories.

The reason is that none of them can be validity. Each reads data the Unicode Consortium declines to
freeze (`confusables.txt`, `IdentifierStatus.txt`, the script tables), so a verdict can change under a
routine UCD refresh, and a content-addressed document must mean the same thing forever. Skeleton
distinctness has a second disqualification: it does not compose across `!!import`, and it has pure-ASCII
false positives — `comer` and `corner` share a skeleton through `m → rn`, which this corpus carries as a
vector precisely because it is the argument. A sound basis for a default; an unsound one for a rule.

[TSON-SCHEMA] §11.4 supplies the schema layer's scopes — the members of one enum, the field names of one
record definition with its groups' member labels, the declared names of one schema, and the merged
namespace at `!!import` — and `class2/schema/refused/` is where those are stated. It carries the positions
an implementation is most likely to miss: an enum member and a group's member labels reach a schema through
a constructor's own vocabulary rather than through a declaration, so a processor that applies a mechanism
where a name is *read* rather than where a scope is *walked* can pass every other vector and fail those.

`class2/validate/refused/` states the scopes that are data rather than schema: the keys of a map whose key
type is an identifier family, and the elements of an array whose elements are unique (a set, or any array stating
`unique_items`) and whose element type is one, which §11.4 adds beside the four. A value of such a type is a name, so the per-name mechanisms reach it as they reach a field name, and the
map's keys and the set's elements are each a set skeleton distinctness runs over; an array, which admits
repetition, is not. Its look-alike vectors use two names that are each single-script, since a mixed-script
name is refused by the restriction level before skeleton distinctness has a pair to compare.

So a `refused` sidecar names the mechanism and the **UTS #39 data version** it was computed against.
§8.2 says two conforming implementations may legitimately disagree and that the version is the only
thing that explains it — which makes the version a runner's fourth legitimate skip ground, and the
only one that is about the vector rather than the implementation's conformance class.

`<slug>` is a short, stable, descriptive name (`escape-basic`, `lone-high-surrogate`). Slugs are
**not** derived from spec section numbers, so a future revision renumbering a section never forces a
rename; the section reference lives in the sidecar, where it is metadata rather than an identifier.

## Why the input document is always a standalone `.tn` file

Test inputs are never embedded as escaped strings inside another format. Several things this corpus
needs to test only exist as raw bytes: a leading byte-order mark, literal NEL/LS/PS characters,
un-normalized (non-NFC) Unicode, mismatched surrogate byte sequences. Embedding those inside a
sidecar string would require them to survive a round trip through the sidecar format's own escaping —
which is the mechanism under test, and would make the fixture ambiguous about what is really being
exercised. A raw `.tn` file removes that ambiguity: what the implementation reads is exactly what is
on disk. RUNNER.md turns this into an obligation on the runner.

## Why the sidecar is itself TSON

The natural choice for a TSON project, and it dogfoods the format: every sidecar is parsed by the
implementation under test, so a broken parser fails loudly rather than quietly agreeing with itself.
The circularity is the point.

It also means the sidecars are held to their own schemas. `schemas/<layer>-sidecar.tn` is a real TSON
schema importing the kernel, meta.tn, and `sidecar-common.tn`, and each layer's sidecars import it with
`!!import`. Each is one **field group** ([TSON-SCHEMA] §5.11) over the layer's outcomes, so exactly
one of `valid`/`error`/`schema-document` is present and the member label *is* the outcome — there is
no separate `outcome` field that could disagree with the payload beside it. `valid` cannot omit what
it exists to carry, and `error` cannot carry it. The parser layer's `core_value` is a group over the
seven core-value kinds for the same reason: a token carries `form` and `text` and cannot carry a
record's `fields`.

**Validation runs in the implementations, not here.** Each runner reads every sidecar against its
declared schema as part of running the corpus, which is where a real TSON implementation already is.
This repo's own CI checks only what a schema cannot see — pairing, placement, and that a sidecar imports
the schema and carries the identity its own path implies (`scripts/check_vectors.py`) — deliberately, so that a
corpus meant to be implementation-neutral does not take one of the implementations under test as a
dependency of its own build.

## Every subject is a whole document

A subject that needs a real schema imports it in its own header, by the schema's full identity, and is
classified by its own root: tagged `!schema`, it is a schema document; otherwise it is data. Nothing is
spliced in by a runner and nothing in a sidecar names a schema for the subject, so what a processor reads is
exactly what is on disk — the same reason the subject is a standalone file at all.

The cost is that the bundled schemas' identities carry the spec revision, so a revision bump rewrites them in every
subject that imports one, as it rewrites them in the fixtures. meta.tn is the kernel; numeric.tn, binary.tn,
temporal.tn, net.tn, uuid.tn and http.tn are the data-format libraries and docs.tn the documentation annotations,
each importing the kernel alone; and core.tn imports all of them but temporal.tn and declares nothing. A schema
document names the kernel's names alone and imports meta.tn, so what a vector depends on is in its own header; only
the vectors about core.tn and policy.tn import a bundled schema beyond it (RUNNER.md states the rule). Each bundled
schema keeps its root to the vocabulary an author writes and its machinery under a nested map of its own name, `meta`
(open), `numeric`, `binary`, `temporal`, `net` or `http`, but uuid.tn, which declares no map, its constructor being
at its root beside `uuid`, and docs.tn, which has no machinery:

| Bundled schema | Current identity                        |
|----------------|-----------------------------------------|
| `meta.tn`      | `https://tson.io/2027/41/m/meta.tn`     |
| `numeric.tn`   | `https://tson.io/2027/41/m/numeric.tn`  |
| `binary.tn`    | `https://tson.io/2027/41/m/binary.tn`   |
| `temporal.tn`  | `https://tson.io/2027/41/m/temporal.tn` |
| `net.tn`       | `https://tson.io/2027/41/m/net.tn`      |
| `uuid.tn`      | `https://tson.io/2027/41/m/uuid.tn`     |
| `http.tn`      | `https://tson.io/2027/41/m/http.tn`     |
| `docs.tn`      | `https://tson.io/2027/41/m/docs.tn`     |
| `core.tn`      | `https://tson.io/2027/41/m/core.tn`     |

The corpus's own schemas are named by their path under `schemas/` — so `fixtures/link-money.tn` is
`https://tson.io/test-suite/schemas/fixtures/link-money.tn` — which is what lets the corpus grow a fixture
without every runner editing a constant to keep up.

## Two things the sidecars deliberately do not pin

**Host representation.** The resolver layer's `base-value` is *identification only* — which of §7.6's
four number-grammar forms a token matched, and its components — never a bound host numeric type. §4.3
leaves that binding an implementation concern. The vocabulary layer's `value` follows the same rule
for the same reason (§5.2 requires the parsed value's information content to be preserved and leaves
the concrete host type implementation-defined): it states the value's text, which is all a kernel
atom's value is. See [`schemas/vocabulary-sidecar.tn`](schemas/vocabulary-sidecar.tn).

**Error position.** Sidecars carry no line, column, or byte offset. Implementations legitimately fail
at different points depending on how far they look ahead before giving up. What is normative is that
an error of the stated category occurs; §8.1's MUST is that a processor *report* a position, not that
two processors agree on one.

## Checking the corpus

```
python3 scripts/check_vectors.py    # pairing, placement, declared schema and identity
python3 scripts/coverage.py         # regenerate COVERAGE.md
```

Both are stdlib-only and run in CI on every push and PR.

## Related

- [ltr8-io-tson-java](https://github.com/litterat/ltr8-io-tson-java) — the reference implementation,
  which this corpus was seeded from and is cross-checked against.
- [ltr8-io-tson-typescript](https://github.com/litterat/ltr8-io-tson-typescript) — the TypeScript port.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
