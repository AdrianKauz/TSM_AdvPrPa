# Topic 1: Overview
## 1.1 Programming Paradigms
-	_"A programming paradigm is a way to conceptualize and structure the implementation of a computer program"_
-	**A paradigm is not a feature.** Is more a **style**, how to model problems and organizing code. **It shapes your way** to write a solution for a problem.
-	Programming languages can be classified as supporting one or more paradigms, e.g.:
-	Imperative/procedural, object-oriented, functional or declarative/logic.
-	Some languages are built around a single paradigm, like **Prolog** for logic programming or **Haskell** for functional programming
-	Many others are multiparadigm and allow several styles side by side, e.g. Kotlin, Python, C#, which are combining imperative, object-oriented and functional features.

<br>

## 1.2 AI and Programming Languages
> _Are programming languages still relevant in the age of AI?_

**YES!**

Programming languages remain relevant in the age of AI because we still need a precise way to specify what a program should do. Natural language, even when structured in Markdown, has no formally defined semantics and is therefore ambiguous.
For example, _"student records must be sorted"_ leaves open the sort key, the direction, and the tie-breaking, whereas `ORDER BY grade DESC, lastname ASC` states the intended behaviour exactly.

<br>

## 1.3 Imperative programming
-	_"impera"_ = _"to command"_
-	A program is defined by a sequence of commands that **change** a program’s **state**.
-	Theoretical foundation: Turing machine.
-	Programs explicitly describe the control flow.
-	Concept:
•	Variables (memory locations)
•	Assignment: Change stored value over time
•	Control flow: goto or conditional jumps
-	Introduces **time** into the model by creating a temporal order between the evolving state.
-	Challenging to debug and to reason about. The state changes over time, side-effects have to be considered.
-	Models the working of early computers.
-	CPUs are imperative.

<br>

## 1.4 Challenging to reason about
What’s the intention of the following program?
```cpp
a = 1
b = 2
c = b
b = a
a = c
```
-	It swaps the variables, but it’s not easy to read.
-	"=" The equality character has another meaning than in maths, because you can change the variable.
-	In math the content of a variable stays, once it was assigned (immutable).

<br>

## 1.5 Assembly Language
> _"A programming language is low level when its programs require attention to the irrelevant."_<br>
> <small>(Alan Perils)</small>

-	**Low-Level** programming language
-	Strong correspondence between
    - Instructions in the language
    - Architecture’s machine code instructions
-	Typically, 1:1 statement per machine instruction
-	Use of mnemonics instead of machine codes
-	Pros:
    -	Full control over hardware and very fast
-	Cons:
    - Hard to write / read & change
    - not portable across different architectures (x86, x64, ARM, etc.)
    - no memory safety
Assembler: Translates assembly mnemonics into machine code (1:1, no optimization)

### Example
ARM64 (AArch64) Assembly
```asm
.global _start
.align 2

_start:
mov x0, #0
mov x1, #10

loop:
add x0, x0, x1
sub x1, x1, #1
cmp x1, #0

exit:
mov x16, #1
svc #0x80

```

<br>

## 1.6 Procedural Programming
- Organize code in **procedures**, also called as **functions** or **subroutines**
    - Names
    - Parameter types
    - Return type
- **Control flow** within and between procedures is expressed through control structures
    - if / then / else
    - while / for
- Example languages:  Pascal, C, Fortran

### Example
pascal
```pascal
program SumNumbers;

function Sum(n: integer): integer;
var
  i, total: integer;
begin
  total := 0;
  i := n;
  while i > 0 do
  begin
    total := total + i;
    i := i - 1;
  end;
  Sum := total;
end;

var
  res: integer;
begin
  res := Sum(10);
  writeln('Sum: ', res);
end.
```

<br>

## 1.7 Object-Oriented Programming
> _"I thought of objects being like biological cells and/or individual computers on a network, only able to communicate with messages."_  
> <small>(Alan Key)</small>

- Organize **data** together with **code**
    - Objects with fields/attributes and methods
- Support for abstraction and modularization
    - Abstract data types, Information hiding
- Concepts:
    - Objects and messages (receiver)
    - Classes as a blueprint for objects and prototypes
    - Polymorphism, dynamic dispatch
    - Inheritancee for code reuse
- **Imperative in its core**
- Example languages: Simula, Smalltalk, Java, C#, C++

### Example
Kotlin
```kotlin
class Dog(val name: String) {
    fun bark() {
        println("$name says: Woof!")
    }
}

class Person {
    fun pet(dog: Dog) {
        println("Petting ${dog.name}...")
        dog.bark()
    }
}

fun main() {
    val myDog = Dog("Rex")
    val person = Person()
    person.pet(myDog)
}
```

