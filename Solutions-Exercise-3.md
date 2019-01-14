1.
```
movies_df.select(F.col('Origin/Ethnicity')).distinct().count()
```

<br/>

2. 
```
movies_df.select(F.col('Origin/Ethnicity')).distinct().show(24)
```
<br/>

3. 
```
movies_df.filter(F.col("Origin/Ethnicity") == "Bollywood").count()
```
<br/>

4. 
```
movies_df = movies_df.withColumn("Release Year", F.col("Release Year").cast('integer'))
```
<br/>

5. 
```
movies_df.filter((F.col("Origin/Ethnicity") == "Bollywood") & (F.col("Release Year") > 1999)).count()
```
<br/>

Bonus
```
from pyspark.sql.types import StructField, StructType, StringType, LongType

myMovieSchema = StructType([
  StructField("Release Year", LongType(), True),
  StructField("Title", StringType(), True),
  StructField("Origin/Ethnicity", StringType(), True),
  StructField("Director", StringType(), True),
  StructField("Cast", StringType(), True),
  StructField("Genre", StringType(), True),
  StructField("Wiki Page", StringType(), True),
  StructField("Plot", StringType(), True)
])
movies_df = spark.read.format("csv").schema(myMovieSchema)\
                 .option("multiLine", "true")\
                 .option("escape", '"')\
                 .option("header", "true")\
                 .load("/FileStore/tables/wiki_movie_plots_deduped.csv")
```