Use the R TM package

Download the 20 newsgroup data set on this page http://qwone.com/~jason/20Newsgroups/ get the 20news-bydate.tar.gz file. It's an important standard corpus for text mining.

```python
#install these packages first
install.packages('tm')
install.packages('SnowballC')

#load these libraries
require('tm')
require('SnowballC')
```

Then we read in the text files into the Corpus Object
```python
#specify where is the directory of the files. Note we're assuming the dir has only file, no subdirectory
#the folder we use is 20news-bydate/20news-bydate-train/sci.electronics/
folderdir="fill in the file dir here"
#load the corpus. Note there are multiple options for reader, e.g. readXML, readDOC, check available readers by using getReaders() function
sci.electr.train <- Corpus(DirSource(folderdir, encoding = "UTF-8"), readerControl=list(reader=readPlain,language="en"))
#check the corpus
sci.electr.train
inspect(sci.electr.train)
#display text of the 1st document
sci.electr.train[[1]]

#if you want to read a directory recursively, then you need to specify the parameter recursive to true. For example, we are reading everything under the 20news-bydate/ directory.
all <- Corpus(DirSource("The directory of 20news-bydate folder", encoding = "UTF-8", recursive=TRUE), readerControl=list(reader=readPlain,language="en"))
```

Now that we have the corpus, we can do some preprocessing using tm_map function. It uses 2 parameters: one is the Corpus object on which you want to transform or preprocess, the other is the transformation function. It is convenient so that you don't need to loop through each document.

```python
#change text to lower cases. Note the below command is good for tm package 0.5.10
sci.electr.train.p <- tm_map (sci.electr.train, tolower)
#if you're using the current tm package, 0.6.0, then use the command below. Many thanks to Daniel Fletcher who pointed out this issue.
sci.electr.train.p <- tm_map (sci.electr.train, content_transformer(tolower))

#remove punctuations
sci.electr.train.p <- tm_map (sci.electr.train.p, removePunctuation)
#strip extra whitespaces
sci.electr.train.p <- tm_map (sci.electr.train.p, stripWhitespace)
#apply porter stemmer
sci.electr.train.p <- tm_map (sci.electr.train.p, stemDocument)
#examine the 1st document after transformation
sci.electr.train.p[[1]]

#you can use help(funcationName), e.g. help(tolower), to find out details/documentation of a particular function
help(tolower)
```

Turn the corpus into Term-Document-Matrix
```python
tdm <- TermDocumentMatrix (sci.electr.train.p)
#the rows are terms, e.g.  issu, ist, item, ...
#the columns are documents, e.g. "52434" "52446" "52464" "52717" ...

#inspect part of the term-document matrix, a submatrix
inspect(tdm[1:20, 1:100])

#compute document dissimilarity based on the term-document matrix, need to install the proxy package
#it's about distance between 2 documents
install.packages('proxy')
require('proxy')
dis=dissimilarity(tdm, method="cosine")
#the dissimilarity is between documents
#visualize the dissimilarity results to matrix, here we are just printing part of the big matrix
as.matrix(dis)[1:10, 1:10]
#visualize the dissimilarity results as a heatmap
heatmap(as.matrix(dis)[1:50, 1:50])

#find associated terms given a term
findAssocs(tdm, "science",0.3)
#this returns terms having correlations of larger than 0.3 with term "science"

#find frequent terms
#this returns terms occurring between [10,15] times in the corpus
findFreqTerms (tdm, 10,15)
#this returns terms occurring 11 times in the corpus
findFreqTerms (tdm, 11,11)
```

Corpus object comes with metadata for corpus and documents
```python
meta(sci.electr.train.p, type="corpus")  #corpus metadata
meta(sci.electr.train.p[[1]], type="TextDocument") #text document metadata
DublinCore(sci.electr.train.p[[1]])
rownames(tdm)
colnames(tdm)

#use the "crude" data set that comes with the TM package
data("crude") #load it
crude #examine a bit

meta(crude, type="corpus") #corpus metadata
meta(crude[[1]], type="TextDocument") #metadata of its 1st text document, see what metadata fields it has?

DublinCore(crude[[1]]) #see its DublinCore metadata
#write a value to the "Creator" field. the "Creator" field was empty when first loading the data, we assign a value to it now.
DublinCore(crude[[1]], tag="Creator") <- "John Smith" 
```

Weighting of the term-document matrix
```python
#supply some parameters for the weighting method, using the SMART system standard
weightedtdm <- TermDocumentMatrix(sci.electr.train, control=list(removePunctuation=TRUE, stopwords=TRUE, weighting=function(x) weightSMART(x,spec="ntc")))
#examine the term-document matrix
weightedtdm

#or do Tfidf weighting this way
tfidfTDM <- weightTfIdf(tdm)
tfidfTDM
inspect(tfidfTDM[1:20, 1:20])

```
You can read 20newsgroup as Mail, using the tm.plug.mail package. Then do some processing on the mail documents.
```python
#install the package, and load it
install.packages('tm.plugin.mail')
require('tm.plugin.mail')
#read the corpus in above examples as Mail
sci.electr.mail <- Corpus(DirSource(folderdir, encoding = "UTF-8"), readerControl=list(reader=readMail,language="en"))
#examine metadata
sci.electr.mail[[1]]

#remove mail signature
#note it always remove -- (dash dash blank), and you can supply regular expressions for locating signature
sci.electr.mail.sigremoved <- tm_map (sci.electr.mail, removeSignature, marks = "^[-]+$")
#this removes --- signatures (dash, dash, or more dashes). examine the signature removed document
sci.electr.mail.sigremoved[[1]]

#then you can make it as PlainTextDocument. Note you have to do this before go ahead doing preprocessing such as tolower and stemDocument, or else it will result in warning and errors. 
sci.electr.mail.sigremoved.p <- tm_map (sci.electr.mail.sigremoved, as.PlainTextDocument)
#then you can do tolower and other preprocessing
sci.electr.mail.sigremoved.p <- te_map (sci.electr.mail.sigremoved.p, tolower) 

```

References
http://cran.r-project.org/web/packages/tm/tm.pdf