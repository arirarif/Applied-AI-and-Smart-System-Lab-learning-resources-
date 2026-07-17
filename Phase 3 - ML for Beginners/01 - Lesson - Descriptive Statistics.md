# 01 — Lesson: Descriptive Statistics

⭐ This lesson overlaps your **research stats ladder S1–S4** directly — one effort, two payoffs: it's both an ML foundation AND literal CESHK/SME analysis skill.

🇧🇩 **সহজ বাংলায়:** এই লেসন একসাথে দুই কাজ করে — ML-এর ভিত্তি, আর CESHK/SME পেপারের আসল অ্যানালাইসিস স্কিল।

---

## 1. Population vs Sample — the distinction everything else depends on
- **Population** — EVERY member of the group you care about (all university students in Bangladesh). Rarely fully measurable.
- **Sample** — a smaller subset you actually collect data from (the 300 students who filled your survey), used to ESTIMATE the population.

**Notation split (used constantly in papers and stats software):**
| | Population | Sample |
|---|---|---|
| Mean | μ (mu) | x̄ ("x-bar") |
| Standard deviation | σ (sigma) | s |
| Size | N | n |

🔑 **Why this matters:** you almost NEVER measure the population directly — your CESHK survey is a sample, and every statistic you compute from it is an ESTIMATE of the true population value, with some uncertainty. This is the entire reason hypothesis testing (GCIRAI Class 07) exists.

> 🇧🇩 **সহজ বাংলায়:** ধরো তুমি জানতে চাও বাংলাদেশের সব university student দিনে কত ঘণ্টা পড়ে — সবাইকে জিজ্ঞেস করা অসম্ভব, তাই ৩০০ জনকে survey করলে। এই "সবাই" হলো population, আর তোমার ৩০০ জন হলো sample। Sample থেকে যে সংখ্যা পাও (x̄, s, n) সেটা আসল population-এর সংখ্যার (μ, σ, N) একটা estimate মাত্র — একদম exact না। মনে রাখো: symbol আলাদা কারণ জিনিস দুইটা আলাদা!

## 2. Mean, median, mode — three ways to say "typical"
Dataset: exam scores `[55, 60, 60, 70, 95]`
```
Mean   = (55+60+60+70+95) / 5 = 340/5 = 68        ← average; sensitive to outliers
Median = 60                                        ← the MIDDLE value when sorted (already sorted here)
Mode   = 60                                        ← the MOST FREQUENT value
```
🔑 **Why the mean can mislead:** the 95 pulls the mean up to 68, even though 4 of 5 students scored ≤70. **This is why median is often reported alongside mean for skewed data (like income, response times)** — the median isn't dragged around by extreme values.

> 🇧🇩 **সহজ বাংলায়:** Mean হলো সাধারণ গড়, median হলো সাজানো লিস্টের মাঝের সংখ্যা, আর mode হলো যেটা সবচেয়ে বেশিবার এসেছে। খেয়াল করো — ক্লাসের ৫ জনের মধ্যে ৪ জনই ৭০-এর নিচে পেয়েছে, কিন্তু একজন ৯৫ পাওয়ায় mean টেনে ৬৮-তে উঠে গেছে! এজন্যই income-এর মতো ডেটায় (যেখানে দু-একজন কোটিপতি থাকে) median বেশি ভরসার — extreme value median-কে টানতে পারে না।

## 3. Variance &amp; Standard Deviation — measuring spread
Same dataset, mean = 68:
```
Deviations from mean: (55-68), (60-68), (60-68), (70-68), (95-68)
                     = -13, -8, -8, 2, 27

Squared deviations: 169, 64, 64, 4, 729

Variance = sum of squared deviations / n = (169+64+64+4+729) / 5 = 1030/5 = 206
Standard deviation = √variance = √206 ≈ 14.35
```
🔑 **Why squaring:** raw deviations always sum to ~0 (positives and negatives cancel) — squaring forces everything positive so spread doesn't cancel itself out. This is the EXACT same "squared error" idea from the loss functions in your Deep Learning Phase 1 lesson — one concept, two fields.

**Reading standard deviation:** a small SD means values cluster tightly around the mean; a large SD means they're spread out. Directly feeds into the z-scores and normal distribution from Phase 0's Probability lesson — `SD = σ` is literally the same symbol.

