# Scala泛型系统 - 类型参数、方差与上下文界定

## 1. 引言

Scala的泛型系统是其类型系统的核心组成部分，它提供了强大的类型抽象能力和编译时类型安全性。相比Java的泛型，Scala的泛型系统更加灵活和强大，支持变型标注、上下文界定、视图界定等高级特性。本文将深入探讨Scala泛型系统的各个方面。

## 2. 类型参数基础

### 2.1 基本泛型类和函数

```scala
// 泛型类
class Box[T](val content: T) {
  def get: T = content
  def set(newContent: T): Unit = {
    // 在实际实现中，需要处理可变性
  }
}

// 泛型函数
def identity[T](x: T): T = x

def pair[T](x: T, y: T): (T, T) = (x, y)

// 使用
val intBox = new Box(42)
val stringBox = new Box("hello")

val result = identity(3.14)
val pairResult = pair(1, 2)
```

### 2.2 多个类型参数

```scala
// 多个类型参数的类
class Pair[A, B](val first: A, val second: B) {
  def swap: Pair[B, A] = new Pair(second, first)
  def map[C](f: A => C): Pair[C, B] = new Pair(f(first), second)
}

// 多个类型参数的函数
def zip[A, B](a: List[A], b: List[B]): List[(A, B)] = {
  a.zip(b)
}

// 使用
val pair = new Pair("age", 25)
val swapped = pair.swap
val mapped = pair.map(_.length)
```

## 3. 方差标注

### 3.1 不变性（Invariant）

默认情况下，Scala的泛型类型是不变的：

```scala
class Container[T]

val intContainer: Container[Int] = new Container[Int]
val anyContainer: Container[Any] = intContainer  // 编译错误！

// 不变性的正确用法
def process(container: Container[Int]): Unit = {
  println("Processing Int container")
}

process(intContainer)  // OK
// process(anyContainer) // 编译错误
```

### 3.2 协变性（Covariant）

协变允许子类型关系在泛型类型中保持：

```scala
// 协变泛型类
class CovariantContainer[+T](val content: T)

val intContainer: CovariantContainer[Int] = new CovariantContainer(42)
val anyContainer: CovariantContainer[Any] = intContainer  // OK!

// 协变性的限制
class Producer[+A] {
  def produce(): A = ???  // OK - 作为返回类型
  // def consume(a: A): Unit = ???  // 编译错误 - 不能作为参数类型
}

// 协变性的实际应用
trait Animal { def name: String }
class Dog extends Animal { val name = "Buddy" }
class Cat extends Animal { val name = "Whiskers" }

class AnimalShelter[+A <: Animal] {
  def getAnimal: A = ???  // 只能作为返回类型
}
```

### 3.3 逆变性（Contravariant）

逆变性与协变性相反，允许参数类型的子类型关系反转：

```scala
// 逆变泛型类
class ContravariantContainer[-T] {
  def put(x: T): Unit = println(s"Putting $x")
}

val anyContainer: ContravariantContainer[Any] = new ContravariantContainer[Any]
val intContainer: ContravariantContainer[Int] = anyContainer  // OK!

// 逆变性的实际应用
trait Consumer[-A] {
  def consume(a: A): Unit
}

class AnimalConsumer extends Consumer[Animal] {
  def consume(animal: Animal): Unit = println(s"Consuming ${animal.name}")
}

// Dog是Animal的子类，但Consumer[Animal]是Consumer[Dog]的子类
val dogConsumer: Consumer[Dog] = new AnimalConsumer
dogConsumer.consume(new Dog())  // OK
```

### 3.4 方差标注的最佳实践

```scala
// 良好的方差标注实践
trait Function1[-A, +B] {
  def apply(a: A): B
}

// 不可变集合通常是协变的
trait ImmutableList[+A] {
  def head: A
  def tail: ImmutableList[A]
  def prepend[B >: A](element: B): ImmutableList[B]
}

// 可变集合通常是不变的
trait MutableCollection[A] {
  def add(element: A): Unit
  def remove(element: A): Boolean
}
```

## 4. 类型边界

