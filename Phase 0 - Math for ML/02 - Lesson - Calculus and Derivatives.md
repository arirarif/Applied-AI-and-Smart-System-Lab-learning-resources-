# 02 — Lesson: Calculus &amp; Derivatives for ML

Calculus answers one question, over and over: **"if I change this input a tiny bit, how much does the output change?"** That question, applied to a network's weights, IS backpropagation. This lesson builds derivatives from scratch.

🇧🇩 **সহজ বাংলায়:** ক্যালকুলাস একটাই প্রশ্নের উত্তর দেয় — "ইনপুট একটু বদলালে, আউটপুট কতটা বদলায়?" এই প্রশ্নটাই, weight-এর ক্ষেত্রে প্রয়োগ করলে, backpropagation।

---

## 1. What a derivative actually means

The **derivative** of a function at a point is its **slope** (rate of change) at that exact point — how steeply it's rising or falling.

Picture a hill: if you're standing on a steep part, the derivative is a big number. On a flat part, the derivative is 0. Going downhill, the derivative is negative.

**Notation:** for `y = f(x)`, the derivative is written `dy/dx` or `f'(x)`.

> 🇧🇩 **সহজ বাংলায়:** Derivative মানে ঢাল — ঠিক এই মুহূর্তে জিনিসটা কত দ্রুত বাড়ছে বা কমছে। ধরো রিকশা ভাড়া: প্রতি কিলোমিটারে ২০ টাকা করে বাড়লে ঢালটা ২০ — এটাই derivative। পাহাড়ের খাড়া জায়গায় derivative বড় সংখ্যা, সমতলে ০, আর নামার সময় negative।

## 2. Derivative of a linear function (the easy case)

A straight line `y = mx + b` has the SAME slope everywhere — that slope IS `m`.
```
y = 3x + 5     →     dy/dx = 3      (constant — a straight line never bends)
y = -2x + 1    →     dy/dx = -2     (going downhill, steeper the more negative)
```
✅ **Done-when:** you can look at `y = mx + b` and immediately say the derivative is `m`, no calculation needed.

> 🇧🇩 **সহজ বাংলায়:** সরলরেখার ঢাল সব জায়গায় একই — তাই y = mx + b দেখলেই উত্তর m, ব্যস। যেমন রিকশা ভাড়া = 20 × কিমি + 30 হলে derivative সোজা 20 — প্রতি কিমিতে ভাড়া ২০ টাকা করে বাড়ে, কোনো হিসাবই লাগে না।

## 3. The power rule — for curves

Most interesting functions in ML aren't straight lines — they curve. The **power rule** handles any `x` raised to a power:
```
d/dx (xⁿ) = n · x^(n-1)
```
**Worked examples:**
```
f(x) = x²      →  f'(x) = 2x        (at x=3: slope = 6 — steeper further from 0)
f(x) = x³      →  f'(x) = 3x²       (at x=2: slope = 12)
f(x) = 5x²     →  f'(x) = 10x       (constant multiplier carries through)
f(x) = 4       →  f'(x) = 0         (a constant never changes — zero slope, flat line)
```
🔑 **Why this matters:** the loss function `L = ½(ŷ−y)²` you'll see everywhere in ML is exactly this pattern (`x²` shape) — its derivative `(ŷ−y)` is the very first term of every backpropagation calculation.

> 🇧🇩 **সহজ বাংলায়:** বাঁকা লাইনের ঢাল জায়গায় জায়গায় বদলায়, তাই power rule: xⁿ-এর derivative = n·x^(n−1) — power-টা সামনে নামিয়ে আনো, power থেকে ১ কমাও। যেমন x² → 2x, x³ → 3x²। মনে রাখো, ML-এর loss function (ŷ−y)² ঠিক এই x² আকৃতির — তাই এই ছোট rule-টাই backpropagation-এর প্রথম ধাপ।

## 4. The chain rule — for FUNCTIONS INSIDE functions

This is the single most important rule for deep learning, because a neural network is nothing but functions nested inside functions (layer inside layer inside layer). The **chain rule** says: to differentiate a composed function `f(g(x))`, multiply the derivative of the outer function by the derivative of the inner function.
```
d/dx [f(g(x))] = f'(g(x)) × g'(x)
```

**Worked example:** let `y = (3x + 1)²`. Here the OUTER function is "squaring" and the INNER function is `g(x) = 3x+1`.
```
Outer derivative (treating g(x) as one blob): 2 × g(x) = 2(3x+1)
Inner derivative: g'(x) = 3

Chain rule: dy/dx = 2(3x+1) × 3 = 6(3x+1) = 18x + 6
```
**Check by expanding directly:** `y = (3x+1)² = 9x² + 6x + 1`, so `dy/dx = 18x + 6` — matches ✓.

