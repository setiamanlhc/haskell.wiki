# all

https://www.stackage.org/lts-19.8/hoogle?q=all

**Examples**
```haskell
all :: Foldable t => (a -> Bool) -> t a -> Bool

>>> all (> 3) []
True

>>> all (> 3) [1,2,3,4,5]
False

import Data.Char
isPangram :: String -> Bool
isPangram text = all (flip elem $ map toLower text) ['a'..'z']
```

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
# isAlpha
check if Character is Alphabet.

https://www.stackage.org/haddock/lts-19.8/base-4.15.1.0/Data-Char.html#v:isAlpha

**Examples**
```haskell
import Data.Char
>>> filter isAlpha "space-bug"
"spacebug"
```

# toLower
convert upper case character to lower case character.

toLower :: Char -> Char
```haskell
>>> toLower 'Z' 
'z'
```