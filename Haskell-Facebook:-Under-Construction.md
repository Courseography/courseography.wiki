# Interacting with Facebook using Haskell
When developing a web application, the developers have the opportunity to connect with the social networking website Facebook. This can allow users to option to provide the web application with information that they have shared with Facebook, and allow the web application to interact with the user's Facebook profile. This tutorial explores how to accomplish some of these tasks using the Haskell [fb](https://hackage.haskell.org/package/fb-0.7.5) library. This tutorial will not explain Facebook's Graph API, but rather explain how to interact with the Graph API using fb.

## Getting Started
For this guide, you will need to install `fb`.

```
{-# LANGUAGE OverloadedStrings #-}

module Main where
import Happstack.Server
import qualified Facebook as FB
import qualified Data.ByteString.Char8 as BS
import Network.HTTP.Conduit (withManager)
import Control.Monad.IO.Class  (liftIO)
import Control.Monad    (msum)

args :: String -> FB.Argument
args code = ("code", BS.pack code)

app :: FB.Credentials
app = FB.Credentials "localhost" "INSERT_APP_ID" "INSERT_SECRET"

url :: FB.RedirectUrl
url = "http://localhost:8000/get-email"

getEmail :: String -> ServerPart Response
getEmail code = liftIO $ retrieveFBData code

fbAuth1Url :: String
fbAuth1Url = "https://www.facebook.com/dialog/oauth?client_id=442286309258193&redirect_uri=http://localhost:8000/get-email"

retrieveFBData :: String -> IO Response
retrieveFBData code = withManager $ \manager -> FB.runFacebookT app manager $ do
        token <- FB.getUserAccessTokenStep2 url [args code]
        u <- FB.getUser "me" [] (Just token)
        return $ toResponse (FB.userEmail u)

testString :: String
testString = "test-string"

main :: IO ()
main = simpleHTTP nullConf $ msum [ dir "test" $ seeOther fbAuth1Url $ toResponse testString,
                                    dir "get-email" $ look "code" >>= getEmail
                                  ]

```