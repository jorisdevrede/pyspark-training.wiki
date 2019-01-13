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
