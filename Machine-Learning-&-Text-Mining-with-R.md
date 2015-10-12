### Machine learning on Iris data

Get features and class labels
```python
data(iris)
attach(iris)
x <- subset(iris, select=-Species)
y <- Species
```

Decision tree
```python
install.packages('C50')
library(C50)

dt <- C5.0(x,y)
summary(dt)
```

Naive Bayes
```python
install.packages('e1071')
library(e1071)

nb_iris <- naiveBayes(x,y)
summary(nb_iris)
predict(nb_iris, x)
```

SVM
```python
library(e1071)

iris_svm <- svm(x,y)
pred <- predict(iris_svm, x)
table(pred,y)

#with 10-fold cross validation
iris_svm <- svm(x,y, cross=10)
summary(iris_svm)
```

### Text Mining

Prerequisite: Go through the [Text Preprocessing with R](https://github.com/chenmiao/Big_Data_Analytics_Web_Text/wiki/Text-Preprocessing-with-R) lab. We will make use of the text features generated from preprocessing using R TM package. <br>

Import the 20 newsgroup corpus<br>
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

set the DirSource, for both reading in the file names (for class labels) and file content for Corpus
```python
#read in the recursive way
alldir=DirSource(folderdir, encoding = "UTF-8", recursive=TRUE)
```

Read in the whole Corpus, and process content to Document Term Matrix
```python
news <- Corpus(alldir, readerControl=list(reader=readPlain,language="en"))

#this is Mac OS specific, to replace non-convertible bytes in the corpus with strings shows their HEX codes
news.p <- tm_map(news, function(x) iconv(x, to='UTF-8-MAC',sub='byte'))
###for windows user, please run this command instead. Let me know if this runs into error, need to first install enc2utf8 package
install.packages('enc2utf8')
library(enc2utf8)
news.p <- tm_map(news, function(x) iconv(enc2utf8(x), sub = "byte")) 

#generate DocumentTermMatrix, note its difference from TermDocumentMatrix
dtm <- DocumentTermMatrix(news.p, control=list(removePunctuation=TRUE, tolower=TRUE, stopwords=c("english"), stripWhitespace=TRUE, wordLengths=c(3,15), bounds=list(global=c(5,Inf)), weighting=function(x) weightSMART(x,spec="ntc")))
#the operations are listed in the control list in order: remove punctuations, to lowercases, remove stopwords, strip white spaces, keep words whose lengths are between 3-15, keep word global frequency (number of documents a word occurs in) larger or equal to 5, use SMART weight with ntc options

#inspect the resulted document term matrix
dim(dtm)
inspect(dtm[1:20,20000:20020])
```

Now we build a vector for holding class labels, it should the same number of rows as the DocumentTermMatrix, to be used for machine learning
```python
#construct an empty vector, to be used for holding class labels of the documents
classvec <- vector()

#loop all the files: for each document, make its parent folder name as the class label of this document, and put the class label value in classvec vector
alldir$FileList  #display all the files
for (filedir in alldir$FileList) {

classlabel=basename(dirname(filedir))
classvec=c(classvec,classlabel)

}
summary(classvec)

#factor classvec to let R know it's a categorical variable
classvec <- factor(classvec)
```

Now we have the document features (dtm) and document class label (classvec), we can do some machine learning. Since we have a big dtm matrix, we have to convert it to a sparse matrix for using machine learning models. A regular matrix of this size does not work.<br>

We try SVM model in e1071 package, because this SVM model accepts sparse matrix. Unfortunately the naive bayes model doesn't.
```python
install.packages('SparseM')
library(Matrix)
library(SparseM)

# note here we need to convert dtm to dtm_matrix
# the following code will not run directly.
#specify the features, vector to be predicted, and kernel method in the svm model
svm_model <- svm(dtm_matrix, classvec, kernel="linear")
summary(svm_model)
#inspect results
pred <- predict(svm_model, dtm)
table(pred,classvec)
```

### 
References
[1] http://cran.r-project.org/web/packages/tm/tm.pdf <br>
[2] http://stackoverflow.com/questions/9637278/r-tm-package-invalid-input-in-utf8towcs <br>
[3] http://tm.r-forge.r-project.org/faq.html <br>

### Acknowledgement
Many thanks to the author of R TM package, Ingo Feinerer, for his help on using the package.