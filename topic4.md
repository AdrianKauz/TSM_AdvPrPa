# Topic 4: Type Classes
## 4.1 If haskell did not have overloading
### Membership check in a list of Bool
```haskell
containsBool :: Bool -> [Bool] -> Bool
containsBool _ []     = False
containsBool x (y:ys) = sameBool x y || containsBool x ys
```
### Type definition
```haskell
data Bool = False | True
```
### `sameBool` is the equality function over Bool
```haskell
sameBool :: Bool -> Bool -> Bool
sameBool True  True  = True
sameBool False False = True
sameBool _     _     = False
```

<br>

## 4.2 If Haskell did not have overloading (1)
### Membership check in a list of Colors
```haskell
containsColor :: Color -> [Color] -> Bool
containsColor _ []     = False
containsColor x (y:ys) = sameColor x y || containsColor x ys
```
### Type definition
```haskell
data Color = Red | Green | Blue
```

### `sameColor` is the equality function over Color
```haskell
sameColor :: Color -> Color -> Bool
sameColor Red   Red   = True
sameColor Green Green = True
sameColor Blue  Blue  = True
sameColor _     _     = False
```

<br>

## 4.3 If Haskell did not have overloading (2)
### Solution attempt
- Make the equality function a parameter of a general function
```haskell
containsGen :: (a -> a -> Bool) -> a -> [a] -> Bool
containsGen _ _ []     = False
containsGen f x (y:ys) = f x y || containsGen f x ys
```
### Problems
- Too general, any function (a -> a -> Bool) could be passed
- Each time `containsGen` is used, the equality function needs to be passed explicitly which is making programs less easy to read
```haskell
containsGen sameBool True [False, False, False, True]
```

<br>

## 4.3 If Haskell did not have overloading (3)
- Preferably we would write this signature
```haskell
contains :: a -> [a] -> Bool ❌
```
- But this signature is too general!
- Not for every type equality is defined (e.g. Integer -> Integer)
- The type variable `a` **needs to be restricted** to those types which provide an equality operator
- **We need a means to express that a type provides certain functions / operators i.e. a type implements a desired interface**

<br>

## 4.4 Type Classes and Instances
### Class definition
```haskell
class Comparable a where
  same :: a -> a -> Bool
```
- A type class defines an interface or a signature which has to be implemented for a type to belong to the class.
### Instance definition
```haskell
instance Comparable Bool where
  same :: Bool -> Bool -> Bool
  same True  True  = True
  same False False = True
  same _     _     = False
```
- A type is made a member of a type class by providing an instance definition for that type class.

<br>

## 4.5 Class Assertions
- Type variables can be restricted to only be instantiable with types which are members of a required class
```haskell
contains :: Comparable a => a -> [a] -> Bool
```
> [!NOTE]
> `Comparable` is a type class. `Comparable a =>` is a class constraint: `a` must be an instance of `Comparable`.

- Only types which define an instance for the class `Comparable` can be used
- `Bool` for example is accepted, because `Bool` is an instance of `Compare`
```haskell
contains True [False, False] ~> False ✔️
```
- `([Int] -> Int)` is not accepted: Functions can not be compared in general
```bash
ghci> contains length [sum, product] ❌
<interactive>:16:1:
    No instance for (Compare ([Int] -> Int))
      arising from a use of 'contains'
    In the expression: contains length [sum, product]
    In an equation for 'it': it = contains length [sum, product]
```

<br>

## 4.6 Type Classes Applied
- Having type classes, contains can be defined like this:
```haskell
contains :: Comparable a => a -> [a] -> Bool
contains _ []     = False
contains x (y:ys) = same x y || contains x ys
```
- **Comparable a** ensures, that the corresponding `same` operation is available
- Overloading: We use the **same name** for a function (`same`) **but its behaviour is different depending on the particular type** (`sameBool`, `sameColor`)

### Advantages
- Reuse: The definition of `contains` can be used over all types with equality
- Readability: It's much easier to read `same` than `sameBool`. This argument holds particular for arithmetic operators 2 + <sub>Int</sub>3 * <sub>Int</sub>5

