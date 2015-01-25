# Happstack

Happstack is the web application framework that Courseography is built on. A web framework is a sort of software framework that reduces some of the overhead that is encountered when building a web application, such as serving dynamic content, accessing/managing resources (e.g. databases) and promotes the reuse of code (e.g. templating).

Developing Courseography on Happstack is a unique and excellent experience. However, due to the strong static type system of Haskell, the successful Happstack developer requires a good arsenal of prerequisite knowledge. This guide will provide that arsenal.

## Getting started

Let's begin understanding Happstack by simply sending a string, 'Hello World' to the user when the user sends a request to the server.

***

### Example
```
{-# LANGUAGE OverloadedStrings #-}

module Main where
import Happstack.Server

exampleString :: String
exampleString = "Hello World!"

main :: IO ()
main = simpleHTTP nullConf $ ok exampleString
```

### Dissection
Once you have completed the example, run the file (let's suppose it's saved as 'sever.hs') by executing the command `runhaskell server.hs`. When we visit the URL `http://localhost:8000/` we should see the words "Hello World!"! Great Success!

In order to send the string "Hello World!" to the user, we see that we need to do quite a few things. Let's understand the types of this example.

##### `main :: IO ()`

The main method in our server.hs works just as it does in any other Haskell program. Any actions in the body of the function must also be of the IO monad type. For instance, let's suppose that we wanted to print out a message when the main method was run to tell us that the server is ready. The main method would look like this:

```
    main :: IO ()
    main = print "Server is starting." >>
           (simpleHTTP nullConf $ ok exampleString)
```

The type declaration of `print` is `Show a => a -> IO ()`, which means that the action is of the IO monad type. The type declaration of `simpleHTTP` is `ToMessage a => Conf -> ServerPartT IO a -> IO ()`, which means that the action is of the IO monad type. So, both of these actions can be performed inside of our main method.
##### `simpleHTTP`
As mentioned above, `simpleHTTP` has the type declaration `ToMessage a => Conf -> ServerPartT IO a -> IO ()`. The `Conf` part is not important to us now, for now we can just think of it as the reason when we visit the URL `localhost:8000` we interact with the server.

The interesting part of `simpleHTTP` is the type of the input, which is of the type ServerPartT IO a, where a is of the typeclass ToMessage.

##### `ok`
`ok` is used to set the response code of the response. A response code that you've likely seen before is 404, which means that the server could not find anything that matched the Request-URI. The response code of `ok` is not 404, but rather 200. You have seen responses with this code many times. It means that the server succeeded in responding to your request. [Here](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) is a good list of response code definitions.

`ok` also produces a `Response` from the input. Let's explore this. The type of `ok` is `FilterMonad Response m => a -> m a`. This is the expected type declaration for many of the functions that set response codes. It means that it will take in an `a` (anything) and output an `a` that is of the type `FilterMonad Response`. 

This means that in our example above, we are feeding in something of the type `FilterMonad Response` (the `ok` output) to a function that takes `ServerPartT IO a` as input. How do these two match up?

Let's look at `ServerPartT`. `ServerPartT` is just a monad that lets us basically run/perform operations on a response. So why can we use something of type `FilterMonad Response`? It turns out that `ServerPartT` implements `FilterMonad Response`.
...
***
