# Complex Types
In this exercise you are going to play with complex types. The `Genre` column is a complex type and you will need to reformat it to count the number of genres in the dataset.

<br/>

1. Count the genres.

   Count the distinct genres in the dataset, just like you did for the origins in [Exercise 3](https://github.com/jorisdevrede/pyspark-training/wiki/Training-Exercise-3).

   Note the high number of genres. If you select the `Genre` column and show its contents, you will see that the values are comma separated entries in themselves.

<br/>

2. Convert the Genre column to a list

   The Genre column contains single strings with commas in them. This 

<br/>

2. Create a new dataframe genres_df where you split the genre column so that you get a list of strings per row for the genres instead of a single string
3. Create a new dataframe single_genres_df where you convert the list of genres into separate rows. Note here that the end results will have multiple rows per title if there are multiple genres
4. Now count the distinct genres in the single_genres_df 


<!--
<br/>[Solutions to Exercise 6](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-6)<br/><br/>
-->