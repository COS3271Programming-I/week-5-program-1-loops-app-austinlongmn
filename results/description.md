# Loops App Description

In this program, we have a `main` function that first declares a variable `i` (a
common name for counter variables) as an integer. Then, there is a for loop with
these expressions: `i=1`, `i<5000`, and `i=2*i+1`. When the loop starts, it
first runs the initialization statement (`i=1`), which assigns the value 1 to
`i`. Then, it evaluates the second expression (`i<5000`), which is true, so it
runs the statements in the loop, which prints "Count is: 1". Then, the loop
executes the increment statement (`i=2*i+1`). This doubles `i`, adds `1` to that
value, then assigns `i` to that value. `2*1+1` evaluates to `3`, so `i` is now
`3`. Next, the JVM evaluates the conditional again, which is still true
(`3<5000`). The process repeats until `i` is greater than 5000. Once that
happens, the program exits without executing the statements one last time.
