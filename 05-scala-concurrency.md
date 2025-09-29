# Scala并发编程 - Future、Promise与Actor模型

## 1. 引言

Scala作为现代JVM语言，提供了丰富的并发编程模型。从基础的线程和锁到高级的Future/Promise组合子，再到Akka Actor模型，Scala为不同层次的并发需求提供了完整的解决方案。本文将深入探讨Scala并发编程的核心概念和实现原理。

## 2. 基础并发概念

### 2.1 线程基础

```scala
// 基本线程创建
val thread1 = new Thread(() => {
  println(s"Thread 1 running: ${Thread.currentThread().getName}")
  Thread.sleep(1000)
  println("Thread 1 completed")
})

val thread2 = new Thread(() => {
  println(s"Thread 2 running: ${Thread.currentThread().getName}")
  Thread.sleep(500)
  println("Thread 2 completed")
})

thread1.start()
thread2.start()

// 等待线程完成
thread1.join()
thread2.join()

println("All threads completed")
```

### 2.2 线程同步

```scala
// synchronized 关键字
class Counter {
  private var count = 0

  def increment(): Unit = synchronized {
    count += 1
  }

  def getCount: Int = synchronized {
    count
  }
}

// 使用
val counter = new Counter
val threads = (1 to 10).map(_ => new Thread(() => (1 to 1000).foreach(_ => counter.increment())))

threads.foreach(_.start())
threads.foreach(_.join())

println(s"Final count: ${counter.getCount}")  // 应该是 10000
```

### 2.3 线程池

```scala
import java.util.concurrent.{Executors, ExecutorService}

// 创建固定大小线程池
val executor: ExecutorService = Executors.newFixedThreadPool(4)

// 提交任务
val future1 = executor.submit(() => {
  println("Task 1 started")
  Thread.sleep(1000)
  println("Task 1 completed")
  "Result 1"
})

val future2 = executor.submit(() => {
  println("Task 2 started")
  Thread.sleep(500)
  println("Task 2 completed")
  "Result 2"
})

// 获取结果
println(future1.get())
println(future2.get())

// 关闭线程池
executor.shutdown()
```

## 3. Future与Promise

### 3.1 Future基础

```scala
import scala.concurrent.{Future, ExecutionContext}
import scala.concurrent.duration._
import scala.util.{Success, Failure}

// 隐式执行上下文
implicit val ec: ExecutionContext = ExecutionContext.global

// 创建Future
val future1: Future[Int] = Future {
  println("Future 1 started")
  Thread.sleep(1000)
  println("Future 1 completed")
  42
}

// 回调函数
future1.onComplete {
  case Success(result) => println(s"Success: $result")
  case Failure(exception) => println(s"Failure: ${exception.getMessage}")
}

// 组合Future
val future2: Future[Int] = Future {
  Thread.sleep(500)
  100
}

val combinedFuture: Future[Int] = for {
  result1 <- future1
  result2 <- future2
} yield result1 + result2

combinedFuture.onComplete {
  case Success(result) => println(s"Combined result: $result")
  case Failure(exception) => println(s"Combined failure: ${exception.getMessage}")
}
```

### 3.2 Future组合子

```scala
// map：对Future结果进行转换
val mappedFuture = future1.map(_ * 2)

// flatMap：链式操作
val flatMappedFuture = future1.flatMap { result =>
  Future(result * 3)
}

// filter：过滤结果
val filteredFuture = future1.filter(_ > 0)

// recover：异常处理
val recoveredFuture = Future {
  throw new RuntimeException("Something went wrong")
}.recover {
  case _: RuntimeException => 0
}

// recoverWith：使用另一个Future恢复
val recoveredWithFuture = Future {
  throw new RuntimeException("Something went wrong")
}.recoverWith {
  case _: RuntimeException => Future(0)
}

// fallbackTo：如果失败则使用备用Future
val fallbackFuture = Future {
  throw new RuntimeException("Primary failed")
}.fallbackTo(Future(42))
```

### 3.3 Promise基础

