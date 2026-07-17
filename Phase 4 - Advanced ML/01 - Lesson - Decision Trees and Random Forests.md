# 01 — Lesson: Decision Trees &amp; Random Forests

🇧🇩 **সহজ বাংলায়:** Decision Tree মানে একগুচ্ছ yes/no প্রশ্ন দিয়ে সিদ্ধান্ত নেওয়া — Random Forest মানে অনেকগুলো ট্রি একসাথে ভোট দেওয়া।

---

## 1. Decision Tree — a flowchart of yes/no questions
A decision tree splits data repeatedly on the FEATURE that best separates the classes, building a flowchart: "Is Age > 30? → Is Income > 50k? → ... → Predict."

> 🇧🇩 **সহজ বাংলায়:** Decision tree আসলে একটা প্রশ্ন-উত্তরের খেলা। ধরো ডাক্তার তোমাকে জিজ্ঞেস করছে — "জ্বর আছে? হ্যাঁ। কাশি আছে? না।" — প্রতিটা উত্তরে সে একটা সিদ্ধান্তের দিকে এগোয়। Tree-ও ঠিক তাই করে: প্রতিটা ধাপে ডেটাকে সবচেয়ে ভালোভাবে আলাদা করে এমন একটা feature নিয়ে yes/no প্রশ্ন করে, শেষে গিয়ে একটা prediction দেয়।

## 2. Entropy — measuring "mixed-up-ness"
**Entropy** measures how mixed a group of labels is: `0` = perfectly pure (all one class), `1` = maximally mixed (50/50 for two classes).
```
Entropy = -Σ p_i · log2(p_i)
```
**Worked example:** 10 samples, 6 "Yes", 4 "No":
```
Entropy = -(0.6)log2(0.6) - (0.4)log2(0.4)
        = -(0.6)(-0.737) - (0.4)(-1.322)
        = 0.442 + 0.529 = 0.971
```
0.971 is close to the maximum (1.0) — this group is quite mixed, a good candidate to split further.

> 🇧🇩 **সহজ বাংলায়:** Entropy মানে একটা দল কতটা "মেশানো" তার মাপ। ধরো একটা ক্লাসরুমে সবাই science-এর ছাত্র — দলটা pure, তাই entropy 0। আর অর্ধেক science, অর্ধেক commerce হলে পুরো মেশানো — entropy 1। উপরের হিসাবে 6 Yes আর 4 No মিলে 0.971 এসেছে — মানে দলটা প্রায় সর্বোচ্চ মেশানো, তাই একে আরও ভাগ করা দরকার।

## 3. Information Gain — which split is worth making?
A tree tries every possible feature split and picks the one that REDUCES entropy the most.

**Worked example:** splitting the 10 samples above by some feature into Group A (5 samples: 4 Yes, 1 No) and Group B (5 samples: 2 Yes, 3 No):
```
Entropy(A) = -(0.8)log2(0.8) - (0.2)log2(0.2) = 0.258 + 0.464 = 0.722
Entropy(B) = -(0.4)log2(0.4) - (0.6)log2(0.6) = 0.529 + 0.442 = 0.971

Weighted entropy after split = (5/10)(0.722) + (5/10)(0.971) = 0.361 + 0.486 = 0.846

Information Gain = Entropy(parent) - Weighted Entropy(children)
                  = 0.971 - 0.846 = 0.125
```
The tree tries EVERY feature this way and picks whichever gives the HIGHEST information gain at each step — that's the entire "learning" process for a decision tree.

> 🇧🇩 **সহজ বাংলায়:** Information gain মানে — একটা প্রশ্ন করলে জট কতটা কমল। ভাগ করার আগে entropy ছিল 0.971, ভাগ করার পর weighted হিসাবে 0.846 — তাই লাভ হলো 0.125। Tree প্রতিটা feature দিয়ে এভাবে ভাগ করে দেখে, আর যেটাতে সবচেয়ে বেশি gain হয় সেই প্রশ্নটাই বেছে নেয় — এটুকুই decision tree-র পুরো "শেখা"।

