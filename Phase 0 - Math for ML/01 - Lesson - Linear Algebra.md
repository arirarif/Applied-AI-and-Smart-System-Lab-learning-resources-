# 01 — Lesson: Linear Algebra for ML

Linear algebra is the language every ML/DL model is written in. A dataset is a matrix. A neural network layer is a matrix multiplication. This lesson builds every piece you need, from scratch, with worked examples.

🇧🇩 **সহজ বাংলায়:** Linear algebra হলো সেই ভাষা যাতে প্রতিটা ML/DL মডেল লেখা হয়। ডেটাসেট একটা matrix, নেটওয়ার্কের প্রতিটা লেয়ার একটা matrix multiplication।

---

## 1. Scalars & Vectors

A **scalar** is just a single number: `5`, `-3.2`, `0.01`. In ML, a scalar is one measurement — one feature value, one weight, one bias.

A **vector** is an ORDERED list of numbers, written as a column or row:
```
v = [2, 5, 1]     (a 3-dimensional vector — 3 numbers, in order)
```
In ML, a vector usually represents ONE data point: `[age, income, hours_studied]` might be `[23, 45000, 12]` for one student. Order matters — swapping positions changes the meaning.

**Vector addition** — add matching positions:
```
[2, 5, 1] + [1, 0, 3] = [2+1, 5+0, 1+3] = [3, 5, 4]
```

**Scalar multiplication** — multiply every entry by the same number:
```
3 × [2, 5, 1] = [3×2, 3×5, 3×1] = [6, 15, 3]
```

**Dot product** — multiply matching positions, then sum everything:
```
[2, 5, 1] · [1, 0, 3] = (2×1) + (5×0) + (1×3) = 2 + 0 + 3 = 5
```
🔑 **This is the single most important operation in this whole lesson.** Every neuron's weighted sum (`w1·x1 + w2·x2 + ... + b`) is a dot product between the weight vector and the input vector, plus a bias.

✅ **Done-when:** you can add two 3-number vectors and compute their dot product without looking at this page.

> 🇧🇩 **সহজ বাংলায়:** Scalar মানে একটা মাত্র সংখ্যা — যেমন তোমার বয়স ২৩। Vector মানে সাজানো একটা লিস্ট — যেমন [বয়স, আয়, পড়ার ঘণ্টা] = [23, 45000, 12], এক ছাত্রের পুরো তথ্য এক লাইনে; ক্রম বদলালে মানেই বদলে যায়। আর dot product? ধরো তুমি বাজারে গেলে: ২ কেজি চাল × ৮০ টাকা + ১ কেজি ডাল × ১৪০ টাকা = মোট বিল — মিলে-যাওয়া ঘরগুলো গুণ করে সব যোগ করা। Neural network-এর প্রতিটা neuron ঠিক এই বাজার-বিলের হিসাবটাই করে — শুধু দামের জায়গায় থাকে weight।

---

## 2. Linear Equations & Linear Systems

A **linear equation** relates variables using only addition, subtraction, and multiplication by constants — no squares, no products of variables:
```
2x + 3y = 12        ← linear (straight line if plotted)
x² + y = 12         ← NOT linear (x is squared)
```

A **linear system** is several linear equations sharing the same variables, solved together:
```
2x + y = 10
 x - y = 2
```
**Solving by substitution:** from equation 2, `x = y + 2`. Substitute into equation 1:
```
2(y+2) + y = 10
2y + 4 + y = 10
3y = 6
y = 2  →  x = y + 2 = 4
```
Check: `2(4) + 2 = 10` ✓ and `4 - 2 = 2` ✓. **Solution: x=4, y=2.**

🔑 **Why this matters:** training a model means solving (approximately, for millions of variables) a giant system like this — "what weight values make the predictions match the data?" Gradient descent (Lesson 3) is how we solve such systems when there are too many variables to substitute by hand.

> 🇧🇩 **সহজ বাংলায়:** ধরো দুই বন্ধুর বাজারের বিল থেকে দুটো তথ্য পেলে — 2x + y = 10 আর x − y = 2; দুটো মিলিয়ে বের করলে x=4, y=2। এটাই linear system solve করা। মডেল training মানেও ঠিক এই কাজ — শুধু ২টা variable-এর জায়গায় লাখো weight, তাই হাতে substitution সম্ভব না; সেজন্যই gradient descent লাগে (Lesson 3-এ শিখবে)।

---

## 3. Matrices

A **matrix** is a rectangular grid of numbers — rows × columns:
```
A = [1  2  3]      A is 2×3 (2 rows, 3 columns)
    [4  5  6]
```
In ML, an entire **dataset** is a matrix: each ROW is one data point (one student, one image), each COLUMN is one feature (age, income, pixel value).

**Matrix addition** (same shape only) — add matching positions, exactly like vectors:
```
[1 2]   [5 0]   [6 2]
[3 4] + [1 1] = [4 5]
```

**Scalar multiplication** — multiply every entry:
```
2 × [1 2] = [2 4]
    [3 4]   [6 8]
```

