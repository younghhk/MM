[![Back to Hub](https://img.shields.io/badge/⬅️%20Back%20to%20Hub-2962FF?style=for-the-badge)](https://github.com/younghhk/NCI)

# 📘 Linear Mixed Models (LMM/GLMM) vs Generalized Estimating Equations (GEE)



Longitudinal and clustered epidemiologic data often contain repeated measurements within individuals, clinics, schools, or communities. Two major tools are used to handle these correlations:

* **Linear or generalized linear mixed models (LMM/GLMM)**
* **Generalized estimating equations (GEE)**

These approaches solve similar problems but answer *different scientific questions* and rely on *different statistical assumptions*. 

---

# Why These Models Matter

Examples of data settings:

* patients followed over time
* biomarker or dietary assessments across multiple visits
* school- or clinic-based interventions
* individuals within neighborhoods or families

Both LMM/GLMM and GEE account for within-cluster correlation, but they do so in different ways and yield different interpretations.

---

# Linear Mixed Models (LMM/GLMM)

### Key Idea

Mixed models introduce **random effects** to capture variation between clusters (subjects, clinics, etc.). These random effects *automatically induce* correlation among repeated observations.

Example random-intercept model:

$$
Y_{ij} = \beta_0 + b_j + \beta_1 X_{ij} + \epsilon_{ij}
$$

* $b_j$: cluster-level random intercept
* $\epsilon_{ij}$: residual error

Because all observations in cluster ($j$) share the same ($b_j$), the outcomes are correlated within that cluster.
This correlation is **implied** by the random-effects structure — you do not specify AR(1), CS, or other correlation matrices.

###  What Mixed Models Estimate

**Cluster-specific (subject-specific) effects**

Interpretation example:

> A one-unit increase in exposure changes the outcome **for the same individual or cluster**, adjusting for their average level.

This is often a *within-person* interpretation.

###  When to Use LMM/GLMM

Choose LMM/GLMM when:

* interest is in **individual-level** or **cluster-specific** effects
* you want to model differences between individuals or clusters
* irregular or unbalanced measurement times occur
* missing outcome data are present and MAR is reasonable
* you need individual-level prediction or random-effect estimation

###  Strengths

* handles missing outcomes under MAR (likelihood-based)
* flexible for complex correlation structures
* can include random slopes, nested or crossed effects
* supports prediction for individuals or clusters

###  Limitations

* interpretation differs from population-average effects
* model fit assumptions matter (distribution of random effects)
* more computationally intensive

---

#  Generalized Estimating Equations (GEE)

###  Key Idea

GEE models the **marginal (population-average)** relationship between predictors and outcomes.
It specifies a **working correlation matrix**, such as:

* independence
* exchangeable
* AR(1)
* unstructured

Even if the working correlation is wrong, the **sandwich estimator** yields robust standard errors *if the number of clusters is sufficiently large*.

###  What GEE Estimates

**Population-average (marginal) effects**

Interpretation example:

> A one-unit increase in exposure changes the average outcome in the population.

This is often the target for public health and policy.

###  When to Use GEE

Choose GEE when:

* interest is in **population-average** effects
* cluster-specific interpretation is not needed
* there are many clusters (e.g., 50+ schools or clinics)
* robust inference is acceptable
* you do not need random-effect predictions

###  Strengths

* direct population-average interpretation
* robust to correlation misspecification
* simpler computation than GLMM in some settings

###  Limitations

* requires a **large number of clusters** for valid standard errors

* standard GEE assumes missingness is **MCAR** for unbiased estimates
* not likelihood-based (no AIC/BIC; no prediction of random effects)
* can perform poorly in cluster-randomized trials with few clusters


---

#  Example Code (R)

### LMM / GLMM (lme4)

```r
library(lme4)
fit_lmm <- lmer(Y ~ X + time + (1 | id), data = dat)
summary(fit_lmm)
```

### GEE (geepack)

```r
library(geepack)
fit_gee <- geeglm(Y ~ X + time, id = id, data = dat,
                  corstr = "exchangeable")
summary(fit_gee)
```

---

# 📚 References 


* **Fitzmaurice GM, Laird NM, Ware JH.** *Applied Longitudinal Analysis.* 2nd ed. Wiley; 2011.
* **Verbeke G, Molenberghs G.** *Linear Mixed Models for Longitudinal Data.* Springer; 2000.
* **Liang KY, Zeger SL.** Longitudinal Data Analysis Using Generalized Linear Models. *Biometrika.* 1986;73:13–22.
* **Zeger SL, Liang KY, Albert PS.** Models for Longitudinal Data Using GEE. *Biometrics.* 1988;44:1049–1060.
* **Hubbard AE, Ahern J, Fleischer NL, et al.** To GEE or not to GEE. *Epidemiology.* 2010;21(4):467–474.


