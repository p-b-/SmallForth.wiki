# Do/Loop/+Loop

Do is an immediate word, and must be part of a colon definition.  It marks the start of a loop:

* ( n m -- ) DO xxx LOOP
* ( n m -- ) DO xxx ( p -- ) +LOOP 

Where xxx represents other words, and n and m represent the max the loop counter will get to, and m will the loop counter start.

p (for +LOOP) is an increment to the iteration variable, which is 1 for LOOP.

## Example

`: countToTen 10 0 do i . cr loop ;`

This will count up to 10, but not including 10.  Note the `i` word outputs the current iteration value.

## See also:

[[Begin loop|Word: begin]]
[[unloop|Word: unloop]]
[[i|Word: i]]
[[leave|Word: leave]]