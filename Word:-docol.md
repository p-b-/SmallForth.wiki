This is the word that executes all colon definitions.

It does not take any state from the stack, instead it takes what has been pushed into the current threads pExecState object - the pExecBody (array of WordB odyElements* s) and ip (instruction pointer into this pExecBody) and executes it.

It returns if an exception is thrown, or if the EXIT word is called.