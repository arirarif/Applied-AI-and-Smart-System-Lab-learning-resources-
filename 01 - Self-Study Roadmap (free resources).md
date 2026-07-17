# 🚀 SELF-STUDY ROADMAP — AI/ML Deep Learning, Free, Starting TODAY
**Why this exists:** missed the enrollment deadline; next batch is Sep–Oct. Waiting = 3 dead months. This file replaces waiting: the SAME outline, self-studied from the world's best free resources. If you later join the batch, you arrive AHEAD — nothing is wasted either way.

🇧🇩 **এক কথায়:** ভর্তি মিস হয়েছে — কিন্তু সিলেবাস তো হাতে! সেপ্টেম্বর পর্যন্ত বসে না থেকে আজ থেকেই ফ্রি রিসোর্সে শেখা শুরু। পরে ভর্তি হলে আপনি সবার চেয়ে এগিয়ে থাকবেন।

---

## ⚙️ THE OPERATING RULES (read before starting)

> 🇧🇩 **সহজ বাংলায়:** শুরুর আগে এই নিয়মগুলো ভালো করে পড়ো — এগুলোই পুরো journey-র মেরুদণ্ড। সবচেয়ে বড় কথা: video দেখা শেষ মানে module শেষ না — project চললে তবেই শেষ। ধরো সাঁতার শেখার মতো — বই পড়ে না, পানিতে নেমে শিখতে হয়। আর Google Colab মানে browser-এই free GPU — দামি computer লাগবে না।

1. **Everything runs in Google Colab** (colab.research.google.com) — free GPU, zero setup, works on any laptop.
2. **Project-first rule:** a module is DONE when its mini-project runs — never when the videos end. Same rule as the research roadmap: output or it didn't happen.
3. **One module at a time**, in order. The order IS the pedagogy (math light-touch first, Python properly, then ML → DL → specialization).
4. **Time budget (honest):** you have a job + 2 labs + CESHK. **5–7 hrs/week on this = each "course month" takes you ~4–6 weeks.** That's fine — full pipeline by mid-2027, with the most useful parts (Python, pandas, ML basics) done by **November 2026, exactly when CESHK data analysis needs them.**
5. **Your unfair advantage:** you're a web developer. Phase 1-2 (Python) will take you HALF the listed time. Budget your patience for Phase 4-5 instead.
6. **All code goes to GitHub** (Profile Engine — the developer-researcher evidence trail).

---

## 🎁 PHASE 0 — Math for ML (run in PARALLEL, 1-2 hrs/week, never blocks other phases)
*Don't "finish math first" — that's the classic quitting point. Watch alongside the coding phases.*

> 🇧🇩 **সহজ বাংলায়:** Math-কে ভয় পেয়ো না — এই phase অন্যগুলোর পাশাপাশি চলে, কাউকে আটকায় না। সপ্তাহে ১–২ ঘণ্টা 3Blue1Brown-এর video দেখো — উনি math-কে animation দিয়ে গল্পের মতো বোঝান। মনে রাখো: "আগে পুরো math শেষ করব, তারপর coding" — এই চিন্তাই বেশিরভাগ মানুষের হাল ছাড়ার কারণ। তাই coding-এর সাথে সাথে অল্প অল্প করে।

| Topic (from outline) | Resource (free) |
|---|---|
| Linear equations, scalars, vectors, matrices, matrix multiplication | 🎬 **3Blue1Brown — "Essence of Linear Algebra"** (YouTube playlist, ~3h total) — the most beautiful math series ever made |
| Derivatives, complex functions | 🎬 **3Blue1Brown — "Essence of Calculus"** (YouTube playlist) |
| Gradient Descent | 🎬 **StatQuest — "Gradient Descent, Step-by-Step"** (YouTube) |
| Probability fundamentals, random variables, distributions, normal distribution | 🎓 **Khan Academy — Statistics & Probability** (khanacademy.org, free, has exercises) + 🎬 StatQuest "The Normal Distribution" |

✅ **Done-when:** you can explain gradient descent with the "ball rolling downhill" picture, and multiply two small matrices on paper.

## 🐍 PHASE 1 — Python Foundations (≈ Bonus + Month 1a) · target: Aug 2026
*Covers: variables → strings → lists/tuples/sets/dicts → loops → functions → lambda/map/filter → file handling → exceptions → OOP*

