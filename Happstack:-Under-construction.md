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

The main method in our server.hs works just as it does in any other Haskell program. Any actions in the body of the function must also be of the IO monad type. For instance, let's suppose that we wanted to print out a message when the main method was run to tell us that the server is ready. The main method would look like this:

```
    main :: IO ()
    main = print "Server is starting." 
           (simpleHTTP nullConf $ ok exampleString)
```

The type declaration of `print` is `Show a => a -> IO ()`, which means that the action is of the IO monad type. The type declaration of `simpleHTTP` is `ToMessage a => Conf -> ServerPartT IO a -> IO ()`, which means that the action is of the IO monad type. So, both of these actions can be performed inside of our main method.
##### `simpleHTTP`
As mentioned above, `simpleHTTP` has the type declaration `ToMessage a => Conf -> ServerPartT IO a -> IO ()`. The `Conf` part is not important to us now, for now we can just think of it as the reason when we visit the URL `localhost:8000` we interact with the server.

The interesting part of `simpleHTTP` is the type of the input, which is of the type ServerPartT IO a, where a is of the typeclass ToMessage. ...

##### `ok`
    .

***
