# 04 — Project: Kaggle Titanic + a Real CESHK-Style Cleaning Task

Two deliverables, both real: the classic first ML rite of passage (Titanic), and a dummy CESHK-style survey CSV cleaned by your own script — this second one directly completes research roadmap task **T4**.

🇧🇩 **এক কথায়:** দুটো ডেলিভারেবল — ক্লাসিক প্রথম ML প্রজেক্ট (Titanic) আর একটা CESHK-স্টাইল সার্ভে ডেটা ক্লিনিং — যেটা সরাসরি রিসার্চ রোডম্যাপের T4 কাজ সম্পূর্ণ করবে।

---

## Part A — Kaggle Titanic (load → clean → visualize → predict → submit)

**Setup:** create a free account at kaggle.com, go to `kaggle.com/competitions/titanic`, download `train.csv` and `test.csv`.

> 🇧🇩 **সহজ বাংলায়:** Kaggle হলো ডেটা সায়েন্সের ফ্রি খেলার মাঠ — সারা দুনিয়ার মানুষ এখানে ডেটা নিয়ে প্র্যাকটিস করে। account খুলে Titanic competition-এর পেজ থেকে `train.csv` আর `test.csv` নামাও। মনে রাখো: train.csv-তে উত্তর দেওয়া আছে (কে বেঁচেছিল), ওটা দিয়েই শিখবে; test.csv-তে উত্তর নেই — ওটার জন্যই prediction করবে।

### Steps
1. **Load** — `pd.read_csv("train.csv")`, run `.head()`, `.info()`, `.shape` (Lesson 2)

   > 🇧🇩 প্রথমেই ডেটা load করে চোখ বুলাও — `.head()` দিয়ে প্রথম ৫ জন যাত্রীকে দেখো, `.info()` দিয়ে দেখো কোন কলামে কী আছে আর কোথায় খালি ঘর। Lesson 2-এর সেই "মাছ কেনার আগে উল্টে-পাল্টে দেখা" — এখানেই কাজে লাগছে।

2. **Clean** — check missing values with `.isna().sum()`; the Titanic dataset has known gaps in `Age`, `Cabin`, `Embarked`. Fill `Age` with the median, drop or simplify `Cabin` (mostly missing), fill `Embarked` with the most common port (Lesson 2)

   > 🇧🇩 Titanic ডেটায় `Age`, `Cabin`, `Embarked`-এ অনেক ঘর খালি। `Age`-এর খালি ঘরে median বসাও (দু-একটা চরম মান থাকলে গড়ের চেয়ে median নিরাপদ), `Cabin` প্রায় পুরোটাই খালি বলে বাদ দিলেও চলে, আর `Embarked`-এ সবচেয়ে common বন্দরটা বসাও। খেয়াল করো — প্রতিটা সিদ্ধান্তের একটা কারণ আছে; "কেন median, কেন বাদ" — এটা ভাবতে শেখাই আসল ক্লিনিং।

3. **Visualize** — at minimum: a histogram of `Age`, a bar chart of survival count by `Sex` or `Pclass` (Lesson 3) — look for the obvious patterns (women and children first, higher class = higher survival) before modeling anything

   > 🇧🇩 model বানানোর আগে গ্রাফ এঁকে প্যাটার্ন দেখো: মেয়েদের বাঁচার হার বেশি ("women and children first"), আর first class-এর যাত্রীরাও বেশি বেঁচেছে। ধরো তুমি গোয়েন্দা — আগে চোখে সূত্র খোঁজো, তারপর সিদ্ধান্ত; model-ও ঠিক এই প্যাটার্নগুলোই শিখবে।

4. **Predict** — a SIMPLE first model is fine here (this project is about the data pipeline, not the algorithm — Phase 3 covers real ML models in depth): even a rule-based guess ("predict survived if female OR (male AND class 1)") is a legitimate first submission. If you want a real model, `sklearn`'s `LogisticRegression` on `Sex`, `Pclass`, `Age`, `Fare` is the standard starting point.

   > 🇧🇩 ভয় পেয়ো না — এখানে fancy model লাগবে না! এমনকি একটা সাধারণ নিয়ম ("মেয়ে হলে survived") দিয়েও বৈধভাবে submit করা যায়। আসল শেখাটা হলো পুরো pipeline একবার নিজ হাতে শেষ করা; আসল ML model Phase 3-তে আসবে। চাইলে `sklearn`-এর `LogisticRegression` দিয়ে শুরু করতে পারো — এটাই standard প্রথম model।

