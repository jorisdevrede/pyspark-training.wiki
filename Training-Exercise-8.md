# Windowing
Spark has the ability to perform actions on a dynamic range of records. This is called windowing. This exercise will help you to use this function on a new dataset that contains the performance of students. For more information on the Spark windowing function you can go to [this blogpost](https://databricks.com/blog/2015/07/15/introducing-window-functions-in-spark-sql.html). 

<br/>

1. Upload the data

   First download the student performance data. This data can be found [here](https://github.com/jorisdevrede/pyspark-training/blob/master/resources/datasets/StudentsPerformance.csv) in this repository. Download the `StudentsPerformance.csv` to your local computer by clicking the **Raw** button above the csv and right clicking the resulting page to **save as...** You can then upload to dataset to your Databricks environment, by going to Data on the left and selecting the Add Data button. Select the StudentsPerformance.csv to upload and use the defaults.

<br/>

2. Load the data

   When the csv is available in your Databricks environment you can load the data into a Spark Dataframe named `students_df` in the same way as the movies in [exercise 1](https://github.com/jorisdevrede/pyspark-training/wiki/Training-Exercise-1). Take a look at the dataframe to check that the data was loaded as expected.

<br/>

3. Find the average 'math score' for each 'race/ethnicity'

   Use the techniques that you learned in [exercise 5](https://github.com/jorisdevrede/pyspark-training/wiki/Training-Exercise-5) to calculate the [average](https://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.GroupedData.avg) `math score` value per `race/ethnicity`.

<br/>

4. Find the differences between students within a 'race/ethnicity'

   Now use a Spark [Window](https://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.Window) to first define a [`windowSpec`](https://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.WindowSpec) that partitions by `race/ethnicity`. Use that windowSpec to add a `math score difference` column that shows the difference between the math score of the current student with that of the highest scoring student within that `race/ethnicity'.

<br/>

5. Count the students within a range

   Create a new windowSpec that partitions by `parental level of eduction`, orders by `reading score` and sets a range between plus and minus 10. Use this windowSpec to add a `nr within reading score range` column which counts the number of students within the same parental level of eduction that have a reading score within 10 points of the current students reading score.

<br/>

<!--
<details>
<summary>Bonus (Optional)</summary>
<br/>
Here comes the bonus.
</details>
-->

<br/>


<br/>[Solutions to Exercise 8](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-8)<br/><br/>