> 🇧🇩 **সহজ বাংলায়:** সব কিছুর ভিত্তি Python — AI/ML দুনিয়ার মাতৃভাষা। W3Schools-এ প্রতিদিন একটু একটু syntax practice করো, আর CS50P হলো Harvard-এর free course — গল্পের মতো করে পড়ায়। কোনো concept ইংরেজিতে ঢুকছে না? Hablu Programmer-এর বাংলা video আছে। শেষে Movie Script Generator project বানাতে পারলে বুঝবে সত্যিই শিখেছ।

| Resource | Use it for |
|---|---|
| 🎓 **W3Schools Python** (w3schools.com/python) — the lab-recommended one! | Daily reference + "Try it yourself" boxes for every syntax topic |
| 🎬 **CS50P — Harvard's "Introduction to Programming with Python"** (free at cs50.harvard.edu/python, also YouTube) | THE structured course: 10 lectures with problem sets — matches the outline almost 1:1 including exceptions, file I/O, OOP |
| 🎬 **Corey Schafer — Python OOP series** (YouTube, 6 videos) | The OOP block: classes, inheritance, polymorphism, encapsulation — clearest OOP explainer on the internet |
| 🎬 **Hablu Programmer** (YouTube, বাংলা) | When any concept refuses to click in English |
| 🏋️ Practice: **HackerRank Python badge** (hackerrank.com) or CS50P problem sets | The "practice problems" items in the outline |

🏗️ **Project (from outline): Movie Script Generator** — build it yourself: a Python program that reads character/dialogue templates from files (file handling ✓), uses OOP classes for Scene/Character (OOP ✓), handles bad input (exceptions ✓). One weekend.
✅ **Done-when:** the project runs + you can explain inheritance vs encapsulation in Bangla.

## 📊 PHASE 2 — NumPy · Pandas · Matplotlib (≈ Month 1b) · target: Sep 2026
*The "ML Tool Box" — and NOT optional for you: this IS Skills-ladder T4 for CESHK data cleaning.*

> 🇧🇩 **সহজ বাংলায়:** এই phase-এ data সামলানোর হাতিয়ার। NumPy দিয়ে হাজার হাজার সংখ্যার হিসাব নিমেষে হয়, Pandas হলো code দিয়ে চালানো Excel, আর Matplotlib দিয়ে data-র ছবি আঁকা যায়। Kaggle Learn-এ browser-এই practice করা যায় — install-এর কোনো ঝামেলা নেই। Titanic project হলো ML দুনিয়ায় ঢোকার প্রথম রীতি — data দেখে predict করা কে বেঁচেছিল।

| Resource | Use it for |
|---|---|
| 🎓 **Kaggle Learn** (kaggle.com/learn — free micro-courses with in-browser exercises): "Python", "Pandas", "Data Visualization" | The core path — short, hands-on, certificate at the end |
| 🎬 **freeCodeCamp — "Data Analysis with Python"** (YouTube, one long video + free certification at freecodecamp.org) | NumPy + Pandas + Matplotlib in one sweep, matches the outline's list |
| 🎬 **Corey Schafer — Pandas series** (YouTube) | Deep dives: loc/iloc, GroupBy, missing data, DateTime — every outline item has an episode |
| 📖 **Wes McKinney — "Python for Data Analysis"** (free online: wesmckinney.com/book) | Reference book by pandas' creator |

🏗️ **Project (from outline): "Build a Machine Learning Model From Scratch"** — do Kaggle's Titanic competition (kaggle.com/competitions/titanic): load CSV with pandas, clean, visualize with Matplotlib, simple model. The classic first ML rite of passage.
✅ **Done-when:** Titanic submission on the leaderboard + a CESHK-style dummy survey CSV cleaned by YOUR script (this literally completes roadmap task T4).

## 📈 PHASE 3 — ML for Beginners (≈ Month 2) · target: Oct–Nov 2026
*Stats + EDA + regression family + KNN + Naive Bayes. ⭐ This phase OVERLAPS your research stats ladder S1–S4 — same concepts, two payoffs.*

