# This page is out of date and shouldn't be used. Please follow the setup instructions in the [README](https://github.com/Courseography/courseography/blob/master/README.md).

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

- Send David a message on the [DCS Projects Slack](https://uoft-cs-projects.slack.com) with your Github account.

## Manual Setup

### Software Dependencies
First, install both of the following.

#### [Stack](https://docs.haskellstack.org/en/stable/README/)
* We use this to manage the installation of the Courseography project's Haskell code.

On **Windows**, install [Chocolatey](https://chocolatey.org/install).

On **Mac**, install [Homebrew](https://brew.sh/).

Then, open a terminal (in Windows, run as Administrator) and run 
```
$ scripts/setup_<your os>
```
*Note*: this is a script intended for beginners; you may wish to read through the script and run modified commands to suit your own needs.

#### [ImageMagick](http://www.imagemagick.org/script/download.php)

**Windows**

http://www.imagemagick.org/script/download.php

**Linux**

* [RedHat/Fedora (RPM based)](http://www.imagemagick.org/script/download.php)
* Ubuntu: `sudo apt install imagemagick`

	* Note that `librsvg` is required by ImageMagick for converting SVG to PNG.

**OS X**

Install `librsvg` first with 

```$ brew install librsvg```.

Then, install ImageMagick with librsvg using the formula 

```$ brew install imagemagick --with-librsvg```

#### A LaTeX distribution
* **Mac**: [MacTex](http://www.tug.org/mactex/)
* **Linux and Windows**: TeX Live or MikTeX

### Building Courseography

You'll need to build courseography before running it. Open a terminal and go to the courseography folder you cloned from GitHub.

```shell
$ cp app/DevelopmentConfig.hs app/Config.hs
$ mkdir db
$ stack setup
$ stack build
```

The first `stack` command installs GHC, the Haskell compiler. The second compiles the entire project, as well as all of its dependencies. Both of these will take a long time the very first time you do it.

After this is done, courseography will be compiled and can be run. There are a just a few remaining initial setup steps.

### Parsing the SVG for the Graph
The following command parses the SVG to create the prerequisite graph. This also generates a database file (e.g. `database2015.sqlite3`) in the `db/` directory containing information about the prerequisite graphs.

```shell
$ stack exec courseography graphs
```

### Parsing Course Information
The following command parses the Faculty of Arts & Science calendar and timetable and inserts the information into the database.

```shell
$ stack exec courseography database
```

### Generating the CSS
Run the following command (again, in your main courseography folder). This will generate a file called `app.css` in `public/style` that contains all the CSS for Courseography. 

```shell
$ stack exec courseography css
```

### Running the server!

Our final command is to start up the server. 

```
$ stack exec courseography
```
Alternatively, you can also run
```bash
$ yarn start
```

Now open up your web browser and navigate to `http://localhost:8000/graph`. Hopefully, you'll see *Courseography*!