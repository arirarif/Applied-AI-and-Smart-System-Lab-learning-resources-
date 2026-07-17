# 02 — Lesson: EDA, Correlation &amp; Feature Engineering

🇧🇩 **সহজ বাংলায়:** মডেল বানানোর আগে ডেটা বোঝা (EDA), দুই ভেরিয়েবলের সম্পর্ক মাপা (correlation), আর ভালো ইনপুট বানানো (feature engineering)।

---

## 1. EDA — Exploratory Data Analysis, the workflow
Before touching any model, ALWAYS explore the data first. A standard EDA pass (using Pandas from Phase 2):
```python
df.shape                    # how big is this?
df.info()                   # types, missing-value counts
df.describe()                # mean/std/min/max/quartiles for every numeric column — descriptive stats, automated
df.isna().sum()              # missing values per column (Phase 2)
df.duplicated().sum()        # duplicate rows (Phase 2)
df.hist(figsize=(10,8))      # distribution of every numeric column at once (Matplotlib, Phase 2)
```
🔑 **Why this matters:** skipping EDA is the #1 cause of building a model on broken data and not knowing why results look wrong. Every project in this phase starts here.

> 🇧🇩 **সহজ বাংলায়:** EDA মানে — মডেল বানানোর আগে ডেটার সাথে ভালো করে পরিচিত হওয়া। ধরো বাজার থেকে মাছ কিনবে — আগে হাতে নিয়ে, কানকো দেখে, গন্ধ শুঁকে তবেই কেনো, তাই না? ডেটাও তাই: `df.shape` দিয়ে সাইজ, `df.info()` দিয়ে type আর missing value, `df.describe()` দিয়ে সব সংখ্যার সারাংশ — এই কয়েকটা লাইন প্রতিটা প্রজেক্টের শুরুতে চালাবে। মনে রাখো: খারাপ ডেটায় মডেল বানালে ফল খারাপ আসবেই, আর তুমি বুঝবেও না কেন।

## 2. Scatter plots, quickly recapped
You already covered scatter plots in Matplotlib (Phase 2) — the visual first look at whether two numeric variables move together. This lesson adds the NUMBER behind that picture.

> 🇧🇩 **সহজ বাংলায়:** Scatter plot হলো চোখে দেখা — দুইটা variable একসাথে ওঠানামা করে কি না সেটা ছবিতে বোঝা যায়। কিন্তু ছবি দেখে "মনে হচ্ছে সম্পর্ক আছে" বলা যথেষ্ট না — এই লেসনে আমরা সেই সম্পর্কটার সংখ্যা বের করা শিখব।

## 3. Covariance — direction of a relationship
**Covariance** measures whether two variables move together (positive) or opposite (negative) — but its SIZE is hard to interpret because it depends on the variables' units.
```python
df[["study_hours", "exam_score"]].cov()
#               study_hours  exam_score
# study_hours       5.2          38.4
# exam_score       38.4         245.0
```
Positive covariance (38.4) → as study hours go up, exam scores tend to go up too. But "38.4" alone doesn't tell you if that's a STRONG relationship — for that, you need correlation.

> 🇧🇩 **সহজ বাংলায়:** Covariance শুধু দিক বলে — positive মানে দুটো একসাথে বাড়ে (পড়ার সময় বাড়লে মার্কও বাড়ে), negative মানে একটা বাড়লে আরেকটা কমে। কিন্তু সংখ্যাটা কত বড় হলে "শক্তিশালী সম্পর্ক" বলা যায়, সেটা covariance দিয়ে বোঝা যায় না — কারণ unit বদলালে (ঘণ্টা vs মিনিট) সংখ্যাটাও বদলে যায়। তাই পরের ধাপ: correlation।

## 4. Correlation (Pearson's r) — the standardized version
**Correlation** rescales covariance into a fixed range from **−1 to +1**, making it comparable across any variables:
```python
df[["study_hours", "exam_score"]].corr()
#               study_hours  exam_score
# study_hours       1.00         0.93
# exam_score        0.93         1.00
```
| r value | Meaning |
|---|---|
| +1.0 | Perfect positive relationship |
| ~+0.7 to +0.9 | Strong positive |
| ~+0.3 to +0.5 | Moderate positive |
| ~0 | No linear relationship |
| negative values | Same strength scale, opposite direction |

