# These are the commands accepted by the interpreter module

The following commands can be used over the core by using the "console" application, and are also used to send data from the client to the server.

The syntax used is based on bash's, and so, commands are run as `COMMAND ARG1 ARG2 ... ARGn`, that is, command name goes first, followed by space-separated arguments. If spaces are required in an argument, encase it in quotation marks. e.g. `command "john doe"`.

All the return values are strings (printed on the console). Some of them might occasionally be error messages.

Todo: make output easier to parse, specifically, when it is or not an error.
Idea: add optional flag to specify if output should be computer or human formatted.

# Command list

### Add

`add YEAR MONTH DAY STARTHOUR STARTMINUTE ENDHOUR ENDMINUTE TITLE [-d DESC] [-c COLOR] [-t TAG1 TAG2 ...]`

#### Function
Adds to the database a block with the given arguments. The times are given as numbers. The color is given in hexadecimal format red green blue (see examples).

#### Return value
Returns the id of the block added, in decimal format

#### Examples
`add 2018 1 1 12 00 13 30 Lunch`

This is the most basic example.

`add 2018 12 24 23 00 24 00 "Christmas unboxing" -d "It's almost christmas. Go near the tree to ready for midnight!" -c FF0000 -t christmas gifts important`

Shows off all the features. Quotation marks for grouping text. Has a red color, description, and three tags.

### Remove

`remove ID`

#### Function
Removes the block of the given id

#### Return value
None.

### List

`list`

#### Function
Lists the saved blocks

#### Return value
The blocks are pretty printed, one in each line. Not to be used for computer purposes.

### ListDay

`listDay YEAR MONTH DAY`

#### Function
Lists the saved blocks for the given day

#### Return value
Like `list`, but only that day

### ListDayJSON

`listDayJSON YEAR MONTH DAY`

#### Function
Lists the saved blocks in a computer readable manner

#### Return value
A JSON string, representing a list of the blocks in a javascript-compatible manner. For details on the format, see the blocks page of the wiki.

### Save

`save FILENAME`

#### Function
Saves the schedule in memory to a file

#### Return value
None.

### Load

`load FILENAME`

#### Function
Loads a saved schedule. Caution: erases all data in memory.

#### Return value
None.

