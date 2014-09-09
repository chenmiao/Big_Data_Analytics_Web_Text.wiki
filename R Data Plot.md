Read in data, still using the Duncan data set
```R
> Duncan <- read.table('http://socserv.socsci.mcmaster.ca/jfox/Courses/UCLA/Duncan.txt', header=TRUE) #load the data
> summary(Duncan)
type        income        education         prestige    
 bc  :21   Min.   : 7.00   Min.   :  7.00   Min.   : 3.00  
 prof:18   1st Qu.:21.00   1st Qu.: 26.00   1st Qu.:16.00  
 wc  : 6   Median :42.00   Median : 45.00   Median :41.00  
           Mean   :41.87   Mean   : 52.56   Mean   :47.69  
           3rd Qu.:64.00   3rd Qu.: 84.00   3rd Qu.:81.00  
           Max.   :81.00   Max.   :100.00   Max.   :97.00

> head(Duncan)
           type income education prestige
accountant prof     62        86       82
pilot      prof     72        76       83
architect  prof     75        92       90
author     prof     55        90       76
chemist    prof     64        86       90
minister   prof     21        84       87

#check class of the columns
> class(Duncan$type)
[1] "factor"
```

Let's do some plots. First, plot all dots of a variable on a line
```R
> stripchart(Duncan$income, method="stack")
#stack means the dots of the same value are stacked

#how about on the "type" column?
> stripchart(Duncan$type, method="stack")
Error in stripchart.default(Duncan$type, method = "stack") : 
  invalid first argument
```
Histogram
```R
#it plots frequencies of data values
> hist(Duncan$income)

#if you want to color the bars to red, you can refer to the help() function to find out how to do it
> help(hist)
> hist(Duncan$income, col="red")
```

Boxplot
```R
> boxplot(Duncan$education)
It shows quartiles, median, minimum, maximum dots.
```

Scatterplot
```R
#examine the associations between two variables, e.g. education and income
> plot(Duncan$education, Duncan$income)

#see what happens if you feed the X axis a factor variable
> plot(Duncan$type, Duncan$education)
```

Reference 

http://www.cyclismo.org/tutorial/R/plotting.html