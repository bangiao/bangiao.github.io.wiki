---
title: 四、kotlin代数类型和模式匹配(二)
date: 2022-12-03 23:28:04
categories: kotlin
tags:
  - 代数数据类型
  - 代数
  - 计数
  - 积类型
  - 密封类
  - 构造代数数据类型
  - 模式匹配
  - when表达式
  - 常见模式
  - 类型模式
  - 逻辑表达式模式
  - 嵌套表达式
  - 增强kotlin匹配模式
  - 类型测试
  - 类型转换
  - 面向对象的分解
  - 访问者设计模式
theme: nico
---
# 代数数据类型

> 本章使用`密封类、数据类`去构建一个代数数据类型



## 代数数据类型



代数数据类型英文名叫 `Algebraic Data Type(ADT)`



本章主要内容:

1. 什么是代数?
2. 什么是代数数据类型?
3. 为什么需要代数数据类型?
4. 怎么使用代数数据类型?

### 什么是代数?



代数 分为 `代 (功能)`  `数(目标)`



数字在小学数学书上就有: `0, 1, 2, ... 100` 这些就是数



带 代 是什么?



**代表示代替, 组合在一起就是 代替数字 的 符号**



比如我们初中学的 一元一次方程, `x + 5 = 6`



这里的 `x` 就是代数, 而代数的值是 `1`



`y * 3 = 21` 中的 `y` 也是一个代数, `y` 的值是 `7`



### 什么是代数数据类型?



请注意: 前面的方程中还有两个操作符, `+` `*`



我们可以还可以通过代数和数字组合成新的代数:

`x * 1 = z`

`a + 2 = c`



如果我们将上面的两个方程式改编成程序的表达式, 就会发现`代数 z 的类型`是另一个 `代数 + 数字` 的组合, 我们将这种组合归纳成一种新的类型,  这种类型被叫做 **代数数据类型**(`ADT`), 而在程序角度看, `z` 就是**代数数据类型**



### 为什么需要代数数据类型?



我们可以配合 "操作符" + "基本数据类型" 抽象成比较复杂而且功能强大的类型, 以完成更加复杂的业务需求



并且代数数据类型比较安全, 可以免去很多的麻烦(这个后面会提到)



> 我们的枚举类也是一种代数数据类型



前面介绍的代数都是一些初等代数, 代数是一个非常庞大的数学分支, 从简单的线性, 多项式代数环 域 再到 范畴 函子等, 更加抽象的代数



往后发展 代数将会变得更加复杂, 抽象级别越高, 也越发接近事物的本质



以外, 在日常开发中, 如果能够合理地利用ADT去对业务进行高度抽象, 那么我们的代码在能够实现诸多功能的前提下, 还会变得非常简洁.



### 计数



通过计数, 我们可以更加好的理解`ADT`.



#### 什么是计数?



每种类型在实例化的时候, 都会有对应的取值, 比如: `Boolean` 类型存在两种可能的取值: `true` 和 `false`. 如果我们就**将数字2与Boolean的取值种类相关联**, 这种方式就叫做 `计数`



可能还不好理解, 再给个例子吧



我们知道 `kotlin` 有一个 类型  叫 `Unit` , 那么 `Unit` 的计数对应什么数字呢? 



我们知晓, `Unit` 只能表示一个实例, 也就是说, 它只有一种取值, 所以采用计数的方式, 所以 `Unit` 对应数字 `1`



有了计数之后, 我们可以更加好的理解什么是 `积类型(product)` 与 和`类型(sum)`



### 积类型



积类型,应该很好理解, 就是两个数相乘的结果为积, 是一种**组合类型**



在 `ADT` 中, `积类型`的表现形式与乘法非常相似, 我们可以将其理解为 一种`组合(combination)`, 比如: 

有一个`类型 a`, 还有一个`类型 b` , 那么我们应该如何组合成 积类型 呢?



`c = a * b`



我们知道 `Boolean` 类型计数对应 `2` , `Unit 类型`的计数对应 `1`, 那么他们的`积类型计数`是: 

`2 * 1 = 2`



使用实际的代码表示:

```kotlin
class BooleanProductUnit(a: Boolean, b: Unit) {
}
```

我们构建了一个名叫 `BooleanProductUnit` 的类, 分别存在一个类型为 `Boolean` 的`参数 a`, 以及另外一个类型为 `Unit` 的`参数 b`



而该实例的取值为:

```kotlin
val a = BooleanProductUnit(false, Unit)
val a = BooleanProductUnit(true, Unit)
```



