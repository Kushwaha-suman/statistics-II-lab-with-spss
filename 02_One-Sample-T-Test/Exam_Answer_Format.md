# One-Sample t-Test - Exam Answer Format

## Complete Solution Example

---

**Question:**
The heights of 10 males of a given locality are found to be 70, 67, 62, 68, 61, 68, 70, 64, 64, 66 inches. It is reasonable to believe that the average height is greater than 64 inches. Test at 5% significance level.

---

## Complete Answer Format

### Given:
- Sample size (n) = 10
- Hypothesized population mean (μ₀) = 64 inches
- Level of significance (α) = 0.05
- Type: One-tailed test (right-tailed)

### Hypotheses:

**H₀:** μ = 64 inches
(The average height of males equals 64 inches)

**H₁:** μ > 64 inches
(The average height of males is greater than 64 inches)

### Test Statistic Used:
**One-Sample t-Test**

### Calculation (from SPSS Output):
Sample mean (x̄) = 66.00 inches
Sample standard deviation (s) = 3.162 inches
Standard error = 1.000

Calculated t-value = 2.000
Degrees of freedom = n - 1 = 9

### Critical Value:
**t(0.05, 9) for one-tailed test = 1.833** (from t-table)

### Decision:
Calculated t = 2.000
Tabulated t = 1.833

**Since 2.000 > 1.833, we REJECT H₀ at 5% level of significance.**

OR using p-value:
From SPSS, p-value (two-tailed) = 0.076
For one-tailed: p-value = 0.076 ÷ 2 = 0.038
**Since 0.038 < 0.05, we REJECT H₀.**

### Conclusion:
At the 5% level of significance, we conclude that **the average height of males is significantly greater than 64 inches**. It is reasonable to believe that the average height of the population is greater than 64 inches.

---

## Calculation Method (if shown manually):

**t = (x̄ - μ₀) / (s / √n)**

t = (66.00 - 64) / (3.162 / √10)
t = 2.00 / 1.000
t = 2.000

---

## Marks Distribution (Typically):
- ✅ Given data and hypotheses: 1-2 marks
- ✅ Test selection and calculations: 2-3 marks
- ✅ Critical value and decision: 1-2 marks
- ✅ Conclusion: 1 mark

**Total: 5-8 marks**

---

## Common Mistakes to Avoid:
1. ❌ Forgetting to specify one-tailed or two-tailed
2. ❌ Using wrong critical value (two-tailed instead of one-tailed)
3. ❌ Not dividing p-value by 2 for one-tailed test
4. ❌ Comparing with sample mean instead of hypothesized mean

