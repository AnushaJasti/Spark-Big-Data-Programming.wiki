Name : Anusha Jasti

Class ID : 10

### Aim : 
1. Write a MapReduce program to perform Merge Sort Algorithm.

### Procedure : 
* This algorithm is performed using the mapreduce algorithm.
* The given input array is divided into two sub-arrays and merged after sorting is done.
* We use two functions to perform this, mainly merge() and mergesort(). 
* Splitting of the array is done based on the middle value of the array, and then sorted later on, which is basically the mergesort() method.
* The merge() method is used to combine all the split up arrays.
* Here, a single array is considered as an input. This input array is then parellelised, followed by the defined functions.
* Initially, a midpoint is found by dividing the first and last index numbers by 2. The mergesort() function is called for each of the sub-array obtained. Then the split arrays are created and sorted. The element which is the least than the other element will be inserted into the merged array using the merge() function.

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/1-code1.JPG" height="300" width="700">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/1-code2.JPG" height="300" width="700">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/1-code3.JPG" height="300" width="700">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/1-code4.JPG" height="300" width="700">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/build.JPG?raw=true" height="300" width="700">

### Output : 
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/1-output.JPG" height="300" width="700">

***
### Aim : 
2. Write a program to perform the Breadth First Search (BFS) Algorithm.

### Procedure : 
* Here a graph is given in the form of lists. 
* The nodes are marked as visited, if we visit that node. So that way we dont keep visiting the node which we already visited.
* We define a function BFS is defined with several parameters - starting vertex as well as the entire graph.
* BFS0 is defined with elements of each list as well a visited list containing the vertices that are already visited.
* FilterNot() function is used to unfilter all the visited nodes. If the adjacent space is empty, it assumes that to be a node which is already visited.

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/2-code.JPG" height="300" width="700">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/build.JPG" height="300" width="700">
 
### Output : 
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/2-output.JPG" height="300" width="700">

***
### Aim : 
3. Write a program to perform Depth First Search Algorithm.

### Procedure : 
* We define a function DFS is defined with several parameters - starting vertex as well as the entire graph.
* DFS0 is defined with elements of each list as well a visited list containing the vertices that are already visited.
* Result varies depending upon the starting vertex. For this program I gave the vertex '2' as starting vertex.

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/3-code.JPG?raw=true" height="300" width="700">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/build.JPG?raw=true" height="300" width="700">

### Output :
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP2/Documentation/3-output.JPG?raw=true" height="350" width="700"> 

***
### References : 
* https://codereview.stackexchange.com/questions/29699/bfs-and-dfs-in-scala
* https://stackoverflow.com/questions/5471234/how-to-implement-a-dfs-with-immutable-data-types