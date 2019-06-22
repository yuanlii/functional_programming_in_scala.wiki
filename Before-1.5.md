### Difference: Call by name vs. Call by value
- by default, scala using call-by-value, but can specify call-by-function if needed. The reason scala chooses call-by-value is because that it avoids the duplicated execution while in call-by-name. Below is an example of how to specify call-by-name using '=>' in scala.
```
def constone (x: Int, y:=> Int)= 1
```
### Conditional Expressions
```scala
def abs(x: Int) = if(x>=0) x else -x
```
In scala, if...else..is used as an expression, instead of a statement (by statement, I mean would need to set a variable and return a variable).

Syntax of scala is similar to Java, such as:
```
true false # constants
!b # negation
b && b # conjunction
b || b # disjunction
```
```
and (x,y) == x && y
or (x,y) == x || y
```

further understanding:
(e if an arbitrary expression)
```
! true -> false
! false -> true
true && e -> e
false && e -> false
true || e -> true
false || e -> e
```
which is called "short circuit evaluation".

An example:
```
if (B) e1, else e2
```
can have two situations:
```
#1
if (true) e1, else e2 --> e1
```
```
#2
if (false) e1, else e2 -> e2
```

### Two Definition Forms
1. "def" - call by name
2. "val" - call by value



