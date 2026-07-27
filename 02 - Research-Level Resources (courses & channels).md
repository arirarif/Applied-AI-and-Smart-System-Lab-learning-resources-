# 🎓 RESEARCH-LEVEL RESOURCES — The 9-Stage Path to AI Researcher
**What this is:** file `01` is the *doing* pipeline (9 phases, projects, done-when tests). THIS file is the *research-level layer on top* — not "10 YouTube channels" but **different stages of becoming a researcher**, each with a specific purpose. Every stage below is pinned to the exact pipeline phase where it belongs.

🇧🇩 **এক কথায়:** `01` ফাইল হলো হাতে-কলমে শেখার pipeline; এই ফাইল হলো তার উপরের তলা — researcher হওয়ার ৯টা ধাপ। প্রতিটা ধাপের নিচে লেখা আছে কোন phase-এ পৌঁছে কোনটা ধরবে।

---

## ⚠️ READ THIS FIRST — the honest priority check

> 🇧🇩 **সহজ বাংলায়:** এই লিস্ট দেখে লোভ হবে — "সব এখনই শুরু করি!" সেটাই সবচেয়ে বড় ফাঁদ। মনে রাখো: 🔴 CESHK জমা ১৫ অক্টোবর — সেটাই Priority 1। এই ফাইল একটা **মেনু**, নতুন to-do list না। এখন শুধু ২টা জিনিস চালু: StatQuest (pipeline-এ এমনিতেই আছে) আর সপ্তাহে ১টা Two Minute Papers video। বাকি সব নিজ নিজ phase-এ অপেক্ষা করবে।

- **This is a menu, not a new to-do list.** Your 5–7 hrs/week self-study budget is already fully allocated by the pipeline in file `01`.
- **Active NOW (July–Oct 2026):** only Stage 1 (StatQuest — already inside Phases 0/3/4) + Stage 9 (one Two Minute Papers video per week, 5 min). Everything else has a scheduled entry point below.
- **The real cost in hours (doing, not watching):** StatQuest ~30–50h · CS229 ~100–150h · 6.S191 ~15–25h · one specialization course ~100–150h · from-scratch implementation ~50–100h. Total ≈ **400–600 hours ≈ 18–24 months** at your realistic pace. That's fine — it lands exactly on your Master's/PhD-application window.

---

## 📥 THE STAGED ROADMAP (source, kept complete)

If your **ultimate goal is to become an AI researcher and get into a strong funded PhD**, then don't think of these as "10 YouTube channels." Think of them as **different stages of becoming a researcher**. Each has a specific purpose.

---

# Stage 1: Build the Mathematical Intuition

## ① StatQuest (First)

**Purpose:** Learn **why** machine learning algorithms work.
Don't worry about coding yet.

### What to watch
- Statistics
- Probability
- Linear Regression
- Logistic Regression
- Decision Trees
- Random Forest
- SVM
- KNN
- Naive Bayes
- PCA
- Clustering
- Neural Network basics

### Skip
- Bioinformatics
- R Programming
- Genomics

### Outcome
After finishing StatQuest you'll understand things like:

> Why does gradient descent work?
> Why is cross entropy used?
> What is overfitting?
> Why PCA reduces dimensions?

Most beginners never understand these concepts deeply.

> 💡 **Your pipeline slot:** already the concept backbone of Phases 0, 3, 4 (Oct 2026–Jan 2027) — you're covered, just follow the pipeline. ⭐ Bonus for CESHK: his hypothesis-testing / p-value videos double as revision for your Class 07 material and the paper's Analysis section.
> 🇧🇩 এই stage pipeline-এ এমনিতেই আছে — আলাদা কিছু করতে হবে না।

