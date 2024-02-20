( b -- )

These words are immediate words, which must be executed as part of a colon definition.

`if xxx then yyy`

Based on the flag on the stack, execution either continues after the `if` statement to the xxx (if true), or jumps (if false) to after the `then` statements yyy. Execution of the true path continues on to yyy `then` statements.

`if xxx then yyy else zzz`

Based on the flag on the stack, if true, xxx is executed. If false, yyy is executed. zzz is executed after these statements.

## Examples

`: printTruth if " truth " else " falsehood " then . cr ;`