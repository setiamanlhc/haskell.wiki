To interactively writing and testing Haskell program, you shall open and editor to code your Haskell and another window to run it.

Use Note++ to create test.hs using the following code
```haskell
import Data.List
import System.IO

double x = x + x

quadruple x = double (double x)
```

Open CMD prompt and run ghci. In the interactive ghci prompt, you can load test.hs and test your program. You load haskell program use :l <haskell-file> as shown below loading test.hs by running :l test.hs.

```
C:\01WorkingFiles\haskell\Learning>ghci
GHCi, version 9.0.1: https://www.haskell.org/ghc/  :? for help
ghci> :l test.hs
[1 of 1] Compiling Main             ( test.hs, interpreted )
Ok, one module loaded.
ghci> quadruple 10
40
```
