# Chi-Square Test - Exam Answer Format

## Complete Solution Example

---

**Question:**
A research study was conducted to determine if there is any relationship between hypertension and smoking habits. The contingency table is given below. Test at 5% level of significance.

| Hypertension | No Smoker | Moderate Smoker | Heavy Smoker |
|--------------|-----------|-----------------|--------------|
| Yes | 21 | 36 | 36 |
| No | 48 | 26 | 19 |

---

## Complete Answer Format

### Given:
- Total sample size (N) = 186
- Level of significance (α) = 0.05

### Hypotheses:

**H₀:** Hypertension is independent of smoking habit.
(There is no relationship between hypertension and smoking.)

**H₁:** Hypertension is dependent on smoking habit.
(There is a relationship between hypertension and smoking.)

### Test Statistic Used:
**Chi-Square Test of Independence**

### Calculation (from SPSS Output):
From the Chi-Square Tests table:

| Statistic | Value |
|-----------|-------|
| Pearson Chi-Square (χ²) | 17.432 |
| Degrees of Freedom (df) | 2 |
| p-value (Asymp. Sig. 2-sided) | 0.000 |

**Formula:** df = (Rows - 1) × (Columns - 1) = (2-1) × (3-1) = 2

### Critical Value:
**χ²(0.05, 2) = 5.991** (from Chi-Square table)

### Decision:
Calculated χ² = 17.432
Tabulated χ² = 5.991

**Since 17.432 > 5.991, we REJECT H₀ at 5% level of significance.**

OR using p-value:
**Since p-value (0.000) < 0.05, we REJECT H₀.**

### Conclusion:
At the 5% level of significance, there is sufficient evidence to conclude that **hypertension is dependent on smoking habit**. In other words, the presence or absence of hypertension is significantly associated with smoking habits.

---

## Marks Distribution (Typically):
- ✅ H₀ and H₁ stated clearly: 1-2 marks
- ✅ Test selection and calculation: 2-3 marks
- ✅ Critical value and decision: 1-2 marks
- ✅ Conclusion: 1 mark

**Total: 5-8 marks**

---

## Extra Information to Include (if asked):
- **Cramér's V:** Measure of association strength
- **Effect Size:** If V > 0.3, indicates strong association
- **Observed vs Expected:** Shown in crosstab table

