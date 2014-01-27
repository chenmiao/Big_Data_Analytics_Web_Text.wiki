Use the Duncan data as example, read it into as a Data Frame

```
Duncan <- read.table('http://socserv.socsci.mcmaster.ca/jfox/Courses/UCLA/Duncan.txt', header=TRUE)
```
Simple regression. independent variable: education, dependent variable: income

We expect to get some formula like this: income=a*education+b
```
#first, let's plot a visual trend
plot(Duncan$education, Duncan$income)

#use linear regression model to figure out a, b
> simplelm=lm(Duncan$income ~ Duncan$education, data=Duncan)
> simplelm
 
```