<br>

## 1.8 Declarative Programming
- **Express the logic of a computation without describing its control flow.**
- Describe **what** the program must accomplish in terms of the problem domain, **not how** to accomplish it.
- The language implementation figures out the best way to perform the computation.
- **Higher-level** languages, often based on theories of formal logic using deduction as computation.
- Sub paradigms:
    - Domain-specific languages
    - Logic programming
    - Functional Programming

<br>

## 1.9 Structured Query Language (SQL)
- Domain specific language to query databases
- A query defines what to find in a database, implementation decides how to retrieve the result.
- Theoretical foundation: Relational algebra

### Example
```sql
SELECT DISTINCT l.name FROM Languages l
JOIN langConcepts lc ON lc.l_id = l.id JOIN Concepts c ON c.id = lc.c_id
WHERE c.`desc` LIKE '%lambda%' ORDER BY l.name;
```

<br>

## 1.10 Logic Programming
- Prolog is short for “programming in logic”
- Theoretical foundation: First-order logic (predicate logic)

### A program consists of ...
#### ... Facts
`fact :- true`
```prolog
ancestor(pascal, java).
ancestor(java, kotlin).
ancestor(java, scala).
```
- In this case: `ancestor(pascal, java)` is a **compound term** (structure) with functor `ancestor` and arity 2, written `ancestor/2`.
- With the terminating period it is a **fact**: a clause with no body, unconditionally true.
- Reading: “pascal is an ancestor of java”. Argument order has no built-in meaning in Prolog; it is a convention you define, here `ancestor(Ancestor, Descendant)`.

#### ... Rules
`head :- body` means `head <- body` (head is true if body is true)
```prolog
influenced(A, B) :- ancestor(A, B).
% influenced(A, B) <- ancestor(A, B)

influenced(A, B) :- ancestor(A, TMP), influenced(TMP, B).
% influenced(A, B) <- ancestor(A, TMP) ∧ influenced(TMP, B)
```
The rules define `influenced/2` as the **transitive closure** of `ancestor/2`: 
-	A influenced B if A is a direct ancestor of B (clause 1, base case)…
-	…or if A is an ancestor of some TMP that (transitively) influenced B. (clause 2, recursive case)

#### ... Queries
To run a program, we ask questions about a database with a query
```prolog
?- influenced(pascal,X).
X = java ;
X = kotlin ;
X = scala.
```
`X` is **unbound** and gets bound by unification. This is the difference from assignment: **Prolog does not “return” values**, it finds variable bindings that make the goal true.
The order of solutions follows the clause order in the program (having the base case first means direct influences come before indirect ones).

<br>

## 1.11 Functional Programming
- Programming with functions (in a mathematical sense)
- Theoretical foundation: Lambda Calculus
- Concepts
  - **First class functions** (functions are values)
  - **No state -> no statements**
    - Programs are exrpessions that are evaluated to values
    - All data is immutable
    - No loops -> recursion
    - Simple equational reasoning about programs
  - Algebraic data types and pattern matching
- Example Languages:
  - F#, Haskell, Lisp, ML, OCaml, Idris

### Historical Interlude
<table>
  <thead>
    <tr>
      <th>Lambda Calculus</th>
      <th>Turing Machine</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Alonso Church <small><i>(1928 - 1929)</i></small></td>
      <td>Alan Turing <small><i>(1935 - 1937)</i></small></td>
    </tr>
    <tr>
      <td><b>A formal system</b>
        <ul>
          <li>variable binding</li>
          <li>application</li>
          <li>function abstraction</li>
          <li>substitution</li>
        </ul>
      </td>
      <td><b>An abstract machine</b>
        <ul>
          <li>manipulates symbols on a strip of tape</li>
          <li>according to a table of rules</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

> [!NOTE]
> Turing machines and the lambda calculus are equivalent in computational power: each can efficiently simulate the other.

### Lisp
- **Lisp is an acronym for (lis)t (p)rocessing**
- **Family of programming languages**
  - Best-known dialects: Common Lisp, Scheme, Racket, Clojure
- **Pioneered many ideas in computer science**
  - Tree data strutures
  - Recursion
  - Higher-order functions
  - S-expressions / Homoiconicity ex. `(+ 1 1)`
  - Garbage collectors
- Specified by John McCarthy in 1960
  - One of the founders of the discipline of artificial intelligence

> [!NOTE]
> Lisp is the second-oldest high-level programming language still in common use, after Fortran.

