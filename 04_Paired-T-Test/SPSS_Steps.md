# Paired Samples t-Test - SPSS Steps

## Question Example
Test scores before and after training. Is there significant improvement?

---

## Step-by-Step Process in SPSS

### Step 1: Open Data File
1. Open **SPSS**
2. Go to: **File → Open → Data**
3. Select **paired_ttest_data.xlsx**
4. Click **OK**

**Data format:**
| Before | After |
|--------|-------|
| 45 | 52 |
| 50 | 58 |
| 48 | 55 |
| ... | ... |

---

## Step 2: Run Paired Samples t-Test
1. Go to: **Analyze → Compare Means → Paired-Samples T Test**

---

## Step 3: Assign Variables
- Click **Before** and drag to **Paired Variables** box
- Click **After** and drag to same box
- This creates a pair: **Before - After**
- Click **OK**

---

## Expected Output

**Paired Samples Statistics:**
| | Mean | N | Std. Dev. |
|---|------|---|---------|
| Before | 48.00 | 10 | 3.162 |
| After | 55.00 | 10 | 2.449 |

**Paired Samples Test:**
| Paired Differences | t | df | Sig. (2-tailed) |
|---|---|---|---|
| Mean: 7.00, SD: 2.108 | 10.514 | 9 | 0.000 |

---

## Critical Values
- **α = 0.05, df = 9, two-tailed:** t(0.025, 9) = **2.262**

