math.js will also be available at https://github.com/aantthony/javascript-cas when and if it becomes large.

###Structure
* Mathematical expressions are represented as an Array, where the elements are the arguments of the n-ary operator, and the operator is defined by the "type" property of the array. The elements are also mathematical expressions. Hence it is recursively defined until an array with its type equal to variable, constant, or number is reached.

###Operators
* **sum**mation is an n-ary operator. Inverse: minus each
* **product** is an n-ary operator. Inverse: raise each to the power of -1
* **power** is an n-ary operator. currently only a binary one for javascript toString(0,javascript=true) Inverse: function:log
* ** tetration** is an n-ary operator. not necessary. Inverse: ?
* **function** is an n-ary operator, of pre-defined n for a given function. This could be for example: log, sin, cos, or W, or the factorial function. Unless factorial should be separate.
* Minus (no eqtype) Expressed as multiplication by negative 1, or where possible, changing the sign of the first **number** in the array. (first means the first without going down deeper into the array)

#Solving
##Inverse
###Method
* alert(p("x+3*2").inverse())