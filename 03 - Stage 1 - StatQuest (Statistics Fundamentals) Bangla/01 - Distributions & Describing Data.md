# Module 1 — Distributions & Describing Data (Videos 1–8)

**Theme:** How do we *describe* a pile of numbers? Histograms show the shape, distributions are the "ideal" shapes, and mean/variance/SD are the summary numbers. This is the vocabulary everything else is built on.

🇧🇩 **থিম:** একগাদা সংখ্যাকে আমরা কীভাবে বর্ণনা করি? Histogram আকৃতি দেখায়, distribution হলো সেই আকৃতির "আদর্শ" রূপ, আর mean/variance/SD হলো সারসংক্ষেপ সংখ্যা। বাকি সব এর উপরেই দাঁড়িয়ে।

---

### 1. StatQuest: Histograms, Clearly Explained
⏱ 3:42 · [▶ watch](https://www.youtube.com/watch?v=qBigTkBLU6g&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=1)

**Theory:** A histogram splits your measurements into equal-width "bins" and stacks how many values fall in each bin. The taller the bar, the more common that range of values. It turns a messy list of numbers into a *picture of the shape* — where the data clusters, whether it's symmetric, and where the extremes are. Choosing the bin width matters: too wide hides detail, too narrow looks like noise.

🇧🇩 **বাংলায়:** Histogram হলো একটা bar-চিত্র। তোমার সব মাপকে সমান সমান ভাগে (bin) ভাগ করা হয়, তারপর প্রতিটা ভাগে কয়টা সংখ্যা পড়ল তা bar দিয়ে দেখানো হয়। bar যত লম্বা, ওই range-এর মান তত বেশি। এটা একগাদা সংখ্যাকে একটা "আকৃতির ছবিতে" বদলে দেয় — data কোথায় জমেছে তা বোঝা যায়। bin-এর প্রস্থ ঠিক রাখা জরুরি: বেশি চওড়া হলে detail হারায়, বেশি সরু হলে এলোমেলো দেখায়।

**Key terms:** *bin* = ভাগ/ধাপ · *frequency* = কয়বার এলো · *skew* = একদিকে হেলে থাকা।

---

### 2. The Main Ideas behind Probability Distributions
⏱ 5:15 · [▶ watch](https://www.youtube.com/watch?v=oI3hZJqXJuc&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=2)

**Theory:** If you collected *infinite* data and made the histogram bins *infinitely* thin, the jagged bars smooth into a curve — that curve is a **probability distribution**. It tells you how likely each value is. The area under the whole curve = 1 (100% of possibilities). Distributions let you answer "how probable is a value in this range?" without collecting endless data.

🇧🇩 **বাংলায়:** যদি অসীম data নিতে আর bin-গুলোকে অসীম সরু করতে, তাহলে histogram-এর দাঁতালো bar-গুলো মিলে একটা মসৃণ curve হয়ে যেত — এটাই **probability distribution**। এটা বলে দেয় কোন মান কতটা সম্ভব। পুরো curve-এর নিচের ক্ষেত্রফল = ১ (মানে ১০০% সম্ভাবনা)। এর সাহায্যে অসীম data ছাড়াই বলা যায় "এই range-এ মান আসার সম্ভাবনা কত?"

**Key terms:** *distribution* = বণ্টন/ছড়ানোর ধরন · *area under curve* = curve-এর নিচের ক্ষেত্রফল = সম্ভাবনা।

---

### 3. The Normal (Gaussian) Distribution, Clearly Explained
⏱ 5:13 · [▶ watch](https://www.youtube.com/watch?v=rzFX5NWojp0&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=3)

**Theory:** The famous symmetric "bell curve." Most values sit near the middle (the mean), and they thin out equally on both sides. Two numbers fully describe it: the **mean** (where the peak sits) and the **standard deviation** (how wide/spread the bell is). Heights, exam scores, measurement errors — huge amounts of natural data are roughly normal, which is why it's everywhere in statistics.

🇧🇩 **বাংলায়:** বিখ্যাত সমান-দুইপাশ "ঘণ্টা-আকৃতির" curve। বেশিরভাগ মান মাঝখানে (mean-এর কাছে) থাকে, দুই পাশে সমানভাবে কমে যায়। মাত্র দুইটা সংখ্যা দিয়েই একে পুরো বর্ণনা করা যায়: **mean** (চূড়া কোথায়) আর **standard deviation** (ঘণ্টাটা কত চওড়া)। উচ্চতা, পরীক্ষার নম্বর, মাপের ভুল — প্রকৃতির বহু data প্রায় normal, তাই এটা statistics-এ সবখানে।

**Key terms:** *bell curve* = ঘণ্টা-আকৃতির curve · *mean* = গড় · *standard deviation* = গড় থেকে ছড়ানো।

---

### 4. The mean, the median, and the mode
⏱ 0:13 · [▶ watch](https://www.youtube.com/watch?v=-14BImgVENA&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=4)

**Theory:** Three ways to say "the typical value." **Mean** = add everything, divide by count (the average). **Median** = the middle value when sorted (robust to extreme outliers). **Mode** = the most frequent value. When data is skewed, mean and median disagree — and that gap itself is information.

🇧🇩 **বাংলায়:** "সাধারণ মান" বলার তিন রকম উপায়। **Mean** = সব যোগ করে সংখ্যা দিয়ে ভাগ (গড়)। **Median** = সাজানোর পর ঠিক মাঝের মান (বড় outlier-এ নড়ে না, তাই নির্ভরযোগ্য)। **Mode** = যেটা সবচেয়ে বেশিবার আসে। data একদিকে হেলে থাকলে mean আর median আলাদা হয় — সেই পার্থক্যটাই একটা তথ্য।

**Key terms:** *median* = মধ্যক · *mode* = সর্বাধিক · *outlier* = বিচ্ছিন্ন চরম মান।

---

### 5. The Exponential Distribution
⏱ 0:16 · [▶ watch](https://www.youtube.com/watch?v=wtLQUjfomig&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=5)

**Theory:** A distribution for "waiting time between events" — time until the next customer, next click, next failure. It starts high and decays: short waits are common, long waits are rare. It's **memoryless** (how long you've already waited doesn't change what's next). Controlled by one rate parameter.

🇧🇩 **বাংলায়:** "দুই ঘটনার মাঝের অপেক্ষার সময়"-এর distribution — পরের ক্রেতা, পরের click, পরের নষ্ট হওয়া পর্যন্ত সময়। শুরুতে উঁচু, পরে কমতে থাকে: ছোট অপেক্ষা বেশি, বড় অপেক্ষা কম। এটা **memoryless** (আগে কতক্ষণ অপেক্ষা করেছ তা পরেরটাকে বদলায় না)। একটাই rate-parameter দিয়ে নিয়ন্ত্রিত।

**Key terms:** *waiting time* = অপেক্ষার সময় · *rate* = হার · *memoryless* = অতীত মনে রাখে না।

---

### 6. Population and Estimated Parameters, Clearly Explained
⏱ 14:31 · [▶ watch](https://www.youtube.com/watch?v=vikkiwjQqfU&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=6)

**Theory:** The whole group you care about is the **population**; you almost never measure all of it, so you take a **sample** and *estimate* the population's true numbers from it. The true (unknown) numbers are **parameters**; your sample-based guesses are **estimates**. Statistics is basically the art of making good estimates and knowing how uncertain they are.

🇧🇩 **বাংলায়:** তুমি যে পুরো দলটা নিয়ে ভাবছ সেটা **population**; পুরোটা মাপা প্রায় অসম্ভব, তাই কিছু নমুনা (**sample**) নিয়ে সেখান থেকে আসল সংখ্যা *অনুমান* করো। আসল (অজানা) সংখ্যাগুলো হলো **parameter**; sample থেকে তোমার অনুমান হলো **estimate**। Statistics মূলত ভালো অনুমান করা আর সেই অনুমানে কতটা অনিশ্চয়তা তা বোঝার শিল্প।

**Key terms:** *population* = সমগ্র/জনসংখ্যা · *sample* = নমুনা · *parameter* = আসল মান · *estimate* = অনুমান। ⭐ CESHK-এর জন্য জরুরি ধারণা।

---

### 7. Calculating the Mean, Variance and Standard Deviation
⏱ 14:22 · [▶ watch](https://www.youtube.com/watch?v=SzZ6GpcfoQY&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=7)

**Theory:** **Mean** locates the center. **Variance** = average of the squared distances from the mean — it measures spread, but in *squared* units. **Standard deviation (SD)** = square root of variance, bringing spread back to the original units so it's readable. Big SD = data is spread out; small SD = data is tightly packed near the mean.

🇧🇩 **বাংলায়:** **Mean** কেন্দ্র দেখায়। **Variance** = mean থেকে প্রতিটা মানের দূরত্বের বর্গের গড় — ছড়ানো মাপে, কিন্তু *বর্গ* এককে। **Standard deviation (SD)** = variance-এর বর্গমূল, যা ছড়ানোকে আবার আসল এককে ফিরিয়ে আনে যাতে সহজে বোঝা যায়। বড় SD = data বেশি ছড়ানো; ছোট SD = data mean-এর কাছে জমাট।

**Key terms:** *variance* = বিচ্যুতির বর্গের গড় · *standard deviation* = মান বিচ্যুতি · *spread* = ছড়ানো। ⭐

---

### 8. What is a (mathematical) model?
⏱ 3:45 · [▶ watch](https://www.youtube.com/watch?v=yQhTtdq_y9M&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=8)

**Theory:** A **model** is a simplified math description that stands in for messy reality — like using a straight line or a bell curve to *approximate* real data. Models are never perfectly true, but a good one is *useful*: it lets you predict and understand. This is the seed idea behind all of machine learning ("fit a model to data").

🇧🇩 **বাংলায়:** **Model** হলো জটিল বাস্তবতার একটা সরলীকৃত গাণিতিক বর্ণনা — যেমন আসল data-কে বোঝাতে একটা সরলরেখা বা bell curve ব্যবহার করা। Model কখনো পুরোপুরি সত্য নয়, কিন্তু ভালো model *কাজের*: এর সাহায্যে ভবিষ্যদ্বাণী ও বোঝা যায়। পুরো machine learning-এর মূল ভাবনাই এটা ("data-তে একটা model বসাও")।

**Key terms:** *model* = গাণিতিক রূপ/প্রতিরূপ · *approximate* = কাছাকাছি বসানো · *fit* = মানানসই করা।

---

✅ **Module 1 done-when:** you can explain, in Bangla, what a histogram, a distribution, mean/variance/SD, and a "model" are — without the video open. Next: `02 - Hypothesis Testing & p-values.md`.
