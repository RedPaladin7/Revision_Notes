# pwn.college Intro to Programming Languages

## Follow one input from the shell to memory

This guide assumes you can already write ordinary application code. It starts with what your code receives from Linux, where those bytes land, and what C needs to know before it can read, copy, or keep them.

We’ll build `events`, a small command-line program that reads lines such as `I:boot` and `W:retry`. `I` means information and `W` means warning. It will save the records, then print them after input ends. Saving them is what forces us to get pointers, ownership, and lifetime right. The sample input stays the same throughout.

Read sections 1–8 in order. Sections 9–10 cover the rest of the dojo using the same event data.

## 1. The shell starts a process and connects its input

Save this first version as `events.c`.

```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char **argv)
{
    if (argc != 2) {
        fputs("usage: events LABEL\n", stderr);
        return EXIT_FAILURE;
    }
    printf("label=%s\n", argv[1]);
    return EXIT_SUCCESS;
}
```

```bash
cc -std=c17 -Wall -Wextra -Wpedantic -g -O0 events.c -o events
printf 'I:boot\nW:retry\n' > sample.txt
./events 'morning run' < sample.txt > report.txt 2> errors.txt
cat report.txt
od -An -tx1 sample.txt
```

`report.txt` contains `label=morning run`. Bash interpreted the command and set up the streams before `main` began.

| Part of the command | What the process receives |
|---|---|
| `./events` | The executable path, relative to the shell’s current directory. Here `argv[0]` is `./events`. |
| `'morning run'` | One argument containing a space. The quotes are shell syntax. `argc` is `2`, `argv[1]` is the label, and `argv[2]` is a null pointer. |
| `< sample.txt` | File descriptor `0`, conventionally stdin, reads from the file. Your code can use C’s `stdin` stream. |
| `> report.txt` | File descriptor `1`, conventionally stdout, writes to the report. `printf` uses `stdout`. |
| `2> errors.txt` | File descriptor `2`, conventionally stderr, writes to a separate file. |

A **file descriptor** is a small integer in a process that refers to an open file, pipe, terminal, or similar resource. `FILE *stdin` is C’s buffered stream interface on top of the standard input descriptor. The first version leaves stdin unread. In section 3 we’ll ask the stream to deliver bytes to our program.

A pipe changes who supplies those bytes: `printf 'I:boot\nW:retry\n' | ./events 'morning run'` connects the left program’s stdout to our stdin. Your argument list stays the same. `MODE=debug ./events 'morning run'` supplies an environment entry, another separate input available through `getenv("MODE")`. To find a command that has no slash, Bash checks its own commands and functions and searches `PATH` for executables. `type -a events` shows how it resolves that name. `./events` gives the path directly.