🔑 **Why this matters:** a network with 3 layers is literally `f3(f2(f1(x)))` — functions inside functions inside functions. Backpropagation is the chain rule applied repeatedly, once per layer, working from the output back to the first layer. Every gradient in Lesson 4 of the Deep Learning folder is built from exactly this rule.

> 🇧🇩 **সহজ বাংলায়:** Chain rule মানে — ফাংশনের ভেতরে ফাংশন থাকলে, বাইরেরটার derivative × ভেতরেরটার derivative। ধরো পেঁয়াজের খোসা ছাড়াচ্ছ — এক স্তর করে, বাইরে থেকে ভেতরে। Neural network-ও ঠিক তাই: f3(f2(f1(x))) — layer-এর ভেতরে layer; backpropagation মানে এই chain rule-টাই বারবার, layer ধরে ধরে প্রয়োগ করা। উপরের উদাহরণে দেখো — দুই পথেই উত্তর 18x + 6, মানে এটা কোনো জাদু না, সঠিক গণিত।

## 5. Common derivatives used constantly in ML
| Function | Derivative | Where it shows up |
|---|---|---|
| `c` (constant) | `0` | Bias terms that don't depend on the variable being differentiated |
| `xⁿ` | `n·x^(n-1)` | MSE loss (`x²` shape) |
| `sigmoid(x)` | `sigmoid(x)·(1−sigmoid(x))` | Every sigmoid-activated neuron's backward pass |
| `tanh(x)` | `1 − tanh(x)²` | RNN hidden states |
| `eˣ` | `eˣ` (unchanged!) | Softmax, exponential terms |

> 🇧🇩 **সহজ বাংলায়:** এই টেবিলটা মুখস্থ করার জন্য না — বইয়ের শেষের সূত্র-তালিকার মতো, দরকারে ফিরে এসে দেখবে। শুধু eˣ-এর মজাটা খেয়াল করো: এর derivative সে নিজেই! আর sigmoid, tanh — এই নামগুলো Deep Learning lesson-এ বারবার আসবে, তখন এই টেবিলই তোমার বন্ধু।

## 6. Multiple variables — partial derivatives and the gradient
A neural network's loss depends on MANY weights at once, not just one `x`. A **partial derivative** (`∂L/∂w1`) asks: "holding every OTHER weight fixed, how does the loss change if I nudge JUST `w1`?" Compute one partial derivative per weight, exactly the same way as above, treating all other variables as constants.

The **gradient** is simply the collection of ALL partial derivatives, written as one vector:
```
∇L = [∂L/∂w1, ∂L/∂w2, ∂L/∂w3, ...]
```
This vector points in the direction of STEEPEST INCREASE of the loss — which is exactly why gradient descent (next lesson) moves in the OPPOSITE direction.

✅ **Done-when:** you can differentiate `y=(2x-1)²` using the chain rule by hand, and explain in one sentence what a partial derivative is.

> 🇧🇩 **সহজ বাংলায়:** মডেলের loss তো একটা x-এর ওপর না, লাখো weight-এর ওপর নির্ভর করে। Partial derivative (∂L/∂w1) জিজ্ঞেস করে — বাকি সব weight ঠিক রেখে শুধু w1 একটু নাড়ালে loss কতটা বদলায়? সব weight-এর এমন উত্তর এক লিস্টে সাজালে যেটা পাও, সেটাই gradient (∇L)। এই vector দেখায় loss কোন দিকে সবচেয়ে দ্রুত বাড়ে — তাই আমরা যাই ঠিক তার উল্টো দিকে (পরের lesson)।

---

## 🎓 Recap
- Derivative = slope = "how much does output change per tiny change in input"
- Power rule handles `xⁿ`; chain rule handles functions nested inside functions
- A neural network IS nested functions — backpropagation is the chain rule, applied layer by layer
- The gradient = a vector of partial derivatives, one per weight, pointing toward steepest increase in loss

✅ **Before Lesson 3 (Gradient Descent):** you should be comfortable computing a derivative using the chain rule without looking at the formula.

> 🇧🇩 **সহজ বাংলায়:** এক লাইনে পুরো lesson: derivative = ঢাল, chain rule = ভেতরে-ভেতরে ফাংশনের ঢাল বের করার কৌশল, আর gradient = সব weight-এর ঢালের লিস্ট। এটুকু হাতে করতে পারলেই backpropagation-এর গণিত আর জাদু মনে হবে না। y=(2x−1)² নিজে খাতায় করে তবেই পরের lesson-এ যাও।
