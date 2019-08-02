Name : Anusha Jasti

Class ID : 10

### Procedure : 
1. Import the dataset

Import the dataset as a csv file and create data frames directly on import ,then create graph out of the data frame created

<h4>Input : </h4>

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/code1.PNG?raw=true)

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/code2.PNG?raw=true)

Edges output is as follows

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/edges-output.PNG?raw=true" height="300" width="700">

Vertices output is as follows 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/vertices-output.PNG?raw=true" height="300" width="700">

2. Triangle Count 

The trianglecount function computes the number of triangles passing through each vertex.

<h4>Input : </h4>

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/triangle.PNG?raw=true)

<h4>Output : </h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/triangle-output.PNG?raw=true" height="300" width="400">


3. Find Shortest Paths w.r.t. Landmarks

<h4>Input : </h4>

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/shortest.PNG?raw=true)

<h4>Output : </h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/shortest-output.PNG?raw=true" height="300" width="700">



4. Apply Page Rank algorithm on the dataset

PageRank works by counting the number and quality of links to a page to determine a rough estimate of how important is the website.

<h4>Input : </h4>

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/page.PNG?raw=true)

<h4>Output : </h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/page%20edges.PNG?raw=true" height="300" width="700">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/page%20vertices.PNG?raw=true" height="300" width="700">



5. Save graphs generated to a file

The graphs that are generated for both the vertices and the edges are to be stored in a seperate vertices and edges folder.

<h4>Input : </h4>

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/save.PNG?raw=true)

<h4>Output : </h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/save-output2.PNG?raw=true" height="300" width="400">

***

## Bonus
### Procedure : 
1. Apply Label Propagation Algorithm

<h4>Input : </h4>

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/label.PNG?raw=true)

<h4>Output : </h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/label-output.PNG?raw=true" height="300" width="700">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/label%20select%20output.PNG?raw=true" height="300" width="700">



2. Apply BFS algorithm

This algorithm finds the shortest path from one vertex to another vertex.

<h4>Input : </h4>

![](https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/bfs.PNG?raw=true)

<h4>Output : </h4>
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP6/Documentation/bfs-output.PNG?raw=true" height="300" width="700">


***
### References : 
* https://spark.apache.org/docs/latest/graphx-programming-guide.html
* https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html

