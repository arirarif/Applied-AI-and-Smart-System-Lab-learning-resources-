# 04 — Lesson: Probability &amp; Statistics for ML

Probability is how ML models express UNCERTAINTY — "80% confident this is a cat" is a probability. This lesson builds the concepts from scratch, ending at the normal distribution, which shows up everywhere from weight initialization to statistical testing.

🇧🇩 **সহজ বাংলায়:** Probability হলো ML মডেলের "কতটা নিশ্চিত" বলার ভাষা — "৮০% নিশ্চিত এটা বিড়াল" একটা probability statement।

---

## 1. Probability fundamentals

**Probability** = a number between 0 and 1 (or 0% to 100%) measuring how likely an event is. `0` = impossible, `1` = certain.

```
P(event) = (number of favorable outcomes) / (total number of possible outcomes)
```
**Worked example:** rolling a fair 6-sided die, probability of an even number (2, 4, or 6):
```
P(even) = 3 favorable outcomes / 6 total outcomes = 3/6 = 0.5 = 50%
```

**Two basic rules:**
- All probabilities for an event and its opposite (complement) sum to 1: `P(even) + P(odd) = 0.5 + 0.5 = 1`
- For INDEPENDENT events (one doesn't affect the other), multiply their probabilities: `P(two heads in a row) = P(heads) × P(heads) = 0.5 × 0.5 = 0.25`

> 🇧🇩 **সহজ বাংলায়:** Probability মানে ০ থেকে ১-এর একটা সংখ্যা — কোনো ঘটনা কতটা সম্ভব তার মাপ। ছক্কার হিসাবটা দেখো: ৬টা মুখের মধ্যে ৩টা জোড় (2, 4, 6), তাই P(even) = 3/6 = ০.৫। আর দুটো independent ঘটনা — যেমন পরপর দুইবার কয়েন টস — একসাথে ঘটার সম্ভাবনা গুণ করে বের করো: ০.৫ × ০.৫ = ০.২৫।

## 2. Random variables

A **random variable** is a variable whose value is the outcome of a random process — e.g. `X` = "number of heads in 3 coin flips" can be 0, 1, 2, or 3, each with its own probability.

- **Discrete random variable** — takes a countable set of specific values (number of heads, number of customers, a dice roll: 1,2,3,4,5,6).
- **Continuous random variable** — can take ANY value in a range (height, temperature, a model's predicted probability score: any decimal between 0 and 1).

> 🇧🇩 **সহজ বাংলায়:** Random variable মানে এমন variable যার মান ভাগ্যের (random process-এর) ওপর নির্ভর করে। Discrete = গোনা যায় এমন নির্দিষ্ট মান — যেমন এক ওভারে ছক্কার সংখ্যা (0, 1, 2... 6)। Continuous = একটা range-এর ভেতরের যেকোনো মান — যেমন আজকের তাপমাত্রা ৩১.৪৭২° — দশমিকের পর যত খুশি ঘর হতে পারে।

## 3. Discrete distributions — worked example

A **probability distribution** lists every possible outcome alongside its probability. For 3 fair coin flips, using the **binomial formula** `P(k heads) = C(n,k) × p^k × (1−p)^(n−k)` (n=3 flips, p=0.5 per flip):

```
P(exactly 2 heads in 3 flips) = C(3,2) × 0.5² × 0.5¹
                               = 3 × 0.25 × 0.5
                               = 3 × 0.125
                               = 0.375   (37.5%)
```
`C(3,2)=3` because there are 3 different ways to get exactly 2 heads in 3 flips: HHT, HTH, THH.

Full distribution for 3 flips:
| Heads (k) | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Probability | 0.125 | 0.375 | 0.375 | 0.125 |

Notice they sum to 1 (`0.125+0.375+0.375+0.125=1`) — every possible outcome is accounted for.

> 🇧🇩 **সহজ বাংলায়:** Distribution মানে সব সম্ভাব্য ফলাফল আর তাদের probability-র পুরো তালিকা। ৩ টসে ঠিক ২টা head পাওয়ার ৩টা রাস্তা আছে (HHT, HTH, THH) — সেজন্যই C(3,2)=3 দিয়ে গুণ। আর খেয়াল করো, সব probability যোগ করলে ঠিক ১ হয় — কারণ কোনো না কোনো ফলাফল তো ঘটবেই।

## 4. Continuous distributions — probability as AREA

For a continuous variable, asking "what's the probability of EXACTLY 25.0000... degrees" is meaningless (infinitely many possible decimal values, each with probability ~0). Instead, continuous distributions use a **probability density function (PDF)** — a curve — where probability = the AREA under the curve between two values (e.g., "probability the temperature is between 20 and 25 degrees").

> 🇧🇩 **সহজ বাংলায়:** তাপমাত্রা "ঠিক ২৫.০০০০..." ডিগ্রি হওয়ার সম্ভাবনা কার্যত শূন্য — কারণ অসীম সংখ্যক দশমিক মান সম্ভব। তাই continuous-এর বেলায় প্রশ্নটা হয় range নিয়ে — "২০ থেকে ২৫-এর মধ্যে থাকার সম্ভাবনা কত?" — আর উত্তরটা হলো PDF curve-এর নিচের AREA।

## 5. The Normal Distribution — the most important curve in statistics

The **normal distribution** (bell curve) is symmetric, centered on the **mean (μ)**, with its spread controlled by the **standard deviation (σ)** — how far values typically stray from the mean.

**The 68-95-99.7 rule:**
```
68% of values fall within  1 standard deviation of the mean   (μ ± 1σ)
95% of values fall within  2 standard deviations of the mean  (μ ± 2σ)
99.7% of values fall within 3 standard deviations of the mean (μ ± 3σ)
```

**Worked example — z-scores:** exam scores have mean `μ=100`, standard deviation `σ=15`. A student scores `x=130`. How unusual is that?
```
z-score = (x − μ) / σ = (130 − 100) / 15 = 30/15 = 2.0
```
A z-score of `2.0` means this student is exactly **2 standard deviations above the mean**. Using the 68-95-99.7 rule: 95% of scores fall within ±2σ, so only 5% fall OUTSIDE that range — split evenly, that's 2.5% above `+2σ`. **This student scored better than roughly 97.5% of test-takers.**

🔑 **Why this matters for ML:**
- **Weight initialization** — network weights are typically initialized by sampling from a normal distribution (small random values, not zero) so training starts from a sensible place
- **Softmax output** — a classifier's final layer outputs a probability DISTRIBUTION over classes (each between 0 and 1, all summing to 1) — exactly the discrete distribution idea from section 3, just learned instead of hand-computed
- **Hypothesis testing / z-scores** — the exact same z-score calculation above is how your GCIRAI research stats work (Class 07's hypothesis testing) — one concept, two uses

> 🇧🇩 **সহজ বাংলায়:** Normal distribution হলো সেই বিখ্যাত ঘণ্টা-আকৃতির curve — ঠিক SSC রেজাল্টের মতো: বেশিরভাগ ছাত্র গড় নম্বরের (mean, μ) আশেপাশে, খুব বেশি বা খুব কম নম্বর অল্প কজনের। Standard deviation (σ) বলে মানগুলো গড় থেকে সাধারণত কতটা ছড়ানো। আর z-score বলে তুমি গড় থেকে কত σ দূরে — z = 2 মানে তুমি প্রায় ৯৭.৫% মানুষের চেয়ে এগিয়ে। এই একই হিসাব ML-এ weight initialization-এ, আর research-এর hypothesis testing-এও কাজে লাগে।

---

## 🎓 Recap
- Probability = a number 0-1 measuring likelihood; independent events multiply
- Random variables are discrete (countable outcomes) or continuous (any value in a range)
- A distribution lists every outcome's probability (discrete) or uses a density curve where probability = area (continuous)
- The normal distribution's 68-95-99.7 rule and z-scores let you judge how unusual any given value is

✅ **Done-when:** you can compute a z-score for any (x, μ, σ) and say roughly what percentile it falls at, using the 68-95-99.7 rule.

> 🇧🇩 **সহজ বাংলায়:** এক লাইনে পুরো lesson: probability = নিশ্চয়তার মাপ (০–১), distribution = সব ফলাফলের সম্ভাবনার তালিকা (discrete) বা curve-এর নিচের area (continuous), আর z-score = কোনো মান কতটা অস্বাভাবিক তার মাপকাঠি। যেকোনো (x, μ, σ) দিয়ে z-score বের করে percentile আন্দাজ করতে পারলেই এই lesson শেষ।

---

## 🎓 Math for ML — you've now covered all four pillars
Linear Algebra (how data and weights are represented) → Calculus (how a network learns via derivatives) → Gradient Descent (the actual learning algorithm) → Probability &amp; Statistics (how models express and are judged on uncertainty). This is the complete mathematical foundation under everything in your Deep Learning folder — return here any time a formula there feels unfamiliar.

> 🇧🇩 **সহজ বাংলায়:** অভিনন্দন! ML-এর চারটা গণিত-স্তম্ভই এখন তোমার হাতে — Linear Algebra (ডেটা কীভাবে রাখা হয়), Calculus (ঢাল মাপা), Gradient Descent (শেখার algorithm), আর Probability (অনিশ্চয়তার ভাষা)। সামনে Deep Learning-এর কোনো formula অচেনা লাগলেই এই ফোল্ডারে ফিরে এসো — এটা তোমার রেফারেন্স বই।
