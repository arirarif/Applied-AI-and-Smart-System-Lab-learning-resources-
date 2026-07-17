# 03 — Lesson: Matplotlib — Turning Tables into Pictures

🇧🇩 **সহজ বাংলায়:** সংখ্যার টেবিলকে ছবিতে রূপান্তর — একনজরে যা বোঝা কঠিন, গ্রাফে সহজ।

---

## 1. The basic anatomy of every plot
```python
import matplotlib.pyplot as plt

plt.plot([1, 2, 3], [10, 20, 15])   # x-values, y-values
plt.title("My First Plot")
plt.xlabel("X axis")
plt.ylabel("Y axis")
plt.show()                           # renders the plot
```
Every chart type below follows this same pattern: call a plotting function, add labels/title, `plt.show()`.

> 🇧🇩 **সহজ বাংলায়:** প্রতিটা গ্রাফের রেসিপি একই: plot function ডাকো → title আর label দাও → `plt.show()` দিয়ে দেখাও। এই প্যাটার্নটা একবার শিখে ফেললে বাকি সব chart শুধু function-এর নাম বদলানোর ব্যাপার — plot, scatter, hist, bar, pie। ভাতের রেসিপি জানলে যেমন খিচুড়ি রাঁধা সহজ হয়ে যায়!

## 2. Line chart — trends over a continuous axis (usually time)
```python
weeks = [1, 2, 3, 4, 5]
survey_responses = [12, 19, 25, 31, 40]

plt.plot(weeks, survey_responses, marker="o")
plt.title("Survey Responses Over Time")
plt.xlabel("Week")
plt.ylabel("Responses collected")
plt.show()
```
**Use when:** showing how something changes over a continuous sequence — data collection progress, training loss over epochs (you'll use this constantly in the Deep Learning folder to watch a model's loss curve).

> 🇧🇩 **সহজ বাংলায়:** line chart দেখায় সময়ের সাথে কোনো কিছু কীভাবে বদলাচ্ছে — যেমন সপ্তাহে সপ্তাহে সার্ভের উত্তর বাড়ছে কি না। ক্রিকেট ম্যাচের run rate গ্রাফটা ভাবো — ওটাও আসলে একটা line chart! পরে Deep Learning-এ model-এর loss কমছে কি না দেখতেও এই chart-ই আঁকবে।

## 3. Scatter plot — the relationship between TWO variables
```python
study_hours = [2, 4, 5, 7, 8, 3]
exam_scores = [55, 68, 70, 85, 90, 60]

plt.scatter(study_hours, exam_scores)
plt.title("Study Hours vs Exam Score")
plt.xlabel("Study Hours (IV)")
plt.ylabel("Exam Score (DV)")
plt.show()
```
🔑 **Direct connection to GCIRAI Class 04:** a scatter plot is the visual version of exactly what you learned about IV/DV relationships — each dot is one data point, and the overall pattern (upward slope = positive relationship) is what correlation and regression (Phase 3) will measure numerically.

> 🇧🇩 **সহজ বাংলায়:** scatter plot-এ প্রতিটা dot হলো একজন মানুষ বা একটা ডেটা পয়েন্ট — যেমন এক ছাত্রের (পড়ার ঘণ্টা, পরীক্ষার নম্বর) জোড়া। খেয়াল করো, dot-গুলো যদি উপরের দিকে উঠতে থাকে, মানে পড়ার ঘণ্টা বাড়লে নম্বরও বাড়ে — সম্পর্কটা positive। দুইটা variable-এর মধ্যে সম্পর্ক আছে কি না, চোখে দেখার সবচেয়ে সহজ উপায় এটাই।

## 4. Histogram — the SHAPE of one variable's distribution
```python
ages = [22, 23, 23, 24, 24, 24, 25, 25, 26, 30]

plt.hist(ages, bins=5)
plt.title("Age Distribution")
plt.xlabel("Age")
plt.ylabel("Count")
plt.show()
```
🔑 **Direct connection to the Probability lesson (Phase 0):** a histogram is how you SEE whether real data actually looks like a normal distribution (bell curve) or not — the first check before applying any statistical test that assumes normality.

> 🇧🇩 **সহজ বাংলায়:** histogram দেখায় একটা সংখ্যার ভিড় কোথায় জমেছে — যেমন সার্ভেতে বেশিরভাগ মানুষের বয়স কি ২৩-২৫-এর মধ্যে, নাকি ছড়িয়ে-ছিটিয়ে? `bins` মানে কয়টা ভাগে সংখ্যাগুলো ভাগ করবে। আকারটা যদি মাঝখানে উঁচু, দুই পাশে ঢালু (bell curve) হয়, তাহলে বোঝা যায় ডেটা normal distribution-এর কাছাকাছি — অনেক statistical test-এর আগে এটাই প্রথম চেক।

