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

```

### Vector

### List

### Matrix

### Data Frame


References

[R introduction](http://www.r-tutor.com/r-introduction) <br>
[Quick-R](http://www.statmethods.net/input/datatypes.html)