> 📊 **Bangla theory pack ready:** all 62 videos of this StatQuest playlist are now written up (English theory + সহজ বাংলা, with each video's link & duration), grouped into 8 modules → `03 - Stage 1 - StatQuest (Statistics Fundamentals) Bangla\` (open its `index.html`).

---

# Stage 2: Learn Machine Learning Properly

## ② Stanford CS229

This is where machine learning becomes **mathematical**.
StatQuest gave intuition. CS229 gives the mathematics.

### Watch the entire lecture series.
Topics:
- Linear Algebra review
- Probability review
- Linear Regression
- Logistic Regression
- Generative Learning
- Naive Bayes
- SVM
- Kernel Methods
- Decision Trees
- Ensemble Learning
- PCA
- ICA
- EM Algorithm
- Gaussian Mixture Models
- Reinforcement Learning

### Outcome
You'll understand the derivations and optimization behind classical ML algorithms.

> 💡 **Your pipeline slot:** enter **after Phase 3–4** — start the lectures slowly from **Feb 2027** (post-Hong Kong). It's a full Stanford semester (~100–150h with problem sets); the pipeline teaches you to *use* these algorithms first, then CS229 teaches the *math underneath*. That upgrade is what PhD committees look for.
> 🇧🇩 Pipeline শেখায় *কীভাবে* চালাতে হয়; CS229 শেখায় *কেন* কাজ করে — এটাই user আর researcher-এর পার্থক্য।

---

# Stage 3: Learn Deep Learning

## ③ MIT 6.S191

Now move into neural networks.

### Watch everything
Topics:
- Neural Networks
- CNN
- RNN
- LSTM
- GAN
- Reinforcement Learning
- Diffusion Models
- Ethics
- Intro to LLMs

### Outcome
You'll understand the foundations of deep learning before specializing.

> 💡 **Your pipeline slot:** alongside **Phase 5** (Deep Learning with PyTorch, Feb–Mar 2027). It's short (~10 lectures) and practical — a perfect "second angle" while working through learnpytorch.io.

---

# Stage 4: Learn PyTorch by Building Models

## ④ Aladdin Persson

This is where theory meets code.

Watch:
- PyTorch playlist
- CNN implementation
- RNN
- LSTM
- ResNet
- U-Net
- GAN
- Diffusion

### Outcome
You'll be comfortable implementing research models.

> 💡 **Your pipeline slot:** **Phase 5–6** (Feb–May 2027), alongside learnpytorch.io. When a learnpytorch chapter feels abstract, his matching video shows it typed out live.

---

# Stage 5: Implement Famous Papers

## ⑤ Umar Jamil

Now don't just use libraries—build models yourself.

Watch:
- Transformer from scratch
- GPT from scratch
- BERT
- Llama
- Attention mechanism
- Diffusion
- Tokenizer
- Positional Encoding

### Outcome
You'll understand the architecture of modern AI systems.

> 💡 **Your pipeline slot:** **Phase 6+** (Apr–May 2027), after Karpathy's Zero-to-Hero (already pinned in Phase 6). Karpathy first, then Umar Jamil for full paper implementations. "Implementing papers" is exactly the reproducibility skill Phase 8 (Thesis Track) names — and from-scratch repos on GitHub are strong PhD-application evidence.

---

# Stage 6A: Specialize in Computer Vision

## ⑥ Stanford CS231n

If you're interested in images, medical imaging, robotics, autonomous driving, etc.

Watch the full course:
- CNN
- ResNet
- Detection
- Segmentation
- Vision Transformers
- Self-Supervised Learning

### Outcome
You'll have graduate-level knowledge of computer vision.

> 💡 **Your pipeline slot:** only if you choose the **vision** track — see the choice box under Stage 6B.

---

# Stage 6B: Specialize in NLP & LLMs

## ⑦ Stanford CS224N

If you're interested in ChatGPT, translation, search, or language models.

Watch:
- Word Embeddings
- Attention
- Transformer
- BERT
- GPT
- Retrieval
- RAG
- LLMs

### Outcome
You'll understand modern NLP at a graduate level.

> 💡 **The 6A-vs-6B choice, made for YOU:** pick **CS224N**. Your CESHK topic (AI-driven adaptive learning), the Bangla-BERT project in Phase 6, and the education-NLP niche all point the same direction — and low-resource Bangla NLP is a publishable gap a Bangladeshi researcher is uniquely placed to own. One specialization done beats two half-done. Entry point: **mid-2027**, feeding Phase 7.
> 🇧🇩 দুটোর মধ্যে তোমার রাস্তা CS224N — তোমার topic, তোমার ভাষা, তোমার gap সব NLP-র দিকেই।

---

# Stage 7: Learn Practical LLM Engineering

## ⑧ DeepLearning.AI

This is not about theory—it's about using modern AI tools.

Watch:
- Prompt Engineering
- LangChain
- LangGraph
- AI Agents
- RAG
- MCP
- Production LLMs

### Outcome
You'll know how companies build AI applications.

> 💡 **Your pipeline slot:** this IS Phase 7 (mid–late 2027) — the short courses are already pinned there. But read the source's own warning at the bottom: for the PhD track this stage is **dessert, not dinner**.

---

# Stage 8: Read Research Papers

## ⑨ Yannic Kilcher

Now start following new papers.

Watch explanations of:
- NeurIPS
- ICML
- ICLR
- CVPR
- ICCV
- ACL
- EMNLP

Don't try to watch everything. Pick papers related to your research interests.

### Outcome
You'll learn how to read, critique, and think about research.

> 💡 **Your pipeline slot:** **Phase 5+** (2027) — his videos assume DL basics. Best protocol: do your own 3-pass read of a paper first (the method from `11 - Researcher Roadmap\06 - The Daily Craft`), *then* watch his breakdown and compare what you missed. For your niche, watch his ACL/EMNLP (NLP conference) picks over CVPR ones.

---

# Stage 9: Stay Updated

## ⑩ Two Minute Papers

This isn't for learning fundamentals. It's for staying current.

Watch a few videos each week to see:
- New LLMs
- New image models
- Robotics
- Computer Vision
- Multimodal AI

### Outcome
You'll know what's happening in AI without reading every paper yourself.

> 💡 **Your pipeline slot:** the ONE stage to start **today** — 5 minutes a week, zero prerequisites, keeps the research spark alive through the CESHK grind. Quietly feeds your LinkedIn Research Diary with "what's happening in AI" context too.

---

# The roadmap in one table (source)

| Stage | Resource | Goal |
|---|---|---|
| 1 | StatQuest | Statistics & ML intuition |
| 2 | Stanford CS229 | Classical ML theory |
| 3 | MIT 6.S191 | Deep learning foundations |
| 4 | Aladdin Persson | PyTorch & implementation |
| 5 | Umar Jamil | Build modern models from scratch |
| 6 | Stanford CS231n | Computer Vision specialization |
| 6 | Stanford CS224N | NLP/LLM specialization |
| 7 | DeepLearning.AI | LLM engineering & AI applications |
| 8 | Yannic Kilcher | Research paper understanding |
| 9 | Two Minute Papers | Keep up with the latest research |

## One suggestion for your situation (source)

Because your long-term objective is **publishing strong papers and earning a funded PhD**: **don't rush into LLM engineering (LangChain, AI agents, etc.)**. Those skills are valuable for industry, but they won't strengthen your research foundation as much as mathematics, classical ML, deep learning, and paper implementation.

If you spend the next 12–18 months mastering **StatQuest → CS229 → MIT 6.S191 → PyTorch → one specialization (CS231n or CS224N)** while simultaneously working on research projects, you'll build a much stronger profile for research than someone who only knows how to assemble AI applications.

> 💡 **My take on this suggestion — it's right, with one nuance.** For the *PhD* profile, yes: math → theory → implementation beats app-assembly, so treat Phase 7's engineering half as lightweight. The nuance: your Phase 7 capstone ("chat with my research library" RAG app) is still worth building — it's a *Master's-application* portfolio piece and a daily research tool, just not the centerpiece. Order of importance for your profile: **published papers (CESHK!) > from-scratch implementations on GitHub > course completions > app demos.**
> 🇧🇩 পরামর্শটা সঠিক: PhD-র জন্য গণিত আর from-scratch implementation-ই আসল, LangChain-জাতীয় tool পরে। তবে Phase 7-এর capstone টা বাদ নয় — ওটা Master's portfolio-র জিনিস। সবার উপরে: **প্রকাশিত পেপার।**

---

## 🎁 Extras from the earlier version of this list (kept so nothing is lost)

- **AssemblyAI** — beginner-friendly but accurate explainers (Transformers, Attention, Whisper, RAG) → *Phase 6–7 support, pairs with Jay Alammar's Illustrated Transformer*
- **The AI Epiphany** — excellent paper explanations → *Phase 6+, same slot as Yannic Kilcher*
- **Machine Learning Street Talk** — interviews with leading AI researchers → *anytime; treat as podcast, not study*
- **OpenAI** / **Google DeepMind** — research talks & frontier demos → *Phase 7+*
- **PyTorch** (official) — tutorials and advanced techniques → *already pinned in Phase 5*

---

## 🗺️ THE MERGED TIMELINE — the 9 stages on your real calendar

> 🇧🇩 **সহজ বাংলায়:** নিচের টেবিলটাই সারকথা — কোন সময়ে pipeline-এর কোন phase, আর পাশে এই roadmap-এর কোন stage। খেয়াল করো: অক্টোবরের আগে নতুন কিছুই নেই — তখন CESHK-ই সব।

| When | Pipeline phase (file 01) | Stages from THIS file |
|---|---|---|
| **Now–Oct 2026** 🔴 CESHK | Phase 1–2 (Python, pandas) | Stage 9 only (Two Minute Papers weekly, 5 min) |
| Oct–Nov 2026 | Phase 3 (ML Beginners) | Stage 1 (StatQuest — already scheduled) |
| Dec 2026–Jan 2027 | Phase 4 (Advanced ML) | Stage 1 continues (Canada applications eat spare time) |
| Feb–Mar 2027 | Phase 5 (DL + PyTorch) | Stage 3 (6.S191) + Stage 4 (Aladdin Persson); Stage 2 (CS229) starts slowly |
| Apr–May 2027 | Phase 6 (CNN/RNN/Transformers) | Stage 5 (Umar Jamil) + Stage 8 begins (Kilcher) |
| Jun 2027 → | Phase 7 (NLP/LLM/GenAI, engineering kept light) | Stage 6B (**CS224N**) + Stage 8 weekly habit; Stage 7 as dessert |

**The one action for today:** subscribe to Two Minute Papers + StatQuest. Close this file. Back to CESHK. 🎯

🇧🇩 **শেষ কথা:** ৯টা stage মানে ৯টা দরজা — সব একসাথে খোলার দরকার নেই। ঠিক সময়ে ঠিক দরজা খুললে ২০২৭-এর শেষে তুমি paper-পড়া, paper-implement-করা researcher — আর হাতে থাকবে আসল সম্পদ: প্রকাশিত CESHK পেপার। 🚀
