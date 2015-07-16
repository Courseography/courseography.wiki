Courseography should be pretty easy to install, and should run on any platform. Let me know if you have any problems!

## Getting set up with Git/Github
Depending on your background, work through the "Set Up Git" and "Fork A Repo" here: https://help.github.com/categories/bootcamp/

After you have finished working through the latter, you should have:

- A fork of the courseography repository associated in your Github account
- A copy of the repository on your local machine (e.g., in `~/courseography`)
- Your local repository should have two *remotes* (references to remote repositories, on Github). Check this by doing the following (this is the last step in the ["Fork a Repo" article](https://help.github.com/articles/fork-a-repo/)):

```shell
$ git remote -v
origin    https://github.com/YOUR_USERNAME/courseography.git (fetch)
origin    https://github.com/YOUR_USERNAME/courseography.git (push)
upstream  https://github.com/Courseography/courseography.git (fetch)
upstream  https://github.com/Courseography/courseography.git (push)
```

- [Send David an email](mailto:courseography@cs.toronto.edu) with your Github account

## Manual Setup

### Software Dependencies

Haskell (2014.2.0.0 preferred) -- for installation details, see <https://www.haskell.org/platform/index.html>

ImageMagick, which you can install from a [binary](http://www.imagemagick.org/script/binary-releases.php) or a software repository, where you should be able to find it under the name `imagemagick`.

### Building Courseography

You'll need to build courseography before running it:

```shell
$ cd hs
$ cabal update
$ cabal install --only-dependencies
```

This will update [cabal](https://www.haskell.org/cabal/), Haskell's "package manager" (-ish), and then download the necessary Haskell packages. This will take a while.

_Note: If you get an error when trying to install the ```diagrams``` package because of the dependency `arithmoi-0.4.1.1` not installing, and it won't let you ignore this dependency, you can use this command to install it:_

```shell
$ cabal install Diagrams --constrain "arithmoi -llvm"
```

Next, rename the **configuration file**:

```shell
$ cp DevelopmentConfig.hs Config.hs
```

After this is done, you can create a courseography executable:

```shell
$ cabal configure
$ cabal build  # creates dist/build/courseography/courseography(.exe)
```

But don't run it yet - there's a bit more setup to do.

### Parsing the SVG for the Graph
Run the following command from the `hs` directory. This will parse the SVG to create the prerequisite graph. This also generates a database file (e.g. `database2015.sqlite3`) in the `hs/Database` directory from the Internet.

```shell
$ cabal run graphs
```


### Parsing Course Information
Run the following command from the `hs` directory. This will parse the course calendar and timetable and insert the information into the database.

```shell
$ cabal run database
```

### Generating the CSS
Run the following command from the hs directory. This will generate a file called `app.css` in `public/style` that contains all the CSS for Courseography. 

```shell
$ cabal run css
```

### Running the server!

Our final command is to start up the server. 

The easiest way to do this is running another Cabal command:

```
$ cabal run
```

Now open up your web browser and navigate to `http://localhost:8000/graph`. Hopefully, you'll see *Courseography*!