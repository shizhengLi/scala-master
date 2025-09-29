# Scala函数式编程 - 柯里化、偏函数与闭包实现

## 1. 引言

Scala作为一门融合了面向对象和函数式编程的语言，其函数式编程特性是其核心竞争力之一。Scala支持一等函数、高阶函数、柯里化、偏函数和闭包等函数式编程概念。本文将深入探讨Scala函数式编程的核心概念和底层实现机制。

## 2. 一等函数与高阶函数

### 2.1 函数作为一等公民

在Scala中，函数是一等公民，可以像其他值一样被传递和操作：

```scala
// 函数字面量
val add = (x: Int, y: Int) => x + y
val multiply = (x: Int, y: Int) => x * y

// 函数作为参数
def applyOperation(x: Int, y: Int, operation: (Int, Int) => Int): Int = {
  operation(x, y)
}

// 使用
val result1 = applyOperation(5, 3, add)        // 8
val result2 = applyOperation(5, 3, multiply)   // 15

// 函数作为返回值
def createMultiplier(factor: Int): Int => Int = {
  (x: Int) => x * factor
}

val double = createMultiplier(2)
val triple = createMultiplier(3)

println(double(5))  // 10
println(triple(5))  // 15
```

### 2.2 高阶函数的模式

```scala
// 常见的高阶函数模式
trait List[+A] {
  def map[B](f: A => B): List[B]
  def filter(f: A => Boolean): List[A]
  def foldLeft[B](initial: B)(f: (B, A) => B): B
  def foreach(f: A => Unit): Unit
}

// 自定义高阶函数
def compose[A, B, C](f: A => B, g: B => C): A => C = {
  (x: A) => g(f(x))
}

def andThen[A, B, C](f: A => B, g: B => C): A => C = {
  (x: A) => g(f(x))
}

// 使用
val addOne = (x: Int) => x + 1
val double = (x: Int) => x * 2

val addThenDouble = compose(addOne, double)
val doubleThenAdd = andThen(addOne, double)

println(addThenDouble(3))  // 8
println(doubleThenAdd(3))  // 7
```

## 3. 函数柯里化

### 3.1 柯里化的基本概念

柯里化（Currying）是将接受多个参数的函数转换为一系列只接受一个参数的函数的过程：

```scala
// 普通函数
def add(x: Int, y: Int): Int = x + y

// 柯里化函数
def curriedAdd(x: Int): Int => Int = {
  (y: Int) => x + y
}

// 使用
val add5 = curriedAdd(5)
println(add5(3))  // 8
println(add5(10)) // 15

// Scala的柯里化语法糖
def curriedAdd2(x: Int)(y: Int): Int = x + y

val add6 = curriedAdd2(6) _
println(add6(4))  // 10
```

### 3.2 柯里化的实际应用

```scala
// 数据库操作示例
case class DatabaseConfig(url: String, user: String, password: String)

def createConnection(config: DatabaseConfig): String => Connection = {
  (query: String) => {
    // 模拟创建连接
    new Connection(s"Executing '$query' on ${config.url}")
  }
}

val config = DatabaseConfig("jdbc:mysql://localhost", "user", "pass")
val executeQuery = createConnection(config)

val result1 = executeQuery("SELECT * FROM users")
val result2 = executeQuery("SELECT * FROM orders")

// 配置管理的柯里化
def configureLogger(level: String)(format: String)(output: String): Logger = {
  new Logger(level, format, output)
}

val infoLogger = configureLogger("INFO") _
val infoConsoleLogger = infoLogger("[%s] %s") _
val finalLogger = infoConsoleLogger("console")

// 验证函数的柯里化
def validate[T](validator: T => Boolean)(value: T): Boolean = {
  validator(value)
}

val positiveNumberValidator = validate[Int](_ > 0) _
val stringNotEmptyValidator = validate[String](_.nonEmpty) _

println(positiveNumberValidator(5))        // true
println(positiveNumberValidator(-1))       // false
println(stringNotEmptyValidator("hello"))  // true
println(stringNotEmptyValidator(""))        // false
```

### 3.3 多参数柯里化

```scala
// 多参数柯里化
def curry[A, B, C, D](f: (A, B, C) => D): A => B => C => D = {
  (a: A) => (b: B) => (c: C) => f(a, b, c)
}

def uncurry[A, B, C, D](f: A => B => C => D): (A, B, C) => D = {
  (a: A, b: B, c: C) => f(a)(b)(c)
}

// 使用
val originalFunc = (x: Int, y: Int, z: Int) => x + y + z
val curriedFunc = curry(originalFunc)
val uncurriedFunc = uncurry(curriedFunc)

println(curriedFunc(1)(2)(3))      // 6
println(uncurriedFunc(1, 2, 3))    // 6
```

