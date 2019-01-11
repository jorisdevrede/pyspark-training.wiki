# Preparation

1. Create an account on [Databricks](https://community.cloud.databricks.com)

2. Load the dataset
```
df = spark.read.csv( "/home/ubuntu/data/wiki_movie_plots_deduped.csv", 
                     multiLine=True, 
                     header=True, 
                     sep=",", 
                     escape='"')
```
see: [csv function](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrameReader.csv)



# Exercise 1