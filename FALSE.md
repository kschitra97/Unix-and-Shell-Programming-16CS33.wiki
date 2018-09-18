# Welcome to the Unix-and-Shell-Programming-16CS33 wiki!
## false command

false
"Do nothing, and fail."

The false command's sole purpose is to return an exit status indicating failure. It is useful when you want part of a command pipeline or conditional expression to always fail.

Syntax
false [anything ...]
When provided no arguments, false fails.

When provided any number of arguments, false fails.

Exit status

The false command always returns 1, representing "false" or "failure".

Examples
false
Outputs nothing, with an exit status of 1.

false true maybe-true maybe-false "possibly partly true" 6 file.jpg -t -x
Outputs nothing, with an exit status of 1.

You can verify the exit status by checking the value of the special shell variable ?, which contains the exit status of 

![](https://github.com/kschitra97/Unix-and-Shell-Programming-16CS33/blob/master/falsecommand.png?raw=true)


![](https://github.com/kschitra97/Unix-and-Shell-Programming-16CS33/blob/master/Screenshot%20(80).png)