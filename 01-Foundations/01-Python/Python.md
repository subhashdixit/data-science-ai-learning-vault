# Python

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#python-start)
- [02 · Follow one complete process](#python-worked-process)
- [03 · From raw records to reliable results](#practice-from-raw-records-to-reliable-results)
- [04 · Syntax and Variables](#syntax-and-variables)
    - [4.1 · Running Python code](#python-runtime-and-running-code)
    - [4.2 · Built-in types, truthiness, and None](#built-in-types-and-none)
    - [4.3 · Identity, equality, mutability, and copies](#identity-equality-and-copying)
    - [4.4 · Operators and short-circuiting](#operators-and-short-circuiting)
- [05 · Control Flow](#control-flow)
    - [5.1 · If Else Statements](#if-else-statements)
    - [5.2 · For Loops](#for-loops)
    - [5.3 · While Loops](#while-loops)
    - [5.4 · List Comprehensions](#list-comprehensions)
    - [5.5 · Loop control and structural pattern matching](#loop-control-and-pattern-matching)
- [06 · Functions and Scope](#functions-and-scope)
    - [6.1 · Function Definition](#function-definition)
    - [6.2 · Arguments and Parameters](#arguments-and-parameters)
    - [6.3 · Lambda Functions](#lambda-functions)
    - [6.4 · Closures](#closures)
    - [6.5 · Scope Rules](#scope-rules)
    - [6.6 · Positional-only, keyword-only, and variadic arguments](#positional-keyword-and-variadic)
    - [6.7 · Recursion and the base case](#recursion-and-base-case)
- [07 · Data Structures](#data-structures)
    - [7.1 · Lists and Tuples](#lists-and-tuples)
    - [7.2 · Dictionaries and Sets](#dictionaries-and-sets)
    - [7.3 · Strings](#strings)
    - [7.4 · Collections Module](#collections-module)
    - [7.5 · Slicing, unpacking, sorting, and enumerate](#slicing-unpacking-and-enumerate)
    - [7.6 · Hashability and container costs](#hashability-and-complexity)
    - [7.7 · String formatting, normalization, and regular expressions](#string-formatting-and-regex)
- [08 · Object Oriented Programming](#object-oriented-programming)
    - [8.1 · Classes and Objects](#classes-and-objects)
    - [8.2 · Inheritance](#inheritance)
    - [8.3 · Polymorphism](#polymorphism)
    - [8.4 · Encapsulation](#encapsulation)
    - [8.5 · Magic Methods](#magic-methods)
    - [8.6 · Design Patterns](#design-patterns)
    - [8.7 · Dataclasses and default factories](#dataclasses-and-default-factories)
    - [8.8 · Properties and descriptors](#properties-and-descriptors)
    - [8.9 · Method resolution order and super](#method-resolution-order-and-super)
    - [8.10 · Instance, class, and static methods](#class-and-static-methods)
- [09 · Functional Programming](#functional-programming)
    - [9.1 · Pure functions, composition, and controlled side effects](#pure-functions-and-composition)
- [10 · Decorators and Generators](#decorators-and-generators)
    - [10.1 · Iterables, iterators, and lazy pipelines](#iterators-and-iterables)
    - [10.2 · Generator functions and expressions](#generator-functions-and-expressions)
    - [10.3 · Decorators and preserving function metadata](#decorators-and-wraps)
- [11 · Context Managers](#context-managers)
    - [11.1 · Custom context managers and resource stacks](#custom-context-managers)
- [12 · Error Handling](#error-handling)
    - [12.1 · Exception types, chaining, else, and finally](#exception-chaining-and-finally)
- [13 · File IO](#file-io)
    - [13.1 · Path handling, CSV, JSON, and serialization](#paths-csv-and-json)
    - [13.2 · Buffered I/O and bounded memory](#buffering-and-streaming)
- [14 · Modules, packages, and project structure](#modules-packages-and-projects)
    - [14.1 · Imports, module namespaces, and the main guard](#imports-and-name-main)
    - [14.2 · Virtual environments and dependencies](#virtual-environments-and-dependencies)
    - [14.3 · pyproject.toml, wheels, and distributions](#pyproject-and-distribution)
- [15 · Type hints and API contracts](#typing-and-api-contracts)
    - [15.1 · Unions, optional values, and narrowing](#unions-optional-and-narrowing)
    - [15.2 · Generics, structural protocols, and interfaces](#generics-and-protocols)
- [16 · Testing, debugging, and logging](#testing-debugging-and-logging)
    - [16.1 · Unit, integration, and boundary tests](#unit-tests-and-boundaries)
    - [16.2 · Test doubles, fixtures, and deterministic tests](#test-doubles-and-determinism)
    - [16.3 · Tracebacks, debugger, and structured logging](#tracebacks-debugger-and-logging)
- [17 · Concurrency and parallelism](#concurrency-and-parallelism)
    - [17.1 · Threads, the GIL, and free-threaded CPython](#threads-gil-and-free-threading)
    - [17.2 · Processes, worker pools, and serialization](#processes-pools-and-serialization)
    - [17.3 · Asyncio, await, and the event loop](#async-await-and-event-loop)
    - [17.4 · Race conditions, queues, and cancellation](#races-queues-and-cancellation)
- [18 · Performance and runtime internals](#performance-and-runtime-internals)
    - [18.1 · Timing, profiling, and Big O](#timing-profiling-and-big-o)
    - [18.2 · Object lifetime, garbage collection, and weak references](#object-lifetime-gc-and-weakrefs)
    - [18.3 · Bytecode, introspection, and dynamic dispatch](#bytecode-and-introspection)
    - [18.4 · Caching, memory profiling, and invalidation](#caching-and-memory-profiling)
    - [18.5 · Metaclasses and class creation](#metaclasses-and-class-creation)
- [19 · Standard-library tools for data work](#standard-library-data-tools)
    - [19.1 · Dates, time zones, and aware datetimes](#dates-times-and-time-zones)
    - [19.2 · Decimals, random generators, and reproducibility](#decimal-random-and-reproducibility)
    - [19.3 · Itertools and grouping sorted streams](#itertools-and-grouping)
    - [19.4 · Command-line tools and local databases](#command-line-and-local-databases)
- [20 · Worked walkthrough: clean and summarize listings](#applied-python-capstone)

<a id="python-start"></a>
## 01 · Start here

**Python is a general-purpose programming language used to turn data and rules into repeatable programs.** Start with values and objects, then control flow, functions, collections and reliable program structure.

| Need | Python idea | Simple meaning |
|---|---|---|
| Store an amount | Value and type | `100` is an integer; `"100"` is text |
| Refer to a value | Variable/name | A name points to an object |
| Choose an action | `if` | Run a branch when its condition is true |
| Repeat work | `for` / `while` | Process items or continue while a condition holds |
| Reuse a rule | Function | Accept arguments, calculate, return a result |
| Keep records | List/dict/set/tuple | Choose by order, lookup, uniqueness and mutability |
| Handle an expected failure | Exception | Report the failed operation without hiding it |

![Two names refer to one list; copying creates a separate outer container](../../images/curriculum/01-Foundations/01-Python/001-python-name-object-references.png)

`a = b` does not copy b. `a == b` compares values; `a is b` compares identity. Changing a shared mutable object affects all names pointing to it. A shallow copy still shares nested objects.

Read a script top to bottom, but follow calls into functions. Indentation defines blocks. `return` gives a result to the caller; `print` displays text. An empty collection, zero and `None` are all false in a condition, but they do not mean the same thing.

Primary reference: [Python tutorial](https://docs.python.org/3/tutorial/).

<a id="python-worked-process"></a>
## 02 · Follow one complete process

We receive three order records. Two amounts are valid; one is invalid. Keep accepted data and failures separately.

![Raw records are parsed, validated, transformed and summarized](../../images/curriculum/01-Foundations/01-Python/002-python-record-processing.png)

```python
import math

records = [
    {"id": "A", "amount": "100"},
    {"id": "B", "amount": "oops"},
    {"id": "C", "amount": "200"},
]

def parse_amount(value):
    if isinstance(value, bool):
        raise ValueError("boolean is not an amount")
    amount = float(value)
    if not math.isfinite(amount) or amount < 0:
        raise ValueError("amount must be finite and nonnegative")
    return amount

accepted, errors = [], []
for row in records:
    try:
        accepted.append(parse_amount(row["amount"]))
    except (TypeError, ValueError) as error:
        errors.append((row["id"], str(error)))

total = sum(accepted)
mean = total / len(accepted) if accepted else None
assert accepted == [100.0, 200.0]
assert total == 300.0 and mean == 150.0
assert errors[0][0] == "B"
```

| Record | Parse/validate | Decision |
|---|---|---|
| A: `"100"` | Text → finite nonnegative float | Accept 100 |
| B: `"oops"` | Numeric conversion raises `ValueError` | Keep an error record |
| C: `"200"` | Text → finite nonnegative float | Accept 200 |
| Summary | Two accepted values | Total 300; mean 150 |

![Validation separates accepted numeric values from recorded errors](../../images/curriculum/01-Foundations/01-Python/003-python-validation-branches.png)

This code assumes every record has `id` and `amount`; validate the record schema at the input boundary. Catch expected errors, not every exception. Currency calculations may need integer minor units or `Decimal` rather than binary floats.

The same process can use a generator to avoid keeping every accepted value. Streaming saves storage only if later steps also avoid materializing the whole input.

<a id="practice-from-raw-records-to-reliable-results"></a>
## 03 · From raw records to reliable results

A pipeline works like a set of trays. Each step receives one known shape and hands a predictable shape to the next.


**Parse** → **Transform** → **Aggregate**

For three records with areas 50, missing, and 70 m², parse once, keep the missing count, then compute 60 m² from the two observed values. An absent area is not zero.


| Situation | What to try |
| --- | --- |
| Need lookup by ID | Use a dictionary and check duplicate keys. |
| Stream too large for memory | Use an iterator when you need one pass. |
| Need repeated access by position | Use a list or array and budget memory. |

<a id="syntax-and-variables"></a>
## 04 · Syntax and Variables

![Two names can refer to the same list; a shallow copy creates another outer list.](../../images/curriculum/01-Foundations/01-Python/001-python-name-object-references.png)

Python uses indentation to mark blocks and names to reference objects. Assigning `sales = [12, 18]` creates a name for a list, while `alias = sales` points both names at the same list. Copy deliberately before mutating if callers need independent state.

<a id="python-runtime-and-running-code"></a>
### 4.1 · Running Python code

![Running Python code. Source: Write a file or try a short expression in the REPL; Interpreter: Load and execute the code in an environment; Output: Return values, print results, or raise an error.](../../images/curriculum/01-Foundations/01-Programming/01-python/004-python-runtime-and-running-code.png)

Run `python script.py` for a repeatable program and use the interactive prompt to explore an expression. Check `python --version` and `sys.executable` when an import differs across environments. CPython typically compiles source to bytecode before executing it. Bytecode is an implementation detail, and other Python implementations can behave differently.

<a id="built-in-types-and-none"></a>
### 4.2 · Built-in types, truthiness, and None

![Built-in types, truthiness, and None. Choose by meaning: Each type has different operations; int, float, complex: Numerical values; floats are approximate; bool and None: Boolean conditions and absence; str and bytes: Unicode text and binary data.](../../images/curriculum/01-Foundations/01-Programming/01-python/005-built-in-types-and-none.png)

`if not area` treats `None`, zero, and an empty string as false. If zero is meaningful, use `area is None` to check absence. For text input, strip and parse explicitly. `bool("False")` is true because the string is nonempty.

~~~python
area = 0
assert area is not None
assert not area
assert bool("False") is True
~~~

<a id="identity-equality-and-copying"></a>
### 4.3 · Identity, equality, mutability, and copies

![Identity, equality, mutability, and copies. a == b: Compare values using the equality protocol; a is b: Check whether both references identify one object; Copy choice: A shallow copy shares nested values.](../../images/curriculum/01-Foundations/01-Programming/01-python/006-identity-equality-and-copying.png)

Use `==` for values and `is` for a known singleton such as `None`. Assignment shares a reference, and a shallow copy duplicates the outer container only. A deep copy walks supported nested objects, which can cost more or copy state you meant to share. Copy intentionally at a mutation boundary.

~~~python
source = [[1], [2]]
shallow = source.copy()
shallow[0].append(9)
assert source == [[1, 9], [2]]
shallow.append([3])
assert len(source) == 2
~~~

**Worked process — Python copying changes the object graph**

![Python copying changes the object graph. a=(1,2); b=a; c=a.copy(); execute b.append(3). Before mutation, a and b refer to one two-element list, while c refers to a separate two-element list. Appending through b changes a and b to (1,2,3). len(a)=3, len(b)=3, len(c)=2. A nested-list example would additionally need to trace the shared inner references.](../../images/curriculum/01-Foundations/01-Programming/01-python/086-identity-equality-and-copying-worked-calculation.png)

a=[1,2]; b=a; c=a.copy(); execute b.append(3).

Assignment binds another name to the same object. A shallow copy creates a new outer list while retaining references to any nested objects.

Before mutation, a and b refer to one two-element list, while c refers to a separate two-element list. Appending through b changes a and b to [1,2,3].

len(a)=3, len(b)=3, len(c)=2. A nested-list example would additionally need to trace the shared inner references.

**When this helps.** Choose assignment, a shallow copy, or a deep copy according to which objects are meant to share future changes.

**Check before applying.** Copying an outer container does not recursively copy nested values. Equality of contents and identity of objects answer different questions.

<a id="operators-and-short-circuiting"></a>
### 4.4 · Operators and short-circuiting

![Operators and short-circuiting. Check left operand: Is the record present?; Only if needed: Read its numeric field; Compose: Comparison, Boolean logic, then business rule.](../../images/curriculum/01-Foundations/01-Programming/01-python/007-operators-and-short-circuiting.png)

Use parentheses when operator precedence is unclear. `and` and `or` short-circuit and return an operand, so `value or default` also replaces valid zero. Use `//` for floor division and `%` for remainder. Prefer `math.isclose` to exact equality when comparing computed floats with a meaningful tolerance.

~~~python
assert -3 // 2 == -2
record = {"area": 0}
is_valid = record is not None and record["area"] >= 0
assert is_valid
~~~

<a id="control-flow"></a>
## 05 · Control Flow

![Trace one listing before looping. Read input: Take one raw record; Choose a branch: Apply the first matching condition; Advance: Process the next row or stop.](../../images/curriculum/01-Foundations/01-Programming/01-python/008-control-flow.png)

Use a branch to decide which action to take, a loop to repeat an action, and a function to name a reusable sequence. For a data cleaning rule, start with one input row and trace the outcome before applying it to thousands of records.

<a id="if-else-statements"></a>
### 5.1 · If Else Statements

![One row follows one branch. Price validation: Check in this order; Missing?: Return or record missing; Nonpositive?: Report an invalid value; Otherwise: Use the numeric price.](../../images/curriculum/01-Foundations/01-Programming/01-python/009-if-else-statements.png)

An `if` chain uses the first true condition. Test a missing price before checking whether it is positive. An `elif` branch is useful when outcomes must be mutually exclusive.

<a id="for-loops"></a>
### 5.2 · For Loops

![Each iteration gets the next value. Start: iter([10, 20, 30]); Next → 10: Run the loop body for 10; Next → 20, 30: Repeat until exhaustion.](../../images/curriculum/01-Foundations/01-Python/004-python-iteration.png)

Iterate over values directly. Use `enumerate(rows)` when the index matters and `zip(names, scores, strict=True)` when mismatched lengths should fail. Avoid changing the size of a collection while iterating over it.

<a id="while-loops"></a>
### 5.3 · While Loops

![Make the exit condition visible. Check token: Start with a page token; Fetch page: Process records and read next token; Stop or repeat: Exit when the token is None.](../../images/curriculum/01-Foundations/01-Programming/01-python/011-while-loops.png)

Use `while` when an explicit stopping condition matters, such as consuming pages while a next-page token exists. Update state on every path, and bound iterations when repeated work can otherwise run indefinitely.

<a id="list-comprehensions"></a>
### 5.4 · List Comprehensions

![Filter before mapping. Input: [3, -2, 5]; Keep x > 0: [3, 5]; Double each x: [6, 10].](../../images/curriculum/01-Foundations/01-Python/005-python-filter-map.png)

`[price * 1.05 for price in prices if price > 0]` filters and transforms in one expression. Use a loop if the transformation needs several branches, logging, or exception handling. A list comprehension materializes the result.

<a id="loop-control-and-pattern-matching"></a>
### 5.5 · Loop control and structural pattern matching

![Loop control and structural pattern matching. continue: Skip one bad row; break: Stop at the first acceptable match; match / case: Dispatch on the shape of structured input.](../../images/curriculum/01-Foundations/01-Programming/01-python/013-loop-control-and-pattern-matching.png)

Use `continue` to skip a record, `break` to stop a search, and loop `else` for the no-break case when the idiom improves clarity. Structural pattern matching can destructure records. Prefer a plain `if` for small Boolean conditions. A bare name in a pattern captures a value instead of comparing with an existing constant.

~~~python
def command_name(message):
    match message:
        case {"kind": "open", "path": str(path)}:
            return f"open {path}"
        case _:
            return "unsupported"

assert command_name({"kind": "open", "path": "data.csv"}) == "open data.csv"
~~~

<a id="functions-and-scope"></a>
## 06 · Functions and Scope

![A reusable data transformation. Inputs: price and quantity; Local operation: Multiply inside the function; Return: Caller receives a total it can test.](../../images/curriculum/01-Foundations/01-Programming/01-python/014-functions-and-scope.png)

Functions give a calculation a name and make its inputs and outputs testable. Prefer passing a price, tax rate, or configuration as a parameter to relying on a variable set elsewhere.

<a id="function-definition"></a>
### 6.1 · Function Definition

![Return a result to the caller. total(12, 3): Bind 12 to price and 3 to quantity; price × quantity: Calculate 36; return 36: Store or pass the result onward.](../../images/curriculum/01-Foundations/01-Programming/01-python/015-function-definition.png)

Use `def total(price, quantity): return price * quantity` for a small deterministic transformation. Returning a result lets callers compose and test it. A print statement is useful for display but leaves no numeric result to the caller.

<a id="arguments-and-parameters"></a>
### 6.2 · Arguments and Parameters

![Bind a call to its signature. Signature: price, quantity, *, tax=0; Call: total(10, 2, tax=.05); Bound values: price=10, quantity=2, tax=.05.](../../images/curriculum/01-Foundations/01-Programming/01-python/016-arguments-and-parameters.png)

A parameter is a name in the signature and an argument is what a caller supplies. Keyword arguments such as `round(price, ndigits=2)` are helpful where positional interpretation would be unclear, but check the actual signature before relying on a keyword. Avoid mutable defaults such as an empty list, since the same object can survive across calls.

<a id="lambda-functions"></a>
### 6.3 · Lambda Functions

![A key selects what gets compared. Rows: A: 20, B: 10, C: 30; Key: Read the score from each row; Sort: B → A → C.](../../images/curriculum/01-Foundations/01-Programming/01-python/017-lambda-functions.png)

An anonymous single-expression function works well as a sort key, such as `key=lambda row: row["score"]`. Use a named function when behavior deserves a docstring, tests, or more than one expression.

<a id="closures"></a>
### 6.4 · Closures

![A function remembers a binding. factory(100): Create limit=100; Return checker: Checker references limit; checker(120): 120 ≥ 100, so True.](../../images/curriculum/01-Foundations/01-Programming/01-python/018-closures.png)

A nested function can remember names from its enclosing function. A threshold factory can return a filter with the threshold bound in that call. Closures capture bindings. Functions made inside a loop may all read the final loop value unless it is bound explicitly.

<a id="scope-rules"></a>
### 6.5 · Scope Rules

![Name lookup follows LEGB. Local: Names inside the function; Enclosing: Names in an enclosing function; Global: Names in its module; Built-in: Names such as len or print.](../../images/curriculum/01-Foundations/01-Programming/01-python/019-scope-rules.png)

Python searches local, enclosing, global, and built-in namespaces for names. Assigning inside a function normally makes a name local. Prefer explicit arguments over modifying globals, which can make tests order-dependent.

<a id="positional-keyword-and-variadic"></a>
### 6.6 · Positional-only, keyword-only, and variadic arguments

![Positional-only, keyword-only, and variadic arguments. Defining a signature: Control how callers supply input; Before /: Positional-only parameters; After *: Keyword-only inputs; *args and **kwargs: Collect remaining positional or named arguments.](../../images/curriculum/01-Foundations/01-Programming/01-python/020-positional-keyword-and-variadic.png)

Use keyword-only parameters for flags or values with units. Positional-only arguments can avoid making an internal parameter name part of the public API. Avoid loose `**kwargs` where a short explicit signature catches typos earlier.

~~~python
def rent_total(monthly, /, *, months=1):
    return monthly * months

assert rent_total(20_000, months=3) == 60_000
~~~

<a id="recursion-and-base-case"></a>
### 6.7 · Recursion and the base case

![Recursion and the base case. Base case: Leaf contributes one value; Recursive case: Combine child results; Stop condition: Every call must move toward a leaf.](../../images/curriculum/01-Foundations/01-Programming/01-python/021-recursion-and-base-case.png)

Use recursion when the input already has recursive structure, such as a folder tree. Define the smallest case, prove progress, and ask whether depth can be large. Python limits recursion depth, so use an explicit stack for long chains or untrusted depth.

<a id="data-structures"></a>
## 07 · Data Structures

![Choose by the operation you need. Python containers: What question will you ask often?; List or tuple: Retrieve values by position; Dict: Look up a value by key; Set: Check membership or remove duplicates.](../../images/curriculum/01-Foundations/01-Programming/01-python/022-data-structures.png)

| Need | Choose | Caution |
| --- | --- | --- |
| Maintain an ordered sequence | List | Membership scans the list |
| Represent a short fixed record | Tuple | Immutability does not extend to nested objects |
| Look up a value by key | Dictionary | Keys must be hashable |
| Check membership or deduplicate | Set | Do not rely on order |

<a id="lists-and-tuples"></a>
### 7.1 · Lists and Tuples

![Mutating a sequence vs binding a new one. List: [1, 2] supports append(3); Tuple: (1, 2) keeps two references; Nested value: A list inside a tuple can still change.](../../images/curriculum/01-Foundations/01-Python/006-python-mutable-container.png)

Lists support appending and element replacement. A tuple holds a fixed series of references, such as a coordinate pair. Unpacking a record into named variables is clearer than scattering numeric indexes through a function.

<a id="dictionaries-and-sets"></a>
### 7.2 · Dictionaries and Sets

![Lookup and membership serve different needs. Mapping: {42: 'listed'} answers the status question; Membership: {42, 57} answers whether ID exists; Duplicates: A repeated key can overwrite a record.](../../images/curriculum/01-Foundations/01-Programming/01-python/024-dictionaries-and-sets.png)

Dictionaries map unique keys to values, while sets retain unique elements. Use `seen_ids` as a set and `rows_by_id` as a dictionary. Check duplicate IDs before building a dictionary if silently overwriting an earlier row would hide a data error.

<a id="strings"></a>
### 7.3 · Strings

![Characters and bytes are different layers. Unicode text: 'é' is one character here; Encode UTF-8: The output has two bytes; Decode UTF-8: Recover the same text.](../../images/curriculum/01-Foundations/01-Programming/01-python/025-strings.png)

Strings are immutable Unicode text. Use `.strip()` around imported labels and f-strings for display. Lowercasing may be useful for matching but keep the original text when exact spelling has meaning. Distinguish text from bytes crossing a file or network boundary.

<a id="collections-module"></a>
### 7.4 · Collections Module

![Containers tuned to a purpose. collections: Choose by the repeated operation; Counter: Tally repeated category IDs; defaultdict: Prepare a value for a missing key; deque: Process a queue from either end.](../../images/curriculum/01-Foundations/01-Programming/01-python/026-collections-module.png)

`Counter` counts grouped keys, `defaultdict(list)` accumulates records, and `deque` supports efficient appends and pops at both ends. Reach for these when they express the intended operation more directly than a manually maintained dictionary or list.

<a id="slicing-unpacking-and-enumerate"></a>
### 7.5 · Slicing, unpacking, sorting, and enumerate

![Slicing, unpacking, sorting, and enumerate. Slice: rows[1:3] takes indices 1 and 2; Unpack: Assign record parts to named variables; Sort: Use a key; retain input order for equal keys.](../../images/curriculum/01-Foundations/01-Python/007-python-indexed-iteration.png)

A slice uses a start-inclusive, stop-exclusive range. Unpack short records when names clarify meaning. `sorted` returns a new list and `list.sort` changes the original. Python sorting is stable, which helps preserve earlier ordering within ties.

~~~python
rows = [("a", 2), ("b", 1), ("c", 2)]
assert [name for name, _ in sorted(rows, key=lambda row: row[1])] == ["b", "a", "c"]
assert rows[1:3] == [("b", 1), ("c", 2)]
~~~

<a id="hashability-and-complexity"></a>
### 7.6 · Hashability and container costs

![Hashability and container costs. Frequent operation: Pick a container to match; Index into sequence: List indexing is direct; Check exact membership: Set lookup is expected constant time; Maintain ends: Deque is suited to queues at both ends.](../../images/curriculum/01-Foundations/01-Programming/01-python/028-hashability-and-complexity.png)

![A list membership miss grows with list size; a set has an expected constant-time reference line.](../../images/curriculum/01-Foundations/01-Programming/01-python/029-membership-work-growth.png)

*This is a work-growth illustration, not a timing benchmark. Building the set and handling collisions still have costs.*

Keys need a stable hash consistent with equality. Lists are mutable and unhashable. A tuple is hashable only when all of its elements are hashable. A dict or set often reduces repeated lookup from a linear scan to expected constant time, at a memory cost. Benchmark your actual workload rather than treating average cost as a guarantee.

~~~python
seen = {(10, "active")}
assert (10, "active") in seen
~~~

<a id="string-formatting-and-regex"></a>
### 7.7 · String formatting, normalization, and regular expressions

![String formatting, normalization, and regular expressions. Normalize deliberately: Strip for matching while retaining the original label; Choose a pattern: Use a literal check or a narrow regex; Validate: Check matches against real examples and failures.](../../images/curriculum/01-Foundations/01-Programming/01-python/030-string-formatting-and-regex.png)

Use f-strings for display and `re.fullmatch` when the entire field must match a format. Use `split` or `startswith` for simpler checks. A regex that finds a valid substring does not validate the full input. Preserve original text when normalization would erase meaningful distinctions.

~~~python
import re

assert re.fullmatch(r"LIST-[0-9]{4}", "LIST-0042")
assert not re.fullmatch(r"LIST-[0-9]{4}", "prefix LIST-0042")
~~~

<a id="object-oriented-programming"></a>
## 08 · Object Oriented Programming

![Keep state with operations that use it. Fit: Learn a training mean; Store: Put the mean on the transformer instance; Transform: Use the same stored mean on new rows.](../../images/curriculum/01-Foundations/01-Programming/01-python/031-object-oriented-programming.png)

Classes are useful when state and related operations belong together, like a transformer that must retain its fitted mean. A standalone function is simpler when the calculation needs no persistent state or lifecycle.

<a id="classes-and-objects"></a>
### 8.1 · Classes and Objects

![One class, two independent instances. Class: MeanCenterer defines fit and transform; Instance A: Stores mean 24; Instance B: Stores mean 31.](../../images/curriculum/01-Foundations/01-Programming/01-python/032-classes-and-objects.png)

A class defines behaviour and an object is a particular instance. Two fitted transformers of the same class can hold different learned means. Keep mutable per-instance state in `__init__` rather than sharing it in class attributes.

<a id="inheritance"></a>
### 8.2 · Inheritance

![Use a subtype only when the contract holds. RowSource: Contract: read rows in order; CSVSource: Produces rows from a file; MemorySource: Produces rows from an in-memory fixture; Contract check: Both agree on schema and ordering.](../../images/curriculum/01-Foundations/01-Programming/01-python/033-inheritance.png)

Use inheritance when a subtype satisfies the parent contract and callers can substitute it safely. Composition is often easier when you only want to combine behaviour, such as plugging a tokenizer into a pipeline without subclassing the entire pipeline.

<a id="polymorphism"></a>
### 8.3 · Polymorphism

![Swap implementations behind one interface. Caller: Call source.read_rows(); Source A or B: File-backed or memory-backed; Same contract: Both yield rows in the expected form.](../../images/curriculum/01-Foundations/01-Programming/01-python/034-polymorphism.png)

Several objects can support the same operation through a shared interface, such as a local source and an in-memory source that both implement `read_rows()`. Test the contract so swapping implementations does not change ordering, error behavior, or output schema unexpectedly.

<a id="encapsulation"></a>
### 8.4 · Encapsulation

![Protect invariants with a public interface. fit(rows): Record field order; Internal state: Store fitted field names; transform(rows): Validate fields before transforming.](../../images/curriculum/01-Foundations/01-Programming/01-python/035-encapsulation.png)

Expose operations that preserve invariants, such as `fit()` recording the feature order and `transform()` checking that order. Leading underscores signal internal implementation in Python. They do not make a value inaccessible.

<a id="magic-methods"></a>
### 8.5 · Magic Methods

![An operator has a protocol behind it. len(batch): Caller asks for a length; __len__: Class provides the implementation; Integer result: Must be a nonnegative length.](../../images/curriculum/01-Foundations/01-Programming/01-python/036-magic-methods.png)

Special methods let objects participate in built-ins and operators. For example, `__len__` provides the length behind `len(obj)`. Implement methods only when their semantics fit, and keep `repr` safe for logs.

<a id="design-patterns"></a>
### 8.6 · Design Patterns

![Different kinds of change need different designs. Recurring design problem: What will vary?; Strategy: Choose between scoring methods; Adapter: Make an existing client fit the row-source interface; Composition: Pass a helper into the pipeline.](../../images/curriculum/01-Foundations/01-Programming/01-python/037-design-patterns.png)

A strategy object makes the choice of scoring algorithm explicit, while an adapter lets an existing data source satisfy a chosen interface. Use a pattern when the variation actually exists. An abstraction in front of every function makes a small program harder to inspect.

<a id="dataclasses-and-default-factories"></a>
### 8.7 · Dataclasses and default factories

![Declare a field. Use an annotation to declare a field. price: float is required, while active: bool = True provides a simple immutable default. Create mutable defaults. Use tags: list〔str〕 = field(default_factory=list). The callable list is called for each new instance that needs the default. Trace two instances. Listing A starts with its own 〔〕. Listing B starts with a different 〔〕. Append 'new' to A; B's list stays empty. Know the boundary. Dataclasses generate methods such as __init__ and __repr__. Type annotations describe expectations; add parsing or validation for external data.](../../images/curriculum/01-Foundations/01-Programming/01-python/038-dataclasses-and-default-factories.png)

![Dataclasses and default factories. Declare fields: Give the record names and types; Generate boilerplate: Dataclass can supply init, repr, and equality; Keep instances separate: Use a factory for mutable defaults.](../../images/curriculum/01-Foundations/01-Programming/01-python/039-dataclasses-and-default-factories.png)

Use a dataclass for a value-oriented record with named fields. Type annotations improve the contract, but do not enforce types at runtime. Use `field(default_factory=list)` for an independent list per instance. A frozen dataclass prevents ordinary field reassignment, while nested mutable objects may still change.

~~~python
from dataclasses import dataclass, field

@dataclass
class Listing:
    id: int
    tags: list[str] = field(default_factory=list)

a, b = Listing(1), Listing(2)
a.tags.append("balcony")
assert b.tags == []
~~~

<a id="properties-and-descriptors"></a>
### 8.8 · Properties and descriptors

![Properties and descriptors. Access obj.area: Attribute lookup starts; Descriptor: Property can compute or validate access; Storage: Private convention holds the underlying value.](../../images/curriculum/01-Foundations/01-Programming/01-python/040-properties-and-descriptors.png)

A property keeps attribute syntax while adding computation or validation. Under the descriptor protocol, class attributes can customize access via `__get__`, `__set__`, or `__delete__`. Use a property for inexpensive attribute-like behaviour. A method is clearer for network I/O or work that can be expensive or surprising. [Python descriptor guide](https://docs.python.org/3/howto/descriptor.html)

<a id="method-resolution-order-and-super"></a>
### 8.9 · Method resolution order and super

![Method resolution order and super. Call on instance: Identify the most-derived class; Lookup in MRO: Search classes in their resolved order; super(): Continue along the MRO.](../../images/curriculum/01-Foundations/01-Programming/01-python/041-method-resolution-order-and-super.png)

`super()` continues lookup in the method resolution order. In multiple inheritance it can call a sibling in the hierarchy, depending on the MRO. Inspect `Class.__mro__` when behavior is unclear, keep cooperative method signatures compatible, and use composition if multiple inheritance makes the contract hard to follow.

<a id="class-and-static-methods"></a>
### 8.10 · Instance, class, and static methods

![Instance, class, and static methods. Pick a binding: What does the operation need to know?; Instance method: Receives self and reads instance state; Class method: Receives cls; useful for alternate constructors; Static method: Receives neither; consider a module function.](../../images/curriculum/01-Foundations/01-Programming/01-python/042-class-and-static-methods.png)

Use an instance method for behavior tied to a fitted pipeline. Use a class method such as `from_record` when construction should respect the class being called. A static method is a namespaced helper. If it depends on neither class nor instance, a module function may be easier to discover and test.

<a id="functional-programming"></a>
## 09 · Functional Programming

![Make data flow visible. Input name: '  SANA  '; Strip: 'SANA'; Normalize case: 'sana'.](../../images/curriculum/01-Foundations/01-Programming/01-python/043-functional-programming.png)

Compose small transformations with explicit inputs and outputs. A pure `normalize_name(value)` can be tested without a database. Mutating a shared dataframe inside an apparent transformation hides dependencies, though controlled mutation may help memory when profiled.

<a id="pure-functions-and-composition"></a>
### 9.1 · Pure functions, composition, and controlled side effects

![Pure functions, composition, and controlled side effects. Read: Boundary performs I/O; Transform: Pure cleaning and scoring functions; Write: Boundary persists or displays results.](../../images/curriculum/01-Foundations/01-Programming/01-python/044-pure-functions-and-composition.png)

A pure function makes the same output for the same inputs without mutating outside state. Isolate file reads and writes at the edges so tests can feed in small records. Keep logging and state changes explicit rather than hiding them inside a calculation.

<a id="decorators-and-generators"></a>
## 10 · Decorators and Generators

![Two tools with distinct purposes. Change how work happens: Decide what needs changing; Decorator: Adds behavior around a function call; Generator: Produces values lazily, one request at a time.](../../images/curriculum/01-Foundations/01-Programming/01-python/045-decorators-and-generators.png)

A decorator wraps a callable to add behaviour, such as timing, while a generator yields values lazily and pauses between them. Generators can stream rows instead of allocating a list. They are consumed as they run, so recreate the generator for another pass.

<a id="iterators-and-iterables"></a>
### 10.1 · Iterables, iterators, and lazy pipelines

![Iterables, iterators, and lazy pipelines. Iterable: A list can create a fresh iterator; Iterator: next returns one value, then advances; Exhausted: StopIteration ends a for loop.](../../images/curriculum/01-Foundations/01-Programming/01-python/046-iterators-and-iterables.png)

An iterable supplies an iterator through `iter()`. An iterator keeps position and usually returns itself from `iter()`. A list supports multiple independent passes. A generator object is a single-use iterator. Avoid making two passes through an object that may already be consumed.

~~~python
items = [10, 20]
stream = iter(items)
assert next(stream) == 10
assert list(stream) == [20]
assert list(stream) == []
assert list(items) == [10, 20]
~~~

<a id="generator-functions-and-expressions"></a>
### 10.2 · Generator functions and expressions

![Generator functions and expressions. Call: Create a generator without running its body; next(): Resume until yield or completion; Consume: Filter and aggregate without a full list.](../../images/curriculum/01-Foundations/01-Programming/01-python/047-generator-functions-and-expressions.png)

![Memory comparison: a list retains every result, while a streaming reduction retains one result at a time.](../../images/curriculum/01-Foundations/01-Programming/01-python/048-lazy-vs-materialized.png)

*The chart assumes the consumer does not store the outputs. The incoming data and the generator’s own state still use memory.*

Use `yield` to stream records. A generator expression is concise for one pass, while a generator function is better for parsing with multiple steps. Deferred errors occur when the generator is advanced. If you need stable random access or several passes, materialize only when the data fits memory.

~~~python
def valid_areas(values):
    for value in values:
        if value is not None and value > 0:
            yield value

assert sum(valid_areas([None, 20, 0, 30])) == 50
~~~

**Worked process — A generator advances its state only as values are requested**

![A generator advances its state only as values are requested. Generator yields i*i for i in range(4). Consume two values, then exhaust it. First next returns 0; second returns 1. list(generator) then consumes (4,9). A second list(generator) returns (). The generator maintains progress through (0,1,2,3), and the consumed values are unavailable on the same exhausted iterator.](../../images/curriculum/01-Foundations/01-Programming/01-python/087-generator-functions-and-expressions-worked-calculation.png)

Generator yields i*i for i in range(4). Consume two values, then exhaust it.

Evaluating a generator expression creates an iterator. Each next call resumes its computation, and iteration continues from its current position.

First next returns 0; second returns 1. list(generator) then consumes [4,9]. A second list(generator) returns [].

The generator maintains progress through [0,1,2,3], and the consumed values are unavailable on the same exhausted iterator.

**When this helps.** Use when consuming a stream incrementally reduces retained data or permits early stopping.

**Check before applying.** A generator can still retain large referenced objects. Reusing an exhausted iterator can silently yield no rows.

<a id="decorators-and-wraps"></a>
### 10.3 · Decorators and preserving function metadata

![Decorators and preserving function metadata. Define: Original callable has a name and documentation; Wrap: Add timing, authorization, or instrumentation; Call: Wrapper delegates and returns the result.](../../images/curriculum/01-Foundations/01-Programming/01-python/049-decorators-and-wraps.png)

Use `functools.wraps` for wrapper metadata and inspectable signatures. Decorators are applied when the function is defined. Stacked decorators compose bottom-up, while call execution starts at the outer wrapper. Prefer explicit calls if hidden behavior makes ordering or errors difficult to understand.

~~~python
from functools import wraps

def nonempty(fn):
    @wraps(fn)
    def wrapper(values):
        if not values:
            raise ValueError("values must be nonempty")
        return fn(values)
    return wrapper

@nonempty
def first(values):
    return values[0]

assert first([4, 8]) == 4 and first.__name__ == "first"
~~~

<a id="context-managers"></a>
## 11 · Context Managers

![The with block owns cleanup. Enter: Open an input file; Use: Read or parse rows; failures can occur; Exit: Close the file on success or failure.](../../images/curriculum/01-Foundations/01-Programming/01-python/050-context-managers.png)

A `with` block brackets acquisition and cleanup. Open a file with `with open(path, encoding="utf-8") as stream:` so it closes even when parsing fails. Use the same pattern for database transactions and temporary resources when their APIs support it.

<a id="custom-context-managers"></a>
### 11.1 · Custom context managers and resource stacks

![Custom context managers and resource stacks. Acquire: Allocate a resource before the operation; Yield: Give the caller temporary access; Finally: Release it even when the body fails.](../../images/curriculum/01-Foundations/01-Programming/01-python/051-custom-context-managers.png)

Use `contextlib.contextmanager` when a resource has a clear acquisition and cleanup function. Use `ExitStack` for a dynamic number of nested resources. Code cleanup in `finally`, and avoid suppressing exceptions unless the operation has a documented recovery policy.

<a id="error-handling"></a>
## 12 · Error Handling

![Catch only what you can handle. Attempt conversion: Convert raw price; Known invalid input: Record the bad row and continue; Unexpected exception: Preserve the cause and fail visibly.](../../images/curriculum/01-Foundations/01-Programming/01-python/052-error-handling.png)

Catch an exception at the point where you can recover or add context. Catching a conversion `ValueError` can quarantine a malformed row, while a broad catch at the same location may hide a programming error. Preserve the original exception when raising a domain-specific failure.

<a id="exception-chaining-and-finally"></a>
### 12.1 · Exception types, chaining, else, and finally

![Exception types, chaining, else, and finally. try: Do only the operation likely to fail; except: Handle an expected exception or add context; finally: Run cleanup as the block exits.](../../images/curriculum/01-Foundations/01-Programming/01-python/053-exception-chaining-and-finally.png)

Use `else` for normal continuation after a successful try block when it keeps the exception boundary clear. Use `raise ... from exc` to preserve where a failure started. Avoid returning from `finally` because it can hide the original outcome or exception.

~~~python
def parse_area(value):
    try:
        return float(value)
    except (TypeError, ValueError) as exc:
        raise ValueError(f"invalid area: {value!r}") from exc

assert parse_area("55") == 55.0
~~~

<a id="file-io"></a>
## 13 · File IO

![Keep data format and encoding explicit. Open text: Specify UTF-8 and newline policy; Parse records: Use csv.DictReader or json.load; Write output: Choose a separate path and verify it.](../../images/curriculum/01-Foundations/01-Programming/01-python/054-file-io.png)

Specify text encoding, choose the correct parser for CSV or JSON, and stream large inputs. Use an explicit output path rather than silently overwriting the input. For CSV with Python's standard parser, opening with `newline=""` lets the parser handle line endings. [Python tutorial](https://docs.python.org/3/tutorial/)

<a id="paths-csv-and-json"></a>
### 13.1 · Path handling, CSV, JSON, and serialization

![Path handling, CSV, JSON, and serialization. Locate: Compose paths with pathlib; Parse: Use a format-aware parser; Validate: Check schema, required fields, and types.](../../images/curriculum/01-Foundations/01-Programming/01-python/055-paths-csv-and-json.png)

Use `Path` for path operations. CSV quoting can contain commas or newlines, so use a CSV parser instead of splitting on commas. JSON is interoperable but does not preserve arbitrary Python types. For Python-specific serialization, load pickle data only from a source you trust.

~~~python
import csv
from io import StringIO

data = StringIO('id,area\n7,55\n')
row = next(csv.DictReader(data))
assert row["id"] == "7" and float(row["area"]) == 55
~~~

<a id="buffering-and-streaming"></a>
### 13.2 · Buffered I/O and bounded memory

![Buffered I/O and bounded memory. Read records: Iterate over a stream instead of reading the whole file; Process a batch: Validate rows and update a small accumulator; Flush or write: Finish outputs and handle interrupted writes.](../../images/curriculum/01-Foundations/01-Programming/01-python/056-buffering-and-streaming.png)

Streaming lowers working memory when transformations only need a small state. Sorting all records or grouping all unique IDs can still require memory that grows with the data. For outputs that must be replaced together, use an appropriate temporary-file and replacement strategy and test failure behavior.

<a id="modules-packages-and-projects"></a>
## 14 · Modules, packages, and project structure

![Modules, packages, and project structure. Project: Organize code by responsibility; Module: A file with a namespace; Package: A group of importable modules; Distribution: An installable artifact with metadata.](../../images/curriculum/01-Foundations/01-Programming/01-python/057-modules-packages-and-projects.png)

A module organizes definitions. A package gives related modules a shared import path. A distribution is what a package installer handles and can expose multiple imports. Keep application logic in importable functions so your command-line entry point and tests can reuse it.

<a id="imports-and-name-main"></a>
### 14.1 · Imports, module namespaces, and the main guard

![Imports, module namespaces, and the main guard. Import: Load and execute module top-level code; Reuse: Later imports usually reuse the cached module; Run explicitly: Call main only when executed as a script.](../../images/curriculum/01-Foundations/01-Programming/01-python/058-imports-and-name-main.png)

Use explicit imports that show where names originate. Keep expensive work and side effects inside functions. A circular import can expose a partially initialized module. Moving shared definitions to a lower-level module can remove the dependency loop.

~~~python
def main():
    return "ready"

if __name__ == "__main__":
    assert main() == "ready"
~~~

<a id="virtual-environments-and-dependencies"></a>
### 14.2 · Virtual environments and dependencies

![Virtual environments and dependencies. Create environment: Isolate the project's interpreter and installed packages; Install: Use python -m pip with that interpreter; Reproduce: Record Python and dependency constraints.](../../images/curriculum/01-Foundations/01-Programming/01-python/059-virtual-environments-and-dependencies.png)

A virtual environment isolates installed packages. It does not turn dependencies into reproducible or trustworthy inputs by itself. Record the Python version, constrain dependencies appropriately, and test a fresh setup. Run `python -m pip` to target the same interpreter that runs your script.

<a id="pyproject-and-distribution"></a>
### 14.3 · pyproject.toml, wheels, and distributions

![pyproject.toml, wheels, and distributions. Describe: Record metadata, build requirements, dependencies; Build: Produce a source distribution or wheel; Test installation: Install the artifact in a new environment.](../../images/curriculum/01-Foundations/01-Programming/01-python/060-pyproject-and-distribution.png)

Use `pyproject.toml` to describe a build and project metadata. A wheel is a built distribution, while a source distribution carries sources to build from. Test the installed project, not just imports from the repository root. Re-export public names intentionally so internal changes do not break callers. [Python Packaging User Guide](https://packaging.python.org/en/latest/tutorials/packaging-projects/)

<a id="typing-and-api-contracts"></a>
## 15 · Type hints and API contracts

![Type hints and API contracts. Describe contract: Inputs, returns, and absent values; Run a checker: Catch inconsistent calls before running; Validate at boundaries: Check actual untrusted data at runtime.](../../images/curriculum/01-Foundations/01-Programming/01-python/061-typing-and-api-contracts.png)

An annotation describes what a contract expects. Python generally does not enforce annotations at runtime. Use a checker to find inconsistent uses and parse data from files, services, or users explicitly.

<a id="unions-optional-and-narrowing"></a>
### 15.1 · Unions, optional values, and narrowing

![Unions, optional values, and narrowing. Input: float or None; Check: Handle None explicitly; Narrow: Remaining value is a float for the calculation.](../../images/curriculum/01-Foundations/01-Programming/01-python/062-unions-optional-and-narrowing.png)

Use `T | None` when absence is a valid input or output, and narrow it with a real runtime check. Avoid falsely annotating external values as a precise type before parsing and avoid `Any` where it would hide an actual contract mismatch.

~~~python
def display_area(area: float | None) -> str:
    if area is None:
        return "unknown"
    return f"{area:.1f} m²"

assert display_area(None) == "unknown"
assert display_area(0.0) == "0.0 m²"
~~~

<a id="generics-and-protocols"></a>
### 15.2 · Generics, structural protocols, and interfaces

![Generics, structural protocols, and interfaces. Generic relationship: The input type controls the return type; Protocol: Describe methods callers need; Interchange: Different classes can satisfy one contract.](../../images/curriculum/01-Foundations/01-Programming/01-python/063-generics-and-protocols.png)

A type variable preserves relationships across inputs and outputs, for example returning an element of the same type as a sequence. A protocol describes operations a caller needs without forcing common inheritance. Runtime validation still matters for objects from dynamic or untyped code. [Python typing documentation](https://docs.python.org/3/library/typing.html)

~~~python
from collections.abc import Sequence
from typing import TypeVar

T = TypeVar("T")

def head(items: Sequence[T]) -> T:
    return items[0]

assert head(["x", "y"]) == "x"
~~~

<a id="testing-debugging-and-logging"></a>
## 16 · Testing, debugging, and logging

Test normal input, empty input, invalid types and boundary values. Check returned values and state changes, not only printed output. Use assertions for internal expectations, not input validation that must always run. A traceback identifies where an exception travelled; structured logs help connect a record or job to the failure. Never turn a failed computation into a believable default without an explicit rule.

![Testing, debugging, and logging. Reproduce: Find the smallest known failing input; Observe: Read the traceback and inspect state; Protect: Write a focused regression test.](../../images/curriculum/01-Foundations/01-Programming/01-python/064-testing-debugging-and-logging.png)

Tests encode the behavior you expect. Debugging finds why a run violates that expectation. Logging gives evidence from runs you cannot reproduce interactively. Keep each tool tied to a specific question.

<a id="unit-tests-and-boundaries"></a>
### 16.1 · Unit, integration, and boundary tests

![Unit, integration, and boundary tests. Risk to verify: Choose the smallest test that represents it; Unit: Check one transformation and edge cases; Integration: Check agreement between components; Contract: Check a format, schema, or API boundary.](../../images/curriculum/01-Foundations/01-Programming/01-python/065-unit-tests-and-boundaries.png)

Test empty data, missing fields, invalid input, duplicates, and limits where the problem calls for them. A unit test is cheap when logic is isolated. Add a real parser or storage integration test if the format or boundary can fail independently.

~~~python
import unittest

class TestNormalization(unittest.TestCase):
    def test_strip_and_casefold(self):
        self.assertEqual("  SOUTH ".strip().casefold(), "south")

assert unittest.defaultTestLoader.loadTestsFromTestCase(TestNormalization).countTestCases() == 1
~~~

<a id="test-doubles-and-determinism"></a>
### 16.2 · Test doubles, fixtures, and deterministic tests

![Test doubles, fixtures, and deterministic tests. Use a fixture: Create a small known set of records; Replace the boundary: Inject a fake clock or data source if useful; Check outcome: Assert results and expected failures.](../../images/curriculum/01-Foundations/01-Programming/01-python/066-test-doubles-and-determinism.png)

Use a small fixture with clear intent. A test double helps control a slow or unreliable dependency. Avoid mocking so much internal behavior that the test only restates implementation. Inject clock and random sources where reproducibility matters, and keep an integration test for the real boundary.

<a id="tracebacks-debugger-and-logging"></a>
### 16.3 · Tracebacks, debugger, and structured logging

![Tracebacks, debugger, and structured logging. Read traceback: Find the exception and first relevant caller; Inspect state: Reproduce and inspect values at the boundary; Log the event: Add identifiers, context, and severity.](../../images/curriculum/01-Foundations/01-Programming/01-python/067-tracebacks-debugger-and-logging.png)

Read the exception and the stack leading to it. Use `breakpoint()` on a small repro to inspect values. Use logging with stable fields such as record ID and event type. Avoid dumping secrets or huge payloads, and keep exceptions with enough context to diagnose them.

<a id="concurrency-and-parallelism"></a>
## 17 · Concurrency and parallelism

**Concurrency overlaps tasks; parallelism runs work at the same time.** Threads/async are often useful for waiting on I/O. Processes can help CPU work but add serialization and memory costs. Ordinary GIL-enabled CPython limits parallel Python-bytecode execution in threads; optional free-threaded builds and extension code change that picture. Async does not make a CPU-bound function faster by itself. Choose from measurements and the actual interpreter/build.

![Concurrency and parallelism. Identify the bottleneck: Waiting or computing?; Independent blocking I/O: Consider threads with bounded workers; Async-compatible I/O: Consider asyncio and a concurrency limit; CPU-bound Python work: Measure a process pool or an appropriate native path.](../../images/curriculum/01-Foundations/01-Programming/01-python/068-concurrency-and-parallelism.png)

Concurrency lets work overlap in time. Parallelism lets work actually execute at the same time. Choose after profiling. A network-heavy task and a pure Python computation need different designs, and worker overhead can outweigh either benefit for small inputs.

<a id="threads-gil-and-free-threading"></a>
### 17.1 · Threads, the GIL, and free-threaded CPython

![Threads, the GIL, and free-threaded CPython. Shared process: Threads share objects; Waiting work: One thread can run while another waits; Synchronization: Locks protect multi-step updates.](../../images/curriculum/01-Foundations/01-Programming/01-python/069-threads-gil-and-free-threading.png)

On GIL-enabled CPython, the GIL limits how much pure Python bytecode executes in parallel in one process. Threads still help overlap blocking I/O, and some native code can release the GIL. Free-threaded CPython builds can behave differently under compatible packages. Shared mutable state still needs synchronization. [CPython free-threading guide](https://docs.python.org/3/howto/free-threading-python.html)

<a id="processes-pools-and-serialization"></a>
### 17.2 · Processes, worker pools, and serialization

![Processes, worker pools, and serialization. Parent: Package independent inputs; Workers: Run in separate address spaces; Collect results: Budget for startup, serialization, and failure.](../../images/curriculum/01-Foundations/01-Programming/01-python/070-processes-pools-and-serialization.png)

Processes can use multiple cores for CPU-heavy Python jobs. They pay to start workers and pass data across process boundaries. Use picklable task inputs for a typical process pool, define worker functions where they are importable, and guard the application entry point when worker processes import it. Compare end-to-end latency with a sequential baseline.

<a id="async-await-and-event-loop"></a>
### 17.3 · Asyncio, await, and the event loop

![Asyncio, await, and the event loop. Schedule: Add cooperative tasks to the event loop; Await: Give up control while waiting on compatible I/O; Resume: Handle result, exception, or cancellation.](../../images/curriculum/01-Foundations/01-Programming/01-python/071-async-await-and-event-loop.png)

![Timeline where two tasks overlap their waits and take turns running Python on one event loop.](../../images/curriculum/01-Foundations/01-Programming/01-python/072-async-io-overlap.png)

*In this illustration both tasks take eight time units sequentially and five with overlapping waits. The CPU intervals do not overlap.*

An async function produces a coroutine. An event loop schedules tasks and can run others while one awaits nonblocking work. An ordinary blocking call still stalls the loop. Use timeouts and bounded concurrency, and arrange cleanup when a task is cancelled.

~~~python
import asyncio

async def read_one(value):
    await asyncio.sleep(0)
    return value * 2

async def collect():
    return await asyncio.gather(read_one(2), read_one(3))

assert asyncio.run(collect()) == [4, 6]
~~~

<a id="races-queues-and-cancellation"></a>
### 17.4 · Race conditions, queues, and cancellation

![Race conditions, queues, and cancellation. Many producers: Multiple tasks generate work; Bounded queue: Backpressure limits pending work; Worker cleanup: Stop, acknowledge, and release resources.](../../images/curriculum/01-Foundations/01-Programming/01-python/073-races-queues-and-cancellation.png)

A race occurs when outcomes depend on timing among tasks. Protect a shared invariant with a lock, use message passing when it clarifies ownership, and make tasks respect cancellation. A lock around one lookup does not protect a later write if the invariant needs both operations to be atomic.

<a id="performance-and-runtime-internals"></a>
## 18 · Performance and runtime internals

![Performance and runtime internals. Benchmark: Define representative inputs and success metric; Profile: Find time, memory, or I/O hot spots; Change one thing: Recheck performance and correctness.](../../images/curriculum/01-Foundations/01-Programming/01-python/074-performance-and-runtime-internals.png)

Optimize where measurements justify it. A smaller algorithmic complexity can matter more than syntax changes. Changing a loop without testing realistic inputs can make a small example faster and production unchanged.

<a id="timing-profiling-and-big-o"></a>
### 18.1 · Timing, profiling, and Big O

![Timing, profiling, and Big O. Estimate cost: Count operations as input grows; Measure: Use timeit locally or profile the larger run; Confirm: Rerun with representative sizes and inputs.](../../images/curriculum/01-Foundations/01-Programming/01-python/075-timing-profiling-and-big-o.png)

Use `timeit` for repeatable small comparisons and `cProfile` to investigate a complete Python workload. Estimate growth separately. Moving from repeated list membership tests to a set can reduce work as both inputs grow, but may consume more memory. Include setup costs if the real task pays them.

<a id="object-lifetime-gc-and-weakrefs"></a>
### 18.2 · Object lifetime, garbage collection, and weak references

![Object lifetime, garbage collection, and weak references. References: Names and containers keep objects reachable; Collection: CPython mostly counts references and also handles cycles; Cleanup: Use context managers for predictable resource release.](../../images/curriculum/01-Foundations/01-Programming/01-python/076-object-lifetime-gc-and-weakrefs.png)

Do not rely on a particular collection time for files or sockets. CPython commonly uses reference counting plus cyclic garbage collection, while other implementations may differ. Weak references let a registry or cache refer to supported objects without keeping them alive. Keep resource ownership explicit and use a context manager where cleanup matters.

<a id="bytecode-and-introspection"></a>
### 18.3 · Bytecode, introspection, and dynamic dispatch

![Bytecode, introspection, and dynamic dispatch. Inspect object: Check type, attributes, and signature; Inspect execution: Disassemble a small CPython function if needed; Keep contract stable: Avoid relying on opcode layouts for application logic.](../../images/curriculum/01-Foundations/01-Programming/01-python/077-bytecode-and-introspection.png)

Use `inspect.signature` and `help` to understand callable interfaces. CPython's `dis` module shows bytecode for diagnosis, but opcode names and layouts are implementation details. Introspection can simplify tooling. Ordinary explicit calls are easier to debug where a dynamic dispatch mechanism adds no flexibility.

<a id="caching-and-memory-profiling"></a>
### 18.4 · Caching, memory profiling, and invalidation

![Caching, memory profiling, and invalidation. Measure repeated work: Identify a deterministic, stable input; Cache with limits: Choose a key, size, and freshness rule; Recheck memory: Measure hit rate and retained objects.](../../images/curriculum/01-Foundations/01-Programming/01-python/078-caching-and-memory-profiling.png)

Memoization helps when pure computations repeat with hashable arguments. Choose bounded caches when key cardinality can grow. Persistent mutable state or dependence on time requires an explicit invalidation rule. Use `tracemalloc` snapshots for Python allocations and remember it does not track every native allocation.

~~~python
from functools import lru_cache

@lru_cache(maxsize=16)
def square(x):
    return x * x

assert square(4) == square(4) == 16
assert square.cache_info().hits == 1
~~~

<a id="metaclasses-and-class-creation"></a>
### 18.5 · Metaclasses and class creation

![Metaclasses and class creation. Class body: Build the namespace for a type; Metaclass: Construct the class object; Instances: Later calls construct instance objects.](../../images/curriculum/01-Foundations/01-Programming/01-python/079-metaclasses-and-class-creation.png)

A metaclass controls class creation. It can support frameworks that register or validate many classes, but class decorators or ordinary base classes are simpler for most application code. Use a metaclass only when a clear class-creation requirement justifies the extra lookup and debugging complexity.

<a id="standard-library-data-tools"></a>
## 19 · Standard-library tools for data work

![Standard-library tools for data work. Choose by data shape: Many jobs do not need a third-party dependency; Text and records: pathlib, csv, json, re; Time and exact quantities: datetime, zoneinfo, decimal; Repeatable tools: argparse, sqlite3, itertools.](../../images/curriculum/01-Foundations/01-Programming/01-python/080-standard-library-data-tools.png)

Start with the smallest dependency set that handles your format, accuracy, and scale. Move to NumPy or pandas when array operations or labeled tables solve a real bottleneck. Treat readers, transformations, and outputs as separate responsibilities.

<a id="dates-times-and-time-zones"></a>
### 19.1 · Dates, time zones, and aware datetimes

![Dates, time zones, and aware datetimes. Parse: Read source timestamp and offset; Normalize: Use a known zone for comparisons; Report: Convert to intended local time for display.](../../images/curriculum/01-Foundations/01-Programming/01-python/081-dates-times-and-time-zones.png)

Use aware datetimes to compare instants across time zones. A naive datetime represents a wall time without zone information. Adding a zone with `replace(tzinfo=...)` labels a time and does not convert the instant. Use `astimezone` for conversion and test daylight-saving boundaries if the dataset crosses them.

<a id="decimal-random-and-reproducibility"></a>
### 19.2 · Decimals, random generators, and reproducibility

![Decimals, random generators, and reproducibility. Choose numeric policy: Exact decimal or approximate float; Isolate randomness: Pass a seeded generator to repeat experiments; Record state: Keep versions, inputs, and assumptions.](../../images/curriculum/01-Foundations/01-Programming/01-python/082-decimal-random-and-reproducibility.png)

Use `Decimal` from strings for decimal arithmetic with explicit rounding rules. For simulation, use a local `random.Random(seed)` rather than modifying global state. A fixed seed does not reproduce software versions, data order, or parallel scheduling on its own. For secrets or authentication tokens, use `secrets` rather than the simulation generator.

~~~python
from decimal import Decimal

assert Decimal("0.1") + Decimal("0.2") == Decimal("0.3")
~~~

<a id="itertools-and-grouping"></a>
### 19.3 · Itertools and grouping sorted streams

![Itertools and grouping sorted streams. Sort or receive ordered input: Make equal grouping keys adjacent; groupby: Collect each consecutive group; Consume: Read each group before advancing if needed.](../../images/curriculum/01-Foundations/01-Programming/01-python/083-itertools-and-grouping.png)

`itertools.groupby` groups consecutive equal keys, unlike SQL grouping across the whole table. Pre-sort when that is affordable or use a dictionary accumulator when input is unordered. If a stream is already ordered, grouping can avoid retaining many groups at once.

<a id="command-line-and-local-databases"></a>
### 19.4 · Command-line tools and local databases

![Command-line tools and local databases. Parse command: Validate paths and options; Query data: Use SQLite with bound parameters; Return result: Write a defined report and exit clearly.](../../images/curriculum/01-Foundations/01-Programming/01-python/084-command-line-and-local-databases.png)

Use `argparse` for documented options and exit messages. Use `sqlite3` when you need transactional local storage or repeated queries. Bind parameters instead of composing SQL from user strings. Use transaction handling when several updates should succeed or fail together.

<a id="applied-python-capstone"></a>
## 20 · Worked walkthrough: clean and summarize listings

![Worked walkthrough: clean and summarize listings. Read: Parse records with known fields and units; Validate and transform: Keep missing values separate from real zero; Summarize and test: Report count, missing count, and mean.](../../images/curriculum/01-Foundations/01-Programming/01-python/085-applied-python-capstone.png)

Keep I/O and computation separate. A list in memory stands in for a file, so the calculation is testable by hand. For 50, missing, and 70 m² the average among observed values is 60 m². Reject malformed rows explicitly in a real pipeline. Decide whether you can skip them or must stop to fix a source problem.

~~~python
from math import isfinite

def summarize_areas(records):
    count = missing = 0
    total = 0.0
    for row in records:
        value = row.get("area")
        if value is None:
            missing += 1
            continue
        area = float(value)
        if not isfinite(area) or area <= 0:
            raise ValueError("area must be finite and positive")
        count += 1
        total += area
    return {
        "count": count,
        "missing": missing,
        "mean": total / count if count else None,
    }

rows = [{"area": 50}, {}, {"area": 70}]
assert summarize_areas(rows) == {"count": 2, "missing": 1, "mean": 60.0}
assert summarize_areas([])["mean"] is None
try:
    summarize_areas([{"area": "NaN"}])
except ValueError:
    pass
else:
    raise AssertionError("invalid area passed validation")
~~~