5. **Submit** — export predictions to a CSV matching Kaggle's required format (`PassengerId`, `Survived`), upload to the competition, see your leaderboard score

   > 🇧🇩 Kaggle-এর নির্দিষ্ট format-এ (দুইটা কলাম: `PassengerId`, `Survived`) একটা CSV বানিয়ে upload করো — সাথে সাথেই leaderboard-এ তোমার স্কোর দেখাবে। স্কোর কম হলেও মন খারাপ কোরো না — প্রথম submission-টাই আসল অর্জন!

✅ **Done-when:** you have a leaderboard score (any score — this isn't about ranking high, it's about completing the full pipeline once).

> 🇧🇩 **মনে রাখো:** লক্ষ্য উঁচু ranking না — লক্ষ্য হলো load → clean → visualize → predict → submit পুরো চক্রটা একবার নিজে শেষ করা। leaderboard-এ তোমার নাম উঠলেই এই পার্ট শেষ, স্কোর যা-ই হোক।

---

## Part B — CESHK-style survey CSV, cleaned by your own script

This is the piece that DIRECTLY matters for your actual research, not just practice.

> 🇧🇩 **সহজ বাংলায়:** এই পার্টটাই তোমার আসল রিসার্চের রিহার্সাল — CESHK-এর আসল সার্ভে ডেটা আসার আগেই নিজের বানানো নকল ডেটায় ক্লিনিং প্র্যাকটিস করে রাখা। পরীক্ষার আগে মডেল টেস্ট দেওয়ার মতো — আসল পরীক্ষায় তখন হাত কাঁপবে না।

### What to do
1. Create a small dummy CSV (10-20 fake rows is enough) that mimics what your CESHK survey data will look like: columns for a few demographic fields (age, institution type) and a few Likert-scale response fields (1-5 scale), deliberately including some duplicate rows and some missing values — exactly the messiness real survey data has

   > 🇧🇩 নিজেই একটা নকল সার্ভে CSV বানাও (১০-২০ row-ই যথেষ্ট) — বয়স, institution type, আর কয়েকটা ১-৫ scale-এর Likert প্রশ্ন। ইচ্ছা করেই কিছু duplicate row আর খালি ঘর রেখে দাও — কারণ আসল সার্ভে ডেটাও ঠিক এমন এলোমেলোই আসবে।

2. Write a Python script (separate from the Titanic notebook) that:
   - Loads the CSV
   - Reports how many duplicates and missing values exist per column (`.duplicated().sum()`, `.isna().sum()`)
   - Drops duplicate rows
   - Fills or drops missing values with a clearly stated reasoning (e.g., "fill missing Likert responses with the column median, since dropping would lose too much data on a 15-row dummy set")
   - Outputs a cleaned CSV

   > 🇧🇩 script-টা যেন গল্পের মতো রিপোর্ট করে: কত duplicate পেল, কোন কলামে কত ঘর খালি, কী দিয়ে ভরল আর কেন। "কেন median দিয়ে ভরলাম, কেন drop করলাম না" — এই যুক্তিটা লিখে রাখাই রিসার্চারের আসল অভ্যাস; পরে supervisor জিজ্ঞেস করলে মুখস্থ উত্তর তৈরি থাকবে।

✅ **Done-when:** the cleaned CSV exists, your script prints a short before/after summary (e.g., "Started with 20 rows, 3 duplicates, 5 missing values → ended with 17 clean rows, 0 missing"), and you can explain your fill/drop decisions out loud. This script becomes the TEMPLATE you'll reuse on the real CESHK survey data once collection starts.

> 🇧🇩 **মনে রাখো:** এই script-টাই পরে আসল CESHK সার্ভে ডেটায় আবার চালাবে — তাই এখনই পরিষ্কার করে লেখো, before/after summary সহ। এটা শেষ করা মানে রিসার্চ রোডম্যাপের T4 কাজটাও শেষ — এক ঢিলে দুই পাখি!

---

## 📌 Both deliverables, done-when checklist
- [ ] Titanic: notebook runs end-to-end, submission uploaded, leaderboard score visible
- [ ] Titanic: at least one histogram and one bar chart included, with a one-sentence observation about what the chart shows
- [ ] CESHK dummy CSV: created with intentional duplicates + missing values
- [ ] Cleaning script: reports before/after counts, documents fill/drop reasoning, outputs a clean CSV
- [ ] Both pushed to GitHub, each with a short README

🇧🇩 **সহজে:** Titanic প্রজেক্ট শেষ হবে লিডারবোর্ড স্কোর দিয়ে, আর CESHK ক্লিনিং স্ক্রিপ্ট — যেটা আসল সার্ভে ডেটাতে পরে আবার ব্যবহার করবেন — আগে-পরের সংখ্যা রিপোর্ট করবে।
