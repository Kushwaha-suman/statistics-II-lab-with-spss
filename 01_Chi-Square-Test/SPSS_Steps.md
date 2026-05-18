# Chi-Square Test of Independence - SPSS Steps

## Question Example
Relationship between Hypertension and Smoking Habits

---

## Step-by-Step Process in SPSS

### Step 1: Open Data File
1. Open **SPSS**
2. Go to: **File → Open → Data**
3. Select **chi_square_data.xlsx**
4. Click **OK**

**Data inside:**
| Hypertension | Smoking | Frequency |
|--------------|---------|-----------|
| 1 (Yes) | 1 (No) | 21 |
| 1 (Yes) | 2 (Moderate) | 36 |
| 1 (Yes) | 3 (Heavy) | 36 |
| 2 (No) | 1 (No) | 48 |
| 2 (No) | 2 (Moderate) | 26 |
| 2 (No) | 3 (Heavy) | 19 |

---

### Step 2: Weight the Cases (VERY IMPORTANT)
1. Go to: **Data → Weight Cases**
2. Select **"Weight cases by"**
3. Move **Frequency** to the weight box
4. Click **OK**
5. You will see **"Weight on"** at bottom left ✅

---

### Step 3: Run Chi-Square Test
1. Go to: **Analyze → Descriptive Statistics → Crosstabs**

---

### Step 4: Assign Variables
In the Crosstabs dialog:
- **Row(s):** Move "Hypertension"
- **Column(s):** Move "Smoking"
- Click **Statistics** button

---

### Step 5: Select Statistics
- ✅ Check **Chi-square**
- ✅ Check **Phi and Cramer's V** (optional but recommended)
- Click **Continue**

---

### Step 6: Select Display Options
Click **Cells** button:
- Under **Counts:** Check ✅ Observed, ✅ Expected
- Under **Percentages:** Check ✅ Row, ✅ Column, ✅ Total
- Click **Continue**

---

### Step 7: Run the Test
Click **OK**

---

## Expected Output

**Crosstabulation Table** (shows Observed and Expected counts)

**Chi-Square Tests Table:**
| | Value | df | Asymp. Sig. |
|---------|-------|----|----|
| Pearson Chi-Square | 17.432 | 2 | 0.000 |

---

## Critical Values (Memorize These!)
- **α = 0.05, df = 2:** χ²(0.05, 2) = **5.991**
- **α = 0.01, df = 2:** χ²(0.01, 2) = **9.210**

---

## What You Will Write in Exam
See **Exam_Answer_Format.md** in this folder
