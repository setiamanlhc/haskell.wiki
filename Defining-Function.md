# Defining conditional functions
In Haskell, there are several ways to define conditional functions. The easiest way is to write a definition for each case, as is done in the notes, e.g.
```haskell
length [] = 0
length x:xs = 1 + length xs
```

Unfortunately, this style does not work in the web-based environment because it only supports single-line expressions. However, there are other ways. The most straightforward is to use an if-then-else expression:
```haskell
length lst =
  if lst == []
    then 0
    else let x:xs = lst in 1 + length xs
```

Alternatively, you can use what is known as "guards", e.g.
```haskell
length lst
  | lst == [] = 0
  | otherwise = let x:xs = lst in 1 + length xs
```

This is particularly useful if you have many conditions (similar to a "case" statement in other languages)

Finally, you can use multi-line functions using the where-clause and semicolons:
```haskell
f = f' where f' 1 = 0; f' x = x + f' (x-1)
```

All of these can be written on a single line so you can use them in the web-based environment. So ho ahead and define your own length function, and try it out: length ['a','c' .. 'w']