## 5. Bar chart — comparing CATEGORIES
```python
categories = ["Strongly Disagree", "Disagree", "Neutral", "Agree", "Strongly Agree"]
counts = [2, 5, 10, 25, 18]

plt.bar(categories, counts)
plt.title("Survey: 'AI improves my learning'")
plt.xticks(rotation=30)   # tilt labels so long category names don't overlap
plt.show()
```
**Use when:** comparing counts/values ACROSS distinct categories (Likert scale responses, counts per demographic group) — this is the standard chart for summarizing categorical survey data.

> 🇧🇩 **সহজ বাংলায়:** bar chart হলো আলাদা আলাদা ক্যাটাগরি তুলনার জন্য — যেমন সার্ভেতে কতজন "Agree" আর কতজন "Disagree" দিল, সেটা পাশাপাশি লাঠির উচ্চতায় দেখা। Likert scale (১-৫) ডেটা দেখানোর standard chart এটাই। ছোট টিপ: লম্বা লেবেলগুলো একটার সাথে আরেকটা লেগে গেলে `xticks(rotation=30)` দিয়ে কাত করে দাও।

## 6. Pie chart — proportions of a WHOLE (use sparingly)
```python
labels = ["Public University", "Private University", "Other"]
sizes = [45, 40, 15]

plt.pie(sizes, labels=labels, autopct="%1.1f%%")
plt.title("Respondents by Institution Type")
plt.show()
```
⚠️ **Known weakness:** humans are worse at comparing angles/areas than bar heights — pie charts with more than 3-4 slices become hard to read at a glance. Reach for a bar chart instead unless you specifically need to emphasize "these parts make up ONE whole."

> 🇧🇩 **সহজ বাংলায়:** pie chart শুধু তখনই ব্যবহার করো যখন বলতে চাও "এই টুকরোগুলো মিলে একটা পূর্ণ জিনিস" — যেমন সব উত্তরদাতার কত ভাগ public আর কত ভাগ private university-র। কিন্তু মনে রাখো, মানুষের চোখ কোণ/ক্ষেত্রফল তুলনায় কাঁচা — টুকরো ৩-৪টার বেশি হলে সব গুলিয়ে যায়। সন্দেহ হলে bar chart-ই নিরাপদ পথ।

## 7. Quick decision guide
| You want to show... | Use |
|---|---|
| A trend over time/sequence | **Line chart** |
| The relationship between two numeric variables (IV vs DV) | **Scatter plot** |
| The distribution/shape of one numeric variable | **Histogram** |
| Comparing values across categories | **Bar chart** |
| Proportions of a whole (3-4 slices max) | **Pie chart**, sparingly |

> 🇧🇩 **সহজ বাংলায়:** এই টেবিলটা প্রিন্ট করে ডেস্কে রাখার মতো জিনিস! মনে রাখার সহজ সূত্র: সময়ের সাথে বদল = line, দুই variable-এর সম্পর্ক = scatter, একটা variable-এর ছড়াছড়ি = histogram, ক্যাটাগরি তুলনা = bar। chart বাছাই ভুল হলে সঠিক ডেটাও ভুল গল্প বলে — তাই আঁকার আগে এক সেকেন্ড ভাবো, "আমি আসলে কী দেখাতে চাই?"

---

## 🎓 Recap
- Every plot follows the same pattern: plot function → labels/title → `plt.show()`
- Line = trends over time; Scatter = relationship between two variables (IV/DV from Class 04)
- Histogram = the shape of one variable's distribution (checking for normality, from the Probability lesson)
- Bar = comparing categories; Pie = proportions of a whole, used sparingly

✅ **Before the Titanic project:** plot a histogram of one numeric column and a bar chart of one categorical column from any small dataset (even a hand-typed one).

> 🇧🇩 **সহজ বাংলায়:** সারমর্ম — সব plot-এর রেসিপি এক (function → label → show), আসল স্কিল হলো সঠিক chart বাছাই করা। এখনই ছোট একটা ডেটা দিয়ে (হাতে টাইপ করা হলেও চলবে) একটা histogram আর একটা bar chart এঁকে ফেলো — এই দুটোই Titanic প্রজেক্টে সরাসরি লাগবে। এঁকে ফেললেই তুমি প্রজেক্টের জন্য তৈরি!
