# Load
This training starts with getting the dataset that you uploaded into Spark so you can use it. 

<br/>

1. Load the dataset as a Spark SQL DataFrame named movies_df.

   Spark can read different file formats using the `spark.read.load('file_name')` function. There are convenience functions for specific formats like `spark.read.parquet('/path/to/parquet_file')` for loading parquet files. See the description of the [DataFrameReader](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrameReader) in the Spark Python API for details on how to read the `wiki_movie_plots_deduped.csv` csv file.

   **HINT** the csv file has a header in the first line, uses multiple lines per record and uses a double quote (`"`) as escape character.

   **HINT** location where the file is stored in databricks `/FileStore/tables/wiki_movie_plots_deduped.csv`

<!--
<br/>[Solution to Exercise 1](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions---Exercise-1)<br/><br/>
-->
