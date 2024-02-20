( n -- )

Allocate n cells (WordBodyElement* ) to the last created word. Used to create static arrays.

## Note

Once the last created word is executed and its pter pushed to the static, the last created word state variable is reset. This is to prevent allot moving the WordBodyElement** array and invalidating the pter.