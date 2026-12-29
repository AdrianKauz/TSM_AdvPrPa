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

## 4.11 Enum and Bounded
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



