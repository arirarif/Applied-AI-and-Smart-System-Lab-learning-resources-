# 05 — CAPSTONE: "Chat with my Research Library"

The whole pipeline in one project that also serves your actual research: a RAG app that answers questions from YOUR literature-matrix PDFs, with a Streamlit interface, deployed. This is the portfolio centerpiece of the entire AI/ML Deep Learning track — and a tool you'll genuinely use while writing papers.

🇧🇩 **এক কথায়:** নিজের পেপার-লাইব্রেরির PDF নিয়ে প্রশ্নোত্তর অ্যাপ — পুরো ট্র্যাকের সেরা পোর্টফোলিও পিস, আর সত্যিকারের কাজের টুল।

---

## What it does
You ask: *"Which of my papers used UTAUT with university students?"* — the app retrieves the relevant chunks from your indexed PDFs and answers, citing which paper each point came from. Your literature matrix (`04 - conferrence/02 - Literature Matrix`) and its source PDFs are the corpus.

> 🇧🇩 **সহজ বাংলায়:** ধরো তুমি জিজ্ঞেস করলে "আমার কোন পেপারে UTAUT ব্যবহার হয়েছে?" — অ্যাপ তোমার index করা PDF থেকে ঠিক অংশগুলো খুঁজে এনে উত্তর দেবে, আর বলে দেবে কোন কথাটা কোন পেপার থেকে এলো। তোমার literature matrix-এর PDF-গুলোই এর corpus — মানে এটা খেলনা প্রজেক্ট না, সত্যিকারের কাজের টুল।

## Build plan — 5 stages, each usable on its own

