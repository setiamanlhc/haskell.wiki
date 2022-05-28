# elem
Check member of the List.

https://www.stackage.org/lts-19.8/hoogle?q=elem

**Examples**
```haskell
elem :: Eq a => a -> [a] -> Bool

>>> 3 `elem` [1,2]
False
```
```haskell
>>> 3 `elem` [1,2,3,4,5]
True
```

# flip

https://www.stackage.org/lts-19.8/hoogle?q=flip
```haskell
flip :: (a -> b -> c) -> (b -> a -> c)
flip f = \y x -> f x y

>>> flip (++) "hello" "world"
"worldhello"
```