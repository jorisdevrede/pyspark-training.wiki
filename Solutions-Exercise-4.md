1. 
```
movies_df.filter(F.col('Title').like('%matrix%')).show()
```
<br/>

2.
```
score_list = [Row(Title='title 1', score=5), Row(Title='title 2', score=3), Row(Title='title 3', score=4)]
```
<br/>

3. 
```
score_rdd = sc.parallelize(score_list)
```
<br/>

4. 
```
score_df= score_rdd.toDF()
```
<br/>

5. 
```
joined_df = movies_df.join(score_df, "Title", "left")
joined_df.show()
```

<br/>

Bonus
```
movies_df.join(score_df, ["Title", "Release Year"]).show()
```

