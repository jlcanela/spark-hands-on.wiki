## Expression

When you type an expression, the shell computes and displays the results:
```
1
1+1
1+(2*3)
```

To define a value whose value cannot be changed:
```
val a = 1
a = 2 // will not work as value cannot be changed
```

To define a variable whose value can be changed:
```
val b = 1
b = 2
```

Scala is a typed languages, to see the various types, you can consult the documentation https://docs.scala-lang.org/tour/unified-types.html#:~:text=Scala%20Type%20Hierarchy&text=AnyVal%20represents%20value%20types.,which%20carries%20no%20meaningful%20information.

To define a variable with the associated type: 
```
val aInt: Int = 1 
val anotherInt: Int = "q" // will fail, a string cannot be associated to an Int
```

To define a simple function:
```
def myFunc() = "hello"  // the simplest function
```

[String interpolation](https://docs.scala-lang.org/overviews/core/string-interpolation.html) is very useful:
```
def greeting(name: String) = s"hello ${name}"  // this is called string interpolation 
greeting("Mike") // will return the string "hello Mike"
```

A usefull Scala collection is sequence of values: 
```
val seq = Seq("A", "B", "C")
```

A sequence can be transformed using the **map** function
```
Seq(1, 2, 3).map((i: Int) => i *2) // will return Seq(2, 4, 6)
```

The special character ’_’ can replace the (i: Int) variable:
```
Seq(1, 2, 3).map(_ * 2) // will return Seq(2, 4, 6)
```

Scala manages automatically conversion of type: 
```
Seq(1, 2, 3).map(_ + "A") // will return Seq("1A", "2A", "3A") which is a Seq[String]
```

Scala support the [generics](https://docs.scala-lang.org/tour/generic-classes.html), like Java:
```
val seq: Seq[Int] = Seq(1, 2, 3) // the seq value contains Int values
val seq: Seq[String] = Seq("A", "B", "C") // the seq value contains String values
``` 

It’s very useful to use map function with a meaningfull method:
```
def addA(i: Int) = i + "A" // String return type is infered automatically
Seq(1, 2, 3).map(addA) // returns a Seq[String]
```

Note that the method + have the same name for Int and String, but do not do the same thing:
```
1 + 1 // + is the addition of Ints
"A" + "B" // + is the concatenation of Strings
```

The String class or Integer class allows parsing of String value into Integer: 
```
"1".toInt // returns 1 using String class
Integer.parseInt("1") // returns 1 using Integer class
```

[Regular Expressions](https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html) are a powerful tool for the Data Engineer :
```
val T = "t".r  // creates a regular expression to find all the "t" in the target string
T.findAllIn("test") // will find all "t" in the string
T.findAllIn("t12abc").toList // convert the Seq into a List
```

Pattern matching can be simple construct:
```
1 match {
  case 1 => println("good")
  case 2 => println("bad")
}
```

It can also be used directly with Regular Expressions:
```
"t" match {
  case T(variable) => println(variable)
  case _ => println("not found")
}
```

Pattern matching is using internally the unapplySeq function:
```
T.unapplySeq("t")
```

More complex regular expressions can be used:
```
"t|T\\d{2,4}".r.findAllIn("T1234abc").toList
```

Using a capture group with "()" and greedy quantifiers "{}" is very useful:
```
val REGEX = "(t|T)\\d{2,4}".r
"t1234abc" match {
  case REGEX(variable) => println(variable)
  case _ => println("notfound")
}
```

Don’t forget to explore others regular expressions constructs:
```
"\\d".r // to find digits
"\\D".r // to find non digits
"[a-z]".r // to find characters between ’a’ and ’z’
"a+b*".r // to find at least one ’a’ and zero or more ’b’
```

To display the console history:
```
:history
```

To parse a number between non numbers: 
```
val Number = "\\D*(\\d+)\\D*".r
def convert(s : String) : Int = s match { case Number(v) => v.toInt ; case _ => -1 }

val myvalues = Seq("1", "2", "A1", "1A", "A1B", "AAAA12222AAAA")
myvalues.map(convert)
```

Note that using value '-1' to mean 'not a valid value' can done using either Null or Option patterns. The '+' is important in the regular expression, it prevents the error case when an empty string is parsed and toInt function is called with empty string which causes an error.

Multiple capture groups in the regular expression enables extraction of multiple values:
```
val Number = "(\\d+)\\D+(\\d+)".r
Number.unapplySeq("1 1")
```

A tuples contains multiple values: 
```
val tuple = (1, 2, 3)
```

The tuples can contains multiple types:
```
val tuple = (1, "A", 2.3)
```

Tuples can be used in conjonction with regular expressions to extract multiple values:
```
def convert(s : String) : (Int,Int) = s match { 
  case Number(a, b) => (a.toInt, b.toInt)
  case _ => (-1, -1)
}
convert("1 1")
```

To extract the values from the tuple:
```
val tuple = (1,1)
tuple._1
tuple._2
val tuple2 = (1,2,3,4)
tuple2._4
```

To create a [case class](https://docs.scala-lang.org/tour/case-classes.html):
```
case class Person(firstname: String)
val mike = Person("Mike")
println(mike.firstname)

case class Person(firstname: String, age: Int)
val mike = Person("Mike", 27)
```

Case classes are used in conjonctions with methods and collections:
```
def personToFirstName(p: Person) = p.firstname
val persons = Seq(mike)
persons.map(personToFirstName)
```

Collections also have filter:
```
Seq(1, 2).filter( _ == 1) // keep all elements with value 1
Seq(1, 2).filter( _ % 2 == 0) // keep all odd values
Seq(1, 2).filter( _ % 2 == 1) // keep all even values
Seq(1, 2).filter( _ >  1) // keep all values strictly greater than 1
```

Anonymous function can also be used:
```
Seq(1, 2).filter( (x : Int) => x >  1)
Seq(1, 2).filter( (x : Int) => !(x >  1))
```

Exercice:
* given we have a seq of persons
* define a function, which takes a sequence of person, returns a sequence of persons whose age is greater than 18.
```
case class Person(firstname: String, age: Int)
def isAdult(age: Int) = age > 18
def keepAdults(seq: Seq[Person]) : Seq[Person] = seq.filter(isAdult)

val person1 = Person("Mike", 27)
val person2 = Person("Shutima", 28)
val person3 = Person(firstname="Segun", age = 16)
val persons : Seq[Person] = Seq(person1, person2, person3)
keepAdults(persons)
```

Example of data:
```
case class Customer(customerId : String, customerUniqueId : String, customerZipCodePrefix : String, customerCity : String, customerState : String)

val customers = Seq(Customer("06b8999e2fba1a1fbc88172c00ba8bc7","861eff4711a542e4b93843c6dd7febb0","14409","franca","SP"), Customer("18955e83d337fd6b2def6b18a428ac77","290c77bc529b7ac935b93aa66c333dc3","09790","sao bernardo do campo","SP"))

def extractCustomers(seq: Seq[Customer]): Seq[Customer] = seq.filter((p) => p.customerZipCode.startsWith("14"))
```

To download the file, curl is very often used from command files:
```
// man curl => provides all help you need to use curl
curl https://www1.ncdc.noaa.gov/pub/data/cdo/samples/PRECIP_HLY_sample_csv.csv -o PRECIP_HLY_sample_csv.csv
```

Regarding security with CURL:
* a lot of parameters are related to encrytion, security and SSL
* when you a custom certificate is used, very often curl generates error like ": (60) SSL certificate problem: Invalid certificate chain"
  * very often it’s a very bad "code smell" or "configuration smell"
  * people will propose solutions like "http.sslVerify false", and for curl use of "-k" or "--insecure"
  * in this case the SSL certificate will no longer be properly checked
  * it’s a WRONG SOLUTION, NEVER DEACTIVATE SECURITY IN PRODUCTION
* a better solution is to register the cacert using "--cacert <file>"

To read the file using scala library:
```
val content = scala.io.Source.fromFile(new java.io.File("/home/jlcanela/PRECIP_HLY_sample_csv.csv")).getLines.toList
content.drop(1).take(2) // drop first line containing header and transform string to collection using "," separator
```

Example with Precipitation sample:
```
case class PrecipitationSample(station: String, stationName: String, elevation: Double, latitude: Double, longitude: Double, date: String, hpcp: Int, measurement: String, qualityFlag: String)
```

The various errors which could happen are:
* header not compliant: the expected header is not the right one
* header is different
  * because of blank space
  * because of order of columns
* data is invalid
  * because of use of another separator instead of the expected one
  * separator also used in the data and causes a column mismatch in the extracted data
  * encoding mismatch: encoding is not the expected one 
  * datetime representation is not the expected one
    * datetime value can also be dependant of context
  * locale could be incorrect, which causes issues with datetime representation / currency / numbers
* data is too big and causes memory issues

Regarding String encoding, to get the corresponding bytes from a String
```
// UTF8 -> Unicode
"é".getBytes("UTF-8")
```

To get the CSV content:
```
val data="""STATION,STATION_NAME,ELEVATION,LATITUDE,LONGITUDE,DATE,HPCP,Measurement Flag,Quality Flag
COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 00:00,99999,],
COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 01:00,0,g,
COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100102 06:00,1, ,
"""
```

To display the data:
```
data.split("\n").foreach(println)
```

Assignement to val or var:
```
val seq = Seq("a", "b")
val Seq(a, b) = seq
```

Example with "_":
```
353  person
354  case class Person(firstName: String, age: Int)
355  val mike= Person("Mike", 27)
356  val Person(firstName, age) = mike
357  val Person(firstName, _) = mike
358  val firstName = mike.firstName
```

Example with List:
```
359  data
360  data.split("\n")
361  Seq(1, 2)
362  List(1, 2)
363  res25.headd
364  res25.head
365  res25.tail
366  ///(A, (B, (C, D))))
367  val theList = List("A", "B", "C", "D")
368  theList.head
369  theList.tail
370  theList.tail.head
371  theList.tail.tail
372  theList.tail.tail.head
373  theList.tail.tail.tail
374  theList.tail.tail.tail.head
375  theList.tail.tail.tail.tail
376  theList.tail.tail.tail.tail.head
377  data.split("\n")
378  data.split("\n").toList
379  val List(headers, values) = data.split("\n").toList
380  val headers :: values = data.split("\n").toList
381  1 :: 2
382  1 :: 2 :: Nil
383  1 :: 2 :: Nil
384  Nil
385  1 :: Nil
386   val headers :: values = data.split("\n").toList
387  headers
388  values
389  // Cons operator
390  // = how to construct a list
391  // Cons(head, tail)
392  // this a is a standard data structure
393  ::
394  1 :: Nil
395  1 :: Nil
396  new scala.collection.immutable.::(1, Nil)
397  case class BasicList[T](head: T, tail: BasicList[T])
398  case class BasicList[T](head: T, tail: BasicList[T])
399  val empty = BasicList(0, null)
400  val aSampleList = BasicList(1, empty)
401  val BasicList(head, tail) = aSampleList
402  val headInt :: tailInt = List(1)
403  val headInt :: tailInt = List(1)
404  Nil
405  val T = "t".r
406  val T(t) = "t"
407  val headers :: values = data.split("\n").toList
408  val a :: b = List("a", "b")
409  val a :: b = List("a", "b")
410  val a :: b = List("a", "b", "c")
411  val headers :: values = data.split("\n").toList
412  headers
413  values
414  headers.split(",")
415  headers.split(",").map(_.toLowerCase)
416  :history
```

Example with assignation of values:
```
val a = 1
val a, b = 1
case class Person(firstName: String, age: Int)

val mike= Person("Mike", 27)
val Person(a, b)  = mike

val (a, b)  = Seq(1, 2)
val Seq(a, b)  = Seq(1, 2)
val List(a, b)  = List(1, 2)
val a :: b   = List(1, 2)
```

Note that colon  "::" extraction operator can extract head and tail of the List

Converting case of a string: 
```
429  headers
430  headers.split(",")
431  val station = headers(0)
432  val station = res55(05
433  val station = res55(0)
434  val (s, tation) = res55(0).toList
435  val s :: ation = res55(0).toList
436  s.toUpper + ation.toLower
437  s.toUpper + ation.mkString().toLower
438  ation
439  ation.mkString()
440  ation.mkString("")
441  ation.mkString("").toLowerCase
442  s.toUpper + ation.mkString("").toLowerCase
443  val s :: ation = res55(0).toList
444  s.toUpper + ation.mkString("").toLowerCase
445  val h1 = headers(05
446  val h1 = headers(0)
447  val h1 = headers.split(",")(0)
448  h1(0).toUpper + h1.substring(1).toLo
449  h1(0).toUpper + h1.substring(1).toLowerCase
450  val h1 = headers.split(",")(0)
451  h1(0).toUpper + h1.substring(1).toLowerCase
452  headers
453  // write a function to convert the headers to PascalCase with "_" or " " separators
454  // => Station, StationName, Elevation, Latitude, Longitude, Date, Hpcp, MeasurementFlag, QualityFlag
455  def headersToPascalCase(headers: String): Seq[String] = ???
456  def headersToPascalCase(headers: String): Seq[String] = ???
457  headersToPascalCase(headers) == Seq("Station", "StationName", "Elevation", "Latitude", "Longitude", "Date", "Hpcp", "MeasurementFlag", "QualityFlag")
458  spark.read.option("header", true).csv("/home/jlcanela/PRECIP_HLY_sample_csv.csv")
459  res69.printSchema
460  val df=res69
461  df.show(false)
```

How to read a CSV file:
```
462  import spark.sql.functions._
463  import org.apache.spark.sql.functions._
464  //spark.read.option("header", true).csv("/home/jlcanela/PRECIP_HLY_sample_csv.csv")
465  spark
466  spark.read
467  spark.read.csv("/home/jlcanela/PRECIP_HLY_sample_csv.csv")
468  res74.explain
469  spark.read.option("header", true).csv("/home/jlcanela/PRECIP_HLY_sample_csv.csv")
470  val df = spark.read.option("header", true).csv("/home/jlcanela/PRECIP_HLY_sample_csv.csv")
471  df.printSchema
472  df.show(false)
473  df.explain
474  df.explain(true)
475  df
476  df.select("unknown_field")
477  df.printSchema
478  df.explain(true)
479  df.select("STATION").explain(true)
480  df.select("STATION").count
481  df.select("STATION").explain(false)
482  df.select("STATION").explain(true)
483  df.select("STATION").explain(
484  )
485  val df = spark.read.option("header", true).csv("/home/jlcanela/PRECIP_HLY_sample_csv.csv")
486  df.createOrReplaceGlobalTempView("station_data")
```
















