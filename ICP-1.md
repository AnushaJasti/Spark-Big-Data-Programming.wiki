Name : Anusha Jasti

Class ID : 10

### Aim : 
1. Write a spark program to perform MapReduce on the usecase using two spark transformations and two spark actions.

### Procedure : 
* The transformations we used for this program are

flatmap() - This is a one to many transformation.

This will convert the line into words in our program. Now each word is treated as an individual element.

map() - This is a one to one transformation

This function is performed according to the condition. In this, we used the function to count the number of times the word is repeated. 
* The two actions we used for this program are 

foreach() - This is an action which does not return any value, and is being applied on all the elements.

Here this function is used to store the outputlist.

take() - This returns an array of elements.

Here this function is used to return the output.
* Here an input text file is considered as input and is further split into words on the " " space.
* One can change the " " to "," if their input words are separated by the character ','.

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/1-WordCount.JPG" height="300" width="700"> 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/build.JPG?raw=true" height="300" width="700">


### Input : 
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/1-input.JPG" height="300" width="700"> 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/1-Diagram.JPG" height="300" width="700">

### Output : 
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/1-output1.JPG" height="300" width="700"> 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/1-output3.JPG" height="300" width="700"> 

***
### Aim : 
2. Write a spark program to perform Secondary MapReduce.

### Procedure : 
* This kind of sorting is a sorting where the values are sorted along with keys.
* The regular MapReduce is being performed along with the partitioning and sorting of data.
* We are storing the results in different files where each file contains one pair to the maximum.

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/2-Secondarysort.JPG" height="300" width="700"> 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/build.JPG?raw=true" height="300" width="700">

### Input : 
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/2-input.JPG" height="300" width="700"> 

### Output : 
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/2-output1.JPG" height="300" width="700"> 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/2-output2.JPG" height="300" width="700"> 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/2-output3.JPG" height="300" width="700"> 

***
### Aim : 
3. Bonus : Write a program to count the frequency of characters and implement it using the character count with MapReduce algorithm.

### Procedure : 
* This is similar to the first part of this ICP, the only difference is that in the first part we split the data into words, but here the input data is split into individual characters with the flatmap condition as "".

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/3-Bonus.JPG" height="300" width="700"> 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/build.JPG?raw=true" height="300" width="700">

### Input : 
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/3-input.JPG" height="300" width="700"> 

### Output : 
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/3-output1.JPG" height="300" width="700"> 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/3-output4.JPG" height="300" width="700"> 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP1/Documentation/3-output2.JPG" height="300" width="700"> 

***
### References : 
* https://spark.apache.org/examples.html
* https://data-flair.training/blogs/apache-spark-map-vs-flatmap/