## 4. Depth tuning vs overfitting
A tree with unlimited depth can keep splitting until every leaf has exactly one sample — perfect on training data, terrible on new data (it's memorized noise, not learned patterns). **`max_depth`** limits how many questions deep the tree can go:
```python
from sklearn.tree import DecisionTreeClassifier
model = DecisionTreeClassifier(max_depth=4)   # a shallower tree generalizes better
```
🔑 **The same overfitting warning from Phase 3's polynomial regression** — more flexibility isn't automatically better; always check train vs. test accuracy, not just train accuracy.

> 🇧🇩 **সহজ বাংলায়:** ধরো একজন ছাত্র পুরনো প্রশ্নব্যাংকের প্রতিটা উত্তর হুবহু মুখস্থ করে ফেলল — প্র্যাকটিস পরীক্ষায় ১০০ পাবে, কিন্তু নতুন প্রশ্ন এলেই ফেল। সীমাহীন depth-এর tree ঠিক এই মুখস্থ-করা ছাত্র — training data মুখস্থ করে, নতুন data-য় ব্যর্থ হয়। `max_depth` দিয়ে প্রশ্নের গভীরতা সীমিত রাখলে tree নিয়ম শেখে, মুখস্থ করে না — এটাই overfitting ঠেকানোর উপায়।

## 5. Random Forest — many trees, one vote
A **Random Forest** trains MANY decision trees (often hundreds), each on a random subset of the data and features, then combines their predictions by majority vote (classification) or averaging (regression). This technique is called **bagging** (bootstrap aggregating).
```python
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier(n_estimators=100, max_depth=5)
```
🔑 **Why this beats a single tree:** any ONE tree can overfit to quirks in its training data, but averaging many DIFFERENT trees (each seeing slightly different data) cancels out individual mistakes — the same statistical idea as averaging many noisy measurements to get a more reliable estimate.

> 🇧🇩 **সহজ বাংলায়:** একজন ডাক্তারের ভুল হতে পারে, কিন্তু ১০০ জন ডাক্তার ভোট দিয়ে সিদ্ধান্ত নিলে ভুলের সম্ভাবনা অনেক কমে। Random forest ঠিক এটাই — শতখানেক আলাদা tree বানায় (প্রতিটা ডেটার ভিন্ন ভিন্ন অংশ দেখে), তারপর সবাই মিলে ভোট দেয়। একেকটা tree-র ভুল একেক দিকে হয়, তাই গড় করলে ভুলগুলো কেটে যায় — এই কৌশলটার নাম bagging।

## 6. Decision Tree vs Random Forest — comparison
| | Decision Tree | Random Forest |
|---|---|---|
| Speed | Fast to train, fast to predict | Slower (many trees) |
| Overfitting risk | High (without depth limits) | Much lower (averaging cancels noise) |
| Interpretability | Easy to visualize/explain (it's just a flowchart) | Harder — hundreds of trees combined |
| Typical accuracy | Good baseline | Usually better |

**Use a single Decision Tree when:** you need to EXPLAIN the decision to someone (a flowchart is intuitive). **Use Random Forest when:** you care more about accuracy than explainability.

> 🇧🇩 **সহজ বাংলায়:** মনে রাখো সহজ নিয়মটা: কাউকে বুঝিয়ে বলতে হবে কেন মডেল এই সিদ্ধান্ত নিল — তাহলে decision tree নাও, কারণ ফ্লোচার্ট দেখানো সহজ। আর শুধু ভালো accuracy দরকার, ব্যাখ্যা নয় — তাহলে random forest, কারণ অনেক tree-র ভোট সাধারণত একটা tree-র চেয়ে ভালো ফল দেয়।

---

## 🎓 Recap
- Entropy measures how mixed a group's labels are (0 = pure, 1 = maximally mixed)
- Information gain = how much a split reduces entropy — the tree picks the split with the highest gain at each step
- Unlimited-depth trees overfit; `max_depth` controls the tradeoff, same principle as Phase 3's polynomial regression warning
- Random Forest = many trees + bagging + majority vote — usually beats a single tree on accuracy, at the cost of interpretability

✅ **Before Lesson 2 (SVM):** compute entropy for a small dataset of your own (any 2-class split), and explain in one sentence why averaging many trees reduces overfitting.

> 🇧🇩 **সহজ বাংলায়:** পুরো লেসনের সারকথা: entropy মাপে জট, information gain মাপে কোন প্রশ্নে জট বেশি কমে, `max_depth` মুখস্থবিদ্যা আটকায়, আর random forest অনেক tree-র ভোটে ভুল কমায়। পরের লেসনে যাওয়ার আগে নিজে একটা ছোট entropy হিসাব করে দেখো — হাতে হিসাব করলেই ব্যাপারটা মাথায় গেঁথে যাবে।