## 4. 偏函数

### 4.1 偏函数的概念

偏函数（Partial Function）是只对输入域的子集定义的函数：

```scala
// 使用PartialFunction trait
val isEven: PartialFunction[Int, String] = new PartialFunction[Int, String] {
  def apply(x: Int): String = s"$x is even"
  def isDefinedAt(x: Int): Boolean = x % 2 == 0
}

// 使用
if (isEven.isDefinedAt(4)) {
  println(isEven(4))  // "4 is even"
}

if (isEven.isDefinedAt(5)) {
  println(isEven(5))  // 不会执行
} else {
  println("5 is not even")
}

// 更简洁的语法
val isPositive: PartialFunction[Int, String] = {
  case x if x > 0 => s"$x is positive"
}

val handleString: PartialFunction[Any, String] = {
  case s: String => s"Got string: $s"
  case i: Int => s"Got int: $i"
}
```

### 4.2 偏函数的组合

```scala
// 偏函数的组合
val isEven: PartialFunction[Int, String] = {
  case x if x % 2 == 0 => s"$x is even"
}

val isPositive: PartialFunction[Int, String] = {
  case x if x > 0 => s"$x is positive"
}

// orElse 组合
val evenOrPositive = isEven orElse isPositive

println(evenOrPositive(4))   // "4 is even"
println(evenOrPositive(5))   // "5 is positive"
println(evenOrPositive(-2))  // MatchError

// andThen 组合
val evenThenLength = isEven andThen (_.length)
println(evenThenLength(4))  // "4 is even".length = 10
```

### 4.3 偏函数的实际应用

```scala
// 错误处理
def safeDivide: PartialFunction[(Int, Int), Int] = {
  case (x, y) if y != 0 => x / y
}

// 使用
val result1 = safeDivide.lift((10, 2))  // Some(5)
val result2 = safeDivide.lift((10, 0))  // None

// 配置解析
def parseConfig: PartialFunction[String, Any] = {
  case s if s.startsWith("port=") => s.substring(5).toInt
  case s if s.startsWith("host=") => s.substring(5)
  case s if s.startsWith("debug=") => s.substring(6).toBoolean
}

// 路由处理
def handleRequest: PartialFunction[Request, Response] = {
  case Request("GET", "/users") => Response(200, "Users list")
  case Request("POST", "/users") => Response(201, "User created")
  case Request("GET", "/users/" + id) => Response(200, s"User $id")
}
```

## 5. 闭包

### 5.1 闭包的基本概念

闭包是指函数可以访问其定义作用域之外的变量：

```scala
// 简单闭包
def createCounter(): () => Int = {
  var count = 0
  () => {
    count += 1
    count
  }
}

val counter1 = createCounter()
val counter2 = createCounter()

println(counter1())  // 1
println(counter1())  // 2
println(counter2())  // 1
println(counter1())  // 3
```

### 5.2 闭包的实现机制

```scala
// 闭包的底层实现
class ClosureFunction extends Function0[Int] {
  var count: Int = 0

  def apply(): Int = {
    count += 1
    count
  }
}

// 编译器会为闭包生成类似上面的类
// 自由变量（count）会成为闭包对象的字段
```

### 5.3 闭包的实际应用

```scala
// 回调函数
def withTimer[T](operation: => T): (Long, T) = {
  val start = System.currentTimeMillis()
  val result = operation
  val end = System.currentTimeMillis()
  (end - start, result)
}

def measurePerformance[T](name: String)(operation: => T): T = {
  val (time, result) = withTimer(operation)
  println(s"$name took $time ms")
  result
}

// 使用
val result = measurePerformance("fibonacci") {
  // 计算斐波那契数列
  def fib(n: Int): Int = n match {
    case 0 => 0
    case 1 => 1
    case n => fib(n - 1) + fib(n - 2)
  }
  fib(20)
}

// 资源管理
def withResource[T <: { def close(): Unit }, R](resource: T)(operation: T => R): R = {
  try {
    operation(resource)
  } finally {
    resource.close()
  }
}

// 使用
val content = withResource(new java.io.FileReader("test.txt")) { reader =>
  val buffer = new Array[Char](1024)
  reader.read(buffer)
  new String(buffer)
}
```