<br>

## 4.7 The Eq Type Class
### Class definition
```haskell
class Eq a where
  (==) :: a -> a -> Bool
```
### Instance definition
```haskell
instance Eq Bool where
  True  == True  = True
  False == False = True
  _     == _     = False 
```
### Type class usage (to constrain polymorphism)
```haskell
elem :: Eq a => a -> [a] -> Bool
elem _ []     = False
elem x (y:ys) = (x == y) || elem x ys
```

<br>

## 4.8 Eq and Ord
```haskell
class Eq a where
  (==), (/=) :: a -> a -> Bool
  x /= y     = not (x == y)  -- Default implementations
  x == y     = not (x /= y)  -- Implement one of both
```
- `Ord` is a subclass of `Eq`: To be an `Ord` member a type has to provide an `Eq` instance
```haskell
class (Eq a) => Ord a where
  (<), (<=), (>), (>=) :: a -> a -> Bool
  
  x < y = x <= y && x /= y  -- Uses Eq's methods
  x > y = not (x <= y)      -- Only '<=' needs to be implemented
  x >= y = not (x <= y) || x == y
```

<br>

## 4.9 Show and Read
### Show: Serialize to String
```haskell
class Show a where
  show :: a -> String
```
```bash
> show (1,2)
"(1,2)"
```
### Read: Parse from String
```haskell
class Read a where
  read :: String -> a
```
```bash
> read "(1,2)" :: (Int,Int)
(1,2)
```
```bash
> read "(1,2)"
*** Exception:
Prelude.read: no parse
```
- `Show` and `Read` are typically derived automatically

## 4.10 Class Constraints and Context
- A context can consist of multiple class constrains
  - `a1 == a2` requires `a` to be in the class `Eq`
  - `show a1` requires `a` to be in the class `Show`
```haskell
showIfSame :: (Eq a, Show a) => a -> a -> String
showIfSame a1 a2 | a1 == a2 = show a1
                 | otherwise = "Not the same"
```

- A context can be used in instance definitions
```haskell
instance (Eq a) => Eq [a] where
  as == bs = (length as == length bs)
             && (and (zipWith (==) as bs))
```
- Lists with elements of type `a` can be compared for equality only if `a` can be compared for equality

<br>

## 4.11 `Enum` and `Bounded`
### Enum: Enumerate values
```haskell
class Enum a where
  succ, pred :: a -> a
  toEnum :: Int -> a
  fromEnum :: a -> Int
  enumFrom :: a -> [a]
  enumFromThen :: a -> a -> [a]
  enumFromTo :: a -> a -> [a]
  enumFromThenTo :: a -> a -> a -> [a]
```
### Bounded: Upper and lower bound
```haskell
class Bounded a where
  minBound :: a
  maxBound :: a
```
### Console calls
```bash
> succ 2
3

> [1..5]
[1,2,3,4,5]

> maxBound :: Int
9223372036854775807
```
> [!NOTE]
> Enum **and** Bounded **can be derived automatically**!

<br>

## 4.12 `Num`
### Definition of `Num`
```haskell
class Num a where
  (+), (-), (*) :: a -> a -> a
  negate :: a -> a
  abs :: a -> a
  signum :: a -> a
  fromInteger :: Integer -> a -- Used to convert integer literals
```
```bash
ghci> :info Num
instance Num Word
instance Num Integer
instance Num Int
instance Num Float
instance Num Double
```

<br>

## 4.13 `Real`
- $\mathbb{R}$ = All numbers on the number line, incl. integers, fractions, decimals, and irrational numbers
```haskell
class Num a where
  ...

class (Num a, Ord a) => Real a where  -- Num and Ord are superclasses
  toRational :: a -> Rational

type Rational = Ratio Integer
data Ratio a = !a :% !a
```
> [!NOTE]
> The `!` marks are **strictness annotations**: numerator and denominator are evaluated when the value is constructed, instead of being stored lazily as unevaluated expressions (thunks).

