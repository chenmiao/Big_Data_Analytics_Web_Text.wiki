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
## 
## Call:
## glm(formula = admit ~ gre + gpa + rank, family = "binomial", 
##     data = mydata)
## 
## Deviance Residuals: 
##    Min      1Q  Median      3Q     Max  
## -1.627  -0.866  -0.639   1.149   2.079  
## 
## Coefficients:
##             Estimate Std. Error z value Pr(>|z|)    
## (Intercept) -3.98998    1.13995   -3.50  0.00047 ***
## gre          0.00226    0.00109    2.07  0.03847 *  
## gpa          0.80404    0.33182    2.42  0.01539 *  
## rank2       -0.67544    0.31649   -2.13  0.03283 *  
## rank3       -1.34020    0.34531   -3.88  0.00010 ***
## rank4       -1.55146    0.41783   -3.71  0.00020 ***
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## (Dispersion parameter for binomial family taken to be 1)
## 
##     Null deviance: 499.98  on 399  degrees of freedom
## Residual deviance: 458.52  on 394  degrees of freedom
## AIC: 470.5
## 
## Number of Fisher Scoring iterations: 4

```
- In the output above, the first thing we see is the call, this is R reminding us what the model we ran was, what options we specified, etc.
Next we see the deviance residuals, which are a measure of model fit. This part of output shows the distribution of the deviance residuals for individual cases used in the model. Below we discuss how to use summaries of the deviance statistic to assess model fit.
- The next part of the output shows the coefficients, their standard errors, the z-statistic (sometimes called a Wald z-statistic), and the associated p-values. Both gre and gpa are statistically significant, as are the three terms for rank. The logistic regression coefficients give the change in the log odds of the outcome for a one unit increase in the predictor variable.
     - For every one unit change in gre, the log odds of admission (versus non-admission) increases by 0.002.
     - For a one unit increase in gpa, the log odds of being admitted to graduate school increases by 0.804.
     - The indicator variables for rank have a slightly different interpretation. For example, having attended an undergraduate institution with rank of 2, versus an institution with a rank of 1, changes the log odds of admission by -0.675.
- Below the table of coefficients are fit indices, including the null and deviance residuals and the AIC. Later we show an example of how you can use these values to help assess model fit.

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