```scala
import scala.concurrent.Promise

// 创建Promise
val promise = Promise[String]()
val future = promise.future

// 在另一个线程中完成Promise
new Thread(() => {
  Thread.sleep(1000)
  promise.success("Hello from Promise!")
}).start()

// 等待Future完成
import scala.concurrent.Await
val result = Await.result(future, 2.seconds)
println(result)

// 失败的Promise
val failedPromise = Promise[Int]()
val failedFuture = failedPromise.future

new Thread(() => {
  Thread.sleep(500)
  failedPromise.failure(new RuntimeException("Intentional failure"))
}).start()

failedFuture.onComplete {
  case Success(result) => println(s"Unexpected success: $result")
  case Failure(exception) => println(s"Expected failure: ${exception.getMessage}")
}
```

### 3.4 Promise的高级应用

```scala
// Future的超时实现
def withTimeout[T](future: Future[T], timeout: Duration): Future[T] = {
  val timeoutPromise = Promise[T]()

  // 超时处理
  val timeoutFuture = Future {
    Thread.sleep(timeout.toMillis)
    timeoutPromise.failure(new TimeoutException(s"Operation timed out after $timeout"))
  }

  // 原Future完成时取消超时
  future.onComplete { result =>
    timeoutPromise.tryComplete(result)
  }

  timeoutPromise.future
}

// 使用
val longRunningFuture = Future {
  Thread.sleep(2000)
  "Done"
}

val timeoutFuture = withTimeout(longRunningFuture, 1.second)
timeoutFuture.onComplete {
  case Success(result) => println(s"Completed: $result")
  case Failure(exception) => println(s"Failed: ${exception.getMessage}")
}

// Future的竞态
def race[A, B](futureA: Future[A], futureB: Future[B]): Future[Either[A, B]] = {
  val promise = Promise[Either[A, B]]()

  futureA.onComplete { result =>
    promise.tryComplete(result.map(Left(_)))
  }

  futureB.onComplete { result =>
    promise.tryComplete(result.map(Right(_)))
  }

  promise.future
}

// 使用
val fastFuture = Future {
  Thread.sleep(500)
  "Fast"
}

val slowFuture = Future {
  Thread.sleep(1000)
  "Slow"
}

race(fastFuture, slowFuture).onComplete {
  case Success(Left(result)) => println(s"FastFuture won: $result")
  case Success(Right(result)) => println(s"SlowFuture won: $result")
  case Failure(exception) => println(s"Both failed: ${exception.getMessage}")
}
```

## 4. 执行上下文

### 4.1 ExecutionContext

```scala
import scala.concurrent.ExecutionContext

// 全局执行上下文
val globalEc = ExecutionContext.global

// 自定义线程池执行上下文
val customEc = ExecutionContext.fromExecutorService(
  Executors.newFixedThreadPool(8)
)

// 使用不同的执行上下文
def computeIntensive(): Future[Int] = Future {
  // 计算密集型任务
  (1 to 1000000).map(_ * 2).sum
}(ExecutionContext.global)

def ioIntensive(): Future[String] = Future {
  // IO密集型任务
  Thread.sleep(1000)
  "IO result"
}(customEc)

// 执行上下文传递
def processData[T](data: T)(implicit ec: ExecutionContext): Future[Unit] = Future {
  println(s"Processing $data on ${Thread.currentThread().getName}")
}

// 阻塞操作的专用执行上下文
val blockingEc = ExecutionContext.fromExecutorService(
  Executors.newCachedThreadPool()
)

def blockingOperation(): Future[Unit] = Future {
  // 阻塞操作
  Thread.sleep(2000)
  println("Blocking operation completed")
}(blockingEc)
```

### 4.2 自定义执行上下文

```scala
// 带优先级的执行上下文
class PriorityExecutionContext(queueSize: Int) extends ExecutionContext {
  private val executor = Executors.newFixedThreadPool(queueSize)
  private val highPriorityQueue = new java.util.concurrent.LinkedBlockingQueue[Runnable]()
  private val normalPriorityQueue = new java.util.concurrent.LinkedBlockingQueue[Runnable]()

  def execute(runnable: Runnable): Unit = {
    runnable match {
      case task: PrioritizedTask if task.priority =>
        highPriorityQueue.offer(task)
      case _ =>
        normalPriorityQueue.offer(runnable)
    }
  }

  def reportFailure(cause: Throwable): Unit = {
    println(s"Execution failed: ${cause.getMessage}")
  }

  // 启动工作线程
  (1 to queueSize).foreach { _ =>
    executor.execute(() => {
      while (true) {
        Option(highPriorityQueue.poll()).orElse(
          Option(normalPriorityQueue.poll())
        ) match {
          case Some(task) =>
            try {
              task.run()
            } catch {
              case e: Exception => reportFailure(e)
            }
          case None =>
            Thread.sleep(10)
        }
      }
    })
  }
}

case class PrioritizedTask(runnable: Runnable, priority: Boolean) extends Runnable {
  def run(): Unit = runnable.run()
}
```

