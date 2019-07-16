Name : Anusha Jasti

Class ID : 10

### Aim : 
1. Spark Streaming using Log File Generator.
2. Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.
3. Spark Streaming for Character Frequency using TCP Socket.

### Procedure : 
1. Spark Streaming using Log File Generator.

Here, lorem.txt is considered as input and file.py is used for generating and creating log files from this text file.

<h4>Input :</h4> 
<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/file.PNG?raw=true" height="300" width="700">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/streaming.PNG?raw=true" height="300" width="700">


<h4>Output :</h4> 

Initially execute the streaming.py file and then execute the file.py which generates the log files and saves them in the log folder.

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/file%20output.PNG?raw=true" height="300" width="700">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/log%20files.PNG?raw=true" height="300" width="400">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/streaming%20output%201.PNG?raw=true" height="300" width="700">

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/streaming%20output%202.PNG?raw=true" height="300" width="700">

***

2. Spark Streaming for TCP Socket.

<h4>Input :</h4> 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/characterfreq.PNG?raw=true" height="300" width="700">

<h4>Output :</h4> 

Initially, start the port 6000 using the netcat command in cmd and then execute the wordcount.py program. 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/2-output1.PNG?raw=true" height="200" width="300">

Then, any lines typed in the terminal running the netcat server will be counted and printed as output every second.

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/2-output2.PNG?raw=true" height="300" width="600">

***

3. Spark Streaming for Character Frequency using TCP Socket.

This is similar to the previous part of this ICP, the only difference is that in the first part we count the words, but here we count the individual characters.

<h4>Input :</h4> 

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/characterfreq.PNG?raw=true" height="300" width="700">

<h4>Output :</h4> 

Initially, start the port 6000 using the netcat command in cmd and then execute the characterfreq.py program.

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/3-output1.PNG?raw=true" height="150" width="300">

Then, any lines typed in the terminal running the netcat server will be counted and printed as output every second.

<img src="https://github.com/AnushaJasti/Spark-Big-Data-Programming/blob/master/ICP4/Documentation/3-output2.PNG?raw=true" height="300" width="700">


***
### References : 
* https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html