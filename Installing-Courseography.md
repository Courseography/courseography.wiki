Courseography should be pretty easy to install, and should run on any platform. Let me know if you have any problems!

# Software Dependencies
      
- Haskell (2014.2.0.0 preferred) -- for installation details, see https://www.haskell.org/platform/linux.html
    - Additional modules: happstack, blaze-html, blaze-svg, clay, persistent, persistent-sqlite, persistent-template, pandoc, diagrams, missingh, tagsoup, haxml, fb, http-conduit. Easiest way to install is using cabal:

        ```
        $ cabal update # Update the package manager
        $ cabal install happstack blaze-html blaze-svg clay persistent persistent-sqlite persistent-template pandoc diagrams missingh tagsoup haxml fb http-conduit
        ```
   Note: If you get an error when trying to install the ```diagrams``` package because of the dependency `arithmoi-0.4.1.1` not installing, and it won't let you ignore this dependency, you can use this command to install it:
 `cabal install Diagrams --constrain "arithmoi -llvm"`

# Getting set up with Git/Github
Depending on your background, work through the "Set Up Git" and "Fork A Repo" here: https://help.github.com/categories/bootcamp/

After you have finished working through the latter, you should have:

- A fork of the courseography repository associated in your Github account
- A copy of the repository on your local machine (e.g., in `~/courseography`)
- Your local repository should have two *remotes* (references to remote repositories, on Github). Check this by doing the following (this is the last step in the "Fork a Repo" article):

    ```
    $ git remote -v
    origin    https://github.com/YOUR_USERNAME/courseography.git (fetch)
    origin    https://github.com/YOUR_USERNAME/courseography.git (push)
    upstream  https://github.com/Courseography/courseography.git (fetch)
    upstream  https://github.com/Courseography/courseography.git (push)
    ```
- Send me an email with your Github account

## Parsing the SVG for the Graph
This will parse the SVG to create the prerequisite graph.

Run the following command from the `hs` directory:

`$ runhaskell SvgParsing/parser.hs`


## Creating the Database
This generates a database file in the `hs/Database` directory from the Internet.

Run the following command from the `hs` directory:

`$ runhaskell Database/database.hs`


# Running the server!

Our final command is to start up the server. When the server is run, the CSS files are automatically regenerated.

```
$ cd hs
$ runhaskell server.hs
```

Now open up your browser and navigate to `http://localhost:8000/graph`. Hopefully, you'll see *Courseography*!