## 5. Actor模型基础

### 5.1 Akka Actor简介

```scala
import akka.actor.{Actor, ActorSystem, Props, ActorRef}

// 定义Actor
class SimpleActor extends Actor {
  def receive: Receive = {
    case "hello" =>
      println("Hello received!")
      sender() ! "hello back"
    case "goodbye" =>
      println("Goodbye received!")
    case message: String =>
      println(s"Received message: $message")
    case _ =>
      println("Unknown message")
  }
}

// 创建Actor系统
val system = ActorSystem("SimpleActorSystem")

// 创建Actor
val actor = system.actorOf(Props[SimpleActor], "simpleActor")

// 发送消息
actor ! "hello"
actor ! "goodbye"
actor ! 42

// 请求-响应模式
implicit val timeout: akka.util.Timeout = 5.seconds
import akka.pattern.ask

val future = actor ? "hello"
future.onComplete {
  case Success(response) => println(s"Response: $response")
  case Failure(exception) => println(s"No response: ${exception.getMessage}")
}

// 关闭Actor系统
system.terminate()
```

### 5.2 Actor状态管理

```scala
// 有状态的Actor
class CounterActor extends Actor {
  private var count = 0

  def receive: Receive = {
    case "increment" =>
      count += 1
      sender() ! count
    case "get" =>
      sender() ! count
    case "reset" =>
      count = 0
      sender() ! count
    case message: String =>
      println(s"Unknown message: $message")
  }
}

// 状态机Actor
class TrafficLightActor extends Actor {
  sealed trait State
  case object Red extends State
  case object Yellow extends State
  case object Green extends State

  def receive: Receive = behavior(Red)

  def behavior(state: State): Receive = {
    case "next" =>
      val nextState = state match {
        case Red => Green
        case Green => Yellow
        case Yellow => Red
      }
      println(s"Changing from $state to $nextState")
      context.become(behavior(nextState))
      sender() ! nextState
    case "current" =>
      sender() ! state
  }
}
```

### 5.3 Actor层次结构

```scala
// 父子Actor关系
class ParentActor extends Actor {
  def receive: Receive = {
    case "create-child" =>
      val child = context.actorOf(Props[ChildActor], "child")
      child ! "hello-from-parent"
      sender() ! child
    case "broadcast" =>
      context.children.foreach(_ ! "broadcast-message")
  }
}

class ChildActor extends Actor {
  def receive: Receive = {
    case "hello-from-parent" =>
      println(s"Child ${self.path} received hello from parent")
    case "broadcast-message" =>
      println(s"Child ${self.path} received broadcast")
  }
}

// 监督策略
class SupervisorActor extends Actor {
  override def supervisorStrategy: akka.actor.SupervisorStrategy = {
    akka.actor.OneForOneStrategy() {
      case _: ArithmeticException => akka.actor.SupervisorStrategy.Resume
      case _: NullPointerException => akka.actor.SupervisorStrategy.Restart
      case _: IllegalArgumentException => akka.actor.SupervisorStrategy.Stop
      case _: Exception => akka.actor.SupervisorStrategy.Escalate
    }
  }

  def receive: Receive = {
    case "create-worker" =>
      val worker = context.actorOf(Props[WorkerActor], "worker")
      sender() ! worker
  }
}

class WorkerActor extends Actor {
  def receive: Receive = {
    case "divide-by-zero" =>
      val result = 10 / 0  // ArithmeticException
      sender() ! result
    case "null-reference" =>
      val str: String = null
      str.length  // NullPointerException
    case "illegal-argument" =>
      throw new IllegalArgumentException("Illegal argument")
  }
}
```

## 6. 高级并发模式

### 6.1 并发集合

