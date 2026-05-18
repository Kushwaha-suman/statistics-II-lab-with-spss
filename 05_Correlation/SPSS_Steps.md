# Correlation Analysis - SPSS Steps

## Question Example
Relationship between Study Hours and Exam Marks (Pearson Correlation)

---

## Step-by-Step Process in SPSS

### Step 1: Open Data File
1. Open **SPSS**
2. Go to: **File → Open → Data**
3. Select **correlation_data.xlsx**
4. Click **OK**

**Data format:**
| Study_Hours | Marks |
|-------------|-------|
| 2 | 45 |
| 3 | 52 |
| 4 | 58 |
| 5 | 65 |
| ... | ... |

---

## Step 2: Run Correlation
1. Go to: **Analyze → Correlate → Bivariate**

---

## Step 3: Assign Variables
- Move **Study_Hours** and **Marks** to Variables box
- ✅ Check **Pearson** (default)
- ✅ Check **Two-tailed** (default)
- ✅ Check **Flag significant correlations**
- Click **OK**

---

## Expected Output

**Correlations Table:**
| | Study_Hours | Marks |
|---|---|---|
| Study_Hours | 1.000 | 0.920** |
| Marks | 0.920** | 1.000 |
| Sig. (2-tailed) | | 0.001 |
| N | 10 | 10 |

**Interpretation:**
- r = 0.920 (strong positive correlation)
- p-value = 0.001 < 0.05 (Significant)

---

## Correlation Strength Scale
- |r| = 0.0 - 0.3 → Weak
- |r| = 0.3 - 0.7 → Moderate
- |r| = 0.7 - 1.0 → Strong

---

## Critical Values (Pearson r, α = 0.05, two-tailed)
- n = 10: r = 0.632
- n = 15: r = 0.514
- n = 20: r = 0.444

