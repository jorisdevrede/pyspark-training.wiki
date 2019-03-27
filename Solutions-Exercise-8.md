2. Load the data
   ```python
   students_df = spark.read.csv('/FileStore/tables/StudentsPerformance.csv', header=True)
   students_df.show()
   ```

<br/>

3. Find the average 'math score' for each 'race/ethnicity'
   ```python
   students_df = students_df.withColumn("math score", F.col("math score").cast("integer"))
   students_df.groupBy("race/ethnicity").avg("math score").orderBy("race/ethnicity").show()
   ```
   Result:
   ```
   +--------------+-----------------+
   |race/ethnicity|  avg(math score)|
   +--------------+-----------------+
   |       group A|61.62921348314607|
   |       group B|63.45263157894737|
   |       group C|64.46394984326018|
   |       group D|67.36259541984732|
   |       group E|73.82142857142857|
   +--------------+-----------------+
   ```

<br/>

4. Find the differences between students within a 'race/ethnicity'
   ```python
   from pyspark.sql.window import Window
   windowSpec = Window.partitionBy(F.col("race/ethnicity"))
   students_df = students_df.withColumn("math score difference", (F.max("math score").over(windowSpec) - F.col("math score"))).orderBy("race/ethnicity", F.desc("math score"))

   students_df.show()
   ```

<br/>

5. Count the students within a range
   ```python
   students_df = students_df.withColumn("reading score", F.col("reading score").cast("integer"))
   windowSpec_parental_edu_lvl =  Window.partitionBy(F.col("parental level of education")).orderBy(F.desc("reading score")).rangeBetween(-10, 10)
   students_df  = students_df.withColumn("nr within reading score range", F.count(F.lit(1)).over(windowSpec_parental_edu_lvl))

   students_df.select("reading score", "nr within reading score range").show(200)
   ```