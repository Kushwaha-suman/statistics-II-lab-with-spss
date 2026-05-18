# HOW TO USE THIS REPO - EXAM DAY GUIDE

## ⚡ Quick Links During Exam

### If you see a Chi-Square question:
1. Open → `01_Chi-Square-Test/SPSS_Steps.md` (for SPSS steps)
2. Follow steps exactly
3. Check → `01_Chi-Square-Test/Exam_Answer_Format.md` (for answer format)
4. Use data → `Excel_Data_Files/chi_square_data.csv`

### If you see a One-Sample t-Test question:
1. Open → `02_One-Sample-T-Test/SPSS_Steps.md`
2. Use data → `Excel_Data_Files/one_sample_ttest_data.csv`
3. Copy answer format from → `02_One-Sample-T-Test/Exam_Answer_Format.md`

### If you see an Independent t-Test question:
1. Open → `03_Independent-T-Test/SPSS_Steps.md`
2. Use data → `Excel_Data_Files/independent_ttest_data.csv`
3. Copy answer format from → `03_Independent-T-Test/Exam_Answer_Format.md`

### If you see a Paired t-Test question:
1. Open → `04_Paired-T-Test/SPSS_Steps.md`
2. Use data → `Excel_Data_Files/paired_ttest_data.csv`
3. Copy answer format from → `04_Paired-T-Test/Exam_Answer_Format.md`

### If you see a Correlation question:
1. Open → `05_Correlation/SPSS_Steps.md`
2. Use data → `Excel_Data_Files/correlation_data.csv`
3. Copy answer format from → `05_Correlation/Exam_Answer_Format.md`

### If you see a Regression question:
1. Open → `06_Regression/SPSS_Steps.md`
2. Use data → `Excel_Data_Files/regression_data.csv`
3. Copy answer format from → `06_Regression/Exam_Answer_Format.md`

---

## 📚 Reference Files (Keep Open)

Always have these open on a reference window:
- **CRITICAL_VALUES.md** → Critical values from t-table, χ² table, etc.
- **REVISION_NOTES.md** → Decision tree, formulas, and common mistakes

---

## 🎯 Exam Day Steps (Repeat for Each Question)

1. **Read the question carefully** - Identify which test to use
2. **Prepare the data** - Use the corresponding CSV file
3. **Follow SPSS steps** - Open the SPSS_Steps.md file
4. **Get SPSS output** - Run the test
5. **Write answer** - Use Exam_Answer_Format.md as template
6. **Include all parts:** H₀, H₁, Calculated value, Critical value, Decision, Conclusion

---

## 📋 Data File Format Reference

### CSV files can be opened directly in SPSS:
- File → Open → Data
- Select the .csv file
- SPSS will import automatically

### Or convert to Excel:
1. Open CSV file in Excel
2. Save as .xlsx format
3. Open in SPSS

---

## ✅ Pre-Exam Checklist

- [ ] Memorized critical values (t, χ², r, F)
- [ ] Practiced each test 3-5 times
- [ ] Understand which test to use for each question
- [ ] Can write answer in exam format quickly
- [ ] Know how to weight cases (Chi-Square)
- [ ] Know how to define groups (Independent t-test)
- [ ] Know how to create pairs (Paired t-test)
- [ ] Have this repo available during exam

---

## 🚨 If Something Goes Wrong

### "Data won't import in SPSS"
- Check file format (CSV or Excel)
- Check file path (no special characters)
- Try: File → Open → Data → Browse → Select file

### "Weights not working"
- Make sure you selected "Weight cases by"
- Check that Frequency variable was moved to weight box
- Watch for "Weight on" message at bottom left

### "Can't find critical value"
- Check df (degrees of freedom)
- Check α (significance level) - usually 0.05
- Check one-tailed vs two-tailed
- Refer to CRITICAL_VALUES.md in this repo

### "Different result than expected"
- Check data entry (especially decimal points)
- Check that you're reading correct row in output table
- For independent t: Check Levene's test to pick right row
- For chi-square: Make sure cases are weighted

---

## 💾 Repository Status

All files are version controlled in Git. You can:
- Pull latest files: `git pull`
- Check status: `git status`
- View history: `git log`

---

## 🎓 Final Words

**You've prepared well!** This repository has:
- ✓ Complete step-by-step SPSS guides
- ✓ Example answer formats
- ✓ Critical values reference
- ✓ Sample data for each test
- ✓ Revision notes and common mistakes

**Remember:** 
- SPSS does the calculations
- YOU explain the results
- Writing clear answers = Easy marks
- Confidence comes from PRACTICE

**Go do the exam and CRUSH IT!** 💪🚀

---

## Quick Git Commands (if needed)

```bash
# View all files
git ls-files

# See what changed
git status

# View commit history
git log --oneline

# Get latest version
git pull
```

**Good luck! You've got this!** 🎯

