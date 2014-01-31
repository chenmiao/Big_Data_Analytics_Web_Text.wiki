Use the Duncan data as example, read it into as a Data Frame

```python
> Duncan <- read.table('http://socserv.socsci.mcmaster.ca/jfox/Courses/UCLA/Duncan.txt', header=TRUE)
> attach(Duncan)
```
### Simple regression <br>
independent variable: education; dependent variable: income <br>
We expect to get some formula like this: income=a*education+b
```python
#first, let's plot a visual trend
> plot(education, income)

#use linear regression model to figure out a, b
#the procedure is to minimize the the sum of squared errors
> simplelm=lm(income ~ education, data=Duncan)
> simplelm

Call:
lm(formula = income ~ education, data = Duncan)

Coefficients:
(Intercept)    education  
    10.6035       0.5949
 
```
The regression is then income=0.5949*education+10.6035

Now given a person Smith with education score of 100, let's see the predicted income of this person from the regression result
```python
#get the coefficients from the linear model
> coeffs=coefficients(simplelm)
> coeffs
(Intercept)   education 
 10.6034983   0.5948594 

> eduSmith=100
> incomeSmith=coeffs[1]+coeffs[2]*eduSmith
> incomeSmith
(Intercept) 
   70.08944 

#Alternatively, instead of entering the coefficients manually, we can create a new data frame with the single education value of Smith, and apply predict() to it
> newdata=data.frame(eduSmith=100)
> predict(simplelm,newdata)
       1 
70.08944 
```
### Interpreting the linear model
```python
#R Squared, or Coefficient of determination
#it measures the proportion of total variation of outcomes explained by the regression model
> summary(simplelm)$r.squared
[1] 0.5249182

#plot residual and the education variable
> res=resid(simplelm)  #get residual vector
> plot(education, res, ylab="residuals", xlab="education", main="Duncan")
> abline(0,0)  #it adds a straight line to the plot

#plot standardized residual with the normal distribution, to see if error is normally distributed
> strres=rstandard(simplelm)  #get standardized residuals
> qqnorm(strres, ylab="standardized residuals", xlab="normal scores", main="
+        Duncan")  #plot it with normal distribution

#significance test: is education significantly related to income?
> summary(simplelm)

Call:
lm(formula = income ~ education, data = Duncan)

Residuals:
    Min      1Q  Median      3Q     Max 
-39.572 -11.346  -1.501   9.669  53.740 

Coefficients:
            Estimate Std. Error t value Pr(>|t|)    
(Intercept)  10.6035     5.1983   2.040   0.0475 *  
education     0.5949     0.0863   6.893 1.84e-08 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 17.04 on 43 degrees of freedom
Multiple R-squared:  0.5249,	Adjusted R-squared:  0.5139 
F-statistic: 47.51 on 1 and 43 DF,  p-value: 1.84e-08

```
### Multiple Regression
```python
> multilm <- lm(prestige ~ education + income, data=Duncan)  #fit the model
> summary(multilm)

Call:
lm(formula = prestige ~ education + income, data = Duncan)

Residuals:
    Min      1Q  Median      3Q     Max 
-29.538  -6.417   0.655   6.605  34.641 

Coefficients:
            Estimate Std. Error t value Pr(>|t|)    
(Intercept) -6.06466    4.27194  -1.420    0.163    
education    0.54583    0.09825   5.555 1.73e-06 ***
income       0.59873    0.11967   5.003 1.05e-05 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 13.37 on 42 degrees of freedom
Multiple R-squared:  0.8282,	Adjusted R-squared:   0.82 
F-statistic: 101.2 on 2 and 42 DF,  p-value: < 2.2e-16
```
### Student t test<br>
Here we use a subset of the IFRI (International Forestry Resources and Institutions) data set<br>
* variables likely to be dependent variables: zliv,zbio <br>
* variable likely to be independent variables: livcar1,ownstate,distance,sadmin,rulematch,lnfsize <br>

The data can be downloaded here http://www.ifriresearch.net/resources/data/ choosing the Data-set: ‘Carbon storage and livelihoods’ download
```python
#load the IFRI data set in your local directory
> ifri <- read.csv ('ifri_car_liv.csv', header=TRUE, sep=",",quote="\"")
#we first visually examine zliv values in different rulematch groups
> plot(zliv ~ rulematch, data=ifri)
#run a 2-sample t test. 
#the syntax t.test(y ~ x) is that y is the numeric variable, and x indicates sample group
> t.test(zliv ~ rulematch)
```
Note that variable rulematch is binary with values of either 0 or 1, so we are comparing<br>
(means of zliv whose values are 0)  vs.  (means of zliv whose values are 1)<br>
It also indicates, for running t-test, first we need to be clear what TWO groups are out there for this analysis.
### ANOVA (Analysis for Covariance) test<br>
The rulematch variable has 2 values, but how about there are 3 or 4 or more possible values for a variable? In such case, we need to run ANOVA to see whether there is significant differences between the means.
The livecar1 and distance variables meet this condition since they have 4 and 3 values respectively.

Below we use distance variable as the variable for indicating group information of an instance. Let's first plot zliv of the 3 groups
```python
> plot(zliv ~ distance, data=ifri)
```
This allows you have some visual idea of difference between groups. Then do ANOVA analysis.
```python
#we use distance variable as the variable for indicating group information of an instance
#that is, whether the mean differences are significant between group(distance=1), group(distance=2), group(distance=3)
> anovaModel = aov(zliv ~ distance, data=ifri)
> summary(anovaModel)
 
            Df Sum Sq Mean Sq F value   Pr(>F)    
distance     1   9.36   9.362   12.89 0.000576 ***
Residuals   78  56.66   0.726                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
20 observations deleted due to missingness

```
This is also one-way ANOVA because we have one variable, distance, for grouping the instances here.

The above results tell us about significance of difference, but not the difference between pairs of groups. To obtain such information, we can do a pairwise t test.
```
> pairwise.t.test(zliv, distance, p.adjust="bonferroni")

	Pairwise comparisons using t tests with pooled SD 

data:  zliv and distance 

  1      2     
2 0.0043 -     
3 0.0597 1.0000

P value adjustment method: bonferroni
```

Resources

[1] http://www.r-tutor.com/elementary-statistics/simple-linear-regression
[2] tutorial to ANOVA http://www.stat.columbia.edu/~martin/W2024/R3.pdf