⚠️ **Correlation ≠ causation** — a strong correlation between two variables doesn't prove one CAUSES the other (both could be driven by a third factor). This is the exact caveat GCIRAI Class 02's gap-finding and Class 04's variable relationships already taught you — correlation is a NECESSARY but not SUFFICIENT signal for a causal claim.

> 🇧🇩 **সহজ বাংলায়:** Correlation হলো covariance-এর মাপা-জোকা version — সবসময় −1 থেকে +1 এর মধ্যে, তাই যেকোনো দুই variable-এর তুলনা করা যায়। +0.93 মানে খুব শক্ত positive সম্পর্ক, 0 মানে কোনো linear সম্পর্ক নেই। তবে সাবধান — correlation থাকলেই causation না! ধরো আইসক্রিম বিক্রি আর পানিতে ডোবার ঘটনা একসাথে বাড়ে — একটার কারণ আরেকটা না, দুটোরই আসল কারণ গরমকাল (তৃতীয় factor)।

## 5. Feature engineering — building better inputs
Raw columns aren't always the most USEFUL form for a model. **Feature engineering** means creating new columns that carry more signal:
```python
# Extracting a feature from a date (Pandas DateTime, Phase 2)
df["days_since_signup"] = (pd.Timestamp.now() - df["signup_date"]).dt.days

# Binning a continuous variable into categories
df["age_group"] = pd.cut(df["age"], bins=[0,20,30,40,100],
                          labels=["<20","20s","30s","40+"])

# One-hot encoding — turning a categorical column into 0/1 columns a model can use
pd.get_dummies(df["institution_type"])
#    Public  Private  Other
# 0     1        0       0
# 1     0        1       0
```
🔑 **Why one-hot encoding matters:** most ML algorithms only understand NUMBERS, not text categories like `"Public"`/`"Private"`. One-hot encoding converts a category into separate 0/1 columns — one per possible value — so the model can use it without assuming a fake numeric order (e.g., "Private" isn't mathematically "more" than "Public").

> 🇧🇩 **সহজ বাংলায়:** Feature engineering মানে — কাঁচা column থেকে মডেলের জন্য আরও কাজের column বানানো। যেমন signup_date থেকে "কত দিন আগে join করেছে" বের করা, বয়সকে group-এ ভাগ করা (binning)। আর one-hot encoding দরকার কারণ মডেল শুধু সংখ্যা বোঝে — "Public"/"Private" লেখা বোঝে না। প্রতিটা category-র জন্য আলাদা 0/1 column বানালে মডেল ব্যবহার করতে পারে, আবার ভুল করে ভাববেও না যে Private মানে Public-এর চেয়ে "বেশি" কিছু।

---

## 🎓 Recap
- EDA (shape, info, describe, missing/duplicates, histograms) always comes BEFORE modeling
- Covariance shows direction of a relationship; correlation (r, −1 to +1) standardizes it for comparison
- Correlation ≠ causation — a strong r is necessary but not sufficient to claim one variable causes another
- Feature engineering (date extraction, binning, one-hot encoding) turns raw columns into model-ready inputs

✅ **Before Lesson 3 (Regression):** compute the correlation between two numeric columns in any dataset, and one-hot encode one categorical column.

> 🇧🇩 **সহজ বাংলায়:** এই লেসনের সারমর্ম — আগে ডেটা চেনো (EDA), তারপর সম্পর্ক মাপো (covariance দিক বলে, correlation শক্তিও বলে), আর মনে রাখো correlation মানেই causation না। শেষে feature engineering দিয়ে কাঁচা ডেটাকে মডেলের খাবার-উপযোগী বানাও। পরের লেসনে যাওয়ার আগে নিজে একটা dataset-এ `.corr()` আর `pd.get_dummies()` চালিয়ে দেখো — ৫ মিনিটের কাজ, কিন্তু হাতেকলমে করলেই আত্মবিশ্বাস আসবে।
