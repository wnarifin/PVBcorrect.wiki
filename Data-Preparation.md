For all functions in PVBcorrect, all categorical variables must be recoded in 1/0 format, while numerical variables remain as they are.

Examples:

**1. Binary variable**

Yes/No -> 1/0

1/2 -> 1/0 (important outcome = 1)

**2. Categorical variable with more two categories**

This follows the principle for dummy variable, for _k_ categories -> _k_ - 1 binary variables

Mild/Moderate/Severe -> Moderate = 1/0, Severe = 1/0, where Mild is the baseline

**3. Numerical variable**

Keep the scale as it is.

You may also have a look at three data sets provided with the package.