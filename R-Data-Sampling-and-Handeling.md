Download data about climate change from World Bank http://data.worldbank.org/topic/climate-change
Save the .zip file in your local directory; choose the .csv format

First of first, in practice, BACK UP the data before any operation.

First, we need to read in the .csv files

Use the .readcsv function, specify the parameters 
ClimateChange <- read.csv('dir/19_Topic_en_csv_v2.csv', header=TRUE, sep=",", quote = "\"", skip=2)
header: we have header in the csv file
sep: field separator, default is white space
quote: the set of quoting characters. The string may contain sep ("," here), but actually "," is part of the string, so it will help skip the sep, to avoid this string being split.

