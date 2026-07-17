# 🗺️ Deep Learning — Beginner Study Plan

**Source of the topic list:** `../00 - AI-ML Course Outline (image to text).md` — Month 4 (Deep Learning) and Month 5 (CNN & RNN). Every topic bullet below is carried over **verbatim** from that outline, in the same order, so this plan never drifts from the official course structure. What's different here: each topic gets its own resource, a hands-on check, and more time — this is the slow, understand-it-properly version of the pipeline's Phase 5–6, not a different curriculum.

**Rule of the road:** one phase at a time, in order. A phase is "done" when its project/exercise runs — not when a video ends. All links live in `02 - Curated Resources (Pinned Links, No Searching).md`.

🇧🇩 **নিয়ম:** টপিক লিস্ট মূল কোর্স আউটলাইন থেকে হুবহু নেওয়া (Month 4 + Month 5) — শুধু এখানে প্রতিটা টপিকে বেশি সময়, বেশি রিসোর্স, আর হাতে-কলমে অনুশীলন।

---

## 🎬 PHASE 0 — Reality Check & Setup
*Not in the outline — just making sure the ground is solid before Month 4 starts.*

- Confirm you're comfortable with basic Python (variables, loops, functions, lists/dicts) and NumPy basics. If not, do `01 - AI ML Deep Learning` Phase 1–2 first.
- Set up **Google Colab** (colab.research.google.com) — free GPU, zero install, where ALL code below runs.
- Quick refresh only (not mastery): 3Blue1Brown's linear algebra + calculus series, and the "gradient descent = ball rolling downhill" picture.

✅ **Done-when:** Colab runs a test cell, and you can describe gradient descent in one sentence.

> 🇧🇩 **সহজ বাংলায়:** আগে মাঠ সমান করো, তারপর খেলা — এই phase-টা সেটাই। Python-এ হাত পাকা কি না দেখে নাও, ফ্রি Google Colab-এ একটা cell চালিয়ে দেখো, আর gradient descent-এর ছবিটা মাথায় নাও: পাহাড়ের ঢাল বেয়ে বল গড়িয়ে নিচে নামছে — এইটুকুই। Math-এ master হওয়ার দরকার নেই, চেনা-জানা থাকলেই চলবে।

---

## 🧠 PHASE 1 — Deep Learning Foundations
📖 **Full lesson:** `03 - Lesson - Phase 1 Deep Learning Foundations.md`
*Month 4, part A — the outline's own words:*
- Deep learning fundamentals & real-world applications
- Machine Learning vs Deep Learning comparison
- Neural network types overview
- Perceptron concept, training & loss functions
- Limitations of linear models
- Multi-Layer Perceptron (MLP) architecture & forward propagation
- ANN-based classification & regression projects

💡 **My explanation added on top:** traditional ML needs you to hand-pick features; deep learning learns the features itself by stacking layers. A perceptron is one neuron: weighted sum of inputs + bias → activation function. Stack many into layers = an MLP. "Forward propagation" just means: push the input through the layers left to right and read the output. Work through ONE tiny 3-neuron example completely by hand before writing any code — no calculator shortcuts.

✅ **Done-when:** you can draw a small MLP on paper and compute its forward pass by hand, and explain in one sentence why deep learning doesn't need hand-picked features.

> 🇧🇩 **সহজ বাংলায়:** এই phase-এ শিখবে neural network আসলে কী — একটা neuron মানে শুধু গুণ-যোগ আর একটা activation function, আর অনেক neuron স্তরে স্তরে সাজালে হয় MLP। খেয়াল করো, "Done-when" বলছে কাগজে-কলমে হিসাব করতে পারতে হবে — ক্যালকুলেটর ছাড়া একবার নিজে করলেই "ম্যাজিক" ভাবটা কেটে যাবে।

---

## 🔄 PHASE 2 — How Networks Learn: Backpropagation & PyTorch
📖 **Full lesson:** `04 - Lesson - Phase 2 Backpropagation and PyTorch.md`
*Month 4, part B — the outline's own words:*
- Backpropagation concept, intuition & mathematics
- PyTorch tensors, autograd & computational graph
- Training pipeline & building neural networks in PyTorch
- Optimization techniques (Momentum, AdaGrad, RMSProp, Adam)
- Training challenges (vanishing/exploding gradients, scaling, early stopping)
- Regularization methods (L1/L2, weight decay, dropout)
- Normalization & stability techniques (weight initialization, batch normalization)

