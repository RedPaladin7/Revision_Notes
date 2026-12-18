# pwn.college Intro to Programming Languages Practice Workbook

These are original practice problems based on the published pwn.college LecLabs and projects. Each question names its corresponding module. The fixtures are self-contained. Start with the short lab tasks, then work up to problems that make you combine several of the course’s techniques. Use C17 on Linux, adding `-D_POSIX_C_SOURCE=200809L` for `getline` and `strdup`. Use C++17, portable Scheme, and SWI-Prolog for the other exercises. The code answers show the requested function or program. Function snippets assume the types supplied in their questions and the appropriate standard headers.

[Beginner](#beginner) · [Intermediate](#intermediate) · [Advanced](#advanced) · [Worked answers](#worked-answers)

| Course block | Practice in this workbook | Official material |
|---|---|---|
| 1.0 Linux | Regex and pipelines, test input, build and test from the shell | [LecLabs](https://pwn.college/intro-to-programming-languages/10-lela-intro-linux/) · [Project](https://pwn.college/intro-to-programming-languages/10-proj-intro-linux/) |
| 2.1 C | `argc`/`argv`, `scanf`, `getchar`, control flow and testing | [LecLabs](https://pwn.college/intro-to-programming-languages/21-lela-c-intro-vars/) · [Project](https://pwn.college/intro-to-programming-languages/21-proj-c-intro-vars/) |
| 2.2–2.3 C strings and pointers | File transforms, bounded copy, substring scans, tokenization, Pig Latin | [Arrays and strings](https://pwn.college/intro-to-programming-languages/22-lela-arrays-strings/) · [Pointers](https://pwn.college/intro-to-programming-languages/23-lela-pointers/) · [Pig Latin project](https://pwn.college/intro-to-programming-languages/23-proj-pointers/) |
| 2.4–2.7 Structs, builds, and memory | Song records, Make, heap-backed lists, filtering and pagination, dungeon room data, double and triple pointers | [Structs and Makefiles](https://pwn.college/intro-to-programming-languages/24-lela-struct-make/) · [Heaps and Paging](https://pwn.college/intro-to-programming-languages/25-lela-heap/) · [MUD project](https://pwn.college/intro-to-programming-languages/25-proj-mud/) · [Advanced Memory](https://pwn.college/intro-to-programming-languages/27-lela-advanced-memory/) |
| 3.1–3.3 C++ and OO | File and JSON input, shops, polymorphism, container use, smart pointers, operator overloads | [C++ intro](https://pwn.college/intro-to-programming-languages/31-lela-cpp-intro/) · [OO](https://pwn.college/intro-to-programming-languages/32-lela-oo/) · [Shop project](https://pwn.college/intro-to-programming-languages/32-proj-mudshop/) · [Advanced C++](https://pwn.college/intro-to-programming-languages/33-lela-advanced-cpp/) · [Battle project](https://pwn.college/intro-to-programming-languages/33-proj-pokemud/) |
| 3.4 Search and Heap | Grid BFS, reconstructing room paths, array-backed min-heaps | [LecLabs](https://pwn.college/intro-to-programming-languages/34-lela-search/) · [BFS driver](https://pwn.college/intro-to-programming-languages/34-ec-muddydriver/) |
| 4.1–4.2 Scheme | Predicates, string processing, recursion, higher-order functions | [Scheme Intro](https://pwn.college/intro-to-programming-languages/41-lela-scheme/) · [Functions and lists](https://pwn.college/intro-to-programming-languages/42-lela-scheme/) · [Scheme project](https://pwn.college/intro-to-programming-languages/42-scheme/) |
| 5.0 Prolog | Facts and rules, recursive relations, arithmetic, `findall`, graph paths, coloring | [LecLabs](https://pwn.college/intro-to-programming-languages/50-lela-prolog/) · [Coloring project](https://pwn.college/intro-to-programming-languages/50-proj-prolog/) |

## Beginner

### B01 · 1.0 · Extract failed test names — coding

Write a Bash pipeline that reads the file below, selects only rows beginning with `FAIL|`, extracts the test name in field 2, and writes names to `failed.txt` in input order. Give its exact contents.

```text
PASS|boot|0
FAIL|empty file|1
XFAIL|known issue|1
FAIL|room 7|2
```

### B02 · 1.0 and 2.1 · Choose test inputs for branches

A small C tool prints `invalid` and exits 2 for readings below 0 or above 100. In range, it prints `low` for values below 40 and `ready` otherwise, exiting 0. Give a test table covering the two invalid directions, both valid outcomes, and both sides of the valid threshold. Include inputs at the domain endpoints.

### B03 · 2.1–2.2 · Read past the rest of a line — coding

A program successfully calls `scanf("%d", &count)` on stdin containing `23\nB\n`. What does the next `getchar()` return? Write a function `int discard_line(FILE *in)` that consumes through LF or EOF and returns that stopping value. Use it to explain how the program reaches `B`.

### B04 · 2.2 · Uppercase a file stream — coding

Implement `bool uppercase_stream(FILE *in, FILE *out)`. Copy input byte by byte, uppercasing letters with `toupper`, until EOF. Preserve newlines and handle input and output failures. Assume the C locale. Give the output for `Drum 2!\n`. The caller owns both streams.

### B05 · 2.2 · Append within a fixed buffer — coding

Write `bool append_title(char *dst, size_t capacity, const char *suffix)`. `dst` points to `capacity` writable bytes, and `suffix` is a valid C string stored separately. Append the suffix with its terminator only if `dst` already has a terminator within capacity and the result fits. Leave `dst` unchanged on failure. Try appending ` FM` to `Tide` in buffers of 7 and 8 bytes.

### B06 · 2.2–2.3 · Locate a substring and a prefix

For `char text[] = "  ## drum groove";`, give the count from `strspn(text, " #")`, the offset from `text` of `strchr(text, '#')`, and the offset of `strstr(text, "groove")`. If a search fails, what should the caller check before subtracting pointers?

### B07 · 2.3 · Trace a mutable token buffer

Tokenize `char fields[] = "north::east:south";` with successive calls to `strtok` using `":"` as delimiters. Give the tokens in order. Can you later print `fields` as one C string to recover the original text? Explain where the returned token pointers refer.

### B08 · 2.4 · Report songs at a stride — coding

`struct Song` has a `char title[32]` containing a valid C string. Implement `void print_stride(const struct Song *songs, size_t count, size_t start, size_t step, FILE *out)`. Print one title per line at zero-based indices `start`, `start + step`, and so on. With `step == 0`, produce no output. Avoid index wraparound. Which indices print for `count=9`, `start=1`, `step=3`?

### B09 · 2.4 · Diagnose an incremental build

`playlist.c` and `filter.c` both include `songs.h`. Each `.o` rule lists only its `.c` file, and the executable depends on both object files. Explain what happens when you change only `songs.h`. Write the dependency line that repairs the issue using GNU Make’s standard implicit C rules.

### B10 · 2.5 · Pop from a heap-backed stack — coding

`struct Stack` has `int *items` and `size_t count`. Write `bool pop(struct Stack *stack, int *out)`. Index zero is the bottom. Preserve the output if empty, and keep the backing allocation for later pushes. Give the output and count for two pops from `[7, 9]`, followed by one extra pop.

### B11 · 3.1 · Read a shop label with spaces — coding

Implement `bool read_item(std::istream& in, int& id, std::string& label)` for records `12 Lantern oil` on their own lines. Read exactly one line, require an integer followed by whitespace and a nonempty label, and preserve the label’s internal spaces. Leading whitespace and spaces between the integer and label may be skipped. Leave both outputs unchanged on failure. What should happen for `12x Lantern oil` and for the line `12`?

### B12 · 3.2 · Fix an override in a shop class

`Item` has `virtual int price() const = 0;`. A derived `Ration` declares `int price() override { return 4; }`. Explain the compiler diagnostic and give the corrected signature. If a `std::unique_ptr<Item>` owns a `Ration`, what should the base destructor look like?

### B13 · 3.4 · Trace BFS in a small grid

Use neighbor order up, down, left, right. `#` is blocked. From `S`, list distances to all reachable cells and one shortest path to `G`. Mark each cell at enqueue time.

```text
S . #
. . G
```

### B14 · 4.1–4.2 · Report string information — coding

Write a Scheme `string-info` function that returns `(length first-character)` as a two-element list. Use `#f` for the first character of an empty string. Give results for `"drum"` and `""`. Guard the character lookup.

### B15 · 5.0 · Make a relation and follow backtracking — coding

Given `parent(lee, ari).`, `parent(ari, noa).`, `parent(lee, beau).`, and `parent(beau, sam).` in that order, write `grandparent(G, C)`. Give the answers to `grandparent(lee, Child)` and `grandparent(Who, sam)`.

## Intermediate

### I01 · 1.0 · Build a C program from a stream — coding

`count.c` is a local C program that reads stdin and prints one count. Write Bash commands that pipe its source to GCC to build `./count`, then run the executable with `sample.txt` connected to stdin only if compilation succeeded. Route runtime output to `actual.txt` and diagnostics to `runtime.err`. Explain why GCC needs an explicit language for source input named `-`.

### I02 · 2.1 · Implement a checked add/subtract CLI — coding

Write `calc add LEFT RIGHT` and `calc sub LEFT RIGHT` in C. Operands are signed base-10 integers accepted by `strtol`, with no trailing characters, and must be in `[-1000, 1000]`. Print one integer with LF and exit 0 on success. Use stderr message `invalid command` and exit 2 for any invalid invocation. Demonstrate `calc sub -4 3`, `calc add 2x 3`, and a huge input operand.

### I03 · 2.2 · Keep transformation state across `fgets` chunks — coding

Implement `bool alternate_file(FILE *in, FILE *out)` for ASCII text without embedded NUL. Alternate uppercase and lowercase **letters**, starting with uppercase on each physical line. Copy other characters unchanged and give them no place in the alternation. Use `fgets` with a five-byte array, so long lines span chunks. Preserve a final newline only when one was present. Give the result for `abcde-xy\nxyz`.

### I04 · 2.3 · Count non-overlapping substring hits — coding

Write `size_t occurrences(const char *text, const char *needle)` using pointer progression and `strstr`. Return zero for an empty needle, and count matches without overlap. Show how the search progresses through `"banana banana"` with `"ana"`.

### I05 · 2.3 · Translate a word using pointer slices — coding

Write `bool pig_word(const char *word, char *out, size_t capacity)` for a single lowercase ASCII word. If it starts with a vowel from `aeiou`, append `way`. Otherwise move all leading consonants after the first vowel and append `ay`. A word with no vowel gets `ay` in place. Reject empty input and insufficient destination capacity. Input and output never overlap. Test `apple`, `plant`, and `rhythm`.

### I06 · 2.4 · Convert a line into a song record — coding

Implement `bool parse_song(const char *line, struct Song *out)` for `title|genre`. Use this type, with exact genre spellings `jazz` and `rock`. Reject empty titles, extra separators, unknown genres, and titles that cannot fit. Do not modify the source. Assume the caller removed any trailing line delimiter and supplies no LF or CR.

```c
enum Genre { JAZZ, ROCK };
struct Song { char title[32]; enum Genre genre; };
```

### I07 · 2.5 · Grow an array of owned titles — coding

`struct Titles` has `char **items`, `size_t length`, and `size_t capacity`, with `length <= capacity`. Write `bool push_title(struct Titles *list, const char *title)` using `strdup` and `realloc`. Start with capacity two, grow geometrically, guard size arithmetic, and leave the list unchanged if an allocation fails. Explain what later cleanup frees.

### I08 · 2.5 · Filter before paginating — coding

Implement `size_t jazz_page(const struct Song *songs, size_t count, size_t page, size_t page_size, size_t *indices)`, using I06’s type. Pages are zero-based. Write the selected songs’ original indices to a caller buffer of `page_size` entries. Return zero for zero size or an overflowing offset. For genres `[rock,jazz,rock,jazz,jazz,rock]`, give the indices on pages 0, 1, and 2 for size two.

### I09 · 2.6–2.7 · Insert in a singly linked song list — coding

`struct Node` contains a `struct Song song` by value and `struct Node *next`. Implement `bool insert_song(struct Node **head, size_t index, struct Song song)`. A zero-based index equal to list length appends. An index greater than length or an allocation failure leaves the list unchanged. Use a pointer to the link you will update. Explain where the O(n) work occurs.

### I10 · 3.2 · Purchase an item without partially updating state — coding

The shop supplies `struct Item { std::string name; int price; int stock; };`. Implement `bool buy(Item& item, int& credits, std::vector<std::string>& inventory)`. Reject nonpositive prices, no stock, and insufficient credits. Add the name, charge the price, then decrement stock. Show the states after two attempts for item `Torch` at price 4, stock 1, credits 6, empty inventory. Explain the update order if appending the name throws.

### I11 · 3.3 · Aggregate stock from pairs — coding

Given `std::vector<std::pair<std::string, unsigned>>` of `(name, quantity)` updates, write a function returning a `std::map<std::string, unsigned>` of total quantities. Assume totals fit. For `[(torch,2),(rope,1),(torch,3)]`, give the iteration order of results and show how to read an absent item’s count without inserting it.

### I12 · 3.4 · Trace heap insertion and deletion

In an array-backed min-heap, insert `9, 4, 7, 1, 6` in that order. Show the backing array after each insertion and after one `pop_min`. Identify the compared children during the downward repair.

### I13 · 4.2 · Calculate a party’s scores with `map` — coding

A row is `(name power guard)`. Write a Scheme `party-scores` function that takes rows and returns `(name score)` pairs in input order with `score = max(0, 2 × power − guard)`. Use `map` and a procedure argument. Evaluate the function for `'((ember 4 3) (moss 1 4))`.

### I14 · 4.2 · Validate and recurse on a factorial input — coding

Write a Scheme function `checked-factorial` for an exact, nonnegative integer. Return `#f` for all other inputs. Use an accumulator and a tail call. Trace accumulator values at `4` and explain the result for `0`, `-1`, and `3.0`.

### I15 · 5.0 · Collect descendant names — coding

Using B15’s facts, define `descendant(Child, Ancestor)` using direct and recursive clauses. Then write a `findall/3` query for Lee’s descendants. List them in search order with the direct clause first. Explain why this query terminates for the supplied facts.

## Advanced

### A01 · 1.0 and 2.1 · Write a regression harness — coding

Test I02’s `./calc` from Bash. Check exact stdout, exact stderr, and exit status for a successful subtraction, an unknown operation, a missing operand, and an out-of-range operand. Continue through all four checks and return a nonzero suite status if any check fails. Keep temporary output isolated.

### A02 · 2.2 · Recover after a line exceeds a fixed buffer — coding

Implement `enum ReadResult next_title(FILE *in, char *out, size_t capacity)` for text without NUL and `capacity >= 1`. Return `TITLE_OK`, `TITLE_TOO_LONG`, `TITLE_END`, or `TITLE_ERROR`. Strip LF. A line of exactly `capacity - 1` data bytes fits, even if it has no final LF. On an oversized line consume the rest through LF or EOF so the next call begins on the next record. Keep the output terminated. Show the return sequence for `abcdef\nxy\n` with capacity four.

### A03 · 2.5 MUD project · Load and validate a room graph — coding

Use `struct Room { int id; char *name; int north; };` and `struct World { struct Room *rooms; size_t length; size_t capacity; };`. Implement `load_world(FILE *in, struct World *out)` and its graph validation. A valid room has a unique nonnegative ID and a north exit of `-1` or an existing room ID. Exits can point forward in the input. Given `parse_room(char *line, struct Room *view)` returning a borrowed name from a NUL-free line and accepting optional final LF, `world_push_copy(world, view)` that owns its own copy on success, and `free_world(world)`, read with `getline`. Replace an initialized `out` only on success. Empty input makes an empty world. Preserve `out` on malformed input, missing links, duplicate IDs, and input or allocation failure.

### A04 · 2.5 MUD project · Move an item between inventories — coding

`struct Bag { int *ids; size_t length; size_t capacity; };` contains unique item IDs. Implement `bool move_item(struct Bag *source, struct Bag *destination, int id)` for two distinct bags with separate backing arrays. Preserve source order. Reject a missing item, a full destination, or an ID already present in the destination. On failure neither bag’s logical contents change. Demonstrate taking `2` from `[1,2,3]` into `[5]` with two destination slots available, then a second attempt to take `2`.

### A05 · 2.6 · Return an owned array through a triple pointer — coding

Implement `bool clone_names(const char *const *source, size_t n, char ***out, size_t *written)`. The caller starts with `*out == NULL` and `*written == 0`. Each source name is a valid C string. Allocate an array and independently duplicate all strings. On failure release partial allocations and leave outputs as supplied. Empty input succeeds with empty outputs. Explain why the output type is `char ***`.

### A06 · 2.7 · Delete matching songs through the head link — coding

Using I09’s node type, implement `size_t remove_genre(struct Node **head, enum Genre genre)`. Free the removed nodes, keep surviving records in order, and update the caller’s head. Cover adjacent removals, head and tail removal, and an empty list in one traversal. Give the result for removing jazz from `[jazz,jazz,rock,jazz]`.

### A07 · 2.4 · Build two variants from one set of sources — coding

`songs.c` and `filter.c` both include `songs.h`. `DETAILS` enables extra output through `#ifdef`. Write a GNU Makefile for `songs` and `songs-debug`, building both by default. Compile normal objects with optimization and debug objects with `-g -O0 -DDETAILS`. Use distinct object filenames and make both variants depend correctly on `songs.h`. Explain what rebuilds after a header edit and why a shared object filename would be unreliable.

### A08 · 3.2–3.3 · Use polymorphism in a training simulator — coding

Write a C++ `Unit` base with nonnegative energy, a pure virtual `guard() const`, and a `hit(int power)` member that subtracts `max(0, power - guard())`, clamped at zero remaining energy. Assume energy and power are nonnegative `int` values. Create `Scout` with guard 1 and `Shield` with guard 4, both starting at energy 10. Store them in `std::vector<std::unique_ptr<Unit>>`, hit both with power 6 twice, and report energies after each round. Explain where virtual dispatch occurs and who releases the objects.

### A09 · 3.1 and 3.3 · Convert JSON into typed shop items — coding

Assume `nlohmann::json` is available. Given an already parsed JSON value, write `std::optional<std::vector<ShopItem>> import_shop(const nlohmann::json& root)` for `struct ShopItem { std::string name; int price; };`. Accept an array of objects with a nonempty string `name` and an integer `price` in `[1, 10000]`. Extra fields are allowed. Validate before narrowing to `int`, reject floating-point values such as `2.0`, and return `std::nullopt` on any invalid row. Show results for `[{"name":"torch","price":4}]`, `[]`, and a valid first row followed by `{"name":"rope","price":2.0}`.

### A10 · 3.4 · Reconstruct a grid BFS path — coding

Implement a C++ function returning the shortest path as a sequence of coordinates from `start` to `goal`, including both. `#` blocks a cell. Assume a nonempty rectangular grid with dimensions fitting in `int`, and valid open endpoints. Explore up, down, left, right in that order. Return an empty vector if unreachable. Show the result from `S` to `G` in `{"S..", ".#.", "..G"}` and explain why first discovery fixes a shortest parent.

### A11 · 3.4 · Implement an array min-heap — coding

Write a C++ class with `void push(int value)` and `std::optional<int> pop_min()` using `std::vector<int>` and explicit sift operations. Skip library heap algorithms. Return `std::nullopt` when empty. Explain child selection and give the outputs when you insert `5, 2, 2, 8` and pop until empty.

### A12 · 4.2 · Parameterize a damage calculator — coding

Write Scheme `total-score` that takes a scoring procedure and a list of `(power armor)` rows. Use `map` to apply the procedure to each pair and a tail-recursive accumulator to sum results. Pass procedures for two scoring rules, `max(0, 2 × power − armor)` and `max(0, power + 2 − armor)`. Give both totals for `'((5 2) (2 4) (3 0))`.

### A13 · 4.2 · Compose a string mangler — coding

Write `mangle` in Scheme for ASCII strings. Remove hyphens, replace digits with `#`, and uppercase letters. Preserve other characters and their order. Use `string->list`, a higher-order list pass, and `list->string`. Show the intermediate character lists for `"r-2d-2"`.

### A14 · 5.0 · Enumerate simple paths in a graph with a cycle — coding

Create directed edges `hall → lab`, `hall → store`, `lab → exit`, `store → exit`, `exit → hall` in that order. Write `path(Start, Goal, Nodes)` for ground endpoints. It must enumerate all simple paths and terminate on the cycle. Give solutions for `path(hall, exit, P)` in search order and explain how to deduplicate reachable destinations.

### A15 · 5.0 coloring project · Solve a constraint graph — coding

Assign `red`, `green`, or `blue` to `Hall`, `Lab`, `Store`, and `Annex`. Hall is red. Hall, Lab, and Store form a triangle of pairwise inequalities. Annex initially differs only from Lab. Write a Prolog predicate, give all solutions, then add inequalities between Annex and both Hall and Store. Explain the effect of those extra constraints.

## Worked answers

### Beginner answers

#### B01

```bash
grep -E '^FAIL[|]' tests.txt | cut -d '|' -f 2 > failed.txt
```

The anchor requires the status to begin the row. `[|]` matches a literal delimiter in an extended regex. The contents are `empty file` and `room 7`, each on its own line with a final LF. The `XFAIL` record stays out.

#### B02

| Input | Output | Status |
|---:|---|---:|
| `-1` | `invalid` | 2 |
| `0` | `low` | 0 |
| `39` | `low` | 0 |
| `40` | `ready` | 0 |
| `100` | `ready` | 0 |
| `101` | `invalid` | 2 |

The pairs `-1`/`0`, `39`/`40`, and `100`/`101` exercise each decision boundary. A test set with values far from the cutoffs could miss a `<` versus `<=` error.

#### B03

The next `getchar()` returns `\n` because the integer conversion consumes `23` and leaves the delimiter. Call the helper immediately after `scanf`, in place of that standalone `getchar()`.

```c
int discard_line(FILE *in)
{
    int ch;
    do {
        ch = fgetc(in);
    } while (ch != '\n' && ch != EOF);
    return ch;
}
```

With this input the helper consumes LF and the next read returns `B`. Check `scanf`’s conversion count before using `count`. Store the read result in `int` so `EOF` remains distinguishable from byte values.

#### B04

```c
bool uppercase_stream(FILE *in, FILE *out)
{
    int ch;
    while ((ch = fgetc(in)) != EOF) {
        if (fputc(toupper(ch), out) == EOF) {
            return false;
        }
    }
    return !ferror(in);
}
```

`fgetc` supplies a byte as an `unsigned char` converted to `int`, which is a valid `toupper` input after the EOF check. The output is `DRUM 2!\n`. The caller should also check its final `fflush` or `fclose` when buffered output must be written successfully.

#### B05

```c
bool append_title(char *dst, size_t capacity, const char *suffix)
{
    char *end = memchr(dst, '\0', capacity);
    if (end == NULL) {
        return false;
    }
    size_t used = (size_t)(end - dst);
    size_t added = strlen(suffix);
    if (added >= capacity - used) {
        return false;
    }
    memcpy(end, suffix, added + 1);
    return true;
}
```

`Tide FM` occupies seven data bytes. Capacity 7 fails because the terminator would need the eighth byte. Capacity 8 succeeds. Both checks happen before the copy.

#### B06

`strspn` returns `5`, covering the leading spaces and hash markers. `strchr` points to offset `2`. `strstr` points to offset `10`. Check that the pointer returned by a search is non-null before subtracting `text` from it. Both operands in the successful subtraction refer to the same array.

#### B07

The tokens are `north`, `east`, and `south`. They point into `fields` itself. `strtok` modifies that buffer, placing terminators where it ends tokens, and skips delimiter runs. Printing `fields` as one string now prints `north`. Make a copy first when you need the original text.

#### B08

```c
void print_stride(const struct Song *songs, size_t count, size_t start,
                  size_t step, FILE *out)
{
    if (step == 0) {
        return;
    }
    for (size_t i = start; i < count; i += step) {
        fprintf(out, "%s\n", songs[i].title);
        if (step >= count - i) {
            break;
        }
    }
}
```

It prints indices `1`, `4`, and `7`. Testing the remaining distance before addition prevents wraparound. If `start >= count`, the loop emits nothing.

#### B09

A header-only edit leaves both objects stale in the original build because Make lacks the dependency. Add `playlist.o filter.o: songs.h`. Each object still compiles from its corresponding source via the implicit rule. The executable relinks after the objects update.

#### B10

```c
bool pop(struct Stack *stack, int *out)
{
    if (stack->count == 0) {
        return false;
    }
    --stack->count;
    *out = stack->items[stack->count];
    return true;
}
```

The first pop gives 9 and count 1. The second gives 7 and count 0. The third returns false and leaves the output at 7. The array can still hold later pushes.

#### B11

```cpp
bool read_item(std::istream& in, int& id, std::string& label)
{
    std::string line;
    if (!std::getline(in, line)) {
        return false;
    }
    std::istringstream row(line);
    int parsed_id;
    if (!(row >> parsed_id)) {
        return false;
    }
    int separator = row.peek();
    if (separator == std::char_traits<char>::eof() ||
        !std::isspace(static_cast<unsigned char>(separator))) {
        return false;
    }
    std::string parsed_label;
    if (!std::getline(row >> std::ws, parsed_label) || parsed_label.empty()) {
        return false;
    }
    label = std::move(parsed_label);
    id = parsed_id;
    return true;
}
```

Use `<cctype>`, `<istream>`, `<sstream>`, `<string>`, and `<utility>`. The delimiter check rejects `12x Lantern oil` because `x` immediately follows the integer. `12` has no label. `12 Lantern oil` sets ID to 12 and preserves the internal space. The `std::ws` call operates on the one-line stream, so it cannot consume a subsequent record.

#### B12

The derived signature is `int price() const override { return 4; }`. The trailing `const` is part of the virtual function signature. The original declaration therefore fails the `override` check. Use `virtual ~Item() = default;` for destruction through the base pointer.

#### B13

```text
0 1 #
1 2 3
```

A shortest path is `(0,0) → (1,0) → (1,1) → (1,2)`. From the start, down is enqueued before right. The cell below the start first discovers `(1,1)`, so its parent stays `(1,0)`.

#### B14

```scheme
(define (string-info s)
  (list (string-length s)
        (if (zero? (string-length s)) #f (string-ref s 0))))
```

The results are `(4 #\d)` and `(0 #f)`. The `if` only evaluates `string-ref` for a nonempty string.

#### B15

```prolog
grandparent(G, C) :- parent(G, P), parent(P, C).
```

For `grandparent(lee, Child)`, search first binds the intermediate parent to `ari` and returns `Child = noa`. Backtracking through the first goal finds `beau` and returns `Child = sam`. For `grandparent(Who, sam)`, the sole answer is `Who = lee`.

### Intermediate answers

#### I01

```bash
set -o pipefail
cat count.c | gcc -std=c17 -Wall -Wextra -x c - -o count &&
    ./count < sample.txt > actual.txt 2> runtime.err
```

The `-` tells GCC to read from stdin. `-x c` supplies the source language because the input name has no `.c` extension. `pipefail` propagates a failure in either stage of the build pipeline. The executable runs only when that pipeline succeeds. The runtime redirections apply to `./count`. [GCC options](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html)

#### I02

```c
#include <errno.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static bool operand(const char *text, int *out)
{
    char *end;
    errno = 0;
    long value = strtol(text, &end, 10);
    if (end == text || *end != '\0' || errno == ERANGE ||
        value < -1000 || value > 1000) {
        return false;
    }
    *out = (int)value;
    return true;
}

int main(int argc, char **argv)
{
    int left, right;
    if (argc != 4 ||
        (strcmp(argv[1], "add") != 0 && strcmp(argv[1], "sub") != 0) ||
        !operand(argv[2], &left) || !operand(argv[3], &right)) {
        fputs("invalid command\n", stderr);
        return 2;
    }
    int result = strcmp(argv[1], "add") == 0 ? left + right : left - right;
    printf("%d\n", result);
    return 0;
}
```

`calc sub -4 3` prints `-7` and succeeds. `calc add 2x 3` and a huge operand both produce `invalid command` on stderr with status 2. The range check protects integer conversion and bounds the largest absolute result at 2,000.

#### I03

```c
bool alternate_file(FILE *in, FILE *out)
{
    char chunk[5];
    bool uppercase = true;
    while (fgets(chunk, sizeof chunk, in) != NULL) {
        for (char *p = chunk; *p != '\0'; ++p) {
            unsigned char ch = (unsigned char)*p;
            if (ch == '\n') {
                uppercase = true;
            } else if ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z')) {
                ch = (unsigned char)(uppercase ? toupper(ch) : tolower(ch));
                uppercase = !uppercase;
            }
            if (fputc(ch, out) == EOF) {
                return false;
            }
        }
    }
    return !ferror(in);
}
```

The flag is outside the `fgets` loop, so it survives a chunk boundary. LF resets it for the next physical line. The output is `AbCdE-xY\nXyZ`, with no final LF. The caller handles the final output flush or close.

#### I04

```c
size_t occurrences(const char *text, const char *needle)
{
    size_t width = strlen(needle);
    if (width == 0) {
        return 0;
    }
    size_t count = 0;
    const char *current = text;
    const char *match;
    while ((match = strstr(current, needle)) != NULL) {
        ++count;
        current = match + width;
    }
    return count;
}
```

The first match starts at offset 1 and advances the search to offset 4. The next match starts at offset 8 and advances it to offset 11. The result is `2`. Advancing by the full width skips matches that share bytes with a previous hit.

#### I05

```c
bool pig_word(const char *word, char *out, size_t capacity)
{
    size_t length = strlen(word);
    if (length == 0 || capacity <= length) {
        return false;
    }
    size_t rotation = strcspn(word, "aeiou");
    const char *ending = rotation == 0 ? "way" : "ay";
    size_t extra = strlen(ending);
    if (extra >= capacity - length) {
        return false;
    }
    if (rotation == length) {
        rotation = 0;
    }
    memcpy(out, word + rotation, length - rotation);
    memcpy(out + length - rotation, word, rotation);
    memcpy(out + length, ending, extra + 1);
    return true;
}
```

The results are `appleway`, `antplay`, and `rhythmay`. The first slice starts at the first vowel when there is one. The second restores the skipped prefix. The final copy puts in the ending and its terminator. The capacity checks precede any writes.

#### I06

```c
bool parse_song(const char *line, struct Song *out)
{
    const char *separator = strchr(line, '|');
    if (separator == NULL || separator == line) {
        return false;
    }
    size_t length = (size_t)(separator - line);
    if (length >= sizeof out->title) {
        return false;
    }
    enum Genre genre;
    if (strcmp(separator + 1, "jazz") == 0) {
        genre = JAZZ;
    } else if (strcmp(separator + 1, "rock") == 0) {
        genre = ROCK;
    } else {
        return false;
    }
    memcpy(out->title, line, length);
    out->title[length] = '\0';
    out->genre = genre;
    return true;
}
```

`Low Tide|jazz` produces the title `Low Tide` and genre `JAZZ`. `|rock`, `Low Tide|pop`, and `Low Tide|jazz|live` fail. Comparing the complete suffix to the two allowed names also catches extra separators. A title length of 31 fits with a terminator at index 31.

#### I07

```c
bool push_title(struct Titles *list, const char *title)
{
    char *copy = strdup(title);
    if (copy == NULL) {
        return false;
    }
    if (list->length == list->capacity) {
        size_t maximum = SIZE_MAX / sizeof *list->items;
        size_t next = 2;
        if (list->capacity != 0) {
            next = list->capacity > maximum / 2 ? maximum : list->capacity * 2;
        }
        if (next <= list->capacity || next > maximum) {
            free(copy);
            return false;
        }
        char **grown = realloc(list->items, next * sizeof *list->items);
        if (grown == NULL) {
            free(copy);
            return false;
        }
        list->items = grown;
        list->capacity = next;
    }
    list->items[list->length++] = copy;
    return true;
}
```

Allocating the copy first leaves the list exactly as it was if `strdup` fails. Using a temporary for `realloc` preserves the old array on failure. Free each of the `length` owned strings during cleanup, then free `items`. A successful growth changes which addresses are valid for array slots. The separately allocated strings stay live.

#### I08

```c
size_t jazz_page(const struct Song *songs, size_t count, size_t page,
                 size_t page_size, size_t *indices)
{
    if (page_size == 0 || page > SIZE_MAX / page_size) {
        return 0;
    }
    size_t skip = page * page_size;
    size_t used = 0;
    for (size_t i = 0; i < count && used < page_size; ++i) {
        if (songs[i].genre == JAZZ) {
            if (skip > 0) {
                --skip;
            } else {
                indices[used++] = i;
            }
        }
    }
    return used;
}
```

The pages contain `[1, 3]`, `[4]`, and `[]`. Rock tracks neither advance the filtered offset nor enter the output.

#### I09

```c
bool insert_song(struct Node **head, size_t index, struct Song song)
{
    struct Node **link = head;
    while (index > 0 && *link != NULL) {
        link = &(*link)->next;
        --index;
    }
    if (index != 0) {
        return false;
    }
    struct Node *node = malloc(sizeof *node);
    if (node == NULL) {
        return false;
    }
    *node = (struct Node){song, *link};
    *link = node;
    return true;
}
```

`link` starts at the caller’s head pointer. Walking it locates the specific link in O(n) worst-case time. Replacing that link takes O(1). At the end, `*link` is null, so the same two assignments append. The array member inside the song struct is copied along with the rest of the struct.

#### I10

```cpp
bool buy(Item& item, int& credits, std::vector<std::string>& inventory)
{
    if (item.price <= 0 || item.stock <= 0 || credits < item.price) {
        return false;
    }
    inventory.push_back(item.name);
    credits -= item.price;
    --item.stock;
    return true;
}
```

The first attempt leaves credits at 2, stock at 0, and inventory containing `Torch`. The second returns false and leaves those values intact. Appending is the potentially throwing operation. Performing it first keeps credits and stock intact if adding a string to the vector fails. The later integer updates are safe after validation.

#### I11

```cpp
std::map<std::string, unsigned> stock_totals(
    const std::vector<std::pair<std::string, unsigned>>& updates)
{
    std::map<std::string, unsigned> totals;
    for (const auto& [name, quantity] : updates) {
        totals[name] += quantity;
    }
    return totals;
}
```

`operator[]` creates a zero total for a new key. The iteration order is `(rope,1)`, then `(torch,5)`. For a query, use `auto found = totals.find(name);` and treat `found == totals.end()` as count zero. An ordinary query then leaves the map unchanged.

#### I12

The insertion states are `[9]`, `[4,9]`, `[4,9,7]`, `[1,4,7,9]`, and `[1,4,7,9,6]`. Removing `1` moves `6` to the root and leaves `[6,4,7,9]` to repair. Compare children `4` and `7`, and swap with `4`. At the new index, `6` is already at most its sole child `9`. Final heap is `[4,6,7,9]`.

#### I13

```scheme
(define (party-scores rows)
  (map (lambda (row)
         (let ((name (car row)) (power (cadr row)) (guard (caddr row)))
           (list name (max 0 (- (* 2 power) guard)))))
       rows))
```

The result is `((ember 5) (moss 0))`. The procedure given to `map` constructs one new pair per input row. `max` clamps Moss’s score from `-2` to zero.

#### I14

```scheme
(define (checked-factorial n)
  (if (and (integer? n) (exact? n) (>= n 0))
      (let loop ((remaining n) (accumulator 1))
        (if (zero? remaining)
            accumulator
            (loop (- remaining 1) (* remaining accumulator))))
      #f))
```

For `4`, the state pairs `(remaining, accumulator)` are `(4,1)`, `(3,4)`, `(2,12)`, `(1,24)`, `(0,24)`. Input `0` returns `1`. `-1` fails the nonnegative check and `3.0` fails the exactness check. In Scheme, `integer?` alone accepts an inexact value with an integer value.

#### I15

```prolog
descendant(Child, Ancestor) :- parent(Ancestor, Child).
descendant(Child, Ancestor) :-
    parent(Ancestor, Intermediate),
    descendant(Child, Intermediate).
```

`?- findall(C, descendant(C, lee), Descendants).` binds `Descendants = [ari, beau, noa, sam]`. The direct rule returns Ari and Beau before the recursive rule looks below each of them. Every recursive step moves down the finite, acyclic family tree in the supplied facts.

### Advanced answers

#### A01

```bash
#!/usr/bin/env bash
set -u
work=$(mktemp -d) || exit 1
trap 'rm -rf -- "$work"' EXIT
failures=0

check() {
    local name=$1 want_status=$2 want_out=$3 want_err=$4 actual_status=0
    shift 4
    ./calc "$@" > "$work/out" 2> "$work/err" || actual_status=$?
    if [[ "$actual_status" == "$want_status" ]] &&
        cmp -s "$work/out" <(printf '%s' "$want_out") &&
        cmp -s "$work/err" <(printf '%s' "$want_err"); then
        printf 'PASS %s\n' "$name"
    else
        printf 'FAIL %s (status %s, expected %s)\n' "$name" "$actual_status" "$want_status" >&2
        ((failures += 1))
    fi
}

check subtraction 0 $'-7\n' '' sub -4 3
check operation 2 '' $'invalid command\n' div 4 2
check missing 2 '' $'invalid command\n' sub 4
check range 2 '' $'invalid command\n' add 1001 2
exit "$((failures != 0))"
```

`cmp` checks raw bytes, including final newlines. The helper records a failed assertion without stopping the remaining cases. The final status is 1 if any case failed and 0 otherwise.

#### A02

```c
enum ReadResult { TITLE_OK, TITLE_TOO_LONG, TITLE_END, TITLE_ERROR };

enum ReadResult next_title(FILE *in, char *out, size_t capacity)
{
    size_t used = 0;
    bool too_long = false;
    int ch;
    while ((ch = fgetc(in)) != EOF && ch != '\n') {
        if (used < capacity - 1) {
            out[used++] = (char)ch;
        } else {
            too_long = true;
        }
    }
    out[used] = '\0';
    if (ch == EOF && ferror(in)) {
        return TITLE_ERROR;
    }
    if (ch == EOF && used == 0 && !too_long) {
        return TITLE_END;
    }
    return too_long ? TITLE_TOO_LONG : TITLE_OK;
}
```

With capacity four, the first call keeps `abc` in the output and returns `TITLE_TOO_LONG` after consuming the whole physical line. The second returns `TITLE_OK` with `xy`. The third returns `TITLE_END`. A line of exactly three bytes fits, and a blank line ends at LF so it returns `TITLE_OK` with the empty string.

#### A03

```c
static bool valid_rooms(const struct World *world)
{
    for (size_t i = 0; i < world->length; ++i) {
        const struct Room *room = &world->rooms[i];
        if (room->id < 0 || room->north < -1) {
            return false;
        }
        bool north_found = room->north == -1;
        for (size_t j = 0; j < world->length; ++j) {
            int candidate = world->rooms[j].id;
            if (i != j && candidate == room->id) {
                return false;
            }
            if (candidate == room->north) {
                north_found = true;
            }
        }
        if (!north_found) {
            return false;
        }
    }
    return true;
}

bool load_world(FILE *in, struct World *out)
{
    struct World pending = {0};
    char *line = NULL;
    size_t capacity = 0;
    ssize_t received;
    bool ok = true;

    while ((received = getline(&line, &capacity, in)) >= 0) {
        struct Room view;
        if (memchr(line, '\0', (size_t)received) != NULL ||
            !parse_room(line, &view) || !world_push_copy(&pending, view)) {
            ok = false;
            break;
        }
    }
    free(line);
    if (!ok || ferror(in) || !feof(in) || !valid_rooms(&pending)) {
        free_world(&pending);
        return false;
    }
    free_world(out);
    *out = pending;
    return true;
}
```

The temporary world owns each copied name before the next `getline`. Validate after reading all rooms, so an exit can lead to a room named later. For example, room `4` pointing north to `9` succeeds if a unique room `9` is later loaded. Removing `9` or adding a duplicate `4` makes the load fail and keeps the previous world. The pairwise validation uses O(n²) time. A set of room IDs could support faster validation.

#### A04

```c
bool move_item(struct Bag *source, struct Bag *destination, int id)
{
    if (destination->length == destination->capacity) {
        return false;
    }
    for (size_t i = 0; i < destination->length; ++i) {
        if (destination->ids[i] == id) {
            return false;
        }
    }
    size_t index = 0;
    while (index < source->length && source->ids[index] != id) {
        ++index;
    }
    if (index == source->length) {
        return false;
    }

    size_t remaining = source->length - index - 1;
    if (remaining > 0) {
        memmove(source->ids + index, source->ids + index + 1,
                remaining * sizeof *source->ids);
    }
    --source->length;
    destination->ids[destination->length++] = id;
    return true;
}
```

The first move produces `[1,3]` and `[5,2]`. The second returns false and leaves those contents unchanged. All rejection conditions are checked before changing either bag. Element ranges overlap during the shift, which calls for `memmove`.

#### A05

```c
bool clone_names(const char *const *source, size_t n, char ***out, size_t *written)
{
    if (n == 0) {
        return true;
    }
    if (n > SIZE_MAX / sizeof(char *)) {
        return false;
    }
    char **copy = malloc(n * sizeof *copy);
    if (copy == NULL) {
        return false;
    }
    for (size_t i = 0; i < n; ++i) {
        copy[i] = strdup(source[i]);
        if (copy[i] == NULL) {
            for (size_t j = 0; j < i; ++j) {
                free(copy[j]);
            }
            free(copy);
            return false;
        }
    }
    *out = copy;
    *written = n;
    return true;
}
```

The caller’s array variable has type `char **`, so its address has type `char ***`. Writing through `*out` updates that variable. If copying the third name fails, the first two copies and the array are released. On success the caller frees `*written` strings and then their array.

#### A06

```c
size_t remove_genre(struct Node **head, enum Genre genre)
{
    size_t removed = 0;
    struct Node **link = head;
    while (*link != NULL) {
        struct Node *node = *link;
        if (node->song.genre == genre) {
            *link = node->next;
            free(node);
            ++removed;
        } else {
            link = &node->next;
        }
    }
    return removed;
}
```

Removing jazz returns 3 and leaves `[rock]`. After removing a node, keep the same link so the next iteration checks the replacement and catches consecutive matches. When keeping a node, advance to its `next` field. The `Song` is embedded in the node, so each removal needs one `free`. Time is O(n) and auxiliary space is O(1).

#### A07

```makefile
CC = cc
CFLAGS = -std=c17 -Wall -Wextra -Wpedantic

.PHONY: all
all: songs songs-debug

songs: songs.o filter.o
	$(CC) $(LDFLAGS) -o $@ $^ $(LDLIBS)

songs-debug: songs.debug.o filter.debug.o
	$(CC) $(LDFLAGS) -o $@ $^ $(LDLIBS)

%.o: %.c songs.h
	$(CC) $(CPPFLAGS) $(CFLAGS) -O2 -c $< -o $@

%.debug.o: %.c songs.h
	$(CC) $(CPPFLAGS) $(CFLAGS) -g -O0 -DDETAILS -c $< -o $@
```

Use a tab for each recipe. A header edit rebuilds the two normal and two debug objects when both variants are requested, then links both executables. With a single shared filename for each object, Make may reuse one variant’s build because both variants would have the same object timestamps. Separate targets represent the two recipes correctly.

#### A08

```cpp
#include <algorithm>
#include <iostream>
#include <memory>
#include <vector>

class Unit {
    int energy_;

public:
    explicit Unit(int energy) : energy_(energy) {}
    virtual ~Unit() = default;
    virtual int guard() const = 0;
    int energy() const { return energy_; }

    void hit(int power)
    {
        int damage = std::max(0, power - guard());
        energy_ = std::max(0, energy_ - damage);
    }
};

struct Scout : Unit {
    using Unit::Unit;
    int guard() const override { return 1; }
};

struct Shield : Unit {
    using Unit::Unit;
    int guard() const override { return 4; }
};

int main()
{
    std::vector<std::unique_ptr<Unit>> team;
    team.push_back(std::make_unique<Scout>(10));
    team.push_back(std::make_unique<Shield>(10));
    for (int round = 0; round < 2; ++round) {
        for (const auto& unit : team) {
            unit->hit(6);
        }
        std::cout << team[0]->energy() << ' ' << team[1]->energy() << '\n';
    }
}
```

The rounds print `5 8` and `0 6`. `hit` calls the derived `guard()` through the virtual interface. The vector’s owners release the objects on scope exit. The virtual destructor makes deletion through `Unit*` valid.

#### A09

```cpp
#include <nlohmann/json.hpp>
#include <optional>
#include <string>
#include <utility>
#include <vector>

struct ShopItem { std::string name; int price; };

std::optional<std::vector<ShopItem>> import_shop(const nlohmann::json& root)
{
    if (!root.is_array()) {
        return std::nullopt;
    }
    std::vector<ShopItem> items;
    items.reserve(root.size());
    for (const auto& row : root) {
        if (!row.is_object()) {
            return std::nullopt;
        }
        auto name = row.find("name");
        auto price = row.find("price");
        if (name == row.end() || !name->is_string() ||
            price == row.end() || !price->is_number_integer()) {
            return std::nullopt;
        }
        std::string label = name->get<std::string>();
        double amount = price->get<double>();
        if (label.empty() || amount < 1 || amount > 10000) {
            return std::nullopt;
        }
        items.push_back({std::move(label), static_cast<int>(amount)});
    }
    return items;
}
```

The integer predicate accepts JSON integers, including unsigned integers, and rejects `2.0`. Integer values in the allowed range are exact in `double`, and integers outside that range cannot round into it here. The first example returns one `ShopItem`, the second returns an engaged optional containing an empty vector, and the third returns `std::nullopt`. Any collected items belong to the local vector and are released on early return. [nlohmann/json integer type check](https://json.nlohmann.me/api/basic_json/is_number_integer/) · [Value conversion](https://json.nlohmann.me/api/basic_json/get/)

#### A10

```cpp
#include <algorithm>
#include <array>
#include <queue>
#include <string>
#include <vector>

struct Point { int row, col; };

bool operator==(Point a, Point b)
{
    return a.row == b.row && a.col == b.col;
}

std::vector<Point> shortest_grid_path(const std::vector<std::string>& grid,
                                      Point start, Point goal)
{
    const int height = static_cast<int>(grid.size());
    const int width = static_cast<int>(grid.front().size());
    const std::array<Point, 4> moves{{{-1, 0}, {1, 0}, {0, -1}, {0, 1}}};
    std::vector<std::vector<Point>> parent(height, std::vector<Point>(width, {-1, -1}));
    std::queue<Point> queue;
    parent[start.row][start.col] = start;
    queue.push(start);

    while (!queue.empty() && parent[goal.row][goal.col].row < 0) {
        Point current = queue.front();
        queue.pop();
        for (Point step : moves) {
            Point next{current.row + step.row, current.col + step.col};
            if (next.row >= 0 && next.row < height && next.col >= 0 && next.col < width &&
                grid[next.row][next.col] != '#' && parent[next.row][next.col].row < 0) {
                parent[next.row][next.col] = current;
                queue.push(next);
            }
        }
    }
    if (parent[goal.row][goal.col].row < 0) {
        return {};
    }
    std::vector<Point> result;
    for (Point p = goal; !(p == start); p = parent[p.row][p.col]) {
        result.push_back(p);
    }
    result.push_back(start);
    std::reverse(result.begin(), result.end());
    return result;
}
```

The path is `(0,0) → (1,0) → (2,0) → (2,1) → (2,2)`. Every neighbor costs one step. The queue visits cells in nondecreasing distance, so the first parent gives a shortest path and the direction order resolves ties. Time and auxiliary space are O(height × width).

#### A11

```cpp
#include <cstddef>
#include <optional>
#include <utility>
#include <vector>

class MinHeap {
    std::vector<int> values;

public:
    void push(int value)
    {
        values.push_back(value);
        std::size_t child = values.size() - 1;
        while (child > 0) {
            std::size_t parent = (child - 1) / 2;
            if (values[parent] <= values[child]) {
                break;
            }
            std::swap(values[parent], values[child]);
            child = parent;
        }
    }

    std::optional<int> pop_min()
    {
        if (values.empty()) {
            return std::nullopt;
        }
        int result = values.front();
        values.front() = values.back();
        values.pop_back();
        std::size_t parent = 0;
        while (parent < values.size() / 2) {
            std::size_t child = 2 * parent + 1;
            if (child + 1 < values.size() && values[child + 1] < values[child]) {
                ++child;
            }
            if (values[parent] <= values[child]) {
                break;
            }
            std::swap(values[parent], values[child]);
            parent = child;
        }
        return result;
    }
};
```

The pop order is `2, 2, 5, 8`, then `std::nullopt`. Sifting down must compare the parent to the smaller child. Otherwise a swap could leave the other child below a parent larger than itself. Each sift uses O(log n) comparisons. Vector growth can also move the existing values during a push.

#### A12

```scheme
(define (total-score scoring rows)
  (let sum ((scores (map (lambda (row) (scoring (car row) (cadr row)))
                         rows))
            (accumulator 0))
    (if (null? scores)
        accumulator
        (sum (cdr scores) (+ accumulator (car scores))))))

(define rows '((5 2) (2 4) (3 0)))
(total-score (lambda (p a) (max 0 (- (* 2 p) a))) rows)
(total-score (lambda (p a) (max 0 (- (+ p 2) a))) rows)
```

The first scoring function produces `(8 0 6)` for a total of `14`. The second produces `(5 0 5)` for a total of `10`. The accumulated total is the only changing state of the sum pass, and its recursive call is in tail position.

#### A13

Use `char-upcase` and `char-numeric?` from the implementation’s character procedures, for example `(scheme char)` in R7RS.

```scheme
(define (keep predicate xs)
  (cond ((null? xs) '())
        ((predicate (car xs))
         (cons (car xs) (keep predicate (cdr xs))))
        (else (keep predicate (cdr xs)))))

(define (mangle s)
  (let ((kept (keep (lambda (ch) (not (char=? ch #\-)))
                    (string->list s))))
    (list->string
     (map (lambda (ch) (if (char-numeric? ch) #\# (char-upcase ch))) kept))))
```

`string->list` gives `(#\r #\- #\2 #\d #\- #\2)`. The filter gives `(#\r #\2 #\d #\2)`. Mapping gives `(#\R #\# #\D #\#)`, which converts to `"R#D#"`. [R7RS Scheme](https://standards.scheme.org/corrected-r7rs/r7rs.html)

#### A14

```prolog
edge(hall, lab).
edge(hall, store).
edge(lab, exit).
edge(store, exit).
edge(exit, hall).

path(Start, Goal, Nodes) :-
    walk(Start, Goal, [Start], Reverse),
    reverse(Reverse, Nodes).

walk(Goal, Goal, Visited, Visited).
walk(Current, Goal, Visited, Result) :-
    edge(Current, Next),
    \+ memberchk(Next, Visited),
    walk(Next, Goal, [Next|Visited], Result).
```

The answers are `[hall, lab, exit]` and `[hall, store, exit]`. The successor is bound before testing membership. Each branch adds a new vertex, so the finite graph bounds the recursion. The same relation can enumerate a variable destination. Use `setof(D, P^(path(hall, D, P), D \= hall), Destinations)` to discard the path variable, exclude the start, and deduplicate, yielding `[exit, lab, store]`. [SWI-Prolog `setof/3`](https://www.swi-prolog.org/pldoc/man?predicate=setof/3)

#### A15

```prolog
color(red).
color(green).
color(blue).

assignment(red, Lab, Store, Annex) :-
    color(Lab), dif(red, Lab),
    color(Store), dif(red, Store), dif(Lab, Store),
    color(Annex), dif(Lab, Annex).

assignment_with_extra(Hall, Lab, Store, Annex) :-
    assignment(Hall, Lab, Store, Annex),
    dif(Hall, Annex), dif(Store, Annex).
```

| Hall | Lab | Store | Annex |
|---|---|---|---|
| red | green | blue | red |
| red | green | blue | blue |
| red | blue | green | red |
| red | blue | green | green |

Hall, Lab, and Store already use all three colors. The extra constraints require Annex to differ from each of them, so `assignment_with_extra/4` has no solutions with this domain. [SWI-Prolog `dif/2`](https://www.swi-prolog.org/pldoc/man?predicate=dif/2)
