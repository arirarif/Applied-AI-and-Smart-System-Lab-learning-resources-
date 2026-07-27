# Module 7 — Quantiles, t-tests & QQ plots (Videos 46–53)

**Theme:** Practical tools you reach for constantly: cutting data into quantiles, checking whether data is really normal (QQ plots), and picking the *right* t-test with the *right* threshold. These are the "which button do I press?" answers for real analysis.

🇧🇩 **থিম:** যেসব হাতিয়ার বারবার লাগবে: data-কে quantile-এ ভাগ করা, data সত্যিই normal কিনা যাচাই (QQ plot), আর *সঠিক* threshold-সহ *সঠিক* t-test বাছা। বাস্তব বিশ্লেষণে "কোন বোতাম চাপব?" — তার উত্তর এগুলোতেই।

---

### 46. Sampling from a Distribution, Clearly Explained
⏱ 3:49 · [▶ watch](https://www.youtube.com/watch?v=XLCWeSVzHUU&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=46)

**Theory:** **Sampling from a distribution** means asking a computer to generate fake-but-realistic values that follow a chosen shape (normal, exponential, etc.). It's how you run simulations, test methods, and do bootstrapping — you create data whose "truth" you already know, then check whether your analysis recovers it.

🇧🇩 **বাংলায়:** **Sampling from a distribution** মানে কম্পিউটারকে বলা একটা বেছে-নেওয়া আকৃতি (normal, exponential ইত্যাদি) অনুসরণ করে নকল-কিন্তু-বাস্তবসম্মত মান তৈরি করতে। এভাবেই simulation চালাও, পদ্ধতি যাচাই করো, আর bootstrapping করো — তুমি এমন data বানাও যার "সত্য" আগে থেকেই জানো, তারপর দেখো তোমার বিশ্লেষণ সেটা ফিরে পায় কিনা।

**Key terms:** *sampling* = নমুনা তৈরি/তোলা · *simulation* = অনুকরণ · *generate data* = data বানানো।

---

### 47. Bam! Clearly Explained
⏱ 2:49 · [▶ watch](https://www.youtube.com/watch?v=i4iUvjsGCMc&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=47)

**Theory:** A short, fun StatQuest culture video explaining Josh Starmer's catchphrases ("Bam!", "Double Bam!") and the teaching philosophy — celebrate small wins, keep learning light. Not technical, but a nice morale reset between heavy topics. Watch when you need a smile.

🇧🇩 **বাংলায়:** ছোট, মজার একটা StatQuest সংস্কৃতির ভিডিও — Josh Starmer-এর বিখ্যাত কথা ("Bam!", "Double Bam!") আর শেখানোর দর্শন ব্যাখ্যা করে — ছোট জয় উদযাপন করো, শেখাকে হালকা রাখো। প্রযুক্তিগত নয়, তবে ভারী বিষয়ের মাঝে মন হালকা করার সুন্দর বিরতি। মন খারাপ থাকলে দেখো।

**Key terms:** *(culture / motivation — কোনো কঠিন শব্দ নেই)*।

---

### 48. StatQuickie: Thresholds for Significance
⏱ 6:40 · [▶ watch](https://www.youtube.com/watch?v=KEofcJ1tfkI&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=48)

**Theory:** Why is 0.05 the famous cutoff — and why is it *arbitrary*? This quickie explains that the significance threshold (**alpha**) is a choice about how much false-positive risk you'll accept, not a law of nature. Stricter fields use 0.01 or smaller. You should *set alpha before* looking at results.

🇧🇩 **বাংলায়:** ০.০৫ কেন বিখ্যাত সীমা — আর কেন এটা *খেয়ালখুশির*? এই quickie বলে significance threshold (**alpha**) হলো তুমি কতটা false-positive ঝুঁকি মানবে তার একটা পছন্দ, প্রকৃতির কোনো নিয়ম নয়। কঠোর ক্ষেত্রগুলো ০.০১ বা আরও ছোট ব্যবহার করে। ফল দেখার *আগেই* alpha ঠিক করা উচিত।

**Key terms:** *alpha (α)* = তাৎপর্যের সীমা · *false positive* = মিথ্যা-সংকেত · *arbitrary* = খেয়ালখুশি/নিয়মহীন।

---

### 49. StatQuickie: Which t-test to Use
⏱ 5:10 · [▶ watch](https://www.youtube.com/watch?v=nnBJeb_I-q8&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=49)

**Theory:** A decision guide: use a **one-sample** t-test to compare a group to a fixed number, a **paired** t-test for before/after on the *same* subjects, and an **independent (two-sample)** t-test for two *different* groups. Choosing wrong invalidates your p-value, so this 5-minute map is worth memorizing.

🇧🇩 **বাংলায়:** একটা সিদ্ধান্ত-নির্দেশিকা: একটা group-কে নির্দিষ্ট সংখ্যার সাথে তুলনায় **one-sample** t-test, *একই* বিষয়ের আগে/পরে তুলনায় **paired** t-test, আর দুইটা *ভিন্ন* group-এর জন্য **independent (two-sample)** t-test। ভুল বাছলে p-value অকেজো হয়, তাই এই ৫ মিনিটের মানচিত্র মুখস্থ রাখার মতো।

**Key terms:** *one-sample* = এক-নমুনা · *paired* = জোড়া (একই বিষয়) · *independent* = স্বাধীন (ভিন্ন group)।

---

### 50. One or Two Tailed P-Values
⏱ 7:06 · [▶ watch](https://www.youtube.com/watch?v=bsZGt-caXO4&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=50)

**Theory:** A **two-tailed** test asks "is there *any* difference?" (either direction); a **one-tailed** test asks "is it *specifically bigger* (or smaller)?" One-tailed is easier to reach significance but only valid if you committed to the direction *beforehand* — using it just to sneak under 0.05 is a form of p-hacking.

🇧🇩 **বাংলায়:** **Two-tailed** test জিজ্ঞেস করে "*কোনো* পার্থক্য আছে কি?" (যেকোনো দিকে); **one-tailed** test জিজ্ঞেস করে "এটা কি *বিশেষভাবে বড়* (বা ছোট)?" One-tailed-এ significance সহজে পাওয়া যায়, কিন্তু তা কেবল বৈধ যদি তুমি দিকটা *আগে থেকেই* ঠিক করে থাকো — শুধু ০.০৫-এর নিচে ঢোকার জন্য এটা ব্যবহার করা এক ধরনের p-hacking।

**Key terms:** *two-tailed* = দুই-লেজ · *one-tailed* = এক-লেজ · *direction* = দিক।

---

### 51. Quantiles and Percentiles, Clearly Explained
⏱ 6:30 · [▶ watch](https://www.youtube.com/watch?v=IFKQLDmRK0Y&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=51)

**Theory:** **Quantiles** cut sorted data into equal-sized chunks; **percentiles** are quantiles out of 100. "You scored in the 90th percentile" = you did better than 90% of people. Quartiles (25/50/75%) power the boxplot. These are how you describe *position* within a distribution.

🇧🇩 **বাংলায়:** **Quantile** সাজানো data-কে সমান ভাগে কাটে; **percentile** হলো ১০০-র মধ্যে quantile। "তুমি ৯০তম percentile-এ" = তুমি ৯০% মানুষের চেয়ে ভালো করেছ। Quartile (২৫/৫০/৭৫%) boxplot চালায়। distribution-এর ভেতর *অবস্থান* বর্ণনা করার উপায় এগুলো।

**Key terms:** *quantile* = সমভাগ · *percentile* = শতমক · *quartile* = চতুর্থক।

---

### 52. Quantile-Quantile (QQ) Plots, Clearly Explained
⏱ 6:56 · [▶ watch](https://www.youtube.com/watch?v=okjYjClSjOg&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=52)

**Theory:** A **QQ plot** checks whether your data follows a distribution (usually the normal). It plots your data's quantiles against the ideal ones; if the points hug a straight diagonal line, your data *is* roughly that distribution. Bends at the ends reveal skew or heavy tails. It's the standard visual normality check before running tests that assume it.

🇧🇩 **বাংলায়:** **QQ plot** যাচাই করে তোমার data কোনো distribution (সাধারণত normal) মেনে চলে কিনা। এটা তোমার data-র quantile-কে আদর্শ quantile-এর বিপরীতে আঁকে; বিন্দুগুলো একটা সরল কোনাকুনি রেখা ঘেঁষে থাকলে তোমার data প্রায় সেই distribution। প্রান্তে বাঁক থাকলে skew বা ভারী-লেজ বোঝায়। normality ধরে নেয় এমন test চালানোর আগে এটাই মানক দৃশ্য-যাচাই।

**Key terms:** *QQ plot* = quantile-quantile চিত্র · *normality check* = normal কিনা যাচাই · *diagonal line* = কোনাকুনি রেখা।

---

### 53. Quantile Normalization, Clearly Explained
⏱ 4:52 · [▶ watch](https://www.youtube.com/watch?v=ecjN6Xpv6SE&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=53)

**Theory:** **Quantile normalization** forces several datasets to share the *same* distribution so they can be compared fairly — useful when different batches or machines produce systematically different scales. It re-ranks and re-maps values so batch effects don't masquerade as real differences. Common in genomics, but the idea (remove technical bias before comparing) is universal.

🇧🇩 **বাংলায়:** **Quantile normalization** কয়েকটা dataset-কে *একই* distribution ভাগ করতে বাধ্য করে যাতে ন্যায্যভাবে তুলনা করা যায় — যখন আলাদা batch বা যন্ত্র নিয়মমাফিক আলাদা মাপ তৈরি করে তখন কাজে লাগে। এটা মান পুনঃক্রম ও পুনঃসংযোজন করে যাতে batch-effect আসল পার্থক্যের ছদ্মবেশ না ধরে। genomics-এ প্রচলিত, তবে ধারণাটা (তুলনার আগে প্রযুক্তিগত পক্ষপাত সরাও) সর্বজনীন।

**Key terms:** *normalization* = সমমানকরণ · *batch effect* = দল-প্রভাব/যন্ত্র-পার্থক্য।

---

✅ **Module 7 done-when:** you can, in Bangla, pick the right t-test for a given situation, explain what a QQ plot checks, and say what "80th percentile" means. Next: `08 - Maximum Likelihood & Odds.md`.