Two details will save time when testing. `./events` alone prints usage on stderr and exits with a failure status, which you can inspect immediately with `printf '%s\n' "$?"`. And Bash applies redirections from left to right, so `> report.txt 2>&1` first opens the report as stdout and then makes stderr use the same destination. `grep -E '^W:' sample.txt` uses a regex to select warning lines before the C program enters the picture. [Bash reference](https://man7.org/linux/man-pages/man1/bash.1.html)

**Check yourself.** When this program runs with `'morning run' < sample.txt`, can `argv[1]` contain `I:boot`? The label comes from the command line. The record bytes are waiting on stdin.

## 2. A line becomes bytes at addresses

The `od` command displays all 15 bytes in the file in hexadecimal.

```text
49 3a 62 6f 6f 74 0a 57 3a 72 65 74 72 79 0a
```

`49` is the byte for `I`, `3a` is `:`, and `0a` is newline on Linux. For one concrete memory example, imagine that we’ve copied the first line into a C array as follows. `layout.c` is a separate, runnable experiment.

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char line[8] = "I:boot\n";
    const char *message = &line[2];

    printf("array=%zu string=%zu pointer=%zu\n",
           sizeof line, strlen(line), sizeof message);
    printf("message: %.*s\n", 4, message);
}
```

```bash
cc -std=c17 -Wall -Wextra -Wpedantic layout.c -o layout
./layout
```

Imagine `line[0]` starts at address `0x1000`. The real address in your process will differ, but the offsets stay the same.

| Index | Address in the example | Hex byte | Meaning |
|---|---|---|---|
| 0 | `0x1000` | `49` | `I` |
| 1 | `0x1001` | `3a` | `:` |
| 2 | `0x1002` | `62` | `b` |
| 3 | `0x1003` | `6f` | `o` |
| 4 | `0x1004` | `6f` | `o` |
| 5 | `0x1005` | `74` | `t` |
| 6 | `0x1006` | `0a` | newline |
| 7 | `0x1007` | `00` | terminating NUL |

Read `const char *message = &line[2]` as “take the address of byte 2 and store it in `message`.” `message` now contains `0x1002` in this example. The bytes `boot` still live inside `line`. `*message` reads the byte at that address, and `message[1]` means `*(message + 1)`, which reads the first `o`. An assignment like `const char *other = message` copies an address, so both pointers refer to the same bytes. This is **aliasing**. `const char *` tells the compiler to disallow writes through that pointer.

### Size, length, and capacity answer different questions

| Expression | Result | Why |
|---|---|---|
| `sizeof line` | `8` | The array object occupies eight bytes. |
| `strlen(line)` | `7` | A C string ends at the first zero byte. The newline counts toward length. |
| `strlen(message)` | `5` | Starting at `b`, the scanner sees `boot` plus a newline before the NUL. The example prints four bytes by giving `%s` a precision of four. |
| `sizeof message` | Typically `8` on x86-64 Linux | This measures the pointer object. The matching size is a coincidence. |

The disk file contained seven bytes for this first line. The array initializer supplied the eighth byte in memory. An input source can also contain a real zero byte in the middle, so bytes returned by an I/O API and bytes scanned by `strlen` can differ. `\0` is a zero byte, `\n` is newline, and `NULL` is a null pointer value. Their jobs differ.

Most expressions convert an array name to a pointer to its first element. For example, `parse(line)` passes an address. In a function parameter, `char line[8]` is adjusted to `char *line`. C supplies no automatic array length in this call, so code that reads a buffer should take a byte count or rely on a documented terminator. For a `char *`, `+ 1` advances one byte. For a `uint32_t *`, it advances one `uint32_t` element, four bytes on Linux. Pointers may move within their array or to its one-past position. For this eight-byte array, `line + 8` is a valid stopping position and `line[8]` is an invalid access.

**Check yourself.** What will `message[4]` read? Count from offset 2 plus four. It reads newline at index 6. The string `boot` is a four-byte slice of a bigger buffer. Once you can see that slice, we can build a parser that passes its address and its length around.

## 3. Read one line and understand what can move

A useful line reader must cope with a line longer than any fixed example array. Replace `events.c` with this intermediate version and compile it using the same command.

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>

int main(void)
{
    char *line = NULL;
    size_t capacity = 0;
    ssize_t received;

    while ((received = getline(&line, &capacity, stdin)) >= 0) {
        printf("received %zd bytes, capacity %zu\n", received, capacity);
    }

    int failed = ferror(stdin) || !feof(stdin);
    free(line);
    return failed ? EXIT_FAILURE : EXIT_SUCCESS;
}
```

Run `./events < sample.txt`. It reports seven bytes for the first line and eight for the second. The actual capacity is chosen by the library. It can be larger than either count.

Before the call, the local variable `line` contains a null pointer. Nothing has been allocated for it to point to. `getline` receives **the address of that local variable**, `&line`, with type `char **`. It can allocate a buffer and assign its address to our `line` through that parameter. `&capacity` similarly lets it update the local `capacity`. The same two variables are passed on the next call, so the library can reuse the allocation or grow it. After a successful call, its return value counts the input bytes, including newline when present. The library stores one extra NUL after those bytes.

