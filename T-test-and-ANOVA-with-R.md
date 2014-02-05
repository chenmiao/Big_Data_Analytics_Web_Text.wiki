Here we use a subset of the IFRI (International Forestry Resources and Institutions) data set<br>
* variables likely to be dependent variables: zliv,zbio <br>
* variable likely to be independent variables: livcar1,ownstate,distance,sadmin,rulematch,lnfsize <br>

The data can be downloaded here http://www.ifriresearch.net/resources/data/ choosing the Data-set: ‘Carbon storage and livelihoods’ download

### Student t-test<br>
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
### ANOVA (Analysis for Covariance)<br>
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

The above results tell us about significance of difference, but not the difference between pairs of groups. To obtain such information, we can do a pairwise t test, also called post-hoc test. We can use non adjusted p values, adjusted p values (bonferroni, Holm), or Tukey Honest Significant Differences test.
```python
> pairwise.t.test(zliv, distance, p.adjust="bonferroni")

	Pairwise comparisons using t tests with pooled SD 

data:  zliv and distance 

  1      2     
2 0.0043 -     
3 0.0597 1.0000

P value adjustment method: bonferroni
```

Resources

[1] http://www.r-tutor.com/elementary-statistics/simple-linear-regression<br>
[2] tutorial to ANOVA http://www.stat.columbia.edu/~martin/W2024/R3.pdf