# Frakt AI revision 17 · API and REST reference

<a id="home"></a>

Connect to Frakt Studio, import evidence and trace a conclusion back to the records that support it.

**27 domain operations** · **4 Studio routes** · **2 health probes** · **68 data models**

Ubuntu 24.04 / Python 3.12 / Lean 4.19 / ArangoDB 3.12.15  
Developer handbook · December 2026 · OpenAPI 3.1

[First request](#start) · [Endpoint directory](#directory) · [Errors and retries](#errors) · [Answer graphs](#graphs) · [Model dictionary](#models)

<a id="directory"></a>

## Endpoint directory

[First request](#start) · [Request contract](#wire) · [Errors and retries](#errors) · [Resource limits](#limits) · [Document workflow](#passages) · [Structured import](#records) · [Source formats](#formats) · [Proof workflow](#reason) · [Answer graphs](#graphs) · [Client libraries](#clients)

### Health

| Method and endpoint | Purpose | Effect |
| --- | --- | --- |
| GET [/health/live](#health-live) | Check API liveness | Public |
| GET [/health/ready](#health-ready) | Check database readiness | Public |

### Documents and snapshots

| Method and endpoint | Purpose | Effect |
| --- | --- | --- |
| POST [/v1/document.extract](#document-extract) | Extract plain text from one file | Compute |
| POST [/v1/document.encode](#document-encode) | Encode one passage as a snapshot command | Compute |
| POST [/v1/snapshot.commit](#snapshot-commit) | Publish a complete workspace version | Write |
| POST [/v1/snapshot.read](#snapshot-read) | Read a pinned snapshot or the current head | Read |
| POST [/v1/message.evaluate](#message-evaluate) | Evaluate a stored request at a fixed version | Read |

### Search and inference

| Method and endpoint | Purpose | Effect |
| --- | --- | --- |
| POST [/studio/search](#studio-search) | Search saved passages | Read |
| POST [/studio/ingest](#studio-ingest) | Import records and edges | Write by default |
| POST [/studio/infer](#studio-infer) | Infer over Pattern Frakts | Optional write |
| POST [/studio/proof](#studio-proof) | Replay a saved proof | Read |

### Patterns and geometry

| Method and endpoint | Purpose | Effect |
| --- | --- | --- |
| POST [/v1/pattern.validate](#pattern-validate) | Validate a Pattern Frakt | Compute |
| POST [/v1/ifs.evaluate](#ifs-evaluate) | Evaluate an IFS address | Compute |
| POST [/v1/ifs.orbit](#ifs-orbit) | Expand a finite IFS orbit | Compute |
| POST [/v1/morphism.check](#morphism-check) | Check a vertex morphism | Compute |
| POST [/v1/morphism.compose](#morphism-compose) | Compose two checked morphisms | Compute |
| POST [/v1/graph.distance](#graph-distance) | Bound the distance between seed graphs | Compute |
| POST [/v1/quotient.lift](#quotient-lift) | Lift a class path to a directed walk | Compute |

[Continue to algebra, decisions and control →](#domain)

<a id="domain"></a>

## Domain operations

### Algebra

| Method and endpoint | Purpose | Effect |
| --- | --- | --- |
| POST [/v1/dual.product](#dual-product) | Multiply dual labels | Compute |
| POST [/v1/clifford.product](#clifford-product) | Multiply Clifford elements | Compute |
| POST [/v1/stage.product](#stage-product) | Multiply stage elements | Compute |
| POST [/v1/algebra.check](#algebra-check) | Check a multiplication table | Compute |

### Reasoning and decisions

| Method and endpoint | Purpose | Effect |
| --- | --- | --- |
| POST [/v1/horn.close](#horn-close) | Close a signed Horn rule set | Compute |
| POST [/v1/belief.update](#belief-update) | Update a belief from observation and feedback | Compute |
| POST [/v1/safety.viable](#safety-viable) | Find the safe states of a fixed policy | Compute |
| POST [/v1/plan.choose](#plan-choose) | Choose a finite-horizon policy | Compute |
| POST [/v1/risk.select](#risk-select) | Measure coverage and conditional loss | Compute |
| POST [/v1/policy.check](#policy-check) | Combine verifier judgments | Compute |

### Models and control

| Method and endpoint | Purpose | Effect |
| --- | --- | --- |
| POST [/v1/anchor.predict](#anchor-predict) | Look up labels in a supplied partition | Compute |
| POST [/v1/control.invariant](#control-invariant) | Find a controlled invariant and its policy | Compute |
| POST [/v1/trace.law](#trace-law) | Compute a binary history distribution | Compute |
| POST [/v1/causal.solve](#causal-solve) | Solve a binary structural system | Compute |
| POST [/v1/model.compare](#model-compare) | Compare two sets of predictions | Compute |

> All application POSTs require a token. Writes are limited to snapshot.commit, studio/ingest and the save option in studio/infer. Compute operations use no Frakt database. Follow a model name to its [field definition](#models).

<a id="start"></a>

## Get a result without writing data

Frakt Studio serves an HTTP API backed by Python and Lean. Start with a readiness check, then multiply two dual labels. This calculation tests authentication, exact arithmetic and the request format without creating any records.

### 01 Choose the origin

| Address | Use |
| --- | --- |
| `http://127.0.0.1:8088` | Default API and React origin on Ubuntu. Run `fraktctl status` for the actual port. |
| `http://192.168.0.102:8080` | Configured LAN origin. Use only on a trusted network. HTTP carries the bearer token in clear text. |
| GET /docs · /redoc | Built-in interactive and reference pages for the domain catalog. The Studio UI is at `/`. |
| GET /openapi.json | Generated by FastAPI for 27 domain paths. The expanded companion also includes four Studio routes and two health checks. |

### 02 Connect in Bash on Ubuntu

**Bash**

```bash
set +x
BASE=http://127.0.0.1:8088
curl --noproxy '*' -sS "$BASE/health/ready"

# Run locally as the installation owner
FRAKT_API_TOKEN="$("$HOME/.local/share/frakt-ai/fraktctl" token)"
export FRAKT_API_TOKEN
```

Expect `{"status":"ready","backend":"arangodb","kernel":"lean"}`. The command captures the application token locally. On another device, supply the same token privately and set BASE to the LAN origin.

### 03 Multiply ε by ε

**Bash**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary '{"labels":[[["0","1"],["1","1"]],[["0","1"],["1","1"]]]}' \
  "$BASE/v1/dual.product" 
```

**HTTP 200**

```json
{"status":"ok","data":[["0","1"],["0","1"]]}
```

Both coefficients are zero because ε² = 0. Run `unset FRAKT_API_TOKEN` when finished. Keep shell tracing off. Never put secrets into a URL, saved collection, screenshot or example file.

[Back to top](#home)

<a id="wire"></a>

## Send exact values and read the envelope

Authentication is required for all 31 application POST routes. Pass exactly `Authorization: Bearer <token>`. The same token has access to all workspaces. Use the application credential, never an ArangoDB password. Both health routes are public.

### Send just the body

`POST /v1/causal.solve  ·  application/json`

```json
{"do": [[0, 1]], "equations": [[0, 0, 1, 1], [0, 1, 0, 1]], "variables": 2}
```

The HTTP path identifies the operation. The `{"op":…,"body":…}` envelope belongs to the Lean executable and CLI request files. Sending that envelope over HTTP adds unexpected keys.

| Input | Rules |
| --- | --- |
| Domain JSON | UTF-8 object, Content-Type application/json. Exact keys are enforced. No duplicate names, fractional JSON numbers, exponents, NaN, Infinity or negative zero. An integer token has at most 12 characters counting its sign. |
| Rational | Use a pair of decimal strings such as `["-2","3"]`. The denominator is positive. Reduce to lowest terms. Use `["0","1"]` for zero. No plus sign, negative zero or leading zeros. Each input string has at most 32 characters. |
| Dimensions and IDs | Use integers for array indices, counts and flags specified as numbers. Indices start at zero. Versions and passage numbers start at one. Workspace and stable record names use 1–32 ASCII letters, digits or hyphens. |
| Binary body | Send raw bytes as application/octet-stream to document.extract or studio/ingest. URL-encode the basename. Never wrap the body in multipart or base64. |
| Responses | HTTP 200 on an authenticated operation carries status "ok" and data. The data can be an array or an object. A negative mathematical result can still be an HTTP success. Health checks have their own response shapes. |

### Exact arithmetic in Python

**Python**

```python
from fractions import Fraction
value = Fraction(-2, 3)
wire = [str(value.numerator), str(value.denominator)]
assert Fraction(int(wire[0]), int(wire[1])) == value
```

> A computed rational may exceed the digit limit for a new request. Preserve it exactly. The schema describes structure. Lean also checks arithmetic, dimensions, variable dependencies and graph invariants.

[Back to top](#home)

<a id="errors"></a>

## Decide what can be retried

Inspect both the HTTP code and the top-level status. Rejections normally include `data` as null, a short reason, or the current head version. Network failures and unrelated framework errors may lack this envelope.

| HTTP and status | Action |
| --- | --- |
| 400 · invalid_json | Check UTF-8, duplicate keys and JSON number syntax. Studio inference and proof use 422 for malformed JSON. |
| 401 · unauthorized | Check token and literal Bearer prefix. The application authenticates before reading a protected body. |
| 404 · not_found | Check the workspace, version or saved proof receipt. Unknown URL paths may instead reach the static UI handler. |
| 409 · conflict | Read the current head. Reconcile the full record list, then choose a new requestId for the new command. |
| 409 · role_conflict | Keep all existing stable names and their previous roles in the next version. |
| 409 · idempotency_conflict | This workspace and request ID already identify another command. Inspect the earlier receipt or import before proceeding. |
| 413 · too_large | Reduce the body, split uploads or narrow graph traversal. A Lean input budget failure in Studio may also return 422. |
| 415 · content_type | Send JSON or raw bytes as indicated by the endpoint. |
| 422 · invalid | Check fields, bounds, shape and the semantic constraints. Correct the request before retrying. |
| 422 · invalid_name / extraction_error | Check the basename, format, password protection, parser limits and available OCR resources. |
| 503 · unavailable | Check /health/ready. Retry reads with bounded backoff. Investigate repeated manifest or citation errors. |
| 503 · indeterminate | A write may have committed. Retry a snapshot with exactly the same ID, record order and body. For a structured import replay the same bytes, offset and settings. |

**Example of a stale write · HTTP 409**

```json
{"status":"conflict","data":2}
```

> A timeout is not proof that the server rolled back. For saved inferences, changing evidence can change the receipt. Treat unknown outcomes as pending until you reconcile them.

[Back to top](#home)

<a id="limits"></a>

## Plan batch sizes and deadlines

| Operation | Request and execution budget |
| --- | --- |
| 26 JSON operations under /v1 | 1,048,576 bytes for the raw body and again for the compact internal op/body envelope plus newline. Each Lean process has a 45-second deadline. |
| document.extract | 32 MiB input, 4 million extracted characters. Two extraction slots. The parser worker has 100 seconds. |
| studio/search | 8,192 bytes, question up to 600 characters. Two search slots. Scan deadline of 120 seconds after parsing the request. |
| studio/ingest | 8 MiB raw, 32 MiB expanded for a single gzip member. Up to 2,000 records. One import slot. Batch size 1–50, default 10. |
| studio/infer and studio/proof | 65,536 bytes. The knowledge routes including ingest have an overall 170-second deadline. Each Lean command is capped at 1 MiB and 50 seconds. |
| Concurrency | Four shared worker permits for domain JSON, Studio and readiness within the API process. Queuing and transport overhead can extend perceived latency. |

### What persists

Lean writes durable Frakt data only to ArangoDB. Snapshots use heads, frakts, links, events, receipts and outbox. Structured ingestion adds sources, pattern_frakts, pattern_matches and provenance. Saved deductions use inference_rules, inference_results, proof_certificates and derivations.

The frakt_patterns ArangoSearch view locates scoped entity labels. It is distinct from the full passage scan used for automatic Q&A. A logical graph name selects a namespace within the application database.

> The service has no public SQL or AQL passthrough, token-creation endpoint, arbitrary URL importer or delete route. Database drivers, remote credentials, file enumeration and local checkpoints belong to the client.

### Choose a client timeout

The Python SDK defaults to 120 seconds. For large searches and graph operations, choose a longer timeout such as 200 seconds and allow for queuing. Cancelled requests may leave earlier committed rows intact.

[Back to top](#home)

<a id="passages"></a>

## From a file to a verifiable answer

For a local file, call `api.document_extract("note.txt", raw_bytes)`. Split its text into passages of at most 12,000 Unicode characters. Use a separate workspace per part and retain each receipt. Encoding creates a proposed command. Only committing that command publishes a snapshot.

### Test workflow · writes one version

**Python 3.12 · run in the installed app directory**

```python
from clients import Frakt

api = Frakt(timeout=200)
cmd = api.document_encode({
    "workspace": "manual-note-1", "name": "note.txt",
    "text": "The observatory opens on Friday.",
    "part": 1, "parts": 1, "dimension": 3
})
receipt = api.snapshot_commit(cmd)  # Writes one snapshot
pin = {k: receipt[k] for k in ("workspace", "version")}
result = api.message_evaluate(dict(pin, message="request", block=0))
assert result["result"]["block"] == 0
found = api.search_documents("Observatory opens")
for hit in found["hits"]:
    version = api.snapshot_read({
        "workspace": hit["workspace"], "version": hit["version"]
    })
    source = next(r for r in version["records"]
                  if r["name"] == hit["record"])
    assert hit["text"] in source["envelope"]["payload"]["text"]
```

The excerpt is a verbatim sentence or line. Follow the version returned by search even if another version has since become the head. In the answer graph, matches links question to answer, quotes links answer to passage, and source and target connect that passage to its Frakts.

### How automatic Q&A selects passages

The reader streams latest eligible messaging records of kind passage. It checks the head, event and endpoint links. The matcher folds case and accents, removes common English and Portuguese question words and deduplicates terms. At least 65% of the retained terms, rounded up, must match in a sentence.

An ordered phrase or exact token sequence can improve rank. For a single search term of at least three characters a fragment of a token of at least 64 characters can also match. The response contains up to three distinct excerpts. Empty hits do not imply an empty database.

> A passage is evidence for what a source says. Import explicit records or edges to make a relation available for graph inference.

[Back to top](#home)

<a id="records"></a>

## Preview, commit and resume a graph

Use these two UTF-8 lines as family.jsonl. The sample file in the developer kit ends with a newline. Changing even that newline changes its checkpoint.

**family.jsonl**

```text
{"_id":"kin/a","_from":"people/ada","label":"parent","_to":"people/ben"}
{"_id":"kin/b","_from":"people/ben","label":"parent","_to":"people/cora"}
```

**Python 3.12 · preview followed by two writes**

```python
from pathlib import Path
from clients import Frakt

api = Frakt(timeout=200)
raw = Path("family.jsonl").read_bytes()
options = dict(collection="family", dimension=3)
p = api.ingest_source("family.jsonl", raw, preview=True, **options)
assert (p["total"], p["facts"]) == (2, 2)

# Only run the following loop on a test graph. It commits records.
offset = 0
while offset < p["total"]:
    result = api.ingest_source("family.jsonl", raw, **options,
        batch=1, start=offset, checkpoint=p["checkpoint"])
    assert result["checkpoint"] == p["checkpoint"]
    assert offset < result["next"] <= p["total"]
    offset = result["next"]
```

The server validates the entire source for every call. Keep the original bytes, filename, format, collection and dimension unchanged. Persist the last acknowledged offset and checkpoint privately. If a response is lost, retry that offset. Already committed rows are counted as duplicates.

> Keep imported kg- workspaces at version 1. Advancing a head with snapshot.commit excludes its assertions from inference. A changed row can add new evidence without removing earlier facts. Use a new collection to isolate a replacement dataset.

| What to check | Interpretation |
| --- | --- |
| total and facts | Totals for the entire request source. A preview shows at most three sample rows and three facts per row. |
| inserted and duplicates | Counts in this batch only. For a commit their sum equals the advance in next. |
| pins | Workspace and version for processed rows, including duplicates. Preserve them for later source inspection. |
| next and checkpoint | A zero-based continuation offset plus an input fingerprint. Complete when next equals total. A preview never advances the offset. |

[Back to top](#home)

<a id="formats"></a>

## Choose the correct ingestion path

| Format or adapter | Input contract |
| --- | --- |
| json, jsonl, dump | Object, array of objects, array with a header row, completed AQL result or line-delimited objects. Text dump records can use insert marker 2300. Deletion markers and incomplete cursors are rejected. |
| csv, tsv | Header row followed by matching columns. Use unique nonempty names. |
| xml, graphml, geojson, nt | XML records, graph vertices and edges, GeoJSON features, or N-Triples. An undirected GraphML edge projects both directions. |
| auto and aliases | Suffix detection strips .gz. A .data.json file selects dump. ndjson and jsonlines select jsonl. aql, jsonld and json-ld select json. geo.json, ntriples and n-triples are explicit aliases. |
| Documents | Use document.extract on individual files including supported PDFs, Office documents and scans. A document is not a structured upload. |
| Client import-source | Client adapters cover databases, named ArangoDB graphs, archives, web feeds, YAML, RDF, Excel, Parquet and Arrow. They run at the data source and submit normalized bytes to the service. |

### Identity and edges

Record identity uses _id first, then a collection-qualified _key, then @id or id. A row without any ID gets a content-derived ID that includes its position. Keep identifiers unique within one input. Scoped labels distinguish graphs and dimensions.

Use _from and _to with label, relation, predicate or type, defaulting to linked. Alternatives are subject/predicate/object or source/target plus a relation field. Eligible scalar attributes and arrays can also create facts. The text field is searchable and is excluded from automatic scalar fact projection.

> Structured input must be UTF-8. Each record supports up to 12,000 characters of projected text, 64 distinct facts and nesting depth 24. Each term is at most 256 characters. Source numbers preserve lexical spelling. Split larger inputs on record boundaries.

**Installed CLI · preview only**

```bash
"$HOME/.local/share/frakt-ai/fraktctl" client import-source file ./family.jsonl --collection family --preview
```

[Back to top](#home)

<a id="reason"></a>

## Trace a deduction back to two assertions

Run this after committing family.jsonl in an isolated family graph. Ada is a parent of Ben and Ben is a parent of Cora. The supplied rule supports the grandparent conclusion. Removing the rule leaves the two assertions and no such deduction.

**Python 3.12 · read first, then save and replay**

```python
from clients import Frakt

api = Frakt(timeout=200)
query = {
    "collection": "family", "dimension": 3, "depth": 2,
    "subject": "people/ada", "predicate": "grandparent",
    "object": "people/cora",
    "rules": [["parent", "parent", "grandparent"]]
}
result = api.infer(query)
edges = {e["id"]: e for e in result["graph"]["edges"]}
assert result["answers"], "Check the import, collection and dimension"
answer = edges[result["answers"][0]]
assert answer["kind"] == "deduction"
evidence = [edges[n]["citations"] for n in answer["premises"]]
assert all(evidence)

# Optional write. The returned receipt is scoped to this database.
receipt = api.infer(dict(query, save=True))["saved"]
assert receipt
replay = api.proof(receipt)
assert replay["closureReplayed"] and replay["currentMatch"]
```

Depth limits both outgoing traversal and derivation length. Rules join matching entities on ordered edges. A predicate filter also admits the relations named by the rules and looks at both signs. The object filter selects final answers.

An asserted edge carries citations with a version pin. A deduction points to its premises, rule and derivation round. Resolve each premise by its signed ID. Multiple paths can support the same triple. The returned witness records one derivation.

> Both signs can coexist. Check support before accepting a claim. The geometric address is a finite IFS probe. Entity identity depends on the full scoped label. The proof establishes a conditional deduction, not the truth of an external source.

[Back to top](#home)

<a id="graphs"></a>

## Read the evidence behind an answer

Both Studio responses include a graph. The first links an excerpt to its source. The second explains how a rule combines two facts. These diagrams use the example responses in the developer kit.

### 01 Follow a citation in /studio/search

A question matches an answer that quotes a passage. Its source is the document and its target is the reader.

```mermaid
flowchart TD
    Q["Question · Observatory opens"] -->|matches| A["Answer 1 · The observatory opens on Friday."]
    A -->|quotes| P["Passage · note.txt · part 1 of 1"]
    P -->|source| D["document · generative"]
    P -->|target| R["reader · agentic"]
```

Start with the question node. Follow matches to answer:0 and quotes to the passage. Use its workspace manual-note-1 and version 1 with snapshot.read. Find the messaging record named source and compare the excerpt with its payload text. The source and target links identify the two Frakts in the message.

### 02 Resolve a deduction in /studio/infer

Ada is a parent of Ben and Ben is a parent of Cora. The supplied rule derives a grandparent relation from Ada to Cora.

```mermaid
flowchart LR
    A["people/ada"] -->|parent · edge 0| B["people/ben"]
    B -->|parent · edge 1| C["people/cora"]
    A -.->|grandparent · edge 2| C
```

Edge 2 follows from edges 0 and 1 in round 1.

Here answers contains 2. Find the edge whose id is 2. Its premises are 0 and 1. The parent assertions cite kin/a and kin/b in family.jsonl. Use each citation’s workspace, version and record to read that assertion’s evidence. The grandparent rule was an explicit input.

> An assertion carries citations. A deduction carries premise IDs. Check the support field for conflicting evidence, then follow premises back to assertions. Keep analogy proposals separate from the answers.

[Back to top](#home)

<a id="clients"></a>

## Use the SDK, browser or command line

On the Ubuntu server, set the token as in First request and run Python from `$HOME/.local/share/frakt-ai/current/app`. The installed SDK connects only to loopback, uses FRAKT_PORT when supplied, bypasses proxies and refuses redirects. Supply a dictionary as body for the named JSON methods. They return data directly.

**Python · read the installed IFS example**

```python
import json
from pathlib import Path
from clients import Frakt, FraktError

body = json.loads(Path("examples/ifs.evaluate.json").read_text())["body"]
api = Frakt(timeout=200)
try:
    out = api.ifs_evaluate(body)  # body is a Python dictionary
except FraktError as err:
    print(err.op, err.code, err.status)
    raise
```

The same operation is available as `api.call("ifs.evaluate", body)`. For document extraction supply the basename and bytes separately. Agent.replay verifies a pinned message and its Lean result. Agent.submit writes a command and replays it. Agent.investigate runs a decision example. These workflows have no separate HTTP endpoints.

### Same-origin browser client

**JavaScript · use a token held in memory**

```javascript
async function ask(question, token) {
  const res = await fetch("/studio/search", {
    method: "POST", redirect: "error", cache: "no-store",
    credentials: "omit",
    headers: {
      "Authorization": "Bearer " + token,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({question})
  })
  const value = await res.json()
  if (!res.ok || value.status !== "ok") {
    throw new Error(value.status || String(res.status))
  }
  return value.data
}
```

In a browser module, import FraktClient from the bundled web/client.js and construct `const api = new FraktClient(token)`. Use the methods listed on each endpoint. For uploads pass a File. Keep the token out of browser storage, query parameters and exported graphs.

### Installed command line

**Bash · inspect and read**

```bash
ctl="$HOME/.local/share/frakt-ai/fraktctl"
"$ctl" client operations
"$ctl" client import-source --help
"$ctl" client search "Observatory opens"
```

> The CLI reads the local token privately. The client call subcommand accepts an op/body JSON file. The kit’s requests directory contains HTTP bodies, ready for direct REST use.

[Back to top](#home)

<a id="health-live"></a>

## `GET /health/live`

**Check API liveness** · Public

Checks whether the HTTP application responds. Suitable for a process liveness probe.

No authorization header

Send a GET request without a body.

### HTTP 200 / response

| Field | Shape |
| --- | --- |
| `status` | "live" |

HTTP 200 returns a single status field.

> No token, database access or Lean calculation. This probe cannot establish readiness.

### Examples

`GET /health/live`

```http
GET /health/live HTTP/1.1
Host: 127.0.0.1:8088
```

**Bash · set BASE first**

```bash
curl --noproxy '*' -sS "$BASE/health/live"
```

**HTTP 200 · example response**

```json
{"status": "live"}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="health-ready"></a>

## `GET /health/ready`

**Check database readiness** · Public

Runs the Lean snapshot reader against the reserved probe name `frakt-health`. The reader can return either a snapshot or a valid absence.

No authorization header

Send a GET request without a body.

### HTTP 200 / response

| Field | Shape |
| --- | --- |
| `status` | "ready" |
| `backend` | "arangodb" |
| `kernel` | "lean" |

HTTP 200 identifies ArangoDB and Lean. An HTTP 503 response uses `unavailable` for status and the same component names.

> The worker deadline is 15 seconds after admission. Readiness does not prove every document is intact or that writes will succeed.

### Examples

`GET /health/ready`

```http
GET /health/ready HTTP/1.1
Host: 127.0.0.1:8088
```

**Bash · set BASE first**

```bash
curl --noproxy '*' -sS "$BASE/health/ready"
```

**HTTP 200 · example response**

```json
{"status": "ready", "backend": "arangodb", "kernel": "lean"}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="document-extract"></a>

## `POST /v1/document.extract`

**Extract plain text from one file** · Compute

Send the original bytes with a URL-encoded basename in the name query parameter. The server runs a local parser without committing records. Accepted inputs include UTF-8 text, BOM-marked UTF-16/32, HTML, XML, EML, RTF, PDF, common Office and OpenDocument packages, EPUB and supported images. Legacy formats such as DOC, PPT and MSG use local Tika. PDF pages without embedded text and supported image frames use Tesseract.

**Bearer** · application/octet-stream / Python `document_extract` · JavaScript `documentExtract`

### Query parameters

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `name` | [FileName](#model-FileName) | URL-encoded basename. Include the extension when available. Send the file itself as the body. |

Send raw bytes. Use the filename shown below.

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `format` | string ≥ 1 | Reader or extension used. Examples include pdf, txt, docx, text and tika-doc. |
| `text` | string 1–4000000 | Extracted plain text with line endings normalized to LF. |
| `characters` | integer 1–4000000 | Unicode character count of the returned text. |
| `ocrPages` | integer 0–1500 | Pages or image frames processed by OCR, including empty results. |
| `unmappedPdfCharacters` | integer ≥ 0 | PDF control characters replaced with U+FFFD. Inspect the text when nonzero. |
| `emptyOcrPages` | integer 0–1500 | OCR attempts returning only whitespace or no text. |

Check the OCR and character-loss counters before using text. Split the extracted text into passages of at most 12,000 characters for document.encode. Tables, layout and images are not preserved as structured objects.

> Limits include 4 million text characters, 1,500 PDF pages, 200 image frames of up to 32 million pixels each, and 5,000 entries totaling at most 96 MiB expanded for supported ZIP-based document packages. The worker has a 100-second timeout. Oversize uploads return 413. A missing or malformed name can return 422 invalid_name. Empty, unsupported, encrypted, unreadable or over-budget files can return 422 extraction_error with a reason.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid_name / extraction_error | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/document.extract?name=frakt.txt`

```text
Ação • Frakt 24.04
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN" | \
  curl --noproxy '*' -sS -H @- \
    -H 'Content-Type: application/octet-stream' \
    --data-binary @frakt.txt "$BASE/v1/document.extract?name=frakt.txt"
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.document_extract("frakt.txt", Path("frakt.txt").read_bytes())
```

**JavaScript · FraktClient**

```javascript
const result = await api.documentExtract(file)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "format": "txt",
    "text": "Ação • Frakt 24.04",
    "characters": 18,
    "ocrPages": 0,
    "unmappedPdfCharacters": 0,
    "emptyOcrPages": 0
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="document-encode"></a>

## `POST /v1/document.encode`

**Encode one passage as a snapshot command** · Compute

Create a deterministic four-record representation of one passage using a rotating IFS with two maps of contraction rate 1/3. This operation runs without a database write. For a multi-part file, use distinct workspaces for the parts and retain each version after commit.

**Bearer** · application/json / Python `document_encode` · JavaScript `documentEncode`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `name` | [DocumentName](#model-DocumentName) | Base filename with no slashes, backslashes or characters below U+0020. |
| `text` | string 1–12000 | One passage of at most 12,000 Unicode characters. NUL is forbidden. |
| `part` | integer 1–1000000 | One-based passage number. Must be at most parts. |
| `parts` | integer 1–1000000 | Total number of passages in the document. |
| `dimension` | integer 1–32 | Spatial dimension of the rotating IFS. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `requestId` | encode-v1 | Stable request identifier for this initial import. |
| `expected` | 0 | This command creates a workspace. |
| `records` | [[ReaderRecord](#model-ReaderRecord), [DocumentRecord](#model-DocumentRecord), [PassageRecord](#model-PassageRecord), [ProbeRecord](#model-ProbeRecord)] | Four records in a fixed order. Preserve all four and their order for block evaluation. |

Submit the returned data object directly to snapshot.commit. The agent is `reader`, the generator is `document`, `source` carries the full passage and `request` probes its first one to four UTF-8 bytes. Each byte contributes eight bits, most significant first. The probe alone cannot reconstruct the passage.

> Use a fresh workspace for each new passage. The generated command always has expected 0 and requestId encode-v1. Reusing that workspace with changed text can conflict. Part numbers start at 1. The last part must have part equal to parts.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/document.encode`

```json
{
  "dimension": 3,
  "name": "note.txt",
  "part": 1,
  "parts": 1,
  "text": "A",
  "workspace": "typed-1"
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/document.encode" <<'JSON'
{
  "dimension": 3,
  "name": "note.txt",
  "part": 1,
  "parts": 1,
  "text": "A",
  "workspace": "typed-1"
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.document_encode(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.documentEncode(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "workspace": "typed-1",
    "expected": 0,
    "requestId": "encode-v1",
    "records": [
      {
        "name": "reader",
        "role": "agentic",
        "pattern": {
          "d": 3,
          "m": 1,
          "T": [["0", "1"]],
          "bits": "",
          "vertices": [
            {"x": [["0", "1"], ["0", "1"], ["0", "1"]], "t": [["0", "1"]]},
            {"x": [["1", "1"], ["1", "1"], ["1", "1"]], "t": [["0", "1"]]}
          ],
          "edges": [
            {"src": 0, "dst": 1, "label": [["0", "1"], ["1", "1"]]},
            {"src": 1, "dst": 0, "label": [["0", "1"], ["1", "1"]]}
          ],
          "maps": [
            {
              "matrix": [
                [["0", "1"], ["0", "1"], ["1", "3"]],
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]]
              ],
              "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
            },
            {
              "matrix": [
                [["0", "1"], ["0", "1"], ["1", "3"]],
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]]
              ],
              "offset": [["2", "3"], ["0", "1"], ["0", "1"]]
            }
          ]
        }
      },
      {
        "name": "document",
        "role": "generative",
        "pattern": {
          "d": 3,
          "m": 1,
          "T": [["0", "1"]],
          "bits": "",
          "vertices": [
            {"x": [["0", "1"], ["0", "1"], ["0", "1"]], "t": [["0", "1"]]},
            {"x": [["1", "1"], ["1", "1"], ["1", "1"]], "t": [["0", "1"]]}
          ],
          "edges": [
            {"src": 0, "dst": 1, "label": [["0", "1"], ["1", "1"]]},
            {"src": 1, "dst": 0, "label": [["0", "1"], ["1", "1"]]}
          ],
          "maps": [
            {
              "matrix": [
                [["0", "1"], ["0", "1"], ["1", "3"]],
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]]
              ],
              "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
            },
            {
              "matrix": [
                [["0", "1"], ["0", "1"], ["1", "3"]],
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]]
              ],
              "offset": [["2", "3"], ["0", "1"], ["0", "1"]]
            }
          ]
        }
      },
      {
        "name": "source",
        "role": "messaging",
        "pattern": {
          "d": 3,
          "m": 1,
          "T": [["0", "1"]],
          "bits": "",
          "vertices": [
            {"x": [["0", "1"], ["0", "1"], ["0", "1"]], "t": [["0", "1"]]},
            {"x": [["1", "1"], ["1", "1"], ["1", "1"]], "t": [["0", "1"]]}
          ],
          "edges": [
            {"src": 0, "dst": 1, "label": [["0", "1"], ["1", "1"]]},
            {"src": 1, "dst": 0, "label": [["0", "1"], ["1", "1"]]}
          ],
          "maps": [
            {
              "matrix": [
                [["0", "1"], ["0", "1"], ["1", "3"]],
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]]
              ],
              "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
            },
            {
              "matrix": [
                [["0", "1"], ["0", "1"], ["1", "3"]],
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]]
              ],
              "offset": [["2", "3"], ["0", "1"], ["0", "1"]]
            }
          ]
        },
        "envelope": {
          "source": "document",
          "target": "reader",
          "kind": "passage",
          "correlation": "typed-1",
          "payload": {
            "name": "note.txt",
            "text": "A",
            "part": 1,
            "parts": 1,
            "byteLength": 1,
            "encoding": "utf8-msb-rotate-v1"
          }
        }
      },
      {
        "name": "request",
        "role": "messaging",
        "pattern": {
          "d": 3,
          "m": 1,
          "T": [["0", "1"]],
          "bits": "",
          "vertices": [
            {"x": [["0", "1"], ["0", "1"], ["0", "1"]], "t": [["0", "1"]]},
            {"x": [["1", "1"], ["1", "1"], ["1", "1"]], "t": [["0", "1"]]}
          ],
          "edges": [
            {"src": 0, "dst": 1, "label": [["0", "1"], ["1", "1"]]},
            {"src": 1, "dst": 0, "label": [["0", "1"], ["1", "1"]]}
          ],
          "maps": [
            {
              "matrix": [
                [["0", "1"], ["0", "1"], ["1", "3"]],
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]]
              ],
              "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
            },
            {
              "matrix": [
                [["0", "1"], ["0", "1"], ["1", "3"]],
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]]
              ],
              "offset": [["2", "3"], ["0", "1"], ["0", "1"]]
            }
          ]
        },
        "envelope": {
          "source": "reader",
          "target": "document",
          "kind": "evaluate",
          "correlation": "typed-1",
          "payload": {"seed": 0, "word": [0, 1, 0, 0, 0, 0, 0, 1]}
        }
      }
    ]
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="snapshot-commit"></a>

## `POST /v1/snapshot.commit`

**Publish a complete workspace version** · Write

Atomically publish all records, message links, event, receipt, outbox entry and head in ArangoDB. A new workspace starts at expected 0. On update, include every previous name with its original role. You may change contents and add names, up to 32 total. Message source and target must connect an agent to a generator in either direction. Publication alone does not execute messages.

**Bearer** · application/json / Python `snapshot_commit` · JavaScript `snapshotCommit`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `requestId` | [StableName](#model-StableName) | Idempotency key scoped to the workspace. Preserve it on every retry of this command. |
| `expected` | integer 0–999999999 | Current head version. Use 0 to create a workspace. |
| `records` | array[1–32] of [StoredRecord](#model-StoredRecord) | The complete ordered snapshot. Each record has a unique name. All message endpoints resolve within this array. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `version` | integer 1–1000000000 | Published version number within this workspace, starting at 1. |
| `members` | array[1–32] of [StableName](#model-StableName) | Stable record names in the order submitted. Unique entries. |

The first successful commit returns version expected + 1. Save workspace and version as a read pin. Replaying the same validated command with the same requestId returns the original receipt, even if the head has advanced.

> A stale expected version returns 409 conflict with the actual head in data. A removed name or changed role returns 409 role_conflict. A reused key with a different valid command returns 409 idempotency_conflict. After a lost response or 503 indeterminate, retry the unchanged command with the same key and record order. For a new update, read the head, reconcile changes and choose a fresh key.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 409 | conflict / role_conflict / idempotency_conflict | Reconcile the version, name roles or command identity. Never force an overwrite. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable / indeterminate | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

Writes a synthetic workspace named manual-r17-01. Use only on a test installation with an unused name.

### Examples

`POST /v1/snapshot.commit`

```json
{
  "expected": 0,
  "records": [
    {
      "name": "reader",
      "pattern": {
        "T": [["0", "1"]],
        "bits": "",
        "d": 3,
        "edges": [
          {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
          {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
        ],
        "m": 1,
        "maps": [
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
          },
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
          }
        ],
        "vertices": [
          {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
          {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
        ]
      },
      "role": "agentic"
    },
    {
      "name": "dust",
      "pattern": {
        "T": [["0", "1"]],
        "bits": "",
        "d": 3,
        "edges": [
          {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
          {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
        ],
        "m": 1,
        "maps": [
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
          },
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
          }
        ],
        "vertices": [
          {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
          {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
        ]
      },
      "role": "generative"
    },
    {
      "envelope": {
        "correlation": "demo-1",
        "kind": "evaluate",
        "payload": {"seed": 0, "word": [0, 1, 1]},
        "source": "reader",
        "target": "dust"
      },
      "name": "request",
      "pattern": {
        "T": [["0", "1"]],
        "bits": "",
        "d": 3,
        "edges": [
          {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
          {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
        ],
        "m": 1,
        "maps": [
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
          },
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
          }
        ],
        "vertices": [
          {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
          {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
        ]
      },
      "role": "messaging"
    }
  ],
  "requestId": "first",
  "workspace": "manual-r17-01"
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/snapshot.commit" <<'JSON'
{
  "expected": 0,
  "records": [
    {
      "name": "reader",
      "pattern": {
        "T": [["0", "1"]],
        "bits": "",
        "d": 3,
        "edges": [
          {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
          {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
        ],
        "m": 1,
        "maps": [
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
          },
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
          }
        ],
        "vertices": [
          {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
          {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
        ]
      },
      "role": "agentic"
    },
    {
      "name": "dust",
      "pattern": {
        "T": [["0", "1"]],
        "bits": "",
        "d": 3,
        "edges": [
          {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
          {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
        ],
        "m": 1,
        "maps": [
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
          },
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
          }
        ],
        "vertices": [
          {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
          {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
        ]
      },
      "role": "generative"
    },
    {
      "envelope": {
        "correlation": "demo-1",
        "kind": "evaluate",
        "payload": {"seed": 0, "word": [0, 1, 1]},
        "source": "reader",
        "target": "dust"
      },
      "name": "request",
      "pattern": {
        "T": [["0", "1"]],
        "bits": "",
        "d": 3,
        "edges": [
          {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
          {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
        ],
        "m": 1,
        "maps": [
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
          },
          {
            "matrix": [
              [["1", "3"], ["0", "1"], ["0", "1"]],
              [["0", "1"], ["1", "3"], ["0", "1"]],
              [["0", "1"], ["0", "1"], ["1", "3"]]
            ],
            "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
          }
        ],
        "vertices": [
          {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
          {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
        ]
      },
      "role": "messaging"
    }
  ],
  "requestId": "first",
  "workspace": "manual-r17-01"
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.snapshot_commit(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.snapshotCommit(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "workspace": "manual-r17-01",
    "version": 1,
    "members": ["reader", "dust", "request"]
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="snapshot-read"></a>

## `POST /v1/snapshot.read`

**Read a pinned snapshot or the current head** · Read

Omit version to read the current head, or supply a version to reconstruct a specific immutable snapshot. Lean checks the event manifest, record identities, role relationships and serialized record content.

**Bearer** · application/json / Python `snapshot_read` · JavaScript `snapshotRead`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `version` optional | integer 1–999999999999 | Pin an existing version. Zero or a version beyond the head returns 404. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `version` | integer 1–1000000000 | Published version number within this workspace, starting at 1. |
| `records` | array[1–32] of [StoredRecord](#model-StoredRecord) | The complete ordered snapshot. Each record has a unique name. All message endpoints resolve within this array. |

The result contains the selected version and all records in publication order. To reconstruct an encoded document, locate the record named source and concatenate its envelope.payload.text across workspaces in part order.

> A missing workspace, version zero or a version beyond the head returns 404 not_found. Missing or inconsistent data inside a published version can return 503 unavailable. Preserve the affected workspace and investigate its integrity.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 404 | not_found | The requested workspace, version or proof was not found. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

Requires the example commit or an existing workspace.

### Examples

`POST /v1/snapshot.read`

```json
{"workspace": "manual-r17-01"}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/snapshot.read" <<'JSON'
{"workspace": "manual-r17-01"}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.snapshot_read(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.snapshotRead(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "workspace": "manual-r17-01",
    "version": 1,
    "records": [
      {
        "name": "reader",
        "role": "agentic",
        "pattern": {
          "d": 3,
          "m": 1,
          "T": [["0", "1"]],
          "bits": "",
          "maps": [
            {
              "matrix": [
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]],
                [["0", "1"], ["0", "1"], ["1", "3"]]
              ],
              "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
            },
            {
              "matrix": [
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]],
                [["0", "1"], ["0", "1"], ["1", "3"]]
              ],
              "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
            }
          ],
          "vertices": [
            {"x": [["0", "1"], ["0", "1"], ["0", "1"]], "t": [["0", "1"]]},
            {"x": [["1", "1"], ["1", "1"], ["1", "1"]], "t": [["0", "1"]]}
          ],
          "edges": [
            {"src": 0, "dst": 1, "label": [["0", "1"], ["1", "1"]]},
            {"src": 1, "dst": 0, "label": [["0", "1"], ["1", "1"]]}
          ]
        }
      },
      {
        "name": "dust",
        "role": "generative",
        "pattern": {
          "d": 3,
          "m": 1,
          "T": [["0", "1"]],
          "bits": "",
          "maps": [
            {
              "matrix": [
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]],
                [["0", "1"], ["0", "1"], ["1", "3"]]
              ],
              "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
            },
            {
              "matrix": [
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]],
                [["0", "1"], ["0", "1"], ["1", "3"]]
              ],
              "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
            }
          ],
          "vertices": [
            {"x": [["0", "1"], ["0", "1"], ["0", "1"]], "t": [["0", "1"]]},
            {"x": [["1", "1"], ["1", "1"], ["1", "1"]], "t": [["0", "1"]]}
          ],
          "edges": [
            {"src": 0, "dst": 1, "label": [["0", "1"], ["1", "1"]]},
            {"src": 1, "dst": 0, "label": [["0", "1"], ["1", "1"]]}
          ]
        }
      },
      {
        "name": "request",
        "role": "messaging",
        "pattern": {
          "d": 3,
          "m": 1,
          "T": [["0", "1"]],
          "bits": "",
          "maps": [
            {
              "matrix": [
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]],
                [["0", "1"], ["0", "1"], ["1", "3"]]
              ],
              "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
            },
            {
              "matrix": [
                [["1", "3"], ["0", "1"], ["0", "1"]],
                [["0", "1"], ["1", "3"], ["0", "1"]],
                [["0", "1"], ["0", "1"], ["1", "3"]]
              ],
              "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
            }
          ],
          "vertices": [
            {"x": [["0", "1"], ["0", "1"], ["0", "1"]], "t": [["0", "1"]]},
            {"x": [["1", "1"], ["1", "1"], ["1", "1"]], "t": [["0", "1"]]}
          ],
          "edges": [
            {"src": 0, "dst": 1, "label": [["0", "1"], ["1", "1"]]},
            {"src": 1, "dst": 0, "label": [["0", "1"], ["1", "1"]]}
          ]
        },
        "envelope": {
          "source": "reader",
          "target": "dust",
          "kind": "evaluate",
          "correlation": "demo-1",
          "payload": {"word": [0, 1, 1], "seed": 0}
        }
      }
    ]
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="message-evaluate"></a>

## `POST /v1/message.evaluate`

**Evaluate a stored request at a fixed version** · Read

Read the selected snapshot and compute an IFS image without changing the database. In ordinary mode, the message must have kind evaluate, an agentic sender, a generative target and a payload containing exactly seed and word. The target pattern determines valid indices. Apply maps in reverse word order to the selected seed.

**Bearer** · application/json / Python `message_evaluate` · JavaScript `messageEvaluate`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `version` | integer 1–999999999999 | Pin an existing version. Zero or a version beyond the head returns 404. |
| `message` | [StableName](#model-StableName) | Name of a messaging record in the pinned version. Use request for an encoded document. |
| `block` optional | integer 0–11999 | Optional zero-based block in the UTF-8 byte stream. The index must be less than ceil(byteLength / 4). |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `version` | integer 1–1000000000 | Published version number within this workspace, starting at 1. |
| `message` | [StableName](#model-StableName) | Evaluated message name. |
| `result` | [EvalResult](#model-EvalResult) or [BlockResult](#model-BlockResult) | The block variant adds the selected address and byte-block counts. |

Read result.point and result.patternReport. Supplying block selects a four-byte group in the encoded passage, with a shorter final group if needed. Block zero reproduces the probe stored by document.encode. The groups follow bytes and may split a Unicode character.

> For block evaluation, set `message` to `request` and keep the exact ordered records produced by document.encode. Invalid direction, payload, record name or block index returns 422 invalid. A missing snapshot returns 404 not_found.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 404 | not_found | The requested workspace, version or proof was not found. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

Run the snapshot.commit example first.

### Examples

`POST /v1/message.evaluate`

```json
{"message": "request", "version": 1, "workspace": "manual-r17-01"}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/message.evaluate" <<'JSON'
{"message": "request", "version": 1, "workspace": "manual-r17-01"}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.message_evaluate(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.messageEvaluate(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "workspace": "manual-r17-01",
    "version": 1,
    "message": "request",
    "result": {
      "source": "reader",
      "target": "dust",
      "correlation": "demo-1",
      "point": {
        "x": [["8", "27"], ["8", "27"], ["8", "27"]],
        "t": [["0", "1"]],
        "diameterUpper": ["1", "27"]
      },
      "patternReport": {
        "d": 3,
        "m": 1,
        "rates": [["1", "3"], ["1", "3"]],
        "cyclePersistent": true,
        "zeroFromLength": 4
      }
    }
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="studio-search"></a>

## `POST /studio/search`

**Search saved passages** · Read

Search the latest committed passages across all workspaces. Supply only a question. The service checks event membership, endpoint roles and both citation edges.

**Bearer** · application/json / Python `search_documents` · JavaScript `searchDocuments`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `question` | string 1–600 | Include at least one searchable term. The 600-character limit includes surrounding spaces. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `passages` | integer ≥ 0 | Number of eligible passages scanned, including nonmatches. |
| `hits` | array[0–3] of [PassageHit](#model-PassageHit) | Distinct excerpts ordered by relevance. |
| `graph` | [AnswerGraph](#model-AnswerGraph) | Question → answer → passage → endpoint Frakts. |

Use `passages` for scan coverage and `hits` for up to three distinct excerpts. A successful empty result still includes a question node. Follow each hit with `snapshot.read` using its workspace and version.

> An 8,192-byte request cap and 120-second scan deadline apply. The scan discards incomplete results. This route retrieves source passages and never creates a workspace.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

Illustrative response for the one-passage database in Document workflow.

### Examples

`POST /studio/search`

```json
{"question": "Observatory opens"}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/studio/search" <<'JSON'
{"question": "Observatory opens"}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.search_documents("Observatory opens")
```

**JavaScript · FraktClient**

```javascript
const result = await api.searchDocuments("Observatory opens")
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "passages": 1,
    "hits": [
      {
        "workspace": "manual-note-1",
        "version": 1,
        "text": "The observatory opens on Friday.",
        "record": "source",
        "source": "document",
        "target": "reader",
        "sourceRole": "generative",
        "targetRole": "agentic",
        "name": "note.txt",
        "part": 1,
        "parts": 1
      }
    ],
    "graph": {
      "nodes": [
        {"id": "question", "type": "question", "label": "Observatory opens"},
        {
          "id": "answer:0",
          "type": "answer",
          "rank": 1,
          "label": "The observatory opens on Friday."
        },
        {
          "id": "frakts/manual-note-1_1_source",
          "type": "passage",
          "label": "note.txt",
          "workspace": "manual-note-1",
          "version": 1,
          "role": "messaging",
          "record": "source",
          "part": 1,
          "parts": 1
        },
        {
          "id": "frakts/manual-note-1_1_document",
          "type": "frakt",
          "record": "document",
          "label": "document",
          "workspace": "manual-note-1",
          "version": 1,
          "role": "generative"
        },
        {
          "id": "frakts/manual-note-1_1_reader",
          "type": "frakt",
          "record": "reader",
          "label": "reader",
          "workspace": "manual-note-1",
          "version": 1,
          "role": "agentic"
        }
      ],
      "edges": [
        {"from": "question", "to": "answer:0", "relation": "matches"},
        {
          "from": "answer:0",
          "to": "frakts/manual-note-1_1_source",
          "relation": "quotes"
        },
        {
          "from": "frakts/manual-note-1_1_source",
          "to": "frakts/manual-note-1_1_document",
          "relation": "source"
        },
        {
          "from": "frakts/manual-note-1_1_source",
          "to": "frakts/manual-note-1_1_reader",
          "relation": "target"
        }
      ]
    }
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="studio-ingest"></a>

## `POST /studio/ingest`

**Import records and edges** · Write by default

Send a complete structured source as raw bytes. Preview validates and projects records. Committing saves a versioned passage, scoped Pattern Frakts, assertion edges and provenance for each row.

**Bearer** · application/octet-stream / Python `ingest_source` · JavaScript `importRecords`

### Query parameters

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `name` | string 1–255 | UTF-8, URL-encoded basename. Set format explicitly if the extension is missing. |
| `format` optional | string | auto, json, jsonl, dump, csv, tsv, xml, graphml, geojson or nt. See Source formats for aliases. Default `"auto"`. |
| `collection` optional | string 1–64 | Graph name. Use ASCII letters, digits, underscores or hyphens. Default `"records"`. |
| `dimension` optional | integer 1–32 | Number of spatial coordinates for the rotating IFS. Default `3`. |
| `start` optional | integer 0–2000 | Zero-based row offset. Must not exceed the row count. Default `0`. |
| `batch` optional | integer 1–50 | Maximum records processed in this call. Default `10`. |
| `preview` optional | boolean | Use literal true for a dry run. Omitting it commits data. Default `false`. |
| `checkpoint` optional | string 64 or "" | Required at nonzero start. Use the previous checkpoint with identical source bytes and settings. Default `""`. |

Send raw bytes. Include the trailing LF for the same checkpoint. Use the filename shown below.

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `total` | integer 1–2000 | Rows in the full input. |
| `facts` | integer ≥ 0 | Projected facts across the full input. |
| `next` | integer ≥ 0 | Next zero-based offset. Stays at start for preview. |
| `checkpoint` | string 64 | Digest of basename, byte hash, format, collection and dimension. |
| `inserted` | integer 0–50 | New rows in this call. |
| `duplicates` | integer 0–50 | Existing rows in this call. |
| `pins` | array[0–50] of [VersionPin](#model-VersionPin) | Version 1 of each processed workspace, including duplicates. |
| `preview` | boolean |  |
| `sample` optional | array[0–3] of {id, facts} | Preview only. First three rows with up to three facts each. |

Use `next` and `checkpoint` for continuation. Only the counts of inserted and duplicate records are per call. In preview, inspect `sample` and leave the offset unchanged.

> The default writes data. Each row commits independently. Never repeat query keys. Send the entire original file on every call, including the last batch. Preview does not guarantee that a later database transaction will succeed.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 409 | conflict / idempotency_conflict | Reconcile the version, name roles or command identity. Never force an overwrite. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable / indeterminate | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

Preview only. For writes see Structured import.

### Examples

`POST /studio/ingest?name=family.jsonl&format=auto&collection=family&dimension=3&preview=true`

```text
{"_id":"kin/a","_from":"people/ada","label":"parent","_to":"people/ben"}
{"_id":"kin/b","_from":"people/ben","label":"parent","_to":"people/cora"}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN" | \
  curl --noproxy '*' -sS -H @- \
    -H 'Content-Type: application/octet-stream' \
    --data-binary @family.jsonl "$BASE/studio/ingest?name=family.jsonl&format=auto&collection=family&dimension=3&preview=true"
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.ingest_source("family.jsonl", Path("family.jsonl").read_bytes(),
    format="auto", collection="family", dimension=3, preview=True)
```

**JavaScript · FraktClient**

```javascript
const result = await api.importRecords(file, { format: "auto", collection: "family", dimension: 3, preview: true })
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "total": 2,
    "facts": 2,
    "next": 0,
    "checkpoint": "f8f9c8ae8bc1a4e9eee5ef3a70abdcd3ad8bdda73db62205b22bad704f60e5fa",
    "inserted": 0,
    "duplicates": 0,
    "pins": [],
    "preview": true,
    "sample": [
      {
        "id": "kin/a",
        "facts": [{"subject": "people/ada", "predicate": "parent", "object": "people/ben"}]
      },
      {
        "id": "kin/b",
        "facts": [{"subject": "people/ben", "predicate": "parent", "object": "people/cora"}]
      }
    ]
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="studio-infer"></a>

## `POST /studio/infer`

**Infer over Pattern Frakts** · Optional write

Start at an exact entity in one graph and dimension. Follow outgoing assertions and apply supplied two-edge rules. Lean checks geometric composition, grounded joins and signed Horn closure.

**Bearer** · application/json / Python `infer` · JavaScript `infer`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `subject` | [GraphTerm](#model-GraphTerm) | Exact starting label, including any collection prefix. |
| `collection` optional | string 1–64 | Logical graph name used on import. Default `"records"`. |
| `dimension` optional | integer 1–32 | IFS dimension used on import. Default `3`. |
| `predicate` optional | [GraphTerm](#model-GraphTerm) or "" | Filter by relation family, including both signs. Empty admits all relations. Default `""`. |
| `object` optional | [GraphTerm](#model-GraphTerm) or "" | Exact final entity. Empty admits any object. Default `""`. |
| `depth` optional | integer 1–6 | Maximum outgoing hops and source-edge length of a derivation. Default `2`. |
| `rules` optional | array[0–16] of [RuleTriple](#model-RuleTriple) | Explicit binary path rules. No transitivity is assumed. Default `[]`. |
| `save` optional | boolean | Store supported results with their proof and rule references. Default `false`. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `answers` | array[≥ 0] of integer 0–63 | IDs of matching edges. Resolve by id, never by array position. |
| `graph` | [PatternGraph](#model-PatternGraph) | Visited vertices, asserted edges with citations and derived edges with premises. |
| `patterns` | array[0–64] of {path, instances} | Distinct observed two-predicate paths and counts. |
| `analogies` | array[0–10] of {triple, via, status} | Unproven proposals referencing three supporting edge IDs. |
| `certificate` | [ProofCertificate](#model-ProofCertificate) or null | Grounded argument and checked output. Null when no evidence was found. |
| `saved` | string 64 or null | Proof receipt if persisted. Null otherwise. |

Read the selected edges in `answers` by ID. Follow deduction premises until reaching citations. A result with support `both` has conflicting evidence. Observed paths and analogies are separate from deductions.

> At most 128 evidence edges, 32 unsigned atoms and 64 signed conclusions including seeds. Narrow the predicate or depth on overflow. Saving requires a supported answer. With no facts the result is empty even if save is true.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable / indeterminate | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

This response assumes the two family edges are committed. The request is read-only.

### Examples

`POST /studio/infer`

```json
{
  "collection": "family",
  "dimension": 3,
  "subject": "people/ada",
  "predicate": "grandparent",
  "object": "people/cora",
  "depth": 2,
  "rules": [["parent", "parent", "grandparent"]],
  "save": false
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/studio/infer" <<'JSON'
{
  "collection": "family",
  "dimension": 3,
  "subject": "people/ada",
  "predicate": "grandparent",
  "object": "people/cora",
  "depth": 2,
  "rules": [["parent", "parent", "grandparent"]],
  "save": false
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.infer(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.infer(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "answers": [2],
    "graph": {
      "nodes": [
        {
          "id": "pattern_frakts/75da6d47034d11ce5d32fa7a6ecab4439b42fdfeac9bf1c41c4b4f34c6c69a8b",
          "label": "people/ada",
          "dimension": 3,
          "word": [
            0,
            1,
            1,
            1,
            0,
            1,
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            0,
            0,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            0,
            1,
            0,
            0,
            0,
            1,
            1,
            1
          ],
          "point": {
            "x": [
              ["15272891619608", "617673396283947"],
              ["412347123263720", "1853020188851841"],
              ["15837779391842", "205891132094649"]
            ],
            "t": [["0", "1"]],
            "diameterUpper": ["1", "1853020188851841"]
          }
        },
        {
          "id": "pattern_frakts/b94dbe22bb2dc1a1e11a71210f7353f048eabcad6d536ca10237f14181d1ddd7",
          "label": "people/ben",
          "dimension": 3,
          "word": [
            1,
            0,
            1,
            1,
            1,
            0,
            0,
            1,
            0,
            1,
            0,
            0,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            1,
            1,
            1,
            1,
            0,
            0,
            0,
            1,
            0,
            0,
            0,
            1,
            0
          ],
          "point": {
            "x": [
              ["427055184506720", "617673396283947"],
              ["803579672", "94143178827"],
              ["564859074422", "7625597484987"]
            ],
            "t": [["0", "1"]],
            "diameterUpper": ["1", "1853020188851841"]
          }
        },
        {
          "id": "pattern_frakts/76ec1650bd204aa834ae0bbb5b1081eccdff02f36078a4decd53e2f3cf9979c5",
          "label": "people/cora",
          "dimension": 3,
          "word": [
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            0,
            0,
            0,
            0,
            1,
            0,
            1,
            1,
            0,
            0,
            1,
            0,
            1,
            0,
            0,
            0,
            0
          ],
          "point": {
            "x": [
              ["586583319620", "22876792454961"],
              ["564888835172", "2541865828329"],
              ["1514", "19683"]
            ],
            "t": [["0", "1"]],
            "diameterUpper": ["1", "1853020188851841"]
          }
        }
      ],
      "edges": [
        {
          "id": 0,
          "from": "pattern_frakts/75da6d47034d11ce5d32fa7a6ecab4439b42fdfeac9bf1c41c4b4f34c6c69a8b",
          "to": "pattern_frakts/b94dbe22bb2dc1a1e11a71210f7353f048eabcad6d536ca10237f14181d1ddd7",
          "triple": ["people/ada", "parent", "people/ben"],
          "support": "positive_only",
          "citations": [
            {
              "edge": "pattern_matches/kg-99e226195986de94b31529ec4d43e-0",
              "workspace": "kg-99e226195986de94b31529ec4d43e",
              "version": 1,
              "record": "source",
              "name": "family.jsonl",
              "sourceId": "kin/a"
            }
          ],
          "kind": "assertion",
          "premises": []
        },
        {
          "id": 1,
          "from": "pattern_frakts/b94dbe22bb2dc1a1e11a71210f7353f048eabcad6d536ca10237f14181d1ddd7",
          "to": "pattern_frakts/76ec1650bd204aa834ae0bbb5b1081eccdff02f36078a4decd53e2f3cf9979c5",
          "triple": ["people/ben", "parent", "people/cora"],
          "support": "positive_only",
          "citations": [
            {
              "edge": "pattern_matches/kg-4784360b58545f2c48963568eed1a-0",
              "workspace": "kg-4784360b58545f2c48963568eed1a",
              "version": 1,
              "record": "source",
              "name": "family.jsonl",
              "sourceId": "kin/b"
            }
          ],
          "kind": "assertion",
          "premises": []
        },
        {
          "id": 2,
          "from": "pattern_frakts/75da6d47034d11ce5d32fa7a6ecab4439b42fdfeac9bf1c41c4b4f34c6c69a8b",
          "to": "pattern_frakts/76ec1650bd204aa834ae0bbb5b1081eccdff02f36078a4decd53e2f3cf9979c5",
          "triple": ["people/ada", "grandparent", "people/cora"],
          "support": "positive_only",
          "citations": [],
          "kind": "deduction",
          "round": 1,
          "rule": ["parent", "parent", "grandparent"],
          "premises": [0, 1]
        }
      ]
    },
    "patterns": [{"path": ["parent", "parent"], "instances": 1}],
    "analogies": [],
    "certificate": {
      "input": {
        "dimension": 3,
        "horn": {"atoms": 3, "seeds": [0, 1], "rules": [{"premises": [0, 1], "head": 2}]},
        "joins": [
          {
            "facts": [
              ["people/ada", "parent", "people/ben"],
              ["people/ben", "parent", "people/cora"],
              ["people/ada", "grandparent", "people/cora"]
            ],
            "rule": ["parent", "parent", "grandparent"]
          }
        ],
        "atoms": [
          ["people/ada", "parent", "people/ben"],
          ["people/ben", "parent", "people/cora"],
          ["people/ada", "grandparent", "people/cora"]
        ],
        "addresses": {
          "people/ada": [
            0,
            1,
            1,
            1,
            0,
            1,
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            0,
            0,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            0,
            1,
            0,
            0,
            0,
            1,
            1,
            1
          ],
          "people/ben": [
            1,
            0,
            1,
            1,
            1,
            0,
            0,
            1,
            0,
            1,
            0,
            0,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            1,
            1,
            1,
            1,
            0,
            0,
            0,
            1,
            0,
            0,
            0,
            1,
            0
          ],
          "people/cora": [
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            0,
            0,
            0,
            0,
            1,
            0,
            1,
            1,
            0,
            0,
            1,
            0,
            1,
            0,
            0,
            0,
            0
          ]
        }
      },
      "output": {
        "compositions": [{"vertexMap": [1, 2], "ordinaryMorphism": true}],
        "pattern": {
          "d": 3,
          "m": 1,
          "rates": [["1", "3"], ["1", "3"]],
          "cyclePersistent": true,
          "zeroFromLength": 4
        },
        "support": {
          "closed": [0, 1, 2],
          "support": ["positive_only", "positive_only", "positive_only"],
          "rounds": 1,
          "steps": [{"atom": 2, "rule": 0, "round": 1}]
        }
      },
      "engine": "Lean 4 · finite Horn closure"
    },
    "saved": null
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="studio-proof"></a>

## `POST /studio/proof`

**Replay a saved proof** · Read

Provide the lowercase hexadecimal receipt returned in `data.saved`. The server rechecks the original Lean output, then evaluates the stored query against the current graph without saving.

**Bearer** · application/json / Python `proof` · JavaScript `proof`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `id` | string 64 | Use the exact saved inference receipt from this database. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `id` | string 64 | Pattern `^[0-9a-f]{64}$` |
| `closureReplayed` | true | The stored Lean output was reproduced. |
| `currentMatch` | boolean | Recomputing the request against the current graph reproduced the same receipt, graph, answers and certificate. |
| `request` | [InferenceQuery](#model-InferenceQuery) | The original request without save. |
| `graph` | [PatternGraph](#model-PatternGraph) |  |
| `answers` | array[≥ 0] of integer 0–63 |  |
| `proof` | [ProofCertificate](#model-ProofCertificate) |  |

Inspect both flags. A true `closureReplayed` and false `currentMatch` indicate the recorded computation replayed but the current result differs. The graph and answers in this response are the stored ones.

> A missing receipt returns 404. An unavailable dependency or inconsistent computation can return 503. A successful replay checks the finite derivation under its assumptions and does not independently establish source truth.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 404 | not_found | The requested workspace, version or proof was not found. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

Replace the example ID with data.saved from a query run with save set to true. In Bash, set RECEIPT to that ID.

### Examples

`POST /studio/proof`

```json
{"id": "2604742ade45e30c0b0933d585622af8722132894041f6da112800b361dda077"}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN" | \
  curl --noproxy '*' -sS -H @- \
    -H 'Content-Type: application/json' \
    --data-binary "{\"id\":\"$RECEIPT\"}" "$BASE/studio/proof"
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.proof(receipt)
```

**JavaScript · FraktClient**

```javascript
const result = await api.proof(receipt)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "id": "2604742ade45e30c0b0933d585622af8722132894041f6da112800b361dda077",
    "closureReplayed": true,
    "currentMatch": true,
    "request": {
      "collection": "family",
      "dimension": 3,
      "subject": "people/ada",
      "predicate": "grandparent",
      "object": "people/cora",
      "depth": 2,
      "rules": [["parent", "parent", "grandparent"]]
    },
    "graph": {
      "nodes": [
        {
          "id": "pattern_frakts/75da6d47034d11ce5d32fa7a6ecab4439b42fdfeac9bf1c41c4b4f34c6c69a8b",
          "label": "people/ada",
          "dimension": 3,
          "word": [
            0,
            1,
            1,
            1,
            0,
            1,
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            0,
            0,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            0,
            1,
            0,
            0,
            0,
            1,
            1,
            1
          ],
          "point": {
            "x": [
              ["15272891619608", "617673396283947"],
              ["412347123263720", "1853020188851841"],
              ["15837779391842", "205891132094649"]
            ],
            "t": [["0", "1"]],
            "diameterUpper": ["1", "1853020188851841"]
          }
        },
        {
          "id": "pattern_frakts/b94dbe22bb2dc1a1e11a71210f7353f048eabcad6d536ca10237f14181d1ddd7",
          "label": "people/ben",
          "dimension": 3,
          "word": [
            1,
            0,
            1,
            1,
            1,
            0,
            0,
            1,
            0,
            1,
            0,
            0,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            1,
            1,
            1,
            1,
            0,
            0,
            0,
            1,
            0,
            0,
            0,
            1,
            0
          ],
          "point": {
            "x": [
              ["427055184506720", "617673396283947"],
              ["803579672", "94143178827"],
              ["564859074422", "7625597484987"]
            ],
            "t": [["0", "1"]],
            "diameterUpper": ["1", "1853020188851841"]
          }
        },
        {
          "id": "pattern_frakts/76ec1650bd204aa834ae0bbb5b1081eccdff02f36078a4decd53e2f3cf9979c5",
          "label": "people/cora",
          "dimension": 3,
          "word": [
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            0,
            0,
            0,
            0,
            1,
            0,
            1,
            1,
            0,
            0,
            1,
            0,
            1,
            0,
            0,
            0,
            0
          ],
          "point": {
            "x": [
              ["586583319620", "22876792454961"],
              ["564888835172", "2541865828329"],
              ["1514", "19683"]
            ],
            "t": [["0", "1"]],
            "diameterUpper": ["1", "1853020188851841"]
          }
        }
      ],
      "edges": [
        {
          "id": 0,
          "from": "pattern_frakts/75da6d47034d11ce5d32fa7a6ecab4439b42fdfeac9bf1c41c4b4f34c6c69a8b",
          "to": "pattern_frakts/b94dbe22bb2dc1a1e11a71210f7353f048eabcad6d536ca10237f14181d1ddd7",
          "triple": ["people/ada", "parent", "people/ben"],
          "support": "positive_only",
          "citations": [
            {
              "edge": "pattern_matches/kg-99e226195986de94b31529ec4d43e-0",
              "workspace": "kg-99e226195986de94b31529ec4d43e",
              "version": 1,
              "record": "source",
              "name": "family.jsonl",
              "sourceId": "kin/a"
            }
          ],
          "kind": "assertion",
          "premises": []
        },
        {
          "id": 1,
          "from": "pattern_frakts/b94dbe22bb2dc1a1e11a71210f7353f048eabcad6d536ca10237f14181d1ddd7",
          "to": "pattern_frakts/76ec1650bd204aa834ae0bbb5b1081eccdff02f36078a4decd53e2f3cf9979c5",
          "triple": ["people/ben", "parent", "people/cora"],
          "support": "positive_only",
          "citations": [
            {
              "edge": "pattern_matches/kg-4784360b58545f2c48963568eed1a-0",
              "workspace": "kg-4784360b58545f2c48963568eed1a",
              "version": 1,
              "record": "source",
              "name": "family.jsonl",
              "sourceId": "kin/b"
            }
          ],
          "kind": "assertion",
          "premises": []
        },
        {
          "id": 2,
          "from": "pattern_frakts/75da6d47034d11ce5d32fa7a6ecab4439b42fdfeac9bf1c41c4b4f34c6c69a8b",
          "to": "pattern_frakts/76ec1650bd204aa834ae0bbb5b1081eccdff02f36078a4decd53e2f3cf9979c5",
          "triple": ["people/ada", "grandparent", "people/cora"],
          "support": "positive_only",
          "citations": [],
          "kind": "deduction",
          "round": 1,
          "rule": ["parent", "parent", "grandparent"],
          "premises": [0, 1]
        }
      ]
    },
    "answers": [2],
    "proof": {
      "input": {
        "dimension": 3,
        "horn": {"atoms": 3, "seeds": [0, 1], "rules": [{"premises": [0, 1], "head": 2}]},
        "joins": [
          {
            "facts": [
              ["people/ada", "parent", "people/ben"],
              ["people/ben", "parent", "people/cora"],
              ["people/ada", "grandparent", "people/cora"]
            ],
            "rule": ["parent", "parent", "grandparent"]
          }
        ],
        "atoms": [
          ["people/ada", "parent", "people/ben"],
          ["people/ben", "parent", "people/cora"],
          ["people/ada", "grandparent", "people/cora"]
        ],
        "addresses": {
          "people/ada": [
            0,
            1,
            1,
            1,
            0,
            1,
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            0,
            0,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            0,
            1,
            0,
            0,
            0,
            1,
            1,
            1
          ],
          "people/ben": [
            1,
            0,
            1,
            1,
            1,
            0,
            0,
            1,
            0,
            1,
            0,
            0,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            1,
            1,
            1,
            1,
            0,
            0,
            0,
            1,
            0,
            0,
            0,
            1,
            0
          ],
          "people/cora": [
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            1,
            1,
            1,
            0,
            1,
            1,
            0,
            0,
            0,
            0,
            0,
            1,
            0,
            1,
            1,
            0,
            0,
            1,
            0,
            1,
            0,
            0,
            0,
            0
          ]
        }
      },
      "output": {
        "compositions": [{"vertexMap": [1, 2], "ordinaryMorphism": true}],
        "pattern": {
          "d": 3,
          "m": 1,
          "rates": [["1", "3"], ["1", "3"]],
          "cyclePersistent": true,
          "zeroFromLength": 4
        },
        "support": {
          "closed": [0, 1, 2],
          "support": ["positive_only", "positive_only", "positive_only"],
          "rounds": 1,
          "steps": [{"atom": 2, "rule": 0, "round": 1}]
        }
      },
      "engine": "Lean 4 · finite Horn closure"
    }
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="pattern-validate"></a>

## `POST /v1/pattern.validate`

**Validate a Pattern Frakt** · Compute

Check the dimensions, seed graph, clocks, binary memory and affine maps of a finite generator presentation. Then test directed cycles after removing every edge whose scalar label is zero.

**Bearer** · application/json / Python `pattern_validate` · JavaScript `patternValidate`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `pattern` | [PatternInput](#model-PatternInput) | Finite dense or repeated-axis presentation to validate. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `d` | integer 1–32 or string | Spatial dimension as a JSON integer for a dense pattern or decimal text for broadcast. |
| `m` | integer 1–8 | Number of clock coordinates. |
| `rates` | array[1–16] of [RationalResult](#model-RationalResult) | Maximum absolute row sum of each affine matrix, in map order. |
| `cyclePersistent` | boolean | True exactly when edges with nonzero scalar coefficient form an acyclic directed subgraph. |
| `zeroFromLength` | integer 2–256 or null | When cyclePersistent is true, all path products of length at least twice the vertex count vanish. Otherwise null. |

The report gives dimensions, exact contraction rates and a cycle test. A true cyclePersistent supplies a sufficient zero-product length bound of 2 × vertex count.

> A scalar cycle gives a successful response with cyclePersistent false and zeroFromLength null. Malformed geometry, a noncontracting map or a backward first clock gives HTTP 422.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/pattern.validate`

```json
{
  "pattern": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 3,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
      },
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
      }
    ],
    "vertices": [
      {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
      {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
    ]
  }
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/pattern.validate" <<'JSON'
{
  "pattern": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 3,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
      },
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
      }
    ],
    "vertices": [
      {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
      {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
    ]
  }
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.pattern_validate(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.patternValidate(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "d": 3,
    "m": 1,
    "rates": [["1", "3"], ["1", "3"]],
    "cyclePersistent": true,
    "zeroFromLength": 4
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="ifs-evaluate"></a>

## `POST /v1/ifs.evaluate`

**Evaluate an IFS address** · Compute

Apply an address to one seed. For word [0, 1], evaluate f₀(f₁(x)). The input order is outermost map first.

**Bearer** · application/json / Python `ifs_evaluate` · JavaScript `ifsEvaluate`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `pattern` | [PatternInput](#model-PatternInput) | IFS and seed graph. |
| `word` | [AddressWord](#model-AddressWord) | Up to 32 map indices in outermost-first order. |
| `seed` | integer 0–127 | Index into the pattern’s vertices, or into axis.vertices for broadcast. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `x` | [ImageCoordinates](#model-ImageCoordinates) | Spatial image of the selected seed. |
| `t` | array[1–8] of [RationalResult](#model-RationalResult) | Clock vector copied from the seed. |
| `diameterUpper` | [RationalResult](#model-RationalResult) | Product of the selected contraction rates. Bounds the diameter of the spatial cube image in the maximum norm. |

The result includes the spatial image, original clock vector and a diameter bound. An empty word gives the original point and bound one. Broadcast keeps the spatial result compact.

> Each map and seed index must exist. At each step all coordinate and bound denominators must be smaller than 2^4096. Violations give HTTP 422.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/ifs.evaluate`

```json
{
  "pattern": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 3,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
      },
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
      }
    ],
    "vertices": [
      {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
      {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
    ]
  },
  "seed": 0,
  "word": [0, 1, 1]
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/ifs.evaluate" <<'JSON'
{
  "pattern": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 3,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
      },
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
      }
    ],
    "vertices": [
      {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
      {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
    ]
  },
  "seed": 0,
  "word": [0, 1, 1]
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.ifs_evaluate(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.ifsEvaluate(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "x": [["8", "27"], ["8", "27"], ["8", "27"]],
    "t": [["0", "1"]],
    "diameterUpper": ["1", "27"]
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="ifs-orbit"></a>

## `POST /v1/ifs.orbit`

**Expand a finite IFS orbit** · Compute

Evaluate every seed for every map word from length zero through depth. Merge identical spatial and clock pairs and duplicate directed labeled edges. Keep the seed-to-vertex correspondence for each word.

**Bearer** · application/json / Python `ifs_orbit` · JavaScript `ifsOrbit`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `pattern` | [PatternInput](#model-PatternInput) | Dense presentation with d ≤ 8 or a broadcast presentation evaluated on its scalar axis. |
| `depth` | integer 0–8 | Maximum word length, inclusive. Depth zero includes the original seed graph alone. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `vertices` | array[1–256] of [OrbitVertex](#model-OrbitVertex) | Distinct transformed points, in first encounter order. |
| `edges` | array[0–512] of [OrbitEdge](#model-OrbitEdge) | Distinct transformed directed edges. |
| `images` | array[1–256] of [WordImage](#model-WordImage) | One index map per word in increasing length, then lexicographic order. |

For a word image, indices[j] points into vertices for seed j. Every image preserves the seed clocks and the original edge labels.

> For k maps, let W = 1 + k + … + k^depth. Before deduplication, W times the seed count must be ≤ 256 and W times the edge count ≤ 512. The precision limit of ifs.evaluate applies.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/ifs.orbit`

```json
{
  "depth": 2,
  "pattern": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  }
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/ifs.orbit" <<'JSON'
{
  "depth": 2,
  "pattern": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  }
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.ifs_orbit(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.ifsOrbit(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "vertices": [
      {"x": [["0", "1"]], "t": [["0", "1"]]},
      {"x": [["1", "1"]], "t": [["0", "1"]]},
      {"x": [["1", "3"]], "t": [["0", "1"]]},
      {"x": [["2", "3"]], "t": [["0", "1"]]},
      {"x": [["1", "9"]], "t": [["0", "1"]]},
      {"x": [["2", "9"]], "t": [["0", "1"]]},
      {"x": [["7", "9"]], "t": [["0", "1"]]},
      {"x": [["8", "9"]], "t": [["0", "1"]]}
    ],
    "edges": [
      {"src": 0, "dst": 1, "label": [["0", "1"], ["1", "1"]]},
      {"src": 1, "dst": 0, "label": [["0", "1"], ["1", "1"]]},
      {"src": 0, "dst": 2, "label": [["0", "1"], ["1", "1"]]},
      {"src": 2, "dst": 0, "label": [["0", "1"], ["1", "1"]]},
      {"src": 3, "dst": 1, "label": [["0", "1"], ["1", "1"]]},
      {"src": 1, "dst": 3, "label": [["0", "1"], ["1", "1"]]},
      {"src": 0, "dst": 4, "label": [["0", "1"], ["1", "1"]]},
      {"src": 4, "dst": 0, "label": [["0", "1"], ["1", "1"]]},
      {"src": 5, "dst": 2, "label": [["0", "1"], ["1", "1"]]},
      {"src": 2, "dst": 5, "label": [["0", "1"], ["1", "1"]]},
      {"src": 3, "dst": 6, "label": [["0", "1"], ["1", "1"]]},
      {"src": 6, "dst": 3, "label": [["0", "1"], ["1", "1"]]},
      {"src": 7, "dst": 1, "label": [["0", "1"], ["1", "1"]]},
      {"src": 1, "dst": 7, "label": [["0", "1"], ["1", "1"]]}
    ],
    "images": [
      {"word": [], "indices": [0, 1]},
      {"word": [0], "indices": [0, 2]},
      {"word": [1], "indices": [3, 1]},
      {"word": [0, 0], "indices": [0, 4]},
      {"word": [0, 1], "indices": [5, 2]},
      {"word": [1, 0], "indices": [3, 6]},
      {"word": [1, 1], "indices": [7, 1]}
    ]
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="morphism-check"></a>

## `POST /v1/morphism.check`

**Check a vertex morphism** · Compute

Check a total vertex map between patterns of matching spatial and clock dimensions. For each clock, every pair of source vertices must retain its order, including ties. Every directed edge must map to an edge with the same dual label.

**Bearer** · application/json / Python `morphism_check` · JavaScript `morphismCheck`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `pattern` | [PatternInput](#model-PatternInput) | Source pattern. |
| `target` | [PatternInput](#model-PatternInput) | Destination pattern. Both patterns must be dense or both broadcast with identical repeat counts. |
| `vertexMap` | [VertexMap](#model-VertexMap) | Map each source vertex to one target vertex by index. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `ordinaryMorphism` | true | The map passed. |
| `algebra` | identity | Edge labels are preserved exactly. |

Success confirms an ordinary morphism using the identity action on labels. A failed condition gives HTTP 422.

> Injectivity and surjectivity are optional. The check does not compare spatial locations, numeric clock values, affine maps or memory bits across patterns.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/morphism.check`

```json
{
  "pattern": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 3,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
      },
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
      }
    ],
    "vertices": [
      {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
      {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
    ]
  },
  "target": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 3,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
      },
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
      }
    ],
    "vertices": [
      {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
      {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
    ]
  },
  "vertexMap": [1, 0]
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/morphism.check" <<'JSON'
{
  "pattern": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 3,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
      },
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
      }
    ],
    "vertices": [
      {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
      {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
    ]
  },
  "target": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 3,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["0", "1"], ["0", "1"], ["0", "1"]]
      },
      {
        "matrix": [
          [["1", "3"], ["0", "1"], ["0", "1"]],
          [["0", "1"], ["1", "3"], ["0", "1"]],
          [["0", "1"], ["0", "1"], ["1", "3"]]
        ],
        "offset": [["2", "3"], ["2", "3"], ["2", "3"]]
      }
    ],
    "vertices": [
      {"t": [["0", "1"]], "x": [["0", "1"], ["0", "1"], ["0", "1"]]},
      {"t": [["0", "1"]], "x": [["1", "1"], ["1", "1"], ["1", "1"]]}
    ]
  },
  "vertexMap": [1, 0]
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.morphism_check(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.morphismCheck(body)
```

**HTTP 200 · example response**

```json
{"status": "ok", "data": {"ordinaryMorphism": true, "algebra": "identity"}}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="morphism-compose"></a>

## `POST /v1/morphism.compose`

**Compose two checked morphisms** · Compute

Check the source-to-middle and middle-to-target vertex maps, form their composite, then check the composite against the original source and final target.

**Bearer** · application/json / Python `morphism_compose` · JavaScript `morphismCompose`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `source` | [PatternInput](#model-PatternInput) | Initial pattern. |
| `middle` | [PatternInput](#model-PatternInput) | Shared intermediate pattern. |
| `target` | [PatternInput](#model-PatternInput) | Final pattern. |
| `first` | [VertexMap](#model-VertexMap) | One middle index per source vertex. |
| `second` | [VertexMap](#model-VertexMap) | One target index per middle vertex. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `vertexMap` | [VertexMap](#model-VertexMap) | The checked composite. Entry i equals second[first[i]]. |
| `ordinaryMorphism` | true | Both input maps and their composition passed the morphism checks. |

The composite vertex map lists second[first[i]] for every source vertex i. The ordinaryMorphism flag confirms validation.

> All three patterns must meet the dimension, broadcast, clock-order and edge conditions of morphism.check. A bad leg gives HTTP 422.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/morphism.compose`

```json
{
  "first": [1, 0],
  "middle": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  },
  "second": [1, 0],
  "source": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  },
  "target": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  }
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/morphism.compose" <<'JSON'
{
  "first": [1, 0],
  "middle": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  },
  "second": [1, 0],
  "source": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  },
  "target": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  }
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.morphism_compose(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.morphismCompose(body)
```

**HTTP 200 · example response**

```json
{"status": "ok", "data": {"vertexMap": [0, 1], "ordinaryMorphism": true}}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="graph-distance"></a>

## `POST /v1/graph.distance`

**Bound the distance between seed graphs** · Compute

Compute symmetric Hausdorff bounds for vertices and directed edges separately. Point distance adds Euclidean spatial distance to the sum of absolute clock differences. Edge distance adds the two corresponding endpoint distances and the absolute differences of both label coefficients, capped at one.

**Bearer** · application/json / Python `graph_distance` · JavaScript `graphDistance`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `source` | [MetricPattern](#model-MetricPattern) | First dense seed graph. |
| `target` | [MetricPattern](#model-MetricPattern) | Second dense seed graph with the same d and m. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `vertices` | [DistanceBounds](#model-DistanceBounds) | Vertex-set distance. |
| `edges` | [DistanceBounds](#model-DistanceBounds) | Directed-edge-set distance. |
| `graph` | [DistanceBounds](#model-DistanceBounds) | Sum of the vertex and edge bounds. |

Each component has rational lower and upper bounds. Two empty edge sets give zero edge distance. Exactly one empty edge set gives one.

> Each spatial square root uses up to 27 bisections of [0, 8]. Dense patterns are limited to 16 vertices and 32 edges apiece. The metric ignores affine maps, clock ceilings and memory after validation.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/graph.distance`

```json
{
  "source": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  },
  "target": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  }
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/graph.distance" <<'JSON'
{
  "source": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  },
  "target": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  }
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.graph_distance(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.graphDistance(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "vertices": {"lower": ["0", "1"], "upper": ["0", "1"]},
    "edges": {"lower": ["1", "1"], "upper": ["1", "1"]},
    "graph": {"lower": ["1", "1"], "upper": ["1", "1"]}
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="quotient-lift"></a>

## `POST /v1/quotient.lift`

**Lift a class path to a directed walk** · Compute

Find a sequence of concrete vertices in the requested classes, connected by directed edges. The search retains one witness for each reachable ending vertex and accepts any edge label.

**Bearer** · application/json / Python `quotient_lift` · JavaScript `quotientLift`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `pattern` | [PatternInput](#model-PatternInput) | Seed graph for the walk. |
| `classes` | array[1–128] of integer 0–999999999999 | One nonnegative class identifier per vertex. Identifiers may repeat or have gaps. |
| `path` | array[1–128] of integer 0–999999999999 | Nonempty sequence of class identifiers. Each must occur in classes. |

### HTTP 200 / data

| Field | Shape |
| --- | --- |
| `data` | {lifted, vertices} or {lifted, failedAt} |

A lift gives one witness of the same length as the class path. Failure gives the first unreachable position in failedAt, with HTTP 200.

> A separate edge for every class transition need not yield a continuous walk. An unknown class, empty path or wrong classes length gives HTTP 422.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/quotient.lift`

```json
{
  "classes": [0, 0],
  "path": [0, 0, 0, 0],
  "pattern": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  }
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/quotient.lift" <<'JSON'
{
  "classes": [0, 0],
  "path": [0, 0, 0, 0],
  "pattern": {
    "T": [["0", "1"]],
    "bits": "",
    "d": 1,
    "edges": [
      {"dst": 1, "label": [["0", "1"], ["1", "1"]], "src": 0},
      {"dst": 0, "label": [["0", "1"], ["1", "1"]], "src": 1}
    ],
    "m": 1,
    "maps": [
      {"matrix": [[["1", "3"]]], "offset": [["0", "1"]]},
      {"matrix": [[["1", "3"]]], "offset": [["2", "3"]]}
    ],
    "vertices": [{"t": [["0", "1"]], "x": [["0", "1"]]}, {"t": [["0", "1"]], "x": [["1", "1"]]}]
  }
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.quotient_lift(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.quotientLift(body)
```

**HTTP 200 · example response**

```json
{"status": "ok", "data": {"lifted": true, "vertices": [1, 0, 1, 0]}}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="dual-product"></a>

## `POST /v1/dual.product`

**Multiply dual labels** · Compute

Fold a list of labels in the algebra with ε² = 0. The product of [a, b] and [c, d] is [ac, ad + bc].

**Bearer** · application/json / Python `dual_product` · JavaScript `dualProduct`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `labels` | array[0–256] of [DualLabel](#model-DualLabel) | Sequence of scalar and infinitesimal pairs. Each coefficient is itself a rational pair. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `data` | array[2] of [RationalResult](#model-RationalResult) | Scalar and infinitesimal coefficients of the product. |

The data array contains the two rational coefficients directly. An empty input gives the multiplicative identity [1, 0].

> Two purely infinitesimal factors make the entire product zero. Use this operation to evaluate a concrete list of edge labels.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/dual.product`

```json
{"labels": [[["0", "1"], ["1", "1"]], [["0", "1"], ["1", "1"]]]}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/dual.product" <<'JSON'
{"labels": [[["0", "1"], ["1", "1"]], [["0", "1"], ["1", "1"]]]}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.dual_product(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.dualProduct(body)
```

**HTTP 200 · example response**

```json
{"status": "ok", "data": [["0", "1"], ["0", "1"]]}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="clifford-product"></a>

## `POST /v1/clifford.product`

**Multiply Clifford elements** · Compute

Multiply left by right using orthogonal generators. Generator k squares to squares[k], and exchanging distinct generators changes the sign. Each mask pair contributes to its bitwise XOR index.

**Bearer** · application/json / Python `clifford_product` · JavaScript `cliffordProduct`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `squares` | array[0–5] of [Rational](#model-Rational) | One rational square per generator. The length sets n. Zero squares are allowed. |
| `left` | [MaskCoefficients](#model-MaskCoefficients) | Left factor in bit-mask order. |
| `right` | [MaskCoefficients](#model-MaskCoefficients) | Right factor in bit-mask order. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `coefficients` | array[1–32] of [RationalResult](#model-RationalResult) | Exactly 2^n rational coefficients in the same mask order as the operands. |

The coefficient vector is in increasing mask order. With two generators this order is 1, e₀, e₁, e₀e₁.

> Factor order matters. Include explicit zero coefficients. With no generators, supply one scalar coefficient per operand.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/clifford.product`

```json
{
  "left": [["0", "1"], ["0", "1"], ["0", "1"], ["1", "1"]],
  "right": [["0", "1"], ["0", "1"], ["1", "1"], ["0", "1"]],
  "squares": [["1", "1"], ["-1", "1"]]
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/clifford.product" <<'JSON'
{
  "left": [["0", "1"], ["0", "1"], ["0", "1"], ["1", "1"]],
  "right": [["0", "1"], ["0", "1"], ["1", "1"], ["0", "1"]],
  "squares": [["1", "1"], ["-1", "1"]]
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.clifford_product(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.cliffordProduct(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {"coefficients": [["0", "1"], ["-1", "1"], ["0", "1"], ["0", "1"]]}
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="stage-product"></a>

## `POST /v1/stage.product`

**Multiply stage elements** · Compute

Multiply elements in a commutative algebra of square-zero variables. Terms sharing any generator vanish. Disjoint masks contribute to the index for their union.

**Bearer** · application/json / Python `stage_product` · JavaScript `stageProduct`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `degree` | integer 0–5 | Number n of independent square-zero generators. |
| `left` | [MaskCoefficients](#model-MaskCoefficients) | Left factor in bit-mask order. |
| `right` | [MaskCoefficients](#model-MaskCoefficients) | Right factor in bit-mask order. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `coefficients` | array[1–32] of [RationalResult](#model-RationalResult) | Exactly 2^n rational coefficients in the same mask order as the operands. |

The result contains all 2^n mask coefficients, including zeros. Degree one reproduces dual multiplication.

> Distinct generators commute. Their mixed product can survive even though each individual square vanishes.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/stage.product`

```json
{
  "degree": 2,
  "left": [["0", "1"], ["1", "1"], ["0", "1"], ["0", "1"]],
  "right": [["0", "1"], ["0", "1"], ["1", "1"], ["0", "1"]]
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/stage.product" <<'JSON'
{
  "degree": 2,
  "left": [["0", "1"], ["1", "1"], ["0", "1"], ["0", "1"]],
  "right": [["0", "1"], ["0", "1"], ["1", "1"], ["0", "1"]]
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.stage_product(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.stageProduct(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {"coefficients": [["0", "1"], ["0", "1"], ["0", "1"], ["1", "1"]]}
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="algebra-check"></a>

## `POST /v1/algebra.check`

**Check a multiplication table** · Compute

Test both unit identities and associativity on a rational basis. The outer length n of the table sets the dimension.

**Bearer** · application/json / Python `algebra_check` · JavaScript `algebraCheck`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `unit` | array[1–6] of [Rational](#model-Rational) | Exactly n rational coordinates of the proposed two-sided identity. |
| `table` | array[1–6] of array[1–6] of array[1–6] of [Rational](#model-Rational) | Cubic n × n × n array with 1 ≤ n ≤ 6. Entry table[i][j][k] is the coefficient of basis element k in the ordered product of elements i and j. |

### HTTP 200 / data

| Field | Shape |
| --- | --- |
| `data` | {valid, basis} or {valid, law, indices} or {valid, law, indices} |

A valid algebra returns its basis size. Otherwise the service reports the first failed law and a zero-based counterexample.

> A failed law is an HTTP 200 result with valid false. Inconsistent tensor dimensions give HTTP 422. Commutativity is outside this test.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/algebra.check`

```json
{
  "table": [
    [[["1", "1"], ["0", "1"]], [["0", "1"], ["1", "1"]]],
    [[["0", "1"], ["1", "1"]], [["0", "1"], ["0", "1"]]]
  ],
  "unit": [["1", "1"], ["0", "1"]]
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/algebra.check" <<'JSON'
{
  "table": [
    [[["1", "1"], ["0", "1"]], [["0", "1"], ["1", "1"]]],
    [[["0", "1"], ["1", "1"]], [["0", "1"], ["0", "1"]]]
  ],
  "unit": [["1", "1"], ["0", "1"]]
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.algebra_check(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.algebraCheck(body)
```

**HTTP 200 · example response**

```json
{"status": "ok", "data": {"valid": true, "basis": 2}}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="horn-close"></a>

## `POST /v1/horn.close`

**Close a signed Horn rule set** · Compute

Compute the least fixed point from explicit evidence. For m atoms, token i supports atom i and token m + i supports its negation, with 0 ≤ i < m. Each round fires all rules whose premises were known at the start of that round.

**Bearer** · application/json / Python `horn_close` · JavaScript `hornClose`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `atoms` | integer 1–32 | Number m of unsigned atoms, giving 2m possible signed tokens. |
| `seeds` | array[0–64] of integer 0–63 | Distinct initial tokens in [0, 2m). Both signs may be present. Unique entries. |
| `rules` | array[0–128] of [HornRule](#model-HornRule) | Ordered implications. All premises of a rule must hold. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `closed` | array[0–64] of integer 0–63 | All established signed tokens, including seeds, in increasing order. Unique entries. |
| `support` | array[1–32] of [HornSupport](#model-HornSupport) | One support state per unsigned atom, in atom order. |
| `rounds` | integer 0–64 | Number of rounds that added at least one token. |
| `steps` | array[0–64] of [HornStep](#model-HornStep) | One witness for each newly derived token, ordered by round and then rule index. |

Use `support[i]` to distinguish inconsistent evidence from missing evidence. Follow `steps` back to the rules and seeds for an explanation.

> A contradiction supports both signs of that atom. Unrelated conclusions still require a rule or seed. Duplicate seeds or repeated premises within one rule fail validation.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/horn.close`

```json
{
  "atoms": 3,
  "rules": [
    {"head": 1, "premises": [0]},
    {"head": 2, "premises": [1]},
    {"head": 4, "premises": [3]},
    {"head": 5, "premises": [4, 2]},
    {"head": 4, "premises": [5, 0]},
    {"head": 5, "premises": [3, 1]}
  ],
  "seeds": [0, 3]
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/horn.close" <<'JSON'
{
  "atoms": 3,
  "rules": [
    {"head": 1, "premises": [0]},
    {"head": 2, "premises": [1]},
    {"head": 4, "premises": [3]},
    {"head": 5, "premises": [4, 2]},
    {"head": 4, "premises": [5, 0]},
    {"head": 5, "premises": [3, 1]}
  ],
  "seeds": [0, 3]
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.horn_close(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.hornClose(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "closed": [0, 1, 2, 3, 4, 5],
    "support": ["both", "both", "both"],
    "rounds": 2,
    "steps": [
      {"atom": 1, "rule": 0, "round": 1},
      {"atom": 4, "rule": 2, "round": 1},
      {"atom": 2, "rule": 1, "round": 2},
      {"atom": 5, "rule": 5, "round": 2}
    ]
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="belief-update"></a>

## `POST /v1/belief.update`

**Update a belief from observation and feedback** · Compute

Condition the next-state distribution on both signals for a fixed action. Multiply counts exactly. For successor j use w[j] = observation[j] × Σᵢ (prior[i] × transition[i][j] × feedback[i][j]), then let Z be the sum of w.

**Bearer** · application/json / Python `belief_update` · JavaScript `beliefUpdate`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `scale` | integer 1–1000000 | Common positive denominator for the input counts. |
| `prior` | array[1–64] of integer 0–1000000 | Prior counts for n states, summing to scale. Its length sets n. |
| `transition` | array[1–64] of array[1–64] of integer 0–1000000 | n × n counts from current state i to next state j. Every row sums to scale. |
| `observation` | array[1–64] of integer 0–1000000 | n likelihood counts for the observed symbol given each successor j. Each count is at most scale. |
| `feedback` | array[1–64] of array[1–64] of integer 0–1000000 | n × n likelihood counts for the feedback given the observation and transition i → j. Each count is at most scale. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `evidenceMass` | [RationalResult](#model-RationalResult) | Joint evidence probability Z / scale⁴. |
| `posterior` | array[1–64] of [RationalResult](#model-RationalResult) | Normalized successor probabilities w[j] / Z, in state order. |

The posterior entries sum to one. Observation and feedback describe likelihoods of the received signals and need no row normalization.

> If Z is zero, the model gives the evidence zero mass. The request fails with HTTP 422. There is no fallback posterior.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/belief.update`

```json
{
  "feedback": [[4, 4], [16, 16]],
  "observation": [20, 20],
  "prior": [10, 10],
  "scale": 20,
  "transition": [[15, 5], [5, 15]]
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/belief.update" <<'JSON'
{
  "feedback": [[4, 4], [16, 16]],
  "observation": [20, 20],
  "prior": [10, 10],
  "scale": 20,
  "transition": [[15, 5], [5, 15]]
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.belief_update(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.beliefUpdate(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {"evidenceMass": ["1", "2"], "posterior": [["7", "20"], ["13", "20"]]}
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="safety-viable"></a>

## `POST /v1/safety.viable`

**Find the safe states of a fixed policy** · Compute

Start with the safe set. At each round remove every state with a positive transition to a state outside the remaining set. Repeat until the set stops changing.

**Bearer** · application/json / Python `safety_viable` · JavaScript `safetyViable`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `states` | integer 1–64 | Number of states n. States are indexed from 0 to n − 1. |
| `transition` | array[1–64] of array[1–64] of integer 0–1000000 | n × n transition weights. Row i describes successors of i and must contain a positive weight. Rows may have different totals. |
| `safe` | array[0–64] of integer 0–63 | Distinct safe state indices, each below n. An empty list is valid. Unique entries. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `viable` | array[0–64] of integer 0–63 | Largest subset of safe closed under all positive-weight transitions, in increasing order. Unique entries. |
| `removed` | array[0–64] of array[1–64] of integer 0–63 | One ascending list per removal round. Initially unsafe states are omitted. |

An empty `removed` means the input safe set was already closed. An empty `viable` means no initially safe state survived.

> Any positive weight can rule out a state. Include failure branches. For a choice among actions in each state, use `control.invariant`.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/safety.viable`

```json
{
  "safe": [0, 1, 2],
  "states": 4,
  "transition": [[0, 1, 0, 0], [0, 1, 0, 1], [0, 0, 1, 0], [0, 0, 0, 1]]
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/safety.viable" <<'JSON'
{
  "safe": [0, 1, 2],
  "states": 4,
  "transition": [[0, 1, 0, 0], [0, 1, 0, 1], [0, 0, 1, 0], [0, 0, 0, 1]]
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.safety_viable(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.safetyViable(body)
```

**HTTP 200 · example response**

```json
{"status": "ok", "data": {"viable": [2], "removed": [[1], [0]]}}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="plan-choose"></a>

## `POST /v1/plan.choose`

**Choose a finite-horizon policy** · Compute

Maximize expected discounted reward by backward induction. Terminal values and rewards use units of 1/scale. For each eligible action add its immediate reward to the discounted expected next value. Compare exact scores and retain the lowest action index on ties.

**Bearer** · application/json / Python `plan_choose` · JavaScript `planChoose`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `scale` | integer 1–1000000 | Common positive denominator for the input counts. |
| `horizon` | integer 0–16 | Number of decision stages. Zero returns terminal values with an empty policy. |
| `discount` | integer 1–1000000 | Discount numerator in [1, scale]. The factor is discount / scale. |
| `terminal` | array[1–16] of integer -1000000–1000000 | Signed terminal value counts for n states. Its length sets n. |
| `actions` | array[1–8] of [PlanAction](#model-PlanAction) | Ordered action definitions. Each uses the same n states. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `values` | array[1–16] of [RationalResult](#model-RationalResult) | Optimal initial values, one reduced rational per starting state. |
| `policy` | array[0–16] of array[1–16] of integer 0–7 | horizon × n action indices, earliest decision first. Entry [t][i] selects the action for state i at stage t. |

Use the first policy row for the current decision when the horizon is positive. Later rows apply after observing the next state.

> For a positive horizon every state needs an eligible action, even if unreachable. The calculation returns a policy without executing it.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/plan.choose`

```json
{
  "actions": [
    {"allowed": [true, true], "reward": [0, 0], "transition": [[10, 0], [0, 10]]},
    {"allowed": [true, false], "reward": [-5, 0], "transition": [[2, 8], [0, 10]]}
  ],
  "discount": 9,
  "horizon": 2,
  "scale": 10,
  "terminal": [0, 20]
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/plan.choose" <<'JSON'
{
  "actions": [
    {"allowed": [true, true], "reward": [0, 0], "transition": [[10, 0], [0, 10]]},
    {"allowed": [true, false], "reward": [-5, 0], "transition": [[2, 8], [0, 10]]}
  ],
  "discount": 9,
  "horizon": 2,
  "scale": 10,
  "terminal": [0, 20]
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.plan_choose(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.planChoose(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {"values": [["2413", "2500"], ["81", "50"]], "policy": [[1, 0], [1, 0]]}
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="risk-select"></a>

## `POST /v1/risk.select`

**Measure coverage and conditional loss** · Compute

Treat each row as equally likely. Retain rows where the score is at least the threshold, including equality. Report how often a row is accepted and the mean scaled loss among accepted rows.

**Bearer** · application/json / Python `risk_select` · JavaScript `riskSelect`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `scale` | integer 1–1000000 | Common positive denominator for the input counts. |
| `threshold` | integer 0–1000000 | Minimum accepted score count, at most scale. |
| `scores` | array[1–4096] of integer 0–1000000 | n score counts in [0, scale]. |
| `losses` | array[1–4096] of integer 0–1000000 | Exactly n nonnegative loss counts in matching order. A loss count may exceed scale. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `status` | covered \| noCoverage | Whether at least one sample was retained. |
| `accepted` | integer 0–4096 | Number k of accepted rows. |
| `coverage` | [RationalResult](#model-RationalResult) | Accepted proportion k / n. |
| `risk` | [RationalResult](#model-RationalResult) or null | Sum of accepted loss counts divided by scale × k, or null if k is zero. |

Check `data.status` separately from the outer HTTP response status. With `noCoverage`, coverage is zero and conditional risk is undefined.

> Do not replace a null risk with zero. Large losses can produce a risk greater than one.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/risk.select`

```json
{"losses": [10, 0], "scale": 10, "scores": [9, 1], "threshold": 5}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/risk.select" <<'JSON'
{"losses": [10, 0], "scale": 10, "scores": [9, 1], "threshold": 5}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.risk_select(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.riskSelect(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {"status": "covered", "accepted": 1, "coverage": ["1", "2"], "risk": ["1", "1"]}
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="policy-check"></a>

## `POST /v1/policy.check`

**Combine verifier judgments** · Compute

Evaluate each supplied check and combine checks within a bundle by conjunction. A rejection dominates, and every member must accept for the bundle to accept. Combine alternative bundles by disjunction. Any acceptance suffices, and rejection requires all alternatives to reject. Other combinations remain unresolved.

**Bearer** · application/json / Python `policy_check` · JavaScript `policyCheck`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `checks` | array[0–64] of [PolicyCheck](#model-PolicyCheck) | Ordered checks with distinct kinds. Their zero-based positions are used in the bundles. |
| `mandatory` | array[0–64] of integer 0–63 | Distinct indices into checks for the required bundle. Unique entries. |
| `alternatives` | array[0–64] of array[0–64] of integer 0–63 | Up to 64 bundles. Each holds distinct valid check indices. An index may occur in different bundles. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `aggregate` | accept \| reject \| unresolved | Conjunction of the mandatory verdict and the combined alternatives. |
| `mandatory` | accept \| reject \| unresolved | Verdict for the mandatory bundle. |
| `checks` | array[0–64] of accept \| reject \| unresolved | Effective individual verdicts in input order. |
| `alternatives` | array[0–64] of accept \| reject \| unresolved | One verdict for each alternative bundle, in input order. |

An empty bundle accepts. With no alternatives, only the mandatory bundle decides the aggregate. An empty alternative bundle satisfies the alternatives.

> The service aggregates supplied judgments. An accept result grants no permissions and proves no verifier actually ran.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/policy.check`

```json
{
  "alternatives": [[2], [3, 4]],
  "checks": [
    {
      "applicability": "yes",
      "binding": true,
      "kind": "provenance",
      "verdict": "accept"
    },
    {"applicability": "yes", "binding": true, "kind": "policy", "verdict": "accept"},
    {"applicability": "no", "binding": true, "kind": "proof", "verdict": "missing"},
    {
      "applicability": "yes",
      "binding": true,
      "kind": "symmetry",
      "verdict": "accept"
    },
    {
      "applicability": "yes",
      "binding": true,
      "kind": "graphRewrite",
      "verdict": "accept"
    }
  ],
  "mandatory": [0, 1]
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/policy.check" <<'JSON'
{
  "alternatives": [[2], [3, 4]],
  "checks": [
    {
      "applicability": "yes",
      "binding": true,
      "kind": "provenance",
      "verdict": "accept"
    },
    {"applicability": "yes", "binding": true, "kind": "policy", "verdict": "accept"},
    {"applicability": "no", "binding": true, "kind": "proof", "verdict": "missing"},
    {
      "applicability": "yes",
      "binding": true,
      "kind": "symmetry",
      "verdict": "accept"
    },
    {
      "applicability": "yes",
      "binding": true,
      "kind": "graphRewrite",
      "verdict": "accept"
    }
  ],
  "mandatory": [0, 1]
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.policy_check(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.policyCheck(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "aggregate": "accept",
    "mandatory": "accept",
    "alternatives": ["reject", "accept"],
    "checks": ["accept", "accept", "reject", "accept", "accept"]
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="anchor-predict"></a>

## `POST /v1/anchor.predict`

**Look up labels in a supplied partition** · Compute

Take the class of the query item and gather distinct labels from all anchors whose items have the same class. The caller supplies the partition.

**Bearer** · application/json / Python `anchor_predict` · JavaScript `anchorPredict`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `classes` | array[1–2048] of integer 0–999999999999 | Class identifier for each item. Equal identifiers put items in the same class. |
| `anchors` | array[0–2048] of [integer 0–2047, integer 0–999999999999] | Pairs [item index, label]. Each index must be smaller than the length of classes. |
| `query` | integer 0–2047 | Zero-based item index within classes. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `state` | missing \| anchored \| conflict | Missing for zero distinct labels, anchored for exactly one, conflict for more than one. |
| `labels` | array[0–2048] of integer 0–999999999999 | Distinct labels observed for the query class. Unique entries. |
| `allClassesCovered` | boolean | True if every class in the partition has at least one anchor. |

Use the sole label only when `state` is `anchored`. Class coverage measures the whole partition independently of agreement.

> Repeating a label adds no votes. Conflicting labels are returned together without a tie-break.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/anchor.predict`

```json
{"anchors": [[0, 4], [2, 6]], "classes": [0, 0, 1, 2], "query": 1}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/anchor.predict" <<'JSON'
{"anchors": [[0, 4], [2, 6]], "classes": [0, 0, 1, 2], "query": 1}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.anchor_predict(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.anchorPredict(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {"state": "anchored", "labels": [4], "allClassesCovered": false}
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="control-invariant"></a>

## `POST /v1/control.invariant`

**Find a controlled invariant and its policy** · Compute

Assume full state observation. Repeatedly remove states for which no action keeps every possible successor inside the remaining safe subset. The result is the greatest controlled invariant.

**Bearer** · application/json / Python `control_invariant` · JavaScript `controlInvariant`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `states` | integer 1–64 | Number of states n. States are indexed from 0 to n − 1. |
| `safe` | array[0–64] of integer 0–63 | Distinct safe state indices, each below n. An empty list is valid. Unique entries. |
| `actions` | array[1–64] of array[0–16] of array[1–64] of integer 0–63 | One row per state. Each row has zero to 16 actions. Each action lists 1 to n successor indices below n. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `invariant` | array[0–64] of integer 0–63 | Surviving state indices in ascending order. Unique entries. |
| `actions` | array[0–64] of integer 0–15 | First qualifying action index in each surviving state’s own row. Aligned with invariant. |

For position k, take state `invariant[k]` and select `actions[k]` from that state’s input action list. All its successors remain inside the invariant.

> A state with no actions is eliminated. Successors are possibilities without probabilities. Repeated successors are allowed within the length limit.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/control.invariant`

```json
{"actions": [[[0, 2], [1]], [[0]], [[2]]], "safe": [0, 1], "states": 3}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/control.invariant" <<'JSON'
{"actions": [[[0, 2], [1]], [[0]], [[2]]], "safe": [0, 1], "states": 3}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.control_invariant(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.controlInvariant(body)
```

**HTTP 200 · example response**

```json
{"status": "ok", "data": {"invariant": [0, 1], "actions": [1, 0]}}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="trace-law"></a>

## `POST /v1/trace.law`

**Compute a binary history distribution** · Compute

Expand a binary probability tree in history order. If a prefix has mass p and conditional count r, its zero branch receives p × (scale − r) / scale and its one branch receives p × r / scale.

**Bearer** · application/json / Python `trace_law` · JavaScript `traceLaw`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `scale` | integer 1–1000000 | Common positive denominator for the input counts. |
| `levels` | array[0–10] of array[1–512] of integer 0–1000000 | Row t has exactly 2^t counts in [0, scale] for the next bit being one, indexed by the t-bit history. Row zero contains one count. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `mass` | array[1–1024] of [RationalResult](#model-RationalResult) | One exact probability for each complete history in lexicographic binary order. The first observed bit is most significant. |
| `length` | integer 0–10 | Number of input levels, equal to the final history length. |

There are 2^length masses summing to one. With zero levels, the empty history has mass one.

> Even a zero-probability prefix needs a conditional entry to preserve the full row shape.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/trace.law`

```json
{"levels": [[2], [1, 3], [0, 1, 3, 4]], "scale": 4}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/trace.law" <<'JSON'
{"levels": [[2], [1, 3], [0, 1, 3, 4]], "scale": 4}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.trace_law(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.traceLaw(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "length": 3,
    "mass": [
      ["3", "8"],
      ["0", "1"],
      ["3", "32"],
      ["1", "32"],
      ["1", "32"],
      ["3", "32"],
      ["0", "1"],
      ["3", "8"]
    ]
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="causal-solve"></a>

## `POST /v1/causal.solve`

**Solve a binary structural system** · Compute

Enumerate all assignments in one fixed context. For each variable, match its bit against the equation evaluated at that assignment, except where an intervention replaces the equation with a fixed bit.

**Bearer** · application/json / Python `causal_solve` · JavaScript `causalSolve`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `variables` | integer 1–10 | Number n of binary variables. Variable zero occupies the least significant bit. |
| `equations` | array[1–10] of array[2–1024] of integer 0–1 | Exactly n truth tables of length 2^n. Entry [i][x] gives the right-hand side for variable i at assignment x. |
| `do` | array[0–10] of [integer 0–9, integer 0–1] | Up to n pairs [variable index, fixed bit]. Each index must be below n and appear at most once. Use an empty list for no intervention. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `solutions` | array[0–1024] of integer 0–1023 | All satisfying assignment integers in ascending order, each below 2^n. Unique entries. |
| `unique` | boolean | True exactly when there is one solution. |

Decode variable i in a returned integer x with `(x >> i) & 1`. For example, assignment 1 with two variables sets variable zero to one and variable one to zero.

> An empty solution list and multiple solutions are valid outcomes. Every truth table is validated, including tables replaced by interventions.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/causal.solve`

```json
{"do": [[0, 1]], "equations": [[0, 0, 1, 1], [0, 1, 0, 1]], "variables": 2}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/causal.solve" <<'JSON'
{"do": [[0, 1]], "equations": [[0, 0, 1, 1], [0, 1, 0, 1]], "variables": 2}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.causal_solve(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.causalSolve(body)
```

**HTTP 200 · example response**

```json
{"status": "ok", "data": {"solutions": [3], "unique": true}}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="model-compare"></a>

## `POST /v1/model.compare`

**Compare two sets of predictions** · Compute

Count exact mismatches against one shared label vector. A protected regression occurs at an indexed item that the current model gets right and the candidate gets wrong.

**Bearer** · application/json / Python `model_compare` · JavaScript `modelCompare`

### Request body

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `labels` | array[1–4096] of integer 0–999999999999 | n reference labels, one per evaluation item. |
| `current` | array[1–4096] of integer 0–999999999999 | Exactly n current predictions in reference order. |
| `candidate` | array[1–4096] of integer 0–999999999999 | Exactly n proposed predictions in the same order. |
| `protected` | array[0–4096] of integer 0–4095 | At most n item indices, each below n, for which a new error blocks eligibility. |

### HTTP 200 / data

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `currentErrors` | integer 0–4096 | Number of current prediction errors. |
| `candidateErrors` | integer 0–4096 | Number of candidate prediction errors. |
| `protectedRegressions` | array[0–4096] of integer 0–4095 | Offending protected item indices in supplied order, including repetitions. |
| `eligible` | boolean | True only for strictly fewer total errors and no protected regressions. |

A tie is ineligible. An item that both models get wrong contributes to both error counts and produces no new regression.

> This decision applies to the supplied sample only. It does not update or deploy either model.

### Error responses

| HTTP | Status | Action |
| --- | --- | --- |
| 400 | invalid_json | Malformed JSON, duplicate keys or prohibited numeric syntax. Correct the wire format. |
| 401 | unauthorized | Send the exact Bearer header with the current application token. |
| 413 | too_large | Request or internal operation exceeds its size budget. Split the source or narrow the operation. |
| 415 | content_type | Use the indicated media type. Upload bytes directly. |
| 422 | invalid | Correct the fields or failed domain precondition. A safe detail may appear in data. |
| 503 | unavailable | Dependency, integrity or execution failure. An interrupted write can have an uncertain outcome. |

See the [retry guide](#errors) for recovery steps.

### Examples

`POST /v1/model.compare`

```json
{
  "candidate": [1, 1, 0, 1],
  "current": [1, 0, 1, 0],
  "labels": [1, 1, 0, 0],
  "protected": [3]
}
```

**Bash · set BASE and `FRAKT_API_TOKEN` first**

```bash
curl --noproxy '*' -sS \
  -H @<(printf 'Authorization: Bearer %s\n' "$FRAKT_API_TOKEN") \
  -H 'Content-Type: application/json' \
  --data-binary @- "$BASE/v1/model.compare" <<'JSON'
{
  "candidate": [1, 1, 0, 1],
  "current": [1, 0, 1, 0],
  "labels": [1, 1, 0, 0],
  "protected": [3]
}
JSON
```

Use the [client setup](#clients). Pass the request object as body, a File as file, or the saved ID as receipt. Python file examples use pathlib.Path.

**Python · Frakt**

```python
result = api.model_compare(body)
```

**JavaScript · FraktClient**

```javascript
const result = await api.modelCompare(body)
```

**HTTP 200 · example response**

```json
{
  "status": "ok",
  "data": {
    "currentErrors": 2,
    "candidateErrors": 1,
    "protectedRegressions": [3],
    "eligible": false
  }
}
```

[Endpoint directory](#directory) · [Model dictionary](#models) · [Back to top](#home)

<a id="models"></a>

## Model dictionary

Fields are required unless marked optional. Array bounds give the number of entries, not the last valid index. A range is inclusive. Select a named type to inspect it. For formal validation use the accompanying OpenAPI 3.1 document.

- [AddressWord](#model-AddressWord) · [AffineMap](#model-AffineMap) · [AlgebraReport](#model-AlgebraReport) · [AnswerGraph](#model-AnswerGraph)
- [AnswerNode](#model-AnswerNode) · [BlockResult](#model-BlockResult) · [BroadcastPattern](#model-BroadcastPattern) · [Citation](#model-Citation)
- [DistanceBounds](#model-DistanceBounds) · [DocumentName](#model-DocumentName) · [DocumentRecord](#model-DocumentRecord) · [DualLabel](#model-DualLabel)
- [EncodedDocument](#model-EncodedDocument) · [EntityRecord](#model-EntityRecord) · [EvalResult](#model-EvalResult) · [EvaluatePayload](#model-EvaluatePayload)
- [ExtractedDocument](#model-ExtractedDocument) · [Fact](#model-Fact) · [FileName](#model-FileName) · [GraphTerm](#model-GraphTerm)
- [HornRule](#model-HornRule) · [HornStep](#model-HornStep) · [HornSupport](#model-HornSupport) · [ImageCoordinates](#model-ImageCoordinates)
- [ImagePoint](#model-ImagePoint) · [InferenceQuery](#model-InferenceQuery) · [InferenceResult](#model-InferenceResult) · [IngestResult](#model-IngestResult)
- [JoinWitness](#model-JoinWitness) · [LiftReport](#model-LiftReport) · [MaskCoefficients](#model-MaskCoefficients) · [MessageEnvelope](#model-MessageEnvelope)
- [MessageRecord](#model-MessageRecord) · [MetricPattern](#model-MetricPattern) · [OrbitEdge](#model-OrbitEdge) · [OrbitVertex](#model-OrbitVertex)
- [PassageHit](#model-PassageHit) · [PassagePayload](#model-PassagePayload) · [PassageRecord](#model-PassageRecord) · [Pattern](#model-Pattern)
- [PatternComposition](#model-PatternComposition) · [PatternEdge](#model-PatternEdge) · [PatternGraph](#model-PatternGraph) · [PatternInput](#model-PatternInput)
- [PatternNode](#model-PatternNode) · [PatternRelation](#model-PatternRelation) · [PatternReport](#model-PatternReport) · [PatternVertex](#model-PatternVertex)
- [PlanAction](#model-PlanAction) · [PolicyCheck](#model-PolicyCheck) · [ProbeRecord](#model-ProbeRecord) · [ProductCoefficients](#model-ProductCoefficients)
- [ProofCertificate](#model-ProofCertificate) · [ProofReplay](#model-ProofReplay) · [Rational](#model-Rational) · [RationalResult](#model-RationalResult)
- [ReaderRecord](#model-ReaderRecord) · [RuleTriple](#model-RuleTriple) · [SearchResult](#model-SearchResult) · [Snapshot](#model-Snapshot)
- [SnapshotCommit](#model-SnapshotCommit) · [SnapshotReceipt](#model-SnapshotReceipt) · [StableName](#model-StableName) · [StoredRecord](#model-StoredRecord)
- [Triple](#model-Triple) · [VersionPin](#model-VersionPin) · [VertexMap](#model-VertexMap) · [WordImage](#model-WordImage)

<a id="schema-AddressWord"></a>

<a id="model-AddressWord"></a>

### AddressWord

**array[0–32] of integer 0–15** Zero-based indices into maps. The rightmost map acts first. An empty array leaves the seed unchanged.

<a id="schema-AffineMap"></a>

<a id="model-AffineMap"></a>

### AffineMap

The map x ↦ Ax + b must contract in the maximum norm and send the unit cube into itself.

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `matrix` | array[1–32] of array[1–32] of [Rational](#model-Rational) | Row-major d × d matrix A. Every absolute row sum must be strictly less than one. |
| `offset` | array[1–32] of [Rational](#model-Rational) | Translation b of length d. Each b[i] plus the sum of negative entries in row i must be ≥ 0, and b[i] plus the sum of positive entries must be ≤ 1. |

<a id="schema-AlgebraReport"></a>

<a id="model-AlgebraReport"></a>

### AlgebraReport

#### Variant 1

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `valid` | true | All unit and associativity identities hold. |
| `basis` | integer 1–6 | Number of basis vectors. |

#### Variant 2

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `valid` | false |  |
| `law` | unit |  |
| `indices` | array[2] of integer 0–5 | Failed identity at basis vector i and output coordinate k, reported as [i, k]. |

#### Variant 3

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `valid` | false |  |
| `law` | associativity |  |
| `indices` | array[4] of integer 0–5 | Failure on basis triple (i, j, k) at output coordinate h, reported as [i, j, k, h]. |

<a id="schema-AnswerGraph"></a>

<a id="model-AnswerGraph"></a>

### AnswerGraph

| Field | Shape |
| --- | --- |
| `nodes` | array[≥ 1] of [AnswerNode](#model-AnswerNode) |
| `edges` | array[≥ 0] of {from, to, relation} |

<a id="schema-AnswerNode"></a>

<a id="model-AnswerNode"></a>

### AnswerNode

#### Variant 1

| Field | Shape |
| --- | --- |
| `id` | "question" |
| `type` | "question" |
| `label` | string |

#### Variant 2

| Field | Shape |
| --- | --- |
| `id` | string |
| `type` | "answer" |
| `rank` | integer 1–3 |
| `label` | string |

#### Variant 3

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `id` | string |  |
| `type` | "passage" |  |
| `label` | string |  |
| `workspace` | [StableName](#model-StableName) | Use 1–32 ASCII letters, digits or hyphens. Names are case-sensitive. |
| `version` | integer ≥ 1 |  |
| `role` | "messaging" |  |
| `record` | [StableName](#model-StableName) | Use 1–32 ASCII letters, digits or hyphens. Names are case-sensitive. |
| `part` | integer ≥ 1 |  |
| `parts` | integer ≥ 1 |  |

#### Variant 4

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `id` | string |  |
| `type` | "frakt" |  |
| `label` | string |  |
| `workspace` | [StableName](#model-StableName) | Use 1–32 ASCII letters, digits or hyphens. Names are case-sensitive. |
| `version` | integer ≥ 1 |  |
| `role` | agentic \| generative |  |
| `record` | [StableName](#model-StableName) | Use 1–32 ASCII letters, digits or hyphens. Names are case-sensitive. |

<a id="schema-BlockResult"></a>

<a id="model-BlockResult"></a>

### BlockResult

Evaluation of a selected block in the canonical document encoding.

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `source` | reader |  |
| `target` | document |  |
| `correlation` | [StableName](#model-StableName) | Workspace of the encoded passage. |
| `point` | [ImagePoint](#model-ImagePoint) | Exact coordinates, seed clock and cylinder diameter bound. |
| `patternReport` | [PatternReport](#model-PatternReport) | Validation report for the target pattern. |
| `block` | integer 0–11999 | Requested zero-based block index. |
| `blocks` | integer 1–12000 | Number of four-byte blocks, rounding up. |
| `word` | array[8–32] of integer 0–1 | Eight bits per UTF-8 byte, highest bit first. A final short block is unpadded. |

<a id="schema-BroadcastPattern"></a>

<a id="model-BroadcastPattern"></a>

### BroadcastPattern

A compact representation of a repeated scalar system. The service computes one axis and keeps the repeat count as text.

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `broadcast` | string | Positive dimension as decimal text without leading zeros, limited by the request byte budget. |
| `axis` | {d, m, T, bits, vertices, edges, maps} | A dense one-dimensional pattern. All spatial coordinates share its maps, seed and word. Clocks remain unchanged. |

<a id="schema-Citation"></a>

<a id="model-Citation"></a>

### Citation

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `edge` | string | Handle in pattern_matches. |
| `workspace` | [StableName](#model-StableName) | Use 1–32 ASCII letters, digits or hyphens. Names are case-sensitive. |
| `version` | 1 |  |
| `record` | "source" |  |
| `name` | string |  |
| `sourceId` | [GraphTerm](#model-GraphTerm) | Identifier of the source record. |

<a id="schema-DistanceBounds"></a>

<a id="model-DistanceBounds"></a>

### DistanceBounds

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `lower` | [RationalResult](#model-RationalResult) | Inclusive lower endpoint. |
| `upper` | [RationalResult](#model-RationalResult) | Inclusive upper endpoint. Equal endpoints give an exact result. |

<a id="schema-DocumentName"></a>

<a id="model-DocumentName"></a>

### DocumentName

**string 1–255** Base filename with no slashes, backslashes or characters below U+0020.

<a id="schema-DocumentRecord"></a>

<a id="model-DocumentRecord"></a>

### DocumentRecord

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `name` | document |  |
| `role` | generative |  |
| `pattern` | [Pattern](#model-Pattern) | Dense finite presentation of an iterated function system (IFS), with clocks and a directed seed graph. |

<a id="schema-DualLabel"></a>

<a id="model-DualLabel"></a>

### DualLabel

**array[2] of [Rational](#model-Rational)** Ordered pair of rational coefficients [a, b] representing a + bε, where ε² = 0.

<a id="schema-EncodedDocument"></a>

<a id="model-EncodedDocument"></a>

### EncodedDocument

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `requestId` | encode-v1 | Stable request identifier for this initial import. |
| `expected` | 0 | This command creates a workspace. |
| `records` | [[ReaderRecord](#model-ReaderRecord), [DocumentRecord](#model-DocumentRecord), [PassageRecord](#model-PassageRecord), [ProbeRecord](#model-ProbeRecord)] | Four records in a fixed order. Preserve all four and their order for block evaluation. |

<a id="schema-EntityRecord"></a>

<a id="model-EntityRecord"></a>

### EntityRecord

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `name` | [StableName](#model-StableName) | Stable record name within its workspace. |
| `role` | agentic \| generative | An agent or generator. Neither accepts an envelope. |
| `pattern` | [PatternInput](#model-PatternInput) | The record’s validated pattern. |

<a id="schema-EvalResult"></a>

<a id="model-EvalResult"></a>

### EvalResult

Evaluation of the stored seed and address.

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `source` | [StableName](#model-StableName) | Agent that sent the evaluation request. |
| `target` | [StableName](#model-StableName) | Generative record whose pattern was evaluated. |
| `correlation` | [StableName](#model-StableName) | Correlation identifier from the stored envelope. |
| `point` | [ImagePoint](#model-ImagePoint) | Exact coordinates, seed clock and cylinder diameter bound. |
| `patternReport` | [PatternReport](#model-PatternReport) | Validation report for the target pattern. |

<a id="schema-EvaluatePayload"></a>

<a id="model-EvaluatePayload"></a>

### EvaluatePayload

Required for ordinary message evaluation. The evaluator checks each index against the target.

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `seed` | integer 0–127 | Zero-based vertex of the target pattern. |
| `word` | [AddressWord](#model-AddressWord) | Map indices in outermost-first order. The last index acts first. |

<a id="schema-ExtractedDocument"></a>

<a id="model-ExtractedDocument"></a>

### ExtractedDocument

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `format` | string ≥ 1 | Reader or extension used. Examples include pdf, txt, docx, text and tika-doc. |
| `text` | string 1–4000000 | Extracted plain text with line endings normalized to LF. |
| `characters` | integer 1–4000000 | Unicode character count of the returned text. |
| `ocrPages` | integer 0–1500 | Pages or image frames processed by OCR, including empty results. |
| `unmappedPdfCharacters` | integer ≥ 0 | PDF control characters replaced with U+FFFD. Inspect the text when nonzero. |
| `emptyOcrPages` | integer 0–1500 | OCR attempts returning only whitespace or no text. |

<a id="schema-Fact"></a>

<a id="model-Fact"></a>

### Fact

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `subject` | [GraphTerm](#model-GraphTerm) | Exact label. Trim whitespace at both ends. Source imports also reject C1 controls. |
| `predicate` | [GraphTerm](#model-GraphTerm) | Exact label. Trim whitespace at both ends. Source imports also reject C1 controls. |
| `object` | [GraphTerm](#model-GraphTerm) | Exact label. Trim whitespace at both ends. Source imports also reject C1 controls. |

<a id="schema-FileName"></a>

<a id="model-FileName"></a>

### FileName

**string 1–255** Required basename including its extension where available. Exclude paths, dot names . and .., ASCII controls and DEL.

<a id="schema-GraphTerm"></a>

<a id="model-GraphTerm"></a>

### GraphTerm

**string 1–256** Exact label. Trim whitespace at both ends. Source imports also reject C1 controls.

<a id="schema-HornRule"></a>

<a id="model-HornRule"></a>

### HornRule

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `premises` | array[0–64] of integer 0–63 | Distinct required signed tokens, each below 2 × atoms. An empty list fires unconditionally. Unique entries. |
| `head` | integer 0–63 | Signed token to add, below 2 × atoms. |

<a id="schema-HornStep"></a>

<a id="model-HornStep"></a>

### HornStep

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `atom` | integer 0–63 | Newly established signed token, including the negative offset if applicable. |
| `rule` | integer 0–127 | Zero-based index of the first qualifying input rule for this token in this round. |
| `round` | integer 1–64 | One-based round when this token first became supported. |

<a id="schema-HornSupport"></a>

<a id="model-HornSupport"></a>

### HornSupport

**neither | positive_only | negative_only | both** Support for one unsigned atom. Positive and negative evidence are independent.

<a id="schema-ImageCoordinates"></a>

<a id="model-ImageCoordinates"></a>

### ImageCoordinates

A dense spatial vector or the compact result for a broadcast pattern.

#### Variant 1

| Field | Shape |
| --- | --- |
| `data` | array[1–32] of [RationalResult](#model-RationalResult) |

#### Variant 2

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `repeat` | string | Number of identical spatial coordinates as decimal text. |
| `value` | [RationalResult](#model-RationalResult) | Rational value shared by all coordinates. |

<a id="schema-ImagePoint"></a>

<a id="model-ImagePoint"></a>

### ImagePoint

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `x` | [ImageCoordinates](#model-ImageCoordinates) | Spatial image of the selected seed. |
| `t` | array[1–8] of [RationalResult](#model-RationalResult) | Clock vector copied from the seed. |
| `diameterUpper` | [RationalResult](#model-RationalResult) | Product of the selected contraction rates. Bounds the diameter of the spatial cube image in the maximum norm. |

<a id="schema-InferenceQuery"></a>

<a id="model-InferenceQuery"></a>

### InferenceQuery

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `subject` | [GraphTerm](#model-GraphTerm) | Exact starting label, including any collection prefix. |
| `collection` optional | string 1–64 | Logical graph name used on import. Default `"records"`. |
| `dimension` optional | integer 1–32 | IFS dimension used on import. Default `3`. |
| `predicate` optional | [GraphTerm](#model-GraphTerm) or "" | Filter by relation family, including both signs. Empty admits all relations. Default `""`. |
| `object` optional | [GraphTerm](#model-GraphTerm) or "" | Exact final entity. Empty admits any object. Default `""`. |
| `depth` optional | integer 1–6 | Maximum outgoing hops and source-edge length of a derivation. Default `2`. |
| `rules` optional | array[0–16] of [RuleTriple](#model-RuleTriple) | Explicit binary path rules. No transitivity is assumed. Default `[]`. |
| `save` optional | boolean | Store supported results with their proof and rule references. Default `false`. |

<a id="schema-InferenceResult"></a>

<a id="model-InferenceResult"></a>

### InferenceResult

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `answers` | array[≥ 0] of integer 0–63 | IDs of matching edges. Resolve by id, never by array position. |
| `graph` | [PatternGraph](#model-PatternGraph) | Visited vertices, asserted edges with citations and derived edges with premises. |
| `patterns` | array[0–64] of {path, instances} | Distinct observed two-predicate paths and counts. |
| `analogies` | array[0–10] of {triple, via, status} | Unproven proposals referencing three supporting edge IDs. |
| `certificate` | [ProofCertificate](#model-ProofCertificate) or null | Grounded argument and checked output. Null when no evidence was found. |
| `saved` | string 64 or null | Proof receipt if persisted. Null otherwise. |

<a id="schema-IngestResult"></a>

<a id="model-IngestResult"></a>

### IngestResult

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `total` | integer 1–2000 | Rows in the full input. |
| `facts` | integer ≥ 0 | Projected facts across the full input. |
| `next` | integer ≥ 0 | Next zero-based offset. Stays at start for preview. |
| `checkpoint` | string 64 | Digest of basename, byte hash, format, collection and dimension. |
| `inserted` | integer 0–50 | New rows in this call. |
| `duplicates` | integer 0–50 | Existing rows in this call. |
| `pins` | array[0–50] of [VersionPin](#model-VersionPin) | Version 1 of each processed workspace, including duplicates. |
| `preview` | boolean |  |
| `sample` optional | array[0–3] of {id, facts} | Preview only. First three rows with up to three facts each. |

<a id="schema-JoinWitness"></a>

<a id="model-JoinWitness"></a>

### JoinWitness

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `facts` | array[3] of [Triple](#model-Triple) | Left and right premises followed by conclusion. |
| `rule` | [RuleTriple](#model-RuleTriple) | Ordered predicates P, Q and R. Join P(x,y) and Q(y,z) to derive R(x,z). Trim each field. |

<a id="schema-LiftReport"></a>

<a id="model-LiftReport"></a>

### LiftReport

#### Variant 1

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `lifted` | true | A concrete walk exists. |
| `vertices` | array[1–128] of integer 0–127 | One vertex index for every requested class, in path order. |

#### Variant 2

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `lifted` | false | No concrete walk realizes the complete class path. |
| `failedAt` | integer 1–127 | Zero-based position of the first class that no surviving partial walk can reach. |

<a id="schema-MaskCoefficients"></a>

<a id="model-MaskCoefficients"></a>

### MaskCoefficients

**array[1–32] of [Rational](#model-Rational)** Exactly 2^n rational coefficients. Index 0 is the scalar. A set bit k includes generator k in the basis monomial ordered by increasing index.

<a id="schema-MessageEnvelope"></a>

<a id="model-MessageEnvelope"></a>

### MessageEnvelope

Both endpoints must exist in this version. One has role agentic and the other generative.

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `source` | [StableName](#model-StableName) | Sender record name. |
| `target` | [StableName](#model-StableName) | Recipient record name. |
| `kind` | [StableName](#model-StableName) | Message type. Use evaluate for an IFS request or passage for searchable text. |
| `correlation` | [StableName](#model-StableName) | Application correlation identifier, echoed on evaluation. |
| `payload` | value | Required JSON value subject to the wire limits. Commit checks presence. Ordinary evaluation requires exactly the fields in EvaluatePayload. Use PassagePayload for an encoded passage. |

<a id="schema-MessageRecord"></a>

<a id="model-MessageRecord"></a>

### MessageRecord

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `name` | [StableName](#model-StableName) | Stable message name, used by message.evaluate. |
| `role` | messaging |  |
| `pattern` | [PatternInput](#model-PatternInput) | The message’s own validated pattern. |
| `envelope` | [MessageEnvelope](#model-MessageEnvelope) | Both endpoints must exist in this version. One has role agentic and the other generative. |

<a id="schema-MetricPattern"></a>

<a id="model-MetricPattern"></a>

### MetricPattern

Dense pattern with at most 16 vertices and 32 directed edges.

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `d` | integer 1–32 | Number of spatial coordinates in each seed, matrix row and offset. |
| `m` | integer 1–8 | Number of clock coordinates. |
| `T` | array[1–8] of [Rational](#model-Rational) | Exactly m componentwise upper bounds on the clocks. Each bound must be nonnegative. |
| `bits` | string ≤ 4096 | Binary memory with implicit trailing zeros. Use an empty string for zero or end the string with 1. |
| `vertices` | array[1–16] of [PatternVertex](#model-PatternVertex) | Distinct seed points identified by the full pair (x, t). Array order defines the seed indices. Unique entries. |
| `edges` | array[0–32] of [PatternEdge](#model-PatternEdge) | Distinct directed triples of source, destination and dual label. Both endpoints must exist. An empty graph edge set is allowed. Unique entries. |
| `maps` | array[1–16] of [AffineMap](#model-AffineMap) | Contractions in address-index order. Entry k is f_k. |

<a id="schema-OrbitEdge"></a>

<a id="model-OrbitEdge"></a>

### OrbitEdge

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `src` | integer 0–255 | Source index into the returned vertices. |
| `dst` | integer 0–255 | Destination index into the returned vertices. |
| `label` | [DualLabel](#model-DualLabel) | Original label, copied without transformation. |

<a id="schema-OrbitVertex"></a>

<a id="model-OrbitVertex"></a>

### OrbitVertex

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `x` | [ImageCoordinates](#model-ImageCoordinates) | Transformed spatial point. Dense output has at most eight coordinates. |
| `t` | array[1–8] of [RationalResult](#model-RationalResult) | Unchanged seed clocks. |

<a id="schema-PassageHit"></a>

<a id="model-PassageHit"></a>

### PassageHit

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Use 1–32 ASCII letters, digits or hyphens. Names are case-sensitive. |
| `version` | integer ≥ 1 |  |
| `text` | string | Matched sentence or line. |
| `record` | [StableName](#model-StableName) | Use 1–32 ASCII letters, digits or hyphens. Names are case-sensitive. |
| `source` | [StableName](#model-StableName) | Use 1–32 ASCII letters, digits or hyphens. Names are case-sensitive. |
| `target` | [StableName](#model-StableName) | Use 1–32 ASCII letters, digits or hyphens. Names are case-sensitive. |
| `sourceRole` | agentic \| generative |  |
| `targetRole` | agentic \| generative |  |
| `name` | string | Original filename or workspace fallback. |
| `part` | integer ≥ 1 |  |
| `parts` | integer ≥ 1 |  |

<a id="schema-PassagePayload"></a>

<a id="model-PassagePayload"></a>

### PassagePayload

The complete passage emitted by document.encode. Use text for reconstruction.

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `name` | [DocumentName](#model-DocumentName) | Base filename with no slashes, backslashes or characters below U+0020. |
| `text` | string 1–12000 | One passage of at most 12,000 Unicode characters. NUL is forbidden. |
| `part` | integer 1–1000000 | One-based passage number. Must be at most parts. |
| `parts` | integer 1–1000000 | Total number of passages in the document. |
| `byteLength` | integer 1–48000 | Length of this passage in UTF-8 bytes. |
| `encoding` | utf8-msb-rotate-v1 | Byte order and rotating IFS convention. |

<a id="schema-PassageRecord"></a>

<a id="model-PassageRecord"></a>

### PassageRecord

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `name` | source |  |
| `role` | messaging |  |
| `pattern` | [Pattern](#model-Pattern) | Dense finite presentation of an iterated function system (IFS), with clocks and a directed seed graph. |
| `envelope` | {source, target, kind, correlation, payload} |  |

<a id="schema-Pattern"></a>

<a id="model-Pattern"></a>

### Pattern

Dense finite presentation of an iterated function system (IFS), with clocks and a directed seed graph.

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `d` | integer 1–32 | Number of spatial coordinates in each seed, matrix row and offset. |
| `m` | integer 1–8 | Number of clock coordinates. |
| `T` | array[1–8] of [Rational](#model-Rational) | Exactly m componentwise upper bounds on the clocks. Each bound must be nonnegative. |
| `bits` | string ≤ 4096 | Binary memory with implicit trailing zeros. Use an empty string for zero or end the string with 1. |
| `vertices` | array[1–128] of [PatternVertex](#model-PatternVertex) | Distinct seed points identified by the full pair (x, t). Array order defines the seed indices. Unique entries. |
| `edges` | array[0–512] of [PatternEdge](#model-PatternEdge) | Distinct directed triples of source, destination and dual label. Both endpoints must exist. An empty graph edge set is allowed. Unique entries. |
| `maps` | array[1–16] of [AffineMap](#model-AffineMap) | Contractions in address-index order. Entry k is f_k. |

<a id="schema-PatternComposition"></a>

<a id="model-PatternComposition"></a>

### PatternComposition

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `vertexMap` | [VertexMap](#model-VertexMap) | The checked composite. Entry i equals second[first[i]]. |
| `ordinaryMorphism` | true | Both input maps and their composition passed the morphism checks. |

<a id="schema-PatternEdge"></a>

<a id="model-PatternEdge"></a>

### PatternEdge

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `src` | integer 0–127 | Zero-based source vertex index. |
| `dst` | integer 0–127 | Zero-based destination vertex index. The first clock cannot decrease along an edge. |
| `label` | [DualLabel](#model-DualLabel) | Scalar and infinitesimal components. Distinct labels allow parallel edges. |

<a id="schema-PatternGraph"></a>

<a id="model-PatternGraph"></a>

### PatternGraph

| Field | Shape |
| --- | --- |
| `nodes` | array[≥ 0] of [PatternNode](#model-PatternNode) |
| `edges` | array[0–64] of [PatternRelation](#model-PatternRelation) |

<a id="schema-PatternInput"></a>

<a id="model-PatternInput"></a>

### PatternInput

**[Pattern](#model-Pattern) or [BroadcastPattern](#model-BroadcastPattern)** Supply either a dense pattern or the compact repeated-axis form.

<a id="schema-PatternNode"></a>

<a id="model-PatternNode"></a>

### PatternNode

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `id` | string | Pattern `^pattern_frakts/[a-f0-9]{64}$` |
| `label` | [GraphTerm](#model-GraphTerm) | Exact label. Trim whitespace at both ends. Source imports also reject C1 controls. |
| `point` | [ImagePoint](#model-ImagePoint) |  |
| `word` | array[32] of integer 0–1 | Binary IFS probe. Identity uses the full scoped key. |
| `dimension` | integer 1–32 |  |

<a id="schema-PatternRelation"></a>

<a id="model-PatternRelation"></a>

### PatternRelation

#### Variant 1

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `id` | integer 0–63 |  |
| `from` | string |  |
| `to` | string |  |
| `triple` | [Triple](#model-Triple) | Subject, predicate and object, in that order. A leading ! is explicit negation on predicates. |
| `support` | both \| positive_only \| negative_only \| neither |  |
| `kind` | "assertion" |  |
| `premises` | array[0] of integer ≥ 0 |  |
| `citations` | array[1–128] of [Citation](#model-Citation) |  |

#### Variant 2

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `id` | integer 0–63 |  |
| `from` | string |  |
| `to` | string |  |
| `triple` | [Triple](#model-Triple) | Subject, predicate and object, in that order. A leading ! is explicit negation on predicates. |
| `support` | both \| positive_only \| negative_only \| neither |  |
| `kind` | "deduction" |  |
| `premises` | array[1–2] of integer 0–63 |  |
| `citations` | array[0] of [Citation](#model-Citation) |  |
| `rule` | [RuleTriple](#model-RuleTriple) | Ordered predicates P, Q and R. Join P(x,y) and Q(y,z) to derive R(x,z). Trim each field. |
| `round` | integer ≥ 1 |  |

<a id="schema-PatternReport"></a>

<a id="model-PatternReport"></a>

### PatternReport

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `d` | integer 1–32 or string | Spatial dimension as a JSON integer for a dense pattern or decimal text for broadcast. |
| `m` | integer 1–8 | Number of clock coordinates. |
| `rates` | array[1–16] of [RationalResult](#model-RationalResult) | Maximum absolute row sum of each affine matrix, in map order. |
| `cyclePersistent` | boolean | True exactly when edges with nonzero scalar coefficient form an acyclic directed subgraph. |
| `zeroFromLength` | integer 2–256 or null | When cyclePersistent is true, all path products of length at least twice the vertex count vanish. Otherwise null. |

<a id="schema-PatternVertex"></a>

<a id="model-PatternVertex"></a>

### PatternVertex

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `x` | array[1–32] of [Rational](#model-Rational) | Exactly d spatial coordinates in the closed interval [0, 1]. |
| `t` | array[1–8] of [Rational](#model-Rational) | Exactly m clock coordinates, with 0 ≤ t[k] ≤ T[k]. |

<a id="schema-PlanAction"></a>

<a id="model-PlanAction"></a>

### PlanAction

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `allowed` | array[1–16] of boolean | One Boolean per state. True makes this action eligible in that state. |
| `reward` | array[1–16] of integer -1000000–1000000 | One signed immediate reward per state, in units of 1/scale. |
| `transition` | array[1–16] of array[1–16] of integer 0–1000000 | n × n nonnegative counts. Entry [i][j] concerns the move from i to j. Every row sums to scale, including rows for disallowed states. |

<a id="schema-PolicyCheck"></a>

<a id="model-PolicyCheck"></a>

### PolicyCheck

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `kind` | string 1–64 | Unique name within this request, compared exactly. |
| `binding` | boolean | Supplied binding judgment. False yields reject regardless of applicability. |
| `applicability` | yes \| no \| unknown | For a binding check, yes uses the supplied verdict, no rejects and unknown yields unresolved. |
| `verdict` | accept \| reject \| unresolved \| missing | Supplied verification outcome. Missing counts as unresolved when the check applies. |

<a id="schema-ProbeRecord"></a>

<a id="model-ProbeRecord"></a>

### ProbeRecord

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `name` | request |  |
| `role` | messaging |  |
| `pattern` | [Pattern](#model-Pattern) | Dense finite presentation of an iterated function system (IFS), with clocks and a directed seed graph. |
| `envelope` | {source, target, kind, correlation, payload} |  |

<a id="schema-ProductCoefficients"></a>

<a id="model-ProductCoefficients"></a>

### ProductCoefficients

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `coefficients` | array[1–32] of [RationalResult](#model-RationalResult) | Exactly 2^n rational coefficients in the same mask order as the operands. |

<a id="schema-ProofCertificate"></a>

<a id="model-ProofCertificate"></a>

### ProofCertificate

| Field | Shape |
| --- | --- |
| `input` | {dimension, horn, joins, atoms, addresses} |
| `output` | {compositions, pattern, support} |
| `engine` | "Lean 4 · finite Horn closure" |

<a id="schema-ProofReplay"></a>

<a id="model-ProofReplay"></a>

### ProofReplay

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `id` | string 64 | Pattern `^[0-9a-f]{64}$` |
| `closureReplayed` | true | The stored Lean output was reproduced. |
| `currentMatch` | boolean | Recomputing the request against the current graph reproduced the same receipt, graph, answers and certificate. |
| `request` | [InferenceQuery](#model-InferenceQuery) | The original request without save. |
| `graph` | [PatternGraph](#model-PatternGraph) |  |
| `answers` | array[≥ 0] of integer 0–63 |  |
| `proof` | [ProofCertificate](#model-ProofCertificate) |  |

<a id="schema-Rational"></a>

<a id="model-Rational"></a>

### Rational

**[string ≤ 32, string ≤ 32]** Reduced numerator and positive denominator as two canonical decimal strings. Each input string has at most 32 characters including the sign.

<a id="schema-RationalResult"></a>

<a id="model-RationalResult"></a>

### RationalResult

**[string, string]** Reduced numerator and positive denominator as two canonical decimal strings. Exact output can exceed the input digit limit.

<a id="schema-ReaderRecord"></a>

<a id="model-ReaderRecord"></a>

### ReaderRecord

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `name` | reader |  |
| `role` | agentic |  |
| `pattern` | [Pattern](#model-Pattern) | Dense finite presentation of an iterated function system (IFS), with clocks and a directed seed graph. |

<a id="schema-RuleTriple"></a>

<a id="model-RuleTriple"></a>

### RuleTriple

**array[3] of string 1–256** Ordered predicates P, Q and R. Join P(x,y) and Q(y,z) to derive R(x,z). Trim each field.

<a id="schema-SearchResult"></a>

<a id="model-SearchResult"></a>

### SearchResult

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `passages` | integer ≥ 0 | Number of eligible passages scanned, including nonmatches. |
| `hits` | array[0–3] of [PassageHit](#model-PassageHit) | Distinct excerpts ordered by relevance. |
| `graph` | [AnswerGraph](#model-AnswerGraph) | Question → answer → passage → endpoint Frakts. |

<a id="schema-Snapshot"></a>

<a id="model-Snapshot"></a>

### Snapshot

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `version` | integer 1–1000000000 | Published version number within this workspace, starting at 1. |
| `records` | array[1–32] of [StoredRecord](#model-StoredRecord) | The complete ordered snapshot. Each record has a unique name. All message endpoints resolve within this array. |

<a id="schema-SnapshotCommit"></a>

<a id="model-SnapshotCommit"></a>

### SnapshotCommit

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `requestId` | [StableName](#model-StableName) | Idempotency key scoped to the workspace. Preserve it on every retry of this command. |
| `expected` | integer 0–999999999 | Current head version. Use 0 to create a workspace. |
| `records` | array[1–32] of [StoredRecord](#model-StoredRecord) | The complete ordered snapshot. Each record has a unique name. All message endpoints resolve within this array. |

<a id="schema-SnapshotReceipt"></a>

<a id="model-SnapshotReceipt"></a>

### SnapshotReceipt

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Stable workspace identifier. Use the same spelling on commit, read and evaluation. |
| `version` | integer 1–1000000000 | Published version number within this workspace, starting at 1. |
| `members` | array[1–32] of [StableName](#model-StableName) | Stable record names in the order submitted. Unique entries. |

<a id="schema-StableName"></a>

<a id="model-StableName"></a>

### StableName

**string 1–32** Use 1–32 ASCII letters, digits or hyphens. Names are case-sensitive.

<a id="schema-StoredRecord"></a>

<a id="model-StoredRecord"></a>

### StoredRecord

**[EntityRecord](#model-EntityRecord) or [MessageRecord](#model-MessageRecord)** The role determines whether an envelope is required or forbidden.

<a id="schema-Triple"></a>

<a id="model-Triple"></a>

### Triple

**array[3] of [GraphTerm](#model-GraphTerm)** Subject, predicate and object, in that order. A leading ! is explicit negation on predicates.

<a id="schema-VersionPin"></a>

<a id="model-VersionPin"></a>

### VersionPin

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `workspace` | [StableName](#model-StableName) | Use 1–32 ASCII letters, digits or hyphens. Names are case-sensitive. |
| `version` | integer ≥ 1 |  |

<a id="schema-VertexMap"></a>

<a id="model-VertexMap"></a>

### VertexMap

**array[1–128] of integer 0–127** One destination vertex index per source vertex, in source order. Each image must be in range.

<a id="schema-WordImage"></a>

<a id="model-WordImage"></a>

### WordImage

| Field | Shape | Meaning and constraints |
| --- | --- | --- |
| `word` | array[0–8] of integer 0–15 | Address of this image, beginning with the empty word at depth zero. |
| `indices` | array[1–128] of integer 0–255 | Entry j gives the returned vertex index of original seed j under this word. |
