# Requirement Parsers
## Background
This documentation specifies the string patterns each parser in [`/app/WebParsing/ReqParser.hs`](https://github.com/Courseography/courseography/blob/master/app/WebParsing/ReqParser.hs) accepts in [Extended Backus-Naur Form (EBNF)](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form).
The main notations used are

Notation | Meaning
:-:|:-:
`a \| b` | a or b
`a, b` | a followed by b
`a - b` | a but not b
`n * a` | n number of a's
`"..."` | string literal (case insensitive<sup>[[1]](#footnotes)</sup>)
`[...]` | optional
`{...}` | 1 or more
`(...)` | grouping

In addition, some logic cannot be represented in EBNF,
and are therefore described in plain English and expressed as `? ... ?`.

In terms of precedence, `-` > `,` > `|`.
This means `a, b | c, d` translates to "(`a` followed by `b`) or (`c` followed by `d`)"
not "`a` followed by (`b` or `c`) followed by `d`".

## Accepted strings
#### Predefined symbols
Symbol | Accepted string
-:|-
space | `" "`
digit | `"0" \| "1" \| "2" \| "3" \| "4" \| "5" \| "6" \| "7" \| "8" \|" 9"`
letter | `? all upper and lower case english letters ?`
character | `? all ASCII characters ?`

#### Parsers
Note: The parsers do not necessarily return the strings that they accept.
For example, `gradeParser` may accept `"(73%), and"` but would only return `73`.

Parser | Accepted string
-:|-
fromSeparator | `[{space}], ("of any of the following:" \| "of" \| "from the following: " \| "from the" \| "from:" \| "from" \| "at the" \| "at" \| "in")`
completionPrefix | `("Completion of at least" \| "Completion of a minimum of" \| "Completion of" \| "have completed" \| "At least one additional" \| "At least one" \| "At least" \| "Any" \| "a"), {space}`
cgpaPrefix | `("and will normally have a CGPA of at least" \| "with a CGPA of at least" \| "with a minimum cGPA of" \| "and a minimum cGPA of" \| "and minimum cGPA of" \| "a CGPA of at least" \| "a minimum cGPA of" \| "minimum cGPA of" \| "with" \| "cGPA"), {space}`
programPrefix | `("admission to" \| "enrolment in the" \| "enrolment in an" \| "enrolment in a" \| "enrolment in"), {space}`
degreeType | `[{space}], ("major \| "minor" \| "specialist"), [{spaces}]`
programSuffix | `[{space}], ("program of study" \| "program")`
fceSeparator | `"FCE", ["s"], ["."] \| "credit", ["s"] \| "full-course equivalents" \| "additional credit", ["s"], [{space}]`
includingSeparator | `[","], [{space}], "including"`
lParen | `"("`
rParen | `")"`
orSeparator | `"/" \| "or" \| ", or"`
andSeparator | `", and" \| ", an additional" \| ", additional" \| "," \| "and" \| "; and" \| "." \| ";" \| "&" \| "+" \| "plus"`
progGroupSeparator | `("," \| space, "or a" \| space, "or"), space`
progOrSeparator | `space, "or in a", space`
oneOfSeparator | `("one of either" \| "one of the following" \| "at least one of" \| "one of" \| "1 of" \| "at least 1 of"), [":"]`
creditsParser | `[{space}], {digit}, [".", {digit}]`
percentParser | `2 * digit, ? not followed by another digit ?, ["%"]`
letterParser | `("A" \| "B" \| "C" \| "D" \| "E" \| "F"), ? not followed by another letter ?, ["+", "-"]`
infoParser | `{character - ")"}, ")"`
gradeParser | `((lParen, (percentParser \| letterParser), rParen) \| percentParser \| letterParser), (andSeparator \| orSeparator \| space \| "(" \| ")" \| "," \| "/" \| ";")`
coBefParser | `["an" \| "a " ? not followed by "in" ?], [{space}], [("minimum grade" \| "minimum mark" \| "minimum" \| "grade" \| "final grade" \| "at least"), [{space}], ["of"], [{space}]], gradeParser, [{space}], [{character - singleParser}], singleParser`
coAftParer | `singleParser, [{space}], lParen, [{character - ("(" \| ")" \| orSeparator \| andSeparator \| gradeParser ? not followed by digit or letter ?)}], [{character - rParen}], rParen`
cutoffParser | `coAftParser \| coBefParser`
parParser | `lParen, reqParser, rParen`
rawTextParser | `[{characters - (";" \| "\n")}]`
utsgCourseCodeParser | `3 * letter, 3 * digit`
utscCourseCodeParser | `4 * letter, 2 * digit`
courseIDParser | `(utsgCourseCodeParser \| utscCourseCodeParser), ("H" \| "Y"), digit`
singleParser | `courseIDParser`
justParser | `[{space}], courseIDParser, [{space}], [lParen, (percentParser \| letterParser \| infoParser), rParen]`
courseParser | `parParser \| cutoffParser \| justParser`
categoryParser | `[{space}], (fcesParser \| courseParser, cgpaParser, programOrParser, rawTextParser), [{space}]`
programParser | `[{space}], [{character - (degreeType \| programSuffix \| progGroupSeparator \| progOrSeparator \| "." \| ";)}]`
(helper) oneOfParser p<sup>[[2]](#footnote)</sup> | `[{space}], oneOfSeparator, [{space}], p, [{(orSeparator \| andSeparator), p}]`
(helper) orParser p<sup>[[2]](#footnote)</sup> | `p, [{orSeparator, p}];`
(helper) andParser p<sup>[[2]](#footnote)</sup> | `p [{andSeparator, (? oneOfParser p ? \| ? orParser p ?)}]`
programGroupParser | `programParser, [{progGroupSeparator, programParser}], degreeType, [{orSeparator, degreeType}], [degreeType \| programSuffix]`
programOrParser | `[{space}], programPrefix, programGroupParser, [{progOrSeparator, programGroupParser}]`
fcesParser | `[completionPrefix], creditsParser, [departmentParser], [{space}], fceSeparator, [includingSeparator, ? andParser categoryParser ?], [fromSeparator], [{space}], [anyModifierParser], modAndParser`
fcesModifiersParserNoRaw | `courseAsModParser \| levelParser \| departmentParser`
fcesModifiersParser | `fcesModifiersParserNoRaw \| rawModifierParser`
modAndParser | `fcesModifiersParser, {[fromSeparator], fcesModifiersParserNoRaw}`
courseAsModParser | `? andParser courseParser ?`
levelParser | `[{space}], 3 * digit, ["+"], (space \| "-"), "level", [{space}], [courseLiteralParser], ["or higher"]`
departmentParser | `[{space}], {character - (courseLiteralParser \| fceSeparator \| orSeparator \| andSeparator \| fromSeparator)}, [courseLiteralparser]`
rawModifierParser | `[{space}], {character - ([{space}], (andSeparator \| orSeparator))}`
anyModifierParser | `"any", {space}, ("field" \| "subject"), [{space}]`
cgpaParser | `[cgpaPrefix], creditsParser, [{space}], ["cGPA"], [{space}], {character - ([{space}], (andSeparator \| orSeparator))}`
reqParser | `? andParser categoryParser ?`

## Examples
Parser | Example accepted string
-:|-
fromSeparator | `" of any of the following:"`
completionPrefix | `"completion of at least"`
cgpaPrefix | `"a cGPA of at least "`
programPrefix | `"admission to"`
degreeType | `"major "`
programSuffix | `" program"`
fceSeparator | `"FCE."`
includingSeparator | `", including"`
lParen | `"("`
rParen | `")"`
orSeparator | `"/"`
andSeparator | `", and"`
progGroupSeparator | `" or a "`
progOrSeparator | `" or in a "`
oneOfSeparator | `"one of either:"`
creditsParser | `"12.0"`<br>`"4"`
percentParser | `"73%"`<br>`"85"`
letterParser | `"A-"`<br>`"B"`
infoParser | `"some information)"`<br>`"ecology and evolutionary biology)"`
gradeParser | `"(73%);"`<br>`"A-,"`
coBefParser | `"a minimum grade of 73%, and something something in MAT137Y1"`<br>`"75% in CSC236H1"`
coAftParer | `"MAT137Y1 (at least a 73%)"`<br>`"A in CSC236H1"`
cutoffParser | see `coBefParser` and `coAftParser`
parParser | `lParen, reqParser, rParen`
rawTextParser | `"permission of instructor"`<br>`"proficiency in C/C++"`
utsgCourseCodeParser | `"CSC207"`
utscCourseCodeParser | `"CSCB07"`
courseIDParser | `CSC207H1`<br>`"CHMA12H3"`
singleParser | see `courseIDParser`
justParser | `"CSC207H1 (A-)"`<br>`"STA220H1 (recommended)"`
courseParser | see `parParser`, `cutoffParser`, and `justParser`
categoryParser | see `fcesParser`, `courseParser`, `cgpqParser`, `pogramOrParser`, and `rawTextParser`
programParser | `"Health and Disease Studies"` `"International Relations"`
(helper) oneOfParser p | `" one of either: p, p and p"`
(helper) orParser p | `"p or p, p, p/p"`
(helper) andParser p | `"p or p and p/p"`
programGroupParser | `"Health and Disease Studies or a Computer Science specialist or major program"`<br>`"Computer Science or Mathematics Major or Specialist"`
programOrParser | `"Enrolment in the Psychology major program or in a History minor"`<br>`"Admission to International Relations Major or Specialist program"`
fcesParser | `"Completion of 1.0 credits at the 400-level"`<br>`At least 0.5 ENG credit"`<br>`"1.0 credits from the CSC courses"`
fcesModifiersParserNoRaw | see `courseAsModParser`,  `levelParser`, and `departmentParser`
fcesModifiersParser | see `fcesModifiersParserNoRaw` and `rawModifierParser`
modAndParser | `CSC courses from the 300-level`
courseAsModParser | `"CSC110Y1 and CSC111H1`
levelParser | `"200+ level"`<br>`"300-level or higher"`
departmentParser | `"CSC courses"`<br>`"Group B: Evolutionary"`
rawModifierParser | `""`<br>`"like rawTextParser but stops at and/or separators too"`
anyModifierParser | `"any subject"`
cgpaParser | `"A minimum CGPA of 1.0, completion of 10.0 credits and permission of the College Program Director"` <br> `"Minimum cGPA of 1.0 in CHM program courses."`<br>`"cGPA 1.0"`
reqParser | everything in [`app/ParserTests/ParserTests.hs`](https://github.com/Courseography/courseography/blob/master/app/ParserTests/ParserTests.hs)

## Footnotes
1. String literals are not case insensitive in EBNF by default,
  but for the simplicity of the documentation, assume they are :)
2. These are context-sensitive and therefore not EBNF.
  However, we use them here because they are not parsers.
  They are helper functions.