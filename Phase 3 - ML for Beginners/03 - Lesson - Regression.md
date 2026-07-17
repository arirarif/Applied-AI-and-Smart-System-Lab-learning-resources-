# 03 — Lesson: Linear, Multiple &amp; Polynomial Regression

Regression is gradient descent (Phase 0) put to work: fitting a line/curve through data by minimizing prediction error.

🇧🇩 **সহজ বাংলায়:** Regression মানে ডেটার মধ্য দিয়ে সবচেয়ে ভালো লাইন/কার্ভ টানা — Phase 0-এর gradient descent এখানেই কাজে লাগে।

---

## 1. Linear regression — fitting the best straight line
Goal: find `m` and `b` in `y = mx + b` that minimize the total prediction error across all data points.

**Worked example:** `x = [1,2,3,4]`, `y = [2,4,5,4]`. Using the least-squares formula (the algebraic shortcut for what gradient descent converges to):
```
x̄ = 2.5, ȳ = 3.75

m = Σ(x-x̄)(y-ȳ) / Σ(x-x̄)²
  = [(-1.5)(-1.75) + (-0.5)(0.25) + (0.5)(1.25) + (1.5)(0.25)] / [2.25+0.25+0.25+2.25]
  = [2.625 - 0.125 + 0.625 + 0.375] / 5
  = 3.5 / 5 = 0.7

b = ȳ - m·x̄ = 3.75 - 0.7(2.5) = 3.75 - 1.75 = 2.0

Best-fit line: y = 0.7x + 2.0
```
🔑 **Why this matters:** `scikit-learn`'s `LinearRegression()` finds `m` and `b` using gradient descent (or an equivalent closed-form solution) — exactly the algorithm from Phase 0's Gradient Descent lesson, minimizing exactly the squared-error loss from the Calculus lesson.

> 🇧🇩 **সহজ বাংলায়:** Linear regression মানে — ডেটা পয়েন্টগুলোর মধ্য দিয়ে এমন একটা সোজা লাইন টানা যেটা সবার সবচেয়ে কাছ দিয়ে যায়। ধরো জমির সাইজ (কাঠা) দেখে দাম predict করবে — লাইনের ঢাল `m` বলে প্রতি কাঠায় দাম কত বাড়ে, আর `b` হলো শুরুর দাম। উপরের হিসাবটা হাতে করা হয়েছে যাতে বুঝতে পারো `sklearn` ভেতরে ভেতরে কী করে — আসল কাজে লাইব্রেরিই সব করে দেবে।

## 2. Evaluating the fit — four metrics
Using the line above, predictions vs actual:
```
x=1: predicted 2.7, actual 2, error -0.7
x=2: predicted 3.4, actual 4, error  0.6
x=3: predicted 4.1, actual 5, error  0.9
x=4: predicted 4.8, actual 4, error -0.8
```
| Metric | Formula | Value | Meaning |
|---|---|---|---|
| **MAE** (Mean Absolute Error) | average of \|errors\| | (0.7+0.6+0.9+0.8)/4 = **0.75** | Average miss, in original units |
| **MSE** (Mean Squared Error) | average of errors² | (0.49+0.36+0.81+0.64)/4 = **0.575** | Punishes big misses harder (same loss as Deep Learning Phase 1) |
| **RMSE** | √MSE | √0.575 ≈ **0.76** | Back in original units, still penalizes big misses |
| **R²** | 1 − (SS_residual / SS_total) | 1 − (2.3/4.75) ≈ **0.52** | % of variance in y explained by the model — 1.0 = perfect, 0 = no better than predicting the mean |

🔑 **Reading R² = 0.52:** the model explains about half the variation in y — a moderate fit, not great, honest to report as-is in a paper rather than cherry-picking a better-looking metric.

