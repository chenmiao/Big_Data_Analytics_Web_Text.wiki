We still use the Duncan data
```python
> Duncan <- read.table('http://socserv.socsci.mcmaster.ca/jfox/Courses/UCLA/Duncan.txt', header=TRUE)
> attach(Duncan)
> head(Duncan)
```
need to exclude the type variable because it's categorical
```python
> pca <- princomp(Duncan[-1])
> summary(pca)
Importance of components:
                           Comp.1      Comp.2     Comp.3
Standard deviation     46.1414273 13.97282935 9.81806510
Proportion of Variance  0.8795231  0.08065548 0.03982144
Cumulative Proportion   0.8795231  0.96017856 1.00000000
```
examine PCA components<br>
loadings is the matrix of variable loadings (i.e., a matrix whose columns contain the eigenvectors)
```python
> pca $ loadings

Loadings:
          Comp.1 Comp.2 Comp.3
income    -0.466  0.686 -0.559
education -0.595 -0.710 -0.376
prestige  -0.655  0.158  0.739

               Comp.1 Comp.2 Comp.3
SS loadings     1.000  1.000  1.000
Proportion Var  0.333  0.333  0.333
Cumulative Var  0.333  0.667  1.000
```
PCA scores on each instance
```
> pca$scores

                        Comp.1      Comp.2      Comp.3
accountant         -51.7512193  -4.5391660   1.5302284
pilot              -51.1129652   9.5816546   0.4370419
architect          -66.6159635   1.3769200  -2.0807695
author             -46.9414485 -13.1280786  -0.4937986
chemist            -57.9224949  -1.9062011   6.3242719
```