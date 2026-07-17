# 01 — Project: MNIST · Customer Churn · House Price with ANNs

Three projects, one shared skeleton: the PyTorch training pipeline from the Deep Learning folder's Lesson 04 (forward → loss → backward → optimizer step → zero gradients → repeat). Each project changes only the data, the output layer, and the loss function — proving to yourself that the SAME architecture handles image classification, churn prediction, and price regression.

🇧🇩 **এক কথায়:** তিনটা প্রজেক্ট, একটাই কাঠামো — শুধু ডেটা, শেষ লেয়ার, আর loss function বদলায়। একই নেটওয়ার্ক তিন রকম সমস্যা সমাধান করে।

---

## Project 1 — MNIST Digit Recognition (target: ≥97% accuracy)
The "hello world" of deep learning: classify 28×28 grayscale images of handwritten digits (0–9).

- **Data:** built into PyTorch — `torchvision.datasets.MNIST` downloads it in one line; no Kaggle needed
- **Architecture:** flatten each 28×28 image into a 784-length vector (the reshaping from Phase 2's NumPy lesson!) → 2 hidden layers with ReLU → output layer of **10 neurons + Softmax** (one per digit)
- **Loss:** Cross-Entropy (classification — from the DL folder's Lesson 03)
- **Training tips for reaching ≥97%:** Adam optimizer (lr=0.001), batch size 64, ~10 epochs is typically enough; if stuck around 95-96%, add a third hidden layer or train a few more epochs before reaching for anything fancier
- 📖 **learnpytorch.io chapter 3** builds this exact project if you want a guided version — but type it yourself, don't copy-paste

✅ **Done-when:** test accuracy ≥97% printed from YOUR notebook, plus a small grid of test images displayed with predicted vs actual labels (Matplotlib, Phase 2) — including at least one the model got WRONG (looking at failures teaches more than staring at successes).

> 🇧🇩 **সহজ বাংলায়:** MNIST হলো deep learning-এর হাতেখড়ি — হাতে লেখা ০–৯ সংখ্যার ছবি চেনা। ২৮×২৮ ছবিটাকে ৭৮৪ লম্বা এক লাইনে flatten করে network-এ ঢুকাও, শেষে ১০টা neuron + Softmax বলে দেয় কোন সংখ্যার সম্ভাবনা কত। Adam optimizer (lr=0.001) আর ১০ epoch-এই সাধারণত ৯৭% পার হয়ে যায়। আর মডেল যেটা ভুল করেছে সেটা দেখা জরুরি — পরীক্ষার খাতা ফেরত পেয়ে ভুলগুলো দেখার মতো, ভুল থেকেই সবচেয়ে বেশি শেখা যায়।

## Project 2 — Customer Churn Prediction
Predict which customers will leave a service (binary classification) from tabular data.

- **Data:** Kaggle "Telco Customer Churn" (the standard one)
- **Prep is the real work here:** one-hot encode categorical columns (Phase 3, Lesson 2), scale numeric features, handle the class imbalance awareness from the fraud project (churners are the minority — report precision/recall, not just accuracy)
- **Architecture:** same MLP skeleton → output layer of **1 neuron + Sigmoid** (binary)
- **Loss:** Binary Cross-Entropy (`nn.BCELoss`)

✅ **Done-when:** trained model evaluated with precision/recall on a held-out test set, plus a 2-3 sentence comparison against a Random Forest (Phase 4) on the same split — does the neural network actually beat the simpler model here? (On small tabular data, often it DOESN'T — an honest finding worth writing down.)

> 🇧🇩 **সহজ বাংলায়:** Churn মানে কাস্টমার কোম্পানি ছেড়ে চলে যাওয়া — যেমন কেউ এক মোবাইল অপারেটর ছেড়ে অন্যটায় চলে যায়। এখানে আসল খাটুনি ডেটা প্রস্তুতিতে: category কলামগুলো one-hot encode করা, সংখ্যাগুলো scale করা। আর খেয়াল করো — চলে-যাওয়া কাস্টমার সংখ্যায় কম, তাই শুধু accuracy দেখলে ধোঁকা খাবে; precision/recall দেখো। শেষে Random Forest-এর সাথে সৎ তুলনাটা করো — ছোট tabular ডেটায় অনেক সময় neural network-ই হারে, আর সেটা লিখে রাখাটাও একটা দামি শেখা।

## Project 3 — House Price Prediction with ANNs
Predict a continuous price (regression) from house features.

- **Data:** Kaggle "House Prices - Advanced Regression Techniques" (or reuse any housing dataset from Phase 3)
- **Architecture:** same MLP skeleton → output layer of **1 neuron, NO activation** (regression — from the DL folder's Lesson 03: only the last layer and loss change)
- **Loss:** MSE — the exact loss you differentiated by hand in the backprop lesson
- **Evaluate:** RMSE and R² (Phase 3, Lesson 3) so results are comparable with your Phase 3 linear-regression numbers on similar data

✅ **Done-when:** RMSE/R² reported on a test set, plus the same honest comparison — did the ANN beat plain multiple regression from Phase 3?

> 🇧🇩 **সহজ বাংলায়:** এবার regression — বাড়ির দাম একটা continuous সংখ্যা, তাই শেষ লেয়ারে ১টা neuron আর কোনো activation নেই। Loss হিসেবে MSE — সেই একই জিনিস যেটার derivative তুমি backprop লেসনে হাতে বের করেছিলে। RMSE আর R² দিয়ে মাপো, যাতে Phase 3-এর linear regression-এর ফলাফলের সাথে তুলনা করা যায় — মনে রাখো, একই মিটারে না মাপলে তুলনা হয় না।

---

## 📌 All three, done-when checklist
- [ ] MNIST ≥97% + prediction grid including at least one failure case
- [ ] Churn: precision/recall + honest ANN-vs-Random-Forest comparison
- [ ] House Price: RMSE/R² + honest ANN-vs-linear-regression comparison
- [ ] All three on GitHub, each README stating: architecture, loss, final metrics, one limitation

🇧🇩 **সহজে:** তিনটাই একই training pipeline — পার্থক্য শুধু শেষ লেয়ার আর loss। আর প্রতিটাতে সৎ তুলনা: সাধারণ মডেলের চেয়ে নিউরাল নেটওয়ার্ক আসলেই ভালো করল কি না, লিখে রাখুন।
