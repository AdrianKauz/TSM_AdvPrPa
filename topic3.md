# Topic 3: Types and Kinds, Input / Output
## 3.1 `type` vs. `data`
- The keyword `type` gives a new name to an existing type<br>`type Student = (String, Int)`
  - **Pro:** Functions wchich are defined for the existing type can be reused
  - **Cons:** No protection from mixing up "incompatible" data
```haskell
email :: Student -> String
email s = fst s
email ("MacBook", 999)
~> "MacBook"
```
- The keyword `data` introduces a new type<br>`data Student = MkStudent String Int`
  - **Pro:** Mixing up incomatible types is prohibited byt the compiler
```haskell
email :: Student -> String
email (MkStudent e _)
email ("MacBook", 999)
~> Type Error
```
> [!NOTE]
> `MkStudent` is the data constructor of the type `Student`, following the convention `Mk{Type}`. However, `X` would also be a valid constructor for `Student`, because the name only has to start with an uppercase letter, as long as the pattern `data {Type} = {Constructor} {FieldType1} {FieldType2}` is followed.

<br>

## 3.2 newtype
- Some types like `String` and `Int` are not very descriptive<br>`data Person = MkPerson String String`
  - What are the last both `String` & `String`?
- In Haskell we don't hesitate to create new types:
```haskell
data Name = MkName String
data Email = MkEmail String
data Person = MkPerson Name Email
```
- haskell has a dedictaed mechanism for this purpose
```haskell
newtype Name = MkName String
newtype Email = MkEmail String
```
- `newtype` defines a new type like data
- But at runtime no wrapper is created
- Restriction: `newtype` can have only one single component

<br>

## 3.3 Smart Constructors: Parse, don't validate
- Offer a constructor function wchich ensures that only correct values can be constructed:
```haskell
parseEmail :: String -> Maybe Email
parseEmail str | '@' `elem` str = Just (MkEmail str) --
               | otherwise      = Nothing 
```
- To avoid cheating, hide the value constructor `MkEmail` by not exposing it from its defining module

> [!NOTE]
> `elem` checks whether a value is contained in a list (more generally: in any `Foldable`). The element type must be an instance of `Eq`.
> `elem :: (Foldable t, Eq a) => a -> t a -> Bool`
>
> Backticks turn a function into an infix operator: ``'@' `elem` str`` is the same as `elem '@' str`.

<br>

## 3.4 Kind
- A `kind` is the "type of a type". It describes how many type arguments a type constructor takes and what kinds they must have.
### Examples
```haskell
> :kind Bool
Bool :: *
> :k Maybe                data Maybe a = Nothing | Just a
Maybe :: * -> *
> :k Maybe Int
Maybe Int :: *
> :k Either               data Either a b = Left a | Right b
Either :: * -> * -> *
> :k Either String
Either String :: * -> *
> :k (->)
(->) :: * -> * -> *
```

> [!NOTE]
> `*` (written `Type` in newer GHC versions) is the kind of complete, concrete types such as `Int`, `String` or `Maybe Bool`.
>
> `->` works as it does for functions, but at the type level: `* -> *` means "give me a type of kind `*`, and you get back a type of kind `*`" (e.g. `Maybe`).
>
> Arguments can also be type constructors, and partial application is possible:
> - `Either :: * -> * -> *`
> - `Either Int :: * -> *`
> - `Person :: (* -> *) -> *`

<br>

## 3.5 Higher Kinded Types (HKT)
The type parameter `f` as a "higher" kind
```haskell
data Person (f :: * -> *) = MkPerson { nr :: Int, name :: f String, email :: f String }
a :: Person Maybe
a = MkPerson 12 (Just "Daniel") Nothing

b :: Person []
b = MkPerson 13 ["Peter", "Daniel"] []

data ValidationError = BadName | BadEmail
c :: Person (Either ValidationError)
c = MkPerson 13 (Right "Daniel") (Left BadEmail)

newtype Id a = Id a
d :: Person Id
d = MkPerson 12 (Id "Daniel") (Id "dk@bla.ch")
```

<br>

## 3.6 Input / Output in a Pure Language
- Haskell functions have no side effects
- How does file I/O, networking, current time, etc. work in such system?

### IO by Example
#### Program (FirstIO.hs)
```haskell
main :: IO ()                                             -- Main entry point with type: 'IO ()'
main = do putStrLn "Please enter yyour name:"             -- Do one IO action after another
          name <- getLine                                 -- Read fromt the console 'getLine :: IO String'
          let msg = "Weclome to the real world " ++ name  -- Pure bindings require 'let'
          putStrLn msg                                    -- Write to the console
```
#### Compile
```bash
> ghc FirstIO.hs
```
#### Run
```bash
> ./FirstIO
Please enter nyour name:
Adrian
Welcome to the real world Adrian
```

<br>

## 3.7 The Problem with IO - Bad Approach
- **Side effect free means:**
  - Every function returns the same result if applied to the same parameters
  - But getLine which always returns the same string is meaningless!