## 6. 函数组合

### 6.1 函数组合的基本模式

```scala
// 函数组合操作符
object FunctionComposition {
  implicit class Composable[A, B](f: A => B) {
    def andThen[C](g: B => C): A => C = (x: A) => g(f(x))
    def compose[C](g: C => A): C => B = (x: C) => f(g(x))
  }
}

// 使用
import FunctionComposition._

val addOne = (x: Int) => x + 1
val double = (x: Int) => x * 2

val pipeline = addOne andThen double
val pipeline2 = double compose addOne

println(pipeline(5))     // 12
println(pipeline2(5))    // 12
```

### 6.2 函数组合的高级应用

```scala
// Kleisli组合（用于Monad）
def kleisliCompose[M[_], A, B, C](f: A => M[B], g: B => M[C])(implicit M: Monad[M]): A => M[C] = {
  (a: A) => M.flatMap(f(a))(g)
}

// 使用
def safeDivide(x: Int, y: Int): Option[Int] =
  if (y != 0) Some(x / y) else None

def safeAddOne(x: Int): Option[Int] = Some(x + 1)

val divideThenAdd = kleisliCompose(safeDivide(_, 2), safeAddOne)
println(divideThenAdd(10))  // Some(6)
println(divideThenAdd(0))   // None
```

## 7. 递归与尾递归优化

### 7.1 递归函数

```scala
// 阶乘的递归实现
def factorial(n: Int): Int = n match {
  case 0 => 1
  case n => n * factorial(n - 1)
}

// 斐波那契数列
def fibonacci(n: Int): Int = n match {
  case 0 => 0
  case 1 => 1
  case n => fibonacci(n - 1) + fibonacci(n - 2)
}
```

### 7.2 尾递归优化

```scala
// 尾递归优化的阶乘
def factorialTailRec(n: Int): Int = {
  def loop(n: Int, acc: Int): Int = n match {
    case 0 => acc
    case n => loop(n - 1, n * acc)
  }
  loop(n, 1)
}

// 使用 @tailrec 注解确保尾递归优化
@tailrec
def factorialTailRec2(n: Int, acc: Int = 1): Int = n match {
  case 0 => acc
  case n => factorialTailRec2(n - 1, n * acc)
}

// 尾递归的斐波那契数列
@tailrec
def fibonacciTailRec(n: Int, a: Int = 0, b: Int = 1): Int = n match {
  case 0 => a
  case 1 => b
  case n => fibonacciTailRec(n - 1, b, a + b)
}
```

## 8. 惰性求值

### 8.1 惰性值

```scala
// 惰性值
lazy val expensiveComputation: Int = {
  println("Computing expensive value...")
  Thread.sleep(1000)
  42
}

// 第一次访问时计算
println("Before first access")
println(expensiveComputation)  // 会计算
println(expensiveComputation)  // 使用缓存值

// 惰性参数
def process(data: => String): Unit = {
  println("Starting process")
  println(s"Processing: $data")
  println("Process complete")
}

process({
  println("Computing data...")
  "some data"
})
```

### 8.2 惰性集合

```scala
// 惰性集合操作
val numbers = 1 to 1000000
val evenNumbers = numbers.filter(_ % 2 == 0)  // 惰性
val firstTen = evenNumbers.take(10)           // 惰性
val result = firstTen.toList                   // 强制求值

// 自定义惰性序列
class LazySequence[A](private val elements: Stream[A]) {
  def map[B](f: A => B): LazySequence[B] =
    new LazySequence(elements.map(f))

  def filter(f: A => Boolean): LazySequence[A] =
    new LazySequence(elements.filter(f))

  def take(n: Int): LazySequence[A] =
    new LazySequence(elements.take(n))

  def toList: List[A] = elements.toList
}

// 使用
val lazySeq = new LazySequence(Stream.from(1))
val processed = lazySeq.filter(_ % 2 == 0).map(_ * 2).take(5)
println(processed.toList)  // List(4, 8, 12, 16, 20)
```

## 9. 函数式数据结构

### 9.1 不可变链表