> 🇧🇩 **সহজ বাংলায়:** মডেল কত ভালো লাইন টেনেছে সেটা মাপার চারটা ফিতা: MAE = গড়ে কত মিস করছে (সহজ), MSE = বড় মিসকে বেশি শাস্তি দেয় (square করার কারণে), RMSE = MSE-কে আবার আসল unit-এ ফেরানো, আর R² = ডেটার কত % variation মডেল ব্যাখ্যা করতে পারছে (1.0 = perfect)। মনে রাখো — R² 0.52 মানে মডেল অর্ধেকটা বোঝে, এটাই সততার সাথে report করবে, ভালো দেখায় এমন metric বেছে নেওয়ার লোভ করবে না।

## 3. Multiple regression — more than one predictor
```python
from sklearn.linear_model import LinearRegression
model = LinearRegression()
model.fit(df[["study_hours", "sleep_hours"]], df["exam_score"])   # TWO predictors now
# y = b0 + b1(study_hours) + b2(sleep_hours)
```
Same idea, more dimensions — instead of fitting a line, you're fitting a flat PLANE (2 predictors) or higher-dimensional surface (3+ predictors) through the data. The `m`/`b` math from section 1 generalizes directly; you don't need to compute it by hand anymore, `sklearn` handles it.

> 🇧🇩 **সহজ বাংলায়:** বাস্তবে exam score শুধু পড়ার সময়ের উপর নির্ভর করে না — ঘুম, উপস্থিতি, আরও অনেক কিছুর উপর করে। Multiple regression মানে একসাথে একাধিক predictor ব্যবহার করা: `y = b0 + b1×(study_hours) + b2×(sleep_hours)`। ধারণা একই, শুধু লাইনের বদলে এখন একটা plane fit হচ্ছে — আর হিসাবের ভার পুরোটাই `sklearn`-এর।

## 4. Polynomial regression — when a straight line isn't enough
Some relationships genuinely curve (e.g., stress increases mildly at first, then sharply after a threshold). **Polynomial regression** adds powers of `x` as extra features:
```python
from sklearn.preprocessing import PolynomialFeatures
poly = PolynomialFeatures(degree=2)
X_poly = poly.fit_transform(df[["x"]])   # creates [x, x²] as two columns
model.fit(X_poly, df["y"])
# fits: y = b0 + b1·x + b2·x²
```
⚠️ **Watch for overfitting:** a high-degree polynomial can bend itself to fit training data almost perfectly while performing terribly on new data — always compare training vs. test performance (Phase 4 covers this properly), not just how well the curve fits the points you already have.

> 🇧🇩 **সহজ বাংলায়:** সব সম্পর্ক সোজা লাইনে চলে না — কিছু জিনিস বাঁকা পথে বাড়ে (যেমন চাপ প্রথমে আস্তে, তারপর হঠাৎ বেশি)। Polynomial regression তখন x-এর সাথে x², x³ যোগ করে কার্ভ fit করে। কিন্তু সাবধান — degree খুব বাড়ালে মডেল মুখস্থবিদ ছাত্রের মতো হয়ে যায়: পুরনো প্রশ্ন হুবহু পারে, কিন্তু নতুন প্রশ্নে ফেল! এটাই overfitting — তাই সবসময় নতুন (test) ডেটায় performance দেখো।

---

## 🎓 Recap
- Linear regression finds the best-fit `m`/`b` by minimizing squared error — the same gradient descent from Phase 0
- MAE/MSE/RMSE measure average error size; R² measures % of variance explained — report all honestly, don't cherry-pick
- Multiple regression extends the same idea to several predictors at once
- Polynomial regression fits curves by adding power features (x², x³...) — watch for overfitting

✅ **Before Lesson 4 (Classification):** fit a `LinearRegression` on a small dataset of your own using `sklearn`, and compute its R² using `model.score()`.

> 🇧🇩 **সহজ বাংলায়:** পুরো লেসন এক লাইনে — সংখ্যা predict করতে চাইলে regression: সোজা সম্পর্কে linear, একাধিক কারণ থাকলে multiple, বাঁকা সম্পর্কে polynomial। আর মডেল কেমন করল তা মাপবে MAE/MSE/RMSE/R² দিয়ে — সততার সাথে। এবার নিজে `sklearn` দিয়ে একটা ছোট dataset-এ `LinearRegression` fit করে `model.score()` চালাও — এটাই তোমার প্রথম আসল ML মডেল হবে!
