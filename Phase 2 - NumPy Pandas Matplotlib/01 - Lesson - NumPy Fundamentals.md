# 01 — Lesson: NumPy Fundamentals

NumPy is where the Linear Algebra lesson (Phase 0) becomes real, runnable code — every vector and matrix operation you worked out by hand becomes one line of NumPy.

🇧🇩 **সহজ বাংলায়:** Phase 0-এর Linear Algebra যা হাতে করেছিলেন, NumPy সেটাই কোডে করে — এক লাইনে।

---

## 1. Why NumPy instead of plain Python lists

A Python list can hold numbers, but every operation on it needs an explicit loop, and it's slow for large data:
```python
# Plain Python — need a loop
a = [1, 2, 3]
b = [4, 5, 6]
result = [a[i] + b[i] for i in range(len(a))]   # [5, 7, 9]

# NumPy — vectorized, no loop, much faster
import numpy as np
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
result = a + b                                   # array([5, 7, 9])
```
🔑 **Why this matters:** NumPy arrays (`ndarray`) store data in a fixed-type, contiguous memory block and push loops down into fast C code. Every ML/DL library (Pandas, PyTorch, scikit-learn) is built on top of this same idea.

> 🇧🇩 **সহজ বাংলায়:** Python list দিয়ে দুইটা লিস্ট যোগ করতে হলে loop চালাতে হয় — ধীরে চলে। NumPy array-তে শুধু `a + b` লিখলেই কাজ শেষ, কারণ ভেতরে fast C code হিসাবটা করে দেয়। ধরো এক লাখ ছাত্রের নম্বরে ৫ করে বোনাস যোগ করবে — list হলে এক লাখ বার loop, আর NumPy-তে এক লাইন! মনে রাখো, Pandas, PyTorch, scikit-learn — সবই এই NumPy-র কাঁধেই দাঁড়িয়ে আছে।

## 2. Creating arrays
```python
np.array([1, 2, 3])              # from a list
np.zeros((2, 3))                 # 2x3 array of zeros
np.ones((3, 3))                  # 3x3 array of ones
np.arange(0, 10, 2)              # [0, 2, 4, 6, 8] — like range(), but returns an array
np.linspace(0, 1, 5)             # [0, 0.25, 0.5, 0.75, 1.0] — 5 evenly-spaced points
np.random.rand(2, 2)             # 2x2 array of random values 0-1
```

> 🇧🇩 **সহজ বাংলায়:** array বানানোর কয়েকটা রাস্তা মনে রাখো — `np.array()` মানে নিজের লিস্ট থেকে বানানো, `np.zeros()` / `np.ones()` মানে সব শূন্য বা এক দিয়ে ভরা খালি ফ্রেম, `np.arange()` হলো Python-এর range()-এর array ভার্সন, আর `np.random.rand()` দেয় এলোমেলো সংখ্যা। ML-এ model-এর শুরুর weight random দিয়েই বানানো হয় — তাই এগুলো সামনে বারবার লাগবে।

## 3. Indexing &amp; slicing — like Python lists, extended to multiple dimensions
```python
arr = np.array([[1, 2, 3], [4, 5, 6]])   # a 2x3 array (matrix)
arr[0, 1]        # 2   — row 0, column 1
arr[:, 1]        # [2, 5] — ALL rows, column 1
arr[1, :]        # [4, 5, 6] — row 1, all columns
arr[0:1, 1:3]    # [[2, 3]] — slice both dimensions at once
```

> 🇧🇩 **সহজ বাংলায়:** নিয়মটা হলো `arr[row, col]` — আগে row, পরে column, আর `:` মানে "সবগুলো"। ধরো ক্লাসের রেজাল্ট শিট: `arr[:, 1]` মানে সব ছাত্রের দ্বিতীয় সাবজেক্টের নম্বর (একটা column ধরে টান), আর `arr[1, :]` মানে এক ছাত্রের সবগুলো নম্বর (একটা row ধরে টান)। খেয়াল করো — Python list-এর slicing-ই এখানে দুই দিকে চলে।

## 4. Reshaping — changing the array's shape without changing its data
```python
a = np.arange(6)          # [0, 1, 2, 3, 4, 5]
a.reshape(2, 3)            # [[0,1,2],[3,4,5]]  — same 6 numbers, new shape
a.reshape(2, 3).flatten()  # back to [0,1,2,3,4,5] — 1D again
```
🔑 **Why this matters:** reshaping is used constantly in ML — flattening a 28×28 image into a 784-length vector before feeding it into an MLP (Deep Learning Phase 1), or reshaping a batch of predictions to match the expected output shape.

> 🇧🇩 **সহজ বাংলায়:** reshape মানে একই সংখ্যাগুলোকে নতুন ছকে সাজানো — ডেটা একটুও বদলায় না, শুধু আকার বদলায়। ধরো তোমার কাছে ৬টা মার্বেল আছে — ২ সারি ৩ কলামে সাজাতে পারো, আবার এক লাইনে ৬টাও রাখতে পারো; মার্বেল কিন্তু সেই ৬টাই। ML-এ একটা 28×28 ছবিকে 784 লম্বা এক লাইনে flatten করতে এই reshape-ই লাগে।