#### Example
```lisp
;; Define a function that squares a list of numbers
(defun square-list (numbers)
  (mapcar (lambda (x) (* x x)) numbers))

;; Call the function and print the result
(let ((my-numbers '(1 2 3 4 5)))
  (format t "Result: ~a~%" (square-list my-numbers)))
```

### Clojure - a modern Lisp
- A dialect of Lisp
- Dynamically typed
- Runs on the JVM, CLR and JS runtimes
  - **Clojure (JVM):** The original and reference implementation. Full access to Java libraries, the most mature tooling, and the best performance and stability.
  - **ClojureScript (JS):** Runs on JavaScript runtimes (browsers, Node.js, Deno/Bun). It has its own compiler and is widely used for frontend development.
  - **ClojureCLR (.NET / CLR):** The port for the Common Language Runtime (.NET). Functional and usable, but with a much smaller ecosystem, less frequent updates, and somewhat different idioms when interoperating with .NET compared to the JVM.
- Programs typically consists of mostly **functions** and **simple data structures**
- Buildin data structures:
  - `List '(1 "str" 'c')`
  - `Set #(1 "str" 'c')`
  - `Vector [1 "str" 'c']`
  - `Map {"a" 12, "b" 13}`
- Defaults to immutability, allows mutability
  - Designed for concurrency (software transactional memory)

> _"It is better to have 100 functions operate on one data structure than to have 10 functions operate on 10 data structures."_  
> <small>(Alan Perils)</small>

#### Example
```clojure
(ns advprpa (:gen-class))

;; Define a map of programming languages and their paradigms
(def languages
  { "Clojure" "Functional",
    "JavaScript" "Multi-paradigm",
    "Python" "Multi-paradigm",
    "Haskell" "Functional",
    "Java" "Object-oriented",
    "Lisp" "Functional"
  })

;; Function to find all languages with a specific paradigm
(defn find-languages [languages-map paradigm]
  (filter (fn [[lang par]] (= par paradigm)) languages-map))

(defn –main [& args]
  (println "Functional languages: "
    (map first (find-languages languages "Functional"))))
```

### Homoiconicity - Code and Data
- S-expressions (or symbolic expressions)
  - nexted list data `(a b (c d e))`
- Used as code and data!
  - Code is represented as data structure that can be manipulated

<table>
<tbody>
<tr>
<td>

```lisp
;; code
> (+ 1 1)
2
```

</td>
<td>

```lisp
;; data structure
> (quote (+ 1 1))
(+ 1 1)
```

</td>
<td>

```lisp
;; code "with detour"
> (eval (quote (+ 1 1)))
2
```

</td>
</tr>
</tbody>
</table>

- Allows for syntactic abstractions

<table>
<tbody>
<tr>
<td>

```lisp
(defmacro infix [infixed]
  (list (second infixed)
    (first infixed)
    (last infixed)))
```

</td>
<td>

```lisp
> (1 + 2)
error

> (infix (1 + 2))
3
```

</td>
</tr>
</tbody>
</table>

> _"If you give someone Fortran, he has Fortran. if you give someone Lisp, he has any language he pleases."_  
> <small>(Guy Steele)</small>

<br>

## 1.12 Concurrent Programming
- Concurrent computing is a form of computing in which several computations are executed concurrently, during overlapping time periods - instead sequentially, with one completing before the next starts.
- Often non-determinism is observable
- All programs:
  - **Strictly sequenial programs**
  - **Concurrent programms (overlapping tasks)**
    - Time-Slicing (single-core interleaving)
      - Context switching / cooperative async
    - Parallel programs (simultaneous execution)
      - Multi-core / SIMD / GPU

### Counter in Java
- Shared memory concurrency

#### Example
- 2 Threads, each performing 10 increments on a shared counter

```java
public class Counter {
  private volatile int cnt;
  public void inc() { cnt++; }
  public int getCnt() { return cnt; }
  
  public static void main(String[] args) throws Exception {
    var c = new Counter();
    var t1 = new Thread(() -> {
      for(int i = 0; i < 10; i++) c.inc();
    });
    
    var t2 = new Thread(() -> {
      for(int i = 0; i < 10; i++) c.inc();
    });
    
    t1.start(); t2.start();
    t1.join(); t2.join();
    var cnt = c.getCnt();
    System.out.println("DONE: " + cnt);
  }
}
```

#### Interleaving of Instructions
- The operation `cnt++` is not atomic but three operations
  1. Read current value of memory location `cnt` into a register
  2. Increment register value
  3. Write register to memory location `cnt`.
- Scheduler is allowed to switch context between every operation

