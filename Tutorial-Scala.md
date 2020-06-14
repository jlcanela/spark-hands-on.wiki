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

To define a simple function:
```
def myFunc() = "hello"  // the simplest function
```

[string interpolation](https://docs.scala-lang.org/overviews/core/string-interpolation.html) is very useful:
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

Using REGEX:
```
TODO: 
 55  a[0]
 56  a(0)
 57  a.apply(1)
 58  a.substring(0,1)
 59  a.substring(0,1).toInt
 60  "".toInt
 61  val a = "A1B"
 62  // not_a_number number not_a_number
 63  val a = "AA1B"
 64  val a = "AA1232BUEUÉ"
 65  ".".r
 66  res21.findAllIn("test")
 67  res21.findAllIn("test").toLIST
 68  res21.findAllIn("test").toList
 69  val T = "t".r
 70  T.findAllIn("test")
 71  T.findAllIn("test").toList
 72  T.findAllIn("t12abc").toList
 73  // pattern matching
 74  T
 75  1 match {
 76  case 1 => println("good")
 77  case 2 => println("bad")
 78  }
 79  "t" match {
 80  case T(variable) => println(variable)
 81  case _ => println("not found")
 82  }
 83  T
 84  T.unapplySeq("t")
 85  T
 86  "t".r.findAllIn("t12abc").toList
 87  "t12".r.findAllIn("t12abc").toList
 88  "[t]12".r.findAllIn("t12abc").toList
 89  "t\d2".r.findAllIn("t12abc").toList
 90  "t\\d2".r.findAllIn("t12abc").toList
 91  "t\\d\\d".r.findAllIn("t12abc").toList
 92  "t[\\d]*".r.findAllIn("t12abc").toList
 93  "t[\\d]*".r.findAllIn("t123abc").toList
 94  "t[\\d]*".r.findAllIn("t1234abc").toList
 95  "t\\d*".r.findAllIn("t1234abc").toList
 96  "t\\d+".r.findAllIn("t1234abc").toList
 97  "t\\d+".r.findAllIn("ta1234abc").toList
 98  "t\\d*".r.findAllIn("ta1234abc").toList
 99  "t\\d{2}".r.findAllIn("ta1234abc").toList
100  "t\\d{2}".r.findAllIn("t1234abc").toList
101  "t\\d{2,4}".r.findAllIn("t1234abc").toList
102  "t|T\\d{2,4}".r.findAllIn("t1234abc").toList
103  "t|T\\d{2,4}".r.findAllIn("T1234abc").toList
104  "(t|T)\\d{2,4}".r.findAllIn("T1234abc").toList
105  "(t|T)\\d{2,4}".r.findAllIn("t1234abc").toList
106  val REGEX = "(t|T)\\d{2,4}".r
107  "t1234abc" match {
108  case REGEX(variable) => println(variable)
109  case _ => println("notfound")
110  }
111  val REGEX = "(t|T)\\d{2,4}abc".r
112  "t1234abc" match {
113  case REGEX(variable) => println(variable)
114  case _ => println("notfound")
115  }
116  ’\d’
117  "\\d"
118  "\\d".r
119  :history
120  :history 100
121  REGEX
122  REGEX.findFirstIn("t1245abc")
123  "t1234abc" match {
124   case REGEX(variable) => variable
125  case _ => ""
126  }
127  "\\D".r.findFirstIn("n")
128  "\\D*".r.findFirstIn("n")
129  "\\D*".r.findFirstIn("nnnnnn")
130  "\\D*".r.findFirstIn("1nnnnnn")
131  "\\D*".r.findFirstIn("nnnnnn1")
132  "(\\D*)\d*".r.findFirstIn("nnnnnn1")
133  "(\\D*)\\d*".r.findFirstIn("nnnnnn1")
134  val R = "(\\D*)\\d*".r
135  "nnnnnnn1" match { case R(v) => v ; case _ => "" }
136  "nnnnnnn1bbbb" match { case R(v) => v ; case _ => "" }
137  1
138  val R = "\\D*(\\d*)\\D*".r
139  "nnnnnnn1bbbb" match { case R(v) => v ; case _ => "" }
140  val Number = "\\D*(\\d*)\\D*".r
141  "nnnnnnn1bbbb" match { case Number(v) => v ; case _ => "" }
142  "nnnnnnn1bbbb" match { case "\\D*(\\d*)\\D*".r(v) => v ; case _ => "" }
143  val myvalues = Seq("1", "2", "A1", "1A", "A1B", "AAAA12222AAAA")
144  def convert(s: String) : Int = ???
145  myvalues.map(convert)
146  "nnnnnnn1bbbb" match { case Number(v) => v ; case _ => "" }
147  "nnnnnnn1bbbb" match { case Number(v) => v ; case _ => "" }.toInt
148  ("nnnnnnn1bbbb" match { case Number(v) => v ; case _ => "" }).toInt
149  "nnnnnnn1bbbb" match { case Number(v) => v ; case _ => "" }.toInt"nnnnnnn1bbbb" match { case Number(v) => v ; case _ => "" }
150  "nnnnnnn1bbbb" match { case Number(v) => v ; case _ => "" }
151  def convert(s : String) : Int = {
152  val Number = "\\D*(\\d*)\\D*".r
153  s match { case Number(v) => v.toInt ; case _ => -1 }
154  }
155  myvalues.map(convert)
156  Integer.MAX_VALUE
157  Integer.MIN_VALUE
158  Number.findFirstIn("t")
159  Number
160  Number.unapplySeq("t")
161  s match { case Number(v) => v.toInt ; case _ => -1 }
162  "t"  match { case Number(v) => v.toInt ; case _ => -1 }
163  convert("")
164  val Number = "\\D*(\\d+)\\D*".r
165  def convert(s : String) : Int = s match { case Number(v) => v.toInt ; case _ => -1 }
166  convert("t")
167  convert("t)
168  convert("")
169  Number.unapplySeq("t")
170  val Number = "(\\d+)\\D+(\\d+)".r
171  Number.unapplySeq("1 1")
```

Using tuples: 
```
TODO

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
















