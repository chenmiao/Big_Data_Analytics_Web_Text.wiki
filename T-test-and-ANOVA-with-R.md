Here we use a subset of the IFRI (International Forestry Resources and Institutions) data set<br>
* variables likely to be dependent variables: zliv,zbio <br>
* variable likely to be independent variables: livcar1,ownstate,distance,sadmin,rulematch,lnfsize <br>

The data can be downloaded here http://www.ifriresearch.net/resources/data/ choosing the Data-set: ‘Carbon storage and livelihoods’ download

### Student t-test<br>
```python
#load the IFRI data set in your local directory
> ifri <- read.csv ('ifri_car_liv.csv', header=TRUE, sep=",",quote="\"")
> ifri$distance <- factor(ifri$distance) #this tells the distance variable is a factor
> attach(ifri)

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
> pairwise.t.test(zliv, distance, p.adjust="none")

	Pairwise comparisons using t tests with pooled SD 

data:  zliv and distance 

  1      2     
2 0.0014 -     
3 0.0199 0.4336

> pairwise.t.test(zliv, distance, p.adjust="bonferroni")

	Pairwise comparisons using t tests with pooled SD 

data:  zliv and distance 

  1      2     
2 0.0043 -     
3 0.0597 1.0000

P value adjustment method: bonferroni

> pairwise.t.test(zliv, distance, p.adjust="holm")

	Pairwise comparisons using t tests with pooled SD 

data:  zliv and distance 

  1      2     
2 0.0043 -     
3 0.0398 0.4336

P value adjustment method: holm 

> TukeyHSD(anovaModel)
  Tukey multiple comparisons of means
    95% family-wise confidence level

Fit: aov(formula = zliv ~ distance, data = ifri)

$distance
          diff       lwr          upr     p adj
2-1 -0.6572576 -1.132670 -0.181845019 0.0040921
3-1 -0.9757428 -1.956523  0.005036982 0.0514851
3-2 -0.3184852 -1.285339  0.648368976 0.7119695

```
One Sample t-test<br>
We're not using z-score test because we'd need standard deviation, but here we don't know population SD, so we use t distribution, thus doing a one sample t-test to see the confidence interval of population mean.
```
#null hypothesis: population mean mu=0.5
> t.test(zliv, mu=0.5)

	One Sample t-test

data:  zliv
t = -3.5716, df = 79, p-value = 0.0006078
alternative hypothesis: true mean is not equal to 0.5
95 percent confidence interval:
 -0.06850095  0.33838739
sample estimates:
mean of x 
0.1349432 

> t.test(zliv, mu=0)

	One Sample t-test

data:  zliv
t = 1.3203, df = 79, p-value = 0.1906
alternative hypothesis: true mean is not equal to 0
95 percent confidence interval:
 -0.06850095  0.33838739
sample estimates:
mean of x 
0.1349432 
```
Resources

[1] http://www.r-tutor.com/elementary-statistics/simple-linear-regression<br>
[2] tutorial to ANOVA http://www.stat.columbia.edu/~martin/W2024/R3.pdf<br>
[3] http://ww2.coastal.edu/kingw/statistics/R-tutorials/singlesample.html