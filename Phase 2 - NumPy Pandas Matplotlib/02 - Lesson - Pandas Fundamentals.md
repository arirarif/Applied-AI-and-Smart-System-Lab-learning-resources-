# 02 — Lesson: Pandas Fundamentals

Pandas is a spreadsheet/SQL table, made programmable. This lesson uses a small CESHK-style survey dataset throughout, since this exact skill set is what your CESHK data cleaning (Skills ladder T4) will need in October.

🇧🇩 **সহজ বাংলায়:** Pandas মানে প্রোগ্রামযোগ্য spreadsheet/SQL টেবিল। CESHK-এর সার্ভে ডেটা ক্লিনিং-এ এই স্কিলগুলোই লাগবে।

---

## 1. Series &amp; DataFrame — the two core objects
```python
import pandas as pd

ages = pd.Series([23, 25, 21, 24])        # Series = ONE labeled column (like a single spreadsheet column)

df = pd.DataFrame({                        # DataFrame = a full TABLE (like a spreadsheet or SQL table)
    "name": ["Ariful", "Fatima", "Rahim"],
    "age": [28, 24, 26],
    "response": [5, 4, None]                # None = a missing survey answer
})
```

> 🇧🇩 **সহজ বাংলায়:** দুটো জিনিস মনে রাখো — Series মানে একটাই কলাম (যেমন শুধু "বয়স"-এর লিস্ট), আর DataFrame মানে পুরো টেবিল — Excel শিটের মতো, যেখানে অনেকগুলো কলাম পাশাপাশি থাকে। আর `None` মানে খালি ঘর — সার্ভেতে কেউ ওই প্রশ্নের উত্তর দেয়নি। পুরো Pandas-এ আসলে এই দুটো জিনিস নিয়েই কাজ।

## 2. Reading data
```python
df = pd.read_csv("survey_responses.csv")
df = pd.read_excel("survey_responses.xlsx")
df.head()          # first 5 rows — always check this first
df.shape            # (rows, columns)
df.info()           # column names, types, missing-value counts at a glance
```

> 🇧🇩 **সহজ বাংলায়:** নতুন ডেটা হাতে পেলে প্রথম তিনটা কাজ মুখস্থ করে ফেলো: `.head()` (প্রথম ৫টা row দেখো), `.shape` (কত row, কত column), আর `.info()` (কোন কলামে কী ধরনের ডেটা, কোথায় খালি ঘর)। বাজারে মাছ কেনার আগে যেমন উল্টে-পাল্টে দেখে নাও, ডেটার বেলাতেও ঠিক তাই — না দেখে কাজ শুরু কোরো না।

## 3. loc vs iloc — the #1 source of confusion for beginners
```python
df.loc[0, "name"]    # LABEL-based: row labeled 0, column labeled "name"
df.iloc[0, 0]         # POSITION-based: row at position 0, column at position 0

df.loc[0:2, "age"]    # rows labeled 0 through 2 (INCLUSIVE!), column "age"
df.iloc[0:2, 1]        # rows at positions 0,1 (EXCLUSIVE end, like Python slicing), column at position 1
```
🔑 **Rule of thumb:** use `.loc` when you know the COLUMN NAME or row LABEL; use `.iloc` when you're thinking in plain positions (like a NumPy array).

> 🇧🇩 **সহজ বাংলায়:** `.loc` চলে নাম ধরে (কলামের নাম "age"), আর `.iloc` চলে সিরিয়াল নম্বর ধরে (১ নম্বর পজিশনের কলাম) — ঠিকানা দিয়ে বাড়ি খোঁজা বনাম "ডান দিক থেকে তৃতীয় বাড়ি" বলার মতো। আরেকটা ফাঁদ খেয়াল করো: loc-এর slice-এ শেষ সংখ্যাটাও ঢোকে (inclusive), কিন্তু iloc-এ ঢোকে না — Python list-এর মতো। এই পার্থক্যটা না জানলে এক row কম/বেশি পেয়ে মাথা চুলকাবে!

## 4. Filtering — boolean masking
```python
df[df["age"] > 25]                          # rows where age > 25
df[(df["age"] > 20) & (df["response"] >= 4)]   # AND — use & with parentheses, not "and"
df[df["name"].isin(["Ariful", "Rahim"])]     # rows matching a list of values
```
This is Pandas' equivalent of a SQL `WHERE` clause — filter first, THEN work with the smaller result.

> 🇧🇩 **সহজ বাংলায়:** `df[df["age"] > 25]` পড়ো এভাবে: "টেবিল থেকে শুধু সেই row-গুলো দাও যেখানে age ২৫-এর বেশি।" দুইটা শর্ত মেলাতে হলে `&` ব্যবহার করো — "and" লিখলে error খাবে — আর প্রতিটা শর্ত আলাদা বন্ধনীতে রাখতে ভুলো না। ধরো সার্ভে থেকে শুধু ২০-এর বেশি বয়সী আর ভালো response দেওয়া মানুষগুলো বাছছ — এটাই boolean masking।

## 5. Adding &amp; dropping columns/rows
```python
df["age_group"] = df["age"].apply(lambda a: "young" if a < 25 else "adult")  # new column from a function
df.drop("age_group", axis=1)          # drop a COLUMN (axis=1)
df.drop(0, axis=0)                     # drop a ROW (axis=0), by its label
df.drop_duplicates()                   # drop fully duplicate rows
```

