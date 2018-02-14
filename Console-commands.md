# These are the commands accepted by the interpreter module

The following commands can be used over the core by using the "console" application, and are also used to send data from the client to the server.

The syntax used is based on bash's, and so, commands are run as `COMMAND ARG1 ARG2 ... ARGn`, that is, command name goes first, followed by space-separated arguments. If spaces are required in an argument, encase it in quotation marks. e.g. `command "john doe"`.

All the return values are strings (printed on the console). Some of them might occasionally be error messages.

Todo: make output easier to parse, specifically, when it is or not an error.
Idea: add optional flag to specify if output should be computer or human formatted.

# Command list

### Add

`add YEAR MONTH DAY STARTHOUR STARTMINUTE ENDHOUR ENDMINUTE DESC`

Notice: to be reviewed, as not enough information is given by far!

#### Function
Adds to the database a block with the given arguments. The times are given as numbers. The placeholder color is blue. (0x0000FF)

#### Return value
Returns the id of the block added, in decimal format

Todo: pay attention to the time zone this is located in, as we will indubitably run into problems with this in the long run. As of right now, the used time zone is UTC.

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

