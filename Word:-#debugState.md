( -- n )

Gets the thread-local-storage variable for the current debug state. Possible states:

* 0: do not debug
* 1: debug line by line
* 2: run through the code, stop on breakpoints
* 3: stepping over a word

States:

## Notes

The debug-state is thread specific. This means that during debugging other threads will run ahead - this may not be intended behaviour and the debug state might need to be a global variable.

## See also

* [[#DEBUG|Word: #debug]]

* [[#DEBUGSTATE|Word: #debugState]] ( -- n )

* [[#REMBP|Word: #remBP]] ( n $word -- )

* [[#SDEBUG|Word: #sdebug]]

* [[#SETBP|Word: #setBP]] ( n $word -- )

* [[#TOGBP|Word: #togBP]] ( n $word -- )