1.
```
remakes_df = movies_df.groupBy("Title").count()
```
<br/>

2.
```
remakes_df = remakes_df.filter(F.col("count") > 1).select("Title")
```
<br/>

3.
```
remakes_df = remakes_df.join(movies_df.select(F.col("Release Year"), F.col("Title")), "Title", "left")
```
<br/>

4.
```
remakes_df.groupBy(F.col("Title")).min("Release Year").show()
```
or 
```
remakes_df.groupBy(F.col("Title")).agg(F.min("Release Year").alias("First Release")).show()
```


