Download data about climate change from World Bank http://data.worldbank.org/topic/climate-change
Save the .zip file in your local directory; choose the .csv format

First of first, in practice, BACK UP the data before any operation.

Play with the Duncan data
```
> Duncan <- read.table('http://socserv.socsci.mcmaster.ca/jfox/Courses/UCLA/Duncan.txt', header=TRUE)
> attach(Duncan)
> plot(income,education)
```

First, we need to read in the .csv files

```
> ClimateChange <- read.csv('dir/19_Topic_en_csv_v2.csv', header=TRUE, sep=",", quote = "\"", skip=2) #Use the readcsv function, specify the parameters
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
 