> 🇧🇩 **সহজ বাংলায়:** নতুন কলাম বানানো সহজ — `df["new_column"] = ...` লিখলেই হলো; `.apply()` দিয়ে প্রতিটা মানের ওপর একটা function চালিয়ে নতুন কলাম বানানো যায় (যেমন বয়স থেকে "young"/"adult")। মুছতে `.drop()` — মনে রাখো: `axis=1` মানে কলাম মোছা, `axis=0` মানে row মোছা। NumPy-র সেই axis-এর ধারণাটাই এখানে ফিরে এলো!

## 6. Duplicates &amp; missing data — the actual "cleaning" part
```python
df.duplicated()                # True/False per row — is this a repeat of an earlier row?
df.drop_duplicates(subset=["name"])   # duplicate check on JUST the name column

df.isna()                       # True/False per cell — is this missing?
df["response"].isna().sum()     # HOW MANY missing values in this column
df.dropna()                     # drop any row with a missing value (use carefully!)
df["response"].fillna(df["response"].mean())   # fill missing values with the column average
```
🔑 **Why this matters:** a real survey dataset (CESHK's, or anyone's) ALWAYS has duplicate submissions and skipped questions. `.duplicated()` + `.isna()` are the first two commands you run on any real dataset, before any analysis.

> 🇧🇩 **সহজ বাংলায়:** আসল সার্ভে ডেটা কখনোই পরিষ্কার আসে না — কেউ ভুলে ফর্ম দুইবার জমা দেয় (duplicate), কেউ দু-একটা প্রশ্ন এড়িয়ে যায় (missing)। তাই যেকোনো নতুন ডেটাতে সবার আগে `.duplicated()` আর `.isna().sum()` চালাও। আর খালি ঘর মুছবে নাকি গড়/median দিয়ে ভরবে — সেটা ভেবেচিন্তে ঠিক করো; `dropna()` অসাবধানে চালালে অনেক দরকারি ডেটাও খেয়ে ফেলতে পারে!

## 7. DateTime handling
```python
df["submitted_at"] = pd.to_datetime(df["submitted_at"])   # string → real datetime object
df["year"] = df["submitted_at"].dt.year
df["month"] = df["submitted_at"].dt.month
df[df["submitted_at"] > "2026-08-01"]        # filter by date, string comparison works once converted
```

> 🇧🇩 **সহজ বাংলায়:** CSV ফাইলে তারিখ আসে সাধারণ text হিসেবে — কম্পিউটার জানেই না ওটা তারিখ! `pd.to_datetime()` সেই text-কে আসল datetime object বানিয়ে দেয়। তারপরই `.dt.year`, `.dt.month` দিয়ে বছর-মাস আলাদা করা যায়, আর তারিখ দিয়ে filter-ও চলে — যেমন "আগস্টের পরের সব সার্ভে উত্তর দেখাও।"

## 8. GroupBy — the "pivot table" operation
```python
df.groupby("age_group")["response"].mean()
# age_group
# adult    4.2
# young    3.8

df.groupby("age_group").agg({"response": "mean", "name": "count"})
#            response  name
# age_group
# adult          4.2     15
# young          3.8     10
```
**Reads as:** "split the rows into groups by `age_group`, then compute the average `response` (or count of `name`) WITHIN each group." This is Pandas' equivalent of SQL's `GROUP BY` — used constantly to summarize survey results by category (age group, gender, region...).

> 🇧🇩 **সহজ বাংলায়:** groupby মানে ভাগ করে হিসাব করা। ধরো ক্লাসের রেজাল্ট থেকে ছেলে আর মেয়েদের আলাদা গড় বের করতে চাও — groupby("gender") আগে সবাইকে দলে ভাগ করে, তারপর প্রতিটা দলের ভেতরে mean() চালায়। সার্ভে রিপোর্টের "বয়সভেদে গড় উত্তর" বা "বিভাগভেদে কতজন" — সবই এই এক লাইনের কাজ। খেয়াল করো, Excel-এর pivot table-ও ঠিক এটাই করে।

---

## 🎓 Recap
- Series = one labeled column; DataFrame = a full table (spreadsheet/SQL table)
- `.loc` = label-based access; `.iloc` = position-based access
- Boolean masking (`df[condition]`) filters rows — Pandas' `WHERE` clause
- `.duplicated()` and `.isna()` are the first checks on any real dataset — always run them before analysis
- `.groupby()` splits data into categories and aggregates within each — Pandas' `GROUP BY`

✅ **Before Lesson 3 (Matplotlib):** load a CSV of your own (or make a small one), run `.info()`, check for duplicates and missing values, and group by one column to compute a mean.

> 🇧🇩 **সহজ বাংলায়:** মূল কথা — Pandas হলো কোডে চালানো Excel: ডেটা পড়ো (`read_csv`), চোখ বুলাও (`.head()`, `.info()`), ময়লা সাফ করো (duplicates + missing), তারপর groupby দিয়ে সারাংশ বের করো। নিচের ছোট অনুশীলনটা নিজের বানানো একটা CSV দিয়ে করে ফেলো — এটা করলেই CESHK-এর আসল সার্ভে ডেটা ক্লিনিং-এর জন্য তুমি প্রস্তুত।
