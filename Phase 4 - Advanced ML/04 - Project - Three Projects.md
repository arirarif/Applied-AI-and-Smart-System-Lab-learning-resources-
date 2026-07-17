# 04 — Project: Student Performance · Credit Card Fraud · Phishing Classifier

Three separate projects, each pairing a different algorithm from Lessons 1-3 with a dataset suited to it.

🇧🇩 **এক কথায়:** তিনটা আলাদা প্রজেক্ট — প্রতিটায় Lesson ১-৩-এর ভিন্ন অ্যালগরিদম, ভিন্ন ডেটাসেটের সাথে।

---

## Project 1 — Student Performance Indicator 👀
**Why this one matters more than the others:** education data is YOUR research niche (CESHK: AI-driven adaptive learning; general interest in educational outcomes). This isn't just practice — it's directly adjacent to your actual field.

- **Dataset:** search Kaggle for "Student Performance" (several exist — pick one with enough features: study time, parental education, attendance, prior grades, etc.)
- **Approach:** start with Decision Tree/Random Forest (Lesson 1) to predict a performance category (pass/fail, or grade band) — trees are a natural fit here since you can INSPECT which features mattered most (`model.feature_importances_`), which is exactly the kind of insight a research discussion section wants
- **Stretch:** compare against SVM (Lesson 2) — does a non-linear kernel improve results, or is the relationship simple enough that a tree/linear model already captures it?

✅ **Done-when:** a working classifier, a feature-importance chart, and one paragraph connecting what the model found to your CESHK context (do the "important" features match what UTAUT/education literature would predict? Interesting either way — confirmation or a genuine surprise worth noting).

> 🇧🇩 **সহজ বাংলায়:** এই প্রজেক্টটা সবচেয়ে গুরুত্বপূর্ণ, কারণ education data-ই তোমার রিসার্চের জগৎ। Kaggle থেকে student performance ডেটাসেট নামাও, random forest দিয়ে pass/fail predict করো, তারপর `feature_importances_` দেখে বের করো কোন জিনিসগুলো (পড়ার সময়? উপস্থিতি? আগের রেজাল্ট?) সবচেয়ে বেশি প্রভাব ফেলে। ভাবো — SSC রেজাল্ট আগে থেকে আন্দাজ করার মতো ব্যাপার, কিন্তু এবার মডেল দিয়ে, আর মডেল নিজেই বলে দেবে কোন কারণটা আসল।

## Project 2 — Credit Card Fraud Detection
- **Dataset:** Kaggle's "Credit Card Fraud Detection" (the classic anonymized transaction dataset)
- **Key challenge — class imbalance:** fraud is RARE (often <1% of transactions). Accuracy alone is meaningless here (predicting "not fraud" every time gives ~99% accuracy while catching zero fraud) — this is the precision/recall lesson from Phase 3, Lesson 4, now with real stakes.
- **Approach:** Random Forest or SVM (Lessons 1-2) as the classifier; **stretch goal** — try DBSCAN (Lesson 3) to see if fraudulent transactions show up naturally as "noise" points density-based clustering flags.

✅ **Done-when:** a classifier trained, evaluated with precision/recall (NOT just accuracy), and a one-sentence explanation of why accuracy alone would be misleading on this dataset.

> 🇧🇩 **সহজ বাংলায়:** এখানে বড় শিক্ষাটা হলো class imbalance — ১০,০০০ লেনদেনের মধ্যে হয়তো ৫০টা fraud। মডেল চোখ বন্ধ করে সবসময় "fraud না" বললেও ৯৯% accuracy পেয়ে যাবে, অথচ একটা চোরও ধরবে না! তাই accuracy নয়, precision আর recall দিয়ে মাপবে — আসল fraud-গুলোর কতগুলো ধরতে পারলে, আর যাদের fraud বললে তারা সত্যিই fraud কি না। Stretch হিসেবে DBSCAN চালিয়ে দেখো fraud-গুলো নিজে থেকেই "noise" হয়ে ধরা পড়ে কি না।

## Project 3 — Phishing Classifier
- **Dataset:** search Kaggle for "Phishing Website" or "Phishing URL" datasets (several available, typically with URL-structure features: length, use of "@", HTTPS presence, etc.)
- **Approach:** this is a good candidate for comparing ALL THREE algorithm families side by side — Decision Tree/Random Forest, SVM, and (if you engineer 2 strong features) even a quick K-Means visualization to see if phishing/legitimate sites naturally separate in feature space
- **Stretch:** identify which 2-3 URL features are most predictive (feature importance again) — a nice concrete, explainable security insight

✅ **Done-when:** at least one trained classifier with evaluation metrics, and a short note on which features seemed most predictive of phishing.

> 🇧🇩 **সহজ বাংলায়:** Phishing মানে নকল ওয়েবসাইট বানিয়ে মানুষের password বা টাকা হাতিয়ে নেওয়া — মোবাইল ব্যাংকিং-এর নামে আসা ভুয়া SMS-এর লিংকের মতো। ডেটাসেটে URL-এর গঠন দেখে (লিংকটা অস্বাভাবিক লম্বা কি না, "@" আছে কি না, HTTPS আছে কি না) আসল-নকল চেনা শেখাবে। তিনটা algorithm পাশাপাশি চালিয়ে দেখো কোনটা ভালো করে — এই তুলনাটাই প্রজেক্টের আসল মজা, আর শেষে বলতে পারবে কোন ২-৩টা feature দেখে নকল সাইট সবচেয়ে সহজে চেনা যায়।

---

## 📌 All three, done-when checklist
- [ ] Student Performance: classifier + feature importances + CESHK-context paragraph
- [ ] Credit Card Fraud: classifier evaluated with precision/recall, imbalance explained
- [ ] Phishing Classifier: classifier + most-predictive features noted
- [ ] All three on GitHub, **each with its own README** (dataset source, approach, key result, one honest limitation)

🇧🇩 **সহজে:** তিনটা প্রজেক্টই GitHub-এ, প্রতিটার নিজস্ব README থাকবে — ডেটাসেট, পদ্ধতি, ফলাফল, আর একটা সৎ সীমাবদ্ধতা (limitation) লেখা থাকবে।