## 5. Broadcasting — operating on different-shaped arrays
```python
arr = np.array([1, 2, 3])
arr + 10                   # [11, 12, 13] — the scalar 10 "broadcasts" to every element

matrix = np.array([[1, 2, 3], [4, 5, 6]])
matrix + np.array([10, 20, 30])   # adds [10,20,30] to EVERY row:
                                    # [[11,22,33],[14,25,36]]
```
**The rule (simplified):** NumPy compares shapes from the right; a dimension of size 1 (or a missing dimension) automatically stretches to match. This is what lets you add a bias vector to every row of a batch of data in one line — no manual loop needed.

> 🇧🇩 **সহজ বাংলায়:** broadcasting মানে ছোট জিনিসটা নিজে নিজে বড়টার সাথে মানিয়ে নেয়। `arr + 10` লিখলে ১০ প্রতিটা ঘরে যোগ হয়ে যায় — যেন কোম্পানি সবার মোবাইলে একসাথে ১০ টাকা রিচার্জ পাঠিয়ে দিল! আর matrix-এর সাথে এক সারি যোগ করলে সেই সারিটা প্রতিটা row-তে বসে যায়। এজন্যই neural network-এ bias যোগ করতে কোনো loop লিখতে হয় না।

## 6. Statistics
```python
a = np.array([[1, 2, 3], [4, 5, 6]])
a.mean()          # 3.5 — average of ALL elements
a.mean(axis=0)    # [2.5, 3.5, 4.5] — average DOWN each column
a.mean(axis=1)    # [2.0, 5.0]       — average ACROSS each row
a.sum(), a.std(), a.min(), a.max()   # same idea, same axis parameter
```
`axis=0` = collapse rows (result has one value per column) · `axis=1` = collapse columns (result has one value per row). This trips up almost everyone at first — always double-check by testing on a small array first.

> 🇧🇩 **সহজ বাংলায়:** axis নিয়ে গুলিয়ে ফেলা একদম স্বাভাবিক — সবাই ফেলে! মনে রাখো: `axis=0` মানে উপর-নিচে চেপে ফেলা (প্রতি column-এর একটা করে গড়), আর `axis=1` মানে ডানে-বামে চেপে ফেলা (প্রতি row-এর একটা করে গড়)। রেজাল্ট শিটে axis=0 দিলে পাও প্রতি সাবজেক্টের ক্লাস-গড়, আর axis=1 দিলে প্রতি ছাত্রের নিজের গড়। সন্দেহ হলেই ছোট একটা array-তে টেস্ট করে নাও।

## 7. Linear algebra basics — Phase 0, now runnable
```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

A + B            # element-wise addition
A * B            # element-wise multiplication (NOT matrix multiplication!)
A @ B            # matrix multiplication — the @ operator, or np.dot(A, B)
A.T              # transpose
```
🔑 **Why this matters:** `A @ B` is EXACTLY the hand-worked matrix multiplication from the Linear Algebra lesson — now computed instantly, for arrays of any size. This is the same operation every neural network layer performs.

> 🇧🇩 **সহজ বাংলায়:** সাবধান — `A * B` হলো ঘরে-ঘরে গুণ (element-wise), আর `A @ B` হলো আসল matrix multiplication; দুটো মোটেই এক না, আর এই ভুলটাই beginners সবচেয়ে বেশি করে। Phase 0-তে যে matrix multiplication কষ্ট করে হাতে করেছিলে, `@` সেটাই এক নিমেষে করে দেয়। খেয়াল করো — প্রতিটা neural network layer ভেতরে ভেতরে এই `@` কাজটাই করছে।

---

## 🎓 Recap
- NumPy arrays are fixed-type and vectorized — operations run without explicit Python loops, much faster than plain lists
- Indexing/slicing extends Python list syntax to multiple dimensions: `arr[row, col]`
- Reshaping changes shape without changing data — essential for flattening images, matching layer shapes
- Broadcasting lets you combine differently-shaped arrays without manual loops (adding a bias row to every row of a batch)
- `@` performs real matrix multiplication — the exact operation from Phase 0's Linear Algebra lesson, now in code

✅ **Before Lesson 2 (Pandas):** create a 3×3 NumPy array, compute its row-wise and column-wise mean, and multiply it by another 3×3 array using `@`.

> 🇧🇩 **সহজ বাংলায়:** পুরো লেসনের সারমর্ম — NumPy মানে loop ছাড়াই দ্রুত সংখ্যার হিসাব: indexing দিয়ে ডেটা ধরো, reshape দিয়ে আকার বদলাও, broadcasting দিয়ে ছোট-বড় মিলাও, আর `@` দিয়ে matrix গুণ করো। উপরের ছোট অনুশীলনটা নিজ হাতে টাইপ করে চালাও — শুধু পড়ে গেলে দুই দিন পরে ভুলে যাবে, হাতে করলে মনে থাকবে। তারপরই Pandas-এ যাও।
