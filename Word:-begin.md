# Begin

Begin is an immediate word, and must be part of a colon definition.  It marks the start of a loop:

* BEGIN xxx ( b -- ) UNTIL
* BEGIN xxx AGAIN
* BEGIN xxx ( b -- ) WHILE yyy REPEAT

Where xxx and yyy represent other words, and ( b -- ) represent a boolean flag on the stack to be consumed. In the BEGIN/WHILE/REPEAT loop, continuation to yyy happens if the flag is true.