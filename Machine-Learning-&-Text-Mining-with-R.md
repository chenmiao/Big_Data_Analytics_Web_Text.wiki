### Prerequisite

Go through the [Text Preprocessing with R](https://github.com/chenmiao/Big_Data_Analytics_Web_Text/wiki/Text-Preprocessing-with-R) lab. We will make use of the text features generated from preprocessing using R TM package. <br>

### Import the 20 newsgroup corpus
Download the 20 newsgroup 18828 version [20news-18828.tar.gz](http://qwone.com/~jason/20Newsgroups/20news-18828.tar.gz). This version does not have training/testing split.
```
library('tm')
#pass the directory path of where you store the 20 newsgroup corpus
folderdir="fill in the file dir here" 
```
The structure of the 20 newsgroup folder is like this: <br>
20news-18828
|---alt.atheism <br>
|---comp.graphics <br>
|---comp.os.ms-windows.misc <br>
|---... <br>
Note a subdirectory name is also the class label for the files in that subdirectory. That is to say, the 20 newsgroups text files are classified into 20 categories and arranged in folders according to their class. <br>

Use a loop to read all the sub-directories
```

```