| Thread 1 (cnt++) | | cnt | | Thread 2 (cnt++) |
| ---- | ---- | ---- | ---- | ---- |
| read `cnt` into register (0) | <- | 0 | | |
|  | | 0 | -> | read `cnt` into register (0) |
|  |  | 0 |  | register += 1 (1) |
| register += 1 (1) |  | 0 |  |  |
| write register to `cnt` (1) | -> | 1 |  |  |
|  |  | 1 | <- | write register to `cnt` (1) |

> [!CAUTION]
> The first update made by Thread 1 was overwritten by Thread 2.

### Counter in Erlang
- Message passing concurrency
- Actors...
  - ...are executing asycnhronously
  - ...have private state
  - ...communicate by excanging immutable messages

#### Example
```erlang
% runner actor
runner(_ ,0) ->
  io:format("done~n",[]);
runner(Counter, N) ->
  Counter ! increment,
  runner(Counter, N-1).

% counter actor
counter(Cnt) ->
  receive
  increment ->
    io:format("increment~n",[]),
    counter(Cnt + 1);
  {From,value} ->
    From ! Cnt,
    counter(Cnt);
  _ -> % All other messages
    counter(Cnt)
end.
start() ->
  C = spawn(example, counter, [0]),
  R1 = spawn(example, runner,[C,10]),
  R2 = spawn(example, runner,[C,10]),
  C.
```

### Counter in Promela
- Language for the specific of concurrrent processes
- Used to analyze protocols (not runtime)

#### Example
```promela
int cnt;

active proctype A() {
  int regA;
  regA = cnt;
  cnt = regA + 1
}
```

**4 States**:
1. `regA = cnt`
2. `cnt = regA + 1`
3. `}` (end)
4. `1`

> [!NOTE]  
> Every statement is atomic!

#### Interleaving
- Two processes interleaved

<table>
<tbody>
<tr>
<td>

```promela
int cnt;
```

</td>
<td>

```promela
active proctype A() {
  int regA;
  regA = cnt;
  cnt = regA + 1
}
```

</td>
<td>

```promela
active proctype B() {
  int regB;
  regB = cnt;
  cnt = regB + 1
}
```

</td>
</tr>
</tbody>
</table>

**22 States**

- Three processes interleaved

<table>
<tbody>
<tr>
<td>

```promela
int cnt;
```

</td>
<td>

```promela
active proctype A() {
  int regA;
  regA = cnt;
  cnt = regA + 1
}
```

</td>
<td>

```promela
active proctype B() {
  int regB;
  regB = cnt;
  cnt = regB + 1
}
```

</td>
<td>

```promela
active proctype C() {
  int regC;
  regC = cnt;
  cnt = regC + 1
}
```

</td>
</tr>
</tbody>
</table>

**159 States**

- Four processes interleaved

<table>
<tbody>
<tr>
<td>

```promela
int cnt;
```

</td>
<td>

```promela
active proctype A() {
  int regA;
  regA = cnt;
  cnt = regA + 1
}
```

</td>
<td>

```promela
active proctype B() {
  int regB;
  regB = cnt;
  cnt = regB + 1
}
```

</td>
<td>

```promela
active proctype C() {
  int regC;
  regC = cnt;
  cnt = regC + 1
}
```

</td>
<td>

```promela
active proctype D() {
  int regD;
  regD = cnt;
  cnt = regD + 1
}
```

</td>
</tr>
</tbody>
</table>

**1465 States**

> [!WARNING]
> Fine-grained interleaving across multiple processes can cause state-space explosion in Simple Promela Interpreter (SPIN).

- Linear temporal logic (LTL) to specify properties

| Symbol | Description |
| ----- | ----- |
| X | Next |
| <> | Eventually |
| [] | Always |

```promela
int cnt = 0;
#define N 10

active [2] proctype Thread() {
  int i = 0;
  int reg;
  do
  :: (i < N) ->
    reg = cnt;
    cnt = reg + 1;
    i = i + 1;
  :: else ->
    break;
  od
}

ltl minCntValue {
  <>([](cnt >= 3))
}
```

<br>

## 1.13 Expressiveness vs. Analysability
- The **more** that can be expressed within a language, the **less** can be said about a program written in it.

