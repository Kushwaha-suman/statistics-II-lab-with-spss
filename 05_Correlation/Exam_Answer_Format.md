# Correlation Analysis - Exam Answer Format

## Complete Solution Example

---

**Question:**
Data on study hours and exam marks of 10 students are given. Find the correlation coefficient and test whether there is significant relationship between study hours and marks at 5% significance level.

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
- Level of significance (α) = 0.05
- Variables: Study Hours (X), Marks (Y)

### Hypotheses:

**H₀:** ρ = 0
(There is no correlation between study hours and marks)

**H₁:** ρ ≠ 0
(There is correlation between study hours and marks)

### Test Statistic Used:
**Pearson Correlation Coefficient (r)**

### Calculation (from SPSS Output):

**Correlation Result:**
- **Pearson r = 0.920**
- p-value = 0.001
- n = 10

### Critical Value:
**r(0.05, 8) for two-tailed test = 0.632** (from correlation table)

(df = n - 2 = 10 - 2 = 8)

### Decision:
Calculated r = 0.920
Tabulated r = 0.632

**Since |0.920| > 0.632, we REJECT H₀ at 5% level of significance.**

OR using p-value:
**Since p-value (0.001) < 0.05, we REJECT H₀.**

### Interpretation:
- **Correlation strength:** Strong positive correlation
- **Direction:** Positive (as study hours increase, marks increase)
- **Magnitude:** 0.92 indicates very strong relationship

### Conclusion:
There is **significant strong positive correlation** between study hours and exam marks at 5% level of significance. Students who study more hours tend to score higher marks.

---

## Coefficient of Determination (Optional):
**R² = r² = (0.920)² = 0.8464 = 84.64%**

Interpretation: 84.64% of variation in marks is explained by study hours.

---

## Marks Distribution (Typically):
- ✅ Hypotheses: 1 mark
- ✅ Calculation of r: 2-3 marks
- ✅ Critical value and decision: 1-2 marks
- ✅ Interpretation and conclusion: 1-2 marks

**Total: 5-8 marks**

---

## Interpretation Guidelines:
| r value | Strength | Direction |
|---------|----------|-----------|
| +0.90 to +1.00 | Very Strong | Positive |
| +0.70 to +0.89 | Strong | Positive |
| +0.40 to +0.69 | Moderate | Positive |
| +0.10 to +0.39 | Weak | Positive |
| 0.00 | None | None |
| -0.10 to -0.39 | Weak | Negative |
| -0.40 to -0.69 | Moderate | Negative |
| -0.70 to -0.89 | Strong | Negative |
| -0.90 to -1.00 | Very Strong | Negative |