```scala
// 不可变链表实现
sealed trait MyList[+A]
case object Nil extends MyList[Nothing]
case class Cons[+A](head: A, tail: MyList[A]) extends MyList[A]

object MyList {
  def apply[A](elements: A*): MyList[A] = {
    if (elements.isEmpty) Nil
    else Cons(elements.head, apply(elements.tail: _*))
  }

  def map[A, B](list: MyList[A])(f: A => B): MyList[B] = list match {
    case Nil => Nil
    case Cons(head, tail) => Cons(f(head), map(tail)(f))
  }

  def filter[A](list: MyList[A])(f: A => Boolean): MyList[A] = list match {
    case Nil => Nil
    case Cons(head, tail) if f(head) => Cons(head, filter(tail)(f))
    case Cons(_, tail) => filter(tail)(f)
  }
}

// 使用
val myList = MyList(1, 2, 3, 4, 5)
val doubled = MyList.map(myList)(_ * 2)
val evens = MyList.filter(myList)(_ % 2 == 0)
```

### 9.2 函数式二叉树

```scala
// 二叉搜索树
sealed trait Tree[+A]
case object Empty extends Tree[Nothing]
case class Node[+A](value: A, left: Tree[A], right: Tree[A]) extends Tree[A]

object Tree {
  def insert[A](tree: Tree[A], x: A)(implicit ord: Ordering[A]): Tree[A] = tree match {
    case Empty => Node(x, Empty, Empty)
    case Node(value, left, right) =>
      if (ord.compare(x, value) < 0) {
        Node(value, insert(left, x), right)
      } else if (ord.compare(x, value) > 0) {
        Node(value, left, insert(right, x))
      } else {
        Node(x, left, right)
      }
  }

  def contains[A](tree: Tree[A], x: A)(implicit ord: Ordering[A]): Boolean = tree match {
    case Empty => false
    case Node(value, left, right) =>
      if (ord.compare(x, value) == 0) true
      else if (ord.compare(x, value) < 0) contains(left, x)
      else contains(right, x)
  }

  def inOrder[A](tree: Tree[A]): List[A] = tree match {
    case Empty => Nil
    case Node(value, left, right) =>
      inOrder(left) ::: List(value) ::: inOrder(right)
  }
}
```

## 10. 性能考虑与优化

### 10.1 内存使用

```scala
// 避免在闭包中捕获大量数据
def createBadClosure(): () => Unit = {
  val largeData = (1 to 1000000).toArray  // 大数组会被闭包捕获
  () => {
    println(largeData.length)  // 大数组会一直存在于内存中
  }
}

// 更好的方式
def createGoodClosure(): () => Unit = {
  val dataLength = 1000000  // 只捕获需要的值
  () => {
    println(dataLength)
  }
}
```

### 10.2 函数对象重用

```scala
// 重用函数对象
object FunctionCache {
  private val cache = new java.util.concurrent.ConcurrentHashMap[String, Any]()

  def cached[A, B](key: String)(f: => A => B): A => B = {
    if (cache.containsKey(key)) {
      cache.get(key).asInstanceOf[A => B]
    } else {
      val func = f
      cache.put(key, func)
      func
    }
  }
}

// 使用
val addOne = FunctionCache.cached("addOne") { (x: Int) => x + 1 }
```

## 11. 底层实现原理

### 11.1 函数的字节码表示

```scala
// Scala函数
val add = (x: Int, y: Int) => x + y

// 编译后的字节码相当于
class AnonymousFunction1 extends Function2[Int, Int, Int] {
  def apply(x: Int, y: Int): Int = x + y
}

val add = new AnonymousFunction1()
```

### 11.2 闭包的实现

```scala
// 闭包的内存布局
class Closure extends Function0[Int] {
  // 自由变量作为字段
  private[this] var freeVar1: Int = _
  private[this] var freeVar2: String = _

  def apply(): Int = {
    // 访问自由变量
    freeVar1 + freeVar2.length
  }
}
```

## 12. 总结

Scala的函数式编程特性提供了强大的抽象能力和代码重用性：

- **一等函数**：函数可以作为值传递和操作
- **高阶函数**：接受和返回函数的函数
- **柯里化**：多参数函数转换为单参数函数链
- **偏函数**：只在输入域子集定义的函数
- **闭包**：捕获外部环境的函数
- **函数组合**：构建复杂的函数管道
- **尾递归优化**：避免栈溢出的递归优化
- **惰性求值**：按需计算提高性能
- **函数式数据结构**：不可变的数据结构

这些特性使得Scala能够编写出简洁、表达力强且易于测试的代码。理解这些概念对于掌握函数式编程范式至关重要。

---

*下一篇：Scala并发编程 - Future、Promise与Actor模型*