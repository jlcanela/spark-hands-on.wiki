# Exercice

Given the following CSV Data:
```
val csvData : String = """STATION,STATION_NAME,ELEVATION,LATITUDE,LONGITUDE,DATE,HPCP,Measurement Flag,Quality Flag
COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 00:00,99999,],
COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 01:00,0,g,
COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100102 06:00,1, ,
"""
```

Write a function to convert the headers to PascalCase with "_" or " " separators.

A basic solution is to apply "toLowerCase().capitalize()":
```
scala> "a heAder".toLowerCase().capitalize
res92: String = A header
```
The capitalize function is applied only once, at the beginning of the string.

Let's split the string with " " or "_", and then apply the capitalize and then join the intermediate results with mkString(""):
```
scala> "a heAder".split("[ _]").map(_.toLowerCase().capitalize).mkString("")
res96: String = AHeader
```

Note that if " " or "_" is repeated the splitted collection contains empty values:
```
scala> "a  heAder".split("[ _]")
res150: Array[String] = Array(a, "", heAder)
```

Some regex split results:
| string| regex | result |
| --- | --- | --- |
| "abcd" | "b" | Array(a, cd) |
| "abcd" | "[b]" | Array(a, cd) |
| "abcd" | "[bc]" | Array(a, "", d) |
| "abcd" | "[bc]+" | Array(a, d) |
| "a c_d" | "[ _]" | Array(a, c, d) |
| "abc d_efg" | "[ _]" | Array(abc, d, efg) |
| "abc d_efg" | "[a-z] | Array("", "", "", " ", _) |
| "A  header" | "[ _]" | Array(A, "", header) | 
| "A  header" | "[ _]+" | Array(A, header) | 

To fix the empty value issue, we can use the [+](https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html) Greedy quantifier.
```
def normalizeHeader(h: String) = h.split("[ _]+").map(_.toLowerCase.capitalize).mkString("")
```
Let’s consider the following test data:
```
val data="""STATION,STATION_NAME,ELEVATION,LATITUDE,LONGITUDE,DATE,HPCP,Measurement Flag,Quality Flag
  COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 00:00,99999,],
  COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 01:00,0,g,
  COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100102 06:00,1, ,
"""
```

When we use normalizeHeader with the full header of the CSV file it only normalize once and not once per each comma separated header:
```
scala> normalizeHeader("STATION,STATION")
res160: String = Station,station
```

Let’s use another split by comma (",") to normalize correctly the headers: 
```
scala> def normalizeHeaders(headers: String): Array[String] = headers.split(",").map(normalizeHeader)
normalizeHeaders: (headers: String)Array[String]

scala> normalizeHeaders("STATION,STATION")
res161: Array[String] = Array(Station, Station)
```

Let’s convert a data string to a spark DataFrame using a function like:
```
def convertToDataFrame(csvData: String) = ???
```

A first step to the solution could be: 
```
scala> def convertToDataFrame(csvData: String): (Array[String], List[String]) = {
     |   val headers :: rows = csvData.split("\n").toList
     |   (normalizeHeaders(headers), rows)
     | }
convertToDataFrame: (csvData: String)(Array[String], List[String])

scala> convertToDataFrame(csvData)
res162: (Array[String], List[String]) = (Array(Station, StationName, Elevation, Latitude, Longitude, Date, Hpcp, MeasurementFlag, QualityFlag),List(COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 00:00,99999,],, COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 01:00,0,g,, COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100102 06:00,1, ,))
```

We can look at some [documentation](https://medium.com/@mrpowers/manually-creating-spark-dataframes-b14dae906393). We will use the spark implicit fonctions to convert a Sequence of tuples to a DataFrame:
```
scala> import spark.implicits._
import spark.implicits._

scala> Seq(1, 2, 3).toDF.show(false)
+-----+
|value|
+-----+
|1    |
|2    |
|3    |
+-----+


scala> Seq(("A", 1), ("B", 2)).toDF("name", "count").show()
+----+-----+
|name|count|
+----+-----+
|   A|    1|
|   B|    2|
+----+-----+
```

To convert a string which represent a row to a tuple9 we can:
```
def toTuple9(values: Array[String]) = values match {
  case Array(a,b,c,d,e,f,g,h,i) => (a,b,c,d,e,f,g,h,i)
  case Array(a,b,c,d,e,f,g,h) =>  (a,b,c,d,e,f,g,h, "")  // because "a,".split(",") returns Array(a) instead of Array(a, "")
  case _ => ("","","","","","","","","") // if not recognized, empty values
}
```

So a solution could be:
```
def convertToDataFrame(csvData: String): DataFrame = {
  val headers :: rows = csvData.split("\n").toList
  val normalizedHeaders = normalizeHeaders(headers)
  rows.map(_.split(",")).map(toTuple9).toDF(normalizedHeaders:_*)
}
```

Reminder about varargs: 
```
scala> def myFunc(s: String*) = s.mkString("")
myFunc: (s: String*)String

scala> myFunc("a","b")
res175: String = ab

scala> val params = Seq("a","b")
params: Seq[String] = List(a, b)

scala> myFunc(params)
<console>:35: error: type mismatch;
 found   : Seq[String]
 required: String
       myFunc(params)
              ^

scala> myFunc(params:_*)
res177: String = ab
```

To use spark features to load the csv file directly:
```
val csvDF = spark.read.csv("<path>/data.csv")
csvDF.show() // headers considered as a row
val csvDF = spark.read.option("header",true).csv("<path>/data.csv")
csvDF.show()
```

Please find documentation here: https://spark.apache.org/docs/latest/api/scala/org/apache/spark/sql/DataFrameReader.html

To normalize the DataFrame headers: 
```
def normalizeHeaders(df: DataFrame): DataFrame = {
df.withColumnRenamed("STATION","Station")
  .withColumnRenamed("STATION_NAME","StationName")
  .withColumnRenamed("ELEVATION","Elevation")
  .withColumnRenamed("LATITUDE","Latitude")
  .withColumnRenamed("LONGITUDE","Longitude")
  .withColumnRenamed("DATE","Date")
  .withColumnRenamed("HPCP","Hpcp")
  .withColumnRenamed("Measurement Flag","MeasurementFlag")
  .withColumnRenamed("Quality Flag","QualityFlag")
}
```

```
def normalizeHeaders2(df: DataFrame): DataFrame = {
  val fieldNames = df.schema.fieldNames
  var tempDF = df
  (0 to fieldNames.size - 1).foreach { i => 
    // update DataFrame
    val currentField = fieldNames(i)
    val updatedFieldName = normalizeHeader(currentField)
    // f : (DataFrame, String) => DataFrame
    tempDF = tempDF.withColumnRenamed(currentField, updatedFieldName )
  }
  tempDF
}
```

```
def normalizeHeaders3(csvDF: DataFrame): DataFrame = {
  val fieldNames = csvDF.schema.fieldNames
  fieldNames.foldLeft(csvDF){ (df: DataFrame, name: String) =>
    df.withColumnRenamed(name, normalizeHeader(name))
  }
}
```
