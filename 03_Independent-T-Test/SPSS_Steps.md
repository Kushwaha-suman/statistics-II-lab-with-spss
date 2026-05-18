# Independent Samples t-Test - SPSS Steps

## Question Example
Compare average marks of male and female students. Is there significant difference?

---

## Step-by-Step Process in SPSS

### Step 1: Open Data File
1. Open **SPSS**
2. Go to: **File → Open → Data**
3. Select **independent_ttest_data.xlsx**
4. Click **OK**

**Data format:**
| Gender | Marks |
|--------|-------|
| 1 (Male) | 65 |
| 1 (Male) | 72 |
| ... | ... |
| 2 (Female) | 58 |
| 2 (Female) | 63 |

---

## Step 2: Run Independent Samples t-Test
1. Go to: **Analyze → Compare Means → Independent-Samples T Test**

---

## Step 3: Assign Variables
- **Test Variable(s):** Move "Marks"
- **Grouping Variable:** Move "Gender"
- Click **Define Groups**
  - Group 1: **1**
  - Group 2: **2**
- Click **Continue**

---

## Step 4: Select Options
- Click **Options** button
- Confidence interval: **95%**
- Click **Continue**

---

## Step 5: Run Test
Click **OK**

---

## Expected Output

**Independent Samples Test Table:**
| | Levene's Test | t-test |
|---|---|---|
| F | Sig. | t | df | Sig. (2-tailed) |
| (value) | (value) | (value) | (value) | (value) |

**Key Decision:**
- If Levene's Sig. > 0.05 → Use "Equal variances assumed"
- If Levene's Sig. < 0.05 → Use "Equal variances not assumed"

---

## Critical Values (Memorize!)
- **α = 0.05, two-tailed:**
  - df = 18: t(0.025, 18) = **2.101**
  - df = 20: t(0.025, 20) = **2.086**