```scala
import java.util.concurrent.ConcurrentHashMap
import scala.collection.concurrent.{Map, TrieMap}

// 并发Map
val concurrentMap = new ConcurrentHashMap[String, Int]()
concurrentMap.put("key1", 1)
concurrentMap.put("key2", 2)

// Scala并发Map
val scalaConcurrentMap: Map[String, Int] = TrieMap()
scalaConcurrentMap.put("key1", 1)
scalaConcurrentMap.put("key2", 2)

// 原子操作
val result = scalaConcurrentMap.putIfAbsent("key1", 3)  // 返回Some(1)，不覆盖
val updated = scalaConcurrentMap.replace("key1", 1, 4)  // 返回true，成功更新

// 并发队列
import java.util.concurrent.{ConcurrentLinkedQueue, BlockingQueue, LinkedBlockingQueue}

val concurrentQueue = new ConcurrentLinkedQueue[String]()
concurrentQueue.offer("item1")
concurrentQueue.offer("item2")
val item = concurrentQueue.poll()

val blockingQueue: BlockingQueue[String] = new LinkedBlockingQueue[String](10)
blockingQueue.put("item1")  // 如果队列满，会阻塞
val item2 = blockingQueue.take()  // 如果队列空，会阻塞
```

### 6.2 原子引用

```scala
import java.util.concurrent.atomic.AtomicReference

// 原子引用
val atomicRef = new AtomicReference("initial")

// 原子更新
val oldValue = atomicRef.getAndSet("new")
println(s"Old value: $oldValue")

// 比较并交换
val success = atomicRef.compareAndSet("new", "updated")
println(s"CAS success: $success")

// 原子函数式更新
def atomicUpdate[T](ref: AtomicReference[T])(update: T => T): T = {
  var oldValue = ref.get()
  var newValue = update(oldValue)

  while (!ref.compareAndSet(oldValue, newValue)) {
    oldValue = ref.get()
    newValue = update(oldValue)
  }

  newValue
}

// 使用
val counterRef = new AtomicReference(0)
val newCount = atomicUpdate(counterRef)(_ + 1)
println(s"New count: $newCount")
```

### 6.3 信号量和倒计时门闩

```scala
import java.util.concurrent.{Semaphore, CountDownLatch}

// 信号量
val semaphore = new Semaphore(3)  // 允许3个并发访问

def accessResource(id: Int): Unit = {
  semaphore.acquire()
  try {
    println(s"Resource $id accessed")
    Thread.sleep(1000)
  } finally {
    semaphore.release()
  }
}

// 倒计时门闩
val latch = new CountDownLatch(3)

// 启动多个任务
(1 to 3).foreach { i =>
  new Thread(() => {
    Thread.sleep(i * 500)
    println(s"Task $i completed")
    latch.countDown()
  }).start()
}

// 等待所有任务完成
println("Waiting for all tasks...")
latch.await()
println("All tasks completed")
```

## 7. 响应式编程

### 7.1 Reactive Streams

```scala
import org.reactivestreams.{Publisher, Subscriber, Subscription}

// 简单的Publisher实现
class SimplePublisher extends Publisher[Int] {
  def subscribe(subscriber: Subscriber[_ >: Int]): Unit = {
    val subscription = new Subscription {
      def request(n: Long): Unit = {
        (1L to n).foreach { i =>
          subscriber.onNext(i.toInt)
        }
        subscriber.onComplete()
      }

      def cancel(): Unit = {
        println("Subscription cancelled")
      }
    }

    subscriber.onSubscribe(subscription)
  }
}

// 简单的Subscriber实现
class SimpleSubscriber extends Subscriber[Int] {
  def onSubscribe(subscription: Subscription): Unit = {
    println("Subscribed")
    subscription.request(5)  // 请求5个元素
  }

  def onNext(item: Int): Unit = {
    println(s"Received: $item")
  }

  def onError(throwable: Throwable): Unit = {
    println(s"Error: ${throwable.getMessage}")
  }

  def onComplete(): Unit = {
    println("Completed")
  }
}

// 使用
val publisher = new SimplePublisher()
val subscriber = new SimpleSubscriber()
publisher.subscribe(subscriber)
```

### 7.2 Monix Task

```scala
// 如果使用Monix库
import monix.eval.Task
import monix.execution.Scheduler

// 创建Task
val task1 = Task {
  println("Task 1 started")
  Thread.sleep(1000)
  42
}

val task2 = Task {
  println("Task 2 started")
  Thread.sleep(500)
  100
}

// 组合Task
val combinedTask = for {
  result1 <- task1
  result2 <- task2
} yield result1 + result2

// 运行Task
implicit val scheduler: Scheduler = Scheduler.global

val future = combinedTask.runToFuture
future.onComplete {
  case Success(result) => println(s"Combined result: $result")
  case Failure(exception) => println(s"Combined failure: ${exception.getMessage}")
}
```

