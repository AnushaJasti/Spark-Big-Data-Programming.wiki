Name : Anusha Jasti

Class ID : 10

### Procedure : 
1. Import the dataset

Import the dataset as a csv file and create data frames directly on import, then create graph out of the data frame created

<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/import.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="" height="300" width="700">

2. Concatenate chunks into list & convert to DataFrame

I performed concatenation of two columns named 'lat','lan' from the Stations dataframe.
<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/concat.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/concat%20output.PNG?raw=true" height="300" width="700">

3. Remove duplicates

The 'distinct' command is used to check for any duplicate values in the dataframes.

<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/distinct.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/distinct%20output.PNG?raw=true" height="300" width="700">

4. Name Columns, Output DataFrame, Create vertices

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/1.PNG?raw=true" height="300" width="700">


<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/2.PNG?raw=true" height="300" width="700">


<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/few%20output.PNG?raw=true" height="300" width="700">

5. Show some vertices
<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/vertices,edges.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/vertices%20output.PNG?raw=true" height="300" width="700">

6. Show some edges
<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/vertices,edges.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/edges%20output.PNG?raw=true" height="300" width="700">

7. Vertex in-Degree
<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/indegree.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/indegree%20output.PNG?raw=true" height="300" width="700">

8. Vertex out-Degree
<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/outdegree.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/outdegree%20output.PNG?raw=true" height="300" width="700">

9. Apply the motif findings

The motif findings is nothing but finding the sub-graphs which can be traversed in either ways. Here, the pattern which is considered is 'a to b' and 'b to a'.

<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/motifs.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/motifs%20output.PNG?raw=true" height="300" width="700">


***
### Bonus 
1. Vertex degree
<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/vertexdegree.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/vertexdegree%20output.PNG?raw=true" height="300" width="700">

2. What are the most common destinations in the dataset from location to location

This is being done using the groupby function and set the limit to 10 inorder to display the top 10 common destinations.

<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/common.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/common%20output.PNG?raw=true" height="300" width="700">

3. What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.

This is being implemented using the join operation.

<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/high%20few.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/high%20few%20output.PNG?raw=true" height="300" width="700">

4. Save graphs generated to a file

The graphs that are generated for both the vertices and the edges are to be stored in a seperate vertices and edges folder.

<h4>Input :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/save.PNG?raw=true" height="300" width="700">

<h4>Output :</h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP5/Documentation/save-output2.PNG?raw=true" height="300" width="700">


***
### References : 
* https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html#motif-finding