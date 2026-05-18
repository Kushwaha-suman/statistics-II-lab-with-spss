# Statistics II Revision Notes - SPSS Practical Exam

## Quick Decision Tree: Which Test to Use?

```
START: Do you have data?
│
├─ TWO CATEGORICAL VARIABLES?
│  └─ YES → CHI-SQUARE TEST
│
├─ ONE CONTINUOUS VARIABLE?
│  ├─ Compare to FIXED VALUE (μ₀)?
│  │  └─ YES → ONE-SAMPLE T-TEST
│  │
│  └─ Compare TWO GROUPS?
│     ├─ DIFFERENT SUBJECTS?
│     │  └─ YES → INDEPENDENT T-TEST
│     │
│     └─ SAME SUBJECTS (Before-After)?
│        └─ YES → PAIRED T-TEST
│
└─ TWO CONTINUOUS VARIABLES?
   ├─ JUST RELATIONSHIP?
   │  └─ YES → CORRELATION
   │
   └─ PREDICT ONE FROM OTHER?
      └─ YES → REGRESSION
```

---

## Test Checklist for Exam

### Chi-Square Test ✓
- [ ] Data entered with Frequency column
- [ ] Data weighted: Data → Weight Cases
- [ ] Run: Analyze → Descriptive Statistics → Crosstabs
- [ ] Selected Chi-square in Statistics
- [ ] Got χ² value, df, p-value
- [ ] Wrote: H₀, H₁, Calculated χ², Critical χ², Decision, Conclusion

### One-Sample t-Test ✓
- [ ] Data in single column (Height)
- [ ] Run: Analyze → Compare Means → One-Sample T Test
- [ ] Entered Test Value (μ₀)
- [ ] Got mean, std dev, t-value, df, p-value
- [ ] Specified: One-tailed OR Two-tailed
- [ ] Wrote: H₀, H₁, Calculated t, Critical t, Decision, Conclusion

### Independent t-Test ✓
- [ ] Two columns: Grouping variable and Outcome variable
- [ ] Run: Analyze → Compare Means → Independent-Samples T Test
- [ ] Defined groups (Group 1 and Group 2)
- [ ] Checked Levene's test (equal variances?)
- [ ] Got t-value, df, p-value
- [ ] Wrote: H₀, H₁, Calculated t, Critical t, Decision, Conclusion

### Paired t-Test ✓
- [ ] Two columns: Before and After
- [ ] Run: Analyze → Compare Means → Paired-Samples T Test
- [ ] Moved both variables as a PAIR
- [ ] Got mean difference, t-value, df, p-value
- [ ] Wrote: H₀, H₁, Calculated t, Critical t, Decision, Conclusion

### Correlation ✓
- [ ] Two continuous variables
- [ ] Run: Analyze → Correlate → Bivariate
- [ ] Selected Pearson, Two-tailed
- [ ] Got r-value and p-value
- [ ] Wrote: H₀, H₁, r-value, Critical r, Decision, Conclusion
- [ ] Interpreted strength: Strong/Moderate/Weak + Positive/Negative

### Regression ✓
- [ ] Dependent variable (Y) and Independent variable (X)
- [ ] Run: Analyze → Regression → Linear
- [ ] Got R², F-value, Coefficients (a, b), p-values
- [ ] Wrote regression equation: Ŷ = a + bX
- [ ] Wrote: H₀, H₁, F-value, Critical F, Decision, Conclusion
- [ ] Interpreted R² and made prediction (if asked)

---

## Answer Writing Template

```
SOLUTION:

Given:
[List all given information: n, α, μ₀, etc.]

Hypotheses:
H₀: [Null hypothesis in words and symbols]
H₁: [Alternative hypothesis in words and symbols]

Test Statistic Used:
[Name of test]

Calculation:
[Key statistics from SPSS output: mean, std dev, t-value, etc.]

Critical Value:
[Look up from table: t(α, df), χ²(α, df), etc.]

Decision:
Calculated value = ___
Tabulated value = ___
Since ___ > ___, we REJECT/FAIL TO REJECT H₀

Conclusion:
[Write 1-2 sentences about what the result means]
```

---

## Common Exam Mistakes to Avoid ❌

1. **Forgetting to weight cases in Chi-Square** → No data or wrong result
2. **Not specifying one-tailed vs two-tailed** → Wrong critical value
3. **Using two-tailed p-value for one-tailed test** → Dividing p-value by 2
4. **Comparing absolute value wrongly** → Using negative values
5. **Wrong hypothesis** → H₀ should have equality (=, ≤, or ≥)
6. **Not checking Levene's test** → Using wrong row in t-test output
7. **Forgetting standard error in formulas** → Wrong denominator
8. **Not defining groups in independent t-test** → SPSS error
9. **Pairing wrong variables in paired t-test** → Wrong result
10. **Confusing correlation with regression** → Different tests for different purposes

---

## Exam Time Management

**Total Exam Time:** Usually 2-3 hours

### Suggested Time Allocation:
- **Chi-Square:** 30 minutes (entry + weighting + test + writing)
- **One-Sample t:** 25 minutes
- **Independent t:** 30 minutes
- **Paired t:** 25 minutes
- **Correlation:** 20 minutes
- **Regression:** 30 minutes
- **Buffer/Review:** 10-15 minutes

**Tip:** Do the easiest test first to build confidence!

---

## Interpretation Guidelines

### For Correlation (r) values:
- |r| > 0.9 → Very strong
- 0.7 < |r| ≤ 0.9 → Strong
- 0.4 < |r| ≤ 0.7 → Moderate
- 0.1 < |r| ≤ 0.4 → Weak
- |r| ≤ 0.1 → No correlation

### For p-values:
- p < 0.001 → Highly significant
- 0.001 ≤ p < 0.05 → Significant
- p ≥ 0.05 → Not significant

### For R² in regression:
- R² > 0.7 → Model fits well
- 0.4 < R² ≤ 0.7 → Model fits moderately
- R² ≤ 0.4 → Model fits poorly

---

## Last Minute Tips 💪

1. **Practice each test 5 times** before exam
2. **Memorize critical values** (especially t, χ², and r)
3. **Write neatly** - Teachers appreciate clear handwriting
4. **Show all work** - Partial credit is better than no credit
5. **Take screenshots** of SPSS output
6. **Double-check data entry** - Wrong data = Wrong answer
7. **State assumptions** if asked (e.g., "Assuming normality of data")
8. **Always write conclusion** - This earns easy marks!

---

## Good Luck! 🚀

Remember: 
- **SPSS does the math** - You write the interpretation
- **Logic and reasoning** matter more than calculations
- **Confidence comes from practice** - Do the practice questions!

You've got this! 💪

