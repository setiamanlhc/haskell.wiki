# List

## Add element to list

23 : [48, 41, 44]

result:
[23, 48, 41, 44]

44 : []

result:
[44]

## Joining lists: the (++) operator
The (++) ("append") operator takes two existing lists, and gives you a new one containing all the elements.

For example, [23, 29] ++ [48, 41, 44]

## Sequencing

[1..10]

['a'..'z']

You can also specify multiple list to create a single new list, for example:

[[a,b] | a <- [10,11,12] , b <- [20,21]]

## Manipulating lists
Haskell provides many ways to operate on lists. Remember that the original list is never modified!

### Indexing
Haskell lists are indexed starting with 0. The (!!) operator takes a list and an index, and returns the corresponding element:

[5,3,8,7] !! 2 returns 8; [0 .. 100] !! 81 returns 81.

### head and tail
There are standard library functions to give the head of a list (its first element) or the tail (all the rest of the list): head [4,5,6] returns 4.

And tail [4,5,6] returns [5,6]

['a','d' .. 'z']
result:
“adgjmpsvy”


## Monomorphic functions

```haskell
    f :: Int -> Char
    f i = "abcdefghijklmnopqrstuvwxyz" !! i
```

```haskell
    f :: Char->String
    f x = x:" There is a kind of character in thy life"
```
## Polymorphism
https://wiki.haskell.org/Polymorphism 
