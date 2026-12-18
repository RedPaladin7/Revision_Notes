# pwn.college Playing With Programs

## Follow one message across four interfaces

In the previous guide, `W:retry` went from a file into a C program’s memory. Here we’ll follow a similar event, `W:café`, as it moves between a file, a program, an HTTP request, and SQLite. The accent is deliberate. It makes the difference between characters, bytes, and percent-encoded text easy to see.

Keep asking four questions as you work through the example. **Which program receives the data? Which channel carries it? What representation does that channel expect? What happens next?** Run the exercises in a fresh directory on Linux, using a UTF-8 terminal. You’ll need Python 3.9 or later and `curl`. Python includes the `sqlite3` module used for the queries.

| Dojo module | What you will work through |
|---|---|
| [Dealing with Data](https://pwn.college/fundamentals/data-dealings/) | Pick the right input channel, inspect byte boundaries, and unwrap text, hex, and Base64. |
| [Talking Web](https://pwn.college/fundamentals/talking-web/) | Send the same record as HTTP, then trace routing, parameters, headers, redirects, cookies, and stored state. |
| [Program Misuse](https://pwn.college/fundamentals/program-misuse/) | Trace what ordinary utilities read and write, and reason about what changes when a process has extra authority. |
| [SQL Playground](https://pwn.college/fundamentals/sql-playground/) | Query the event data directly, including expressions, filters, ordering, limits, and schema metadata. |

## 1. Start with the exact bytes a local program receives

Create a sample file. The octal escapes spell the two UTF-8 bytes for `é`, so this command gives the same bytes regardless of your terminal’s input encoding.

```bash
printf 'W:caf\303\251\n' > event.bin
od -An -tx1 event.bin
wc -c < event.bin
```

```text
57 3a 63 61 66 c3 a9 0a
8
```

`57 3a` is `W:`. `63 61 66 c3 a9` is `café` in UTF-8. `0a` ends the record. The message has **four Unicode code points and five UTF-8 bytes**. The complete file has eight bytes because it also contains the two-byte prefix and the final LF. `repr()` is a useful first look when invisible characters are involved. It shows a line break as `\n` and preserves escapes in a bytes display.

Save this as `event.py`. The format is one `I:message` or `W:message` record with an optional trailing LF. It treats spaces as part of the message.

```python
import argparse
import sys

MAX_RECORD = 4096


def decode_record(data):
    if len(data) > MAX_RECORD:
        raise ValueError("record too long")
    tag, separator, payload = data.removesuffix(b"\n").partition(b":")
    if not separator or tag not in (b"I", b"W") or not payload:
        raise ValueError("expected I:message or W:message")
    if any(byte in payload for byte in (b"\n", b"\r", b"\x00")):
        raise ValueError("expected one line of text")
    return tag.decode("ascii"), payload.decode("utf-8")


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("source", nargs="?", default="-")
    source = parser.parse_args().source
    try:
        if source == "-":
            data = sys.stdin.buffer.read(MAX_RECORD + 1)
        else:
            with open(source, "rb") as stream:
                data = stream.read(MAX_RECORD + 1)
        kind, message = decode_record(data)
    except (OSError, ValueError) as error:
        print(f"event: {error}", file=sys.stderr)
        return 2
    code_points = len(message)
    byte_count = len(message.encode("utf-8"))
    print(f"{kind} {message!r}: {code_points} code points, {byte_count} UTF-8 bytes")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

```bash
python3 event.py event.bin
python3 event.py < event.bin
printf 'W:caf\303\251' | python3 event.py
```

All three print `W 'café': 4 code points, 5 UTF-8 bytes`. In the first command, `event.bin` is an argument and the program opens the file. The second command leaves that job to the shell, which connects the file to stdin. In the third command, `printf` supplies stdin through a pipe, with no trailing newline. The parser accepts both endings because it removes exactly one final LF. Replacing that step with `.strip()` would also remove valid whitespace from the message.

A program calling `read()` on a stream normally needs to see EOF to know it has received everything it requested. Here Python asks for up to 4,097 bytes and the parser reserves the extra byte to detect oversized records. At the terminal, the reader will keep waiting after you press Enter for a short record. Pressing Ctrl-D with no pending characters usually sends EOF in a normal Linux terminal. A pipe sees EOF after all its write ends close. In this example `printf` exits and closes its end of the pipe.

| If the source uses… | Provide data through… |
|---|---|
| `sys.argv` or `argparse` | An argument, quoted if it contains shell-significant characters or spaces |
| `sys.stdin.buffer` | The terminal, an input redirection, or a pipe |
| `open(source, "rb")` | The file at the path the program uses, resolved relative to its working directory if the path is relative |
| `os.environ` | An environment variable supplied to the child process |

**Check yourself.** `python3 event.py 'W:café'` treats `W:café` as a filename. To send those bytes over stdin, give the data to `printf` and pipe its output into `event.py`. Keep separate track of what your shell parses and what your script parses.

For a repeatable check from Python, pass an argument list directly and send bytes with `input`. `subprocess.run()` supplies the input, closes the child’s stdin, and collects stdout, stderr, and the exit status. The timeout bounds the wait if you change the program. [Python `subprocess`](https://docs.python.org/3/library/subprocess.html)

```python
import subprocess
import sys

result = subprocess.run(
    [sys.executable, "event.py"],
    input="W:café\n".encode("utf-8"),
    capture_output=True,
    timeout=3,
    check=True,
)
print(result.stdout.decode("utf-8"), end="")
```

## 2. Unwrap the representation one layer at a time

The file contains bytes. Hex and Base64 are two ways to write those bytes in text. UTF-8 is the rule used to turn the original Unicode text into bytes or back again. Keep those transformations in order, just as you would keep JSON deserialization separate from parsing a domain value.

| Form | Value for our record | How to interpret it |
|---|---|---|
| Unicode text | `W:café\n` | Six visible characters plus a newline |
| Bytes displayed as hex | `57 3a 63 61 66 c3 a9 0a` | Eight byte values, with two hex digits per byte |
| Hex as a text string | `573a636166c3a90a` | Sixteen characters that describe the eight bytes |
| Base64 as a text string | `VzpjYWbDqQo=` | Twelve characters that describe the same bytes. The final `=` is padding here. |

```python
from base64 import b64decode, b64encode
from pathlib import Path

raw = Path("event.bin").read_bytes()
assert raw.hex() == "573a636166c3a90a"
assert bytes.fromhex(raw.hex()) == raw
assert b64encode(raw) == b"VzpjYWbDqQo="
assert b64decode(b"VzpjYWbDqQo=", validate=True) == raw
assert raw.decode("utf-8") == "W:café\n"

nested = b64encode(raw.hex().encode("ascii"))
hex_text = b64decode(nested, validate=True).decode("ascii")
assert bytes.fromhex(hex_text).decode("utf-8") == "W:café\n"

number_bytes = b"\x57\x3a"
assert int.from_bytes(number_bytes, "big") == 0x573A
assert int.from_bytes(number_bytes, "little") == 0x3A57
```

A hex dump shows the order bytes actually appear. Endianness matters when a field interprets multiple bytes as one integer. Here `57 3a` means `W:` when read as UTF-8 text. The same bytes give different numbers when interpreted as a two-byte integer. Likewise, UTF-16 uses two-byte code units and therefore has byte-order variants. For example, `é` is `e9 00` in UTF-16LE and `00 e9` in UTF-16BE. A byte-order mark can identify the order in formats that use it. It is the file or protocol format that tells the reader which interpretation is appropriate.

Base64 encodes three input bytes into four output characters, with padding for a partial group in the standard padded format. Anyone with the encoded data can reverse it. If you have several layers of encoding, write down the input and output type after each step. In the `nested` example, Base64 decoding yields **ASCII bytes that spell hex**. The hex decode is what recovers the original record. Inspect each intermediate value before going further. [Python binary-to-text encodings](https://docs.python.org/3/library/base64.html)

**Check yourself.** If `od` shows `30 61`, the two file bytes spell `0a`. The newline byte appears only after hex decoding. If `od` shows just `0a`, it is already the newline byte.

## 3. Put the same data in an HTTP request

The file and the pipe carried record bytes directly. A web server needs a message that says which operation you want before it can interpret the data. In HTTP/1.1, the method, request target, and version form the first line. Headers follow. An empty line ends the header section. A body can follow when the request uses one. Wire line endings are CRLF, written `\r\n` in code. [HTTP/1.1 message format](https://www.rfc-editor.org/rfc/rfc9112.html)

Keep these pieces separate in `http://127.0.0.1:8765/events?kind=W`:

| Piece | Purpose |
|---|---|
| `http` | Scheme. This local example uses HTTP over TCP. HTTPS adds TLS. |
| `127.0.0.1:8765` | Where the client connects. `127.0.0.1` is the loopback address. |
| `Host: 127.0.0.1:8765` | HTTP/1.1 header identifying the intended authority. A server can use this for virtual hosting when several sites share an IP and port. |
| `/events` | Path used for routing. |
| `kind=W` | Query string. It is part of the request target and the application can parse it into fields. |

The local server below uses the same `decode_record` function from `event.py` and saves accepted events. It has three routes you can trace in source:

| Request | What the handler reads | What it returns |
|---|---|---|
| `POST /events` | `kind` and `message` in a form body | `201 Created` with the new row ID |
| `GET /events` | Optional `kind` query parameter or saved view preference | `200 OK` with matching rows |
| `GET /view?kind=W` | The `kind` query parameter | `303 See Other` with `Location` and `Set-Cookie` headers |

Save this as `event_web.py` next to `event.py`. It listens on loopback and creates `events.db` in the current directory. Keep these files together throughout the exercises.

```python
from contextlib import closing
from http.cookies import CookieError, SimpleCookie
from http.server import BaseHTTPRequestHandler, HTTPServer
import json
import sqlite3
from urllib.parse import parse_qs, urlsplit

from event import MAX_RECORD, decode_record

DB_PATH = "events.db"


def fields(encoded):
    return parse_qs(encoded, keep_blank_values=True, errors="strict", max_num_fields=8)


def one(values, name):
    matches = values.get(name, [])
    if len(matches) != 1:
        raise ValueError(f"expected one {name} field")
    return matches[0]


def kind_filter(value):
    if value not in ("I", "W"):
        raise ValueError("kind must be I or W")
    return value


class EventHandler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def reply(self, status, value, headers=()):
        body = json.dumps(value, ensure_ascii=False).encode("utf-8") + b"\n"
        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Connection", "close")
        for name, header_value in headers:
            self.send_header(name, header_value)
        self.end_headers()
        self.close_connection = True
        self.wfile.write(body)

    def cookie_kind(self):
        try:
            cookies = SimpleCookie(self.headers.get("Cookie", ""))
        except CookieError:
            return None
        view = cookies.get("view")
        return view.value if view and view.value in ("I", "W") else None

    def do_GET(self):
        try:
            target = urlsplit(self.path)
            if target.path == "/view":
                kind = kind_filter(one(fields(target.query), "kind"))
                self.reply(303, {"view": kind}, (
                    ("Location", "/events"),
                    ("Set-Cookie", f"view={kind}; Path=/; SameSite=Lax"),
                ))
                return
            if target.path != "/events":
                self.reply(404, {"error": "unknown route"})
                return
            query = fields(target.query)
            kind = kind_filter(one(query, "kind")) if "kind" in query else self.cookie_kind()
        except ValueError as error:
            self.reply(400, {"error": str(error)})
            return

        with closing(sqlite3.connect(DB_PATH)) as db:
            rows = db.execute(
                "SELECT id, kind, message FROM events WHERE (? IS NULL OR kind = ?) ORDER BY id",
                (kind, kind),
            ).fetchall()
        self.reply(200, {"events": rows})

    def do_POST(self):
        try:
            if urlsplit(self.path).path != "/events":
                self.reply(404, {"error": "unknown route"})
                return
            if self.headers.get_content_type() != "application/x-www-form-urlencoded":
                self.reply(415, {"error": "expected a URL-encoded form"})
                return
            lengths = self.headers.get_all("Content-Length", [])
            if self.headers.get("Transfer-Encoding") is not None or len(lengths) != 1:
                raise ValueError("expected one Content-Length and no Transfer-Encoding")
            if not lengths[0].isascii() or not lengths[0].isdecimal():
                raise ValueError("invalid Content-Length")
            length = int(lengths[0])
            if length > MAX_RECORD:
                self.reply(413, {"error": "form too large"})
                return
            body = self.rfile.read(length)
            if len(body) != length:
                raise ValueError("incomplete request body")
            form = fields(body.decode("ascii"))
            kind = kind_filter(one(form, "kind"))
            message = one(form, "message")
            kind, message = decode_record(f"{kind}:{message}".encode("utf-8"))
        except ValueError as error:
            self.reply(400, {"error": str(error)})
            return

        with closing(sqlite3.connect(DB_PATH)) as db, db:
            row_id = db.execute(
                "INSERT INTO events(kind, message) VALUES (?, ?)", (kind, message),
            ).lastrowid
        self.reply(201, {"id": row_id})


def main():
    with closing(sqlite3.connect(DB_PATH)) as db, db:
        db.execute("""
            CREATE TABLE IF NOT EXISTS events (
                id INTEGER PRIMARY KEY,
                kind TEXT NOT NULL CHECK (kind IN ('I', 'W')),
                message TEXT NOT NULL
            )
        """)
    with HTTPServer(("127.0.0.1", 8765), EventHandler) as server:
        print("Listening on http://127.0.0.1:8765", flush=True)
        server.serve_forever()


if __name__ == "__main__":
    main()
```

Run `python3 event_web.py` in one terminal and keep it open. Use a second terminal in the same directory for the commands below. The server is a small local teaching app. In Flask, look for the same boundaries in `@app.get(...)` or `@app.post(...)`, `request.args`, `request.form`, `request.headers`, `request.cookies`, and the handler’s response. Reading an app route by route tells you which field belongs in which part of the request.

## 4. Read the request on the wire, then let a client build it

### Start with a GET and check the response

```bash
curl --http1.1 -i 'http://127.0.0.1:8765/events?kind=W'
```

On an empty database, the response starts with `HTTP/1.1 200 OK` and ends with `{"events": []}`. The response has its own status line, headers, separator, and body. `-i` shows response headers alongside the body. `-v` shows request and response headers in a diagnostic trace on stderr. Try the same command with `/missing` to see HTTP `404`. A normal HTTP response can carry an error status even when the TCP connection and the client command both completed. `curl --fail-with-body` makes a status of 400 or above fail the command while preserving the response body. [HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview) · [curl manual](https://curl.se/docs/manpage.html)

Send the same GET with a plain Python TCP socket. This makes the exact bytes that `curl` supplied for you visible. A `netcat` client can also send prebuilt wire bytes. Both approaches leave HTTP formatting to your code.

```python
import socket

request = (
    b"GET /events?kind=W HTTP/1.1\r\n"
    b"Host: 127.0.0.1:8765\r\n"
    b"Connection: close\r\n"
    b"\r\n"
)
with socket.create_connection(("127.0.0.1", 8765), timeout=3) as connection:
    connection.sendall(request)
    with connection.makefile("rb") as response:
        print(response.read().decode("utf-8"), end="")
```

`socket.create_connection` sets up TCP. `sendall` sends the bytes of the request. TCP presents a stream of bytes. A receive call can deliver only part of a header or body, so one call cannot be assumed to return the whole HTTP response. This sample reads until EOF because the lab server closes the connection after each response. A general HTTP/1.1 client determines message boundaries from HTTP’s framing rules, including `Content-Length` or chunked transfer coding where applicable. When you need the response as a Python object, `urllib.request`, Requests, or a browser can parse the protocol for you. The raw socket is useful here because you can match the response to the request line by line.

If netcat is installed, send the same request by piping those bytes to `nc`.

```bash
printf 'GET /events?kind=W HTTP/1.1\r\nHost: 127.0.0.1:8765\r\nConnection: close\r\n\r\n' | nc 127.0.0.1 8765
```

### Now send the message in a POST form

```bash
curl -i --data-urlencode 'kind=W' --data-urlencode 'message=café' \
  http://127.0.0.1:8765/events
curl -i --data-urlencode 'kind=I' --data-urlencode 'message=boot' \
  http://127.0.0.1:8765/events
curl -sS 'http://127.0.0.1:8765/events?kind=W'
```

On a fresh run, the two POSTs return `201` and IDs `1` and `2`. The GET returns a body like `{"events": [[1, "W", "café"]]}`. The first POST body is `kind=W&message=caf%C3%A9` when the shell uses UTF-8. `Content-Type: application/x-www-form-urlencoded` tells the server how to parse it. The HTTP library locates the body, the form parser decodes the fields, and `decode_record` checks the resulting domain value. The final database write stores Unicode `café` as text.

Run the encoding step on its own to see what happens to `é`, a space, and a literal plus sign.

```python
from urllib.parse import parse_qs, urlencode

form = urlencode({"kind": "W", "message": "café + tea"})
print(form)
print(len(form.encode("ascii")))
assert parse_qs(form)["message"] == ["café + tea"]
```

This produces `kind=W&message=caf%C3%A9+%2B+tea` and length `32`. Each `%HH` represents a single byte. The two bytes of `é` become `%C3%A9`. In form encoding, `+` represents a space, so a literal plus needs `%2B`. A literal `&` inside a value would need `%26` to distinguish it from the separator between fields. Query strings often use the same encoding when built by form-style encoders. URL paths have their own rules, so decode each component with the parser for that component.

A GET URL can carry several query fields, such as `?kind=W&source=lab`. A POST targeting the same path can carry a query and a body simultaneously. The lab routes read the locations in the table above. Putting `message` only in the POST query leaves the body field missing. The HTTP method alone gives the server no instruction for parsing JSON or a form. For JSON, a client typically sends `Content-Type: application/json` with a serialized body such as `{"kind":"W","message":"café"}`. This server expects form data on `POST /events` and responds `415` to that JSON media type.

For a comparison, request `http://127.0.0.1:8765/events?kind=W&kind=I` and observe `400`. Repeated parameter names can legitimately occur in a general query string. `parse_qs` gives a list of values for each key. This route’s `one()` function defines a single-value contract and checks it before any query runs.

### Follow a redirect and see where state lives

```bash
curl -i 'http://127.0.0.1:8765/view?kind=W'
curl -sS -i -L -c cookies.txt 'http://127.0.0.1:8765/view?kind=W'
curl -sS -b cookies.txt 'http://127.0.0.1:8765/events'
curl -sS 'http://127.0.0.1:8765/events'
```

The first command displays `303 See Other`, `Location: /events`, and a `Set-Cookie` header setting `view=W`. `-L` makes curl follow the redirect, which creates a second request to `/events`. `-c cookies.txt` enables cookie handling and writes a cookie jar. `-b cookies.txt` reads the jar on the next invocation and sends a matching `Cookie: view=W` header. The request with the preference returns warnings. The final plain GET includes both records. A query like `?kind=I` takes precedence over the stored preference because that is the order implemented in `do_GET`.

HTTP starts each request with a fresh message. A cookie transports a value between requests by having the client store it and send it back. A server-side session often uses the same transport for an opaque session identifier and keeps the session data on the server. In this example the cookie holds the preference itself, and SQLite holds the event rows on disk. A fresh client can make a new request and see the same saved rows. Restarting the process also preserves the rows when it opens the same `events.db`. [HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)

The dojo also has exercises where you act as the listener, send a redirect response, or let JavaScript make the next request. Our local server already acts as the listener and emits a `Location` header. In a browser tab opened to `http://127.0.0.1:8765/events`, try `fetch('/events?kind=W').then(r => r.json()).then(console.log)` in the developer console. The Network panel shows the resulting request. A JavaScript navigation such as `location.assign('/events')` runs in the browser after the page loads. The `303` triggers navigation in an HTTP client that follows redirects even when no page script runs. Comments and scripts may be present in page source even when the rendered page hides them, while a response header remains part of HTTP metadata. Use the Network panel or `curl -i` to see headers and View Source to see the document bytes interpreted as text.

## 5. Follow the actions a program can take on your behalf

The event reader, the decompressor, and the web server all run as processes. Each has a working directory, arguments, inherited environment, open descriptors, and credentials. Those details determine how its features interact with the operating system. Start by observing where a harmless utility gets its data.

```bash
file event.bin
od -An -tx1 event.bin
gzip -c event.bin > event.bin.gz
gzip -dc event.bin.gz | python3 event.py
id -ru
id -u
ls -l event.bin event.bin.gz events.db
```

`file` reports a best-effort type. `od` shows the bytes. `gzip -c` writes compressed bytes to stdout, and `gzip -dc` decompresses to stdout. The Python program sees the same record as in section 1. The shell sets up the output redirection and the pipe. A `0` exit status from the last pipeline stage alone describes that stage. In Bash, `set -o pipefail` makes the pipeline report the rightmost nonzero exit status if a stage fails. Use `timeout` to bound a deliberate test against a program that would otherwise wait indefinitely.

If `strace` is available, compare the two file input paths in your own reader. Filter or search its output to find the lines for your sample rather than reading through Python’s startup activity.

```bash
strace -o open.trace -e trace=openat,read,write python3 event.py event.bin
strace -o stdin.trace -e trace=openat,read,write python3 event.py < event.bin
```

In `open.trace`, the child opens `event.bin` and reads the returned descriptor. In `stdin.trace`, the child reads descriptor `0`. The shell performed the named-file open for redirection before starting the traced program. This is how you distinguish an application’s own action from setup done by the process that launched it. [Linux `read(2)`](https://man7.org/linux/man-pages/man2/read.2.html)

### Apply that model to privilege

`id -ru` shows the real user ID and `id -u` the effective user ID. In an ordinary shell these are typically the same. Linux authorization decisions also consider group membership, capabilities, and other security controls. A set-user-ID executable can change the process’s effective user ID to the file owner under the conditions documented for `execve`. That is why a privilege review considers all the actions a service or helper can perform, including ordinary reads and writes. [Linux `execve(2)`](https://man7.org/linux/man-pages/man2/execve.2.html)

The Program Misuse module groups common programs whose features can have a broader effect under extra authority. For a defensive review, ask which operation is actually necessary and which inputs or resources the design allows it to use.

| Capability | Examples from the module | What to check in software you maintain |
|---|---|---|
| Read and transform bytes | `cat`, `head`, `od`, `base64` | Which paths or already-open descriptors supply the bytes, and where does the output go? |
| Create or change filesystem state | `cp`, `mv`, archive tools, editors | Which directories and objects is the process allowed to modify? |
| Evaluate programs or start other processes | Shells, language interpreters, build tools | Can the operation be implemented with a narrower interface and an explicit executable and argument list? |
| Carry data to another process or network endpoint | Socket utilities | Which direction and destination does the program actually need? |
| Change how a program starts or runs | `env`, `timeout`, `stdbuf` | Which environment and descriptors are inherited? Does the caller need a timeout or distinct exit-status handling? |

Our event service needs to bind a local unprivileged port and read and write `events.db` in its working directory. It can run as the user who owns that directory. The API lets a client add or list events through the routes. Linux gives the process the filesystem access of its service account, so the permissions assigned to that account determine what other files the process can reach. [Program Misuse module and mitigations](https://pwn.college/fundamentals/program-misuse/)

## 6. Query the stored message in SQL

At this point `café` has crossed three boundaries. It arrived from the CLI as UTF-8 bytes, arrived over HTTP as a percent-encoded form value, and now lives in a SQLite table as text. Inspect the database to finish the trace. The SQL Playground module focuses on reading and reshaping data with `SELECT`.

Use a read-only connection to the `events.db` you just populated. Enter this in a fresh Python REPL opened in the lab directory. The `show` helper displays results for the SQL examples that follow.

```python
import sqlite3

db = sqlite3.connect("file:events.db?mode=ro", uri=True)


def show(sql, parameters=()):
    for row in db.execute(sql, parameters):
        print(row)


show("SELECT id, kind, message FROM events ORDER BY id")
```

```text
(1, 'W', 'café')
(2, 'I', 'boot')
```

Read `SELECT message FROM events WHERE kind = 'W'` in the order you would build it. Start with rows in `events`, keep rows matching `kind = 'W'`, then return only the `message` column. A filter may use a column even when that column is absent from the result. Add `ORDER BY` when order is part of the task. Use `LIMIT` after defining which rows should come first. [SQLite `SELECT`](https://www.sqlite.org/lang_select.html)

| Task | SQL to pass to `show()` | Result with the two example rows |
|---|---|---|
| Project one column and filter by value | `SELECT message FROM events WHERE kind = 'W'` | `café` |
| Exclude a value | `SELECT message FROM events WHERE kind <> 'W'` | `boot` |
| Match a prefix | `SELECT message FROM events WHERE message LIKE 'caf%'` | `café`. `%` matches zero or more characters and `_` matches one. |
| Filter with an expression | `SELECT message FROM events WHERE substr(message, 1, 3) = 'caf'` | `café`. In SQLite `substr` starts at position 1 for the first character. |
| Return a computed column | `SELECT substr(message, 1, 3) AS prefix FROM events ORDER BY id` | `caf`, then `boo` |
| Group conditions explicitly | `SELECT id FROM events WHERE (kind = 'I' OR kind = 'W') AND id > 1` | `2` |
| Pick a row by ordering | `SELECT message FROM events ORDER BY id DESC LIMIT 1` | `boot` |
| Skip one row in that order | `SELECT message FROM events ORDER BY id DESC LIMIT 1 OFFSET 1` | `café` |
| Discover table names | `SELECT name FROM sqlite_schema WHERE type = 'table' ORDER BY name` | `events` |
| Inspect columns | `PRAGMA table_info(events)` | Column names, declared types, and key information for `id`, `kind`, and `message` |

For conditionals, `AND` binds more tightly than `OR`. Parenthesize groups to make the filter readable. SQL also has a `NULL` value. To test whether a column is null, use `IS NULL`. An ordinary comparison such as `kind <> 'W'` matches `I` in the lab. For a nullable column, the same comparison yields unknown on null values, and `WHERE` keeps only true results. The lab schema marks `kind` as `NOT NULL`.

Use an expression to inspect the same text-versus-byte distinction you saw with `od`.

```python
show("""
    SELECT message, length(message), length(CAST(message AS BLOB)), hex(message)
    FROM events
    WHERE kind = ?
""", ("W",))
```

This returns `('café', 4, 5, '636166C3A9')`. SQLite counts four code points for the text. In this UTF-8 database, casting it to a BLOB gives five bytes. The hex contains only the message. The prefix `57 3a` and LF `0a` were framing in the original file.

The `?` is a placeholder for a value. The query text gives SQLite the operation and the tuple supplies the value separately. The same pattern works for a name containing an apostrophe or any other ordinary text. The web server uses it on both `INSERT` and `SELECT`. SQL identifiers such as a column name are part of the statement’s structure. If an application lets the user choose a sort column, map a small list of accepted choices to predefined SQL expressions. [Python `sqlite3` parameter binding](https://docs.python.org/3/library/sqlite3.html) · [SQLite core functions](https://www.sqlite.org/lang_corefunc.html)

Close the connection with `db.close()` when you finish the queries. Stop the local server with Ctrl-C in its terminal.

## Check that you can trace the whole route

| Prompt | What you should be able to explain |
|---|---|
| The program receives `café\r\n` instead of `café\n`. Where can you see the difference? | `repr` or the hex dump exposes the extra `0d` byte. Our reader removes one LF and rejects the remaining CR. |
| The string has four code points. Why can you see `5`, `9`, and `32` in different steps? | `5` counts the UTF-8 bytes of `café`. `9` counts the ASCII characters of `caf%C3%A9`. `32` counts the bytes of the full two-field form containing `café + tea`. |
| A request reaches the server and returns `404`. What has already succeeded? | The socket and enough HTTP parsing to generate a response. Inspect the method and path next. |
| Why can two clients get different results from `GET /events` against the same DB? | Their query strings or preference cookies can differ. The rows themselves are server-side state. |
| How can you spot whether a program opened the file itself? | Identify which descriptor it reads and look for the matching open in its own system-call trace. |
| How do you get the latest two warning messages? | `SELECT message FROM events WHERE kind = 'W' ORDER BY id DESC LIMIT 2` orders the matching rows by newest insertion ID first. |

For one final experiment, send an information event with the message `café + tea`. Predict the form body with `urlencode`, check the response status with `curl -i`, and run a SQL query to compare the stored message’s character count and UTF-8 byte count. The decoded text should contain a literal plus and both spaces. If something differs, inspect the first boundary where the observed bytes diverge from your prediction.
