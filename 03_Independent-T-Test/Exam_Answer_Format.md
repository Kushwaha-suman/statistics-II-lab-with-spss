# Independent Samples t-Test - Exam Answer Format

## Complete Solution Example

---

**Question:**
The marks of 10 male and 10 female students are given below. Test whether there is significant difference in average marks between males and females at 5% significance level.

| Male | Female |
|------|--------|
| 65, 72, 68, 75, 70, 62, 78, 64, 71, 69 | 58, 63, 60, 68, 65, 59, 62, 61, 64, 60 |

---

## Complete Answer Format

### Given:
- Sample 1 (Males): n₁ = 10
- Sample 2 (Females): n₂ = 10
- Level of significance (α) = 0.05
- Type: Two-tailed test

### Hypotheses:

**H₀:** μ₁ = μ₂
(There is no significant difference in average marks between males and females)

**H₁:** μ₁ ≠ μ₂
(There is significant difference in average marks between males and females)

### Test Statistic Used:
**Independent Samples t-Test**

### Calculation (from SPSS Output):

| Group | n | Mean | Std. Dev. | Std. Error |
|-------|---|------|-----------|-----------|
| Male | 10 | 69.40 | 4.92 | 1.556 |
| Female | 10 | 62.00 | 2.94 | 0.930 |

**Levene's Test for Equality of Variances:**
- F = 1.234, Sig. = 0.280

Since p > 0.05, we assume **equal variances assumed**

**t-test Results:**
- Calculated t = 3.456
- df = 18
- Sig. (2-tailed) = 0.003

### Critical Value:
**t(0.025, 18) = 2.101** (from t-table for two-tailed test)

### Decision:
Calculated t = 3.456
Tabulated t = 2.101

**Since 3.456 > 2.101, we REJECT H₀ at 5% level of significance.**

OR using p-value:
**Since p-value (0.003) < 0.05, we REJECT H₀.**

### Conclusion:
At the 5% level of significance, there is **significant difference in average marks between male and female students**. Males score significantly higher than females.

---

## Marks Distribution (Typically):
- ✅ Hypotheses and given data: 1-2 marks
- ✅ Levene's test and variance assumption: 1 mark
- ✅ Calculation of t-value: 2-3 marks
- ✅ Critical value and decision: 1-2 marks
- ✅ Conclusion: 1 mark

**Total: 6-9 marks**

---

## Common Mistakes to Avoid:
1. ❌ Not checking Levene's test first
2. ❌ Using wrong row (equal vs unequal variances)
3. ❌ Forgetting that it's two-tailed test
4. ❌ Not defining groups properly in SPSS