### 4.1 上界（Upper Bound）

```scala
// 上界：T必须是Animal或其子类
class Cage[T <: Animal] {
  def animal: T = ???
}

// 使用
val dogCage: Cage[Dog] = new Cage[Dog]
// val intCage: Cage[Int] = new Cage[Int]  // 编译错误

// 多个上界（使用with）
class ShowableAnimalCage[T <: Animal with Showable] {
  def show(): String = ???
}

trait Showable {
  def show(): String
}

class DisplayAnimal extends Animal with Showable {
  def show(): String = s"DisplayAnimal: $name"
}
```

### 4.2 下界（Lower Bound）

```scala
// 下界：A必须是T的超类
class Container[+T] {
  def put[A >: T](element: A): Unit = ???
}

// 使用
val animalContainer: Container[Animal] = new Container[Animal]
animalContainer.put(new Dog())    // OK
animalContainer.put(new Animal())  // OK
animalContainer.put("hello")      // OK，因为String是Any的子类，而Any是Animal的超类
```

### 4.3 视图界定（View Bound）

```scala
// 视图界定：T必须可以被隐式转换为Int
class NumericBox[T <% Int](val value: T) {
  def toInt: Int = value
}

// 隐式转换
implicit def stringToInt(s: String): Int = s.toInt

// 使用
val numBox = new NumericBox("42")
println(numBox.toInt)  // 42

// 视图界定等同于
class NumericBox2[T](val value: T)(implicit ev: T => Int) {
  def toInt: Int = ev(value)
}
```

### 4.4 上下文界定（Context Bound）

```scala
// 上下文界定：必须存在Ordering[T]的隐式实例
class OrderedPair[T: Ordering](val first: T, val second: T) {
  def compare: Int = {
    val ord = implicitly[Ordering[T]]
    ord.compare(first, second)
  }
}

// 使用
val pair = new OrderedPair(3, 5)
println(pair.compare)  // -1

// 上下文界定等同于
class OrderedPair2[T](val first: T, val second: T)(implicit ord: Ordering[T]) {
  def compare: Int = ord.compare(first, second)
}
```

## 5. 高级泛型特性

### 5.1 类型约束

```scala
// =:= 类型相等约束
def eqCheck[A, B](a: A, b: B)(implicit ev: A =:= B): Boolean = a == b

// <:< 子类型约束
def subCheck[A, B](a: A, b: B)(implicit ev: A <:< B): B = a.asInstanceOf[B]

// 使用
eqCheck(1, 1)  // OK
// eqCheck(1, "1")  // 编译错误

subCheck[Int, Any](1, "hello")  // OK
// subCheck[String, Int]("hello", 1)  // 编译错误
```

### 5.2 抽象类型成员

```scala
trait Processor {
  type Input
  type Output
  def process(input: Input): Output
}

class StringToIntProcessor extends Processor {
  type Input = String
  type Output = Int
  def process(input: String): Int = input.toInt
}

// 泛型与抽象类型成员的结合
trait GenericProcessor[T] {
  type Input = T
  type Output
  def process(input: Input): Output
}
```

### 5.3 F界多态（F-Bounded Polymorphism）

```scala
// F界多态：类型参数出现在自己的方法返回类型中
trait Comparable[T] {
  def compareTo(other: T): Int
}

trait Ordered[T <: Comparable[T]] {
  def <(other: T): Boolean = compareTo(other) < 0
  def >(other: T): Boolean = compareTo(other) > 0
}

class Person(val name: String) extends Comparable[Person] with Ordered[Person] {
  def compareTo(other: Person): Int = name.compareTo(other.name)
}

// 使用
val alice = new Person("Alice")
val bob = new Person("Bob")
println(alice < bob)  // true
```

## 6. 类型推断

### 6.1 编译器类型推断

```scala
// 简单类型推断
def createList[T](elements: T*): List[T] = elements.toList

val list1 = createList(1, 2, 3)  // 推断为List[Int]
val list2 = createList("a", "b")  // 推断为List[String]

// 复杂类型推断
def map[A, B](list: List[A])(f: A => B): List[B] = list.map(f)

val result = map(List(1, 2, 3))(_.toString)  // 推断为List[String]
```