> 🇧🇩 **সহজ বাংলায়:** Matrix হলো সংখ্যার একটা টেবিল — ঠিক ক্লাসের রেজাল্ট শিটের মতো: প্রতিটা row একেকজন ছাত্র, প্রতিটা column একেকটা সাবজেক্টের নম্বর। ML-এ পুরো dataset-ই এমন একটা matrix — row মানে একটা data point, column মানে একটা feature। আর matrix-এর যোগ ও scalar গুণ vector-এর মতোই সহজ — ঘরে ঘরে মিলিয়ে করো।

---

## 4. Matrix Multiplication — the operation that runs every neural network

This is the big one. To multiply matrix A (size m×n) by matrix B (size n×p), the INNER dimensions must match (A's columns = B's rows), and the result is m×p.

**Rule:** each entry of the result = the DOT PRODUCT of a row from A with a column from B.

**Worked example** — A is 2×3, B is 3×2:
```
A = [1  2  3]        B = [ 1   0]
    [4  5  6]            [ 0   1]
                         [-1   2]
```
Result C = A×B will be 2×2.

**C[row1,col1]** = row 1 of A · column 1 of B = `[1,2,3] · [1,0,-1]` = `(1×1)+(2×0)+(3×-1)` = `1+0-3` = **-2**

**C[row1,col2]** = row 1 of A · column 2 of B = `[1,2,3] · [0,1,2]` = `(1×0)+(2×1)+(3×2)` = `0+2+6` = **8**

**C[row2,col1]** = row 2 of A · column 1 of B = `[4,5,6] · [1,0,-1]` = `(4×1)+(5×0)+(6×-1)` = `4+0-6` = **-2**

**C[row2,col2]** = row 2 of A · column 2 of B = `[4,5,6] · [0,1,2]` = `(4×0)+(5×1)+(6×2)` = `0+5+12` = **17**

```
Result: C = [-2   8]
            [-2  17]
```

🔑 **This is exactly what a neural network layer does.** If A is a batch of input data (rows = data points, columns = features) and B is a layer's weight matrix (columns = neurons), then A×B computes the weighted sum for EVERY neuron, for EVERY data point in the batch, in one operation. That's why GPUs (built for fast matrix multiplication) are what made deep learning practical.

✅ **Done-when:** you can multiply a 2×3 matrix by a 3×2 matrix by hand, matching the steps above, without skipping any dot product.

> 🇧🇩 **সহজ বাংলায়:** ভয় পেয়ো না — matrix multiplication আসলে অনেকগুলো dot product একসাথে করা, আর কিছুই না। A-এর প্রতিটা row-কে B-এর প্রতিটা column-এর সাথে dot product করো, উত্তরটা বসাও সেই ঘরে। শর্ত একটাই: A-এর column সংখ্যা = B-এর row সংখ্যা (ভেতরের মাপ দুটো মিলতে হবে)। উপরের চারটা ধাপ নিজে খাতায় করে মিলিয়ে দেখো — মিলে গেলে বুঝবে তুমি neural network-এর মূল হিসাবটাই শিখে ফেলেছ!

---

## 5. Two extra pieces worth knowing
- **Identity matrix** — a square matrix with 1s on the diagonal, 0s elsewhere (e.g. `[[1,0],[0,1]]`). Multiplying anything by it changes nothing — it's the matrix version of multiplying by 1.
- **Transpose** — flip a matrix over its diagonal (rows become columns). Written `Aᵀ`. Used constantly in backprop formulas and in reshaping data for layers.

> 🇧🇩 **সহজ বাংলায়:** Identity matrix হলো matrix জগতের "১" — কোনো কিছুকে এটা দিয়ে গুণ করলে সে অপরিবর্তিতই থাকে। আর transpose (Aᵀ) মানে টেবিলটা কাত করে দেওয়া — row-গুলো column হয়ে যায়। এখন শুধু নাম দুটো চিনে রাখো, backpropagation শেখার সময় এরা বারবার সামনে আসবে।

---

## 🎓 Recap
- A vector = an ordered list of numbers (one data point); a matrix = a grid of numbers (many data points, or a set of weights)
- Dot product = multiply matching entries, sum them — the core of every neuron's calculation
- Matrix multiplication = every row-column pair becomes one dot product — the core of every neural network layer, computed for a whole batch at once
- Linear systems are what training is ultimately solving; gradient descent is how we solve them at ML scale

✅ **Before Lesson 2 (Calculus):** redo the 2×3 × 3×2 example with your own numbers, from memory.

> 🇧🇩 **সহজ বাংলায়:** পুরো lesson এক লাইনে: ডেটা থাকে vector আর matrix-এ, আর সব হিসাবের প্রাণ হলো dot product। Matrix multiplication মানে অনেকগুলো dot product একসাথে — এটাই neural network-এর প্রতিটা layer-এর কাজ। পরের lesson-এ যাওয়ার আগে নিজের সংখ্যা দিয়ে 2×3 × 3×2 উদাহরণটা একবার করে ফেলো — মুখস্থ না, হাতে-কলমে।
