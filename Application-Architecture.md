Courseography is comprised of a _web service_ ([[Happstack]]) and _web browser frontend_ (_**work-in-progress on the [react-graph](https://github.com/Courseography/courseography/tree/react-graph) branch**_: [[React & Flux|React & Flux: Overview]]), whose responsibilities are outlined below:

## Happstack web service

The Happstack web service is responsible for three main tasks:

#### Serving HTTP requests

#### Parsing & storing U of T course data

#### Generating graph SVGs from the U of T course data

## Browser frontend

The JavaScript browser frontend is responsible for:

#### Fetching & rendering graph SVGs to the DOM

#### Fetching & storing course data from the web service

#### Handling user interactions

+ HS
  + Database
    + JsonParser
    + Tables.hs
    + data80.sqlite3
    + database.hs: instantiates database that holds courses. Converts json information created by web-parsing into sqlite database objects.
  + AboutResponse.hs: function that returns the "About" html page
  + CssGen.hs: Creates css files for all pages.
  + Database.hs: data types used to represent courses in database. 
  + GraphResponse.hs: function that returns timetable or grid page.
  + MakeElements.hs: a collection of funtions that are used to create various types of html tags, also contains links to css files used by each page.
  + MasterTemplate.hs: creates a skeletal structure of the html page used for both planner and timetable
  + Scripts.hs : two seperate functions for creating all script tags for planner and timetable pages
  + Server.hs: instantiates the server
+ JS
  + Common
    + Objects
      + course.js
      + section.js
    + Utilities
      + util.js
    + cookieHandler.js
  + Graph
    + Objects
    + Tabs
    + Utilities
    + create_data.js
    + modal.js
    + mouse_events.js
    + parse_graph.js 
    + setup.js
  + Grid
    + generate_grid.js
    + mouse_Events.js
    + setup.js
    + timetable_util.js
+Res
  + Courses
  + Graphs
  + Ico
  + Img
  + video-js
  + courses.txt
  + fastimetable2014.csv
  + full_graph.jpg
  + timetable.html
  + timetable2014.csv
+ Style
  + Common
    + common.css
+Utilities
  + Svg_parsing
    + bool_node.py: creates bool (and or) svg elements
    + get-pip.py
    + label.py: inserts course names into course rectangle nodes
    + path.py: class for converting svg paths to haskell equivelant
    + rect.py: class for converting svg course rectangles to haskell equivelant
    + region.py: class for converting svg course regions to haskell equivelant
    + svg_parser.py: uses previous files to convert graph_regions.svg into haskell equivelant(SVGGen.hs).
  + Web_parsing
    + calendarParser.py: parsed artsci calendar with outdated HTMLParser library
    + dcsTimeTableParser.py: adds information about the department of computer science's timetable from master.xlsx since the artsci calendar is out of date.
    + enrolParser.py: finds out number of people enrolled in each course
    + faculty.py: list of all faculty member's websites
    + fasCalendarParser.py: parses artsci calendar using beautifulSoup. Creates a single filed containing a json object for each course. Creates a master list of courses -- courses.txt -- which lists names of all course files created.
    + fasTimetableParser.py: parses artsci timetable and places information in fastimetable2014.csv
    + grid.py: list of functions for creating the timetable planner gride
    + main.py: connects all web-parsing components togethor, generates all course and timetable related information.
    + ttparser.py: a Class that transfers the scraped information from a website or excel file into useable class information. Used to connect the artsci timetable information and the more up to date computer science information found in master.xlsx
+ setup.py: python script, runs svg_parser and CssGen to create svg and css files.