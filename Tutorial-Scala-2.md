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

Let's define 
def normalizeHeader(h: String) = h.split("[ _]+").map(_.toLowerCase.capitalize).mkString("")

451  h1(0).toUpper + h1.substring(1).toLowerCase
452  headers
453  // 
454  // => Station, StationName, Elevation, Latitude, Longitude, Date, Hpcp, MeasurementFlag, QualityFlag
455  def headersToPascalCase(headers: String): Seq[String] = ???
456  def headersToPascalCase(headers: String): Seq[String] = ???
457  headersToPascalCase(headers) == Seq("Station", "StationName", "Elevation", "Latitude", "Longitude", "Date", "Hpcp", "MeasurementFlag", "QualityFlag")
458  spark.read.option("header", true).csv("/home/jlcanela/PRECIP_HLY_sample_csv.csv")
459  res69.printSchema
460  val df=res69
461  df.show(false)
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
487  :history
488  :history 1000
489  f
490  val data="""STATION,STATION_NAME,ELEVATION,LATITUDE,LONGITUDE,DATE,HPCP,Measurement Flag,Quality Flag
491  COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 00:00,99999,],
492  COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100101 01:00,0,g,
493  COOP:310301,ASHEVILLE NC US,682.1,35.5954,-82.5568,20100102 06:00,1, ,
494  """
495  def headersToPascalCase(aString: String) = aString.toLowerCase().split("[ _]").map(_.capitalize).mkString("")
496  headersToPascalCase(headers)
497  val headers = data.split("\n")(05
498  val headers = data.split("\n")(0)
499  headersToPascalCase(headers)
500  headers
501  header.toLowerCase.split("[ _]")
502  headers.toLowerCase.split("[ _]")
503  headers
504  val arrHeaders = headers.split(",")
505  arrHeaders.map(_.capitalize)
506  arrHeaders.map(_.lowerCase.capitalize)
507  arrHeaders.map(_.toLowerCase.capitalize)
508  val h1 = "STATION_NAME"
509  val h1 = "STATION_NAME"
510  val h2 = "Measurement Flag"
511  h1.split("[ _]")
512  h2.split("[ _]")
513  def normalizeHeader(h: String) = h.split("[ _]").map(_.toLowerCase.capitalize).mkString("")
514  "abcd".split("b")
515  "abcd".split("[b]")
516  "abcd".split("[bc]")
517  "a c_d".split("[ _]")
518  "abc d_efg".split("[ _]")
519  Array("abc", "d", "efg")
520  "abc d_efg".split("[a-z]")
521  "A header".split("[ _]")
522  "A  header".split("[ _]")
523  "A  header".split("[ _]+")
524  "A _ header".split("[ _]+")
525  "A _ header".split("[ _]*")
526  "A _ header".split("[ _]+")
527  def normalizeHeader(h: String) = h.split("[ _]+").map(_.toLowerCase.capitalize).mkString("")
528  normalizeHeader("this is a HeaDer")
529  h1
530  normalizeHeader(h1)
531  normalizeHeader(h2)
532  normalizeHeader(headers)
533  headers
534  normalizeHeader("STATION,STATION")
535  headers.split(",").map(normalizeHeader)
536  def normalizeHeaders(headers: String): Array[String] = headers.split(",").map(normalizeHeader)
537  normalizeHeaders(headers)
538  def normalizeHeader(h: String) = h.split("[ _]+").map(_.toLowerCase.capitalize).mkString("")
539  def normalizeHeaders(headers: String): Array[String] = headers.split(",").map(normalizeHeader)
540  data
541  val csvData = data
542  def convertToDataFrame(csvData: String) = ???
543  def convertToDataFrame(csvData: String): (Array[String], Array[String]) = { val headers :: rows = csvData.split("\n").toList; (normalizeHeaders(headers), rows) {
544  }
545  def convertToDataFrame(csvData: String): (Array[String], Array[String]) = { val headers :: rows = csvData.split("\n").toList; (normalizeHeaders(headers), rows) }
546  def convertToDataFrame(csvData: String): (Array[String], List[String]) = { val headers :: rows = csvData.split("\n").toList; (normalizeHeaders(headers), rows) }
547  val a :: b   = List(1, 2)
548   def convertToDataFrame(csvData: String): (Array[String], List[String]) = {
549   val headers :: rows = csvData.split("\n").toList
550
551  (normalizeHeaders(headers), rows)
552  }
553  convertToDataFrame(csvData)
554  val (headers, rows) =  convertToDataFrame(csvData)
555  rows.split(",")
556  rows.map(_.split(","))
557  spark
558  // see https://medium.com/@mrpowers/manually-creating-spark-dataframes-b14dae906393
559  import spark.implicits._
560  Seq(1, 2, 3).toDF
561  Seq(1, 2, 3).toDF.show(false)
562  rows
563  rows.toDF
564  rows.toDF("asString")
565  rows.toDF("asString").show(false)
566  csvData
567  rows.map(_.split(","))
568  rows.map(_.split(",")).toDF
569  Array("a").toProduct
570  Seq(("A", 1), ("B", 2)).toDF("name", "count")
571  Seq(("A", 1), ("B", 2)).toDF("name", "count").show()
572  headers.count
573  headers.size
574  headers
575  def toTuple9(values: Array[String]) = values match { case Array(a,b,c,d,e,f,g,h,i) => (a,b,c,d,e,f,g,h,i); case _ => ("","","","","","","","","") }
576  rows.map(_.split(",")).map(toTuple9)
577  rows(0).split(",").size
578  def toTuple8(values: Array[String]) = values match { case Array(a,b,c,d,e,f,g,h) => (a,b,c,d,e,f,g,h); case _ => ("","","","","","","","") }
579  rows.map(_.split(",")).map(toTuple8)
580  rows.map(_.split(",")).map(toTuple8).toDF()
581  rows.map(_.split(",")).map(toTuple8).toDF().show()
582  headers
583  csvData
584  rows(0)
585  rows(0).split(",")
586  def toTuple9(values: Array[String]) = values match { case Array(a,b,c,d,e,f,g,h,i) => (a,b,c,d,e,f,g,h,i); case (a,b,c,d,e,f,g,h) =>  (a,b,c,d,e,f,g,h,i, ""); case _ => ("","","","","","","","","") }
587  def toTuple9(values: Array[String]) = values match { case Array(a,b,c,d,e,f,g,h,i) => (a,b,c,d,e,f,g,h,i); case (a,b,c,d,e,f,g,h) =>  (a,b,c,d,e,f,g,h, ""); case _ => ("","","","","","","","","") }
588   def toTuple9(values: Array[String]) = values match {
589   case Array(a,b,c,d,e,f,g,h,i) => (a,b,c,d,e,f,g,h,i)
590  case Array(a,b,c,d,e,f,g,h) =>  (a,b,c,d,e,f,g,h, "")
591   case _ => ("","","","","","","","","")
592  }
593  rows.map(toTuple9).toDF
594  rows.map(toTuple9(_.split(","))
595  )
596  rows.map(_.split(",")).map(toTuple9)
597  rows.map(_.split(",")).map(toTuple9).toDF()
598  rows.map(_.split(",")).map(toTuple9).toDF().show()
599  rows.map(_.split(",")).map(toTuple9).toDF(headers).show()
600  rows.map(_.split(",")).map(toTuple9).toDF(headers:_*).show()
601  :history
602  :history 100
603  def myFunc(s String*) = s.mkString("")
604  def myFunc(s: String*) = s.mkString("")
605  myFunc("a","b")
606  val params = Seq("a","b")
607  myFunc(params)
608  myFunc(params:_*)
609  val df = rows.map(_.split(",")).map(toTuple9).toDF(headers:_*)
610  df.show()
611  csvData
612  val csvDF = spark.read.csv("/home/jlcanela/dsti/day2/data.csv")
613  csvDF.show()
614  // https://spark.apache.org/docs/latest/api/scala/org/apache/spark/sql/DataFrameReader.html
615  val csvDF = spark.read.option("headers",true).csv("/home/jlcanela/dsti/day2/data.csv")
616  val csvDF = spark.read.option("header",true).csv("/home/jlcanela/dsti/day2/data.csv")
617  csvDF.show()
618  df.show()
619  csvDF
620  csvDF.withColumnRenamed(
621  )
622  csvDF
623  headers
624  normalizeHeader
625  normalizeHeader()
626  normalizeHeader("it works fine")
627  csvDF.printSchema
628  csvDF.schema.fieldNames
629  csvDF.withColumnRenamed("STATION","Station").show()
630  def normalizeHeaders(df: DataFrame): DataFrame = ???
631  import org.apache.spark.sql.DataFrame
632  def normalizeHeaders(df: DataFrame): DataFrame = ???
633  :history
634  :history 1000
