# read
Use readMaybe instead of read as the later will crash when invalid argument is given.

import Text.Read

readMaybe "True":: Maybe Bool
Just True

readMaybe "True1":: Maybe Bool
Nothing


# IO Handling

putStrLn "hello world"

getLine

do { putStrLn "what is your name?"; x <- getLine; putStrLn ("hello " ++ x) }

do { putStrLn "what is your name?"; n<-getLine; let nUpper = map toUpper n in putStrLn ("HELLO " ++ nUpper) }


read "42" :: Int
   converting string to Integer


show 42
   converting number to string

putStrLn (show (6*7))
   same as print 42

do { planet <- getLine; home <- getLine; putStrLn ("greetings " ++ planet ++ "ling."); putStrLn ("I am from " ++ home ++ "."); putStrLn "Take me to your leader."}

let a= reverse "winston"; b = reverse "churchill"  in "sir " ++a ++" "++ b

'a' `elem` "xabc"
  char 'a' is part of 'xabc'
