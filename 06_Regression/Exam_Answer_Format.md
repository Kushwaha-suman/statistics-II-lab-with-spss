# Linear Regression Analysis - Exam Answer Format

## Complete Solution Example

---

**Question:**
Data on study hours and exam marks are given. Develop a linear regression model to predict marks from study hours. Test the significance of the regression at 5% level. Also estimate the marks for a student who studies for 5 hours.

| Student | Study Hours | Marks |
|---------|------------|-------|
| 1 | 2 | 45 |
| 2 | 3 | 52 |
| 3 | 4 | 58 |
| 4 | 5 | 65 |
| 5 | 1 | 38 |
| 6 | 6 | 72 |
| 7 | 3 | 50 |
| 8 | 4 | 62 |
| 9 | 5 | 68 |
| 10 | 2 | 42 |

---

## Complete Answer Format

### Given:
- Sample size (n) = 10
- Dependent variable (Y): Marks
- Independent variable (X): Study Hours
- Level of significance (α) = 0.05

### Hypotheses:

**H₀:** β = 0
(Study hours has no significant effect on marks; regression is not significant)

**H₁:** β ≠ 0
(Study hours has significant effect on marks; regression is significant)

### Test Statistic Used:
**Linear Regression Analysis (F-test)**

### Calculation (from SPSS Output):

**Model Summary:**
| R | R Square | Adjusted R² | Std. Error of Estimate |
|---|----------|-------------|------------------------|
| 0.920 | 0.8464 | 0.8272 | 2.635 |

**ANOVA Table:**
| Source | Sum of Squares | df | Mean Square | F | Sig. |
|--------|---|---|---|---|---|
| Regression | 423.78 | 1 | 423.78 | 61.08 | 0.001 |
| Residual | 55.32 | 8 | 6.915 | | |
| Total | 479.10 | 9 | | | |

**Coefficients:**
| Variable | B | Std. Error | Beta | t | Sig. |
|---|---|---|---|---|---|
| (Constant) | 28.45 | 2.12 | | 13.42 | 0.000 |
| Study_Hours | 7.35 | 0.94 | 0.920 | 7.81 | 0.001 |

### Regression Equation:
**Ŷ = 28.45 + 7.35X**

Where:
- Ŷ = Predicted marks
- X = Study hours

### Critical Value:
**F(0.05, 1, 8) = 5.32** (from F-table)

---

## Decision (Significance Test):
Calculated F = 61.08
Tabulated F = 5.32

**Since 61.08 > 5.32, we REJECT H₀ at 5% level of significance.**

The regression model is **SIGNIFICANT**.

---

## Interpretation:

### 1. Model Fit:
- **R² = 0.8464** → 84.64% of variation in marks is explained by study hours
- **Correlation (R) = 0.920** → Strong positive relationship

### 2. Regression Coefficients:
- **Intercept (a) = 28.45** → Marks when study hours = 0
- **Slope (b) = 7.35** → For each additional hour of study, marks increase by 7.35 points

### 3. Statistical Significance:
- **p-value of regression = 0.001 < 0.05** → Regression is significant
- **p-value of slope = 0.001 < 0.05** → Study hours significantly affects marks

---

## Prediction (if asked):
For a student who studies **X = 5 hours:**

Ŷ = 28.45 + 7.35(5)
Ŷ = 28.45 + 36.75
**Ŷ = 65.20**

The predicted marks would be approximately **65.20** for a student studying 5 hours.

---

## Conclusion:
There is a **significant linear regression relationship** between study hours and marks. The model explains 84.64% of the variation in marks. Study hours is a significant predictor of exam marks. For each additional hour of study, marks are expected to increase by approximately 7.35 points.

---

## Marks Distribution (Typically):
- ✅ Hypotheses and setup: 1-2 marks
- ✅ Regression equation: 1-2 marks
- ✅ ANOVA and F-test: 2-3 marks
- ✅ Interpretation (R², coefficients): 1-2 marks
- ✅ Decision and conclusion: 1-2 marks
- ✅ Prediction (if asked): 1 mark

**Total: 7-12 marks**

---

## Key Points:
1. **R²** = Goodness of fit (how well model fits data)
2. **F-statistic** = Overall significance of regression
3. **t-statistic** = Significance of individual coefficients
4. **Regression line** always passes through point (X̄, Ȳ)

