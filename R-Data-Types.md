R has several important data types: basic data types, vector, list, matrix, and data frame.

### Basic data types
Numeric <br>

```R
#a is integer 5, b is 0.3 a decimal, and both are of type "numeric"
> a=5

> b=0.3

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

### Vector
Vector is a single entity consisting of an ordered collection of numbers. It's a data type widely used in R. All members in a vector are of the same data type.
```R
#a vector of numeric values
c(0,1,1,2,3,5,8,13,21,34)

#a vector of character values
c("I","like","green","tea","ice","cream")
```

### List

### Matrix

### Data Frame


References

[R introduction](http://www.r-tutor.com/r-introduction) <br>
[Quick-R](http://www.statmethods.net/input/datatypes.html)