## 8. 性能优化

### 8.1 线程池优化

```scala
// 根据任务类型选择线程池
object ThreadPools {
  // CPU密集型任务
  val cpuBoundPool = ExecutionContext.fromExecutorService(
    Executors.newFixedThreadPool(Runtime.getRuntime.availableProcessors())
  )

  // IO密集型任务
  val ioBoundPool = ExecutionContext.fromExecutorService(
    Executors.newCachedThreadPool()
  )

  // 混合任务
  val mixedPool = ExecutionContext.fromExecutorService(
    Executors.newWorkStealingPool()
  )
}

// 自定义线程工厂
val customThreadFactory = new java.util.concurrent.ThreadFactory {
  private val counter = new java.util.concurrent.atomic.AtomicInteger(0)

  def newThread(r: Runnable): Thread = {
    val thread = new Thread(r, s"custom-pool-${counter.incrementAndGet()}")
    thread.setDaemon(true)
    thread.setUncaughtExceptionHandler((t, e) => {
      println(s"Uncaught exception in thread ${t.getName}: ${e.getMessage}")
    })
    thread
  }
}

val customExecutor = Executors.newFixedThreadPool(4, customThreadFactory)
```

### 8.2 避免阻塞操作

```scala
// 避免在Future中进行阻塞操作
// 错误的方式
def blockingFuture: Future[String] = Future {
  Thread.sleep(1000)  // 阻塞线程
  "Done"
}

// 正确的方式：使用专门的阻塞执行上下文
def nonBlockingFuture: Future[String] = Future {
  Thread.sleep(1000)
  "Done"
}(ThreadPools.ioBoundPool)

// 或者使用异步API
import scala.concurrent.blocking

def blockingOperation(): Future[String] = Future {
  blocking {
    Thread.sleep(1000)  // 告诉编译器这是阻塞操作
  }
  "Done"
}
```

## 9. 调试和监控

### 9.1 并发调试

```scala
// 添加调试信息
def debugFuture[T](name: String)(future: Future[T]): Future[T] = {
  println(s"$name: Future created on ${Thread.currentThread().getName}")
  future.onComplete { result =>
    println(s"$name: Future completed on ${Thread.currentThread().getName}")
  }
  future
}

// 使用
val debuggedFuture = debugFuture("test")(Future {
  Thread.sleep(1000)
  42
})

// Future执行时间监控
def withTiming[T](name: String)(future: Future[T]): Future[T] = {
  val startTime = System.currentTimeMillis()

  future.andThen {
    case Success(result) =>
      val endTime = System.currentTimeMillis()
      println(s"$name completed in ${endTime - startTime}ms")
    case Failure(exception) =>
      val endTime = System.currentTimeMillis()
      println(s"$name failed in ${endTime - startTime}ms: ${exception.getMessage}")
  }
}
```

### 9.2 死锁检测

```scala
// 简单的死锁检测
object DeadlockDetector {
  private val lockGraph = new java.util.concurrent.ConcurrentHashMap[String, Set[String]]()

  def acquireLock(threadId: String, lockId: String): Unit = {
    val currentHeld = lockGraph.getOrDefault(threadId, Set.empty)
    lockGraph.put(threadId, currentHeld + lockId)

    checkForDeadlock(threadId, lockId)
  }

  def releaseLock(threadId: String, lockId: String): Unit = {
    val currentHeld = lockGraph.getOrDefault(threadId, Set.empty)
    lockGraph.put(threadId, currentHeld - lockId)
  }

  private def checkForDeadlock(threadId: String, lockId: String): Unit = {
    // 简化的死锁检测算法
    val visited = new java.util.HashSet[String]()
    val cycle = findCycle(threadId, lockId, visited)

    if (cycle.nonEmpty) {
      println(s"Potential deadlock detected: ${cycle.mkString(" -> ")}")
    }
  }

  private def findCycle(threadId: String, lockId: String, visited: java.util.Set[String]): List[String] = {
    // 实现环检测算法
    Nil
  }
}
```

## 10. 底层实现原理

### 10.1 Future的实现机制

