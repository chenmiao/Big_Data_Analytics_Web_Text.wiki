R has several important data types: basic data types, vector, list, matrix, and data frame.

### Basic data types
Numeric <br>

```R
#a is integer 5, b is 0.3 a decimal, and both are of type "numeric"
> a=5

> b=0.3

#use function class() to see the class type a variable
> class(a)
[1] "numeric"

> class(b)
[1] "numeric"
```
Integer
```R
#use the as.integer function if you want to create an integer.
> c=as.integer(10)   #make 10 as an integer type
> c
[1] 10
> class(c)  #check the data type of c, and it shows it's indeed an integer
[1] "integer"

#we can also use this function to coerce a decimal to integer
> d=as.integer(10.5)
> d
[1] 10

```

Complex
```R
#create a complex number using i, for example complex number 1+2i
> e=1+2i
> class(e)
[1] "complex"
```

Logical
```R
#This is TRUE or FALSE, usually from comparison 
> f=4
> g=10
#compare f and g, whether f>g, and pass the comparison value to h
> h=f>g
> h
[1] FALSE

#the comparison value is a Logical type
> class(h)
[1] "logical"
```

Character
```R
#R Character types are for string values
> j="big data"
> class(j)
[1] "character"

#other types can be coerced to Character type by using as.character() function
> k=as.character(3.14)
> k
[1] "3.14"
#the data type of k is Character
> class(k)
[1] "character"
```

Factor
```R
#for storing categorical variables
#create a vector composed of "M" or "F" elements
> gender <- c("F", "M", "M", "F", "F", "M", "F", "M", "F", "M")
#R doesn't automatically recognize this vector as factor, but rather consider it as character
> class(gender)
[1] "character"
#use factor() function to make the vector as factor type
> gender <- factor(gender)
> class(gender)
[1] "factor"
```

### Vector
Vector is a single entity consisting of an ordered collection of numbers. It's a data type widely used in R. All members (or "components" officially) in a vector are of the same data type.
```R
#a vector of numeric values
numvec <- c(0,1,1,2,3,5,8,13,21,34)

#a vector of character values
charvec <- c("I","like","green","tea","ice","cream")

#refer to the 5th element of numvec
> numvec[5]
[1] 3
```

### List
An R list is an object consisting of an ordered collection of objects known as its components. The components in list can be of different data types.
```R
#a list containing 2 character components and 1 numeric component
> alist <- list("big data analytics", "z604",3)

#we can assign names to each of the component so that we can easily refer them by name
> alist <- list(classname="big data analytics", classnumber="z604",credits=3)
#refer to list components by name
> alist$classname
[1] "big data analytics"

#add a vector to the list
> alist <- list(classname="big data analytics", classnumber="z604",credits=3, students=c("John Smith", "Jane Smith"))
#list components can also be referred to by index using double square [[ ]]]
> alist[[2]]
[1] "z604"
```

### Matrix
Matrix is two-dimensional object, with rows and columns.  
```R
> amatrix <- matrix(c(1,2,3,4,5,6), nrow=2, ncol=3)
> amatrix
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6

#note if byrow=TRUE, then means the numbers are arranged row by row, instead of column by column as the above example.
> bmatrix <- matrix(c(1,2,3,4,5,6), nrow=2, ncol=3, byrow=TRUE)
> bmatrix
     [,1] [,2] [,3]
[1,]    1    2    3
[2,]    4    5    6

#get the matrix element at row2, column 3
> bmatrix[2,3]
[1] 6
#get the 2nd row
> bmatrix[2,]
[1] 4 5 6
#get the 3rd column
> bmatrix[,3]
[1] 3 6
#get the 1st and 2nd rows
> bmatrix[c(1,2),]
     [,1] [,2] [,3]
[1,]    1    2    3
[2,]    4    5    6
```

### Data Frame
Data.frame is a type of object in R. It's tabular-like, with rows and columns.
```R
#create a data frame from scratch. Column is frequency of a particular word, row is document.
> love_freq <- c(1,4,0,3)  
> war_freq <- c(2,0,1,8)
> peace_freq <- c(0,0,3,5)
> df <- data.frame(love_freq, war_freq, peace_freq)
> df
  love_freq war_freq peace_freq
1         1        2          0
2         4        0          0
3         0        1          3
4         3        8          5

#tabular data in files such as .csv can be imported as Data Frame
#read a table on Internet
> Duncan <- read.table('http://socserv.socsci.mcmaster.ca/jfox/Courses/UCLA/Duncan.txt', header=TRUE) #load the data
> head(Duncan)
           type income education prestige
accountant prof     62        86       82
pilot      prof     72        76       83
architect  prof     75        92       90
author     prof     55        90       76
chemist    prof     64        86       90
minister   prof     21        84       87
```

### Functions

**R built-in functions**
```R
> num <- 1:10
> num
 [1]  1  2  3  4  5  6  7  8  9 10
> mean(num)
[1] 5.5
> var(num)
[1] 9.166667
> log(num)
 [1] 0.0000000 0.6931472 1.0986123 1.3862944 1.6094379 1.7917595 1.9459101 2.0794415 2.1972246 2.3025851
> sd(num)
[1] 3.02765

> bmatrix
     [,1] [,2] [,3]
[1,]    1    2    3
[2,]    4    5    6
#use apply() function to calculate mean of each row in the bmatrix Matrix. The second parameter, "1", means
#it's for applying the mean() function to rows, and "2" means applying to columns.
> apply(bmatrix, 1, mean)
[1] 2 5
```

**R user-written functions**

All functions return a value. Normally, the returned value is the last expression in the function body; can use the “return” keyword.
```R
#define a function to count word frequencies in a vector
> word_count <- function(wordvec) {
+ word_freq <- as.data.frame(table(wordvec))
+ return (word_freq)
+ }
#use this function in R code
> word_count(wordvec)
     wordvec Freq
1      cream    1
2      green    2
3        ice    2
4    Indiana    1
5        tea    1
6 University    1
```

References

[R introduction](http://www.r-tutor.com/r-introduction) <br>
[Quick-R](http://www.statmethods.net/input/datatypes.html)