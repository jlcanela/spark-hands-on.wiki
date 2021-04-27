# Data types

A data type is associated to any data: 

More details about types system in scala : https://docs.scala-lang.org/tour/unified-types.html

## Anyval data types

Here are some examples of AnyVal values (Double, Float, Long, Int, Short, Byte, Unit, Boolean, Char)

1 is an Int, an Integer value between Int.MinValue = -2147483648 and Int.MaxValue = 2147483647
```
> 1 
res1: 1
```

1L is a Long, a Long Integer value between Long.MinValue = -9223372036854775808 and Long.MaxValue = 9223372036854775807
```
> 1L
res2: Long = 1
```

1f is a Float, a Floating Point value with Simple precision between Float.MinValue = -3.4028235E38 and Float.MaxValue = 3.4028235E38
```
> 1f
res3: Float = 1.0
```

1d is a Double, a Floating Point value with Double precision between Double.MinValue = -1.7976931348623157E308 and Double.MaxValue = 1.7976931348623157E308
```
1d
res4: Double = 1.0
```

'c' is the char c, an unicode character with a value between 0x0000 and 0xFFFF
```
> 'c'
res5: Char = c
```

## AnyRef Data types

AnyRef values that references an "Object" in memory (aka, a Pointer)

A case class is class having multiple members or attributes. 
Example of a Person case class: 
case class Person(firstName: String, lastName: String)

```
> case class Person(firstName: String, lastName: String)
defined class Person
> val johnDoe = Person("John", "Doe")
johnDoe: Person = Person(John,Doe)
```

It is possible to extract a field from a case class 
```
> val firstName = johnDoe.firstName
firstName: String = John
```

A tuple is a combination of multiple values similar to case classes
```
> val tupleJohn = ("John", "Doe", 25)
tupleJohn: (String, String, Int) = (John,Doe,25)
```

It is possible to extract a field from a tuple 
```
> val lastName = tupleJohn._2
lastName: String = Doe
```

## Arrays

An array is an array of values 
```
> val arr = Array(1, 2, 3)
arr: Array[Int] = Array(1, 2, 3)
```

Array is a generic class, its type parameter T describes the type of the values inside the Array
arr is an Array of Int 

```
> val arrString = Array("1", "2", "3")
arrString: Array[String] = Array(1, 2, 3)
```

What happen if we mix String and Int ? 

```
> val arrAny = Array(1, "2", 3)
arrAny: Array[Any] = Array(1, 2, 3)
```

The common ancestor between Int and String is Any, the type is automatically inferred by scala compiler. 
It is considered a best practice to always define the expected type. 

If we want to avoid getting an Array[Any], we could do the following:
```
> val dataToProcess = Array(1, "2", 3)
> val dataToProcess = Array(1.toString, "2".toString, 3.toString)
```

If we apply a transformation for each element, scala compiler is inferring the correct type. 

It is possible to apply the same transformation to an Array using the map method. 
```
val dataToProcess = Array(1, "2", 3)
def convertToString(a: Any) = a.toString
val arrString2 = dataToProcess.map(convertToString)
arrString2: Array[String] = Array(1, 2, 3)
```

## Focus on functions

it is possible to define directly an anonymous function: 
```
dataToProcess.map(anything => anything.toString)
```

if we specify the type of the parameters it produces a compilation error: 
```
dataToProcess.map(anything: Any => anything.toString)
<console>:26: error: not found: value anything
       dataToProcess.map(anything: Any => anything.toString)
```

The solution is to use the bracket () to indicate to the scala compiler that (anything: Any) is the parameter of the function 
dataToProcess.map((anything: Any) => anything.toString)

If we consider the following function 
```
def convertIntToString(a: Int): String = a.toString
convertIntToString: (a: Int)String
```

We can use it directly:
```
val s = convertIntToString(1)
s: String = 1
```

If we try to use it as a parameter of a function taking a parameter of a different type, the compiler warns us: 
```
dataToProcess.map(convertIntToString)
<console>:28: error: type mismatch;
 found   : Int => String
 required: Any => ?
       dataToProcess.map(convertIntToString)
```

## Product Type

A case class is a "Product" class, it provides a set of functions
- allowing safe use of object inside hash collections such as HashMap
  defining the hashCode the proper way
- helper functions 
  - productArity: to know the number of attributes of the object 
  - productElement(i: Int): to retreive a given attribute 

Let’s assign the case class constructor to a value : 
```
val constructor = Person.apply _
val p = createPerson("firstName", "lastName")
```

There are similarities between tuples and product classes. 

If we consider the tuple t1: 
```
val t1 = ("John", "Smith")
```

