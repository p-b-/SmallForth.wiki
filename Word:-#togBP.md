( n $word -- )

Toggle the breakpoint at Instruction Pointer n, for word $word. If there is no breakpoint at that IP, an exception is thrown.


## See also

* [[#DEBUG|Word: #debug]]

* [[#DEBUGSTATE|Word: #debugState]] ( -- n )

* [[#REMBP|Word: #remBP]] ( n $word -- )

* [[#SDEBUG|Word: #sdebug]]

* [[#SETBP|Word: #setBP]] ( n $word -- )

* [[#TOGBP|Word: #togBP]] ( n $word -- )