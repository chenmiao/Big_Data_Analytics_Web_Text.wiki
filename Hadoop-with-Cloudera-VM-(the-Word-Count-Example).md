This demonstrates single node Hadoop cluster using the Cloudera Virtual Machine. Cloudera has packages Hadoop installation, Cloudera manager in a quickstart virtual machine so people can learn it in without hassels of installing and dealing with different OS systems.<br>

### Downloads

Download VirtualBox, a virtualization software package, according to the operating system on your host machine https://www.virtualbox.org/wiki/Downloads <br>

Download the Cloudera QUickstart Virtual Machine (VM) http://www.cloudera.com/content/dev-center/en/home/developer-admin-resources/quickstart-vm.html  <br>

### Import and start the VM
In VirtualBox Manager, click File->Import Appliance
Then input the file path of Cloudera VM in the prompt window. Import the Cloudera VM.

After importing, in VirtualBox Manager, start the VM by right clicking and clicking "start"


### Compile wordcount.jar
Now we are in the VM. Open a terminal
```sh
#print working diretory, to check the current working directory
[cloudera@localhost ~]$ pwd
/home/cloudera

#if not, change to this directory by doing
[cloudera@localhost ~]$ cd /home/cloudera/
#note the machine's name is called localhost, which is what we want. It would be problematic if it appears in other names.
```
First, open the gedit text editor, copy and paste the Java program here https://www.cloudera.com/content/cloudera-content/cloudera-docs/HadoopTutorial/CDH4/Hadoop-Tutorial/ht_wordcount1_source.html to gedit, and then save the file to /home/cloudera/WordCount.java <br>

```sh
#export CLASSPATH
[cloudera@localhost ~]$ export CLASSPATH=/usr/lib/hadoop/client-0.20/\*:/usr/lib/hadoop/\*

#display the value of CLASSPATH
[cloudera@localhost ~]$ echo $CLASSPATH
/usr/lib/hadoop/client-0.20/*:/usr/lib/hadoop/*

#make a directory to store the to-be-compiled class
[cloudera@localhost ~]$ mkdir wordcount_classes

#compile the class, save it to the wordcount_classes directory
[cloudera@localhost ~]$ javac -d wordcount_classes/ WordCount.java

#make the .jar file, which is to be used for directing word count job in Hadoop
[cloudera@localhost ~]$ jar -cvf wordcount.jar -C wordcount_classes/ .
added manifest
adding: org/(in = 0) (out= 0)(stored 0%)
adding: org/myorg/(in = 0) (out= 0)(stored 0%)
adding: org/myorg/WordCount.class(in = 1546) (out= 749)(deflated 51%)
adding: org/myorg/WordCount$Map.class(in = 1938) (out= 798)(deflated 58%)
adding: org/myorg/WordCount$Reduce.class(in = 1611) (out= 649)(deflated 59%)

#list files in the current directory. Now you should see the wordcount.jar file listed there.
[cloudera@localhost ~]$ ls
```

### Put some files on HDFS
This is a word frequency count job, and we will have some text files from which words will be counted. We make some short text files here in the current directory, and then put them in Hadoop Distributed File System (HDFS). The text files need to be on HDFS to run a Hadoop job. <br>
```sh
#create a text file with content "Hello World Bye World" and save to file0
[cloudera@localhost ~]$ echo "Hello World Bye World" >file0
#create a text file with content "Hello Hadoop Bye Hadoop" and save to file1
[cloudera@localhost ~]$ echo "Hello Hadoop Bye Hadoop" >file1

#make a new directory "wordcount" in HDFS under the /user/cloudera/
[cloudera@localhost ~]$ hadoop fs -mkdir /user/cloudera/wordcount
#make a new directory on HDFS now that we have the /user/cloudera/wordcount directory
[cloudera@localhost ~]$ hadoop fs -mkdir /user/cloudera/wordcount/input

#put file0 to HDFS directory /user/cloudera/wordcount/input
[cloudera@localhost ~]$ hadoop fs -put file0 /user/cloudera/wordcount/input
#put file1 to HDFS directory /user/cloudera/wordcount/input
[cloudera@localhost ~]$ hadoop fs -put file1 /user/cloudera/wordcount/input
```

### Run the Hadoop job
In the terminal, run a Hadoop job, need to supply the .jar file, main class, input folder path on HDFS, output folder path on HDFS. <br>