此处记住前面的 积类型 : `2 * 1 = 2` 可以看出最多只能有两种取值, 符合我们的猜想



当我们在利用类, 进行组合的时候, 实际上就是一种 `product 操作`, 积类型可以看作同时持有某些类型的类型



比如上面的 `BooleanProduct` 类型就是同时持有 `Boolean` 和 `Unit` 类型



由于我们可以根据计数来判断某种类型或者某种类的取值, 所以计数还能用在编译时期对 `when` 之类的语句做分支检查



### 和类型与密封类



前面说的积类型对应着前面的 乘法, 那么和类型顾名思义对应着代数中的加法.



有个问题需要判断, 那就是**枚举**是**积类型**还是**和类型**?



这个很好判断:

```kotlin
enum class Day { SUN, MON, TUE, WED, THU, FRI, SAT }
```



我们可以计算他的计数

它总共有这么几种结果:



```kotlin
val a = Day.SUN
val b = Day.MON
val c = Day.TUE
val d = Day.WED
val e = Day.THU
val f = Day.FRI
val g = Day.SAT
```



`1 + 1 + 1 + 1 + 1 + 1 + 1 = 7`



它总共有 7 种取值的可能



我们通过计算 **计数** 的过程使用的是 **+ 操作符**, 所以它是 **和类型**



我们来总结下`和类型(sum)` 的特点:

1. **和类型是类型安全的**, 它是一个闭环, 我们知晓他们的所有取值可能, 除了这些取值可能外, 就没有其他值了, 不用去担心非法情况
2. 和类型是一种 `OR`关系. 作为比较, 积类型可以拥有好几种类型是一种 `and` 关系. 比如前面的 `BooleanProductUnit`就是同时拥有`Boolean` 和 `Unit`, 这种同时就是 `AND 关系`的一种表现. 而和类型一次只能是其中的某种类型, 要么 是 `SUN` 要么是 `MON`, 不能同时拥有两种类型, 所以它代表 `OR` 的含义



下面就是和类型的关系:



![image.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/8b17b1c7b3fe4c83afc92b154a3bd634~tplv-k3u1fbpfcp-watermark.image?)



下图是积类型:

![image.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/472edce56f814e7dbe12b7d7500514ec~tplv-k3u1fbpfcp-watermark.image?)



我们还可以使用 **密封类** 代替 **枚举类**



```kotlin
sealed class Day {
   class SUN: Day()
   class MON: Day()
   class TUE: Day()
   class WED: Day()
   class THU: Day()
   class FRI: Day()
   class SAT: Day()
}
```



> 在 kotlin 1.1 之后, 密封类中 的  `SUN` 这些子类可以不用写在 Day 类作用域内, 可以写在同一个文件中
>
> ```kotlin
> sealed class Day {
> }
> class SUN: Day()
> class MON: Day()
> class TUE: Day()
> class WED: Day()
> class THU: Day()
> class FRI: Day()
> class SAT: Day()
> ```



**密封类**的好处是配合 `when`, 使用 `when` 可以不用再添加 `else` 分支了



```kotlin
fun schedule(day: Day): String = when (day) {
   is SUN -> "aaa"
   is FRI -> "bbb"
   is MON -> "ccc"
   is SAT -> "ddd"
   is THU -> "eee"
   is TUE -> "fff"
   is WED -> "ggg"
}
```



只要你添加了新的分支, 就会报错, 如果你没有添加完整的分支, 也会报错



这就是 `ADT` 配合 `when 表达式`的例子, 可以看出`和类型`是`类型安全`的



### 构造代数数据类型(怎么用?)



我们现在需要判断一个几何图形是 三角形? 圆形? 还是长方形?



拿到这个问题域, 我们可以知晓, 这几个几何图形太过具体, 需要进行抽象处理



提取可抽象的部分: 图形, 定义`密封类 Shape`



```kotlin
sealed class Shape {
}
class Circle(val radius: Double): Shape()
class Rectangle(val width: Double, val height: Double): Shape()
class Triangle(val base: Double, val height: Double): Shape()
```



这样我们就定义出一个 `ADT` **和类型**: `Shape` 和 `Circle` `Rectangle` 和 `Triangle` 三个**积类型**



`Shape` 是`和类型`, 很好判断: 因为他的计数通过 `+ 加号`计算出来的

 `Circle` `Rectangle` 和 `Triangle` 三个是**积类型**也很好判断: 通过 `Double 类型`组合成**积类型**



这样我们就可以使用 密封类 配和 `when`表达式



