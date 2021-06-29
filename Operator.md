:l <Filename>
  Load haskell code

:r
  run Haskell code

:! cls
  run dos command clear screen

!! n
  get value of list based on position. 
     "abc" !! 1 will return 'b'

:t or :type <Function Name>
   show type of function 

# let ... in ...

 roots a b c = 
        let
            det2 = b*b-4*a*c;
            det  = sqrt(det2);
            rootp = (-b + det)/a/2;
            rootm = (-b - det)/a/2;
        in
            [rootm,rootp]
# Condition
def max(x,y):
    if x > y:
        return x
    else:
        return y

max x y = 
        if x > y
            then x
            else y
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

