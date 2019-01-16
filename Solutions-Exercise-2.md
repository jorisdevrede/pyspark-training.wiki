1. Display the contents of the DataFrame.
```
>>> movies_df.show()
```
<br/>

2. View the definition of the DataFrame.
```
>>> movies_df.columns
['Release Year', 'Title', 'Origin/Ethnicity', 'Director', 'Cast', 'Genre', 'Wiki Page', 'Plot\r']

>>> movies_df.dtypes
[('Release Year', 'string'), ('Title', 'string'), ('Origin/Ethnicity', 'string'), ('Director', 'string'), ('Cast', 'string'), ('Genre', 'string'), ('Wiki Page', 'string'), ('Plot\r', 'string')]


>>> movies_df.printSchema()
root
 |-- Release Year: string (nullable = true)
 |-- Title: string (nullable = true)
 |-- Origin/Ethnicity: string (nullable = true)
 |-- Director: string (nullable = true)
 |-- Cast: string (nullable = true)
 |-- Genre: string (nullable = true)
 |-- Wiki Page: string (nullable = true)
: string (nullable = true)


```
<br/>

3. Rename the plot column
```
>>> movies_df = movies_df.withColumnRenamed('Plot\r', 'Plot')
```
</br>

4. Find the number of rows in the DataFrame.
```
>>> df.count()
34886
```
<br/>

5. Get the underlying RDD and print the first line.
```
>>> movies_df.first()

>>> movies_df.rdd.first()
Row(Release Year='1901', Title='Kansas Saloon Smashers', Origin/Ethnicity='American', Director='Unknown', Cast=None, Genre='unknown', Wiki Page='https://en.wikipedia.org/wiki/Kansas_Saloon_Smashers'="A bartender is working at a saloon, serving drinks to customers. After he fills a stereotypically Irish man's bucket with beer, Carrie Nation and her followers burst inside. They assault the Irish man, pulling his hat over his eyes and then dumping the beer over his head. The group then begin wrecking the bar, smashing the fixtures, mirrors, and breaking the cash register. The bartender then sprays seltzer water in Nation's face before a group of policemen appear and order everybody to leave.[1]")
```