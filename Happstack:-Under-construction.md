# Happstack

Happstack is the web application framework that Courseography is built on. A web framework is a sort of software framework that reduces some of the overhead that is encountered when building a web application, such as serving dynamic content, accessing/managing resources (e.g. databases) and promotes the reuse of code (e.g. templating).

Developing Courseography on Happstack is a unique and excellent experience. However, due to the strong static type system of Haskell, the successful Happstack developer requires a good arsenal of prerequisite knowledge. This guide will provide that arsenal.

## Getting started

Let's begin understanding Happstack by simply sending a string, 'Hello World' to the user when the user sends a request to the server.

***

### Example:
```
{-# LANGUAGE OverloadedStrings, ScopedTypeVariables #-}

module Main where
import Control.Monad    (msum)
import Happstack.Server

exampleString :: String
exampleString = "Hello World!"

main :: IO ()
main = simpleHTTP nullConf $ ok exampleString
```

### Dissection:
Once you have completed the example, run the file (let's suppose it's saved as 'sever.hs') by executing the command `runhaskell server.hs`. When we visit the URL `http://localhost:8000/` we should see the words "Hello World!"! Great Success!

In order to send the string "Hello World!" to the user, we see that we need to do quite a few things. Let's understand the types of this example.

##### `main :: IO ()`
    .
##### `simpleHTTP`
    .
##### `ok`
    .

***
