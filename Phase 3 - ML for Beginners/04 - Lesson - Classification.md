# 04 — Lesson: Logistic Regression, KNN &amp; Naive Bayes

Regression predicts a NUMBER; classification predicts a CATEGORY. Three different strategies for doing that, each with a completely different idea underneath.

🇧🇩 **সহজ বাংলায়:** Regression সংখ্যা বলে, classification ক্যাটেগরি বলে — এই তিনটা পদ্ধতি ক্যাটেগরি বলার তিনটা আলাদা কৌশল।

---

## 1. Logistic regression — Deep Learning's sigmoid, one more time
Despite the name, this is a CLASSIFICATION algorithm. It computes a weighted sum (exactly like Lesson 3's regression), then squashes it through a **sigmoid** — the same function from your Deep Learning Foundations lesson — to get a probability between 0 and 1.
```python
z = w1·x1 + w2·x2 + b       # same weighted sum as always
p = sigmoid(z)                # squash into a probability, 0 to 1
prediction = 1 if p >= 0.5 else 0   # decision boundary at 0.5
```
**Worked example:** `z = 1.4` (same number from the Deep Learning Foundations worked example) → `sigmoid(1.4) ≈ 0.802` → since `0.802 ≥ 0.5`, predict class **1**.

🔑 **Direct connection:** logistic regression IS a single neuron with a sigmoid activation — literally one row of a neural network. Everything from the Deep Learning lessons (weighted sums, sigmoid, gradient descent training) applies here unchanged.

> 🇧🇩 **সহজ বাংলায়:** নাম "regression" হলেও এটা আসলে classification-এর জন্য — মানে হ্যাঁ/না টাইপ উত্তর দেয় (spam কি না, pass করবে কি না)। কৌশলটা: আগের লেসনের মতোই weighted sum করো, তারপর sigmoid দিয়ে সেটাকে 0 থেকে 1-এর মধ্যে একটা probability বানাও — 0.5-এর বেশি হলে "হ্যাঁ", কম হলে "না"। মজার ব্যাপার — এটাই neural network-এর একটা neuron, পুরো deep learning এই ছোট্ট জিনিসটারই বিশাল version!

## 2. KNN (K-Nearest Neighbors) — "you are who your neighbors are"
No training/formula at all — KNN classifies a new point by looking at its `k` CLOSEST points in the training data and taking a majority vote.

**Worked example:** training points `(1,1)→A, (2,1)→A, (4,4)→B, (5,5)→B`. Classify a new point `(2,2)` with `k=3`:
```
Distance to (1,1) = √[(2-1)² + (2-1)²] = √2      ≈ 1.41
Distance to (2,1) = √[(2-2)² + (2-1)²] = √1      = 1.00
Distance to (4,4) = √[(2-4)² + (2-4)²] = √8      ≈ 2.83
Distance to (5,5) = √[(2-5)² + (2-5)²] = √18     ≈ 4.24

3 nearest: (2,1)→A [1.00], (1,1)→A [1.41], (4,4)→B [2.83]
Majority vote: 2 A's, 1 B → predict A
```
🔑 **Choosing k matters:** small `k` (e.g. 1) is sensitive to noise/outliers; large `k` smooths the decision but can blur real boundaries between classes. Try a few values and compare, don't just guess one.

> 🇧🇩 **সহজ বাংলায়:** KNN-এর দর্শন একদম মহল্লার মতো — "তুমি কেমন, তোমার প্রতিবেশীরাই বলে দেয়!" নতুন point এলে তার সবচেয়ে কাছের k-টা পুরনো point দেখো, তারা যে দলে বেশি, নতুনটাও সেই দলে। কোনো training-ই লাগে না, শুধু distance মাপা আর ভোট গোনা। খেয়াল করো — k ছোট হলে (যেমন 1) একটা outlier-ই ভুল করাতে পারে, আবার k খুব বড় হলে দলের সীমানা ঘোলা হয়ে যায় — তাই কয়েকটা k try করে দেখো।

## 3. Naive Bayes — probability, updated by evidence
Based on **Bayes' Theorem**: given some evidence, update your belief about a category. "Naive" because it assumes every piece of evidence is INDEPENDENT of the others (rarely fully true, but works surprisingly well in practice — especially for text classification).

**Worked example — spam detection:** `P(spam) = 0.4` (40% of emails are spam), `P("free"|spam) = 0.7` (70% of spam emails contain "free"), `P("free"|not spam) = 0.1`. Given an email contains "free", what's the probability it's spam?
```
Bayes' theorem: P(spam|"free") = P("free"|spam) × P(spam) / P("free")

P("free") = P("free"|spam)×P(spam) + P("free"|not spam)×P(not spam)
          = (0.7 × 0.4) + (0.1 × 0.6)
          = 0.28 + 0.06 = 0.34

P(spam|"free") = 0.28 / 0.34 ≈ 0.824  (82.4%)
```
Seeing the word "free" pushes the spam probability from a 40% baseline up to 82.4%. Naive Bayes does this for EVERY word in an email simultaneously (multiplying each word's contribution, assuming independence), then classifies based on whichever category ends up more probable.

> 🇧🇩 **সহজ বাংলায়:** Bayes' theorem মানে — নতুন প্রমাণ দেখে পুরনো বিশ্বাস আপডেট করা। ধরো তুমি জানো ৪০% email spam হয়; এখন একটা email-এ "free" শব্দটা দেখলে — যেহেতু spam-এ "free" অনেক বেশি থাকে, তোমার সন্দেহ ৪০% থেকে লাফিয়ে ৮২%-এ উঠে যায়। "Naive" বলা হয় কারণ এটা ধরে নেয় প্রতিটা শব্দ একে অপরের থেকে independent — বাস্তবে পুরোপুরি সত্যি না, তবু text classification-এ দারুণ কাজ করে।

## 4. Evaluating classification — beyond accuracy
Regression had MAE/MSE/R² (Lesson 3); classification uses a **confusion matrix**:
```
                 Predicted: No    Predicted: Yes
Actual: No       True Negative    False Positive
Actual: Yes      False Negative   True Positive
```
- **Accuracy** = (correct predictions) / (total) — misleading on imbalanced data (99% accuracy is meaningless if 99% of cases are "No" anyway)
- **Precision** = of everything predicted "Yes", how much was ACTUALLY yes? (matters when false positives are costly)
- **Recall** = of everything ACTUALLY "Yes", how much did you catch? (matters when false negatives are costly — e.g. missing a real disease case)

🔑 **Why this matters:** always report more than accuracy, especially on real (often imbalanced) datasets — a model that just predicts the majority class every time can still look "accurate."

> 🇧🇩 **সহজ বাংলায়:** ধরো একটা রোগ ১০০ জনে মাত্র ১ জনের হয় — একটা "মডেল" যদি সবাইকে "সুস্থ" বলে দেয়, তার accuracy ৯৯%! কিন্তু সে আসল রোগীটাকেই miss করল — এজন্যই শুধু accuracy দেখা বিপজ্জনক। Precision বলে "যাদের 'হ্যাঁ' বললে, তার কতটা সত্যি ছিল", আর recall বলে "আসল 'হ্যাঁ'-গুলোর কতটা ধরতে পারলে"। রোগ ধরার মতো ক্ষেত্রে recall বেশি জরুরি — একটা রোগী miss করার দাম অনেক বড়।

---

## 🎓 Recap
- Logistic regression = a single sigmoid neuron — same math as Deep Learning's Foundations lesson, used for classification
- KNN classifies by majority vote among the k closest training points — no formula, just distance
- Naive Bayes updates probability using evidence via Bayes' theorem, assuming independence between features
- Accuracy alone can mislead — precision and recall (from the confusion matrix) tell the fuller story

✅ **Before the comparison project:** classify one new point by hand using KNN with k=3 on a small dataset of your own, and compute P(class|evidence) by hand using Naive Bayes on a simple 2-outcome example.

> 🇧🇩 **সহজ বাংলায়:** তিনটা কৌশল, তিন রকম মাথা — logistic regression হিসাব করে probability বের করে (একটা sigmoid neuron), KNN প্রতিবেশীদের ভোট নেয়, আর Naive Bayes প্রমাণ দেখে বিশ্বাস আপডেট করে। আর মূল্যায়নে মনে রাখো: শুধু accuracy না, precision আর recall-ও দেখো। এবার হাতে-কলমে একটা KNN আর একটা Bayes হিসাব নিজে করো — পরের প্রজেক্টে এই তিনটাকেই মুখোমুখি লড়াই করাবে!