💡 **My explanation added on top:** backpropagation is "blame assignment" — working backward from the loss, the chain rule tells you exactly how much each weight contributed to the error. Before trusting PyTorch's `autograd` to do this automatically, build a ~100-line backprop engine from scratch (Karpathy's micrograd) so it stops feeling like magic. Then autograd is just "the thing I built, but fast."

🏗️ **Projects (from the outline):** Handwritten Digit Recognition (MNIST), Customer Churn Prediction, House Price Prediction.
✅ **Done-when:** your own micrograd-style engine trains a toy network, AND the MNIST project reaches ≥97% accuracy from your own PyTorch notebook, on GitHub.

> 🇧🇩 **সহজ বাংলায়:** এটাই পুরো track-এর সবচেয়ে কঠিন কিন্তু সবচেয়ে দামি phase। Backpropagation মানে "দোষ ভাগ করা" — উত্তর ভুল হলে কোন weight কতটা দায়ী তা পেছন থেকে হিসাব করে বের করা। আগে নিজে ~১০০ লাইনের micrograd বানাবে, তারপর PyTorch-এর autograd দেখবে — তখন মনে হবে "আরে, এটা তো আমি নিজেই বানিয়েছি!" ধীরে চলো, তাড়াহুড়া কোরো না।

---

## 👁️ PHASE 3 — Activations, Tuning & CNN Foundations
📖 **Full lesson:** `05 - Lesson - Phase 3 Activations and CNNs.md`
*Month 5, part A — the outline's own words:*
- Activation Function: Sigmoid, tanh, ReLU, Leaky ReLU, ELU, SELU
- Hyperparameter Tuning
- Data Handling in PyTorch
- CNN Foundation
- CNN Architectures & Math
- CNN in PyTorch
- Data Augmentation, Pre-trained CNN Models

💡 **My explanation added on top:** activation functions decide whether/how strongly a neuron "fires" — ReLU is the modern default because it's simple and avoids the vanishing-gradient problem better than Sigmoid/tanh. CNNs exist because treating every pixel as an independent input (like an MLP does) throws away spatial structure — a convolution filter slides over the image detecting local patterns (edges, curves), and pooling shrinks the result while keeping the signal. Transfer learning (reusing a model like ResNet, already trained on millions of images) is the realistic approach almost everyone actually uses — training a CNN from scratch is rare in practice.

🏗️ **Project:** an image classifier using transfer learning on a real Kaggle dataset (skin lesion / plant disease / your choice).
✅ **Done-when:** the classifier correctly labels new images you feed it yourself, on GitHub.

> 🇧🇩 **সহজ বাংলায়:** এই phase-এ computer-কে "দেখতে" শেখাবে। CNN-এর filter হলো ছোট একটা চশমার মতো, যেটা ছবির ওপর ঘুরে ঘুরে edge, দাগ, আকৃতি খুঁজে বের করে। আর মনে রাখো — বাস্তবে প্রায় কেউই শূন্য থেকে CNN train করে না; ResNet-এর মতো আগে-শেখা model নিয়ে transfer learning করাই আসল কাজের পদ্ধতি।

---

## 🔁 PHASE 4 — RNN, LSTM & GRU
📖 **Full lesson:** `06 - Lesson - Phase 4 RNN LSTM and GRU.md`
*Month 5, part B — the outline's own words:*
- Introduction to RNN
- Forward Propagation, Types of RNN
- Advanced RNN, Bidirectional RNN
- LSTM, LSTM Architecture, GRU

💡 **My explanation added on top:** RNNs process sequences (text, time series) one step at a time, carrying a "memory" forward — but that memory fades over long sequences (vanishing gradients), which is exactly why LSTM/GRU were invented (they add gates that control what to remember/forget). Treat this phase as understanding WHY transformers replaced RNNs for most tasks (Phase 5) rather than a place to over-invest — this is important history, not where the field is now.