- **Possible approach:**
  - Provide _**impure**_ functions like `inputInt :: Int` which read and return the users input
- **Consequences:**
  - `inputDiff = inputInt - inputInt` -> What is the value of `inputDiff`?
- **Reasoning becomes substantially more difficult!**
  - We can't understand the meaning of an expression anymore just looking at the meaning of its parts. The current context of an expression becomes relevant.
- This is because any function may be affected by `IO`
```haskell
lookingPure :: Int -> Int
lookingPure I = inputInt + i
```

> [!IMPORTANT]
> A single inpure function infects everything!

<br>

## 3.8 Haskell's Solution
- I/O is best described as actions happening in sequence
  - Example: Read an input then write to a file
- Haskell provides the type `IO a` which is an I/O action of type `a` or an I/O program of type `a`
- A value belonging to `IO a` is a program wchich could do some I/O and then returns a value of type `a`
- Haskell provides some **primitive I/O programs** as well as a **mechanism to sequence/combine these I/O operations.**
- I/O is not perfomed until the I/O programs are executed:
```haskell
main :: IO ()
main = do line <- getLine
          putStrLn line
```
`main` returns an I/O program which is then executed by the Haskell runtime system.

> [!NOTE]
> The Haskell code itself is **pure**: it only builds a description of I/O actions. Side effects occur when the runtime system **executes** them.

<br>

## 3.9 `return` / `pure`
- return (pure is a synonym) creates an IO action wchich returns its argument when executed **without any other effect**<br>`return :: a -> IO a              |              pure :: a -> IO a`

### Example
```haskell
main :: IO ()
main = do input <- getLine
          putStrLn (reverse input)
          continue <- getChar
          if continue == 'y' then main else return ()
```
- Haskell's return function has nothing to do with control flow! This is not Java's return statement!

> [!NOTE]
> `data () = ()` is called Unit

<br>

## 3.10 Basic IO: Reading Input, Writing Output
- Reading a line from the standard input<br>`getLine :: IO String`
- Reading a single character<br>`getChar :: IO Char`
- Writing a string<br>`putStr :: String -> IO ()`
- Writing a string followed by a new line<br>`putStrLn :: String -> IO ()`

<br>

## 3.11 Simple File IO
- Identifying a file by a path<br>`type FilePath = String`
- Reading content from a file<br>`readFile :: FilePath -> IO String`
- Writing content to a file<br>`writeFile :: FilePath -> String -> IO ()`

### Example: Copy a text file
```haskell
main = do content <- readFile "in.txt"
          writeFile "out.txt" content
```

<br>

## 3.12 Command Line Arguments
- Most command line tools take arguments<br>`$ copy file1.txt file2.txt`
- `getArgs` from Module System.Environment<br>`getArgs :: IO [String]`
  - `getArgs` creates an IO action which returns a list of the command line arguments when executed

### Example
```haskell
import System.Environment (getArgs)
import Data.List (intercalate)

main = do args <- getArgs
          putStrLn (intercalate "\n" args)
```

<br>

## 3.13 `do` Notation
- do notation gives us a means to
  - sequence I/O programs
  - bind names to the returned values
```haskell
main = do content <- getLine               -- bind name 'content' to the value using '<-'
          let upper = map toUpper content  -- use 'let' to define new bindings
          putStrLn upper
```

> [!NOTE]
> I/O programs are put in sequence: First `getLine` and then `putStrLn`

<br>

## 3.14 `do` Notation Desugared
- `do` notation is syntactic sugar for sequencing actions
### Original example
```haskell
do putStr "Hi"
   name <- getLine
   putStrLn name
```

### Rewritten using braces and semicolons
```haskell
do { putStr "Hi" ;
     name <- getLine ;
     putStrLn name }
```

### Desugared to applications of >> and >>=
```haskell
(putStr "Hi") >>
getLine >>= \name ->
putStrLn name
```

- (>>=) and (>>)
  - describe what happens when effectful computations are sequenced
  - dubbed "programmable semicolons"
```haskell
do { putStr "Hi" ;
     name <- getLine ;
     putStrLn name }
```
```haskell
putStr "Hi" >> getLine >>= \name -> putStrLn name
```
- `(>>) :: IO a -> IO b -> IO b`
  - Sequencing actions, ignoring result of first action
- `(>>=) :: IO a -> (a -> IO b) -> IO b`
  - Sequencing actions, using result of first action to obtain second action

<br>

## 3.15 Take Home Message
- Haskell types help to avoid errors
  - Mantra: **Make illegal states unrepresentable**
- Kinds describe the shapes of a type / type constructor
- Haskell allows no side effects
- Effects are modelled explicitly as values of type `IO a`
- IO is a small language embedded in Haskell
  - small primitive IO actions
  - functions to compose IO actions
- **Evaluation** is pure within the language, **execution** happens in the runtime system (RTS)
- Pattern: Embed small languages (DSL) within Haskell and separate between evaluation (composing programs) and execution.
