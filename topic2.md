# Topic 2: Functional Programming with Haskell
## 2.1 Why Haskell?
| Feature           | Core Idea                                                                          | Practical Impact                                                                                                               | Main Trade-Off                                                          |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| Purely functional | Functions are mathematical mappings without hidden side effects.                   | Same inputs always yield the same outputs; I/O and state are explicit in types (e.g., `IO`).                                   | State, logging, and effects require explicit constructs (`IO`, monads). |
| Lazy evaluation   | Expressions are evaluated only when demanded (non-strict semantics).               | Supports infinite data structures (`[1..]`) and avoids unused work.                                                            | Space leaks and harder-to-predict time/memory profiles.                 |
| Statically-typed  | Types are checked at compile time with strong inference and no implicit coercions. | Catches type mismatches early; signatures are often inferred; invalid states can be made unrepresentable with algebraic types. | More upfront type design for complex typeclasses or abstractions.       |

### Detailed Notes
- **Purely functional:** Functions cannot silently read/mutate global state or perform I/O; effects are reflected in the type signature (escape hatches such as `unsafePerformIO` aside). This preserves referential transparency, simplifies equational reasoning and testing, and keeps pure code free of data races. Concurrent code in `IO` can still have race conditions.
- **Lazy evaluation:** Haskell specifies non-strict semantics; GHC typically implements them using call-by-need (thunks are computed once and cached for shared references). Enables modular composition, such as separating producers and consumers with `take 5 [1..]`, at the cost of potential thunk buildup.
- **Statically-typed:** Enforces strong compile-time type safety via a type system based on Hindley-Milner, extended with type classes, and algebraic data types (e.g., `Maybe` instead of `null`). Prevents silent coercions such as treating `Int` as `Bool` or `String`. Some advanced features (e.g., GADTs, `RankNTypes`) require explicit signatures, and partial functions like `head []` can still fail at runtime.

