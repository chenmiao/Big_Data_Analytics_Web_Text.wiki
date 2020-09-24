We use the sample data and code from UCLA http://www.ats.ucla.edu/stat/r/dae/logit.htm as we need to have binary dependent variable.

Need to install these libraries
```python
>install.packages('aod')
>install.packages('ggplot2')

> library(aod)
> library(ggplot2)
```
Read in data and examine the data 
```R
> mydata <- read.csv("https://stats.idre.ucla.edu/stat/data/binary.csv")
> head(mydata)

> summary(mydata)
> sapply(mydata, sd)
> xtabs(~admit + rank, data = mydata)  #two-way contingency table for the categorical variables
```
Run the logistic regression model 
```R
> mydata$rank <- factor(mydata$rank)  #need to tell R that rank is a factor, meaning categorical variable
> mylogit <- glm(admit ~ gre + gpa + rank, data = mydata, family = "binomial")
> summary(mylogit)
```
Use the model to predict something given new independent variables
```R
#create a new data frame, where gre and gap are the mean, and rank is from 1-4
> newdata1 <- with(mydata, data.frame(gre = mean(gre), gpa = mean(gpa), rank = factor(1:4)))
> newdata1

> newdata1$rankP <- predict(mylogit, newdata = newdata1, type = "response")  #rankP is the predicted probability
> newdata1
```
Overall model significance, using chi-square significance. It compares the predicting model with the null model (only containing intercept).
```R
> with(mylogit, null.deviance - deviance)  #chi square
> with(mylogit, df.null - df.residual)  #degree of freedom for the difference of the 2 models
> with(mylogit, pchisq(null.deviance - deviance, df.null - df.residual, lower.tail = FALSE))  #p-value
```
Refer to the tutorial page at http://www.ats.ucla.edu/stat/r/dae/logit.htm for more code and interpretations.