```bash
ghci> :info Real
instance Real Word
instance Real Integer
instance Real Int
instance Real Float
instance Real Double
instance Integral a => Real (Ratio a) -- Ratio 'a' is an instance of 'Real' only if 'a' is an instance of 'Integral'
```

<br>

## 4.14 Integral Numbers
- $\mathbb{Z}$ = {..., -3, -2, -1, 0, 1, 2, 3, ...}

```haskell
class Num a where
  ...

class (Num a, Ord a) => Real a where  -- Num and Ord are superclasses
  ...

class (Real a, Enum a) => Integral a where
  quot, rem, div, mod :: a -> a -> a
  quotRem :: a -> a -> (a, a)
  divMod :: a -> a -> (a, a)
  toInteger :: a -> Integer
```
```bash
ghci> :info Integral
instance Integral Word
instance Integral Integer
instance Integral Int
```

<br>

## 4.15 Fractional Numbers
- $\mathbb{Q}$ = Rational / fractional numbers expressible as a/b with integers a, b (b != 0)

```haskell
class Num a where
  ...

class Num a => Fractional a where
  (/) :: a -> a -> a
  recip :: a -> a
  fromRational :: Rational -> a

class Fractional a => Floating a where
  pi :: a
  exp, log, sqrt :: a -> a
  sin, cos :: a -> a
  ...

sqrt 2                             -- 1.4142135623730951
sqrt (fromIntegral (9 :: Int))     -- 3.0, Int has to be first converted
```

```bash
ghci> :info Floating
instance Floating Float
instance Floating Double
```

<br>

## 4.16 Floating Point Numbers
```haskell
class (Real a, Fractional a) => RealFrac a where
  properFraction :: Integral b => a -> (b, a)
  truncate :: Integral b => a -> b
  round :: Integral b => a -> b
  ceiling :: Integral b => a -> b
  floor :: Integral b => a -> b
```
```haskell
class (RealFrac a, Floating a) => RealFloat a where
  ...
  exponent :: a -> Int
  significand :: a -> a
  scaleFloat :: Int -> a -> a
  isNaN :: a -> Bool
  isInfinite, isDenormalized :: a -> Bool
  isNegativeZero :: a -> Bool
  isIEEE :: a -> Bool
  atan2 :: a -> a -> a
  ...
```
```bash
ghci> :info RealFloat
instance RealFloat Float
instance RealFloat Double
```

<br>

## 4.17 Deriving Type Classes
### Sometimes an instance definition is obvious
```haskell
data Color = Red | Green | Blue
instance Show Color where
  show Red   = "Red"
  show Green = "Green"
  show Blue  = "Blue"
```
### Some instances can be automatically derived
```haskell
data Color = Red | Green | Blue deriving (Show)
```
- `Show instance` is automatically generated
- This is supported for `Show`, `Read`, `Eq`, `Ord`, `Enum`, `Bounded` and more

<br>

## 4.18 Haskell Type Classes vs. Java Interfaces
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

- Class definition
```haskell
class Hashable a where
  compHash :: a -> Int
```
- Type definition
```haskell
data P = P Int
```
- Instance definition
```haskell
instance Hashable P where
  compHash (P i) = i
```

</td>
<td>

- interface definition
```java
interface Hashable {
    int compHash();
}
```
- Class definition
```java
class P implements Hashable {
    int i = 12;
    int compHash() {
        return i;
    }
}
```

</td>
</tr>
</tbody>
</table>

<br>

## 4.19 Semigroup Definition
- A Semigroup is a type together with a binary operation
```haskell
class Semigroup a where
  (<>) :: a -> a -> a
```
- `<>` combines two values of the same type into one value of that type.
- Law: The operation must be associative:<br>`x <> (y <> z) = (x <> y) <> z`
- Examples:
  - Integers under addition: `(1 + 2) + 3 = 1 + (2 + 3)`
  - Boolean under conjunction: `(a && b) && c = a && (b && c)`
  - Lists under concatenation: `"a" ++ ("b" ++ "c") = ("a" ++ "b") ++ "c"`

<br>

