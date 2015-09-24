Welcome to the JSSheets wiki!
=============================

Basics
------

Click on a cell and type in a number, to set it to that value.

`0` -> `123`


To make a comment, simply start the cell with a `#`.

`#Hello` (Will show as `Hello` in the cell editor)

Equations
---------

#### Equation Syntax
```
Equation Declaration
| Equation in use
| |  Cell Reference
| |  | Seperator
| |  | |Value reference
v v  v vv
=ADD(A1 5) (Will return the sum of `A1` and `5`)
```

You can also reference an array of cells like so.

`=ADD(A1:A3)` (Will return the added values of `A1`, `A2`, and `A3`)

To set a cell's value to another cell's value, use the following syntax.

`=D8`  (Will return the value of `D8`)

**See (Equations)[https://github.com/tripplyons/JSSheets/wiki/Equations] for a list of equations.**