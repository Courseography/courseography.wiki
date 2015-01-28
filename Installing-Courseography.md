Courseography should be pretty easy to install, and should run on any platform. Let me know if you have any problems!

# Software Dependencies

- Python 3 (3.4.2 preferred)
    - Additional modules: Beautiful Soup and xlrd. Easiest way to install is using pip:

        ```
        $ pip install beautifulsoup4
        $ pip install xlrd
        ```
      I strongly recommend you download Python 3.4 - it comes with pip.
      
- Haskell (2014.2.0.0 preferred) -- for installation details, see https://www.haskell.org/platform/linux.html
    - Additional modules: happstack, blaze-html, blaze-svg, clay, persistent, persistent-sqlite, persistent-template, pandoc. Easiest way to install is using cabal:

        ```
        $ cabal update # Update the package manager
        $ cabal install happstack
        $ cabal install blaze-html
        $ cabal install blaze-svg
        $ cabal install clay
        $ cabal install persistent
        $ cabal install persistent-sqlite
        $ cabal install persistent-template
        $ cabal install pandoc
        ```
        or
        ```
        $ cabal update # Update the package manager
        $ cabal install happstack blaze-html blaze-svg clay persistent persistent-sqlite persistent-template pandoc
        ```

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
- Sent me an email with your Github account

# Installation
In the Courseography repository, we're currently doing all of our work in the `happstack` branch. You first need to switch over to that branch:

```
$ git checkout happstack
```

Now you'll have to run some scripts to generate some files.

## Web Parsing

The main script to run is in `utilities/web_parsing`. To do run this part, you'll need master.xlsx (contact me).
This is the part that requires the Python modules listed above.

```
$ cd utilities/web_parsing
$ python3 main.py <path to master.xlsx> # This populates res/courses
$ python3 main.py --dcstime "" # This creates res/timetable.html
```

## Creating the Database
This generates a database file in the `hs/database` directory from the files in `courseography/res/courses/`.

Run the following command from the `database` directory:
```
$ runhaskell database.hs
```

## Generating the Graph
This generates a Haskell file that will generate the SVG for the prerequisite graph. Run the following command from the `courseography` directory.

```
$ python3 setup.py
```

# Running the server!

Our final command is to start up the server. When the server is run, the CSS files are automatically regenerated.

```
$ cd hs
$ runhaskell -idatabase server.hs
```

Now open up your browser and navigate to `http://localhost:8000/graph`. Hopefully, you'll see *Courseography*!