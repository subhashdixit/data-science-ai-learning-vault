# NumPy

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#numpy-start)
- [02 · Follow one complete process](#numpy-worked-process)
- [03 · Reason in shapes before computing](#practice-reason-in-shapes-before-computing)
- [04 · Array Fundamentals](#array-fundamentals)
- [05 · Indexing and Slicing](#indexing-and-slicing)
- [06 · Broadcasting](#broadcasting)
- [07 · Universal Functions](#universal-functions)
- [08 · Linear Algebra Operations](#linear-algebra-operations)
- [09 · Random Number Generation](#random-number-generation)
- [10 · Performance Optimization](#performance-optimization)
- [11 · Standardize three listings without leaking the test set](#practical-case)
- [12 · Numerical Computing Foundation](#numpy-numerical-computing-foundation)
- [13 · CREATING ARRAYS](#numpy-creating-arrays)
    - [13.1 · Array Creation Methods](#numpy-array-creation-methods)
    - [13.2 · Common Array Types](#numpy-common-array-types)
- [14 · RESHAPING ARRAYS](#numpy-reshaping-arrays)
    - [14.1 · Reshape Concept](#numpy-reshape-concept)
    - [14.2 · Common Reshaping Operations](#numpy-common-reshaping-operations)
    - [14.3 · Transpose](#numpy-transpose)
- [15 · AGGREGATIONS](#numpy-aggregations)
    - [15.1 · Common Aggregations](#numpy-common-aggregations)
    - [15.2 · Axis Parameter](#numpy-axis-parameter)
    - [15.3 · Axis Visualization](#numpy-axis-visualization)

<a id="numpy-start"></a>
## 01 · Start here

**NumPy is a Python library for numerical arrays and operations on them.** An `ndarray` stores values with a shape and data type. Start by asking what every axis represents.

| Term | Simple meaning | Example |
|---|---|---|
| Shape | Length of each axis | `(3, 2)` means 3 records and 2 features |
| `ndim` | Number of axes | A matrix has 2 |
| `dtype` | Storage/value type | `float64`, `int64`, `bool` |
| Axis | Dimension operated over | `mean(axis=0)` leaves one mean per feature |
| Vectorization | Array-level expression instead of a Python loop | `amounts * 1.05` |
| Broadcasting | Match compatible dimensions without explicitly repeating the smaller input | `(3,2) - (2,)` |

Read the axes before the formula. `*` is elementwise multiplication; `@` is matrix multiplication. An array of numeric strings is not automatically a numeric array. Fixed-width integers can overflow; floating-point arithmetic is approximate.

Primary references: [broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html), [views and copies](https://numpy.org/doc/stable/user/basics.copies.html).


<a id="numpy-worked-process"></a>
## 02 · Follow one complete process

Three shops report two numeric features. We want a separate mean and scale for each column, then reuse them on later shops.

![Subtracting two column means broadcasts across three records](../../images/curriculum/01-Foundations/02-NumPy/001-numpy-broadcast-column-means.png)

```python
import numpy as np

train = np.array([[10., 100.], [20., 200.], [30., 300.]])
mean = train.mean(axis=0)
scale = train.std(axis=0, ddof=0)
assert np.all(scale > 0)
centered = train - mean
scaled = centered / scale
new_shop = np.array([[40., 400.]])
new_scaled = (new_shop - mean) / scale
assert mean.tolist() == [20., 200.]
assert centered.tolist() == [[-10., -100.], [0., 0.], [10., 100.]]
assert np.allclose(new_scaled, [[2.449489743, 2.449489743]])
```

| Decision | Reason |
|---|---|
| `axis=0` | Reduce records; retain two feature statistics |
| Shape `(2,)` for the mean | Match the last dimension of `(3,2)` |
| `ddof=0` | Use training population-variance convention here; sample SD uses another divisor |
| Fit only on training | New data must not change the learned preparation |
| Check scale > 0 | Constant columns need explicit handling |

For broadcasting, align shapes from the right. Each corresponding dimension must be equal or one of them must be 1. A valid broadcast can still be the wrong calculation; `(3,1)` centers rows, not features.

![A basic slice may share the original array buffer; copying creates independent values](../../images/curriculum/01-Foundations/02-NumPy/002-numpy-view-copy.png)

Basic slicing usually returns a view. Advanced integer/boolean indexing returns a copy. `reshape` can return a view or copy depending on layout; check when memory sharing matters. Use `np.shares_memory` for a concrete check rather than guessing.

```python
x = np.array([10, 20, 30])
view = x[1:]
copy = x[[1, 2]]
view[0] = 99
assert x.tolist() == [10, 99, 30]
assert copy.tolist() == [20, 30]
```

For linear systems, prefer `np.linalg.solve` or a suitable least-squares solver over forming an inverse. Use `default_rng` for an explicit random generator. A seed repeats a stream under the relevant setup; it is not proof of stable model performance.


<a id="practice-reason-in-shapes-before-computing"></a>
## 03 · Reason in shapes before computing

Broadcasting is like placing a row of labels above a table. Each label applies down its column without copying a new table.


**Inspect the array** → **Choose an axis** → **Broadcast**

For a matrix with 100 listings and 3 features, subtract a 3-element training mean. The result is still 100 × 3. A mean of shape 100 × 1 would center each listing instead of each feature.


| Situation | What to try |
| --- | --- |
| Same operation on many rows | Use vectorized array operations. |
| Rows carry named fields or mixed types | Use a table and explicit labels first. |
| Mutating a slice | Check whether it shares memory with its source. |


<a id="array-fundamentals"></a>
## 04 · Array Fundamentals

![An ndarray holds values with one dtype and an explicit shape. In a feature matrix with shape (100, 4), axis 0 indexes examples and axis 1 indexes features. Check shape and dtype before combining arrays. An integer array can overflow or truncate values that a floating dtype would retain.](../../images/curriculum/01-Foundations/01-Programming/02-NumPy/003-array-fundamentals.png)

An ndarray holds values with one dtype and an explicit shape. In a feature matrix with shape `(100, 4)`, axis 0 indexes examples and axis 1 indexes features. Check shape and dtype before combining arrays. An integer array can overflow or truncate values that a floating dtype would retain.

**💙 What is NumPy?**
NumPy (Numerical Python) is the fundamental package for scientific computing in Python. It provides the **ndarray** object - an N-dimensional array that is the foundation for numerical computing in the Python ecosystem.

**Core Philosophy:**
- Operations on entire arrays (vectorization)
- No explicit loops in user code
- Leverage CPU-level optimizations (SIMD)
- Interface to highly optimized C/Fortran libraries (BLAS, LAPACK)

**The Speed Advantage - Algorithmic Analysis**


**Benchmark: Element-wise multiplication of 1,000,000 numbers**

```
Python List (Interpreted Loop):
result = []
for x in data:
    result.append(x * 2)

Execution breakdown:
1. Python interpreter checks type of x          ~10 CPU cycles
2. Looks up __mul__ method                      ~20 cycles
3. Creates new Python int object                ~30 cycles
4. Appends (may trigger list resize)            ~15 cycles
Total per element: ~75 cycles × 1,000,000 = 75M cycles
Time: ~75 milliseconds (at 1GHz)

NumPy Array (Vectorized):
result = data * 2

Execution breakdown:
1. Type check once for entire array             ~10 cycles
2. Allocate result array once                   ~100 cycles
3. Call optimized C loop (SIMD):
   - Process 4-8 numbers per instruction       ~2 cycles/element
   - No Python overhead
Total: ~2M cycles
Time: ~2 milliseconds

Speedup: 75ms / 2ms = 37.5x faster!

For n elements:
Python List: O(n) with large constant (75 cycles/element)
NumPy Array: O(n) with tiny constant (2 cycles/element)
```

**Why Different Constant Factors Matter:**
```
Dataset Size     Python List    NumPy Array    Speedup
───────────────────────────────────────────────────────
1,000           75 µs          2 µs           37x
10,000          750 µs         20 µs          37x
100,000         7.5 ms         200 µs         37x
1,000,000       75 ms          2 ms           37x
10,000,000      750 ms         20 ms          37x

Pattern: Speedup constant, but absolute time scales linearly
Critical for big data: 10M elements = 750ms vs 20ms
```

**Why So Fast? - Low-Level Architecture**


```mermaid
graph TD
    A[NumPy Speed Sources] --> B[Contiguous Memory]
    A --> C[C Implementation]
    A --> D[SIMD Vectorization]
    A --> E[Type Homogeneity]
    A --> F[Cache Efficiency]
    
    B --> B1[Sequential access<br/>CPU prefetcher works<br/>No pointer chasing]
    C --> C1[No interpreter overhead<br/>Direct machine code<br/>Compiler optimizations]
    D --> D1[Process 4-8 elements<br/>Single instruction<br/>AVX/SSE instructions]
    E --> E1[No type checking<br/>Fixed element size<br/>Predictable layout]
    F --> F1[Spatial locality<br/>Temporal locality<br/>Fewer cache misses]
```

**1. Contiguous Memory Layout**

```
Python List Memory (Scattered):
List Object → [ptr1, ptr2, ptr3, ptr4, ptr5]
               ↓     ↓     ↓     ↓     ↓
            [obj1][obj2][obj3][obj4][obj5]  (scattered in heap)

Memory addresses: 0x1000, 0x2500, 0x1800, 0x3100, 0x2200
Problem: Cache misses, no prefetching, pointer dereferencing

NumPy Array Memory (Contiguous):
Array Object → [1, 2, 3, 4, 5] (all together in one block)

Memory addresses: 0x1000, 0x1004, 0x1008, 0x100C, 0x1010
Benefit: Sequential access, CPU can prefetch, cache-friendly

Cache Line (64 bytes):
Can fit 16 int32 values in one cache line
→ Access 1 element, get 15 neighbors for free!
```

**2. SIMD (Single Instruction Multiple Data)**

```
Traditional Scalar Processing:
Instruction: ADD R1, R2      # Add one number
Repeated 8 times for 8 numbers

SIMD Vectorized Processing (AVX2):
Instruction: VADDPS YMM1, YMM2   # Add 8 floats at once!
One instruction, 8 operations

Example: a = [1, 2, 3, 4, 5, 6, 7, 8]
         b = [1, 1, 1, 1, 1, 1, 1, 1]
         c = a + b

Scalar (8 instructions):
c[0] = a[0] + b[0]
c[1] = a[1] + b[1]
...
c[7] = a[7] + b[7]

SIMD (1 instruction):
c[0:7] = VADDPS(a[0:7], b[0:7])

Hardware Support:
- SSE (128-bit): 4 floats or 2 doubles
- AVX (256-bit): 8 floats or 4 doubles  
- AVX-512 (512-bit): 16 floats or 8 doubles

NumPy automatically uses these when available!
```

**3. Type Homogeneity Benefits**

```
Python List (Heterogeneous):
for x in lst:
    result = x * 2
    
At each iteration:
1. Check: Is x an int? float? str? object?
2. Look up __mul__ method for that type
3. Boxing/unboxing between Python objects
4. Dynamic memory allocation

NumPy Array (Homogeneous):
result = arr * 2

Once, before loop:
1. Check: dtype is int32
2. Load optimized int32 multiply function
3. No boxing/unboxing needed
4. Memory layout known in advance

Overhead removed from inner loop!
```

**4. CPU Cache Hierarchy Impact**

```
Memory Hierarchy (Typical Modern CPU):
┌──────────────────────────────────────────┐
│ L1 Cache: 32KB, 4 cycles,  ~100% hit    │
│ L2 Cache: 256KB, 12 cycles, ~95% hit    │
│ L3 Cache: 8MB, 40 cycles,   ~80% hit    │
│ RAM: 16GB, 200 cycles,      cache miss  │
└──────────────────────────────────────────┘

NumPy Array Access Pattern:
arr[0], arr[1], arr[2], ... (sequential)
→ CPU prefetcher loads entire cache line
→ Next accesses hit L1 cache (4 cycles)

Python List Access Pattern:  
lst[0] → follow pointer → scattered memory
lst[1] → follow pointer → different location
→ Each access might miss cache (200 cycles)

Cache Miss Ratio:
NumPy: ~1% (sequential access)
List: ~30% (random access)

Time difference: 
4 cycles vs 200 cycles = 50x slower per element!
```

**💡 Real-World Impact**
```
Task: Multiply 1 million numbers by 2

Python List:  ~80 milliseconds
NumPy Array:  ~1 millisecond

For large datasets (millions of rows):
- Python: Minutes to hours
- NumPy: Seconds

This is why ALL data science libraries use NumPy!
```

---

**💙 Fundamental Differences**

**Visual Comparison**


```
Python List (Heterogeneous):
[1, "hello", 3.14, True, [1,2,3]]
↓  ↓       ↓     ↓     ↓
Different types, scattered in memory

NumPy Array (Homogeneous):
[1, 2, 3, 4, 5]
All same type, contiguous memory
Like a C array - FAST!
```

**Memory Layout**


```mermaid
graph TD
    A[Memory Storage] --> B[Python List]
    A --> C[NumPy Array]
    
    B --> D[Stores pointers<br/>Data scattered<br/>More memory<br/>Slower access]
    C --> E[Stores actual data<br/>Contiguous block<br/>Less memory<br/>Fast access]
    
    style C fill:#c8e6c9
    style E fill:#c8e6c9
```

**Comparison Table**


| Feature | Python List | NumPy Array |
|---------|-------------|-------------|
| **Data Types** | Mixed (heterogeneous) | Same (homogeneous) |
| **Memory** | More (pointers) | Less (compact) |
| **Speed** | Slow (Python loops) | Fast (C operations) |
| **Operations** | Limited | Rich (vectorized) |
| **Size** | Dynamic | Fixed (or reshapeable) |
| **Use Case** | General purpose | Numerical computing |
| **Dimensions** | 1D only | Multi-dimensional |

**⚠️ Common Misconception**
```
❌ WRONG: "Lists are more flexible, so better"
✅ RIGHT: "Arrays are specialized for numbers, MUCH faster"

Use Lists for: Mixed data, small datasets, general Python
Use Arrays for: Numbers, large datasets, math operations
```

---


<a id="indexing-and-slicing"></a>
## 05 · Indexing and Slicing

![Use X〔:10, 0〕 to select the first ten rows of the first feature. Basic slices share the original storage, while integer-array or Boolean indexing returns a copy when reading. Use .copy() before mutating a slice if the original must stay intact. NumPy indexing guide](../../images/curriculum/01-Foundations/01-Programming/02-NumPy/004-indexing-and-slicing.png)

Use `X[:10, 0]` to select the first ten rows of the first feature. Basic slices share the original storage, while integer-array or Boolean indexing returns a copy when reading. Use `.copy()` before mutating a slice if the original must stay intact. [NumPy indexing guide](https://numpy.org/doc/stable/user/basics.indexing.html)

With a = np.array([10, 20, 30, 40]), basic indexing a[1:3] returns a view. Assign view[0] = 99 and a now contains 99 in position 1. Reading a[[1, 2]] returns a copy, so changing that returned object leaves a alone. An indexed assignment such as a[[1, 2]] = 0 still writes into a. Distinguish the read and assignment forms when debugging a mutation.

**💙 Accessing Array Elements**

**1D Array Indexing**


```
Array: [10, 20, 30, 40, 50]
Index:  0   1   2   3   4

Forward indexing:
arr[0] → 10 (first)
arr[2] → 30 (third)

Backward indexing:
arr[-1] → 50 (last)
arr[-2] → 40 (second to last)
```

**2D Array Indexing**


```
Array:
[[1, 2, 3],
 [4, 5, 6],
 [7, 8, 9]]

Access:
arr[0, 0] → 1 (row 0, col 0)
arr[1, 2] → 6 (row 1, col 2)
arr[-1, -1] → 9 (last row, last col)

Think: arr[row, column]
```

**Slicing Syntax**


```mermaid
graph LR
    A[array start:stop:step] --> B[start]
    A --> C[stop]
    A --> D[step]
    
    B --> E[Include from here<br/>Default: 0]
    C --> F[Exclude this index<br/>Default: end]
    D --> G[Step size<br/>Default: 1]
    
    style A fill:#bbdefb
```

**Slicing Examples**


```
Array: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

arr[2:7]    → [2, 3, 4, 5, 6]
arr[:5]     → [0, 1, 2, 3, 4]  (first 5)
arr[5:]     → [5, 6, 7, 8, 9]  (from 5 to end)
arr[::2]    → [0, 2, 4, 6, 8]  (every 2nd)
arr[::-1]   → [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]  (reverse!)
```

**Boolean Indexing**


```
Array: [10, 25, 30, 15, 40]

Condition: arr > 20

Boolean mask: [False, True, True, False, True]

Result: arr[arr > 20] → [25, 30, 40]

This is POWERFUL for filtering!
```

**⭐ Real-World Example**
```
Student scores: [45, 78, 92, 55, 88, 61, 95]

Pass (≥60): scores[scores >= 60]
Result: [78, 92, 88, 61, 95]

Excellent (≥90): scores[scores >= 90]
Result: [92, 95]

This is how data filtering works in Pandas!
```

---


<a id="broadcasting"></a>
## 06 · Broadcasting

![Inputs. Listing features 〔〔20, 100〕, 〔40, 140〕, 〔60, 180〕〕 have shape (3, 2). Subtract the feature means 〔40, 140〕 with shape (2,). Align right. Read (2,) as (1, 2). Match the last dimension 2; extend the leading size 1 over all three rows. Compute. The result is 〔〔−20, −40〕, 〔0, 0〕, 〔20, 40〕〕, shape (3, 2). A column of per-row offsets instead needs shape (3, 1).](../../images/curriculum/01-Foundations/01-Programming/02-NumPy/005-broadcasting.png)

<details class="note-animation">

![Animated progression. Shapes (3, 2) and (2,). Read trailing axes first. Align the vector as (1, 2). Compatible dimensions. Both trailing dimensions are 2. Leading dimensions 3 and 1 are compatible. Shape (3, 2). Apply 〔40, 140〕 to each row; standardize with the training feature statistics.](../../images/curriculum/01-Foundations/01-Programming/02-NumPy/006-broadcasting-animation.gif)


NumPy compares dimensions from the right. Aligned axes must match or one axis must have size 1. Subtracting a `(4,)` vector from a `(100, 4)` feature matrix subtracts each feature's mean from every example. For a separate offset per row, shape that offset as `(100, 1)`. [NumPy broadcasting guide](https://numpy.org/doc/stable/user/basics.broadcasting.html)

The compatibility check is right-to-left: (3, 2) with (2,) reads as (3, 2) with (1, 2). The trailing 2 matches and the singleton 1 extends over three rows. If you intended one offset per row, reshape (3,) to (3, 1). A square matrix can hide mistakes because both axes have the same length. Test on a non-square fixture such as [[20, 100], [40, 140], [60, 180]] and check the two output columns separately.

**⚠️ MOST IMPORTANT NUMPY CONCEPT FOR INTERVIEWS!**

**💙 What is Broadcasting?**
Broadcasting allows operations on arrays of different shapes WITHOUT explicit loops or copies.

**Simple Broadcasting**


```
Scalar with Array:
5 + [1, 2, 3] = [6, 7, 8]

Visually:
    5           [5, 5, 5]
    +      →    +
[1, 2, 3]      [1, 2, 3]
    =              =
[6, 7, 8]      [6, 7, 8]

5 is "broadcast" to match array shape
```

**Broadcasting Rules**


```mermaid
graph TD
    A[Can Arrays<br/>Broadcast?] --> B{Dimensions equal<br/>from right?}
    B -->|Yes| C{Each dimension<br/>equal or 1?}
    B -->|No| D[Prepend 1s<br/>to smaller shape]
    C -->|Yes| E[✓ Can Broadcast!]
    C -->|No| F[✗ Cannot Broadcast]
    D --> C
    
    style E fill:#c8e6c9
    style F fill:#ffcdd2
```

**Broadcasting Examples**


```
Example 1: Vector + Scalar
(3,) + () → Compatible
[1, 2, 3] + 5 = [6, 7, 8]

Example 2: Matrix + Vector
(3, 3) + (3,) → Compatible
[[1, 2, 3],     [10, 20, 30]
 [4, 5, 6]]  +  [10, 20, 30]  (broadcast to 3 rows)
 [7, 8, 9]]     [10, 20, 30]
=
[[11, 22, 33],
 [14, 25, 36],
 [17, 28, 39]]

Example 3: Incompatible
(3, 3) + (2,) → ERROR!
Cannot broadcast (3,) and (2,)
```

**Broadcasting Visualization**


```
(3, 1) + (1, 4) = (3, 4)

[[1],      [[10, 20, 30, 40]]
 [2],   +
 [3]]

Broadcast to:
[[1, 1, 1, 1],      [[10, 20, 30, 40],
 [2, 2, 2, 2],   +   [10, 20, 30, 40],
 [3, 3, 3, 3]]       [10, 20, 30, 40]]

Result:
[[11, 21, 31, 41],
 [12, 22, 32, 42],
 [13, 23, 33, 43]]
```

**💡 Real-World Use Case**
```
Image Processing:

Image: (1920, 1080, 3)  # Height × Width × RGB
Brightness: [1.2, 1.1, 1.0]  # Adjust each channel

Result: image * brightness
Automatically broadcasts to all pixels!

Without broadcasting: Triple nested loops
With broadcasting: Single operation (FAST!)
```

**⚠️ Common Broadcasting Mistakes**
```
❌ (3, 4) + (4, 3)  → ERROR (shapes don't align)
✅ (3, 4) + (1, 4)  → OK (broadcasts to 3×4)
✅ (3, 4) + (3, 1)  → OK (broadcasts to 3×4)

Remember: Dimensions must match from RIGHT to LEFT
```

---


<a id="universal-functions"></a>
## 07 · Universal Functions

**A ufunc applies a defined operation across array values.** Examples: `np.add`, `np.sqrt`, `np.exp`. Use `where`/masks deliberately; `np.where` evaluates its argument expressions before selecting, so it does not automatically prevent divide-by-zero in an already evaluated expression. Handle NaN with a defined missingness policy rather than treating it as zero.

![Ufuncs such as np.sqrt and np.maximum apply an operation element by element in compiled code. A reduction such as np.add.reduce(X, axis=0) sums down the rows. State the axis explicitly when an all-elements total would silently produce a plausible but wrong answer.](../../images/curriculum/01-Foundations/01-Programming/02-NumPy/007-universal-functions.png)

Ufuncs such as `np.sqrt` and `np.maximum` apply an operation element by element in compiled code. A reduction such as `np.add.reduce(X, axis=0)` sums down the rows. State the axis explicitly when an all-elements total would silently produce a plausible but wrong answer.

**💙 No Loops Needed!**

**Loop vs Vectorization**


```
Task: Add two arrays element-wise

Python Loop Way (SLOW):
result = []
for i in range(len(a)):
    result.append(a[i] + b[i])

NumPy Vectorized Way (FAST):
result = a + b

100x faster, 10x cleaner!
```

**Vectorization Benefits**


```mermaid
graph TD
    A[Vectorization] --> B[Speed]
    A --> C[Readability]
    A --> D[Memory]
    A --> E[Optimization]
    
    B --> F[50-100x faster<br/>No Python loops]
    C --> G[Cleaner code<br/>More intuitive]
    D --> H[Less memory<br/>No intermediates]
    E --> I[Compiler optimizes<br/>SIMD, parallelism]
    
    style A fill:#ffd700
```

**Common Vectorized Operations**


**✅ Always Use Vectorization**

```
Element-wise operations:
a + b, a - b, a * b, a / b
a ** 2, np.sqrt(a), np.exp(a)

Comparisons:
a > 5, a == b, a != 0

Boolean operations:
(a > 5) & (b < 10)
(a == 0) | (b == 0)

Aggregations:
a.sum(), a.mean(), a.max(), a.min()
a.std(), a.var()
```

---


<a id="linear-algebra-operations"></a>
## 08 · Linear Algebra Operations

![Use X @ w for matrix multiplication and X * w for broadcast elementwise multiplication. With an (n, d) matrix and a (d,) weight vector, X @ w produces one prediction per example. Solve systems directly with np.linalg.solve when applicable instead of constructing an inverse.](../../images/curriculum/01-Foundations/01-Programming/02-NumPy/008-linear-algebra-operations.png)

Use `X @ w` for matrix multiplication and `X * w` for broadcast elementwise multiplication. With an `(n, d)` matrix and a `(d,)` weight vector, `X @ w` produces one prediction per example. Solve systems directly with `np.linalg.solve` when applicable instead of constructing an inverse.

**Worked process — Array multiplication has a specific axis calculation**

![Array multiplication has a specific axis calculation. X=((1,2),(3,4)); w=(10,1). X@w=(1×10+2×1,3×10+4×1)=(12,34). X*w=((10,2),(30,4)). Matrix prediction has shape (2,). Elementwise multiplication has shape (2,2), and summing its last axis reproduces X@w here.](../../images/curriculum/01-Foundations/01-Programming/02-NumPy/012-linear-algebra-operations-worked-calculation.png)

X=[[1,2],[3,4]]; w=[10,1].

For matrix multiplication, each output row is the sum of elementwise products between that row and the weight vector. Broadcasting multiplication instead keeps the elementwise products.

X@w=[1×10+2×1,3×10+4×1]=[12,34]. X*w=[[10,2],[30,4]].

Matrix prediction has shape (2,). Elementwise multiplication has shape (2,2), and summing its last axis reproduces X@w here.

**When this helps.** Write the expected axes and shape before choosing an operator.

**Check before applying.** Accidentally mixing row and column vectors can produce a larger broadcast matrix with plausible values.

**💙 Matrix Operations**

**Dot Product**


```
Vector Dot Product:
[1, 2, 3] · [4, 5, 6]
= (1×4) + (2×5) + (3×6)
= 4 + 10 + 18
= 32

Measures: Similarity, projection
Use in ML: Neural networks, similarity scores
```

**Matrix Multiplication**


```
Matrix A (2×3):        Matrix B (3×2):
[[1, 2, 3],           [[7, 8],
 [4, 5, 6]]            [9, 10],
                       [11, 12]]

A @ B = (2×2):
[[1×7+2×9+3×11   1×8+2×10+3×12],
 [4×7+5×9+6×11   4×8+5×10+6×12]]

= [[58, 64],
   [139, 154]]

Rule: (m, n) @ (n, p) = (m, p)
Inner dimensions must match!
```

**Matrix Operations for ML**


```mermaid
graph TD
    A[Linear Algebra<br/>in ML] --> B[Forward Pass]
    A --> C[Backpropagation]
    A --> D[PCA]
    A --> E[Transformations]
    
    B --> F[X @ W<br/>Matrix multiplication]
    C --> G[Gradient computation<br/>Chain rule]
    D --> H[Eigenvalues<br/>Dimensionality reduction]
    E --> I[Rotate, scale<br/>Data augmentation]
    
    style A fill:#ffd700
```

**Key Linear Algebra Operations**


```
Transpose: A.T
Swap rows ↔ columns

Inverse: np.linalg.inv(A)
A @ A_inv = Identity
Use: Solving equations

Determinant: np.linalg.det(A)
Measures: Volume scaling
Use: Check if invertible

Eigenvalues: np.linalg.eig(A)
Use: PCA, understanding transformations
```

**⭐ Neural Network Example**
```
Input layer: (batch_size, 784)  # MNIST images
Weights: (784, 128)              # Hidden layer

Forward pass:
hidden = input @ weights          # Matrix multiplication!
Result: (batch_size, 128)

This is NumPy in action!
All deep learning frameworks use this.
```

---


<a id="random-number-generation"></a>
## 09 · Random Number Generation

![Build a generator with rng = np.random.default_rng(42) and pass it explicitly. A seed makes a sequence repeatable within the intended setup. Use separately controlled random streams for split generation and training if changing training code would otherwise also change the split.](../../images/curriculum/01-Foundations/01-Programming/02-NumPy/009-random-number-generation.png)

Build a generator with `rng = np.random.default_rng(42)` and pass it explicitly. A seed makes a sequence repeatable within the intended setup. Use separately controlled random streams for split generation and training if changing training code would otherwise also change the split.


<a id="performance-optimization"></a>
## 10 · Performance Optimization

First check correctness and peak memory. Vectorization can create large temporary arrays; broadcasting avoids some copies but does not make the output free. Strides describe memory steps along axes. Contiguous layouts can help some operations; copying to obtain one also costs time and memory. `np.vectorize` is mainly a convenience wrapper, not a promise of compiled-loop performance.

![Profile the real pipeline and replace proven Python-loop bottlenecks with array operations. Inspect temporary allocations as well as runtime. Broadcasting a pairwise difference into shape (n, n, d) can exhaust memory even when the expression is short. Batch, use appropriate dtypes, or use specialized routines.](../../images/curriculum/01-Foundations/01-Programming/02-NumPy/010-performance-optimization.png)

Profile the real pipeline and replace proven Python-loop bottlenecks with array operations. Inspect temporary allocations as well as runtime. Broadcasting a pairwise difference into shape `(n, n, d)` can exhaust memory even when the expression is short. Batch, use appropriate dtypes, or use specialized routines.


<a id="practical-case"></a>
## 11 · Standardize three listings without leaking the test set

![Situation. Take a training matrix with rows 〔30, 100〕, 〔40, 140〕, and 〔50, 180〕 for floor area and rent. Mean along axis 0 is 〔40, 140〕. Population standard deviation across these three rows is roughly 〔8.16, 32.66〕. Reason through it. Subtract the shape-(2,) mean and divide by the shape-(2,) scale. The first training row becomes approximately 〔-1.225, -1.225〕. Apply the same arrays to held-out rows. A held-out 〔60, 220〕 becomes approximately 〔2.45, 2.45〕. A new mean computed from held-out values would erase the shift you are trying to detect. Verify. For a constant training feature, agree on a policy such as replacing zero scale with one. Assert the output shape, finite outputs, and the expected dtype. Float32 halves element storage versus float64, though reductions can lose precision.](../../images/curriculum/01-Foundations/01-Programming/02-NumPy/011-practical-case.png)

Take a training matrix with rows [30, 100], [40, 140], and [50, 180] for floor area and rent. Mean along axis 0 is [40, 140]. Population standard deviation across these three rows is roughly [8.16, 32.66].

Subtract the shape-(2,) mean and divide by the shape-(2,) scale. The first training row becomes approximately [-1.225, -1.225]. Apply the same arrays to held-out rows. A held-out [60, 220] becomes approximately [2.45, 2.45]. A new mean computed from held-out values would erase the shift you are trying to detect.

For a constant training feature, agree on a policy such as replacing zero scale with one. Assert the output shape, finite outputs, and the expected dtype. Float32 halves element storage versus float64, though reductions can lose precision.


<a id="numpy-numerical-computing-foundation"></a>
## 12 · Numerical Computing Foundation

**⭐ THE BACKBONE OF DATA SCIENCE!**
NumPy powers everything: Pandas, Scikit-learn, TensorFlow, PyTorch - they ALL use NumPy!

**Time to Complete:** 1-2 weeks  
**Difficulty:** ⭐⭐ Beginner-Friendly  
**Interview Weight:** ⭐⭐⭐⭐ VERY HIGH!

---


<a id="numpy-creating-arrays"></a>
## 13 · CREATING ARRAYS

**💙 Array Dimensions**

```
1D Array (Vector):
[1, 2, 3, 4, 5]

2D Array (Matrix):
[[1, 2, 3],
 [4, 5, 6]]

3D Array (Tensor):
[[[1, 2],
  [3, 4]],
 [[5, 6],
  [7, 8]]]

Think: 1D = list, 2D = table, 3D = cube
```


<a id="numpy-array-creation-methods"></a>
### 13.1 · Array Creation Methods

```mermaid
graph TD
    A[Create Arrays] --> B[From Data]
    A --> C[Special Arrays]
    A --> D[Sequences]
    A --> E[Random]
    
    B --> F[From Python list<br/>From file<br/>From database]
    C --> G[Zeros<br/>Ones<br/>Identity<br/>Empty]
    D --> H[Range<br/>Linspace<br/>Logspace]
    E --> I[Uniform<br/>Normal<br/>Random int]
    
    style A fill:#bbdefb
```


<a id="numpy-common-array-types"></a>
### 13.2 · Common Array Types

**💡 Quick Reference**

```
Zeros Array:
zeros(5) → [0, 0, 0, 0, 0]
Use: Initialize arrays, placeholders

Ones Array:
ones(3) → [1, 1, 1]
Use: Masks, default values

Identity Matrix:
eye(3) → [[1, 0, 0],
          [0, 1, 0],
          [0, 0, 1]]
Use: Linear algebra, transformations

Range:
arange(0, 10, 2) → [0, 2, 4, 6, 8]
Use: Iteration indices, sequences

Linspace:
linspace(0, 1, 5) → [0, 0.25, 0.5, 0.75, 1]
Use: Plotting, even spacing needed
```

---


<a id="numpy-reshaping-arrays"></a>
## 14 · RESHAPING ARRAYS

**💙 Changing Array Dimensions**


<a id="numpy-reshape-concept"></a>
### 14.1 · Reshape Concept

```
Original: [1, 2, 3, 4, 5, 6]  (6,)

Reshape to 2×3:
[[1, 2, 3],
 [4, 5, 6]]  (2, 3)

Reshape to 3×2:
[[1, 2],
 [3, 4],
 [5, 6]]  (3, 2)

Key: Total elements must match!
6 = 2×3 = 3×2 = 1×6 = 6×1
```


<a id="numpy-common-reshaping-operations"></a>
### 14.2 · Common Reshaping Operations

```mermaid
graph TD
    A[Reshaping] --> B[reshape]
    A --> C[ravel/flatten]
    A --> D[transpose]
    A --> E[expand_dims]
    
    B --> F[Change shape<br/>reshape2, 3]
    C --> G[To 1D<br/>Flatten array]
    D --> H[Swap axes<br/>arr.T]
    E --> I[Add dimension<br/>1, 3 → 1, 3, 1]
    
    style A fill:#bbdefb
```


<a id="numpy-transpose"></a>
### 14.3 · Transpose

```
Original Matrix:        Transposed:
[[1, 2, 3],            [[1, 4],
 [4, 5, 6]]             [2, 5],
 (2, 3)                 [3, 6]]
                        (3, 2)

Rows become columns!
Columns become rows!

Critical for: Matrix multiplication, ML models
```

**💡 ML Use Case**
```
Features matrix: (1000, 50)
1000 samples, 50 features

Some algorithms need: (50, 1000)
50 features, 1000 samples

Solution: features.T (transpose)

This is VERY common in machine learning!
```

---


<a id="numpy-aggregations"></a>
## 15 · AGGREGATIONS

**💙 Summary Statistics**


<a id="numpy-common-aggregations"></a>
### 15.1 · Common Aggregations

```
Array: [10, 20, 30, 40, 50]

sum()    → 150  (total)
mean()   → 30   (average)
median() → 30   (middle value)
std()    → 14.14 (standard deviation)
var()    → 200  (variance)
min()    → 10   (smallest)
max()    → 50   (largest)
argmin() → 0    (index of min)
argmax() → 4    (index of max)
```


<a id="numpy-axis-parameter"></a>
### 15.2 · Axis Parameter

```
2D Array:
[[1, 2, 3],
 [4, 5, 6]]

axis=0 (down columns):
sum(axis=0) → [5, 7, 9]
(1+4, 2+5, 3+6)

axis=1 (across rows):
sum(axis=1) → [6, 15]
(1+2+3, 4+5+6)

axis=None (all):
sum() → 21
```


<a id="numpy-axis-visualization"></a>
### 15.3 · Axis Visualization

```mermaid
graph LR
    A[2D Array] --> B[axis=0<br/>↓ Down]
    A --> C[axis=1<br/>→ Across]
    A --> D[axis=None<br/>All elements]
    
    B --> E[Collapse rows<br/>Result: 1D]
    C --> F[Collapse columns<br/>Result: 1D]
    D --> G[Single value<br/>Result: scalar]
    
    style A fill:#bbdefb
```

**⭐ Real-World Example**
```
Sales data: (365 days, 10 products)

Daily total sales:
sales.sum(axis=1) → (365,)

Product total sales:
sales.sum(axis=0) → (10,)

Grand total:
sales.sum() → single number
```

---