### Some Haskell projects
- [Pandoc](https://github.com/jgm/pandoc) an universal markup converter.
- [xmonad](https://github.com/xmonad/xmonad) a Tiling-Window-Manager for X11.
- [shellcheck](https://github.com/koalaman/shellcheck) a static analysis tool for shell scripts.
- [Haskell GitHub-Topic](https://github.com/topics/haskell/) (other projects)
- [Facebook](https://engineering.fb.com/2015/06/26/security/fighting-spam-with-haskell/) Fighting spam with Haskell

> _"Haskell (/ˈhæskəl/) is a general-purpose, statically-typed, purely functional programming language with type inference and lazy evaluation."_  
> <small>_(Wikipedia)_</small>

> _"A language that doesn't affect the way you think about programming, is not worth knowing."_  
> <small>(Alan Perils)</small>

<br>

## 2.2 Syntax Comparison: Haskell vs. Java
<table>
<thead>
<tr>
<th>Haskell</th>
<th>Java</th>
</tr>
</thead>
<tbody>
<tr>
<td>

```haskell
-- Definitions
size :: Int
size = 12
square :: Int -> Int
square n = n * n
mul :: Int -> Int -> Int
mul x y = x * y
-- Application
a = square 2
b = mul 1 size
c = mul (square 2) 3
```

</td>
<td>

```java
// Definitions
int size = 12;
int square(int n) {
    return n * n;
}
int mul(int x, int y) {
    return x * y;
}
// Application
int a = square(2);
int b = mul(1, size);
int c = mul(square(2), 3);
```

</td>
</tr>
</tbody>
</table>

### Syntax vs. Semantics
- **Syntax:** The "grammar" of the language: the rules that define how symbols, keywords, and layout (e.g., indentation, brackets, line breaks) may be combined into well-formed programs.
- **Semantics:** The "meaning" of the language: what a well-formed program does, i.e., how its expressions are typed and evaluated.

<br>

## 2.3 Function Application / Evaluation
- Function application is evaluated by replacing every occurrence of a _**parameter**_ with a given _**argument**_ (substitution).

### Example
- To evaluate `23 - (times2 (3+1))`
  - We need to use the definition of the function:<br>`times2 :: Integer -> Integer`<br>`times2 n = 2 * n`
  - We replace the parameter `n` with the argument `(3+1)` giving<br>`times2 (3+1) = 2 * (3+1)`
- By replacing _**equals by equals**_ we arrive at:<br>`23 - (2 * (3+1))`

<br>

## 2.4 Recursive Function Application / Evaluation
<table border="1">
<tr>
<td>

- Declaration (equations)

```haskell
sum 0 = 0
sum n = n + sum (n-1)
```

</td>
<td rowspan="2">

- Evaluation

```haskell
  sum 3
= 3 + sum (3 – 1)
= 3 + sum 2
= 3 + (2 + sum (2 - 1))
= 3 + (2 + sum 1)
= 3 + (2 + (1 + sum (1 - 1)))
= 3 + (2 + (1 + sum 0))
= 3 + (2 + (1 + 0))
= 3 + (2 + 1)
= 3 + 3
= 6
```

</td>
</tr>
<tr>
<td>

- Declaration (equations)

```cpp
sum 3
```

</td>
</tr>
</table>

<br>

## 2.5 Referetial Transparency
- An expression $e$ is referential transparent if, for all programms $p$, all occurences of $e$ can be replaced by the result of evaluating $e$ without affecting the meaning of $p$.
- Example with `e = sum 3 = 6` and `p = sum 3 + sum 3`

```haskell
  p
= sum 3 + sum 3
= 6 + sum 3
= sum 3 + 6
= 6 + 6
```

> [!NOTE]
> Evaluation order does not matter!

- By utilizing arithmetic: `a + a = 2 * a`

```haskell
  p
= 2 * sum 3
```

> [!NOTE]
> Allows for many program transformations.

### In Contrast: Imperative Programming
<table>
<thead>
<tr>
<th>Haskell</th>
<th>Java</th>
</tr>
</thead>
<tbody>
<tr>
<td>

**Program**
  
```pascal
y := 0

function f(x) {
    y := y + 1;
    return x + y
}
```

</td>
<td>

**Execution**

```pascal
f(3) + f(3) returns 4 + 5 = 9
2 * f(3)    returns 2 * 4 = 8
f(3) - f(3) returns 4 - 5 = -1
f(3) - f(3) returns 5 - 4 = 1
```

</td>
</tr>
</tbody>
</table>

> [!NOTE]
> `f(3) + f(3) ≠ 2 * f(3)`  
> `f(3) - f(3) ≠ 0`  
> `y` is a hidden mutable state which is modified by every call and affects the output (hidden side effect). 

### In Contrast: Dynamic Dispatch in OOP
- Given the following unknown Java method:

```java
class X {
    private int y = 0;
    public int m(int i) { return ++y + i; }
}
```

```java
class Y extends X {
    int cnt = 2;
    public int m(int i) {
        if(--cnt == 0) {
            killBambi(); deleteHD();
            return i * cnt;
        }
        return i * 3;
    }
}
```

- What can be said about the result of the following expression?

```java
X x = ...;
x.m(42) - x.m(42)
```

**Nothing!**  
1. **Because methods can behave differently on every invocation!**
2. **We don't even statically know from which subclass the method is invoked**

<br>

## 2.6 Functional vs. Imperative Programming
- **Functional paradigm**
  - Syntax: expressions
  - Semantics: values + environment
  - Expressions are evaluated in the environment, yielding a value
- **Imparative paradigm**
  - Syntax: expressions + **commands**
  - Semantics: values + environment + **state**
  - Expressions are evaluated in the environment **and current state**, yielding a value
  - **Commands are executed in the environment and current state, yielding a new state**

<br>

## 2.7 The Meaning of "Purity" in Haskell
- Haskell functions are pure, meaning that function application $(f x)$ is referential transparent.
- Consequences:
  - For every specific input, a f unction always computes the same output!
  - **No side effects are allowed!**
- Side effect: Any observable effect other than computing and returning a value.
  - Modifying non-local variables
  - Read/Write to the filesystem or database
  - Print to console or read user input
  - Read the current system time
- **But: there is no point in running programs which do not have an observable effect.**

<br>

## 2.8 Lazy Evaluation
- There are two main strategies for deciding which reducible expression (redex) to consider next.
- **Example:** `square n = n * n`

<table>
<thead>
<tr>
<th>Innermost (call-by-value)</th>
<th>Outermost (call-by-name)</th>
</tr>
</thead>
<tbody>
<tr>
<td>
  
```pascal
  square (1+2)
= square 3
= 3 * 3
= 9
```
3 steps

</td>
<td>

```pascal
  square (1+2)
= (1+2) * (1+2)
= 3 * (1+2)
= 3 * 3
= 9
```
4 steps

</td>
</tr>
</tbody>
</table>

- Outermost evaluation may require more steps than innermost

<br>

## 2.9 Termination
- Example: `infinity = 1 + infinity`
  
```haskell
fst :: (a,b) -> a
fst (a, _) = a
```

<table>
<thead>
<tr>
<th>Innermost</th>
<th>Outermost</th>
</tr>
</thead>
<tbody>
<tr>
<td>
  
```haskell
  fst (0, infinity)
= fst (0, 1 + infinity)
= fst (0, 1 + (1 + infinity))
= ...
```

</td>
<td>

```haskell
  fst (0, infinity)
= 0
```

</td>
</tr>
</tbody>
</table>

- Outermost evaluation may give a result when innermost evaluation **fails to terminate**
- If any evaluation sequence terminates, then so does outermost, with the same result

<br>

## 2.10 Lazy Evaluation
- Solution is sharing of arguments using pointers $p$
- Lazy `square n = n * n`

```haskell
  square (1+2)
= p * p         -- p = 1+2 (not evaluated yet)
= p * p         -- p = 3 (evaluate once, used twice)
= 3 * 3
= 9
```

- Lazy evaluation = outermost evaluation + sharing of arguments
- Lazy evaluation
  - ensures termination whenever possible
  - never requires more steps than innermost evaluation and sometimes fewer
- Infinite data structures
  - `ones = 1 : ones`
- Modular programming (separating control from data)
  - `> take 5 ones`<br>`[1,1,1,1,1]`
- User defined "control structures"
  - `ifThenElse :: Bool -> a -> a -> a`<br>`ifThenElse True t _  = 1`<br>`ifThenElse False _ e = e`<br><br>`> ifThenElse (x /= 0) (100/x) 0`

<br>

## 2.11 Advantages of Pure Lazy Functional Programming
- **Pure functional code is ...**
  - ... more predictable (same output for same input)
  - ... easier to reuse (no hidden dependencies)
  - ... easier to test (no complicated state setup required)
  - ... easier to reason about (equational reasoning)
  - ... easier to refactor (again, no hidden dependencies)
- **Lazy evaluation**
  - Avoids doing **unnecessary** evaluation
  - Ensures **termination** whenever possible
  - Supports **infinite** structures
  - Allows programs to be more modular
  - But memory usage becomes harder to predict

> _"Just like "mostly secure", "mostly pure" is wishful thinking. The slightest implicit imperative effect erases all the benefits of purity, just as a single becteriu can infect a sterile wound."_  
> <small>(Eric Meijer)</small>

<br>

## 2.12 Static Types
- Type: Abstraction over related values
- Every term has a type
- The type system defines a set of typing rules
- The type cheker (part of the compiler) ensures the types match up and rejects the program if they don't:<br>`1 + 1 :: Int ✅`<br>`1 + True ❌`

<br>

## 2.13 Types in Haskell
- Basic: `Bool`, `Int`, `Integer`, `Double`, `Char`
- Function: `a -> b`
- Special Syntax: `List [a]`, `Tuple (a, b, c)`, `String "abc"`
- Enumeration types: `data Color = R | G | B`
- Product types: `data Person = MkP String Int`
- Records: `data Person = MkP {name :: String, age :: Int}`
- Sum types: `data D = A Int | B Bool`
- Polymorphic types: `data Either a b = Left a | Right b`
- Recursive types:<br>`data Tree a = Empty`<br>`            | Branch (Tree a) a (Tree a)`

<br>

## 2.14 Advantages of Static Types
- Safety
  - Reduces runtime errors (type mismatch)
- Early error detection
  - Catch type-related mistakes during compilation
- Clearer Contracts
  - Type signature on functions make usage clear
- Improved tooling
  - Auto-completion, hints, developer aids, more reliable refactorings
- Optimized performance
  - Compiler can optimize code efficiently with type information (eliminate runtime checks)
- **Types are not only a form of guarantee, but for a language for expressing the design of programs.**

<br>

## 2.15 Functional Programming = Programming with Functions
- A function can return another function as its result<br>`add :: Int -> Int -> Int` == `add :: Int -> (Int -> Int)`
- A function can alos take another function as its argument<br>`filter :: (a -> Bool) -> [a] -> [a]`
  - First parameter is a function from `a -> Bool`
- **Functions are just values!** They can be ...
  - ... input and output to functions
  - ... put into and retrieved from data structures
- Function that takes one or more functions as input and/or returns a function as its result are called a **higher-order functions**.

<br>

## 2.16 Map
### Implementation
```haskell
map :: (a -> b) -> [a] -> [b]
map _ []     = []             -- (map.0)
map f (x:xs) = f x : map f xs -- (map.1)
```

### Evaluation
```haskell
map f (a:(b:(c:[])))
~> f a : map f (b:(c:[]))     -- by (map.1)
~> f a : f b : map f (c:[])   -- by (map.1)
~> f a : f b : f c : map f [] -- by (map.1)
~> f a : f b : f c : []       -- by (map.0)
```

- `map` separates the recursion pattern from the transformation to be appied to every element.

<br>

## 2.17 List Aggregations
### Examples
```haskell
and []     = True
and (x:xs) = x && (and xs)

total []     = 0
total (i:is) = fst i + (total is)
```

### Common pattern of recursion
```haskell
aggregate []     = z
aggregate (x:xs) = comb x (aggregate xs)
```

### Abstracting over `z` and `comb`
```haskell
aggregate :: (a -> b -> b) -> b -> [a] -> b
aggregate _ z []        = z
aggregate comb z (x:xs) = comb x (aggregate comb z xs)
```

<br>

## 2.18 Fold right
### Implementation
```haskell
foldr :: (a -> b -> b) -> b -> [a] -> b
foldr _ z []     = z
foldr f z (x:xs) = f x (foldr f z xs)
```
- If the list is empty, the result is the initial value $z$ else ...
- ... apply $f$ to the first element and the result of folding the rest.

```haskell
foldr f z [1,2,3,4,5]
=
f 1 (f 2 (f 3 (f 4 (f 5 z))))
```
```haskell
foldr ⊙ z [1,2,3,4,5]
=
1 ⊙ (2 ⊙ (3 ⊙ (4 ⊙ (5 ⊙ z))))
```

### Exaplanation of  `(a -> b -> b) -> b -> [a] -> b`
- `foldr :: (a -> b -> b) -> b -> [a] -> b`
  - `(a -> b -> b)` (1. Argument: Function $f$, combines an element with the accumulated result)
  - `b` (2. Argument: Start value $z$) 
  - `[a]` (3. Argument: The list)
  - `b` (The result)

The parentheses around `a -> b -> b` are necessary! Otherwise, `a`, `b`, and `b` are read as three separate arguments of `foldr`.

<br>

## 2.19 Function Composition: Pipelines of functions
- **Functions can be combined into pipelines if the types line up**
  - 🟩 -> $f$ -> 🔵 -> $g$ -> 🔶
  - 🟩 -> $f$ -> $g$ -> 🔶
- Function composition of two functions takes the output of one function as the input of a second one
- The argument order origins from mathematics $g(f(x))$
  - First apply $f$ to $x$ and then apply $g$ to the result: $g$ followed by $f$ -> $g.f$

### Example
```haskell
map (\xs -> negate (sum (tail xs))) [[1,2,3],[4,5,6],[7,8]]
```
```haskell
map (negate . sum . tail) [[1,2,3],[4,5,6],[7,8]]
```
- Result: `[-5, -11, -8]`

<br>

## 2.20 Advantage of Higher-Order Functions
- Avoid repetition! Write little functions and combine them:<br>`addresses = sort . (map email) . (filter isEnrolled)`
- Common programming idioms can be encoded as functions within the language itself:<br>`bracket: IO a -> (a -> IO b) -> (a -> IO c) -> IO c`
- Algebraic properties of higher-order functions can be used to reason about and to optimize programs:<br>`map f (map g) = map (f.g)`

<br>

## 2.21 Take Home Message
- Functional programming is **programming with functions** in a **mathematical sense**, which is great!
- Referential transparency / purity allows for equational reasoning.
- Lazy evaluation is "call by name" but made efficient using sharing.
- Types guarantee the absence of some/many programming errors.
- Functions are first-class and can be and used like other values.
- Higher-order functions increase code reusability and modularity.
