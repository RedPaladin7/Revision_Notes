# pwn.college Playing With Programs Practice Workbook

These are original problems mapped to the published dojo. There are 15 questions per level. Each level includes four questions on data, four on HTTP, three on program behavior, and four on SQLite. The program-misuse questions apply the module’s tools and mitigations to local files and defensive reviews. The exercises use Python 3.10 or later, Bash on Linux, SQLite, and a little browser JavaScript. Python’s `sqlite3` module can run the SQL if the `sqlite3` command is unavailable.

[Beginner](#beginner) · [Intermediate](#intermediate) · [Advanced](#advanced) · [Worked answers](#worked-answers) · [Local HTTP fixture](#local-http-fixture)

| Official module | Published topics practiced here | Question IDs |
|---|---|---|
| [Dealing with Data](https://pwn.college/fundamentals/data-dealings/) | Newlines, file versus stdin input, hex, UTF-8/16, Base64, nested representations, reversible transformations | B01–B04, I01–I04, A01–A04 |
| [Talking Web](https://pwn.college/fundamentals/talking-web/) | Reading a route, request paths and `Host`, forms, metadata, redirects, cookies, state, listeners, and JavaScript requests | B05–B08, I05–I08, A05–A08 |
| [Program Misuse](https://pwn.college/fundamentals/program-misuse/) | Byte and archive utilities, process execution, effective credentials, and least privilege | B09–B11, I09–I11, A09–A11 |
| [SQL Playground](https://pwn.college/fundamentals/sql-playground/) | Projection, comparison, string filters, expressions, composite conditions, limits, and schema metadata | B12–B15, I12–I15, A12–A15 |

## SQLite fixture

Use this fixture for the SQL questions. Start with a fresh database. When asked for exact rows, use `ORDER BY` in the query.

```sql
CREATE TABLE samples (
    id INTEGER PRIMARY KEY,
    label TEXT NOT NULL,
    kind TEXT NOT NULL,
    score INTEGER,
    batch TEXT NOT NULL
);
INSERT INTO samples VALUES
    (1, 'amber-1', 'leaf', 82, 'east'),
    (2, 'amber-2', 'seed', 75, 'east'),
    (3, 'café-3',  'leaf', NULL, 'west'),
    (4, 'blue-1',  'leaf', 82, 'west'),
    (5, 'blue-2',  'seed', 91, 'east'),
    (6, 'amber-3', 'leaf', 60, 'east'),
    (7, 'amber_4', 'leaf', 82, 'west'),
    (8, 'O''Reilly', 'seed', 88, 'west');
CREATE INDEX samples_batch_idx ON samples(batch);
```

The [local HTTP fixture](#local-http-fixture) supplies the routes for the client exercises. Start it in one terminal and run the clients in another. Stop it before running A05’s separate listener on the same port.

## Local HTTP fixture

Save this optional setup as `fixture.py` and run `python3 fixture.py`. It listens on `127.0.0.1:8765`, keeps visit counts in memory, and supplies the client exercises’ routes. Use a fresh cookie jar for session-count checks. A05 asks you to build a separate server for its two routes.

```python
from http.cookies import CookieError, SimpleCookie
from http.server import BaseHTTPRequestHandler, HTTPServer
import json
from secrets import token_urlsafe
from urllib.parse import parse_qs, urlsplit


class Fixture(BaseHTTPRequestHandler):
    protocol_version = 'HTTP/1.1'
    visits = {}
    samples = []

    def reply(self, status, value=None, *, html=None, headers=()):
        if html is not None:
            body, media = html.encode('utf-8'), 'text/html; charset=utf-8'
        else:
            body = b'' if value is None else json.dumps(value).encode('utf-8')
            media = 'application/json; charset=utf-8'
        self.send_response(status)
        self.send_header('Content-Type', media)
        self.send_header('Content-Length', str(len(body)))
        self.send_header('Connection', 'close')
        for name, value in headers:
            self.send_header(name, value)
        self.end_headers()
        self.close_connection = True
        if body:
            self.wfile.write(body)

    def cookie(self, name):
        try:
            field = SimpleCookie(self.headers.get('Cookie', '')).get(name)
        except CookieError:
            return None
        return None if field is None else field.value

    def do_GET(self):
        target = urlsplit(self.path)
        query = parse_qs(target.query, keep_blank_values=True)
        if target.path == '/':
            self.reply(200, html='<p>Ready</p><!-- build 17 -->',
                       headers=(('X-Batch', 'east'),))
        elif target.path == '/samples':
            self.reply(200, {'host': self.headers.get('Host'), 'query': query,
                             'samples': self.samples})
        elif target.path == '/choose' and query.get('view') == ['compact']:
            self.reply(303, headers=(('Location', '/report'),
                                     ('Set-Cookie', 'view=compact; Path=/')))
        elif target.path == '/report':
            view = 'compact' if self.cookie('view') == 'compact' else 'default'
            self.reply(200, {'view': view})
        elif target.path == '/visit':
            session = self.cookie('visit')
            headers = ()
            if session not in self.visits:
                session = token_urlsafe(12)
                self.visits[session] = 0
                headers = (('Set-Cookie', f'visit={session}; Path=/'),)
            self.visits[session] += 1
            self.reply(200, {'visits': self.visits[session]}, headers=headers)
        elif target.path == '/receipt':
            self.reply(200, {'received': True})
        else:
            self.reply(404, {'error': 'unknown route'})

    def do_POST(self):
        path = urlsplit(self.path).path
        if path not in ('/samples', '/submit'):
            self.reply(404, {'error': 'unknown route'})
            return
        if self.headers.get_content_type() != 'application/x-www-form-urlencoded':
            self.reply(415, {'error': 'expected form fields'})
            return

        try:
            count = int(self.headers.get('Content-Length', ''))
            if not 0 < count <= 4096:
                raise ValueError('invalid length')
            self.connection.settimeout(3)
            data = self.rfile.read(count)
            if len(data) != count:
                raise ValueError('short body')
            form = parse_qs(data.decode('ascii'), keep_blank_values=True, errors='strict')
            labels = form.get('label', form.get('name', []))
            batches = form.get('batch', [])
            if len(labels) != 1 or not labels[0] or len(batches) != 1 or not batches[0]:
                raise ValueError('expected label and batch')
        except (ValueError, TimeoutError):
            self.reply(400, {'error': 'invalid form'})
            return

        if path == '/submit':
            self.reply(303, headers=(('Location', '/receipt'),))
        else:
            sample = {'id': len(self.samples) + 1, 'label': labels[0], 'batch': batches[0]}
            self.samples.append(sample)
            self.reply(201, sample)


if __name__ == '__main__':
    with HTTPServer(('127.0.0.1', 8765), Fixture) as server:
        print('Listening on http://127.0.0.1:8765', flush=True)
        server.serve_forever()
```

## Beginner

### B01 · Data · Test a record’s exact newline policy — coding

Write `is_seed_record(data: bytes) -> bool`. It accepts exactly `seed` followed by zero or one LF. It rejects CRLF, repeated LF, and other whitespace. Give the results for `b'seed'`, `b'seed\n'`, `b'seed\r\n'`, `b'seed\n\n'`, and `b' seed'`. Explain why `strip()` implements a different contract.

### B02 · Data · Follow bytes through UTF-8 and hex — coding

Write Python expressions that transform `'café\n'` into UTF-8 bytes, hex text, and back. Give both the bytes in hex order and the three lengths for Unicode text, UTF-8 bytes, and contiguous hex text. What string does decoding the UTF-8 bytes as Latin-1 produce?

### B03 · Data · Round-trip a binary field through Base64 — coding

Encode `00 ff 0a` as standard Base64 and decode it back in Python. Verify the three decoded bytes without decoding them as Unicode. What should happen to `AP8K!` when using strict Base64 decoding?

### B04 · Data · Separate a file name from the file’s bytes — coding

A diagnostic program uses `Path(sys.argv[1]).read_bytes()` when it gets exactly one operand and `sys.stdin.buffer.read()` when it gets none. Give two shell invocations that feed it the exact contents of a file named `seed sample.bin`, one per input mode. Explain what happens with `python3 probe.py seed sample.bin` and with `python3 probe.py 'seed sample.bin' < other.bin`.

### B05 · Web · Read the handler before sending fields

Consider this Flask route. Assume well-formed form bodies when used, and the normal Flask behavior for a wrong method.

```python
@app.post('/samples')
def add_sample():
    return {
        'batch': request.args.get('batch'),
        'label': request.form.get('label'),
    }
```

Give the two returned field values for `POST /samples?batch=east&label=query` with the URL-encoded body `batch=west&label=body`. What happens for `GET /samples?batch=east`? Which request component must a client change to make `label` equal `query` on an accepted POST?

### B06 · Web · Send a raw HTTP/1.1 GET — coding

A local lab server listens at `127.0.0.1:8765` and serves the virtual host `samples.test:8765`. Write the exact request bytes and a Bash `printf | nc` command for `GET /samples` with query parameters `tag=A+B` and `batch=west`. Use `Connection: close` and show how the header section ends. Explain the role of the TCP destination and the `Host` header.

### B07 · Web · Encode a two-field form — coding

Write a `curl` command that posts `name=café + tea` and `batch=east` as URL-encoded form fields to `http://127.0.0.1:8765/samples`. Give the equivalent body when `name` comes first. Explain how a space, a literal plus, and `é` are represented in that body.

### B08 · Web · Locate response metadata and hidden markup

A `200 OK` response contains the header `X-Batch: east` and the HTML body `<p>Ready</p><!-- build 17 -->`. Which parts are visible in a normally rendered page, in View Source, and in the HTTP response headers? Give a `curl` command that separates headers from the body into `headers.txt` and `page.html`.

### B09 · Program misuse · Trace a byte-oriented pipeline — coding

`marks.bin` contains `41 0a 42 00 43 0a`. Write two pipelines that print a hexadecimal dump of the output of `head -c 4` and `head -n 1`, respectively, using `od`. Give the bytes each pipeline outputs in hex. Explain why the zero byte has no effect on a byte-counted read.

### B10 · Program misuse · Recover a compressed file from printable text — coding

Compress `sample.bin` with `gzip` and encode the resulting stream with GNU `base32` into `transport.txt`. Write the command to recover the original bytes into `recovered.bin` and a command to verify equality. Use a shell setting that makes a failing stage fail the pipeline. Explain the decoding order.

### B11 · Program misuse · Review an overprivileged service

A service only counts rows in a single report. Its worker currently runs with broad filesystem permissions and launches a generic interpreter. Which process credentials and open file descriptors would matter in a defensive review? Describe a narrower interface and the minimum filesystem access the worker needs.

### B12 · SQL · Filter rows and project columns — coding

Return just `id` and `label` for leaf samples in the east batch, ordered by ID. Give the result rows.

### B13 · SQL · Read an exclusion filter with `NULL` — coding

List the IDs selected by `WHERE score <> 82` in ascending ID order. Modify the filter to include rows with unknown scores as well. Show both results and explain why they differ.

### B14 · SQL · Compare a text slice with its byte length — coding

For ID 3 return the first four characters of `label`, `length(label)`, and `length(CAST(label AS BLOB))`. Give the result for the default UTF-8 SQLite fixture. How does SQLite number the first character in `substr`?

### B15 · SQL · Group a composite condition — coding

Return IDs for samples that are either east-batch seeds or have a score of at least 88, regardless of batch and kind in the second case. Use parentheses to show the intended groups. Give the ordered IDs.

## Intermediate

### I01 · Data · Decode a nested text envelope — coding

An envelope is standard Base64 of the ASCII hex representation of UTF-8 text. Write `decode_envelope(outer: bytes) -> str`. Validate the Base64 alphabet and padding, require pairs of hex digits with no whitespace, then decode UTF-8 strictly. Explain which intermediate value is ASCII. Use `NjM2MTY2YzNhOQ==` as your valid case and describe how each layer can fail.

### I02 · Data · Select a UTF-16 byte order — coding

Write `decode_label(data: bytes) -> str` for little-endian or big-endian UTF-16 marked with a BOM. Require the BOM and reject invalid surrogate sequences or incomplete units. Test `ff fe 63 00 61 00 66 00 e9 00`, its big-endian equivalent, and an unmarked UTF-16LE string. Explain why guessing byte order from the contents is unnecessary.

### I03 · Data · Modify and re-encode only one field — coding

`token` is standard Base64 of a record that must be exactly `lab:blue\n` or `lab:amber\n`. Write `recolor(token: bytes, color: str) -> bytes` that validates the old record and requested color, then emits the same format with the color changed. Leave the prefix and LF intact. Confirm by decoding the result for a blue-to-amber change.

### I04 · Data · Compare stdin and file runs programmatically — coding

Write `compare_channels(program: list[str], payload: bytes)` for the command-line contract in B04. Run the fixed command once with the payload on stdin and once with a temporary file as its one operand. Capture `(returncode, stdout, stderr)` as bytes where appropriate and return the two triples. Use a timeout, preserve arbitrary binary bytes, and let the file run receive immediate EOF on stdin.

### I05 · Web · Follow a redirect with the saved cookie — coding

A local app’s `GET /choose?view=compact` responds with `303`, `Location: /report`, and `Set-Cookie: view=compact; Path=/`. An ordinary GET of `/report` uses the incoming cookie as a view preference. Write commands to inspect the first response, follow the redirect with cookie handling and save a jar, then retrieve `/report` in a fresh `curl` process with that jar. Explain which request sets the cookie and which carries it back.

### I06 · Web · Keep a session across Python calls — coding

On your local fixture, `/visit` initializes an opaque cookie on the first request. Its JSON response contains `visits: 1` for the first visit in a session and increments the count on later visits in that session. Write Python standard-library code that gets visit counts `1, 2` using one cookie jar and demonstrate the expected count with a fresh jar. Set request timeouts.

### I07 · Web · Build an exact form POST — coding

Construct the complete HTTP/1.1 request bytes in Python for `POST /samples` on `127.0.0.1:8765`. The fields are `label=café + tea` and `batch=west` in that order. Use `urlencode`, the form media type, a byte-based `Content-Length`, `Connection: close`, and the blank line. Give the resulting `Content-Length`. Explain why the body boundary matters to the listener.

### I08 · Web · Build a browser GET with repeated keys — coding

Write an async JavaScript function which requests `/samples` from the current origin with `batch=west`, `tag=A+B`, and another `tag=café`. Use `URL` and `searchParams`, check the HTTP status, and return decoded JSON. Give the resulting query string. Which method preserves both `tag` values?

### I09 · Program misuse · Count files with difficult names — coding

Write a Bash pipeline to list each immediate `*.txt` regular file under `./reports` and print its byte count and shell-quoted path. File names may contain spaces and LF. Include no subdirectory files. Use `find`, `wc`, and a separator that preserves names across the pipeline.

### I10 · Program misuse · Run one utility with a bounded interface — coding

Implement `byte_count(data: bytes) -> int` around `/usr/bin/wc -c` using Python. Supply input on stdin, capture output and diagnostics separately, use a small fixed environment and a timeout, and propagate child failure. Why does using fixed executable and argument positions make the interface easier to review?

### I11 · Program misuse · Inspect one member of a local archive — coding

An archive you created, `lab.tar.gz`, contains `summary.txt` and `raw.bin`. Write a command to list its members and another to count the bytes of `summary.txt` through a pipeline with no extraction to disk. Propagate archive read errors. Where do the member bytes and error messages flow?

### I12 · SQL · Match a literal underscore — coding

Return IDs whose labels start with the literal prefix `amber_`. Use `LIKE` with `ESCAPE`. Give the result, and show which extra IDs appear when the underscore is left unescaped in `LIKE 'amber_%'`.

### I13 · SQL · Filter and return a computed score — coding

Define points remaining as `100 - score`. Return `id` and `points_left` for an inclusive range of 10 through 20, ordered by ID. Give the rows and explain how an unknown score affects the expression and filter.

### I14 · SQL · Test two different acceptance rules — coding

Keep west-batch leaves with scores of at least 82, plus east-batch seeds with scores of at least 85. Write a query producing the matching IDs. Give the ID list and a fixture row that shows the significance of an unknown score.

### I15 · SQL · Make pagination deterministic — coding

Sort known scores highest first, break ties by increasing ID, and return the second page of size two. Use zero-based page indices, so the second page has index 1. Give the two `(id, score)` rows and explain what can change between requests if the tie breaker is omitted.

## Advanced

### A01 · Data · Validate an exact binary frame — coding

Use a two-byte unsigned length in big-endian order followed by that many payload bytes. The entire input must be one frame, and the payload may contain zero bytes. Cap the payload at 1,024 bytes. Write `encode_frame(payload)` and `decode_frame(frame)`. Reject a missing or incomplete header, a short payload, trailing bytes, and an excessive length. Give the complete encoded bytes for `b'\x00caf\xc3\xa9'`.

### A02 · Data · Read frames from a stream that returns short reads — coding

Reuse A01’s format on a binary file-like object. Write `read_frame(stream)` that accumulates short reads. It returns `None` for clean EOF before any header byte, and raises `EOFError` for a partially read header or payload. An empty encoded frame returns `b''`. Reject a declared length over 1,024 before reading its body. Explain what happens when the source delivers one byte at a time.

### A03 · Data · Check a canonical printable envelope — coding

Accept ASCII text of the form `decimal-length:base64`. The length is decoded byte count, written without signs, spaces, or leading zeroes except for `0`. Accept at most 1,024 decoded bytes and standard padded Base64 with its canonical spelling. Write `unpack(text: str) -> bytes`. Reject missing separators, noncanonical data, mismatched lengths, and Base64 text clearly too long before decoding. Show the result for `3:AP8K` and what happens for `03:AP8K`, `2:AP8K`, and `1:Zh==`.

### A04 · Data · Reverse a chain of transformations — coding

A report producer uses `export(raw) = Base64(ASCII(reverse(hex(reverse(raw)))))`. The inner `reverse` reverses bytes, and the outer `reverse` reverses hex characters. Write the inverse, list its operations in order, and test it on `00 a5 10 0a`. Explain why reversing the order of decoded bytes cannot substitute for reversing the hex characters.

### A05 · Web · Implement a local listener that speaks a redirect — coding

Write a `BaseHTTPRequestHandler` served on `127.0.0.1:8765`. `GET /jump` must return an empty `303` response with `Location: /view?label=caf%C3%A9`. `GET /view` takes exactly one nonempty `label` query value and returns it plus LF as UTF-8. Return `400` for missing or repeated labels and `404` for unknown paths. Use HTTP/1.1 and a correct `Content-Length` on every response. Provide a `curl` command that shows both responses.

### A06 · Web · Verify each hop of a cookie flow — coding

Use the local flow in I05. Assume `/report` returns JSON with `view: "compact"` when the preference is present and `view: "default"` otherwise. Write a Python regression test that separately checks the `303` status, exact `Location`, and issued `view` cookie. Request `/report` with the cookie and again without it, then check both JSON bodies. Use `http.client` so each request and response is explicit. Assume the fixture emits one `Set-Cookie` header.

### A07 · Web · Validate a complete API exchange — coding

`POST /samples` on the local server accepts URL-encoded fields `label` and `batch`. A successful response is `201`, with media type `application/json`, and a JSON object containing a positive integer `id` and the same `label`. Write `create_sample(label, batch)` using `http.client`. Set a timeout, bound the response body at 4,096 bytes, and reject a wrong status, media type, JSON shape, ID, or echoed label. Close the connection on every path. Why is receiving bytes alone insufficient to establish success?

### A08 · Web · Post form fields from JavaScript and inspect the final response — coding

From the lab page, send `label=café + tea` and `batch=east` to `/submit` with JavaScript `fetch`. The app issues a same-origin `303` to `/receipt`, which returns JSON. Write code that encodes fields, follows HTTP redirects, checks final status, and returns both the JSON and the final URL. Then explain what a terminal HTTP client observes if a page instead returns `200` with JavaScript that navigates to `/receipt`.

### A09 · Program misuse · Audit mode bits without executing files — coding

Write a Python function `special_files(directory)` which inspects only its immediate regular files, skips symbolic links, and returns sorted names with their set-user-ID and set-group-ID flags when either flag is present. Use `stat` predicates on metadata. For mock regular-file modes `0o4755`, `0o2755`, and `0o0755` for `alpha`, `beta`, and `gamma`, give the returned tuples. Explain what additional context is needed before drawing an authorization conclusion from those bits.

### A10 · Program misuse · Publish decoded output only after success — coding

`transport.txt` contains GNU Base32 text representing a gzip stream. Write a Bash script that rebuilds `decoded.bin`, keeping an existing `decoded.bin` intact if either decode stage fails. Use a temporary file in the same directory and clean it up. Explain how your pipeline status and final rename support that behavior.

### A11 · Program misuse · Design a read-only report worker

A service needs to count bytes from **one** report. The initial design grants a worker elevated access to the whole reports tree and permits arbitrary command names and arguments. Propose a narrower handoff using an already opened input descriptor. Specify who opens the file, what the worker inherits, what identity the worker runs under, where its output goes, and two negative tests for the revised interface using ordinary local fixtures.

### A12 · SQL · Implement a bound and ordered query — coding

Write Python `lookup(db, label, order, limit)` returning `(id, label, score)` rows for exact label equality. Allow `order='id'` or `order='score'`. Score order puts known scores first, highest first, and breaks ties by ID. Accept a limit of 1 through 100. Bind the label and limit as parameters and select only a predefined order expression. Demonstrate the result for `O'Reilly` with `order='score'` and limit 10.

### A13 · SQL · Inspect schema metadata with SQL — coding

Without relying on the SQLite shell’s dot commands, write queries for user table names, named indexes on `samples`, and the ordered column names, declared types, and primary-key positions of `samples`. Give the fixture’s results. Use the `sqlite_schema` table and the table-valued `pragma_table_info` function.

### A14 · SQL · Combine a computed projection, filter, and page — coding

Keep leaves that are from the west batch **or** have score at least 80. Also keep seeds with score at least 90. Return ID, a four-character label prefix, and score. Sort known scores first descending, ties by ID ascending. Skip the first matching row and return at most three. Give the actual rows, and identify which unknown-score row qualifies before pagination.

### A15 · SQL · Resume a sorted query with the last row’s keys — coding

Known scores are ordered by `score DESC, id ASC`. Fetch the first three `(id, score)` rows. Then use the last row’s score and ID as parameters to fetch the next three, with no `OFFSET`. Give both pages and explain how the comparison on ID prevents skipping rows that tie with the last score.

## Worked answers

### Beginner answers

#### B01

```python
def is_seed_record(data: bytes) -> bool:
    return data.removesuffix(b'\n') == b'seed'
```

The results are `True, True, False, False, False`. Removing one suffix keeps any preceding CR, extra LF, or leading space visible to the comparison. `strip()` would remove whitespace at both ends and accept inputs the specified format rejects.

#### B02

```python
text = 'café\n'
raw = text.encode('utf-8')
encoded = raw.hex()
assert bytes.fromhex(encoded).decode('utf-8') == text
```

The byte order is `63 61 66 c3 a9 0a`. Text, raw bytes, and hex text have lengths `5`, `6`, and `12`. Latin-1 maps `c3` and `a9` to separate characters, so `raw.decode('latin-1')` gives `'cafÃ©\n'`.

#### B03

```python
import base64

raw = bytes.fromhex('00 ff 0a')
encoded = base64.b64encode(raw)
assert encoded == b'AP8K'
assert base64.b64decode(encoded, validate=True).hex(' ') == '00 ff 0a'
```

`base64.b64decode(b'AP8K!', validate=True)` raises `binascii.Error` because `!` is outside the alphabet. The decoded object is a byte sequence, including the zero byte and final LF. [Python Base64 reference](https://docs.python.org/3/library/base64.html)

#### B04

```bash
python3 probe.py 'seed sample.bin'
python3 probe.py < 'seed sample.bin'
```

The unquoted path splits into two operands, so it misses the program’s one-operand contract. In the mixed invocation, the program opens `seed sample.bin`, while Bash supplies `other.bin` as stdin. The file-taking branch reads the named file.

#### B05

The accepted POST returns `batch='east'` from the query and `label='body'` from the form. A GET produces `405 Method Not Allowed`. To make the accepted POST yield `label='query'`, set `label=query` in its form body. The handler reads that field via `request.form`.

#### B06

The request bytes are `GET /samples?tag=A%2BB&batch=west HTTP/1.1\r\nHost: samples.test:8765\r\nConnection: close\r\n\r\n`. The shell can send them directly.

```bash
printf 'GET /samples?tag=A%%2BB&batch=west HTTP/1.1\r\nHost: samples.test:8765\r\nConnection: close\r\n\r\n' |
  nc 127.0.0.1 8765
```

`%%` causes `printf` to produce a literal `%`. The destination selects the TCP listener. The `Host` header tells that listener which virtual site the HTTP request is for. Two CRLF sequences after the last header mark the end of the header block. [HTTP/1.1 framing](https://www.rfc-editor.org/rfc/rfc9112.html)

#### B07

```bash
curl --data-urlencode 'name=café + tea' --data-urlencode 'batch=east' \
  http://127.0.0.1:8765/samples
```

A valid URL-encoded body is `name=caf%C3%A9+%2B+tea&batch=east`. The form encoding uses `+` for space and `%2B` for a literal plus. `é` occupies UTF-8 bytes `c3 a9`, represented by `%C3%A9`. `curl --data-urlencode` may emit `%20` for spaces, which the form parser also decodes as spaces.

#### B08

The rendered page shows `Ready`. View Source shows the paragraph markup and the comment. The response-header view shows the status and `X-Batch`. Use this command with the fixture URL to preserve the two streams of information separately.

```bash
curl -sS -D headers.txt -o page.html http://127.0.0.1:8765/
```

#### B09

```bash
head -c 4 marks.bin | od -An -tx1
head -n 1 marks.bin | od -An -tx1
```

The first dumps `41 0a 42 00`. The second dumps `41 0a`. The first counts bytes independently of their values. The second stops at the first line delimiter.

#### B10

```bash
set -o pipefail
gzip -c sample.bin | base32 > transport.txt
base32 --decode transport.txt | gzip -dc > recovered.bin
cmp sample.bin recovered.bin
```

Base32 is the outer encoding, so decode it first to recover the gzip bytes. Decompress those next. `cmp` succeeds when the byte sequences match. `pipefail` surfaces a nonzero exit from either stage.

#### B11

Check the worker’s effective user and group IDs, supplementary groups, and any process capabilities. Identify descriptors it already holds, including an open report and its output or logging channels. Give it a dedicated unprivileged identity and a read-only input for the selected report. A fixed byte- or row-counting routine can read that input and report a count on stdout. It needs no write access to the reports directory and no command selection interface.

#### B12

```sql
SELECT id, label FROM samples
WHERE kind = 'leaf' AND batch = 'east'
ORDER BY id;
```

The result is `(1, 'amber-1')` and `(6, 'amber-3')`.

#### B13

Both queries use `SELECT id FROM samples` and end with `ORDER BY id`. `WHERE score <> 82` yields `2, 5, 6, 8`. `WHERE score <> 82 OR score IS NULL` yields `2, 3, 5, 6, 8`. Comparing `NULL` to a number produces unknown, which does not pass `WHERE`. The explicit null test brings ID 3 into the result.

#### B14

```sql
SELECT substr(label, 1, 4), length(label), length(CAST(label AS BLOB))
FROM samples WHERE id = 3;
```

The row is `('café', 6, 7)`. SQLite’s first position is `1`. The UTF-8 `é` occupies two bytes, so the byte count exceeds the character count by one.

#### B15

```sql
SELECT id FROM samples
WHERE (batch = 'east' AND kind = 'seed') OR (score >= 88)
ORDER BY id;
```

The result is `2, 5, 8`. ID 2 qualifies through the first group, ID 5 matches both, and ID 8 qualifies through the second group.

### Intermediate answers

#### I01

```python
import base64
import re

def decode_envelope(outer: bytes) -> str:
    ascii_hex = base64.b64decode(outer, validate=True).decode('ascii')
    if re.fullmatch(r'(?:[0-9a-fA-F]{2})*', ascii_hex) is None:
        raise ValueError('expected complete hex pairs')
    return bytes.fromhex(ascii_hex).decode('utf-8')
```

The fixture decodes to ASCII hex text `636166c3a9`, then UTF-8 bytes for `café`. A malformed Base64 alphabet or padding raises `binascii.Error`. Non-ASCII decoded bytes fail the ASCII step. An odd number of hex digits or a space fails the explicit pair check. ASCII hex like `ff` can pass those checks and still fail strict UTF-8 decoding.

#### I02

```python
import codecs

def decode_label(data: bytes) -> str:
    if not data.startswith((codecs.BOM_UTF16_LE, codecs.BOM_UTF16_BE)):
        raise ValueError('BOM required')
    return data.decode('utf-16', errors='strict')
```

Both `ff fe 63 00 61 00 66 00 e9 00` and `fe ff 00 63 00 61 00 66 00 e9` yield `café`. The decoder uses the BOM for order and removes it. Unmarked data fails the first check. An incomplete code unit or unpaired surrogate fails decoding.

#### I03

```python
import base64

def recolor(token: bytes, color: str) -> bytes:
    raw = base64.b64decode(token, validate=True)
    if raw not in (b'lab:blue\n', b'lab:amber\n'):
        raise ValueError('invalid record')
    if color not in ('blue', 'amber'):
        raise ValueError('invalid color')
    return base64.b64encode(f'lab:{color}\n'.encode('ascii'))
```

`base64.b64decode(recolor(base64.b64encode(b'lab:blue\n'), 'amber'))` gives `b'lab:amber\n'`. Decode the envelope before validating or changing the record. Then construct a fresh byte record with the same delimiters and encode it again.

#### I04

```python
from pathlib import Path
import subprocess
import tempfile

def compare_channels(program: list[str], payload: bytes):
    def triple(result):
        return result.returncode, result.stdout, result.stderr

    with tempfile.TemporaryDirectory() as work:
        path = Path(work) / 'seed sample.bin'
        path.write_bytes(payload)
        stdin_run = subprocess.run(
            program, input=payload, capture_output=True, timeout=3,
        )
        file_run = subprocess.run(
            [*program, str(path)], stdin=subprocess.DEVNULL,
            capture_output=True, timeout=3,
        )
        return triple(stdin_run), triple(file_run)
```

The argument list keeps the path together and the bytes argument keeps binary input unmodified. `DEVNULL` gives EOF independently of the file operand. The temporary file outlives both calls and is cleaned up afterward. Keep the return code in each triple so tests can also compare expected failures. [Python `subprocess`](https://docs.python.org/3/library/subprocess.html)

#### I05

```bash
curl -sS -i 'http://127.0.0.1:8765/choose?view=compact'
curl -sS -i -L -c cookie.jar 'http://127.0.0.1:8765/choose?view=compact'
curl -sS -b cookie.jar http://127.0.0.1:8765/report
```

The first command ends at the `303` and shows `Location` and `Set-Cookie`. The second follows `Location` and enables cookie handling through `-c`. `/choose` issues the cookie, and the redirected `/report` request sends it back. The third command loads the jar and sends the matching cookie in a new process. [curl manual](https://curl.se/docs/manpage.html)

#### I06

```python
from http.cookiejar import CookieJar
import json
from urllib.request import HTTPCookieProcessor, build_opener

URL = 'http://127.0.0.1:8765/visit'

def visit(opener):
    with opener.open(URL, timeout=3) as response:
        return json.load(response)['visits']

session = build_opener(HTTPCookieProcessor(CookieJar()))
assert [visit(session), visit(session)] == [1, 2]
fresh = build_opener(HTTPCookieProcessor(CookieJar()))
assert visit(fresh) == 1
```

The first opener saves the cookie from the first response and sends it on the next visit. The second opener begins with an empty jar and starts a distinct session.

#### I07

```python
from urllib.parse import urlencode

body = urlencode([('label', 'café + tea'), ('batch', 'west')]).encode('ascii')
headers = (
    'POST /samples HTTP/1.1\r\n'
    'Host: 127.0.0.1:8765\r\n'
    'Content-Type: application/x-www-form-urlencoded\r\n'
    f'Content-Length: {len(body)}\r\n'
    'Connection: close\r\n'
    '\r\n'
).encode('ascii')
request = headers + body
```

The body is `label=caf%C3%A9+%2B+tea&batch=west`, which is 34 bytes. The blank line ends the header block. `Content-Length` tells the recipient how many additional bytes belong to the body. The count describes the serialized body, independent of the number of characters in the decoded fields.

#### I08

```javascript
async function getSamples() {
  const url = new URL('/samples', window.location.origin);
  url.searchParams.set('batch', 'west');
  url.searchParams.append('tag', 'A+B');
  url.searchParams.append('tag', 'café');
  const response = await fetch(url);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}
```

The query is `?batch=west&tag=A%2BB&tag=caf%C3%A9`. `append` adds a new pair without replacing an earlier value with the same key. `set` is appropriate for the single `batch` value.

#### I09

```bash
set -o pipefail
find ./reports -maxdepth 1 -type f -name '*.txt' -print0 |
  while IFS= read -r -d '' path; do
      count=$(wc -c < "$path") || exit 1
      printf '%s\t%q\n' "$count" "$path"
  done
```

`-print0` and `read -d ''` use NUL as the record delimiter. A Linux filename can contain LF but cannot contain NUL. The quotes and `read -r` preserve spaces and backslashes, and `%q` makes unusual characters readable in one output line. The input redirection gives `wc` the file contents, so its output is just the count.

#### I10

```python
import subprocess

def byte_count(data: bytes) -> int:
    result = subprocess.run(
        ['/usr/bin/wc', '-c'], input=data, capture_output=True,
        env={'LC_ALL': 'C'}, timeout=3, check=True,
    )
    return int(result.stdout)
```

`check=True` propagates a nonzero result with the captured stderr available on the exception. `timeout` limits the wait. Reviewers can see the exact executable, option, data channel, and output format. For example, `byte_count(b'\x00\xff\n')` returns 3.

#### I11

```bash
tar -tzf lab.tar.gz
set -o pipefail
tar -xOzf lab.tar.gz -- summary.txt | wc -c
```

In the second command `-O` sends the selected member to stdout, which becomes the input to `wc`. Archive diagnostics go to stderr. `pipefail` surfaces a `tar` failure even if `wc` successfully counts the bytes it received.

#### I12

```sql
SELECT id FROM samples
WHERE label LIKE 'amber\_%' ESCAPE '\'
ORDER BY id;
```

The literal-underscore query returns `7`. `LIKE 'amber_%'` returns `1, 2, 6, 7`. Its unescaped `_` matches a single character, so a hyphen also qualifies.

#### I13

```sql
SELECT id, 100 - score AS points_left FROM samples
WHERE 100 - score BETWEEN 10 AND 20
ORDER BY id;
```

The rows are `(1, 18)`, `(4, 18)`, `(7, 18)`, `(8, 12)`. Subtracting an unknown `score` produces `NULL`, and the range comparison becomes unknown. ID 3 is left out.

#### I14

```sql
SELECT id FROM samples
WHERE (kind = 'leaf' AND batch = 'west' AND score >= 82)
   OR (kind = 'seed' AND batch = 'east' AND score >= 85)
ORDER BY id;
```

The IDs are `4, 5, 7`. ID 3 is a west-batch leaf, but `score >= 82` yields unknown for that row. It does not satisfy either group.

#### I15

```sql
SELECT id, score FROM samples
WHERE score IS NOT NULL
ORDER BY score DESC, id ASC
LIMIT 2 OFFSET 2;
```

The rows are `(1, 82)` and `(4, 82)`. Three rows have score 82. Ordering only by score leaves their relative order unspecified, which can move tied rows between pages. ID gives a complete ordering for a fixed dataset. [SQLite SELECT processing](https://www.sqlite.org/lang_select.html)

### Advanced answers

#### A01

```python
MAX_PAYLOAD = 1024

def encode_frame(payload: bytes) -> bytes:
    if len(payload) > MAX_PAYLOAD:
        raise ValueError('payload too large')
    return len(payload).to_bytes(2, 'big') + payload

def decode_frame(frame: bytes) -> bytes:
    if len(frame) < 2:
        raise ValueError('incomplete header')
    length = int.from_bytes(frame[:2], 'big')
    if length > MAX_PAYLOAD:
        raise ValueError('payload too large')
    if len(frame) != 2 + length:
        raise ValueError('frame size does not match header')
    return frame[2:]
```

The frame is `00 06 00 63 61 66 c3 a9`. The two-byte count covers the one leading zero and the five bytes for `café`. The payload remains ordinary bytes. A declared zero length succeeds when the total frame contains only its two-byte header.

#### A02

```python
def read_exact(stream, count: int, *, allow_end=False) -> bytes | None:
    result = bytearray()
    while len(result) < count:
        part = stream.read(count - len(result))
        if part == b'':
            if allow_end and not result:
                return None
            raise EOFError('truncated frame')
        result.extend(part)
    return bytes(result)


def read_frame(stream) -> bytes | None:
    header = read_exact(stream, 2, allow_end=True)
    if header is None:
        return None
    length = int.from_bytes(header, 'big')
    if length > 1024:
        raise ValueError('payload too large')
    return read_exact(stream, length)
```

This targets a blocking binary reader whose `read` returns `b''` at EOF. The loop accumulates each successful short read, so a one-byte reader works for both header and payload. The `allow_end` case applies only before any header arrives. A declared empty body needs no read and returns `b''`, which stays distinct from the `None` for clean end of stream.

#### A03

```python
import base64
import re

def unpack(text: str) -> bytes:
    prefix, delimiter, encoded = text.partition(':')
    if not delimiter or re.fullmatch(r'0|[1-9][0-9]{0,3}', prefix) is None:
        raise ValueError('invalid length field')
    length = int(prefix)
    if length > 1024 or len(encoded) != 4 * ((length + 2) // 3):
        raise ValueError('incorrect encoded size')

    raw = base64.b64decode(encoded.encode('ascii'), validate=True)
    if len(raw) != length or base64.b64encode(raw).decode('ascii') != encoded:
        raise ValueError('noncanonical or mismatched payload')
    return raw
```

`3:AP8K` gives `00 ff 0a`. `03:AP8K` fails the length spelling check. `2:AP8K` passes the encoded-size check but decodes to three bytes, so it fails the count check. `1:Zh==` can decode to `f`. Re-encoding produces the canonical `Zg==`, so the final check rejects the spelling. The empty record is `0:`.

#### A04

```python
import base64

def import_report(envelope: bytes) -> bytes:
    reversed_hex = base64.b64decode(envelope, validate=True).decode('ascii')
    return bytes.fromhex(reversed_hex[::-1])[::-1]
```

Undo Base64, reverse the hex **characters**, decode hex pairs, and reverse the bytes. For `00 a5 10 0a` the intermediate hex text before its character reversal is `0a10a500`. Reversing those characters gives `005a01a0`, so hex decoding too early can swap the two digits within a byte. A round trip through the supplied `export` recovers `00 a5 10 0a`.

#### A05

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import parse_qs, urlencode, urlsplit

class Handler(BaseHTTPRequestHandler):
    protocol_version = 'HTTP/1.1'

    def reply(self, status, body=b'', *, location=None):
        self.send_response(status)
        self.send_header('Content-Length', str(len(body)))
        self.send_header('Content-Type', 'text/plain; charset=utf-8')
        self.send_header('Connection', 'close')
        if location is not None:
            self.send_header('Location', location)
        self.end_headers()
        self.close_connection = True
        if body:
            self.wfile.write(body)

    def do_GET(self):
        target = urlsplit(self.path)
        if target.path == '/jump':
            self.reply(303, location='/view?' + urlencode({'label': 'café'}))
        elif target.path == '/view':
            try:
                fields = parse_qs(target.query, keep_blank_values=True,
                                  max_num_fields=4, errors='strict')
            except ValueError:
                self.reply(400, b'invalid query\n')
                return
            labels = fields.get('label', [])
            if len(labels) != 1 or not labels[0]:
                self.reply(400, b'expected one label\n')
                return
            self.reply(200, (labels[0] + '\n').encode('utf-8'))
        else:
            self.reply(404, b'unknown path\n')

if __name__ == '__main__':
    with HTTPServer(('127.0.0.1', 8765), Handler) as server:
        server.serve_forever()
```

```bash
curl -sS -i -L http://127.0.0.1:8765/jump
```

The first response announces `303`, a `Location` of `/view?label=caf%C3%A9`, and zero body bytes. The next is `200` with a six-byte body for `café\n`. The length is taken after encoding so it counts wire bytes.

#### A06

```python
from contextlib import closing
from http.client import HTTPConnection
from http.cookies import SimpleCookie
import json

def check_view_flow(port=8765):
    def get(path, headers=None):
        with closing(HTTPConnection('127.0.0.1', port, timeout=3)) as conn:
            conn.request('GET', path, headers=headers or {})
            response = conn.getresponse()
            return response.status, response.headers, response.read()

    status, headers, _ = get('/choose?view=compact')
    assert status == 303 and headers['Location'] == '/report'
    cookies = SimpleCookie(headers.get('Set-Cookie', ''))
    assert 'view' in cookies and cookies['view'].value == 'compact'

    status, _, body = get('/report', {'Cookie': 'view=compact'})
    assert status == 200 and json.loads(body)['view'] == 'compact'
    status, _, body = get('/report')
    assert status == 200 and json.loads(body)['view'] == 'default'
```

Each caller explicitly chooses the path and headers. This test first checks the redirect response itself, then uses a correctly scoped preference in one request and omits it from a control request. The test can detect a handler that always returns `compact` even when no cookie arrives.

#### A07

```python
from contextlib import closing
from http.client import HTTPConnection
import json
from urllib.parse import urlencode

def create_sample(label, batch):
    body = urlencode({'label': label, 'batch': batch}).encode('ascii')
    with closing(HTTPConnection('127.0.0.1', 8765, timeout=3)) as conn:
        conn.request('POST', '/samples', body, {
            'Content-Type': 'application/x-www-form-urlencoded',
        })
        response = conn.getresponse()
        if response.status != 201:
            raise ValueError(f'expected 201, received {response.status}')
        media = response.getheader('Content-Type', '').split(';', 1)[0].strip()
        if media.lower() != 'application/json':
            raise ValueError('expected JSON response')
        data = response.read(4097)
        if len(data) > 4096:
            raise ValueError('body too large')
        result = json.loads(data)
        if not isinstance(result, dict):
            raise ValueError('expected an object')
        sample_id = result.get('id')
        if type(sample_id) is not int or sample_id < 1 or result.get('label') != label:
            raise ValueError('invalid sample response')
        return sample_id
```

The HTTP client supplies framing for the bytes body. Receiving a reply proves communication occurred. The status shows whether the application claims creation, and the media type and parsed fields verify that the reply matches its contract. The exact integer test also rejects JSON booleans, which Python decodes to values that are subclasses of `int`.

#### A08

```javascript
async function submitSample() {
  const body = new URLSearchParams({ label: 'café + tea', batch: 'east' });
  const response = await fetch('/submit', { method: 'POST', body, redirect: 'follow' });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return { url: response.url, data: await response.json() };
}
```

`URLSearchParams` gives the request a URL-encoded form body. Fetch follows `303` with a GET to `/receipt`, and `response.url` gives the final URL. If a server returns `200` containing JavaScript that navigates, a terminal client sees a `200` and the script source. A browser that runs the script makes the next request. [HTTP 303](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/303)

#### A09

```python
import os
import stat

def special_files(directory):
    results = []
    with os.scandir(directory) as entries:
        for entry in entries:
            mode = entry.stat(follow_symlinks=False).st_mode
            if not stat.S_ISREG(mode):
                continue
            set_user = bool(mode & stat.S_ISUID)
            set_group = bool(mode & stat.S_ISGID)
            if set_user or set_group:
                results.append((entry.name, set_user, set_group))
    return sorted(results)
```

The tuples are `('alpha', True, False)` and `('beta', False, True)`. They describe the files’ metadata. Execution behavior also depends on the ownership, whether and how the file is executed, mount settings, and process restrictions such as `no_new_privs`. Read the mode as a review signal and verify effective credentials in the actual deployment. [Linux `execve(2)`](https://man7.org/linux/man-pages/man2/execve.2.html)

#### A10

```bash
#!/usr/bin/env bash
set -euo pipefail
work=$(mktemp ./.decoded.XXXXXX)
trap 'rm -f -- "$work"' EXIT

base32 --decode transport.txt | gzip -dc > "$work"
mv -fT -- "$work" decoded.bin
```

A stage can produce some output before failing, so the pipeline writes only to the temporary path. `pipefail` surfaces the failure and `-e` exits before the rename. On success both paths are in the same directory, so the rename publishes the completed file. The exit trap removes any leftover temporary file.

#### A11

Have the caller resolve and open the one authorized report read-only, using a fixed internal selection rule. Pass that open descriptor as the worker’s stdin. The worker runs under a dedicated unprivileged identity, inherits only stdin and the required output and error descriptors, and invokes a fixed byte-counting routine. It returns the count to its caller through stdout and diagnostics through stderr. Use an ordinary fixture to verify that an unrecognized report name is rejected before the worker starts. Give the worker a fixture path as an extra operand and assert that the interface rejects extra operands. These checks cover separate selection and execution boundaries.

#### A12

```python
def lookup(db, label, order, limit):
    orders = {
        'id': 'id ASC',
        'score': 'score IS NULL, score DESC, id ASC',
    }
    if order not in orders or type(limit) is not int or not 1 <= limit <= 100:
        raise ValueError('invalid ordering or limit')
    sql = (
        'SELECT id, label, score FROM samples WHERE label = ? '
        f'ORDER BY {orders[order]} LIMIT ?'
    )
    return db.execute(sql, (label, limit)).fetchall()
```

`lookup(db, "O'Reilly", 'score', 10)` returns `[(8, "O'Reilly", 88)]`. The label remains a value even with an apostrophe in it. The order expression comes from predefined SQL because it specifies how the statement is evaluated. [Python `sqlite3` parameter binding](https://docs.python.org/3/library/sqlite3.html)

#### A13

```sql
SELECT name FROM sqlite_schema
WHERE type = 'table' AND name NOT GLOB 'sqlite_*' ORDER BY name;

SELECT name FROM sqlite_schema
WHERE type = 'index' AND tbl_name = 'samples' AND sql IS NOT NULL
ORDER BY name;

SELECT name, type, pk FROM pragma_table_info('samples') ORDER BY cid;
```

The table is `samples` and the explicitly created index is `samples_batch_idx`. The column rows are `(id, INTEGER, 1)`, `(label, TEXT, 0)`, `(kind, TEXT, 0)`, `(score, INTEGER, 0)`, and `(batch, TEXT, 0)`. `pk` gives the position within the primary key, or zero for other columns. [SQLite PRAGMA statements](https://www.sqlite.org/pragma.html)

#### A14

```sql
SELECT id, substr(label, 1, 4) AS prefix, score
FROM samples
WHERE (kind = 'leaf' AND (batch = 'west' OR score >= 80))
   OR (kind = 'seed' AND score >= 90)
ORDER BY score IS NULL, score DESC, id ASC
LIMIT 3 OFFSET 1;
```

Before the limit, the order is `5, 1, 4, 7, 3`. The page is `(1, 'ambe', 82)`, `(4, 'blue', 82)`, `(7, 'ambe', 82)`. ID 3 qualifies because it is a west-batch leaf. Its null score sorts it last in the filtered result.

#### A15

```sql
SELECT id, score FROM samples WHERE score IS NOT NULL
ORDER BY score DESC, id ASC LIMIT 3;

SELECT id, score FROM samples
WHERE score IS NOT NULL
  AND (score < :last_score OR (score = :last_score AND id > :last_id))
ORDER BY score DESC, id ASC LIMIT 3;
```

The first page is `(5, 91)`, `(8, 88)`, `(1, 82)`. Bind `last_score=82` and `last_id=1` in the second query. Its result is `(4, 82)`, `(7, 82)`, `(2, 75)`. With descending score, a smaller score is later. With equal scores, a higher ID is later. Applying both comparisons resumes at the correct point among the ties on a fixed dataset.
