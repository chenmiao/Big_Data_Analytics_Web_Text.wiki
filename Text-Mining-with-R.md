[R TM package](http://cran.r-project.org/web/packages/tm/index.html)

```
#install the TM package
> install.packages('tm')

#now we're ready to use it, tell R we will use it
> require(tm)

```

I got some open book volumes from HathiTrust, note it's only for class use, please no re-distribution.
Download the volumes here. Every folder contains pages of a book, and the folder name indicates the id of the book. 

In this example, I use the book in folder "uc2.ark+=13960=t3125rh9p"  LOCKYER'S ASTRONOMY. Import this folder as a Corpus object in R, and perform some operations.

```
# for "BookFolderDir", specify path of the book folder in your local directory; 
# this reads in the files in the directory as a Corpus Object in R
> bookpages <- Corpus(DirSource("BookFolderDir", encoding = "UTF-8"), readerControl = list(language = "eng", reader=readPlain))
# get summary information of this corpus
> summary(bookpages)
#inspect the 3rd book in the corpus
> inspect(bookpages[3])
#strip whitespaces in the corpus, it goes through every file and strips white spaces
> bookpages <- tm_map(bookpages,stripWhitespace)
#lowercase the words
> bookpages <- tm_map(bookpages,tolower)
#remove stop words, using the English stoplist
> bookpages <- tm_map (bookpages, removeWords, stopwords("english"))
#generate document term matrix for the corpus
> dtm <- DocumentTermMatrix(bookpages)
#inspect a part of the document term matrix
> inspect(dtm[1:5,200:205])
              Terms
Docs           ashore asia asia, asiatic aside ask
  00000001.txt      0    0     0       0     0   0
  00000002.txt      0    0     0       0     0   0
  00000003.txt      0    0     0       0     0   0
  00000004.txt      0    0     0       0     0   0
  00000005.txt      0    0     0       0     0   0

#get frequent terms in the corpus
> findFreqTerms(dtm,100)
[1] "may"   "now"   "one"   "rocks" "will" 

#get words having correlations of larger than 0.5 with "animals"
> findAssocs(dtm,"animals",0.5)
  plants  fossils fossils. 
    0.68     0.54     0.51 
```


Useful resources

[http://www.rdatamining.com/examples/text-mining](http://www.rdatamining.com/examples/text-mining)

http://cran.r-project.org/web/packages/tm/vignettes/tm.pdf