### Exercise 2: trying...
- [reference](https://gist.github.com/ngocdaothanh/3764694)
- scala List().indexOf() method:
```
scala> List("Mary", "had", "a", "little", "lamb").indexOf("little")
res0: Int = 3
```
 
```scala
def balance(chars: List[Char]): Boolean = 
      def isbalance(chars :list[Char], stack: List[Char]): 
          if (chars.isEmpty) {stack.isEmpty}
          else if (char.first == '(') {
           isbalance(char.tails, stack + char.first)
          }
          else if (char.first == ')') { 
            NOT chars.isEmpty AND isMatching(chars.first, stack[-1]
            AND isbalance(chars.tails, stack.tails)
            }
          else {
            println("invalid character")
          }
    
    def isMatching():...
```