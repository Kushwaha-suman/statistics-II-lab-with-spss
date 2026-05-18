# Linear Regression Analysis - SPSS Steps

## Question Example
Predict Exam Marks from Study Hours (Simple Linear Regression)

---

## Step-by-Step Process in SPSS

### Step 1: Open Data File
1. Open **SPSS**
2. Go to: **File → Open → Data**
3. Select **regression_data.xlsx**
4. Click **OK**

**Data format:**
| Study_Hours | Marks |
|-------------|-------|
| 2 | 45 |
| 3 | 52 |
| 4 | 58 |
| ... | ... |

---

## Step 2: Run Regression Analysis
1. Go to: **Analyze → Regression → Linear**

---

## Step 3: Assign Variables
- **Dependent Variable:** Marks
- **Independent Variable(s):** Study_Hours

---

## Step 4: Select Statistics
Click **Statistics** button:
- ✅ **Estimates** (shows regression coefficients)
- ✅ **Model fit** (shows R square)
- ✅ **R squared change**
- Click **Continue**

---

## Step 5: Select Plots
Click **Plots** button:
- **X-axis:** *ZPRED
- **Y-axis:** *ZRESID
- Click **Continue**

---

## Step 6: Run Analysis
Click **OK**

---

## Expected Output

**Model Summary:**
| R | R Square | Adjusted R Square | Std. Error |
|---|----------|-------------------|-----------|
| 0.920 | 0.846 | 0.823 | 2.345 |

**ANOVA:**
| | Sum of Squares | df | F | Sig. |
|---|---|---|---|---|
| Regression | 456.78 | 1 | 82.45 | 0.001 |
| Residual | 44.22 | 8 | | |
| Total | 501.00 | 9 | | |

**Coefficients:**
| | B | Std. Error | t | Sig. |
|---|---|---|---|---|
| (Constant) | 28.50 | 2.34 | 12.18 | 0.000 |
| Study_Hours | 7.30 | 0.81 | 9.07 | 0.001 |

**Regression Equation:**
Marks = 28.50 + 7.30 × Study_Hours

