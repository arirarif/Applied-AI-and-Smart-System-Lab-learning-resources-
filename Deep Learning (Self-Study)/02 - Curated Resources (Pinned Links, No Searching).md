# 🔗 Curated Resources — Deep Learning, Pinned Links Only

**The rule:** these are the ONLY links you need for this folder. If you ever feel like searching YouTube "just to check," come back here instead — everything reliable and free is already pinned, organized by phase.

🇧🇩 **নিয়ম:** এখানে যা আছে তাই যথেষ্ট। ইউটিউবে খুঁজতে ইচ্ছা করলে, এখানে ফিরে আসুন — সব লিংক আগে থেকেই বাছাই করা।

---

## Phase 0 — Setup & Math Refresh
- **Google Colab** — colab.research.google.com (free GPU, zero install)
- 🎬 **3Blue1Brown — Essence of Linear Algebra** (YouTube playlist)
- 🎬 **3Blue1Brown — Essence of Calculus** (YouTube playlist)
- 🎬 **StatQuest — "Gradient Descent, Step-by-Step"** (YouTube)

> 🇧🇩 **সহজ বাংলায়:** শুরুর জিনিসপত্র — Colab হলো তোমার ফ্রি computer (GPU সহ, install ছাড়া), আর 3Blue1Brown-এর video-গুলো math-কে ছবির মতো করে দেখায়। একবার দেখে ধারণা নিলেই হবে, মুখস্থ করার দরকার নেই।

## Phase 1 — Deep Learning Foundations
- 🎬 **3Blue1Brown — "Neural Networks" series**, episodes 1–2 (YouTube playlist) — the perceptron → MLP intuition, visually
- 🎬 **StatQuest — "Neural Networks" playlist** — clearest step-by-step alternative if 3B1B moves too fast

> 🇧🇩 **সহজ বাংলায়:** neuron আর network-এর ছবিটা মাথায় গাঁথতে এই দুটো series-ই যথেষ্ট। 3Blue1Brown দ্রুত মনে হলে StatQuest দেখো — একই জিনিস আরও ধীরে, ধাপে ধাপে।

## Phase 2 — Backpropagation & PyTorch
- 🎬 **Andrej Karpathy — "The spelled-out intro to neural networks and backpropagation: building micrograd"** (YouTube, part of his "Neural Networks: Zero to Hero" series) — build backprop from scratch in ~100 lines, THE resource for this phase
- 🎬 **3Blue1Brown — "Neural Networks" series**, episodes 3–4 (backpropagation, calculus of backprop)
- 🎓 **PyTorch official — "Learn the Basics"** (pytorch.org/tutorials) — tensors, autograd, the training loop
- 🎓 **learnpytorch.io** (Zero to Mastery, free book + the freeCodeCamp "PyTorch for Deep Learning" video) — the main hands-on course, chapter 3 builds MNIST
- 🎓 **Andrew Ng — Deep Learning Specialization** (Coursera — free to audit) — theory of optimizers, regularization, initialization

> 🇧🇩 **সহজ বাংলায়:** এই phase-এর হিরো Karpathy-র micrograd video — উনি চোখের সামনে backpropagation শূন্য থেকে বানিয়ে দেখান। তারপর learnpytorch.io হলো তোমার হাতে-কলমে মূল বই। একটার পর একটা ধরো — সব একসাথে খুলে বোসো না।

## Phase 3 — CNNs
- 🎓 **learnpytorch.io**, chapters 4 & 6 (computer vision, transfer learning)
- 📖 **CS231n course notes** (cs231n.github.io, Stanford, free) — the classic reference for CNN math/architecture
- 🎬 **StatQuest — "Convolutional Neural Networks"**

> 🇧🇩 **সহজ বাংলায়:** learnpytorch.io-র chapter 4 আর 6 দিয়েই মূল কাজ চালাও; CS231n হলো reference বই — কোনো হিসাব না মিললে ওখানে দেখে নাও, পুরোটা পড়ে ফেলার জায়গা এটা নয়।

## Phase 4 — RNN, LSTM, GRU
- 🎬 **StatQuest — "Recurrent Neural Networks (RNNs)"**, "Long Short-Term Memory (LSTM)"
- 🎓 **learnpytorch.io** — sequence data chapter (if covered) or PyTorch official RNN tutorial

> 🇧🇩 **সহজ বাংলায়:** ছোট phase, ছোট লিস্ট — StatQuest-এর RNN আর LSTM video দুটো দেখলেই ধারণা পরিষ্কার হয়ে যাবে। এখানে বেশি ডুব দিও না।

## Phase 5 — Transformers & Attention
- 📖 **Jay Alammar — "The Illustrated Transformer"** (jalammar.github.io) — the most famous transformer explainer ever written; read it slowly with diagrams open
- 🎬 **3Blue1Brown — "Attention in transformers, visually explained"** (part of the Neural Networks series)
- 🎬 **StatQuest — "Transformers, explained"**
- 🎓 **Hugging Face course**, chapters 1–3 (huggingface.co/learn, free) — pipelines & fine-tuning for the NLP projects
- 🤗 **Bangla BERT model:** `sagorsarker/bangla-bert-base` on Hugging Face — for the Hate Speech Detection / Bangla capstone project

> 🇧🇩 **সহজ বাংলায়:** Jay Alammar-এর "Illustrated Transformer" ধীরে ধীরে, diagram খুলে রেখে পড়ো — এক অংশ বুঝে তারপর আগাও। Project-এর সময় Hugging Face course ধরবে, আর বাংলা কাজের জন্য Bangla BERT model তো পিন করাই আছে।

## Phase 6 — Capstone
- 📖 **Streamlit docs** (docs.streamlit.io) — deploying your capstone as a demo
- 🎓 **LangChain docs** (python.langchain.com) — only if your capstone is a RAG app
- 🔑 **Google AI Studio** (aistudio.google.com) — free Gemini API key, if needed

> 🇧🇩 **সহজ বাংলায়:** capstone মানুষকে দেখানোর জন্য Streamlit সবচেয়ে সহজ রাস্তা — কয়েক লাইনের Python-এই web demo দাঁড়িয়ে যায়। RAG app বানালে তখন LangChain, আর ফ্রি API key লাগলে Google AI Studio।

---

## If something still feels unclear after these
Search ONE specific term (not "deep learning tutorial") and cap it at ONE video. Better yet, ask in this repo first — a clear question here gets a clear bilingual answer, no rabbit hole required.

> 🇧🇩 **সহজ বাংলায়:** নিয়মটা মনে রাখো — কিছু না বুঝলে একটা নির্দিষ্ট term খুঁজবে, একটা মাত্র video দেখবে, ব্যস। "deep learning tutorial" লিখে search দিলে YouTube-এর rabbit hole-এ সময়ের নদীতে ভেসে যাবে — ওই ফাঁদ থেকে দূরে থাকো।