```scala
// 简化的Future实现
class SimpleFuture[T] {
  private var value: Option[T] = None
  private var exception: Option[Throwable] = None
  private var callbacks: List[Try[T] => Unit] = Nil
  private val lock = new Object()

  def onComplete(callback: Try[T] => Unit): Unit = {
    lock.synchronized {
      if (value.isDefined || exception.isDefined) {
        callback(value.toRight(exception.get).toTry)
      } else {
        callbacks ::= callback
      }
    }
  }

  def complete(result: Try[T]): Unit = {
    lock.synchronized {
      result match {
        case Success(v) =>
          value = Some(v)
        case Failure(e) =>
          exception = Some(e)
      }

      callbacks.foreach(_(result))
      callbacks = Nil
      lock.notifyAll()
    }
  }

  def await(timeout: Long): Option[Try[T]] = {
    lock.synchronized {
      if (value.isDefined || exception.isDefined) {
        Some(value.toRight(exception.get).toTry)
      } else {
        lock.wait(timeout)
        if (value.isDefined || exception.isDefined) {
          Some(value.toRight(exception.get).toTry)
        } else {
          None
        }
      }
    }
  }
}
```

### 10.2 Actor的调度机制

```scala
// 简化的Actor调度器
class SimpleActorScheduler {
  private val mailbox = new java.util.concurrent.ConcurrentLinkedQueue[Envelope]()
  private val executor = Executors.newFixedThreadPool(4)

  def sendMessage(actor: ActorRef, message: Any): Unit = {
    mailbox.offer(Envelope(actor, message))
  }

  def start(): Unit = {
    executor.execute(() => {
      while (true) {
        Option(mailbox.poll()) match {
          case Some(envelope) =>
            try {
              envelope.actor.receive(envelope.message)
            } catch {
              case e: Exception =>
                println(s"Actor processing failed: ${e.getMessage}")
            }
          case None =>
            Thread.sleep(10)
        }
      }
    })
  }
}

case class Envelope(actor: ActorRef, message: Any)
```

## 11. 最佳实践

### 11.1 选择合适的并发模型

```scala
// Future/Promise：适合异步计算和组合
def fetchData(): Future[String] = Future {
  // 异步获取数据
  "data"
}

def processData(data: String): Future[Int] = Future {
  // 处理数据
  data.length
}

// Actor：适合状态管理和消息传递
class DataProcessorActor extends Actor {
  private var state: Map[String, Int] = Map.empty

  def receive: Receive = {
    case ("update", key: String, value: Int) =>
      state += (key -> value)
    case ("get", key: String) =>
      sender() ! state.get(key)
  }
}

// 线程池：适合并行计算
def parallelCompute(): Unit = {
  val tasks = (1 to 10).map(i => Future {
    // 并行计算
    i * i
  })

  val results = Await.result(Future.sequence(tasks), 10.seconds)
  println(s"Results: $results")
}
```

### 11.2 错误处理和资源管理

```scala
// Future的错误处理
def robustOperation(): Future[String] = {
  Future {
    // 可能失败的操作
    "result"
  }.recover {
    case e: NetworkException =>
      println("Network error, using fallback")
      "fallback"
  }.andThen {
    case Success(result) =>
      println(s"Operation succeeded: $result")
    case Failure(exception) =>
      println(s"Operation failed: ${exception.getMessage}")
  }
}

// 资源管理
def withResource[R <: { def close(): Unit }, T](resource: R)(operation: R => Future[T]): Future[T] = {
  operation(resource).transformWith { result =>
    try {
      resource.close()
      Future.successful(result)
    } catch {
      case e: Exception =>
        Future.failed(e)
    }
  }
}
```

## 12. 总结

Scala提供了丰富的并发编程模型，从基础的线程同步到高级的Actor模型：

- **基础并发**：线程、锁、同步原语
- **Future/Promise**：异步计算和组合
- **Actor模型**：消息传递和状态管理
- **响应式编程**：Reactive Streams和异步流
- **性能优化**：线程池、资源管理、调试技术

选择合适的并发模型取决于具体的应用场景：
- **计算密集型**：适合使用线程池和并行集合
- **IO密集型**：适合使用Future和异步IO
- **状态管理**：适合使用Actor模型
- **事件驱动**：适合使用响应式编程

理解这些并发模型的底层原理对于编写高性能、可靠的并发应用至关重要。

---

*下一篇：Scala宏系统 - 编译时元编程的深度探索*