```kotlin
fun getArea(shape: Shape): Double = when(shape) {
   is Circle -> Math.PI * shape.radius * shape.radius
   is Rectangle -> shape.width * shape.height
   is Triangle -> shape.base * shape.height / 2.0
}
```



> `ADT`需要配合**模式匹配**才能够体现出最大的作用, 但是 `kotlin` 并没有在几大的程度上支持模式匹配, 然而 `kotlin` 表达式一九四非常强大的语言特性



# 模式匹配

> 本章将告诉你函数式编程中的模式匹配, 你将了解为什么需要它, 以及如何使用模式匹配来组织业务, 虽然 `kotlin` 没有完整的模式匹配, 但可以配合 `when 表达式`完成一些功能



本章主要内容:

1. 什么是模式匹配?
2. 



## 模式匹配的使用场景



遇到一些复杂的数据结构, 比如树. 在对树进行操作的时候, 我们可以访问其结构内部的某个属性, Java 常用的方法是定义一个 类似 getter 的函数, 来访问某个属性



然而这显然不现实, 那些复杂的数据结构并没有给我们提供那么多方法. 有时候我们可能很难可以直接定位到我们需要的元素, 而是一层一层的访问过去, 然后再获取其中的属性. 进行相关操作, 比如 链表.





### 什么是模式匹配?



模式 和 匹配



选定模式, 运行该模式进行匹配



java 的正则表达式就是模式匹配的一种



```java
String text = "Hello World";
Pattern pattern = Pattern.compile("\\w+");
boolean isMatch = pattern.match(text).matches(pattern, text);
```



模式匹配除了正则表达式, 还有许多其他表达式



前面的笔记中, 我们对 表达式 有了具体的归纳: 

**凡是能够求出特定值的组合都可以被叫做表达式**



而模式匹配, 所匹配的内容就是表达式, 构建模式的过程就是在构造表达式.



### 常见的模式



> 模式就是表达式



#### 常量模式



常量模式匹配非常简单, 就是 `if-else` `switch-case`



```kotlin
fun constantPattern(a: Int) = when(a) {
    1 -> "it is 1"
    2 -> "it is 2"
    else -> "it is other number"
}
```



#### 类型模式



对类型进行匹配



```kotlin
sealed class Shape {
}
class Circle(val radius: Double): Shape()
class Rectangle(val width: Double, val height: Double): Shape()
class Triangle(val base: Double, val height: Double): Shape()

fun getArea(shape: Shape): Double = when(shape) {
   is Circle -> Math.PI * shape.radius * shape.radius
   is Rectangle -> shape.width * shape.height
   is Triangle -> shape.base * shape.height / 2.0
}
```



#### 逻辑表达式模式



```kotlin
fun logicPattern01(a: Int) = when (a) {
   in 2..11 -> (a.toString() + "is a smaller than 10 and bigger than 1")
   else -> "Maybe $a is bigger than 10, or smaller than 1"
}

fun logicPattern02(a: String) = when {
   a.contains("Yison") -> "Something is about Yison"
   else -> "it's none of Yison's business"
}
```



> 以上三种都是简单的模式匹配, 但看到这里你会发现这和普通的 `if-else`有什么区别? 凭什么学了半天 计数 代数(和类型和积类型) 你就给我整这个???





### 处理嵌套表达式



我们了解了一些常见的匹配模式, 但是不够, 那些都太过于简单了, 不能体现出模式匹配的好处



那 有没有 if-else 实现起来比较复杂的语句, 而使用模式匹配比较简单的呢?



答案是肯定的



我们定义如下结构:



```kotlin
sealed class Expr {
   // Num类表示某个整数的值
   data class Num(val value: Int) : Expr()
   // 是一个树形结构, 它被用来表示一些复杂的表达式, 其中opName 属性表示常见的操作符, 比如 : + - * /
   data class Operate(val opName: String, val left: Expr, val right: Expr) : Expr()
}
```



接下来我们可以提出一些需求, 比如 `1 + 0` 可以被简略为 `1`, `0 + 1` 可以被简化为 `1`



如果使用传统方式判断将会是这样:

```kotlin
fun simplifyExpr(expr: Expr): Expr = if (expr is Expr.Num) {
   expr
} else if (expr is Expr.Operate && expr.opName == "+" && expr.left is Expr.Num && expr.left.value == 0) {
   expr.right
} else if (expr is Expr.Operate && expr.opName == "+" && expr.right is Expr.Num && expr.right.value == 0) {
   expr.left
} else expr
```

> 代码中充斥着智能类型转换