✅ **Done-when:** you can explain in one sentence why an LSTM remembers longer than a plain RNN.

> 🇧🇩 **সহজ বাংলায়:** RNN sequence (বাক্য, সময়ের ডেটা) এক ধাপ এক ধাপ করে পড়ে আর একটা "স্মৃতি" বহন করে — কিন্তু লম্বা sequence-এ সেই স্মৃতি ঝাপসা হয়ে যায় (vanishing gradient), তাই LSTM/GRU-তে gate বসানো হলো: কী মনে রাখব, কী ভুলব তার ভালভ। এখানে বেশি সময় দিও না — এটা ইতিহাস জানার phase, যাতে বোঝো transformer কেন এলো।

---

## ✨ PHASE 5 — Transformers & Modern Deep Learning
📖 **Full lesson:** `07 - Lesson - Phase 5 Transformers and Attention.md`
*Month 5, part C — the outline's own words:*
- Transformers & Modern Deep Learning
- Self attention, Scaled Dot-Product Attention
- Transformer Encoder, Transformer Decoder, Transformer inference

💡 **My explanation added on top:** this is the architecture behind every current LLM (GPT, BERT, Gemini). Instead of processing words one at a time like an RNN, self-attention lets the model look at ALL words at once and weigh which ones matter most to each other. Read Jay Alammar's "Illustrated Transformer" slowly, diagrams open — it is the single most-cited explainer of this idea for a reason.

🏗️ **Projects (from the outline):** Hate Speech Detection using BERT/Bangla BERT/MBERT, Skin Lesion Classification, Sentiment Analysis of Tweets, Text Generation.
✅ **Done-when:** you can explain "self-attention" in one sentence in Bangla, and at least one NLP project (using a pre-trained transformer via Hugging Face, not training one from scratch) runs and is on GitHub.

> 🇧🇩 **সহজ বাংলায়:** এটাই আজকের যুগের হিরো — GPT, BERT সবার ভেতরে এই transformer। Self-attention মানে model পুরো বাক্যটা একসাথে দেখে ঠিক করে কোন শব্দের জন্য কোন শব্দ কতটা গুরুত্বপূর্ণ। Project-এ নিজে transformer train করবে না — Hugging Face থেকে pre-trained model নিয়ে কাজে লাগাবে; ওটাই বাস্তবসম্মত পথ।

---

## 🏆 PHASE 6 — Capstone: Build Something Real
*Not in the outline — your own choice, using everything above.*

Pick ONE project that's actually yours, not a tutorial copy: a Bangla-text sentiment classifier (Bangla BERT — `sagorsarker/bangla-bert-base` on Hugging Face), an image classifier for a problem you personally care about, or a small RAG app over your own research PDFs.

✅ **Done-when:** it's deployed somewhere you can show someone (a Streamlit demo, a Colab link, or a GitHub repo with a working README).

> 🇧🇩 **সহজ বাংলায়:** এবার tutorial কপি নয় — সম্পূর্ণ নিজের একটা project বানাও, যেটা মানুষকে দেখাতে পারবে। Bangla BERT দিয়ে বাংলা sentiment classifier হতে পারে দারুণ পছন্দ — নিজের ভাষার সমস্যা, নিজের সমাধান। মনে রাখো, "done" মানে শুধু কোড চলা নয় — কাউকে link পাঠিয়ে দেখাতে পারা।

---

## 🗓️ Pace, honestly
No fixed dates — CESHK and SME always come first. ~2–3 hrs/week, expect roughly 2–4 weeks per phase (4–7 months total start to finish), and that's completely fine. When you eventually reach `01 - AI ML Deep Learning`'s own Phase 5–6, it becomes pure revision — nothing here is wasted.

> 🇧🇩 **সহজ বাংলায়:** তাড়াহুড়ার কিছু নেই — প্রতি phase-এ ২–৪ সপ্তাহ লাগলে পুরো track শেষ হতে ৪–৭ মাস, আর সেটা একদম ঠিক আছে। ধারাবাহিকতাই আসল: সপ্তাহে নিয়মিত ২–৩ ঘণ্টা, মাঝে মাঝে ১০ ঘণ্টার ঝড়ের চেয়ে অনেক ভালো।