Important: the output folder cannot be an existing folder in HDFS, it will cause error if that's the case. Hadoop will create this folder during the run for you. Make sure the specified output folder does not exist on HDFS, and if so, delete it. <br>
```sh
[cloudera@localhost ~]$ hadoop jar wordcount.jar org.myorg.WordCount /user/cloudera/wordcount/input /user/cloudera/wordcount/output

14/03/15 11:56:11 WARN mapred.JobClient: Use GenericOptionsParser for parsing the arguments. Applications should implement Tool for the same.
14/03/15 11:56:12 INFO mapred.FileInputFormat: Total input paths to process : 2
14/03/15 11:56:12 INFO mapred.JobClient: Running job: job_201403151136_0001
14/03/15 11:56:13 INFO mapred.JobClient:  map 0% reduce 0%
14/03/15 11:56:24 INFO mapred.JobClient:  map 100% reduce 0%
14/03/15 11:56:30 INFO mapred.JobClient:  map 100% reduce 100%
14/03/15 11:56:31 INFO mapred.JobClient: Job complete: job_201403151136_0001
14/03/15 11:56:31 INFO mapred.JobClient: Counters: 33
14/03/15 11:56:31 INFO mapred.JobClient:   File System Counters
14/03/15 11:56:31 INFO mapred.JobClient:     FILE: Number of bytes read=71
14/03/15 11:56:31 INFO mapred.JobClient:     FILE: Number of bytes written=481817
14/03/15 11:56:31 INFO mapred.JobClient:     FILE: Number of read operations=0
14/03/15 11:56:31 INFO mapred.JobClient:     FILE: Number of large read operations=0
14/03/15 11:56:31 INFO mapred.JobClient:     FILE: Number of write operations=0
14/03/15 11:56:31 INFO mapred.JobClient:     HDFS: Number of bytes read=290
14/03/15 11:56:31 INFO mapred.JobClient:     HDFS: Number of bytes written=31
14/03/15 11:56:31 INFO mapred.JobClient:     HDFS: Number of read operations=5
14/03/15 11:56:31 INFO mapred.JobClient:     HDFS: Number of large read operations=0
14/03/15 11:56:31 INFO mapred.JobClient:     HDFS: Number of write operations=2
14/03/15 11:56:31 INFO mapred.JobClient:   Job Counters 
14/03/15 11:56:31 INFO mapred.JobClient:     Launched map tasks=2
14/03/15 11:56:31 INFO mapred.JobClient:     Launched reduce tasks=1
14/03/15 11:56:31 INFO mapred.JobClient:     Data-local map tasks=2
14/03/15 11:56:31 INFO mapred.JobClient:     Total time spent by all maps in occupied slots (ms)=14671
14/03/15 11:56:31 INFO mapred.JobClient:     Total time spent by all reduces in occupied slots (ms)=3756
14/03/15 11:56:31 INFO mapred.JobClient:     Total time spent by all maps waiting after reserving slots (ms)=0
14/03/15 11:56:31 INFO mapred.JobClient:     Total time spent by all reduces waiting after reserving slots (ms)=0
14/03/15 11:56:31 INFO mapred.JobClient:   Map-Reduce Framework
14/03/15 11:56:31 INFO mapred.JobClient:     Map input records=2
14/03/15 11:56:31 INFO mapred.JobClient:     Map output records=8
14/03/15 11:56:31 INFO mapred.JobClient:     Map output bytes=78
14/03/15 11:56:31 INFO mapred.JobClient:     Input split bytes=244
14/03/15 11:56:31 INFO mapred.JobClient:     Combine input records=8
14/03/15 11:56:31 INFO mapred.JobClient:     Combine output records=6
14/03/15 11:56:31 INFO mapred.JobClient:     Reduce input groups=4
14/03/15 11:56:31 INFO mapred.JobClient:     Reduce shuffle bytes=97
14/03/15 11:56:31 INFO mapred.JobClient:     Reduce input records=6
14/03/15 11:56:31 INFO mapred.JobClient:     Reduce output records=4
14/03/15 11:56:31 INFO mapred.JobClient:     Spilled Records=12
14/03/15 11:56:31 INFO mapred.JobClient:     CPU time spent (ms)=1060
14/03/15 11:56:31 INFO mapred.JobClient:     Physical memory (bytes) snapshot=400343040
14/03/15 11:56:31 INFO mapred.JobClient:     Virtual memory (bytes) snapshot=1997451264
14/03/15 11:56:31 INFO mapred.JobClient:     Total committed heap usage (bytes)=281878528
14/03/15 11:56:31 INFO mapred.JobClient:   org.apache.hadoop.mapreduce.lib.input.FileInputFormatCounter
14/03/15 11:56:31 INFO mapred.JobClient:     BYTES_READ=46

```
Examine word count results, stored on a text file in the output folder in HDFS
```sh
#list the files in the output folder (in HDFS)
[cloudera@localhost ~]$ hadoop fs -ls /user/cloudera/wordcount/output
Found 3 items
-rw-r--r--   3 cloudera cloudera          0 2014-03-15 11:56 /user/cloudera/wordcount/output/_SUCCESS
drwxr-xr-x   - cloudera cloudera          0 2014-03-15 11:56 /user/cloudera/wordcount/output/_logs
-rw-r--r--   3 cloudera cloudera         31 2014-03-15 11:56 /user/cloudera/wordcount/output/part-00000

#examine the word frequency file
[cloudera@localhost ~]$ hadoop fs -cat /user/cloudera/wordcount/output/part-00000
Bye	2
Hadoop	2
Hello	2
World	2
```

References<br>
[1] https://www.cloudera.com/content/cloudera-content/cloudera-docs/HadoopTutorial/CDH4/Hadoop-Tutorial/ht_wordcount1.html <br>
[2] http://bangforeheadonbrickwall.wordpress.com/2013/01/29/making-the-cloudera-hadoop-wordcount-tutorial-work/ <br>
[3] http://stackoverflow.com/questions/16556182/clouderas-cdh4-wordcount-hadoop-tutorial-issues <br>
