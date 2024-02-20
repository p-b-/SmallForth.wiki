Immediate word

Pushes the current 'dictionary pointer' to the stack.

As this implementation does control a block a memory, what it actually pushes is the body size of the current word being created. This is the IP (instruction pointer) of the next word to be compiled into the word, and is used for jumping.

## See also
* [[(HERE)|Word: (here)]]