C passes arguments by value. Passing `line` copies its pointer value and lets a function access the pointed-to bytes. Passing `&line` also gives the function access to the caller’s pointer variable, so it can replace the address stored there. The same pattern works for `Node **head` in a linked list when insertion can change the caller’s head pointer. Think through one `*` at a time. If `slot` has type `char **`, `*slot` is a `char *`, and `**slot` is a `char` provided both dereferences are valid. [Linux `getline(3)`](https://man7.org/linux/man-pages/man3/getline.3.html)

| Input API | What to track |
|---|---|
| `getline(&line, &capacity, stdin)` | The signed return count, the capacity, and the owned buffer you eventually `free`. |
| `fgets(buf, capacity, stdin)` | A bounded, NUL-terminated chunk on success. A long line may span several chunks. |
| `fread(buf, 1, capacity, stdin)` | A count of bytes because each requested item has size 1. Check end-of-file and errors after a short read if the distinction matters. |
| `read(0, buf, capacity)` | A low-level descriptor read. It can return fewer bytes than requested or `-1` for an error. With a positive request, `0` indicates EOF on an ordinary file or closed pipe. It appends no terminator. |

`ssize_t` is signed and can represent `-1`. `size_t` is unsigned and holds sizes. First check whether `received >= 0`, then convert it to `size_t`. Casting `-1` to `size_t` gives `SIZE_MAX`. Sending that value to a copy routine would describe a huge byte range. The same habit applies to formatted input. `getchar()` returns `int` to distinguish all byte values from `EOF`, and `scanf` reports how many conversions it performed. [Linux `read(2)`](https://man7.org/linux/man-pages/man2/read.2.html)

## 4. Parse the line as a view, then decide how long it should live

We have a buffer and a count. Before looking at `line[1]`, prove that the claimed format has room for a severity byte, a colon, and a nonempty message. Trim a final newline from **the count**. Then verify `I` or `W` and the colon. For this text format, reject an embedded NUL. The final program’s `parse_line` implements these steps.

For `I:boot\n`, `getline` returns 7. After trimming the newline from the count we have 6 bytes. The message starts at `line + 2` and is `6 - 2 = 4` bytes long. We can store those facts in an `EventView`. Its pointer borrows the line buffer.

```c
typedef enum { INFO, WARNING } Severity;

typedef struct {
    Severity severity;
    const char *message;
    size_t length;
} EventView;
```

A `struct` stores its members together. Here the pointer member stores the address of `b`. Assigning an `EventView` to a second variable copies its severity, pointer, and count. Both views still refer to the original bytes. `item.severity` reads a member of an object, and `ptr->severity` is shorthand for `(*ptr).severity` when you have its address.

Now ask what happens on the next input line. If `getline` reuses the buffer, `W:retry\n` overwrites `I:boot\n`. The first view’s pointer can still have the same address, but the four bytes now spell `retr`. If `getline` moves the buffer, the old address no longer refers to the current allocation, and the view is dangling. Either outcome breaks the requirement to print the original records at the end.

So the program copies each message into its own allocation before reading the next line. For `boot`, it requests five bytes, copies four with `memcpy`, and writes `\0` into the fifth. The stored record has its own pointer and keeps that allocation until cleanup. By constructing the terminator explicitly, the program can print the copy with `%s`. Its `length` field still records the four input bytes.

| Operation on our data | Appropriate contract |
|---|---|
| Find a zero byte inside the current input | `memchr(line, '\0', count)` searches only `count` bytes. |
| Copy the message view | `memcpy(copy, view.message, view.length)` copies the exact slice to a separate allocation. Use `memmove` when ranges overlap. |
| Compare two stored messages as text | `strcmp` scans their C strings. A zero result means equality. |
| Search within text | `strstr` returns a borrowed pointer into the source. It shares the source buffer’s lifetime. |
| Split into fields | This format checks the colon at index 1. `strtok` modifies the buffer, skips empty fields, and maintains iteration state. Those rules matter when empty fields have meaning. |

`strcpy` and `strcat` require a destination large enough for the final terminator. When using `snprintf`, check for a negative result first. A nonnegative result at least equal to capacity means it truncated the output. The general question to ask at these calls is “How does this function know where it may stop reading and writing?”

### Follow the lifetime of the bytes

| Example in `events` | Who controls its lifetime? |
|---|---|
| Local variable `line` | Automatic storage. The variable itself exists while its containing function is active. |
| Buffer that `line` points to | An allocation from `getline`. The buffer has its own lifetime, and the caller releases it with `free(line)`. |
| `EventView.message` | A borrow from the current input buffer. Consume it before the next read. |
| `Event.message` | An independently allocated copy. The event list’s cleanup frees it. |
| String literal `"warning"` | Static storage duration. It exists for the whole program run and should only be read. |

A normal local often lives on the stack, though the compiler can also keep it in registers or eliminate it. A `static` local keeps its value across calls while its name stays local. A pointer to a local array stops being usable after the array’s lifetime ends. A pointer to an allocated object remains valid as long as that allocation is live and the pointer stays within its bounds.

**Check yourself.** Could we print each view immediately and skip all message copies? Yes. Printing while the view is valid requires one reusable input buffer. Printing everything after EOF requires us to keep each record’s bytes alive.

## 5. Grow a list of records and keep track of who frees what

The event list has a pointer to a contiguous array, a count of populated slots, and a capacity. This is the memory model underneath a growable array such as `std::vector`. On the third append, the array needs more room.

| Moment | Count | Capacity | What exists |
|---|---:|---:|---|
| Before input | 0 | 0 | No event array |
| After `I:boot` | 1 | 2 | One populated record and one free slot |
| After `W:retry` | 2 | 2 | Two populated records |
| After a third record | 3 | 4 | The grown array has one free slot |

The allocator takes a byte count. Ask for `capacity * sizeof *items`, checking before multiplication that `capacity <= SIZE_MAX / sizeof *items`. An unsigned product can wrap to a small value. The allocation would then have fewer bytes than the element count implies. `malloc` returns uninitialized storage, so initialize the fields you plan to use. `calloc` takes an element count and an element size separately and sets the allocated bytes to zero. `realloc` is useful when growing an already populated array. [Linux allocation reference](https://man7.org/linux/man-pages/man3/malloc.3.html)

On growth, assign the result of `realloc` to a **temporary**. A failed positive-size request leaves the original allocation owned by the list. A successful request can move the array. Update the list to use the returned pointer and reacquire any addresses of individual slots. The separately allocated message buffers still exist. The array contains pointers to them, and growing the array preserves those pointer values. If an append fails, keep the count at the number of fully initialized records so the cleanup loop knows exactly what it owns.

The loop frees each owned message before freeing the event array. Freeing the array first would remove access to the saved message addresses. A leak leaves an allocation live after you’ve lost the means to release it. A dangling pointer refers to storage whose lifetime has ended. An out-of-bounds access crosses a specific object’s boundary, even when the process has permission to access the surrounding memory. Treat all three as bugs to prevent when designing the data structure.

A linked list would give each `Event` its own node with a next pointer. Inserting a node is a link update when you already know the insertion point. Finding that point by index is O(n). Our array provides O(1) indexing, and doubling its capacity gives amortized O(1) append. That makes it convenient for the dojo’s filtered-result pagination. For page size two, use an index range such as `[0, 2)` or `[2, 4)` intersected with the number of matching events. The “paging” in the dojo’s *Heaps and Paging* module refers to this grouping of displayed results. Linux virtual-memory pages come up in section 7.

## 6. Put it together and trace one record through the program

Replace `events.c` with this complete version. The parser borrows the line buffer, the list takes a copy, and `main` releases everything the list kept, including when a later line fails to parse.

```c
#define _POSIX_C_SOURCE 200809L
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>

typedef enum { INFO, WARNING } Severity;

typedef struct {
    Severity severity;
    const char *message;
    size_t length;
} EventView;

typedef struct {
    Severity severity;
    char *message;
    size_t length;
} Event;

typedef struct {
    Event *items;
    size_t count;
    size_t capacity;
} EventList;

static bool parse_line(const char *line, size_t length, EventView *out)
{
    if (length > 0 && line[length - 1] == '\n') {
        --length;
    }
    if (length < 3 || line[1] != ':' ||
        (line[0] != 'I' && line[0] != 'W') ||
        memchr(line, '\0', length) != NULL) {
        return false;
    }

    *out = (EventView){
        .severity = line[0] == 'I' ? INFO : WARNING,
        .message = line + 2,
        .length = length - 2,
    };
    return true;
}

static bool grow_events(EventList *events)
{
    if (events->capacity > SIZE_MAX / 2) {
        return false;
    }
    size_t next = events->capacity == 0 ? 2 : events->capacity * 2;
    if (next > SIZE_MAX / sizeof *events->items) {
        return false;
    }

    Event *grown = realloc(events->items, next * sizeof *events->items);
    if (grown == NULL) {
        return false;
    }
    events->items = grown;
    events->capacity = next;
    return true;
}

static bool save_event(EventList *events, EventView view)
{
    if (events->count == events->capacity && !grow_events(events)) {
        return false;
    }

    // parse_line leaves at least two input bytes outside the message.
    char *copy = malloc(view.length + 1);
    if (copy == NULL) {
        return false;
    }
    memcpy(copy, view.message, view.length);
    copy[view.length] = '\0';

    events->items[events->count] = (Event){view.severity, copy, view.length};
    ++events->count;
    return true;
}

static bool load_events(FILE *input, EventList *events)
{
    char *line = NULL;
    size_t capacity = 0;
    size_t line_number = 0;
    ssize_t received;
    bool ok = true;

    while ((received = getline(&line, &capacity, input)) >= 0) {
        ++line_number;
        EventView view;
        if (!parse_line(line, (size_t)received, &view)) {
            fprintf(stderr, "invalid record at line %zu\n", line_number);
            ok = false;
            break;
        }
        if (!save_event(events, view)) {
            fputs("could not save event\n", stderr);
            ok = false;
            break;
        }
    }
    if (ok && (ferror(input) || !feof(input))) {
        fputs("could not read input\n", stderr);
        ok = false;
    }
    free(line);
    return ok;
}

static bool print_events(const char *label, const EventList *events)
{
    for (size_t i = 0; i < events->count; ++i) {
        const Event *event = &events->items[i];
        const char *severity = event->severity == INFO ? "info" : "warning";
        if (printf("%s [%s] %s (%zu bytes)\n", label, severity,
                   event->message, event->length) < 0) {
            return false;
        }
    }
    return fflush(stdout) == 0;
}

static void destroy_events(EventList *events)
{
    for (size_t i = 0; i < events->count; ++i) {
        free(events->items[i].message);
    }
    free(events->items);
    *events = (EventList){0};
}

int main(int argc, char **argv)
{
    if (argc != 2) {
        fputs("usage: events LABEL\n", stderr);
        return EXIT_FAILURE;
    }

    EventList events = {0};
    bool ok = load_events(stdin, &events);
    if (ok && !print_events(argv[1], &events)) {
        fputs("could not write report\n", stderr);
        ok = false;
    }
    destroy_events(&events);
    return ok ? EXIT_SUCCESS : EXIT_FAILURE;
}
```

```bash
cc -std=c17 -Wall -Wextra -Wpedantic -g -O0 events.c -o events
./events 'morning run' < sample.txt
```

```text
morning run [info] boot (4 bytes)
morning run [warning] retry (5 bytes)
```

The first call to `parse_line` checks `length < 3` before accessing `line[1]`. C evaluates the operands of `||` left to right and stops at the first true operand. `out` points to the caller’s `EventView`. The parser assigns the entire struct through `*out` on success. Then `save_event` consumes that view while `line` is still live. `load_events` releases its temporary buffer before it returns. The copied records are still available to `print_events` in `main`.

Use these inputs to check a different boundary on each run. After an invalid input, inspect the exit status immediately with `printf '%s\n' "$?"`.

| Command | Expected result and what it proves |
|---|---|
| `./events run </dev/null` | Success and no records. No allocation is needed for the event list. |
| `printf 'I:boot' \| ./events run` | One record. A final line can end at EOF without a newline. |
| `printf 'I:boot\nW:retry\nI:done\n' \| ./events run` | Three records. This exercises the growth from two slots to four. |
| `printf 'I:boot\nW:\n' \| ./events run` | Failure on line 2. The first copied record is cleaned up and no report is printed. |
| `printf 'W:re\000try\n' \| ./events run` | Failure on line 1. The parser checks the entire byte range before relying on C-string semantics. |

## 7. Use the debugger to see the same bytes and addresses

Build with `-g -O0` so GDB can show source names and the debugger follows the source fairly closely. Set a breakpoint at the parser and examine its input.

```text
$ gdb ./events
(gdb) break parse_line
(gdb) run 'morning run' < sample.txt
(gdb) print length
(gdb) print /x line
(gdb) x/8bx line
(gdb) print /x line + 2
(gdb) x/4cb line + 2
(gdb) info proc mappings
(gdb) continue
(gdb) print length
(gdb) x/9bx line
```

At the first stop `length` is 7. The eight bytes examined are `49 3a 62 6f 6f 74 0a 00`. The next address expression is two bytes higher and `x/4cb` shows the four message characters. At the second stop, the count is 8 and there are nine relevant bytes including the terminator. Compare the addresses if you’re curious whether the reader reused the buffer on your run. In GDB’s `x/8bx`, `8` is the count, `b` selects one-byte units, and the final `x` displays hexadecimal. [GDB memory examination](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Memory.html) · [GDB arguments and redirection](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Arguments.html)

### Where those addresses come from

Every pointer you printed is a **virtual address** in this process. Linux gives each process an address space and maps ranges of it for the executable, shared libraries, the stack, and other storage. The mapping is tracked in pages with permissions such as read, write, and execute. `info proc mappings` shows the ranges on Linux, and `/proc/<pid>/maps` lists their permissions. A debugger can show the current numeric address. You can reason about offsets and lifetimes without assuming it will stay the same between runs. [Linux process mappings](https://man7.org/linux/man-pages/man5/proc_pid_maps.5.html)

At a breakpoint inside `parse_line`, GDB’s `bt` shows `parse_line`, then its caller `load_events`, then `main`. Functions can keep local state on the stack, and the calling convention tells compiled code where to find arguments and return values. Save this function as `event_tag.c` to see the assembly for a single `line[0]` read.

```c
unsigned int event_tag(const unsigned char *line)
{
    return line[0];
}
```

```bash
cc -O2 -c event_tag.c -o event_tag.o
objdump -d -Mintel event_tag.o
```

On x86-64 Linux, look for an instruction like `movzx eax, BYTE PTR [rdi]` followed by `ret`. The calling convention gives this function its first pointer argument in `rdi`. `[rdi]` accesses memory at that address, `BYTE PTR` selects one byte, and `movzx` zero-extends the result into `eax`, which carries the returned `unsigned int`. For our first record that byte is `0x49`. This is the machine-level version of the same single-byte read you started with in section 2. Other architectures use different registers and instructions.

Build the program with memory and undefined-behavior checks, then rerun the inputs from section 6.

```bash
cc -std=c17 -Wall -Wextra -g -O1 -fsanitize=address,undefined \
   -fno-omit-frame-pointer events.c -o events-checked
./events-checked 'morning run' < sample.txt
```

AddressSanitizer can report invalid memory accesses such as use after free. UndefinedBehaviorSanitizer checks some operations with undefined behavior, such as signed integer overflow. Both observe the paths you actually run. When reading a report, find the earliest reported bad access and identify which object it describes, who owned that object, and the valid offset range. [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) · [UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)

## 8. Separate the file format, C object layout, and compiled program

### The same event can have a binary format

Imagine saving `W:retry` as one severity byte, a two-byte unsigned length in little-endian order, then exactly that many message bytes. The five-byte message produces this eight-byte record.

```text
57 05 00 72 65 74 72 79
```

`57` is `W`. In little-endian order, the least significant byte of the length comes first, so `05 00` means `5`. Reading those two bytes as big-endian would produce `0x0500`, or `1280`. `72 65 74 72 79` spells `retry`. The length tells us where the message ends, so the next byte could be the start of another record.

On Linux, use an `unsigned char *bytes` to read the header. Check that you have at least three bytes, then decode the length as follows.

```c
size_t message_length = (size_t)bytes[1] | ((size_t)bytes[2] << 8);
```

Before reading the body, compare `message_length` with `available - 3`, where `available` is the input count. If the count is smaller than the header, handle that case first so the subtraction is valid. `unsigned char` gives byte values in `0` through `255` on Linux. A format can specify the exact widths through `<stdint.h>` types such as `uint16_t` and `uint32_t`.

A C struct such as `struct Header { uint8_t level; uint16_t length; };` will typically put `level` at offset 0 and `length` at offset 2 on x86-64 Linux. The compiler inserts padding for alignment, making the struct four bytes. Our binary format puts the length at offset 1 and uses a three-byte header. Verify your platform with `offsetof(struct Header, length)` from `<stddef.h>` and `sizeof(struct Header)`. The program’s `Event` struct also contains a pointer whose numeric value only makes sense in the current address space. A durable file stores the actual message bytes and their length.

### The compiler builds objects, then the linker builds the executable

So far `cc events.c -o events` has done the build in one command. Try stopping at each intermediate representation.

| Command | What it produces |
|---|---|
| `cc -E events.c` | Preprocessed C. Headers and macros have been expanded. |
| `cc -S events.c -o events.s` | Assembly text from the compiler. |
| `cc -c events.c -o events.o` | A relocatable object file containing machine code and symbols. |
| `cc events.o -o events` | A linked executable. Try `readelf -h events` to see the executable’s file class and architecture. |

To split out the parser, put `Severity`, `EventView`, and the declaration of `parse_line` in a guarded `parse.h`. Include `<stdbool.h>` and `<stddef.h>` there for `bool` and `size_t`. Move the definition of `parse_line` to `parse.c`, remove its `static` qualifier so other files can link to it, and include `parse.h` and `<string.h>` there. In `events.c`, include `parse.h` and remove the moved definitions. Keep the two owned-list structs in `events.c`.

```makefile
CC = cc
CFLAGS = -std=c17 -Wall -Wextra -Wpedantic -g -O0

events: events.o parse.o
	$(CC) $(LDFLAGS) -o $@ $^ $(LDLIBS)

events.o parse.o: parse.h
```

Save this as `Makefile` using a tab at the start of the recipe, then run `make`. GNU Make’s built-in rule compiles each `.c` file to its `.o`. If the parser’s shared header changes, both object files rebuild. If you compile both files yet leave `parse_line` declared `static` in `parse.c`, that function has file-local linkage, so the linker cannot use it to resolve `events.o`’s reference. A compile error points into one source file and its included headers. An `undefined reference` here points to the link between the two files. [GCC compilation stages](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html)

## 9. See what C++ takes care of using the same event

The C program makes three responsibilities visible. It saves the message bytes, grows the record array, and frees every allocation. In C++, an event can own its message as a `std::string` and a `std::vector<Event>` can own the records. Save the example as `events.cpp`.

```cpp
#include <iostream>
#include <string>
#include <string_view>
#include <vector>

struct Event {
    bool warning;
    std::string message;
};

int main()
{
    std::vector<Event> saved;
    std::string line = "W:retry";
    std::string_view message = std::string_view{line}.substr(2);
    saved.push_back(Event{true, std::string{message}});

    line = "I:boot";
    std::cout << saved.front().message << '\n';
}
```

Compile with `c++ -std=c++17 -Wall -Wextra -Wpedantic events.cpp -o events-cpp`. It prints `retry`. The `std::string_view` holds an address and a length, like `EventView.message` and `EventView.length` in C. The line assignment can change or invalidate the view. Constructing a `std::string` from the view first gives the saved event its own bytes. `saved` then destroys its elements and releases the vector storage as it leaves scope. Using object lifetimes to manage resources is **RAII**.

The array rules still apply. If `saved.push_back(...)` reallocates, old pointers, references, and iterators into the vector become invalid. `reserve(n)` can increase capacity before you take those references. It leaves the element count alone. `resize(n)` changes the element count. A `const Event&` borrows an event for reading. A `std::unique_ptr<Event>` owns a separately allocated event and transfers that ownership by move. `std::shared_ptr` shares ownership, while `std::weak_ptr` observes it without extending the lifetime. Prefer the owning vector and string for this example since they already express the ownership you need.

The course’s OO material becomes relevant if you add interchangeable output formats. A base `Formatter` with a virtual `print` method lets a call through `Formatter&` reach a derived formatter. A pure virtual method makes the base abstract, and `override` lets the compiler check the derived signature. If code will destroy a derived formatter through a base pointer, give the base a virtual destructor. Copying a derived object into a base value can discard the derived part, a behavior called slicing. Templates express the element type in `std::vector<Event>`. The other advanced topics cover `std::pair` for two values, `std::map` for ordered lookup, operators defined for your types, and `friend` for deliberately granted access to private members.

The search module’s examples use games, but the same structures apply to our records. Suppose event `boot` is followed by `retry`, which is followed by `done`. **BFS** explores such links in order of distance from `boot` using a FIFO queue. Mark records when you enqueue them to avoid duplicate visits. A **min-heap** answers a different query, like “which unprocessed event has the earliest timestamp?” The smallest element sits at the root. The children of an array slot `i` are at `2*i + 1` and `2*i + 2` when those slots exist. Adding a value and removing the smallest each cost O(log n). C++ `std::priority_queue` is a max-priority queue by default. A `std::greater<>` comparator gives a min-priority queue for comparable values.

## 10. Run a query over the same records in Scheme and Prolog

The core systems material is in sections 1–8. The rest of the dojo asks how you express the same work in different programming paradigms. Keep the event records and ask which ones are warnings.

### Scheme evaluates expressions over a list

```scheme
(define events '((info "boot") (warning "retry") (info "done")))

(define (warning-messages remaining)
  (if (null? remaining)
      '()
      (let ((event (car remaining)))
        (if (eq? (car event) 'warning)
            (cons (cadr event) (warning-messages (cdr remaining)))
            (warning-messages (cdr remaining))))))

(warning-messages events) ; => ("retry")
```

`(car remaining)` selects the first record and `(cdr remaining)` selects the remaining list. Inside a record, `(car event)` is its severity and `(cadr event)` is its message. The recursion ends at the empty list. `cons` places a selected message at the front of the result from the rest of the list. The quote in `'warning` makes it a literal symbol. The quote in `'((info "boot") ...)` makes the whole list data. A form such as `(warning-messages events)` calls a function. `map` transforms each element using a function such as a `lambda`. A filter keeps matching elements, and a fold combines elements into an accumulator. [Scheme report](https://standards.scheme.org/corrected-r7rs/r7rs.html)

### Prolog solves a relation over facts

```prolog
event(1, info, boot).
event(2, warning, retry).
event(3, info, done).

warning_message(Message) :- event(_, warning, Message).
```

`?- warning_message(M).` asks for a binding of `M` that makes the rule’s goal succeed. Prolog checks the facts and finds `M = retry`. `_` is an anonymous variable because the ID does not matter here. Requesting further answers backs up and tries more matches. `?- findall(M, warning_message(M), Messages).` collects all solutions in `Messages = [retry]`.

`=` unifies terms, so `event(2, warning, X) = event(2, warning, retry)` binds `X` to `retry`. `is` evaluates an arithmetic expression on its right, as in `N is 2 + 1`. `=:=` compares arithmetic values. For a graph exercise, make event links facts and express reachability as either a direct link or a link followed by a recursive search. The order of rules and goals affects evaluation, and cyclic graphs need a way to avoid revisiting nodes indefinitely. [SWI-Prolog `findall/3`](https://www.swi-prolog.org/pldoc/man?predicate=findall/3)

## Before moving on

Use these questions to check that you can reconstruct the story from memory.

| Question | Answer to check after trying |
|---|---|
| In `./events run < sample.txt`, where does `run` go and where does `I:boot` go? | `argv[1]` is `run`. The file supplies stdin bytes. |
| Why can `getline` change the local `line` pointer? | It gets `&line`, the address of the caller’s pointer variable. |
| Why does the view have length four when `strlen(line + 2)` would be five for the first line? | The view ends before the newline. `strlen` scans through the newline to the first zero byte. |
| What can change when a fourth or fifth record is appended? | The fourth fills the four-slot array. The fifth grows it, so addresses of old array slots must be reacquired. The separate message allocations stay live. |
| The header bytes are `57 05 00` and only three body bytes are available. Can we read the declared message? | The header declares five bytes. Only three are available, so the record is incomplete. |
| Which step gives you `undefined reference to parse_line` and what would you inspect? | The link step. Check that `parse.o` is linked and exposes a definition with external linkage. |

For the [Intro to Programming Languages dojo](https://pwn.college/intro-to-programming-languages/), use the walkthrough alongside Linux and C modules 1.0–2.7. In particular, try the [arrays and strings](https://pwn.college/intro-to-programming-languages/22-lela-arrays-strings/), [pointers](https://pwn.college/intro-to-programming-languages/23-lela-pointers/), [structs and Makefiles](https://pwn.college/intro-to-programming-languages/24-lela-struct-make/), and [advanced memory](https://pwn.college/intro-to-programming-languages/27-lela-advanced-memory/) exercises while the example is fresh. Once you can explain `line[0]` as a read from an address and trace who owns the buffer, [Computing 101](https://pwn.college/computing-101/) continues with *Your First Program*, *Computer Memory*, and *The Stack*.
