# Module 2 — Hypothesis Testing & p-values (Videos 9–17) ⭐

**Theme:** This is the engine of research statistics — how you decide whether a result is *real* or just *luck*. Every "our method significantly improved scores" sentence in a paper rests on this module. ⭐ **Most important module for your CESHK paper's Analysis section.**

🇧🇩 **থিম:** এটাই গবেষণা-statistics-এর ইঞ্জিন — কোনো ফলাফল *সত্যিই আসল* নাকি শুধু *ভাগ্য*, তা কীভাবে ঠিক করবে। পেপারে "আমাদের পদ্ধতি নম্বর উল্লেখযোগ্যভাবে বাড়িয়েছে" — এই বাক্যটা এই module-এর উপরেই দাঁড়ায়। ⭐ **CESHK পেপারের Analysis অংশের জন্য সবচেয়ে জরুরি।**

---

### 9. Hypothesis Testing and The Null Hypothesis ⭐
⏱ 14:41 · [▶ watch](https://www.youtube.com/watch?v=0oc49DyA3hU&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=9)

**Theory:** You start by *assuming nothing interesting is happening* — that's the **null hypothesis** (e.g. "the new teaching app makes no difference"). You then check whether your data is *so surprising* under that assumption that you can reject it. You never "prove" your idea; you gather enough evidence to reject the boring explanation. This backwards logic is the heart of scientific testing.

🇧🇩 **বাংলায়:** শুরুতে ধরে নাও *কিছুই বিশেষ ঘটছে না* — এটাই **null hypothesis** (যেমন "নতুন শিক্ষা-app কোনো পার্থক্য করে না")। তারপর দেখো তোমার data ওই ধারণার আওতায় *এতটাই অবাক করা* কিনা যে ওটা বাতিল করা যায়। তুমি কখনো নিজের ধারণা "প্রমাণ" করো না; বরং যথেষ্ট প্রমাণ জোগাড় করে একঘেয়ে ব্যাখ্যাটা বাতিল করো। এই উল্টো যুক্তিটাই বৈজ্ঞানিক পরীক্ষার মূল।

**Key terms:** *null hypothesis* = শূন্য ধারণা ("পার্থক্য নেই") · *reject* = বাতিল করা · *evidence* = প্রমাণ।

---

### 10. Alternative Hypotheses: Main Ideas
⏱ 9:50 · [▶ watch](https://www.youtube.com/watch?v=5koKb5B_YWo&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=10)

**Theory:** The **alternative hypothesis** is the interesting claim you actually suspect ("the app *does* help"). It's the mirror of the null. Being clear about it *before* you look at data decides whether your test is one-sided (only bigger) or two-sided (different in either direction) — and stops you from moving the goalposts after seeing results.

🇧🇩 **বাংলায়:** **Alternative hypothesis** হলো তোমার আসল সন্দেহ/দাবি ("app আসলেই সাহায্য করে")। এটা null-এর উল্টো ছবি। data দেখার *আগেই* এটা স্পষ্ট করলে ঠিক হয় test এক-দিকের (শুধু বেশি) নাকি দুই-দিকের (যেকোনো দিকে আলাদা) — আর ফল দেখে পরে গোলপোস্ট সরানো আটকায়।

**Key terms:** *alternative hypothesis* = বিকল্প ধারণা · *one-sided/two-sided* = এক-দিক/দুই-দিক।

---

### 11. p-values: What they are and how to interpret them ⭐
⏱ 11:21 · [▶ watch](https://www.youtube.com/watch?v=vemZtEM63GY&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=11)

**Theory:** A **p-value** is the probability of seeing a result *as extreme as yours* **if the null hypothesis were true**. Small p (commonly < 0.05) means "this would be very unlikely by chance alone" → reject the null. A p-value is **not** the probability your hypothesis is true, and **not** the size of the effect — just how surprising the data is under "nothing is happening."

🇧🇩 **বাংলায়:** **p-value** হলো — *null hypothesis সত্য হলে* তোমার মতো বা তার চেয়ে চরম ফল আসার সম্ভাবনা। ছোট p (সাধারণত < ০.০৫) মানে "শুধু কাকতালীয়ভাবে এটা হওয়া খুবই অসম্ভব" → null বাতিল। মনে রেখো: p-value তোমার ধারণা সত্য হওয়ার সম্ভাবনা **নয়**, আর প্রভাবের আকারও **নয়** — শুধু "কিছুই ঘটছে না" ধরলে data কতটা অবাক করা তা।

**Key terms:** *p-value* = কাকতালীয়তার সম্ভাবনা · *significance threshold* = সীমা (0.05) · *reject null* = null বাতিল। ⭐⭐

---

### 12. Fisher's Exact Test and the Hypergeometric Distribution
⏱ 5:15 · [▶ watch](https://www.youtube.com/watch?v=udyAvvaMjfM&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=12)

**Theory:** When your data is a small 2×2 count table (e.g. pass/fail × app/no-app) and samples are tiny, big-sample tests aren't safe. **Fisher's Exact Test** computes the exact probability of your table (and more extreme ones) directly using counting math (the hypergeometric distribution) — no approximation. Ideal for small categorical studies.

🇧🇩 **বাংলায়:** যখন তোমার data একটা ছোট ২×২ গণনা-টেবিল (যেমন পাস/ফেল × app/app নেই) আর নমুনা খুব কম, তখন বড়-নমুনার test নিরাপদ নয়। **Fisher's Exact Test** সরাসরি গুনে তোমার টেবিল (ও তার চেয়ে চরম টেবিলগুলোর) সঠিক সম্ভাবনা বের করে — কোনো আন্দাজ ছাড়া। ছোট categorical গবেষণার জন্য আদর্শ।

**Key terms:** *2×2 table* = গণনা টেবিল · *exact test* = সঠিক (আন্দাজবিহীন) পরীক্ষা।

---

### 13. How to calculate p-values
⏱ 25:15 · [▶ watch](https://www.youtube.com/watch?v=JQc3yx0-Q9E&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=13)

**Theory:** The mechanics: pick a distribution that models "chance," find where your observation lands on it, and add up the probability in the tail(s) *at least as extreme* as your result. Works for discrete (counting) and continuous (bell-curve) cases. Understanding this removes the "p-value is magic" feeling — it's just area under a curve.

🇧🇩 **বাংলায়:** কৌশলটা: "কাকতালীয়তা"-কে মডেল করে এমন একটা distribution বেছে নাও, তোমার observation সেখানে কোথায় পড়ে দেখো, তারপর তোমার ফলের *সমান বা তার চেয়ে চরম* লেজের (tail) সম্ভাবনা যোগ করো। discrete (গণনা) ও continuous (bell-curve) — দুই ক্ষেত্রেই চলে। এটা বুঝলে "p-value একটা জাদু" ভাবটা চলে যায় — এটা শুধু curve-এর নিচের ক্ষেত্রফল।

**Key terms:** *tail* = লেজ (চরম অংশ) · *extreme* = চরম · *area* = ক্ষেত্রফল।

---

### 14. p-hacking: What it is and how to avoid it ⭐
⏱ 13:45 · [▶ watch](https://www.youtube.com/watch?v=HDCOUXE3HMM&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=14)

**Theory:** If you test many things and only report the ones with p < 0.05, you'll find "significant" results that are pure luck — that's **p-hacking**. Fixes: decide your test *before* collecting data, correct for multiple comparisons, and report everything you tried. Crucial research-integrity skill — reviewers look for exactly this.

🇧🇩 **বাংলায়:** অনেক কিছু test করে শুধু যেগুলোর p < ০.০৫ সেগুলো রিপোর্ট করলে তুমি এমন "significant" ফল পাবে যা আসলে নিছক ভাগ্য — এটাই **p-hacking**। সমাধান: data নেওয়ার *আগেই* test ঠিক করো, একাধিক তুলনার জন্য সংশোধন করো, আর যা যা চেষ্টা করেছ সব রিপোর্ট করো। গবেষণার সততার জন্য অত্যন্ত জরুরি — reviewer ঠিক এটাই খোঁজে।

**Key terms:** *p-hacking* = p নিয়ে কারচুপি · *multiple comparisons* = একাধিক তুলনা · *pre-register* = আগে ঠিক করা। ⭐

---

### 15. False Discovery Rates (FDR), Clearly Explained
⏱ 18:27 · [▶ watch](https://www.youtube.com/watch?v=L3nlGfSyHV0&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=15)

**Theory:** When you run hundreds of tests, some will look "significant" by chance. The **False Discovery Rate** controls the *proportion of your "discoveries" that are actually false alarms*. Methods like Benjamini-Hochberg adjust your p-values so that, say, only 5% of the things you flag are wrong. Essential whenever you test many hypotheses at once.

🇧🇩 **বাংলায়:** শত শত test চালালে কিছু "significant" আসবেই শুধু কাকতালীয়ভাবে। **False Discovery Rate** নিয়ন্ত্রণ করে *তোমার "আবিষ্কারগুলোর" মধ্যে কতটা আসলে ভুল সংকেত*। Benjamini-Hochberg-এর মতো পদ্ধতি p-value সংশোধন করে যাতে, ধরো, তুমি যা flag করেছ তার মাত্র ৫% ভুল হয়। একসাথে অনেক hypothesis test করলে অপরিহার্য।

**Key terms:** *false discovery* = ভুল আবিষ্কার · *correction* = সংশোধন।

---

### 16. Statistical Power, Clearly Explained ⭐
⏱ 8:19 · [▶ watch](https://www.youtube.com/watch?v=Rsc5znwR5FA&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=16)

**Theory:** **Power** is the probability your test will *detect* a real effect when one truly exists. Low power = you might miss a genuine effect (a false negative). Power grows with bigger sample size, larger true effect, and lower noise. Before running a study, you want enough power (usually ≥ 80%) so a "no effect" result is trustworthy.

🇧🇩 **বাংলায়:** **Power** হলো — সত্যিকারের প্রভাব থাকলে তোমার test সেটা *ধরতে* পারার সম্ভাবনা। কম power = আসল প্রভাব মিস করতে পারো (false negative)। নমুনা বড় হলে, আসল প্রভাব বড় হলে, আর noise কম হলে power বাড়ে। গবেষণা শুরুর আগে যথেষ্ট power (সাধারণত ≥ ৮০%) চাও, যাতে "প্রভাব নেই" ফলটাও বিশ্বাসযোগ্য হয়।

**Key terms:** *power* = শনাক্ত করার ক্ষমতা · *false negative* = আসল জিনিস মিস করা। ⭐ CESHK sample-size পরিকল্পনায় কাজে লাগে।

---

### 17. Power Analysis, Clearly Explained ⭐
⏱ 16:45 · [▶ watch](https://www.youtube.com/watch?v=VX_M3tIyiYk&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=17)

**Theory:** **Power analysis** works backwards: given the effect size you hope to detect and the power you want (e.g. 80%), it tells you *how many participants you need*. Doing this *before* data collection prevents the disaster of an underpowered study that can't conclude anything. Directly useful for planning your paper's survey/experiment size.

🇧🇩 **বাংলায়:** **Power analysis** উল্টো দিক থেকে কাজ করে: তুমি যে প্রভাব ধরতে চাও আর যে power চাও (যেমন ৮০%) — এর ভিত্তিতে বলে দেয় *কতজন অংশগ্রহণকারী লাগবে*। data নেওয়ার *আগে* এটা করলে দুর্বল-power গবেষণার বিপর্যয় এড়ানো যায়, যেটা কিছুই সিদ্ধান্তে আনতে পারে না। তোমার পেপারের survey/experiment-এর আকার ঠিক করতে সরাসরি কাজে লাগে।

**Key terms:** *power analysis* = কতজন লাগবে হিসাব · *effect size* = প্রভাবের আকার · *sample size* = নমুনার সংখ্যা। ⭐

---

✅ **Module 2 done-when:** you can explain to a friend, in Bangla, what the null hypothesis and a p-value mean, and why p-hacking is cheating. Next: `03 - Probability, Covariance & Expected Values.md`.
