# Module 5 — Graphs, Logs & R-squared (Videos 32–36) ⭐

**Theme:** How to *show* data honestly, the log transform that tames huge numbers, confidence intervals, and R² — the number that says "how much did my model explain?" R² and confidence intervals show up in almost every results table you'll ever write.

🇧🇩 **থিম:** data-কে সৎভাবে কীভাবে *দেখাবে*, log রূপান্তর যা বিশাল সংখ্যাকে সামলায়, confidence interval, আর R² — যে সংখ্যা বলে "আমার model কতটা ব্যাখ্যা করল?" R² আর confidence interval তোমার প্রায় প্রতিটা results-টেবিলে আসবে।

---

### 32. Bar Charts Are Better than Pie Charts
⏱ 1:45 · [▶ watch](https://www.youtube.com/watch?v=RiEZ_hEf96A&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=32)

**Theory:** Human eyes compare *lengths* (bars) far more accurately than *angles/areas* (pie slices). So when you want readers to compare quantities, a bar chart communicates truthfully while a pie chart hides small differences. A tiny video with a big design lesson for your paper figures.

🇧🇩 **বাংলায়:** মানুষের চোখ *দৈর্ঘ্য* (bar) অনেক বেশি নিখুঁতভাবে তুলনা করে, *কোণ/ক্ষেত্রফল* (pie-এর টুকরো) নয়। তাই পরিমাণ তুলনা করাতে চাইলে bar chart সৎভাবে বোঝায়, pie chart ছোট পার্থক্য লুকিয়ে ফেলে। ছোট ভিডিও, কিন্তু তোমার পেপারের figure-এর জন্য বড় শিক্ষা।

**Key terms:** *bar chart* = দণ্ড-চিত্র · *pie chart* = বৃত্ত-চিত্র · *readability* = পাঠযোগ্যতা।

---

### 33. Boxplots Are Awesome
⏱ 2:33 · [▶ watch](https://www.youtube.com/watch?v=fHLhBnmwUM0&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=33)

**Theory:** A **boxplot** squeezes a whole distribution into one compact picture: the box spans the middle 50% (the interquartile range), the line inside is the median, the "whiskers" reach the typical range, and dots beyond are outliers. Perfect for comparing several groups side by side at a glance.

🇧🇩 **বাংলায়:** **Boxplot** একটা পুরো distribution-কে একটা ছোট্ট ছবিতে ধরে: box মাঝের ৫০% (interquartile range) দেখায়, ভেতরের রেখা median, "whisker"-গুলো স্বাভাবিক পরিসর ছোঁয়, আর তার বাইরের বিন্দুগুলো outlier। একনজরে কয়েকটা group পাশাপাশি তুলনা করার জন্য দারুণ।

**Key terms:** *boxplot* = বাক্স-চিত্র · *interquartile range (IQR)* = মাঝের ৫০% · *whisker* = বাহু · *outlier* = বিচ্ছিন্ন মান।

---

### 34. Logs (Logarithms), Clearly Explained
⏱ 15:37 · [▶ watch](https://www.youtube.com/watch?v=VSi0Z04fWj0&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=34)

**Theory:** A **logarithm** answers "what power do I raise the base to, to get this number?" Its superpower in statistics: it *compresses* huge ranges (1 to 1,000,000 becomes 0 to 6) and turns multiplication into addition. That's why log scales tame skewed data, and why log-likelihoods (Module 8) are easier to work with than raw likelihoods.

🇧🇩 **বাংলায়:** **Logarithm** উত্তর দেয় "base-কে কত ঘাত দিলে এই সংখ্যা পাব?" statistics-এ এর মহাশক্তি: এটা বিশাল পরিসরকে *সংকুচিত* করে (১ থেকে ১০,০০,০০০ হয়ে যায় ০ থেকে ৬) আর গুণকে যোগে বদলায়। এ কারণেই log scale হেলানো data সামলায়, আর এ কারণেই log-likelihood (Module ৮) কাঁচা likelihood-এর চেয়ে সহজ।

**Key terms:** *logarithm* = লগ (ঘাতের উল্টো) · *log scale* = লগ মাপনী · *compress range* = পরিসর সংকোচন।

---

### 35. Confidence Intervals, Clearly Explained ⭐
⏱ 6:42 · [▶ watch](https://www.youtube.com/watch?v=TqOeMYtOc1w&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=35)

**Theory:** A **confidence interval** is a range around your estimate that likely contains the true value — e.g. "mean score = 72, 95% CI [68, 76]." A 95% CI means: if you repeated the study many times, about 95% of such intervals would capture the truth. It communicates uncertainty far more honestly than a single number, and non-overlapping CIs hint at a real difference.

🇧🇩 **বাংলায়:** **Confidence interval** হলো তোমার অনুমানের চারপাশে এমন একটা পরিসর যা সম্ভবত আসল মান ধরে রাখে — যেমন "গড় নম্বর = ৭২, ৯৫% CI [৬৮, ৭৬]।" ৯৫% CI মানে: গবেষণাটা বহুবার করলে এমন প্রায় ৯৫% পরিসর সত্যকে ধরত। একটা মাত্র সংখ্যার চেয়ে এটা অনিশ্চয়তা অনেক সৎভাবে বোঝায়, আর দুই CI না-মিললে (overlap না করলে) আসল পার্থক্যের ইঙ্গিত দেয়।

**Key terms:** *confidence interval (CI)* = আস্থা-পরিসর · *95% CI* = ৯৫% আস্থা · *overlap* = মিলে যাওয়া। ⭐ CESHK results-এ লাগবে।

---

### 36. R-squared, Clearly Explained ⭐
⏱ 11:01 · [▶ watch](https://www.youtube.com/watch?v=2AQKmw14mHM&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=36)

**Theory:** **R² (R-squared)** tells you what *fraction of the variation* in your outcome your model explains, from 0 (explains nothing) to 1 (explains everything). R² = 0.7 means "my predictors account for 70% of the ups and downs; 30% is unexplained." It's the headline goodness-of-fit number for regression — but a high R² still doesn't prove causation.

🇧🇩 **বাংলায়:** **R² (R-squared)** বলে তোমার model ফলাফলের *ভিন্নতার কত ভাগ* ব্যাখ্যা করে, ০ (কিছুই নয়) থেকে ১ (সব) পর্যন্ত। R² = ০.৭ মানে "আমার predictor-গুলো ওঠানামার ৭০% ব্যাখ্যা করে; ৩০% অব্যাখ্যাত।" এটা regression-এর প্রধান "কতটা ভালো মিলল" সংখ্যা — তবে বড় R²-ও কারণ প্রমাণ করে না।

**Key terms:** *R-squared* = ব্যাখ্যাকৃত ভিন্নতার অনুপাত · *variation explained* = ব্যাখ্যাকৃত ওঠানামা · *goodness of fit* = কতটা ভালো মিলল। ⭐

---

✅ **Module 5 done-when:** you can explain, in Bangla, what a boxplot shows, what "95% confidence interval" means, and what R² = 0.6 tells you. Next: `06 - Linear & Multiple Regression.md`.
