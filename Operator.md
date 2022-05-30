# Complete list of operator

https://imada.sdu.dk/~rolf/Edu/DM22/F06/haskell-operatorer.pdf


# let ... in ...

 roots a b c = 
        let
            det2 = b*b-4*a*c;
            det  = sqrt(det2);
            rootp = (-b + det)/a/2;
            rootm = (-b - det)/a/2;
        in
            [rootm,rootp]

# !! n Operator
  get value of list based on position. 
     "abc" !! 1 will return 'b'

# Condition

Python example

```python
def max(x,y):
    if x > y:
        return x
    else:
        return y
```
**Examples**

```haskell
max x y = if x > y then x else y
```
condition in Guard. Using AND (&&), OR (||), and Greater Then Equal (>=).

```haskell
module StudentsFinalGrade (finalGrade) where

finalGrade :: Int -> Int -> Int
finalGrade exam project
  | (exam > 90 ) || (project > 10) = 100
  | (exam > 75) && (project >= 5) = 90
  | (exam > 50) && (project >= 2) = 75
  | otherwise = 0
```

# Monad
* x <- action runs the IO action, gets its result, and binds it to x
* let x = action defines x to be equivalent to action, but does not run anything. Later on, you can use y <- x meaning y <- action.

Note that the let ... in ... construct is an expression, so it returns a value. That’s why there is no need for a return keyword.

# Generics/Templates data type

set :: Data.Map.Map String Integer 
set = Data.Map.empty

set' = Data.Map.insert "Answer" 42 set

# map

map applies a function to every element of a list

map f [x0,x1,x2] -- > [f x0, f x1, f x2]

map :: (a -> b) -> [a] -> [b]
map _ []     = []
map f (x:xs) = f x : map f xs

## . operator

```haskell
map (+5) (map (*3) [1..10])
```

same as
```haskell
map ((+5) . (*3)) [1..10]
```

