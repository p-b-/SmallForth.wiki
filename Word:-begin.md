# Begin

Begin is an immediate word, and must be part of a colon definition.  It marks the start of a loop:

* BEGIN xxx ( f -- ) UNTIL
* BEGIN xxx AGAIN
* BEGIN xxx ( f -- ) WHILE yyy REPEAT

Where xxx and yyy represent other words, and ( f -- ) represent a flag on the stack to be consumed.