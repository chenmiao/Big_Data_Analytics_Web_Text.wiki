Download data about climate change from World Bank http://data.worldbank.org/topic/climate-change
Save the .zip file in your local directory; choose the .csv format

First of first, in practice, BACK UP the data before any operation.

Play with the Duncan data. Notes: Duncan is a data frame (a matrix with vectors of the same length), c(a,b,c) is something like a vector for concatenating
```python
> Duncan <- read.table('http://socserv.socsci.mcmaster.ca/jfox/Courses/UCLA/Duncan.txt', header=TRUE) #load the data

> attach(Duncan) #this makes it easy to call the columns
#if not using this attach() method, you can do something like prestige <- Duncan$prestige

> hist(prestige) #plot histogram of prestige
> plot(income,education) #plot between income and education
```
More operations, quick ways to get insights of the data
```python
#get the "prestige" column in the Duncan table
> prestige <- Duncan$prestige
> prestige

#get range
> range(prestige)

#box plot, with quantile
> boxplot(prestige)
> boxplot(prestige, horizontal=TRUE)

#quantitle of the data
> quantile(prestige)

#median
> median(prestige)

#need to install e1071 package to do skewness
> install.packages('e1071')
> library(e1071)
> skewness(prestige)

#give histogram some colors
> hist(prestige, breaks=20, col="green")

#get two columns out of Duncan data
> Duncan[,c('prestige','income')]

```

Data Sampling
```python
> s <- sample(1:20, 5)  #e.g. randomly select 5 students from 20 students
#1:20  a vector whose elements are the population, default replace=false
#5 the number of elements to be randomly selected
> s  #view s
#this is the case of replacement being true
> sample(1:20, 5, replace=TRUE)
#a more intuitive example, e.g. when you want to pull out red/yellow/blue balls from a bag
> sample(c("red","yellow","blue"), 7, replace=TRUE)

#show first several rows
> head(Duncan)

#randomly select 10 rows from Duncan
> randomduncan <- Duncan[sample(nrow(Duncan), 10), ]
> randomduncan

#select some data instances from a data framework
#select data instances (row) with income > 50
> highincome <- Duncan[Duncan$income>50,]
> highincome

#select some data rows with type of 'prof'
> Duncan[grep("prof",Duncan$type,ignore.case=T),]
```
Data Normalization
```python
#calculate z-score for a variable, to "standardize" the variable. The z-scored variable has mean=0, SD=1
#(SD=standard deviation). It makes comparing "apples" and "oranges" easier by putting variables on a same scale.
# z score=(raw value - mean)/sd
> scale(Duncan$education)

```

Class exercise, play with the Climate Change data from World Bank

```python
#Use the readcsv method, specify the parameters
> ClimateChange <- read.csv('dir/19_Topic_en_csv_v2.csv', header=TRUE, sep=",", quote = "\"", skip=2)
#header: we have header in the csv file
#sep: field separator, default is white space
#quote: the set of quoting characters. The string may contain sep ("," here), but actually "," is part of the string, #so it will help skip the sep, to avoid this string being split.
#skip: number of rows to skip

#Check summary of the read-in data
> summary(ClimateChange)

#draw some charts from the data, to help visualize and describe it
```

References

[1] R data import/export http://cran.r-project.org/doc/manuals/r-release/R-data.html

[2] Auto mpg data set http://archive.ics.uci.edu/ml/machine-learning-databases/auto-mpg/

[3] Climate change data set http://data.worldbank.org/topic/climate-change

[4] Free sample data for testing http://www.briandunning.com/sample-data/

[5] http://www.stat.cmu.edu/~fienberg/Stat36-315/SomeFundamentalsofR.pdf 

[6] R tutorial http://www.r-tutor.com/