<table>
  <thead>
    <tr>
      <th>C-Language</th>
      <th>Regular expression</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <ul>
          <li>Complex constructs:
            <ul>
              <li>Pointers, dynamic memory</li>
            </ul>
          </li>
          <li>Greater flexibility for the programmer</li>
          <li>More challenging to...</li>
          <ul>
            <li>...predict program behaviour</li>
            <li>...reason about the programs</li>
          </ul>
        </ul>
      </td>
      <td>
        <ul>
          <li>Simpler constructs:
            <ul>
              <li>Patterns, Sequences</li>
            </ul>
          </li>
          <li>Less flexibility for the programmer</li>
          <li>Easier to...</li>
          <ul>
            <li>...predict behaviour</li>
            <li>...reason about pattern</li>
          </ul>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<br>

## 1.14 Types and Typesystems
- **Type: Asbatrction of values**
- **A type system is a set of rules that describe what fits together**
- **Static types are checked at compile time. Guarantees at runtime**
- **Good for:**
  - documentation
  - tooling
  - refactoring
  - optimizing compilers
- **Bad for:**
  - unpleasant surprises
  - bugs

> _"Static types are by far the most widely used program verification technique available today: millions of programmers write types (which are just partial specifications) every day, and compilers check them every time they compile the program. Types are the UML of functional programming: a design language that forms an intimate and permanent part of the program."_  
> <small>(Simon Peyton Jones)</small>

### Exampes of Different Typesystems
#### JavaScript
```javascript
1 + [] ~> "1"
```

#### Java
```java
Apple[] as = new Apple[10];
Fruit[] fr = as;
fr[0] = new Banana();
```

> [!NOTE]
> Covariance in Java applies only to **reference arrays** (`Apple[]` → `Fruit[]`). Storing a `Banana` through a `Fruit[]` reference still passes compile-time checks, but triggers an `ArrayStoreException` at runtime because the underlying array is `Apple[]`.

#### Scala
```scala
val ap: List[Apple] = List()
val fr: List[Fruit] = Banana() :: ap

trait Functor[F[_]]:
  def map[A, B](x: F[A], f: A => B): F[B]
```

### Ownership Types (Rust)
- "Rust's rich type system and wonership model guarantee memory-safety and thread-safety, enabling you to eliminate many classes of bugs at compile-time."
- **Ownership: A set of rules that govern how a Rust program manages memory:**
  - Each value in Rust has an **owner**
  - There can only be one owner at a a time
  - When the owner goes out of scope, the value will be dropped
- **References borrow a value**
  - At any given time, you can have **either** one mutable reference **or** any number of immutable references
  - References are always valid

### Dependent Types - Idris
- Dependent type: Type whose definition depends on a value
- **Types are first class**

```idris
stringOrInt : Bool -> Type
stringOrInt False = String
stringOrInt True = Int

dependent : (x : Bool) -> stringOrInt x
dependent False = "a string"
dependent True = 123
```

`stringOrInt : Bool -> Type`: Functions can compute types at compile time  
`stringOrInt`: Type depends on a value

```idris
data Vect: (length:Nat) -> (elem:Type) -> Type where
  Nil : Vect Z a
 (::) : a -> Vect n a -> Vect (S n) a

(++) : Vect n a -> Vect m a -> Vect (n+m) a
Nil ++ ys = ys
(x::xs) ++ ys = x :: (xs ++ ys)
```

<br>

## 1.15 Deep Connection to Logic
- Curry - Howard correspondance

| Computer Programs |  | Mathematical proof |
| -----: | ----- | :----- |
| Types | = | Theorems |
| Programs | = | Proof |

- Progams are proofs!
- Verifying a proof is nothing more than type-checking a term
- Language with consistent type systems can be regarded as theorem provers.
- Languages: LEAN, Coq, Isabelle, Idris, Agda

<br>

## 1.16 Correctness: the most important Software Quality
- **Software Qualities**
  - Correctness (consistent with its specification)
  - Robustness: (handles errors and unexpected inputs gracefully)
  - Extensibility, reusability
  - Compatibility, efficiency, portability, ease of use, timeless

> [!IMPORTANT] 
> **A fast program which is wrong is useless!**

- But testing is not enough!
  - Testing runs code for some inputs
- Ensuring correctness requires formal reasoning / proof
  - Verification proves correctness for all inputs

> _"Testing shows the presence, not the absence of bugs!"_  
> <small>(Edsger W. Dijkstra)</small>

<br>

## 1.17 Take Home Message
- **There are fundamentally different programming paradigms:**

`Imperative <-- yes --- < STATE > --- no --> Declarative`

- **A programming languiage serves as a medium for ...**
  - ... instructing computers
  - ... a cognitive tool for coneptualizing solutions
  - ... a formal system for reasoning about and proving properties
- **The more different paradigms you understand, the better software engineer you become!**

> _"A change in perspecive is worth 80 IQ points."_  
> <small>(Alan Key)</small>