### Stage 1 — Indexing script
- Load your PDFs (`pypdf` or LangChain's `PyPDFLoader`), split into ~800-token chunks with overlap (~100 tokens) so sentences aren't cut mid-thought
- Embed each chunk, store in **Chroma** (simplest local vector store) with metadata: `{"source": filename, "page": n}`
✅ *Checkpoint:* a script that indexes a folder of PDFs and prints how many chunks were stored.

> 🇧🇩 **সহজ বাংলায়:** প্রথম ধাপ — লাইব্রেরি গোছানো। PDF-গুলো ~৮০০ token-এর chunk-এ ভাঙো, একটু overlap রেখো যাতে বাক্য মাঝপথে না কাটে; তারপর প্রতিটা chunk embed করে Chroma-তে রাখো, সাথে filename আর page নম্বর। এই metadata-ই পরে "কোন পেপার থেকে এলো" বলার চাবি — তাই এখনই ঠিকঠাক রাখো।

### Stage 2 — Retrieval + answer, in a notebook
- Wire the Lesson 3 RAG chain: question → embed → top-k retrieve → grounded prompt → answer
- The prompt MUST include: *"Answer only from the provided context. Cite the source filename for each claim. If the answer isn't in the context, say so."*
✅ *Checkpoint:* ask 5 real questions about your papers in a notebook; manually check the answers against the PDFs — count how many are correct/grounded.

> 🇧🇩 **সহজ বাংলায়:** এবার ইঞ্জিন চালু — notebook-এ Lesson 3-এর RAG chain জোড়া লাগাও: প্রশ্ন → embed → top-k retrieve → grounded prompt → উত্তর। Prompt-এ ওই লাইনটা অবশ্যই রাখবে: "শুধু context থেকে উত্তর দাও, প্রতিটা claim-এ source filename cite করো, না পেলে বলো নেই।" তারপর নিজের ৫টা সত্যিকারের প্রশ্ন করে PDF-এর সাথে মিলিয়ে দেখো — কয়টা ঠিক এলো, নিজেই গুনে রাখো।

### Stage 3 — Streamlit interface
- Text input → answer display → an expander showing the retrieved chunks with their source/page metadata (Lesson 4's debuggability rule)
- A caption stating the app's limits: which PDFs are indexed, last-indexed date
✅ *Checkpoint:* `streamlit run app.py` works locally, sources visible for every answer.

> 🇧🇩 **সহজ বাংলায়:** এবার চেহারা — Streamlit দিয়ে UI: প্রশ্নের box, উত্তর, আর নিচে expander-এ retrieved chunk-গুলো source/page সহ (Lesson 4-এর debuggability নিয়ম)। এক লাইনের caption-এ লিখে দাও কোন PDF-গুলো index করা আর শেষ কবে — ব্যবহারকারী তাহলে জানবে অ্যাপটা কী পারে, কী পারে না।

### Stage 4 — Model switch
- Make the LLM a dropdown/config: **Gemini API** (quality) vs **Ollama local** (privacy — for unpublished drafts and gap notes, per your standing rules)
✅ *Checkpoint:* the same question answered by both backends, one config change apart.

> 🇧🇩 **সহজ বাংলায়:** এক dropdown-এ দুই ইঞ্জিন — Gemini (quality-র জন্য) আর Ollama local (privacy-র জন্য)। LangChain-এর কল্যাণে এটা প্রায় এক লাইনের বদল। মনে রাখো: unpublished draft বা গোপন note নিয়ে কাজ করলে local বাছবে — তোমার standing rule-ও তাই বলে।

### Stage 5 — Deploy
- Streamlit Community Cloud from a GitHub repo (**key in `st.secrets`, NEVER committed**)
- ⚠️ **Corpus decision:** deploy with a PUBLIC-safe corpus only — published papers you're allowed to redistribute, or a demo set. Your unpublished notes/matrix stay in the LOCAL version. (Same standing rule as the private repo: research ideas stay secret until published.)
✅ *Checkpoint:* a live URL you can put in a Master's application or LinkedIn post.

> 🇧🇩 **সহজ বাংলায়:** Deploy-এর আগে দুটো সাবধানতা: key যাবে st.secrets-এ (git-এ কখনোই না), আর public সাইটে শুধু public-safe corpus — unpublished note/matrix থাকবে শুধু local ভার্সনে। শেষে যে live URL পাবে, সেটাই Master's application আর LinkedIn-এ দেখানোর জিনিস — পুরো ট্র্যাকের ফসল এক লিংকে।

## Evaluation — make it honest (this is what makes it research-grade)
Build a tiny test set: **10 questions you know the answers to** (5 answerable from the corpus, 5 NOT answerable). Score:
- Of the 5 answerable: how many answered correctly with the right source cited?
- Of the 5 unanswerable: how many times did it correctly say "not in the library" instead of hallucinating?

Report both numbers in the README. A RAG app that admits ignorance 5/5 times is more impressive to a reviewer than one that confidently invents answers.

> 🇧🇩 **সহজ বাংলায়:** এটা নিজের অ্যাপের পরীক্ষা নেওয়া — SSC-র মতো, প্রশ্ন তুমি আগেই জানো: ৫টার উত্তর corpus-এ আছে, ৫টার নেই। খেয়াল করো, "জানি না" বলতে পারাটাও নম্বরের বিষয় — যে অ্যাপ ৫/৫ বার সৎভাবে "লাইব্রেরিতে নেই" বলে, reviewer-এর চোখে সেটাই বেশি research-grade, কারণ confident ভুলের চেয়ে সৎ অজ্ঞতা দামি। দুটো স্কোরই README-তে লিখে রাখো।

## ✅ Done-when
- [ ] Indexing script + Chroma store working on your real literature-matrix PDFs
- [ ] Grounded Q&A verified manually on 5 real questions
- [ ] Streamlit UI with sources shown + limits stated
- [ ] Gemini ↔ Ollama switchable
- [ ] Deployed (public-safe corpus) with a live URL
- [ ] 10-question honest evaluation in the README
- [ ] GitHub repo: clean README (what it does, architecture diagram, evaluation results, limitations)

🇧🇩 **সহজে:** পাঁচ ধাপ, প্রতিটা নিজে নিজেই কাজের। শেষে ১০-প্রশ্নের সৎ মূল্যায়ন — "জানি না" বলতে পারা অ্যাপই আসল রিসার্চ-মানের অ্যাপ।