If we use the helper function tupled, transforming a multi-parameters functions into a function with a single tuple parameter 
```
val tupleConstructor = createPerson.tupled
val p = tubleConstructor(t1)
```

Combine case classes and collections such as Arrays : 
```
val persons = Array(johnDoe)
val persons = Array(johnDoe, Person("Melinda", "May")
```

## Compatibility of type

When we define an Any variable, it’s possible to assign to it an Int type: 
```
val i : Int = 1
var a : Any = "a"
a = i 
```

Even if the type are not the same, the internal value is the same, and equality is fine: 
``` 
i == a
true 
```

Does it work for arrays ? 
```
val intArray = Array(1,2,3)
var anyArray : Array[Any] = Array(1,2)
anyArray = intArray
<console>:27: error: type mismatch;
 found   : Array[Int]
 required: Array[Any]
Note: Int <: Any, but class Array is invariant in type T.
You may wish to investigate a wildcard type such as `_ <: Any`. (SLS 3.2.10)
       anyArray = intArray
```

Arrays are invariant and we must have exactly the right type

Does it work for other scala collections ? 
```
val intSeq = Seq(1,2,3)
var anySeq : Seq[Any] = Seq()
anySeq = intSeq
```

Scala collections are covariant: Option, Seq, List, Map.

Variance of functions is not in the scope of the course. 
For more details regarding the variance: https://en.wikipedia.org/wiki/Covariance_and_contravariance_(computer_science)

## Data Quality

If we define the following case class: 
```
case class Person(firstName: String, lastName: String, age: Int)
```

It’s possible to assign negative age to a person, this imply a lot of questions to be answered regarding data processing. 
```
val johnSmith = Person("John", "Smith", -50)
```

To be sure the person class is created correctly = with only acceptable values, one can use a constructor function so that only valid instances of Person can be created. 

## Issues with Double

Because of how double precision floating point numbers are managed by the CPU, the error computation can have a significant impact:
```
val maxDouble = Double.MaxValue
maxDouble - 1
(maxDouble - 1) == maxDouble 
val minDouble = Double.MinValue
(minDouble + 1) == minDouble
```

For more details on Double precision floating point numbers : https://en.wikipedia.org/wiki/Double-precision_floating-point_format.

A solution is to use BigDecimal:
```
val a = BigDecimal.long2bigDecimal(1000000000000000001L)
// a: scala.math.BigDecimal = 1000000000000000001
val b = a * a *a
//b: scala.math.BigDecimal = 1.000000000000000003000000000000000E+54
```

Sometimes the additional computational cost of BigDecimal is a problem. A more simple solution, the fixed point numbers is often used. 
```
val amount = 10.25  // €
// amount: Double = 10.25

val fixedPoint = (amount * 100).toInt
//fixedPoint: Int = 1025
```

## Using try/catch to catch errors

We can use try/catch construct to manage errors:
```
def convertToValue(s: String) = try { 
  s.toLong 
} catch { 
  case _ : Throwable => 0L 
} 
convertToValue("0")
// 0
convertToValue("0a")
// 0
```

It’s not possible to differentiate the case when there is an error and the case there is no error.

Another way to do it is to use an Option Data Type: 
```
def convertToValue(s: String) = try { 
  Some(s.toLong)
} catch { 
  case _ : Throwable => None
} 
scala> convertToValue("10")
// Option[Long] = Some(10)

scala> convertToValue("10a")
// : Option[Long] = None
```

## Another issue with overflow

If we multiply by 2 the biggest long:
```
def multiplyByTwo(l: Long) = l * 2
multiplyByTwo(Long.MaxValue)
// Long = -2
```

We could consider a safer implementation: 
```
def multiplyByTwo(l: Long) = if (l < (Long.MaxValue/2)) { 
  Some(l * 2) 
} else { 
  None 
} 
```

## Combining functions returning an Option

```
def composedFunction(s: String) = convertToValue(s).map(multiplyByTwo)
composedFunction("1")
```

The problem is that the Option Data Type is nested. 
```
composedFunction("1")
// Option[Option[Long]] = Some(Some(2))
```

A quick fix is to "flatten" the result: 
```
def composedFunction(s: String) = convertToValue(s).map(multiplyByTwo).flatten
composedFunction("1")
// Some(2)
``` 


We can also use the flatMap method:
```
// f: A => B, g: B => C, h = f andThen g
// f: String => Option[Long], g : Long => Option[Long], h = f ~~~~ g 
def composedFunction(s: String) = convertToValue(s).flatMap(multiplyByTwo)
composedFunction("1")
// Some(2)
```

Another way to do it is to use the for comprehension:
```
def composedFunction(s: String) = for {
r <- convertToValue(s)
d <- multiplyByTwo(r)
} yield d 
```
