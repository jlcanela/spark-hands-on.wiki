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


172  def convert(s : String) : (Int,Int) = s match { case Number(a, b) => (a.toInt, b.toInt) ; case _ => (-1, -1) }
173  convert("1 1")
174  (1,1)
175  res93._1
176  res93._2
177  (1,2,3,4)
178  res96._4
179  Seq(1, 2, 3,4)
180  f: String => TupleN => Int, String, .... ? strutured data
```

Using case class
```
TODO
181  case class Person(firstname: String)
182  case class Person(firstname: String)
183  Person("Jean-Luc")
184  res99.firstname
185  case class Person(firstname: String, age: Int)
186  case class Person(firstname: String, age: Int)
187  Person("Jean-Luc", 47)
188  val persons = Seq(res101)
189  def personToFirstName(p: Person) = p.firstname
190  persons.map(personToFirstName)
191  Seq(1, 2).filter( _ == 1)
192  Seq(1, 2).filter( _ % 2 == 0)
193  Seq(1, 2).filter( _ % 2 == 1)
194  Seq(1, 2).filter( _ >  1)
195  Seq(1, 2).filter( (x : Int) => x >  1)
196  Seq(1, 2).filter( (x : Int) => x >  1)
197  Seq(1, 2).filter( (x : Int) => !(x >  1))
198  // define sequence
199  // map sequence
200  // filter sequence
201  // create structured data as case class
202  // given we have a seq of persons
203  // define a function, which takes a sequence of person, returns a sequence of persons whose age > 18
204  case class Person(firstname: String, age: Int)
205  case class Person(firstname: String, age: Int)
206  Seq(1, 2).filter( (x : Int) => !(x >  1))
207  case class Person(firstname: String, age: Int)
208  case class Person(firstname: String, age: Int)
209  Seq(45, 17, 30).filter( (x : Int) => (x > 18))
210  def keepAdults(seq: Seq[Person]) : Seq[Person] = ???
211  val pp = Seq(45, 17, 30)
212  def isAdult(age: Int) = age > 18
213  def isAdult(age: Int) = age > 18
214  pp.filter(isAdult)
215   def keepAdults(seq: Seq[Person]) : Seq[Person] = seq.filter(isAdult)
216  def isAdult(person: Person): Boolean = ???
217  def isAdult(person: Person): Boolean = ???
218  def isAdult(person: Person): Boolean = ???
219   def keepAdults(seq: Seq[Person]) : Seq[Person] = seq.filter(isAdult)
220   def isAdult(age: Int) = age > 18
221  case class Person(firstname: String, age: Int)
222  val person1 = Person("Jean-Luc", 47)
223  val person2 = Person("Shutima", 28)
224  val person3 = Person(firstname="Segun", age = 16)
225  val persons : Seq[Person] = Seq(person1, person2, person3)
226  def filterForAdults(people: Seq[Person]) = {
227  people.forall(person => person.age > 18) //vReturns true if all over 18 else false
228  }
229  filterForAdults(persons)
230  def keepAdults(seq : Seq[Person]) : Seq[Person] = {
231  seq.filter((p) => p.Age >= 18)
232  }
233  def compute = 1
234  compute
235  def compute = {
236  1
237  2
238  3
239  }
240  compute
241  def keepAdults(seq : Seq[Person]) : Seq[Person] = {
242  seq.filter((p) => p.Age >= 18)
243  def keepAdults(seq : Seq[Person]) : Seq[Person] = {
244  seq.filter((p) => p.Age >= 18)
245  }
246  case class Person(firstname: String, age: Int)
247  case class Person(firstname: String, age: Int)
248  case class Person(firstname: String, age: Int)
```

Example of data:
```
249  // customerId
250  // customerUniqueId
251  //
252  case class Customer(customerId: String, customerUniqueId: String, customerZipCode: String, customerCity: String)
253  val customers = Seq(
254  Customer("06b8999e2fba1a1fbc88172c00ba8bc7","861eff4711a542e4b93843c6dd7febb0","14409","franca","SP"),
255  Customer("18955e83d337fd6b2def6b18a428ac77","290c77bc529b7ac935b93aa66c333dc3","09790","sao bernardo do campo","SP"))
256  Seq(1, 2)
257  Seq("a")
258  Seq[String]
259  case class Customer(customerId : String, customerUniqueId : String, customerZipCodePrefix : String, customerCity : String, customerState : String)
260  Seq[cust = Customer(customer_id="06b8999e2fba1a1fbc88172c00ba8bc7", customer_unique_id="861eff4711a542e4b93843c6dd7febb0", customer_zip_code_prefix"14409", customer_city= "franca", customer_state="sp")]
261   Customer(customer_id="06b8999e2fba1a1fbc88172c00ba8bc7", customer_unique_id="861eff4711a542e4b93843c6dd7febb0", customer_zip_code_prefix"14409", customer_city= "franca", customer_state="sp")
262  val customers = Seq(
263  Customer("06b8999e2fba1a1fbc88172c00ba8bc7","861eff4711a542e4b93843c6dd7febb0","14409","franca","SP"),
264  Customer("18955e83d337fd6b2def6b18a428ac77","290c77bc529b7ac935b93aa66c333dc3","09790","sao bernardo do campo","SP"))
265  "stest".startsWith("st")
266  :history
267  val customers = Seq(Customer("06b8999e2fba1a1fbc88172c00ba8bc7","861eff4711a542e4b93843c6dd7febb0","14409","franca","SP"), Customer("18955e83d337fd6b2def6b18a428ac77","290c77bc529b7ac935b93aa66c333dc3","09790","sao bernardo do campo","SP"))
268   def extractCustomers(seq: Seq[Customer]): Seq[Customer] = {
269  | seq.filter((p) => p.customerZipCode.startsWith("14"))
270  def extractCustomer(seq: Seq[Customer]): Seq[Customer] = seq.filter((c) => c.zip_code.startsWith("14"))
271  def extractCustomers(seq: Seq[Customer]): Seq[Customer] = {
272  | seq.filter((p) => p.customerZipCode.startsWith("14"))
273  def extractCustomers(seq: Seq[Customer]): Seq[Customer] = seq.filter((p) => p.customerZipCode.startsWith("14"))
```

Reading files:
```
274  // now let’s try to read the csv file manually using custom code
275  // to download the file, one could use the curl command
276  // curl https://www1.ncdc.noaa.gov/pub/data/cdo/samples/PRECIP_HLY_sample_csv.csv -o PRECIP_HLY_sample_csv.csv
277  // man curl => provides all help you need to use curl
278  // as you can see, a lot of parameters are related to encrytion, security and SSL
279  // when you use a custom certificate, very often you get errors like curl: (60) SSL certificate problem: Invalid certificate chain
280  // you can "fix" this when you know what you’re doing, but very often it’s a very bad "code smell"
281  // very often in the internet, people will propose solutions like "http.sslVerify false"
282  // in this case the SSL certificate will no longer be properly checked
283  // it’s a WRONG SOLUTION, NEVER DEACTIVATE SECURITY IN PRODUCTION
284  // use of -k / --insecure works, but better register the cacert
285  // to do so --cacert <file>
286  scala.io.Source.fromFile(new java.io.File("/home/jlcanela/PRECIP_HLY_sample_csv.csv")).toList
287  scala.io.Source.fromFile(new java.io.File("/home/jlcanela/PRECIP_HLY_sample_csv.csv"))
288  scala.io.Source.fromFile(new java.io.File("/home/jlcanela/PRECIP_HLY_sample_csv.csv")).getLines.toList
289  scala.io.Source.fromFile(new java.io.File("/home/jlcanela/PRECIP_HLY_sample_csv.csv")).getLines.toList.take(2)
290  scala.io.Source.fromFile(new java.io.File("/home/jlcanela/PRECIP_HLY_sample_csv.csv")).getLines.toList.take(2).foreach(println)
291  scala.io.Source.fromFile(new java.io.File("/home/jlcanela/PRECIP_HLY_sample_csv.csv")).getLines.toList.drop(1).take(2).foreach(println)
292  scala.io.Source.fromFile(new java.io.File("/home/jlcanela/PRECIP_HLY_sample_csv.csv")).getLines.toList.drop(1).take(2).map(split(","))
293  scala.io.Source.fromFile(new java.io.File("/home/jlcanela/PRECIP_HLY_sample_csv.csv")).getLines.toList.drop(1).take(2).map(_.split(","))
```

Example with Precipitation sample:
```
TODO
294  val a : Float = 1.
295  val a : Float = 1.
296  ;
297  val a = 1.
298  ;
299  val a = 1.0
300  val a: Single = 1.0
301  case class PrecipitationSample(station: String, stationName: String, elevation: Double, latitude: Double, longitude: Double, date: String, hpcp: Int, measurement: String, qualityFlag: String)
302  //COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 00:00,99999,],
303  "COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 00:00,99999,], "
304  res14.split(",")
305  res15.length
306  // header not compliant
307  // header is different
308  // blank space => header name is different
309  // separator could be different
310  // separator also used in the data
311  // encoding
312  // UTF8 -> Unicode
313  "é".getBytes("UTF-8")
314  // encoding mismatch
315  // datetime representation
316  // datetime value dependant of context
317  // locale
318  // datetime representation
319  // currency
320  // numbers
321  // culture
322  // represnetation for each value
323  // memory issues
324  /// to resume
325  for data to be properly defined
326  // for data to be properly defined
327  // what is the data we want ? 
328  // order of columns
329  // => order of data
330  // data representation => datatype
331  // caution for data exchange
332  """STATION STATION_NAME    ELEVATION       LATITUDE        LONGITUDE       DATE    HPCP    Measurement Flag       Quality Flag
333  COOP:310301        ASHEVILLE NC US 682.1   35.5954 -82.5568        20100101 00:00  99999   ]
334  COOP:310301        ASHEVILLE NC US 682.1   35.5954 -82.5568        20100101 01:00  0       g
335  COOP:310301        ASHEVILLE NC US 682.1   35.5954 -82.5568        20100102 06:00  1
336  """
337  val data = res18
338  val data = """STATION      STATION_NAME    ELEVATION       LATITUDE        LONGITUDE       DATE    HPCP    Measurement Flag        Quality Flag
339  COOP:310301        ASHEVILLE NC US 682.1   35.5954 -82.5568        20100101 00:00  99999   ]
340  COOP:310301        ASHEVILLE NC US 682.1   35.5954 -82.5568        20100101 01:00  0       g
341  COOP:310301        ASHEVILLE NC US 682.1   35.5954 -82.5568        20100102 06:00  1
342  """
343  val data="""STATION,STATION_NAME,ELEVATION,LATITUDE,LONGITUDE,DATE,HPCP,Measurement Flag,Quality Flag
344  COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 00:00,99999,],
345  COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 01:00,0,g,
346  COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100102 06:00,1, ,
347  """
348  data.split("\n")
349  data.split("\n").foreach(println)
350  val seq = ("a", "b")
351  val seq = Seq("a", "b")
352  val Seq(a, b) = seq
```

Example with "_":
```
353  person
354  case class Person(firstName: String, age: Int)
355  val jeanluc = Person("Jean-Luc", 47)
356  val Person(firstName, age) = jeanluc
357  val Person(firstName, _) = jeanluc
358  val firstName = jeanluc.firstName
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
417  val a = 1
418  val a, b = 1
419  person
420  case class Person(firstName: String, age: Int)
421  case class Person(firstName: String, age: Int)
422  case class Person(firstName: String, age: Int)
423  val jeanluc = Person("jean-luc", 47)
424  val Person(a, b)  = jeanluc
425  val (a, b)  = Seq(1, 2)
426  val Seq(a, b)  = Seq(1, 2)
427  val List(a, b)  = List(1, 2)
428  val a :: b   = List(1, 2)
```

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
















