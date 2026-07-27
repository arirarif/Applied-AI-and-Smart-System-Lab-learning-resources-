# Module 4 — Sampling, Standard Error & Bootstrapping (Videos 25–31)

**Theme:** Every estimate you make from a sample is a little uncertain. This module explains *how much* — the Central Limit Theorem, standard error, sample size, and the clever "bootstrap" trick that measures uncertainty using only your own data.

🇧🇩 **থিম:** নমুনা থেকে করা প্রতিটা অনুমানেই একটু অনিশ্চয়তা থাকে। এই module বলে *কতটা* — Central Limit Theorem, standard error, নমুনার আকার, আর চতুর "bootstrap" কৌশল যা শুধু তোমার নিজের data দিয়েই অনিশ্চয়তা মাপে।

---

### 25. The Central Limit Theorem, Clearly Explained ⭐
⏱ 7:35 · [▶ watch](https://www.youtube.com/watch?v=YAlJCEDH2uY&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=25)

**Theory:** The **Central Limit Theorem (CLT)** is statistics' magic trick: no matter what shape your original data has (skewed, weird, anything), the *averages* of repeated samples form a **normal distribution**. This is *why* so many tests assume normality — you're testing means, and means are normal by the CLT. It's the bridge that makes most of statistics work.

🇧🇩 **বাংলায়:** **Central Limit Theorem (CLT)** হলো statistics-এর জাদু: তোমার মূল data-র আকৃতি যাই হোক (হেলানো, অদ্ভুত, যেকোনো কিছু), বারবার নেওয়া নমুনার *গড়গুলো* মিলে একটা **normal distribution** তৈরি করে। এ কারণেই এত test normality ধরে নেয় — তুমি তো mean নিয়ে কাজ করছ, আর CLT অনুযায়ী mean normal হয়। এটাই সেই সেতু যা বেশিরভাগ statistics-কে চালায়।

**Key terms:** *Central Limit Theorem* = কেন্দ্রীয় সীমা উপপাদ্য · *sampling distribution* = গড়ের বণ্টন · *normality* = normal হওয়া। ⭐

---

### 26. The Difference Between Technical and Biological Replicates
⏱ 5:27 · [▶ watch](https://www.youtube.com/watch?v=Exk0OoRG0PQ&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=26)

**Theory:** **Technical replicates** = measuring the *same* subject multiple times (checks your instrument's noise). **Biological replicates** = measuring *different* subjects (checks real variation in the population). Confusing them fakes a bigger sample than you really have — a subtle but serious error. In your world: re-surveying the same student ≠ surveying a new student.

🇧🇩 **বাংলায়:** **Technical replicate** = *একই* বিষয়কে বারবার মাপা (যন্ত্রের noise যাচাই)। **Biological replicate** = *ভিন্ন ভিন্ন* বিষয় মাপা (population-এর আসল ভিন্নতা যাচাই)। দুটো গুলিয়ে ফেললে নমুনা আসলের চেয়ে বড় দেখায় — সূক্ষ্ম কিন্তু গুরুতর ভুল। তোমার ক্ষেত্রে: একই ছাত্রকে আবার survey করা ≠ নতুন ছাত্রকে survey করা।

**Key terms:** *technical replicate* = একই বিষয়ের পুনরাবৃত্তি · *biological replicate* = ভিন্ন বিষয়ের নমুনা।

---

### 27. Sample Size and Effective Sample Size
⏱ 6:33 · [▶ watch](https://www.youtube.com/watch?v=67zCIqdeXpo&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=27)

**Theory:** More data usually means more reliable estimates — but if your measurements are correlated (not truly independent), your **effective sample size** is smaller than the raw count. Ten answers from one chatty person aren't ten independent data points. Knowing your *effective* n keeps you from overstating confidence.

🇧🇩 **বাংলায়:** বেশি data মানে সাধারণত বেশি নির্ভরযোগ্য অনুমান — কিন্তু তোমার মাপগুলো যদি পরস্পর সম্পর্কিত হয় (সত্যিকারভাবে স্বাধীন না হয়), তাহলে তোমার **effective sample size** কাঁচা সংখ্যার চেয়ে ছোট। এক বাচাল ব্যক্তির দশটা উত্তর দশটা স্বাধীন data নয়। *effective* n জানলে অতিরিক্ত আত্মবিশ্বাস দেখানো থেকে বাঁচবে।

**Key terms:** *sample size (n)* = নমুনার সংখ্যা · *effective sample size* = কার্যকর নমুনা · *independence* = স্বাধীনতা।

---

### 28. Standard Deviation vs Standard Error
⏱ 2:52 · [▶ watch](https://www.youtube.com/watch?v=A82brFpdr9g&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=28)

**Theory:** People mix these up constantly. **Standard deviation** describes the spread of the *data itself*. **Standard error** describes the spread of an *estimate* (like the mean) — how much your sample mean would jump around if you re-collected data. SE shrinks as sample size grows; SD does not. Different questions, different tools.

🇧🇩 **বাংলায়:** এই দুটো মানুষ সবসময় গুলিয়ে ফেলে। **Standard deviation** *data-র নিজের* ছড়ানো বর্ণনা করে। **Standard error** একটা *অনুমানের* (যেমন mean-এর) ছড়ানো বর্ণনা করে — আবার data নিলে তোমার sample mean কতটা লাফাত। নমুনা বড় হলে SE কমে; SD কমে না। আলাদা প্রশ্ন, আলাদা যন্ত্র।

**Key terms:** *standard deviation* = data-র ছড়ানো · *standard error* = অনুমানের ছড়ানো।

---

### 29. The Standard Error, Clearly Explained
⏱ 11:44 · [▶ watch](https://www.youtube.com/watch?v=XNgt7F6FqDU&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=29)

**Theory:** A deeper look at **standard error**: it's essentially the standard deviation of your *sampling distribution* (the distribution of sample means from #25). It quantifies "how far off might my estimate be?" and feeds directly into confidence intervals and error bars on graphs. Smaller SE = a more trustworthy estimate.

🇧🇩 **বাংলায়:** **Standard error**-এর গভীর দেখা: এটা মূলত তোমার *sampling distribution*-এর (মানে #২৫-এর sample-গড়ের বণ্টনের) standard deviation। এটা মাপে "আমার অনুমান কতটা ভুল হতে পারে?" আর সরাসরি confidence interval ও graph-এর error bar-এ কাজে লাগে। ছোট SE = বেশি বিশ্বাসযোগ্য অনুমান।

**Key terms:** *standard error* = অনুমানের মান বিচ্যুতি · *error bar* = graph-এর অনিশ্চয়তার দাগ।

---

### 30. Bootstrapping Main Ideas
⏱ 9:27 · [▶ watch](https://www.youtube.com/watch?v=Xz0x-8-cgaQ&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=30)

**Theory:** **Bootstrapping** measures uncertainty without any formula: repeatedly *resample* your own dataset (draw values with replacement), recompute your statistic each time, and watch how much it varies. That spread estimates the standard error or confidence interval — even for weird statistics where no neat formula exists. Powerful and intuitive.

🇧🇩 **বাংলায়:** **Bootstrapping** কোনো সূত্র ছাড়াই অনিশ্চয়তা মাপে: তোমার নিজের dataset থেকে বারবার *পুনঃনমুনা* নাও (ফেরত-সহ মান তোলো), প্রতিবার তোমার পরিসংখ্যান নতুন করে হিসাব করো, আর দেখো কতটা বদলায়। সেই ছড়ানোই standard error বা confidence interval অনুমান করে — এমনকি এমন অদ্ভুত পরিসংখ্যানের জন্যও যেখানে কোনো সুন্দর সূত্র নেই। শক্তিশালী ও সহজবোধ্য।

**Key terms:** *bootstrapping* = পুনঃনমুনা কৌশল · *resample with replacement* = ফেরত-সহ নমুনা তোলা।

---

### 31. Using Bootstrapping to Calculate p-values
⏱ 8:08 · [▶ watch](https://www.youtube.com/watch?v=N4ZQQqyIf6k&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=31)

**Theory:** You can get a **p-value by bootstrapping** too: simulate the "no effect" world by shuffling/resampling, count how often the simulated result is as extreme as your real one, and that fraction *is* your p-value. It's a computer-powered alternative to formula-based tests, and it works when assumptions (like normality) don't hold.

🇧🇩 **বাংলায়:** **Bootstrapping দিয়ে p-value**-ও বের করা যায়: shuffle/resample করে "প্রভাব নেই" জগৎ simulate করো, গোনো simulate-করা ফল কতবার তোমার আসল ফলের মতো চরম হয়, সেই ভগ্নাংশই তোমার p-value। এটা সূত্র-ভিত্তিক test-এর কম্পিউটার-চালিত বিকল্প, আর normality-র মতো শর্ত না মানলেও কাজ করে।

**Key terms:** *simulation* = অনুকরণ · *shuffle* = এলোমেলো সাজানো · *empirical p-value* = গণনা-ভিত্তিক p-value।

---

✅ **Module 4 done-when:** you can explain, in Bangla, why the CLT lets us assume normality, the SD-vs-SE difference, and the one-line idea of bootstrapping. Next: `05 - Graphs, Logs & R-squared.md`.
