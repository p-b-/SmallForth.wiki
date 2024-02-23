( n $word -- )

Remove a breakpoint from Instruction Pointer n, for word $word. If there is no breakpoint there, an exception is thrown.


## See also

* [[#DEBUG|Word: #debug]]

* [[#DEBUGSTATE|Word: #debugState]] ( -- n )

* [[#SDEBUG|Word: #sdebug]]

* [[#SETBP|Word: #setBP]] ( n $word -- )

* [[#TOGBP|Word: #togBP]] ( n $word -- )