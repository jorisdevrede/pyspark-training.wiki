1. Get a preview of the dataset.
```
movies_df.show()
```
<br/>

2. View the datatypes of each column in the dataset.
```
movies_df.printSchema()
```
<br/>

3. Find the number of rows in the DataFrame.
```
movies_df.count()
```
<br/>

4. Get the underlying RDD and print the first line.
```
movies_df.rdd.first()
```