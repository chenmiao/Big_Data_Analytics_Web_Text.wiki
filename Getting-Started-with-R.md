### Download and Installation
Download R from http://cran.r-project.org/ by choosing the version corresponding to your operating system. The installation is pretty straightforward by clicking on the downloaded package.

For **Mac OS X**, download R-3.0.2.pkg (latest version) at http://cran.r-project.org/bin/macosx/ 
install by clicking on the downloaded package
![R package for Mac OS X](https://raw2.github.com/chenmiao/Big_Data_Analytics_Web_Text/master/images/Screen%20Shot%202014-01-14%20at%204.33.56%20PM.png)

For **Windows**, download at http://cran.r-project.org/bin/windows/base/R-3.0.2-win.exe
install by clicking on the downloaded package

You can also use Jupyter (R) at https://jupyter.org/install and Web access via https://jupyter.org/try

Some other choice: [R studio](http://www.rstudio.com/), and IDE (interactive development environment) for R 

### A simple example
After installing, you will have R and R Console (R.app) on your computer.

In **Mac OS X**, you can find R Console in applications. Open it, and now you can do some R magic.
Below examples come from [John Fox's tutorial](http://socserv.mcmaster.ca/jfox/Courses/UCLA/index.html) You can refer to the page for more scripts.

```R
> 2*3 #Arithmetic operation

> log(100, base=10)

> c(1,2,3,4)  # vector

> c(1,2,3,4)/2 #vectorized arithmetic

> x <- c(1,2,3,4) #variables

> y <- sqrt(x)

> Duncan <- read.table('http://socserv.socsci.mcmaster.ca/jfox/Courses/UCLA/Duncan.txt', header=TRUE) #read data from an url
> Duncan #show the data
> summary(Duncan) #data summary

> attach(Duncan) #this makes it easy to call the columns
> prestige #the prestige column
> hist(prestige) #plot histogram of prestige
> plot(income,education) #plot between income and education

> v1 <- c(1,2,3,4) #make a vector v1 of elements 1,2,3,4
> v2 <- c(5,6,7) #make another vector v2 of elements 5,6,7
> v <- c(v1,v2) #combine v1,v2 to a new vector
> v

#use index to refer to an element in the vector
> v1[2]

#vector method
> vec <- c(18, 1, 9, 7, 25, 36)
> max(vec)  #max element
[1] 36
> mean(vec)  #mean
[1] 16
> prod(vec)  #product of the elements
[1] 1020600
> length(vec)  #get length of vector
[1] 6
> var(vec)  #variance
[1] 168
> sqrt(var(vec))  #standard deviation
[1] 12.96148

```
### Help
R has documentation, which you can refer to by using the help() function
```R
#you will see a pop-up window with documentation of the standard deviation function in R
help(sd)
```