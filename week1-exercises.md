### Exercise 1: Pascal's triangle
```scala
 /**
   * Exercise 1
   */
    def pascal(c: Int, r: Int): Int = 
      if (c==0 || c==r) 1 
      else pascal(c-1,r-1) + pascal(c,r-1)
```

### Exercise 2: parenthesis checker
- [reference](https://gist.github.com/ngocdaothanh/3764694)
- scala List().indexOf() method: [reference](https://stackoverflow.com/questions/17873698/finding-the-index-of-an-element-in-a-list-scala)
```
scala> List("Mary", "had", "a", "little", "lamb").indexOf("little")
res0: Int = 3
```
 
```scala
  /**
   * Exercise 2
   */
    def balance(chars: List[Char]): Boolean = {
      def check(chars: List[Char], num: Int): Boolean = {
        if (chars.isEmpty){
          num == 0
        }
        else {
          val head = chars.head
          val n = 
            if(head=='(') num + 1
            else if (head == ')') num - 1
            else num
          
          if (num >= 0) check(chars.tail, n)
          else false
      }
   } 
   check(chars,0)
}
```

### Exercise 3: Count change
- [reference](https://gist.github.com/jasonicarter/63ddf092750c9493dfc546f151e14189)
```scala
  /**
   * Exercise 3
   */
    def countChange(money: Int, coins: List[Int]): Int = {
     def loop(money: Int, coins: List[Int]): Int = {
       if (money < 0 || coins.isEmpty) 0
       else if (money == 0) 1
       else loop(money, coins.tail) + loop(money - coins.head, coins)
     }
     loop(money, coins)
}
```

### entire homework:
```scala
package recfun

object Main {
  def main(args: Array[String]) {
    println("Pascal's Triangle")
    for (row <- 0 to 10) {
      for (col <- 0 to row)
        print(pascal(col, row) + " ")
      println()
    }
  }

  /**
   * Exercise 1
   */
    def pascal(c: Int, r: Int): Int = 
      if (c==0 || c==r) 1 
      else pascal(c-1,r-1) + pascal(c,r-1)
  
  /**
   * Exercise 2
   */
    def balance(chars: List[Char]): Boolean = {
      def check(chars: List[Char], num: Int): Boolean = {
        if (chars.isEmpty){
          num == 0
        }
        else {
          val head = chars.head
          val n = 
            if(head=='(') num + 1
            else if (head == ')') num - 1
            else num
          
          if (num >= 0) check(chars.tail, n)
          else false
      }
   } 
   check(chars,0)
}
        

  /**
   * Exercise 3
   */
    def countChange(money: Int, coins: List[Int]): Int = {
     def loop(money: Int, coins: List[Int]): Int = {
       if (money < 0 || coins.isEmpty) 0
       else if (money == 0) 1
       else loop(money, coins.tail) + loop(money - coins.head, coins)
     }
     loop(money, coins)
}
}


```