记住, 这是一个简化表达式的函数



首先拿到 一个 `expr` 可能是 数字, 也可能是操作符



所以需要判断



如果是 数字 的话不需要简化, 可以直接返回



如果是操作符的话, 需要判断是什么操作符, 操作符是左边为数字还是右边为数字, 该数字是不是 `0` , 如果是 `0` 则需要简化



过程非常的复杂



如果使用`when`的传统方式转换将会是:

```kotlin
fun simplifyExpr02(expr: Expr): Expr = when {
   (expr is Expr.Operate) && (expr.opName == "+") && (expr.right is Expr.Num) && (expr.right.value == 0) -> expr.left
   (expr is Expr.Operate) && (expr.opName == "+") && (expr.left is Expr.Num) && (expr.left.value == 0) -> expr.right
   else -> expr
}
```



这么做变化不大... 还是很复杂, 这种通过条件判断的方式真的很复杂



那我们还有什么方法呢?



#### 通过Scala找点灵感



在 Scala 中使用模式匹配特别简单

```scala
sealed trait Expr
case class Num(value: Int) extends Expr
case class Operate(opName: String, left: Expr, right: Expr) extends Expr
```



```scala
def simplifyExpr(expr: Expr): Expr = expr match {
    case Operate("+", Num(0), x) => x
    case Operate("+", x, Num(0)) => x
    case _ => expr
}
```



### kotlin中使用 when 解决



在 kotlin 中我们可以通过找 计数 的方式



对, 就是根据**代数数据类型**计算出**计数**



`Expr` 如果不看需求的话, 只有两种情况: 要么是 `Num`, 要么是 `Operate`



这明显是 **代数数据类型** 的 **和类型**



我们知道, 和类型是把通过计算计数的方式将所有结果罗列出来



```kotlin
fun simplifyExpr(expr: Expr): Expr = when(expr) {
   is Expr.Num -> TODO()
   is Expr.Operate -> TODO()
}
```



`is Expr.Num -> TODO()` 这个分支, 判断出来 `expr` 是数字, 数字不需要简化, 可以直接返回

```kotlin
fun simplifyExpr(expr: Expr): Expr = when(expr) {
   is Expr.Num -> expr
   is Expr.Operate -> TODO()
}
```

接着我们判断:

`is Expr.Operate -> TODO()` 这个分支是计数类型的另一种 积类型



为什么呢?

通过需求分析:

 `1 + 0` 可以被简略为 `1`, `1 + 0` 可以被简化为 `0`

我们可以得出三种情况, 要么是右边数字为0, 要么是左边数字为0, 最后一种就是不满足条件的情况



```kotlin
fun simplifyExpr03(expr: Expr): Expr = when (expr) {
   is Expr.Num -> expr
   is Expr.Operate -> when (expr) {
      Expr.Operate("+", Expr.Num(0), expr.right) -> expr.right
      Expr.Operate("+", expr.left, Expr.Num(0)) -> expr.left
      else -> expr
   }
}
```



看起来简单多了, 但是由于 `kotlin` 不支持真正的模式匹配, 所以在遇到这种下面情况, `kotlin` 就比较乏力了

`val expr = Expr.Operate("+", Expr.Num(0), Expr.Operate("+", Expr.Num(1), Expr.Num(0)))`



在scala中要解决该问题可以使用这种方式

`case Operate("+", Num(0), Operate("+", left, Num(0))) => left`



如果采用  kotlin 的方式我们需要递归实现:

```kotlin
fun simplifyExpr04(expr: Expr): Expr = when (expr) {
   is Expr.Num -> expr
   is Expr.Operate -> when (expr) {
      Expr.Operate("+", Expr.Num(0), expr.right) -> simplifyExpr04(expr.right)
      Expr.Operate("+", expr.left, Expr.Num(0)) -> expr.left
      else -> expr
   }
}
```



某些情况下, 我们必须访问两层结构, 并且用递归又实现不了, 在 kotlin 中只能这样写:

```kotlin
fun simplifyExpr05(expr: Expr): Expr = when (expr) {
   is Expr.Num -> expr
   is Expr.Operate -> when {
      (expr.left is Expr.Num && expr.left.value == 0) && (expr.right is Expr.Operate) -> when (expr.right) {
         Expr.Operate("+", expr.right.left, Expr.Num(0)) -> expr.right.left
         else -> expr.right
      }
      else -> expr
   }
}
```



又回到复杂的条件判断环节



## 增强Kotlin模式匹配



实现模式匹配的技术都有:

