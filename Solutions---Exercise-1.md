The csv can be loaded into a spark dataframe using the following line:
```
movies_df = spark.read.csv( "/FileStore/tables/wiki_movie_plots_deduped.csv", multiLine=True, header=True, escape='"')
```

Notes:
- The first line of the wiki_movie_plots_deduped.csv contains the header. When you specify the `header=True` parameter Spark will use this first line to name the columns in the DataFrame.
- Some columns (Cast, Genre and Plot) contain commas and are escaped using double quotes. That is why you need the `escape='"'` parameter to read these.
- The Plot column can span multiple lines. The `multiLine=True` parameter will take care of this.