> 🇧🇩 **সহজ বাংলায়:** এখন আসল ML শুরু। StatQuest-এর video দিয়ে concept বোঝো (উনি গান গেয়ে পড়ান, সত্যি!), তারপর Kaggle-এ হাতে-কলমে করো। Regression মানে সংখ্যা predict করা (যেমন বাড়ির দাম), আর classification মানে category চেনা (যেমন spam কি না)। এই দুটোর পার্থক্য পরিষ্কার হয়ে গেলেই অর্ধেক ML বোঝা হয়ে গেছে।

| Resource | Use it for |
|---|---|
| 🎬 **StatQuest — Machine Learning playlist** (YouTube) | THE concept layer: linear regression, logistic regression, KNN, Naive Bayes — one clear video each |
| 🎓 **Kaggle Learn: "Intro to Machine Learning" + "Intermediate Machine Learning"** | Hands-on scikit-learn: fitting, validation, missing values, pipelines |
| 🎓 **Andrew Ng — Machine Learning Specialization** (Coursera — free to AUDIT: enroll → "audit course") | The world-standard theory course; watch weeks 1–3 for regression/classification depth |
| 🎬 **codebasics — ML playlist** (YouTube) | Simple end-to-end coded examples incl. EDA & feature engineering |

🏗️ **Project (from outline): implement every algorithm** — one Kaggle dataset (e.g., house prices), apply linear/multiple/polynomial regression, logistic, KNN, Naive Bayes; compare in one table.
✅ **Done-when:** the comparison table exists + you can say when logistic beats linear (classification vs prediction).

## 🌲 PHASE 4 — Advanced ML (≈ Month 3) · target: Dec 2026–Jan 2027

> 🇧🇩 **সহজ বাংলায়:** এবার আরও শক্তিশালী algorithm। Decision Tree প্রশ্ন করে করে সিদ্ধান্ত নেয়, আর Random Forest অনেকগুলো tree-র ভোট নেয় — একজন ডাক্তারের বদলে দশজনের board মিলে রায় দিলে যেমন ভুল কম হয়। Clustering-এ label ছাড়াই data নিজে নিজে দলে ভাগ হয় — যেমন দোকানের customer-রা আপনা-আপনি কয়েকটা group-এ পড়ে যায়। তিনটা project-ই real dataset-এ — GitHub-এ থাকলে তোমার profile নিজেই কথা বলবে।

| Resource | Use it for |
|---|---|
| 🎬 **StatQuest:** "Decision Trees", "Random Forests" (2 parts), "Support Vector Machines" (3 parts) | Entropy, information gain, ensembles, margins & kernels — all outline items |
| 🎬 **StatQuest:** "K-means clustering", "Hierarchical clustering", "DBSCAN" | The clustering block |
| 🎓 **scikit-learn official tutorials** (scikit-learn.org/stable/tutorial) | Implementation reference for every algorithm |
| 🎬 **Krish Naik — ML playlist** (YouTube) | Alternative explanations + full project walkthroughs |

