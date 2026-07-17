# 03 — Lesson: Gradient Descent

Gradient descent is HOW a model learns — it's the algorithm that takes the derivative from Lesson 2 and actually uses it to improve the model, one small step at a time.

🇧🇩 **সহজ বাংলায়:** Gradient descent হলো মডেল শেখার আসল পদ্ধতি — Lesson 2-এর derivative ব্যবহার করে ছোট ছোট ধাপে মডেলকে উন্নত করে।

---

## 1. The picture: a ball rolling downhill

Imagine the loss function as a landscape of hills and valleys — you want to find the LOWEST point (minimum loss). You're standing somewhere on this landscape, blindfolded, and can only feel the slope under your feet. **Gradient descent's strategy: feel which direction is downhill, take a small step that way, repeat.**

> 🇧🇩 **সহজ বাংলায়:** ধরো ঘন কুয়াশায় পাহাড়ের গায়ে দাঁড়িয়ে আছ, চোখে কিছুই দেখছ না — শুধু পায়ের নিচের ঢালটা টের পাচ্ছ। নামার বুদ্ধি একটাই: যেদিকে ঢাল নামছে সেদিকে ছোট এক পা ফেলো, আবার ঢাল দেখো, আবার পা ফেলো। এটাই gradient descent — loss-এর পাহাড় থেকে সবচেয়ে নিচু জায়গাটা (minimum loss) খুঁজে বের করা।

## 2. The update rule

```
new_x = old_x − learning_rate × f'(old_x)
```
- `f'(old_x)` (the derivative/gradient) tells you the slope's direction at your current position
- `learning_rate` controls how big a step you take
- The MINUS sign is what makes this "descent" — you always move OPPOSITE to the slope, i.e. downhill

> 🇧🇩 **সহজ বাংলায়:** সূত্রটা ভেঙে দেখো: f'(old_x) বলে ঢাল কোন দিকে, learning_rate বলে পা কত বড় ফেলবে, আর minus চিহ্নটা নিশ্চিত করে তুমি ঢালের উল্টো দিকে — অর্থাৎ নিচের দিকে — যাচ্ছ। পুরো deep learning-এ এই এক লাইনের সূত্রই মডেল শেখার আসল ইঞ্জিন।

## 3. Fully worked example — minimizing a simple function

Let's minimize `f(x) = (x−3)² + 1` — a bowl shape with its lowest point at `x=3` (where `f(3)=1`). Its derivative (power + chain rule from Lesson 2): `f'(x) = 2(x−3)`.

**Starting point:** `x0 = 0`, learning rate `= 0.1`.

| Iteration | x (current) | f'(x) = 2(x−3) | Update: x − 0.1×f'(x) | New x | f(x) (loss) |
|---|---|---|---|---|---|
| 1 | 0 | 2(0−3) = **−6** | 0 − 0.1×(−6) = 0 + 0.6 | **0.6** | 6.76 |
| 2 | 0.6 | 2(0.6−3) = **−4.8** | 0.6 − 0.1×(−4.8) | **1.08** | 4.686 |
| 3 | 1.08 | 2(1.08−3) = **−3.84** | 1.08 + 0.384 | **1.464** | 3.359 |
| 4 | 1.464 | 2(1.464−3) = **−3.072** | 1.464 + 0.3072 | **1.7712** | 2.510 |
| 5 | 1.7712 | 2(1.7712−3) = **−2.4576** | 1.7712 + 0.24576 | **2.017** | 1.966 |

Starting loss was `f(0) = 10`; after 5 steps it's already down to `1.966`, steadily approaching the true minimum of `1` (at `x=3`). **Every step, `x` moves closer to 3, and the update amount shrinks as the slope flattens near the minimum** — exactly the "ball slowing down as it nears the bottom of the valley" picture.

✅ **Done-when:** you can run 2 more iterations by hand (iteration 6 and 7) and confirm `x` keeps approaching 3.

> 🇧🇩 **সহজ বাংলায়:** টেবিলটা মন দিয়ে দেখো — x প্রতি ধাপে 3-এর দিকে এগোচ্ছে (0 → 0.6 → 1.08 → ...) আর loss কমছে (10 → 6.76 → ... → 1.966)। আরেকটা জিনিস খেয়াল করো: ধাপগুলো ছোট হয়ে আসছে — বলটা ভ্যালির তলার কাছে এসে ধীর হয়ে যাচ্ছে, কারণ ঢাল (gradient) সেখানে ছোট। খাতায় iteration 6 আর 7 নিজে করো — এটাই এই lesson-এর আসল পরীক্ষা।

## 4. What happens when the learning rate is wrong

**Too small** (e.g. `0.001`): the ball creeps down the hill in tiny steps — technically correct, but painfully slow, needing thousands of iterations to converge.

**Too big** (e.g. `1.5`) — worked example, same function, same starting point:
```
x0 = 0,  f'(0) = -6
x1 = 0 - 1.5×(-6) = 9        f(9) = (9-3)² + 1 = 37     ← WORSE than the start (10)!

