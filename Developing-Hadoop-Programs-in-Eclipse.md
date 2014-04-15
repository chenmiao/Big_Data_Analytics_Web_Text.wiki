Usually people like using IDE when developing programming. Eclipse is the probably most popular tool for Java, and it can also be used to develop codes in other languages. Here I list steps for setting up Hadoop libraries  and developing customized programs based upon Hadoop java libraries. That is, you can build your own project by specifying Mappers and Reducers to conduct some Hadoop job.

Note, in Eclipse we run Hadoop in standalone mode, a mode good for debugging. It runs as a single Java program without distributed setup.

First, git clone Hadoop from Github Hadoop repository
```bash
#in your local directory, run this git command
git clone https://github.com/apache/hadoop-common
```

Install and create Java Jars
```bash
#cd into the directory where you cloned hadoop-common
cd hadoop-common/

#the BUILDING.txt file in this directory gives you the best idea of how to install and create jars and import projects to Eclipse etc. It also has instructions for different OS.

#install. Make sure you have Maven 3.0 or later, JDK 1.6+, ProtocolBuffer 2.5.0, Internet connection for first build (to fetch all Maven and Hadoop dependencies)
mvn install -DskipTests
#generate Eclipse project files
mvn eclipse:eclipse -DdownloadSources=true -DdownloadJavadocs=true
#build jar. The test code can return you some errors, but it's ok.
mvn package 
```

Start Eclipse. Create a new Java project. <br>

Add the Jar files to the external jar libraries by right clicking on the project and then clicking "Build Path -> Configure Build Path...". In the prompted window, go to the "Libraries" tab, click on "Add External JARs", and enter the directories of the Jar files. You can search all the jar files under the "hadoop-common" directory and add them all because the .jar files are scattered in the folder. <br>

Now you can develop programs to do some cool job! You can start by copying/paste the Cloudera WordCount.Java code to start https://www.cloudera.com/content/cloudera-content/cloudera-docs/HadoopTutorial/CDH4/Hadoop-Tutorial/ht_wordcount1.html

I strongly recommend looking into Jimmy Lin's [Cloud9](https://github.com/lintool/Cloud9) tool, a package of programming based on Hadoop, including demo codes for word count, pagerank, bigram, inverted index, etc. This will give you a good sense how these topics are developed in real Hadoop programs.