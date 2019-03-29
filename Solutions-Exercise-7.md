1. Create a grouping function.
   ```python
   def group_genre(genre):
     genre = genre.lower()
     if "action" in genre:
       return "action"
     elif "biography" in genre:
       return "biography"
     elif "comedy" in genre:
       return "comedy"
     elif "drama" in genre:
       return "drama"
     elif "thriller" in genre:
       return "thriller"
     else:
       return "other"
   ```

<br/>

2. Test the function.
   ```python
   group_genre("action")
   ```

<br/>

3. Run the function as a UDF.
   ```python
   from pyspark.sql.types import StringType

   g_genre = F.udf(group_genre, StringType())

   df2 = df.withColumn("grouped_genre", g_genre(F.col("Genre")))
   df2.groupby("grouped_genre").count().show()
   ```
   Result:


+-------------+-----+ <br/>
|grouped_genre|count| <br/>
+-------------+-----+ <br/>
| biography   | 297 | <br/>
| action      | 2450| <br/>
| other       |15542| <br/>
| drama       | 8245| <br/>
| thriller    | 1386| <br/>
| comedy      | 6966| <br/>
+-------------+-----+ <br/>

<br/>


