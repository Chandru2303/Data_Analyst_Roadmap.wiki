# 📌 1.2 Mathematics & Statistics for Data Analysis

## 🔹 1.2.1 Basic Algebra & Probability

### 📌 Basic Algebra

Algebra is essential for handling data transformations, formulas, and equations in analytics.

**Key Topics in Algebra for Data Analysis:**

- **Variables**: Represent unknown values (e.g., x, y).
- **Equations**: Relationships between variables (e.g., y = mx + b).
- **Functions**: Help model business problems (e.g., sales forecasting).

#### 🔹 Example:
A company tracks its monthly revenue using the equation:

\[
\text{Revenue} = 500 \times \text{Customers} + 2000
\]

If they have 100 customers, the revenue is:

\[
\text{Revenue} = 500(100) + 2000 = 52,000
\]

---

### 📌 Basic Probability

Probability measures how likely an event is to occur.

1. **Probability Formula:**
\[
P(A) = \frac{\text{Number of Favorable Outcomes}}{\text{Total Number of Outcomes}}
\]

#### 🔹 Example:
If you roll a fair die, the probability of rolling a 4 is:

\[
P(4) = \frac{1}{6} \approx 0.1667 \, (16.67\%)
\]

2. **Conditional Probability**:
The probability of event A occurring given that B has already occurred:

\[
P(A|B) = \frac{P(A \cap B)}{P(B)}
\]

#### 🔹 Example:
A company finds that 70% of customers buy a product, and 40% of them return for another purchase. The probability that a random customer makes a second purchase is:

\[
P(B|A) = \frac{P(A \cap B)}{P(A)} = \frac{0.40}{0.70} = 0.57
\]

So, 57% of buying customers return.

3. **Bayes’ Theorem (Used in Data Science & Machine Learning):**

\[
P(A|B) = \frac{P(B|A)P(A)}{P(B)}
\]

---

## 🔹 1.2.2 Descriptive Statistics

Descriptive statistics summarize and describe key features of a dataset.

### 📌 Measures of Central Tendency (Mean, Median, Mode)

| Measure           | Definition                                     | Formula                                        |
| ----------------- | ---------------------------------------------- | ---------------------------------------------- |
| **Mean (Average)**| Sum of values divided by count                 | \(\bar{x} = \frac{\sum x_i}{n}\)               |
| **Median**        | Middle value in sorted data                    | If n is odd, median = middle value. If n is even, median = average of two middle values |
| **Mode**          | Most frequently occurring value                | N/A                                            |

#### 🔹 Example:
Dataset: 5, 8, 12, 12, 15, 18, 20

- **Mean**: \(\frac{5+8+12+12+15+18+20}{7} = 12.85\)
- **Median**: 12
- **Mode**: 12

---

### 📌 Measures of Dispersion (Variance & Standard Deviation)

Dispersion shows how spread out the data is.

| Measure               | Definition                    | Formula                                  |
| --------------------- | ----------------------------- | ---------------------------------------- |
| **Variance (\(\sigma^2\))**   | Measures data spread            | \(\sigma^2 = \frac{\sum (x_i - \bar{x})^2}{n}\) |
| **Standard Deviation (\(\sigma\))** | Square root of variance         | \(\sigma = \sqrt{\sigma^2}\)             |

#### 🔹 Example:
Dataset: 5, 8, 12, 12, 15, 18, 20

- **Mean** = 12.85
- **Variance**:
\[
\sigma^2 = \frac{(5 - 12.85)^2 + (8 - 12.85)^2 + \ldots + (20 - 12.85)^2}{7} \approx 30.7
\]
- **Standard Deviation**: 
\[
\sigma = \sqrt{30.7} \approx 5.54
\]
So, most values are within 5.54 units from the mean.

---

## 🔹 1.2.3 Inferential Statistics

Inferential statistics make predictions based on samples.

### 📌 Hypothesis Testing (A/B Testing)

Used to test business decisions and determine statistical significance.

- **Null Hypothesis (\(H_0\))**: No effect or difference.
- **Alternative Hypothesis (\(H_a\))**: There is an effect or difference.
- **p-value**: Measures probability of results occurring by chance.

If p-value < 0.05, reject \(H_0\) (statistically significant).  
If p-value > 0.05, fail to reject \(H_0\) (not significant).

#### 🔹 Example:
An e-commerce company tests a new checkout page.

- \(H_0\): New page does not increase sales.
- \(H_a\): New page increases sales.

Result: p-value = 0.03 → Reject \(H_0\), the new design works! ✅

---

## 🔹 1.2.4 Data Distributions & Normality

Understanding data distribution helps in making better decisions.

### 📌 Normal Distribution (Bell Curve)

Most real-world data follows a normal distribution (e.g., height, IQ).

**Properties:**
- Mean = Median = Mode
- 68% of data within 1 standard deviation (\(\sigma\))
- 95% of data within 2\sigma
- 99.7% of data within 3\sigma

#### 🔹 Example:
If average test scores = 70 with \(\sigma = 10\), then:
- 68% of students scored between 60-80
- 95% of students scored between 50-90

---

## 🔹 1.2.5 Correlation vs. Causation

Many analysts mistakenly assume correlation means causation.

### 📌 Correlation (Relationship Between Two Variables)

Measures how two variables move together.

- **Positive Correlation (↑X, ↑Y)** → More ads, more sales.
- **Negative Correlation (↑X, ↓Y)** → More price, fewer sales.
- **No Correlation** → Hair length vs. exam scores.

#### 🔹 Formula (Pearson Correlation Coefficient, \(r\)):

\[
r = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum (x_i - \bar{x})^2 \sum (y_i - \bar{y})^2}}
\]

| Value of \(r\) | Interpretation             |
| -------------- | -------------------------- |
| 1.0            | Perfect Positive Correlation |
| 0.5            | Moderate Positive Correlation|
| 0              | No Correlation             |
| -0.5           | Moderate Negative Correlation|
| -1.0           | Perfect Negative Correlation |

### 📌 Causation (One Variable Directly Affects Another)

Just because two things are correlated doesn't mean one causes the other.

#### 🔹 Example:
Ice cream sales & shark attacks are positively correlated.  
But ice cream doesn’t cause shark attacks—hot weather is the real cause!

---

## 🚀 Summary

- ✅ **Basic Algebra & Probability** – Understand functions & chance.
- ✅ **Descriptive Statistics** – Mean, Median, Variance, Standard Deviation.
- ✅ **Inferential Statistics** – Hypothesis testing & confidence intervals.
- ✅ **Data Distributions** – Recognizing normal distributions.
- ✅ **Correlation vs. Causation** – Avoid false conclusions.
