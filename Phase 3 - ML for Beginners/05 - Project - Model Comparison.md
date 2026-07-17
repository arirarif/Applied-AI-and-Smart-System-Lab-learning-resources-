# 05 — Project: One Dataset, ALL Algorithms — Model Comparison

The goal isn't finding the "best" algorithm in the abstract — it's building the habit of comparing several honestly on the SAME data, which is exactly what a methodology section needs to justify a model choice.

🇧🇩 **এক কথায়:** "সেরা" অ্যালগরিদম খোঁজা নয় — একই ডেটায় কয়েকটা অ্যালগরিদম সৎভাবে তুলনা করার অভ্যাস তৈরি করা।

---

## What to do
1. **Pick ONE dataset** with both a numeric target (for regression) and enough features for classification — a house-price dataset (Kaggle) works well, or reuse your cleaned Titanic data from Phase 2 (predicting `Survived` is a classification target; something like `Fare` could be a regression target).

   > 🇧🇩 **সহজ বাংলায়:** এমন একটা dataset নাও যেখানে দুই ধরনের প্রশ্নই করা যায় — একটা সংখ্যা predict করার (regression, যেমন Fare বা বাড়ির দাম) আর একটা ক্যাটেগরি predict করার (classification, যেমন Survived হ্যাঁ/না)। Phase 2-তে পরিষ্কার করা Titanic ডেটাই সবচেয়ে সহজ পথ — নতুন ডেটা খুঁজে সময় নষ্ট করো না।

2. **Apply every algorithm from Lessons 3-4:**
   - Linear regression
   - Multiple regression (2+ features)
   - Polynomial regression (degree 2)
   - Logistic regression
   - KNN (try at least 2 different `k` values)
   - Naive Bayes

   > 🇧🇩 **সহজ বাংলায়:** লেসন ৩-৪-এ শেখা ৬টা অ্যালগরিদমই একে একে চালাও — কোনোটা বাদ দিও না। ধরো এটা একটা ক্রিকেট ট্রায়াল: সব খেলোয়াড়কে একই মাঠে, একই বলে খেলিয়ে দেখছ কে কেমন করে। KNN-এ অন্তত দুইটা আলাদা k (যেমন 3 আর 7) try করো — নিজের চোখে দেখবে k বদলালে ফল বদলায়।

3. **Evaluate each with the RIGHT metrics** — regression models get MAE/MSE/R² (Lesson 3); classification models get accuracy/precision/recall (Lesson 4). Don't compare a regression model's R² to a classifier's accuracy — they're not the same kind of task.

   > 🇧🇩 **সহজ বাংলায়:** ঠিক মাপকাঠি ব্যবহার করো — regression মডেলের জন্য MAE/MSE/R², classification মডেলের জন্য accuracy/precision/recall। খেয়াল করো: R²-এর সাথে accuracy-র তুলনা করা মানে ব্যাটসম্যানের average-এর সাথে বোলারের economy তুলনা করা — দুটো আলাদা কাজের আলাদা মাপ, মেলানো যায় না।

4. **Build ONE comparison table** summarizing every model's performance side by side.

   > 🇧🇩 **সহজ বাংলায়:** সব ফলাফল একটা টেবিলে পাশাপাশি সাজাও — এটাই প্রজেক্টের আসল ফসল। গবেষণার পেপারের methodology section-এ ঠিক এভাবেই দেখাতে হয় কেন তুমি একটা মডেল বেছে নিলে — টেবিল ছাড়া দাবি করলে কেউ বিশ্বাস করবে না।

## Suggested comparison table format
| Model | Type | Metric 1 | Metric 2 | Notes |
|---|---|---|---|---|
| Linear Regression | Regression | R² = ? | RMSE = ? | |
| Multiple Regression | Regression | R² = ? | RMSE = ? | |
| Polynomial Regression (deg 2) | Regression | R² = ? | RMSE = ? | overfitting check: train vs test R² |
| Logistic Regression | Classification | Accuracy = ? | Precision/Recall = ? | |
| KNN (k=3) | Classification | Accuracy = ? | Precision/Recall = ? | |
| KNN (k=7) | Classification | Accuracy = ? | Precision/Recall = ? | compare to k=3 |
| Naive Bayes | Classification | Accuracy = ? | Precision/Recall = ? | |

> 🇧🇩 **সহজ বাংলায়:** টেবিলটা এভাবেই সাজাও — প্রতিটা সারিতে একটা মডেল, তার ধরন, আর ঠিক metric-গুলো। "?" গুলোর জায়গায় তোমার আসল সংখ্যা বসবে। Notes কলামটা ফাঁকা রেখো না — সেখানেই লিখবে কোন মডেলে কী লক্ষ্য করলে (যেমন polynomial-এ train vs test R²-এর ফারাক)।

## Minimal code skeleton
```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression, LogisticRegression
from sklearn.preprocessing import PolynomialFeatures
from sklearn.neighbors import KNeighborsClassifier
from sklearn.naive_bayes import GaussianNB
from sklearn.metrics import mean_squared_error, r2_score, accuracy_score, precision_score, recall_score

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
# fit each model on X_train/y_train, predict on X_test, score against y_test
# ALWAYS evaluate on the test set, never the training set — that's the honest comparison
```

> 🇧🇩 **সহজ বাংলায়:** `train_test_split` ডেটাকে দুই ভাগ করে — ৮০% দিয়ে মডেল শেখে (train), ২০% লুকিয়ে রাখা হয় পরীক্ষার জন্য (test)। ধরো SSC-র প্রশ্ন আগেই পেয়ে গেলে ভালো নম্বর পাওয়া কোনো কৃতিত্ব না — মডেলকেও তাই অদেখা test ডেটায় পরীক্ষা দিতে হবে। আর `random_state=42` দিলে সব মডেল একই ভাগাভাগি পায় — তুলনাটা তখনই ন্যায্য হয়।

## ✅ Done-when
- [ ] All 6+ model variants trained on the SAME train/test split (fair comparison)
- [ ] Comparison table filled in with real numbers, not placeholders
- [ ] One sentence per model explaining WHY it performed the way it did (not just the number)
- [ ] Polynomial regression checked for overfitting (train R² vs test R² — a big gap = overfitting)
- [ ] Pushed to GitHub with the table in the README

🇧🇩 **সহজে:** সবগুলো মডেল একই train/test split-এ ট্রেইন হবে, একটা টেবিলে তুলনা হবে, আর প্রতিটার ফলাফল কেন এমন হলো তা এক লাইনে ব্যাখ্যা করবেন — শুধু সংখ্যা নয়।

> 🇧🇩 **সহজ বাংলায়:** এই checklist-টাই তোমার পাশ-ফেল নির্ধারণ করবে — পাঁচটা ঘরে টিক পড়লে প্রজেক্ট শেষ। সবচেয়ে জরুরি অংশটা হলো "কেন" লেখা: শুধু "KNN accuracy 0.78" লিখলে হবে না, লিখতে হবে কেন এমন হলো (যেমন — ডেটা কম বলে, বা feature গুলো দুর্বল বলে)। মনে রাখো, সংখ্যা যে কেউ ছাপাতে পারে — ব্যাখ্যা করতে পারাটাই তোমাকে গবেষক বানায়।
