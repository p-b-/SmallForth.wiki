( value pter | -- )

Pokes the value into the location marked by pter.


## Example

`10 VARIABLE CTER`

Creates a word called CTER, that pushes a pter to a value of 10 to stack.

`CTER`

Pushes a pter to 10 onto the stack

`15 !`

Pokes 15 into the variable CTER

## See also
* [[@|Words: @]]
* [[VARIABLE|Word: variable]]