1. 类型测试/类型转换(Type-Test/Type-Cast)
2. 面向对象分解(Object-Oriented Decomposition)
3. 访问者设计模式(Visitor)
4. Typecase
5. 样本类(Case Classes)
6. 抽取器(Extractor)



只有后面3种 Kotlin 还不能实现, 或者说实现起来比较困难



### 类型测试/类型转换



`Kotlin`可以进行类型测试和`Smart Casts 智能类型转化`



`expr.left is Expr.Num && expr.left.value == 0`

但是这种方式会存在一些缺点, 所以这种方式基本无法增强`koltin`的模式匹配能力



### 面向对象的分解

`expr.left is Expr.Num && expr.left.value == 0`这段代码方向什么问题了么?



每次判断类型都需要 `is xxx`, 但该代码的功能其实就是判断 `value` 是不是 等于 `0` 而已



所以可以包装成 `expr.isZero()` 



这样之后, 我们就可以不需要重复编写相同的代码了...



而本章需要介绍的 **面向对象的分解** 就采用了这种思路: **我们通过在父类中定义一系列的测试方法(比如上面的测试是否为数值), 然后在子类种实现的这些方法, 就可以在不同的子类种做出响应的操作**



我们在上一节实现了一个比较吃力的例子:

`val expr = Expr.Operate("+", Expr.Num(0), Expr.Operate("+", Expr.Num(1), Expr.Num(0)))`



如果要更加简单的匹配上面的表达式, 我们该怎么做?



首先, 需要判断 `0 + x` 或者 x + 0 , 关于这样的判断我们在前面写了许多的方式, 所以我们可以将这一多次用到的操作定义成一个方法. 简单的实现如下:



```kotlin
sealed class Expr {
   abstract fun isZero(): Boolean
   abstract fun isAddZero(): Boolean
   abstract fun left(): Expr
   abstract fun right(): Expr
   data class Num(val value: Int) : Expr() {
      override fun isZero(): Boolean = this.value == 0
      override fun isAddZero(): Boolean = false
      override fun left(): Expr {
         throw Throwable("no element")
      }
      override fun right(): Expr {
         throw Throwable("no element")
      }
   }
   data class Operate(val opName: String, val left: Expr, val right: Expr) : Expr() {
      override fun isZero(): Boolean {
         return false
      }
      override fun isAddZero(): Boolean {
         return this.opName == "+" && (this.left.isZero() || this.right.isZero())
      }
      override fun left(): Expr = this.left
      override fun right(): Expr = this.right
   }
}
```



```kotlin
fun simplifyExpr(expr: Expr): Expr = when {
   expr.isAddZero() && expr.isAddZero() && expr.right().left().isZero() -> expr.right().right()
   else -> expr
}
```



```kotlin
fun main() {
   val expr = Expr.Operate("+", Expr.Num(0), Expr.Operate("+", Expr.Num(0), Expr.Num(1)))
   simplifyExpr(expr)
}
```



但这种的代价实在太大了, 直观表现出来的现象就是 代码 膨胀

而且还需要实现很多方法, 不切实际, 不好用. 还不如直接写 Scala 的代码呢...



有没有解决办法呢?



有, 那就是访问者设计模式



### 访问者设计模式



主要操作如下:



新建一个 `Visitor 类`, 主要功能是起到访问的作用, 用它来访问我们需要进行操作的类, 比如 `Expr`



`Visitor类`种会定义多个 `visit 方法`, 这些方法的名称相同, 但是参数不同, 参数的类型都是 `Expr` 的子类



接着我们需要为每个子类都定义一个 `accept 方法`, 这些方法用来将访问者对象注入, 然后访问者对象就可以对目标类的不同的子类进行一些不同的操作了



```kotlin
class Visitor {
   fun visit(expr: Expr.Num): Boolean = false
   fun visit(expr: Expr.Operate): Boolean = when(expr) {
      Expr.Operate("+", Expr.Num(0), expr.right) -> true
      Expr.Operate("+", expr.left, Expr.Num(0)) -> true
      else -> false
   }
}

sealed class Expr {
   abstract fun accept(v: Visitor): Boolean
   class Num(val value: Int) : Expr() {
      override fun accept(v: Visitor): Boolean {
         return v.visit(this)
      }
   }
   class Operate(val opName: String, val left: Expr, val right: Expr) : Expr() {
      override fun accept(v: Visitor): Boolean {
         return v.visit(this)
      }
   }
}
```



> 说这么多废话, 害... 不就是定义了个 Visitor 类, 里面包装了所有 Expr 子类的功能罢了

