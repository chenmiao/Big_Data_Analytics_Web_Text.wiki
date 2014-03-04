Use the R TM package

Download the 20 newsgroup data set on this page http://qwone.com/~jason/20Newsgroups/ get the 20news-bydate.tar.gz file

```python
#install these packages first
>install.packages('tm')
>install.packages('SnowballC')

#load these libraries
>require('tm')
>require('SnowballC')
```

Then we read in the text files into the Corpus Object
```python
#specify where is the directory of the files. Note we're assuming the dir has only file, no subdirectory
#the folder we use is 20news-bydate/20news-bydate-train/sci.electronics/
folderdir="fill in the file dir here"

```