### 6.2 类型推断的局限性

```scala
// 需要显式类型标注的情况
def identity[T](x: T): T = x

// 有时需要显式指定类型
val result: String = identity("hello")

// 在复杂泛型链中
def process[A, B, C](a: A)(f: A => B)(g: B => C): C = g(f(a))

// 可能需要显式类型标注
val result = process(42)(_.toString)(_.length)
```

## 7. 泛型与模式匹配

### 7.1 泛型类型模式匹配

```scala
// 泛型类型的模式匹配
def processList[T](list: List[T]): String = list match {
  case Nil => "Empty list"
  case head :: Nil => s"Single element: $head"
  case head :: tail => s"Multiple elements, head: $head"
}

// 类型擦除的挑战
def checkListType[T](list: List[T]): String = list match {
  case _: List[Int] => "List of Int"  // 警告：类型擦除
  case _: List[String] => "List of String"  // 警告：类型擦除
  case _ => "Unknown list type"
}
```

### 7.2 类型标签（Type Tag）

```scala
import scala.reflect.runtime.universe._

// 使用TypeTag解决类型擦除问题
def checkListTypeWithTag[T](list: List[T])(implicit tag: TypeTag[T]): String = {
  tag.tpe match {
    case t if t =:= typeOf[Int] => "List of Int"
    case t if t =:= typeOf[String] => "List of String"
    case _ => s"List of ${tag.tpe}"
  }
}

// 使用
val intList = List(1, 2, 3)
val stringList = List("a", "b", "c")

println(checkListTypeWithTag(intList))     // List of Int
println(checkListTypeWithTag(stringList))  // List of String
```

## 8. 性能考虑

### 8.1 泛型与性能

```scala
// 泛型通常不会带来运行时性能开销
// 编译器会进行类型擦除和优化

class Box[T](val content: T)

// 编译后大致相当于
class Box(val content: Object)

// 基本类型的特化
@specialized
class SpecializedBox[@specialized(Int, Double) T](val content: T)

// 使用特化避免装箱
val intBox = new SpecializedBox(42)  // 使用原始类型
val doubleBox = new SpecializedBox(3.14)  // 使用原始类型
```

### 8.2 内存使用优化

```scala
// 避免过度复杂的泛型层次
trait SimpleService[T] {
  def process(item: T): T
}

// 而不是
trait ComplexService[F[_], A, B] {
  def process(fa: F[A])(implicit ev: Monad[F]): F[B]
}
```

## 9. 实际应用场景

### 9.1 集合框架

```scala
// Scala集合框架中的泛型应用
trait Iterable[+A] {
  def iterator: Iterator[A]
  def foreach[U](f: A => U): Unit
}

trait Seq[+A] extends Iterable[A] {
  def apply(index: Int): A
  def length: Int
}

trait List[+A] extends Seq[A] {
  def head: A
  def tail: List[A]
}
```

### 9.2 函数式编程

```scala
// 函数类型的泛型定义
trait Function1[-T1, +R] {
  def apply(v1: T1): R
}

trait Function2[-T1, -T2, +R] {
  def apply(v1: T1, v2: T2): R
}

// Monad模式
trait Monad[M[_]] {
  def pure[A](a: A): M[A]
  def flatMap[A, B](ma: M[A])(f: A => M[B]): M[B]
}
```

## 10. 总结

Scala的泛型系统提供了强大的类型抽象能力：

- **类型参数**：提供基本的泛型支持
- **方差标注**：协变、逆变和不变性控制类型关系
- **类型边界**：上界、下界、视图界定和上下文界定
- **类型约束**：提供编译时类型检查
- **类型推断**：减少显式类型标注的需要
- **类型标签**：解决类型擦除问题
- **性能优化**：特化和编译器优化

理解这些概念对于编写类型安全、高性能的Scala代码至关重要。Scala的泛型系统不仅是Java泛型的增强，更是现代类型理论的完整实现。

---

*下一篇：Scala隐式转换机制 - 深入理解implicit的工作原理*