## 4.20 Type class Coherence
- Should Semigroup `Int` be additive or multiplicative?<br>`2 <> 5 == 7 or 10?`
- **Only one unique instance is allowed per class and type**
- Solution: Declare different flavours of `Int`
```haskell
newtype Sum = Sum Int
newtype Prod = Prod Int
```
- Give instances for each separate interpretation
```haskell
instance Semigroup Sum where
  (Sum a) <> (Sum b) = Sum (a + b)
```
```haskell
instance Semigroup Prod where
  (Prod a) <> (Prod b) = Prod (a * b)
```

## 4.21 Challenge: Reduce a List to a single Value
### Definition
```haskell
concatAll :: Semigroup a => [a] -> a
concatAll (a:as) = go a as
    where go acc (c:cs) = go (acc <> c) cs
          go acc []     = acc
```

### Example usage
```bash
> concatAll (map Sum [1, 2, 3]) ✔️
(Sum 6)

> concatAll (map Sum []) ⚡
```

> [!WARNING]
> There is no definition for `[]` which leads to a runtime error.

## 4.22 Challenge: Reduce a List to a single Value (Using `NonEmpty`)
### Definition
```haskell
sconcat :: Semigroup a => NonEmpty a -> a
sconcat (a :| as) = go a as
  where go acc (c:cs) = go (acc <> c) cs
        go acc []     = acc
```
- `NonEmpty a` is like `[a]` but guaranteed to be not empty!
```haskell
data NonEmpty a = a :| [a]
```
- Convert a list to a `NonEmpty` (returns `Nothing` for `[]`)
```haskell
nonEmpty :: [a] -> Maybe (NonEmpty a)

nonEmpty []        -- Nothing
nonEmpty [1]       -- Just (1 :| [])
nonEmpty [1, 2]    -- Just (1 :| [2])
nonEmpty [1, 2, 3] -- Just (1 :| [2, 3])
```
- API is similar to `[a]`
```haskell
head :: NonEmpty a -> a
tail :: NonEmpty a -> [a] -- Potentially empty tail
```

<br>

## 4.23 Monoid
- Many Semigroups have a natural notion of a neutral element
### Examples
```haskell
1 * x   == x * 1   == x
[] ++ l == l ++ [] == l
```
- This is captured by the Monoid type class
```haskell
class Semigroup a => Monoid a where  -- Monoid is a Subclass of Semigroup
  mempty :: a
```
- Law: `x <> mempty == mempty <> x == x`
- Having a corresponding Monoid even an empty list may be reduced to a single value:
```haskell
mconcat ::Monoid a => [a] -> a
mconcat as = foldr (<>) mempty as
```
```haskell
foldr :: (a -> b -> b) -> b      -> [a] -> b
--       (<>)          -> mempty -> as
```
### How it works
```haskell
mconcat [a,b,c] == (a <> (b <> (c <> mempty)))
```

<br>

## 4.24 Monoid: The usual suspects in Data.Monoid
- `Sum` and `Prod`
```haskell
newtype Sum a = Sum { getSum :: a }
newtype Product a = Product { getProduct :: a }
```
- Example: `Product` Instance
```haskell
instance num a => Semigroup (Product a) where
  (<>) = (*)  -- No wrapping required, because there exists a Num Product instance Data.Monoid
```
- Many more instances available [here](https://hackage.haskell.org/package/base-4.14.1.0/docs/Data-Monoid.html).

<br>

## 4.25 Take Home Message
- Type classes are a mechanism for function name overloading
```haskell
show 2 == "2"
show True == "True"
```
- A type class defines an interface
```haskell
class Show a where
  show :: a -> String
```
- For a type to be part of a class, an instance must be provided
```haskell
instance Show p where
  show (MkP s) = "MkP " ++ s
```
- Class constraints restrict polymorphism
```haskell
f :: Show a => a -> String
```
- Basic classes in the Prelude include:
  - `Show`, `Read`, `Eq`, `Ord`, `Num`, ..., `Semigroup`, `Monoid`, ...
- Type classes often come with associated laws