🏗️ **Projects (from outline):** Credit Card Fraud Detection + Phishing Classifier — both exist as Kaggle datasets; Student Performance Indicator (also on Kaggle — and 👀 note: it's literally an EDUCATION dataset → your research niche; mention it in your CESHK context!)
✅ **Done-when:** all 3 projects in your GitHub, each with a README explaining the model choice.

## 🧠 PHASE 5 — Deep Learning with PyTorch (≈ Month 4) · target: Feb–Mar 2027

> 🇧🇩 **সহজ বাংলায়:** Deep Learning-এ ঢোকার phase। আগে 3Blue1Brown-এর Neural Networks series দেখো — চোখে দেখে বুঝবে network কীভাবে শেখে; তারপর learnpytorch.io ধরে code করো। Backpropagation শুনতে ভয়ংকর, আসলে সহজ গল্প: model ভুল করলে পেছন দিকে হিসাব করে বের করা কোন অংশের কত দোষ, তারপর সেটুকু ঠিক করা। MNIST মানে হাতের লেখা সংখ্যা চেনানো — DL-এর "hello world"।

| Resource | Use it for |
|---|---|
| 🎬 **3Blue1Brown — "Neural Networks" series** (YouTube, 4 videos) | THE intuition: perceptron → MLP → backpropagation visually |
| 🎓 **learnpytorch.io — "Zero to Mastery PyTorch"** (free book + the 24h freeCodeCamp video "PyTorch for Deep Learning") | The main course: tensors, autograd, training pipeline, optimization — matches the outline block-by-block |
| 🎓 **PyTorch official tutorials** (pytorch.org/tutorials — "Learn the Basics") | Reference for tensors/autograd/data handling |
| 🎓 **Andrew Ng — Deep Learning Specialization** (Coursera audit) | Theory of optimizers (Momentum/RMSProp/Adam), regularization, initialization — outline's second column |

🏗️ **Projects (from outline):** MNIST digit recognition (the "hello world" of DL — learnpytorch.io ch. 3 builds it) + Customer Churn + House Price with ANNs (Kaggle datasets).
✅ **Done-when:** MNIST ≥97% accuracy from YOUR notebook + you can explain backprop with the "blame assignment" story.

## 🖼️ PHASE 6 — CNN, RNN & Transformers (≈ Month 5) · target: Apr–May 2027

> 🇧🇩 **সহজ বাংলায়:** এই phase-এ তিন ধরনের বিশেষ network: ছবির জন্য CNN, sequence-এর জন্য RNN/LSTM, আর আজকের যুগের রাজা Transformer। Jay Alammar-এর "The Illustrated Transformer" পড়ো — ছবিতে ছবিতে বোঝানো, দুনিয়ার সেরা explainer। আর সবচেয়ে মজার ব্যাপার — project-এ Bangla BERT আছে: বাংলা ভাষা বোঝা একটা model, বাংলাদেশি developer-এর বানানো!

| Resource | Use it for |
|---|---|
| 🎓 **learnpytorch.io ch. 4–7** (computer vision, custom datasets, transfer learning) | CNN foundation → architectures → pre-trained models → data augmentation |
| 🎬 **StatQuest:** "RNNs", "LSTM", + **"Transformers, explained"** & attention videos | RNN/LSTM/GRU/attention concept layer |
| 📖 **Jay Alammar — "The Illustrated Transformer"** (jalammar.github.io) | The most famous transformer explainer ever written |
| 🎬 **Andrej Karpathy — "Neural Networks: Zero to Hero"** (YouTube) | Optional gold: build GPT from scratch with the man who ran Tesla AI |
| 🎓 **Hugging Face course ch. 1–3** (huggingface.co/learn — free) | BERT/Bangla-BERT project prep: pipelines, fine-tuning |

🏗️ **Projects (from outline):** Skin Lesion Classification (Kaggle: HAM10000), Sentiment Analysis of Tweets, Text Generation, Hate Speech Detection with **Bangla BERT** (model: `sagorsarker/bangla-bert-base` on Hugging Face — a Bangladeshi model for a Bangladeshi researcher 🇧🇩).
✅ **Done-when:** one vision + one NLP project fine-tuned and pushed to GitHub.

## ✨ PHASE 7 — NLP · LLMs · Generative AI (≈ Months 6–10, Track 01) · target: mid–late 2027

> 🇧🇩 **সহজ বাংলায়:** শেষ coding phase — আজকের AI দুনিয়ার সবচেয়ে চাহিদার skill। LangChain দিয়ে chatbot আর RAG app বানানো শিখবে — RAG মানে model-কে তোমার নিজের document পড়িয়ে সেখান থেকে উত্তর করানো। Capstone-টা দারুণ: নিজের research paper-গুলোর সাথে "চ্যাট" করার app। এটা portfolio-তে থাকলে interview-তে আলাদা করে চোখে পড়বে।

| Resource | Use it for |
|---|---|
| 🎓 **Hugging Face NLP course** (full, free) | Tokenization → embeddings → transformers → fine-tuning — covers the NLP + LLM blocks |
| 🎬 **freeCodeCamp — "LangChain" course** (YouTube) + 📖 LangChain docs (python.langchain.com) | Chains, RAG, agents, PDF-chat apps |
| 🎓 **DeepLearning.AI short courses** (deeplearning.ai/short-courses — free, 1-2h each): "ChatGPT Prompt Engineering", "LangChain", "Building RAG apps" | Bite-size, official, always current |
| 📖 **Ollama docs** (ollama.com) + **Streamlit docs** (docs.streamlit.io) | Local LLMs + deployment — the outline's last block |
| 🔑 **Google AI Studio** (aistudio.google.com — free Gemini API key) | The Gemini-API items |

🏗️ **Capstone idea (your niche!):** a RAG app that answers questions from YOUR literature-matrix PDFs — "chat with my research library." Every outline item (embeddings, vector store, RAG, Streamlit) in one project that also serves your papers.
✅ **Done-when:** the capstone runs locally + one deployed Streamlit demo.

## 🎓 PHASE 8 — Thesis Track (Months 6–10, Track 02) · **you already have this one!**

> 🇧🇩 **সহজ বাংলায়:** এই track research শেখায় — topic খোঁজা, literature review, paper লেখা। এখানে নতুন জিনিস মাত্র তিনটা: dataset-এর license আর bias দেখা, reproducibility (মানে কাজটা আবার চালালে একই ফল আসা), আর ablation study (model-এর একটা অংশ খুলে ফেলে দেখা সেটার আসল অবদান কত)। খেয়াল করো — এগুলো Phase 3–6-এর project করতে করতেই আপনা-আপনি শেখা হয়ে যাবে।

Read the transcription's Track 02 list and smile: topic formulation, gaps, RQs, literature review, instrument design, EDA, variables, limitations, paper writing — **this is your GCIRAI classes + Researcher Roadmap, which you're already living.** Nothing to buy, nothing to wait for.
The only NEW items: dataset licensing/bias, reproducibility (train/val/test splits, experiment tracking), ablation studies — these arrive naturally inside Phases 3–6 projects. 🇧🇩 এই ট্র্যাকে আপনি এখনই ক্লাসের সবার চেয়ে এগিয়ে।

---

## 🗓️ THE TIMELINE AT A GLANCE

> 🇧🇩 **সহজ বাংলায়:** এক নজরে পুরো plan — কোন মাসে কোন phase। খেয়াল করো, পাশের column-এ জীবনের বাকি কাজগুলোও লেখা আছে — মানে এই plan বাস্তব জীবনের জন্য বানানো, কোনো superhuman schedule না। তুমিও নিজের ব্যস্ততার সাথে মিলিয়ে নিজের timeline বানিয়ে নাও।

| When | Phase | Also happening (research life) |
|---|---|---|
| Aug 2026 | 1 Python (+0 math drip) | CESHK instrument, IELTS prep |
| Sep 2026 | 2 NumPy/Pandas | IELTS exam, CESHK data collection |
| Oct–Nov 2026 | 3 ML Beginners | 🔴 CESHK submission Oct 15 → analysis (S-ladder overlap!) |
| Dec 2026–Jan 2027 | 4 Advanced ML | Canada applications |
| Feb–Mar 2027 | 5 Deep Learning | 🎤 Hong Kong conference |
| Apr–May 2027 | 6 CNN/RNN/Transformers | SME paper |
| Jun–Oct 2027 | 7 NLP/LLM/GenAI | journal version, Master's start |
| always | 8 Thesis Track | your whole research system |

## 📌 If the Sep–Oct batch opens and you want it anyway

> 🇧🇩 **সহজ বাংলায়:** পরে কোনো paid course-এ ঢোকার সুযোগ এলেও এই self-study এক ফোঁটাও বৃথা যাবে না — বরং তুমি সবার চেয়ে এগিয়ে থেকে শুরু করবে। মনে রাখো: একমাত্র হারার উপায় হলো বসে বসে অপেক্ষা করা।

By then you'll have finished Phases 1–2 and be inside Phase 3. Joining with that head start = top of the batch from day one, and the paid course becomes revision + community + certificate. Either path wins. **The only losing move is waiting.**

🇧🇩 **শেষ কথা:** কোর্স মিস হয়নি — কোর্সের *সিট* মিস হয়েছে। সিলেবাস, দুনিয়ার সেরা শিক্ষক (StatQuest, 3Blue1Brown, Karpathy, Harvard CS50, Hugging Face), আর ফ্রি GPU — সব আপনার হাতে। প্রতি সপ্তাহে ৫–৭ ঘণ্টা, প্রজেক্ট শেষ = মডিউল শেষ। শুরু করুন আজ: W3Schools-এ Python variables। 🚀