x1 = 9,  f'(9) = 2(9-3) = 12
x2 = 9 - 1.5×12 = -9         f(-9) = (-9-3)² + 1 = 145  ← even worse, diverging
```
The step overshoots PAST the minimum and lands even further away on the other side — each iteration gets worse instead of better. This is why choosing the learning rate is one of the most important hyperparameter decisions in Phase 3/Phase 2 of your Deep Learning lessons.

🔑 **Rule of thumb in practice:** start with a commonly-used value (often `0.001`–`0.01` for Adam), watch the loss curve, and adjust — if loss explodes or oscillates wildly, the rate is too high; if it barely moves after many epochs, it's too low.

> 🇧🇩 **সহজ বাংলায়:** Learning rate হলো তোমার পায়ের সাইজ। বেশি ছোট হলে পিঁপড়ার মতো হাঁটবে — পৌঁছাবে ঠিকই, কিন্তু হাজার হাজার ধাপ লাগবে। বেশি বড় হলে লাফ দিয়ে ভ্যালির এপার থেকে ওপারে চলে যাবে — প্রতিবার আরও দূরে: loss ১০ থেকে ৩৭, তারপর ১৪৫! তাই training-এর সময় loss হঠাৎ বেড়ে গেলে বা লাফালাফি করলে প্রথম সন্দেহ — learning rate বেশি বড়।

## 5. From "one number x" to "millions of weights"

This lesson minimized a function of ONE variable by hand. A real neural network does the EXACT same update rule, simultaneously, for every single weight — using the gradient vector from Lesson 2 (`∇L`, one partial derivative per weight) instead of a single `f'(x)`. Conceptually nothing changes; there are just millions of these updates happening at once, computed efficiently via backpropagation + matrix multiplication (Lesson 1).

> 🇧🇩 **সহজ বাংলায়:** সুখবর — নতুন কিছু শেখার নেই! একটা x-এর জন্য যে সূত্র শিখলে, লাখো weight-এর network-ও ঠিক সেই সূত্রই চালায় — শুধু f'(x)-এর জায়গায় থাকে gradient vector ∇L (প্রতি weight-এর জন্য একটা করে partial derivative, Lesson 2 থেকে), আর হিসাবটা হয় backpropagation + matrix multiplication দিয়ে, সব একসাথে।

## 6. A few real-world wrinkles (good to know, not needed yet)
- **Local minima / saddle points:** real loss landscapes (for deep networks) aren't a single smooth bowl — they have many dips and flat regions. In practice, this matters far less than the simple picture suggests; modern optimizers (Adam, from your Deep Learning Phase 2 lesson) handle it well.
- **Stochastic Gradient Descent (SGD):** instead of computing the exact gradient using the WHOLE dataset every step (slow), use a small random "batch" of data each step — noisier, but much faster, and works great in practice.
- **Mini-batches:** the practical middle ground almost everyone uses — a batch of, say, 32 or 64 examples per step, not the whole dataset and not just one example.

> 🇧🇩 **সহজ বাংলায়:** বাস্তবের loss-পাহাড় একটা মসৃণ বাটি না — অনেক খাদ আর সমতল জায়গা আছে (local minima, saddle point), তবে আধুনিক optimizer (যেমন Adam) এসব ভালোই সামলায়। আর পুরো dataset দিয়ে প্রতি ধাপে ঢাল মাপা খুব ধীর — তাই সবাই ছোট random batch (ধরো ৩২ বা ৬৪টা উদাহরণ) ব্যবহার করে: একটু এলোমেলো, কিন্তু অনেক দ্রুত। এগুলো এখন শুধু নাম চিনে রাখো, পরে বিস্তারিত আসবে।

---

## 🎓 Recap
- Gradient descent = the "ball rolling downhill" algorithm: `new_x = old_x − learning_rate × f'(old_x)`
- The gradient (derivative) tells you the slope's direction; the minus sign makes you go downhill
- Too small a learning rate = painfully slow; too big = overshoots and can diverge
- A real network runs this same update rule for millions of weights at once, using the gradient vector from Lesson 2

✅ **Before Lesson 4 (Probability):** you should be able to run 3 iterations of gradient descent by hand on a simple `(x−k)²` function, given any starting point and learning rate.

> 🇧🇩 **সহজ বাংলায়:** মূল কথা একটাই — ঢাল দেখো, উল্টো দিকে ছোট পা ফেলো, repeat। এই সহজ বুদ্ধিটাই ChatGPT থেকে শুরু করে দুনিয়ার সব মডেলকে শেখায়। (x−k)² ধরনের যেকোনো ফাংশনে ৩টা iteration হাতে করতে পারলেই তুমি পরের lesson-এর জন্য তৈরি।
