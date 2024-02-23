# All words

Note, this isn't actually all the words yet. prebuiltwords.cpp contains the full list.

[[AGAIN|Word: begin]] ( -- )

[[ALLOT|Word: allot]] ( n -- )

[[AND|Word: and]] ( b1 b2 -- b1 && b2 )

[[ARRAY_TYPE|Word: array_Type]]

[[BEGIN|Word: begin]] ( -- )

[[CALL|Word: call]] ( n obj -- )

[[CLEAR|Word: clear, rclear]] ( [...] -- )

[[CONSTANT|Word: constant]]

[[CONSTRUCT|Word: construct]]

[[CR|Word: cr]] ( -- ) 

[[DEFINE|Word: define]]

[[DEPTH|Word: depth]]

[[DO|Word: do loop]] ( n m -- )

[[DOCOL|Word: docol]]

[[DOES>|Word: does]]

[[DROP|Word: drop]] ( el1 -- )

[[DUP|Word: dup]] ( el -- el el )

[[DUP2|Word: dup2]] ( el -- el el el )

[[ELAPSEDSECONDS|Word: elapsedSeconds]]

[[ELSE|Word: if then else]]

[[EMIT|Word: emit]]

[[EXCEPTION|Word: exception]]

[[EXECUTE|Word: execute]]

[[FALSE|Word: false]]

[[FETCHLITERAL|Word: fetchLiteral]]

[[HERE|Word: here]]

[[(HERE)|Word: (here)]]

[[I|Word: do loop]] ( -- iteration var )

[[IF|Word: if/then/else]] ( b -- )

[[ISOBJECT|Word: isObject]] ( el -- b )

[[ISPTER|Word: isPter]] ( el|pter -- b )

[[JUMP|Word: jump]]

[[JUMPONFALSE|Word: jumpOnFalse]]

[[JUMPONTRUE|Word: jumpOnTrue]]


[[LITERAL|Word: literal]]

[[#LITERAL|Word: #literal]]

[[LOOP|Word: do loop]]

[[NIP|Word: nip]] ( el1 el2 - el2 )

[[NEXT|Word: next]]

[[NOT|Word: not]] ( b -- !b )

[[OR|Word: or]] ( b1 b2 -- b1 || b2 )

[[OVER|Word: over]] ( el1 el2 -- el1 el2 el1 )

[[POSTPONE|Word: postpone]]

[[(POSTPONE)|Word: (postpone)]]

[[PSD|Word: psd]] ( -- )

[[PTOP|Word: ptop]] ( el - el )

[[RCLEAR|Word: clear, rclear]] ( r[...]  -- )

[[RDEPTH|Word: rdepth]]

[[REVEAL|Word: reveal]]

[[ROT|Word: rot]] ( el1 el2 el3 -- el2 el3 el1 )

[[-ROT|Word: reverse rot]] ( el1 el2 el3 -- el3 el1 el2 )

[[SEE|Word: see]] ( $word -- )

[[SPACE|Word: space]] ( -- )

[[SPACES|Word: spaces]] ( n -- )

[[STACKREVEAL|Word: stackReveal]]

[[SWAP|Word: swap]] ( el1 el2 -- el2 el1 )

[[TDEPTH|Word: tdepth]]

[[THEN|Word: if then else]]

[[TOCHAR|Word: toChar]] ( n -- c )

[[TOFLOAT|Word: toFloat]] ( n|$ -- f )

[[TOINT|Word: toInt]] ( f|$|c -- n )

[[TRUE|Word: true]]

[[TUCK|Word: tuck]] ( el1 el2 -- el2 el1 el2 )

[[TYPE|Word: type]] ( el -- typeof(el) )

[[UNLOOP|Word: unloop]]

[[UNTIL|Word: begin]]

[[UPDATEFORWARDJUMP|Word: updateForwardJump]]

[[VARIABLE|Word: variable]]

[[WHILE|Word: begin]]

[[XOR|Word: xor]]

[[+LOOP|Word: do loop]]

[[2DROP|Word: 2drop]] ( el1 el2 -- )

[[2DUP|Word: 2dup]] ( el1 el2 -- el1 el2 el1 el2 )

[[2NIP|Word: 2nip]] ( el1 el2 el3 el4 -- el3 el4 )

[[2OVER|Word: 2over]] ( el1 el2 el3 el4 -- el1 el2 el3 el4 el1 el2 )

[[2ROT|Word: 2rot]] ( el1 el2 el3 el4 el5 el6 -- el3 el4 el5 el6 el1 el2 )

[[2SWAP|Word: 2swap]] ( el1 el2 el3 el4 -- el3 el4 el1 el2 )

[[2TUCK|Word: 2tuck]] ( el1 el2 el3 el4 -- el3 el4 el1 el2 el3 el4 )

[[-2ROT|Word: reverse 2rot]] ( el1 el2 el3 el4 el5 el6 -- el5 el6 el1 el2 el3 el4 )

[[.|Word: .]] ( element -- )

[[,|Word: ,]]

\] [[start compilation|Word: start compilation]]

\[ [[End copmilation|Word: end compilation]]

[[.rs|Word: .rs]]  ( r[n...] -- r[n...] )

[[.s|Word: .s]] ( [elements] -- [elements] )

[[.ts|Word: .ts]]  ( t[elements] -- t[elements] )

[[@|Word: @]] ( pter -- *pter )

[[!|Word: !]] ( value pter -- )

[[!INWORD|Word: !inWord]]

[[\`|Word: \`]] ( -- address of word )

[[#DEBUG|Word: #debug]]

[[#DEBUGSTATE|Word: #debugState]] ( -- n )

[[#REMBP|Word: #remBP]] ( n $word -- )

[[#s|Word: #s]] ( el -- $ )

[[#SDEBUG|Word: #sdebug]]

[[#SETBP|Word: #setBP]] ( n $word -- )

[[#TOGBP|Word: #togBP]] ( n $word -- )

[[#refCount|Word: #refCount]] ( obj|pter - obj|pter )

[["|Word: "]]