> 🇧🇩 **সহজ বাংলায়:** ধরো দুই ব্যাটসম্যানের গড় রান দুজনেরই ৪০ — কিন্তু একজন প্রতি ম্যাচে ৩৫-৪৫ করে (ছোট standard deviation, ভরসা করা যায়), আরেকজন কোনোদিন ০ কোনোদিন ১০০ (বড় SD, অনিশ্চিত)। Variance আর SD মাপে ডেটা mean থেকে গড়ে কতটা ছড়ানো। আর squaring করা হয় কারণ plus-minus deviation গুলো এমনিতে যোগ করলে কাটাকাটি হয়ে প্রায় শূন্য হয়ে যায় — square করলে সব positive হয়ে যায়।

## 4. Percentiles — where does a value rank?
The **Pth percentile** is the value below which P% of the data falls. "You scored in the 90th percentile" = you did better than 90% of everyone.
```
Sorted data: [55, 60, 60, 70, 95]
Median = 50th percentile = 60
```
Quartiles are specific percentiles: **Q1 = 25th percentile**, **Q2 = 50th percentile (= median)**, **Q3 = 75th percentile**.

> 🇧🇩 **সহজ বাংলায়:** Percentile মানে — তুমি কতজনের চেয়ে এগিয়ে আছো। SSC-তে "৯০th percentile" মানে তুমি ৯০% পরীক্ষার্থীর চেয়ে ভালো করেছ — এটা তোমার মার্ক না, তোমার অবস্থান (rank)। আর quartile হলো ডেটাকে চার ভাগে ভাগ করার তিনটা দাগ: Q1 (২৫%), Q2 (৫০%, মানে median-ই), Q3 (৭৫%)।

## 5. Boxplot — visualizing the 5-number summary in one picture
A boxplot draws: minimum, Q1, median (Q2), Q3, maximum — plus flags any **outliers** (points far outside the normal range).
```
        Q1        median       Q3
min |----[=========|=========]----| max
         ← the "box" = the middle 50% of the data (Q1 to Q3, called the IQR) →
```
**Outlier rule of thumb:** any point more than `1.5 × IQR` (Q3−Q1) beyond Q1 or Q3 is typically flagged as an outlier and worth investigating (data entry error? a genuinely unusual respondent?) before deciding whether to keep or exclude it.

🔑 **Why this matters for CESHK/SME:** a boxplot of survey responses per group (e.g., Likert scores by institution type) is often the FIRST chart in a results section — it shows the spread and outliers at a glance, before any hypothesis test confirms whether group differences are statistically significant.

> 🇧🇩 **সহজ বাংলায়:** Boxplot হলো এক ছবিতে পুরো ডেটার গল্প — minimum, Q1, median, Q3, maximum সব একসাথে। মাঝের বাক্সটা হলো ডেটার মাঝের ৫০% (একে IQR বলে)। আর যে point-গুলো বাক্স থেকে অনেক দূরে (1.5 × IQR-এর বাইরে) সেগুলো outlier — ধরো সবার রিকশা ভাড়া ৩০-৫০ টাকা, একজন লিখেছে ৫০০০ — হয় টাইপো, নয়তো সত্যিই অস্বাভাবিক কিছু, আগে check করো তারপর সিদ্ধান্ত নাও।

---

## 🎓 Recap
- Population (μ, σ, N) is the whole group; sample (x̄, s, n) is what you actually measure — every sample stat ESTIMATES a population value
- Mean is sensitive to outliers; median is not — report both for skewed data
- Variance/SD measure spread using squared deviations — the same "squared error" idea as ML loss functions
- Percentiles rank a value against the rest of the data; quartiles (Q1/Q2/Q3) split data into four equal parts
- A boxplot visualizes the 5-number summary + outliers in one picture — a standard first chart for survey results

✅ **Before Lesson 2:** compute the mean, median, and standard deviation of a small dataset of your own (5-10 numbers) by hand, then sketch its boxplot.

> 🇧🇩 **সহজ বাংলায়:** এই লেসনের মূল কথা — ডেটাকে সংখ্যায় সংক্ষেপ করা: "typical" মান কত (mean/median/mode), কতটা ছড়ানো (variance/SD), আর কে কোথায় দাঁড়িয়ে (percentile/boxplot)। মনে রাখো, এগুলোই যেকোনো ডেটা অ্যানালাইসিস বা ML প্রজেক্টের প্রথম ধাপ। এখনই নিজের ৫-১০টা সংখ্যা (যেমন গত সপ্তাহের মোবাইল রিচার্জ) নিয়ে হাতে-কলমে হিসাব করে ফেলো — হাতে করলেই মাথায় বসবে।
