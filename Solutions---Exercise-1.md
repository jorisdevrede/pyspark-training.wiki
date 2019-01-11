The csv can be loaded into a spark dataframe using the following line:
```
movies_df = spark.read.csv( "/FileStore/tables/wiki_movie_plots_deduped.csv", multiLine=True, header=True, escape='"')
```

Notes:
- The first line of the wiki_movie_plots_deduped.csv contains the header. You should therefore use the `header=True` parameter.
- Some columns (Cast, Genre and Plot) contain commas and are escaped using double quotes. That is why you need the `escape='"'` parameter.