# Interacting with Facebook using Haskell
When developing a web application, the developers have the opportunity to connect with the social networking website Facebook. This can allow users to option to provide the web application with information that they have shared with Facebook, and allow the web application to interact with the user's Facebook profile. This tutorial explores how to accomplish some of these tasks using the Haskell [fb](https://hackage.haskell.org/package/fb-0.7.5) library. This tutorial will not explain Facebook's Graph API, but rather explain how to interact with the Graph API using fb.

## Getting Started
For this guide, you will need to install `fb`.

### Example
This example will demonstrate how to redirect a user to Facebook to authorize the use of our application. This is the first step in the oAuth procedure. The user will authorize the application through Facebook, and then Facebook will redirect the user to a specific URL in our application with a query parameter that is a unique code. This code will then be used to retrieve a user access token, which will allow us to access the user's Facebook information.

```
{-# LANGUAGE OverloadedStrings #-}

module Main where
import Happstack.Server
import qualified Facebook as FB
import qualified Data.ByteString.Char8 as BS
import Network.HTTP.Conduit (withManager)
import qualified Data.Text as T

app :: FB.Credentials
app = FB.Credentials "localhost" "INSERT_APP_ID" "INSERT_SECRET"

url :: FB.RedirectUrl
url = "http://localhost:8000/get-email"

perms :: [FB.Permission]
perms = ["user_about_me", "email"]

retrieveFBData :: IO String
retrieveFBData = withManager $ \manager -> FB.runFacebookT app manager $ do
        fbAuthUrl <- FB.getUserAccessTokenStep1 url perms
        return $ T.unpack fbAuthUrl

testString :: String
testString = "test-string"

main :: IO ()
main = do
  redirectStr <- retrieveFBData
  simpleHTTP nullConf $ seeOther redirectStr $ toResponse testString
```

### Dissection
#### app
Every Facebook application has an ID and a secret. **It is imperative that you do not share your secret with anybody other than the developers of the application.** Think of the secret as the password for the application. The ID and the secret must be inserted here in order to verify that your application is making the request.

#### perms
This variable represents a list of the permissions that your application is requesting.

#### url
The url is the URL that the user will be redirected to once they have authorized your application.

#### withManager
#### FB.runFacebookT
#### FB.getUserAccessTokenStep1