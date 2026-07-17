# 03 — Lesson: Deep Learning Foundations (Phase 1)

## Machine Learning vs Deep Learning
In classical ML, YOU hand-pick the features (e.g., "email length", "number of exclamation marks") and feed them to a model. In deep learning, the model learns the features itself directly from raw data (pixels, raw text) by stacking many simple layers. Trade-off: deep learning needs much more data and compute, but removes the need for manual feature design.

🇧🇩 **সহজ বাংলায়:** ক্লাসিক ML-এ আপনি নিজে বৈশিষ্ট্য (feature) বেছে দেন। ডিপ লার্নিং নিজেই raw ডেটা থেকে বৈশিষ্ট্য শিখে নেয় — কিন্তু তার জন্য অনেক বেশি ডেটা লাগে।

## The Perceptron — the atom of every neural network
One neuron does exactly three things:
1. **Weighted sum:** multiply each input by its own weight, add them up, add one bias term → `z = w1·x1 + w2·x2 + ... + b`
2. **Activation:** pass `z` through a non-linear function (ReLU, Sigmoid, etc.)
3. **Output:** that's the neuron's single output number

**Worked example:** inputs `x1=2, x2=3`, weights `w1=0.5, w2=-0.2`, bias `b=1`.
```
z = (0.5 × 2) + (-0.2 × 3) + 1 = 1 - 0.6 + 1 = 1.4
ReLU(1.4)    = 1.4          (ReLU just keeps positives, zeros out negatives)
Sigmoid(1.4) = 1/(1+e^-1.4) ≈ 0.802   (squashes anything into 0-1)
```
Do this by hand once with your own numbers before writing any code — it removes all the "magic" from the next lessons.

> 🇧🇩 **সহজ বাংলায়:** একটা neuron আসলে বাজারের বিলের হিসাব — প্রতিটা input-কে তার weight (দাম) দিয়ে গুণ করো, সব যোগ করো, শেষে bias যোগ করো — এটাই z। তারপর z-কে activation function-এর ভেতর দিয়ে পাঠালে neuron-এর output বেরোয়। ReLU শুধু positive রাখে (negative হলে 0), আর Sigmoid যেকোনো সংখ্যাকে 0 থেকে 1-এর মধ্যে চেপে দেয়। নিজের সংখ্যা বসিয়ে একবার হাতে করো — দেখবে কোনো ম্যাজিক নেই।

## Why non-linearity (the activation function) is not optional
Without an activation function, stacking layers is pointless: a weighted sum of weighted sums is still just one big weighted sum (linear algebra fact — composing linear functions gives you another linear function). The activation function is what lets a network bend, curve, and separate data that a straight line can't. This is exactly the **limitation of linear models**: a plain linear model can only draw a straight line (or flat plane) to separate classes — real-world data (images, language, human behaviour) is rarely that neat.

> 🇧🇩 **সহজ বাংলায়:** activation function ছাড়া দশটা layer বসালেও লাভ নেই — সোজা লাইনের ওপর সোজা লাইন চাপালে সোজা লাইনই থাকে। কিন্তু বাস্তবের ডেটা (ছবি, ভাষা, মানুষের আচরণ) সোজা এক দাগে ভাগ করা যায় না — বাঁকানো সীমানা লাগে। সেই "বাঁকানোর ক্ষমতা"টাই activation function দেয় — এটাই linear model-এর সীমাবদ্ধতা কাটানোর চাবি।

## Loss functions — how "wrong" is measured
A loss function turns a prediction + true answer into ONE number to minimize.
- **Mean Squared Error (MSE)** — for regression (predicting a number): average of `(prediction − true value)²`. Squaring punishes big misses harder than small ones.
- **Cross-Entropy Loss** — for classification (predicting a category): heavily punishes confident WRONG predictions, barely punishes confident right ones. Intuition: predicting "99% cat" when it's actually a dog costs you far more than predicting "55% cat" and being wrong.

> 🇧🇩 **সহজ বাংলায়:** loss function হলো পরীক্ষার খাতায় নম্বর কাটার নিয়ম — prediction কতটা ভুল, তা একটা মাত্র সংখ্যায় মাপে। সংখ্যা predict করলে MSE: ভুলের square নেয়, তাই বড় ভুলে শাস্তি অনেক বেশি। আর category predict করলে Cross-Entropy: "৯৯% নিশ্চিত" বলে ভুল করলে বিশাল শাস্তি, দ্বিধা নিয়ে ভুল করলে ছোট শাস্তি — আত্মবিশ্বাসী ভুলকেই সবচেয়ে বেশি মার দেয়।

## From one neuron to a network — the MLP
Stack neurons side-by-side into a **layer**. Stack layers one after another → a **Multi-Layer Perceptron (MLP)**: `input layer → hidden layer(s) → output layer`. **Forward propagation** just means: push the input through every layer left to right, in order, until you reach the output — exactly the same one-neuron calculation above, repeated and chained.

**Worked mini-network** (2 inputs → 1 hidden layer of 2 neurons → 1 output neuron), all using ReLU:
```
Inputs: x1=1, x2=2

Hidden neuron A: weights (0.3, 0.6), bias 0   → z = 0.3(1) + 0.6(2) + 0 = 1.5   → ReLU = 1.5
Hidden neuron B: weights (-0.5, 0.4), bias 0.1 → z = -0.5(1) + 0.4(2) + 0.1 = 0.4 → ReLU = 0.4

Output neuron: weights (0.7, -0.2) applied to (A, B), bias 0
  z = 0.7(1.5) + (-0.2)(0.4) + 0 = 1.05 - 0.08 = 0.97   → this is the network's output
```
That's it — every "deep" network is this same operation, just repeated across many more layers and neurons.

> 🇧🇩 **সহজ বাংলায়:** অনেক neuron পাশাপাশি বসালে একটা layer, আর অনেক layer পরপর সাজালে MLP — ব্যস, এটাই "network"। Forward propagation মানে খুব সাধারণ জিনিস: input বাঁ দিক থেকে ঢুকিয়ে প্রতিটা layer পার করিয়ে ডান দিকে output পড়া। ওপরের worked example-টা খেয়াল করো — মাত্র ৩টা neuron, আর প্রতিটাই সেই একই গুণ-যোগ-activation হিসাব।

## ANN-based classification & regression
The SAME architecture (MLP) does both jobs — only the last layer and the loss function change:
- **Regression** → output layer has 1 neuron, no activation (or linear), trained with MSE
- **Classification** → output layer has one neuron per class, Sigmoid (2 classes) or Softmax (many classes), trained with Cross-Entropy

✅ **Before Phase 2:** you should be able to draw a small MLP on paper, plug in numbers, and compute the output entirely by hand.

> 🇧🇩 **সহজ বাংলায়:** মজার ব্যাপার — একই MLP দুই কাজই পারে, শুধু শেষ layer আর loss বদলায়। সংখ্যা বের করতে চাইলে (যেমন বাড়ির দাম) শেষে ১টা neuron আর MSE; category বের করতে চাইলে (বিড়াল না কুকুর) প্রতি class-এ ১টা neuron, Sigmoid/Softmax আর Cross-Entropy। Phase 2-তে যাওয়ার আগে কাগজে একটা ছোট MLP এঁকে হাতে হিসাব করে দেখাও — নিজের কাছে নিজের পরীক্ষা।
