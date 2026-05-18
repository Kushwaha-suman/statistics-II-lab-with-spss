# Paired Samples t-Test - Exam Answer Format

## Complete Solution Example

---

**Question:**
The following are the test scores of 10 students before and after training. Test whether the training has been effective at 5% significance level.

| Student | Before | After |
|---------|--------|-------|
| 1 | 45 | 52 |
| 2 | 50 | 58 |
| 3 | 48 | 55 |
| 4 | 42 | 50 |
| 5 | 46 | 54 |
| 6 | 49 | 56 |
| 7 | 51 | 59 |
| 8 | 47 | 53 |
| 9 | 44 | 52 |
| 10 | 52 | 60 |

---

## Complete Answer Format

### Given:
- Paired samples: n = 10 (same students, before and after)
- Level of significance (α) = 0.05
- Type: One-tailed test (right-tailed) OR two-tailed

### Hypotheses:

**H₀:** μₐ = 0
(Training has no significant effect; mean difference is zero)

**H₁:** μₐ > 0
(Training has significant positive effect; mean difference > 0)

### Test Statistic Used:
**Paired Samples t-Test**

### Calculation (from SPSS Output):

**Paired Samples Statistics:**
| | Mean | N | Std. Dev. |
|---|------|---|---------|
| Before | 47.40 | 10 | 3.20 |
| After | 54.90 | 10 | 3.31 |

**Paired Differences:**
- Mean difference (d̄) = 7.50
- Standard deviation of differences (sₐ) = 2.37
- Standard error = 0.75

**t-test Results:**
- Calculated t = 10.00
- df = 9
- Sig. (2-tailed) = 0.000

### Critical Value:
**t(0.05, 9) one-tailed = 1.833** (from t-table)

OR **t(0.025, 9) two-tailed = 2.262**

### Decision:
Calculated t = 10.00
Tabulated t = 1.833 (one-tailed)

**Since 10.00 > 1.833, we REJECT H₀ at 5% level of significance.**

OR using p-value:
**Since p-value (0.000) < 0.05, we REJECT H₀.**

### Conclusion:
At the 5% level of significance, **the training has been effective**. There is significant improvement in test scores after the training. Students scored significantly higher after training.

---

## Marks Distribution (Typically):
- ✅ Hypotheses and given data: 1-2 marks
- ✅ Difference calculation: 1-2 marks
- ✅ t-value calculation: 2-3 marks
- ✅ Critical value and decision: 1-2 marks
- ✅ Conclusion: 1 mark

**Total: 6-9 marks**

---

## Key Difference from Independent t-test:
- **Independent t-test:** Compare TWO DIFFERENT groups
- **Paired t-test:** Same group measured TWICE (before-after)

