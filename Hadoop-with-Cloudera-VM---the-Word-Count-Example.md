This demonstrates single node Haddop cluster using the Cloudera Virtual Machine. Cloudera has packages Hadoop installation, Cloudera manager in a quickstart virtual machine so people can learn it in without hassels of installing and dealing with different OS systems.<br>

### Downloads

Download VirtualBox, a virtualization software package, according to the operating system on your host machine https://www.virtualbox.org/wiki/Downloads <br>

Download the Cloudera QUickstart Virtual Machine (VM) http://www.cloudera.com/content/dev-center/en/home/developer-admin-resources/quickstart-vm.html  <br>

### Import and start the VM


### Compile wordcount.jar
Now we are in the VM. Open a terminal
```sh
[cloudera@localhost ~]$ pwd
/home/cloudera
#if not, change to this directory by doing
[cloudera@localhost ~]$ cd /home/cloudera/
#note the machine's name is called localhost, which is what we want. It would be problematic if it appears in other names.
```
First, copy the Java program here https://www.cloudera.com/content/cloudera-content/cloudera-docs/HadoopTutorial/CDH4/Hadoop-Tutorial/ht_wordcount1_source.html <br>
to the gedit text editor, and save it to /home/cloudera/WordCount.java <br>

