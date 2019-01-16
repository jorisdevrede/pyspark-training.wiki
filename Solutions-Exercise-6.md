1. Count the disinct genres in the dataset like you did for the origins in exercise 1
```
>>> movies_df.select('Genre').distinct().count()
2265
```
<br/>

2. Create a new dataframe genres_df where you split the genre column so that you get a list of strings per row for the genres instead of a single string
```
>>> genres_df = movies_df.withColumn('Genre', F.split(F.col('Genre'), ","))
```

<br/>

3. Create a new dataframe single_genres_df where you convert the list of genres into separate rows.
```
>>> single_genres_df = genres_df.withColumn("Genre", F.explode('Genre'))
```

<br/>

4. Now count the distinct genres in the single_genres_df

```
single_genres_df.select('Genre').distinct().count()
```

