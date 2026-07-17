# 03 — Lesson: Generative AI — Prompting, LangChain, Embeddings &amp; RAG

This is the lesson your capstone runs on: how to build applications AROUND an LLM — prompting it well, chaining steps, and grounding it in YOUR documents so it answers from facts instead of guesses.

🇧🇩 **সহজ বাংলায়:** LLM-এর চারপাশে অ্যাপ্লিকেশন বানানো — ভালো prompt, ধাপে ধাপে chain, আর নিজের ডকুমেন্টে ground করা (RAG) যাতে অনুমান নয়, তথ্য থেকে উত্তর আসে।

---

## 1. Prompting — the cheapest lever
Before any code: most quality problems are prompt problems. The reliable basics:
- **Give a role and a task:** "You are a research assistant. Summarize this abstract in 3 bullet points for a beginner."
- **Show the format you want:** include an example input→output pair (few-shot prompting)
- **Constrain the output:** "Answer ONLY from the provided text. If the answer isn't there, say so." — the single most useful line for reducing hallucination in document Q&A

> 🇧🇩 **সহজ বাংলায়:** কোড লেখার আগে prompt-টা ঠিক করো — বেশিরভাগ খারাপ উত্তরের কারণ আসলে খারাপ prompt। তিনটা নিয়ম মনে রাখো: মডেলকে একটা role দাও, output-এর ফরম্যাট example দিয়ে দেখাও (few-shot), আর সবচেয়ে দামি লাইনটা — "শুধু দেওয়া টেক্সট থেকে উত্তর দাও, না পেলে বলো নেই।" এই এক লাইনই document Q&A-তে hallucination সবচেয়ে বেশি কমায়।

## 2. Calling an LLM from code — the Gemini API
```python
import google.generativeai as genai
genai.configure(api_key="YOUR_KEY")          # free key from aistudio.google.com

model = genai.GenerativeModel("gemini-1.5-flash")
response = model.generate_content("Explain UTAUT in two sentences.")
print(response.text)
```
That's the entire core loop — everything fancier is structure around this call.

> 🇧🇩 **সহজ বাংলায়:** পুরো ব্যাপারটা আসলে এই ক'লাইনই: key বসাও, model বাছো, generate_content ডাকো — ব্যস, উত্তর হাতে। aistudio.google.com থেকে ফ্রি key পাওয়া যায় — শুরু করতে এক টাকাও লাগে না। মনে রাখো, এরপরের সব ফ্যান্সি জিনিস (chain, RAG, agent) এই এক call-এর চারপাশে সাজানো কাঠামো মাত্র।

## 3. LangChain — chaining steps into applications
**LangChain** is a framework for composing LLM calls with other steps (loading files, formatting prompts, parsing outputs) into a **chain**:
```python
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_template(
    "Summarize this abstract for a beginner:\n\n{abstract}")
chain = prompt | llm | output_parser     # the pipe: prompt → model → cleanup
result = chain.invoke({"abstract": my_abstract_text})
```
- **Chains** — fixed pipelines (load → prompt → model → parse)
- **Agents** — the LLM itself decides which tool to call next (search, calculator, your own functions). Powerful but harder to debug — build chains first, reach for agents only when a fixed pipeline genuinely can't express the task.

> 🇧🇩 **সহজ বাংলায়:** LangChain হলো ধাপগুলো পাইপ দিয়ে জোড়া লাগানোর framework — prompt | llm | parser, যেন পানির লাইন: এক মাথায় প্রশ্ন ঢোকাও, অন্য মাথায় পরিষ্কার উত্তর বেরোয়। Chain মানে বাঁধা রুট (সবসময় একই ধাপ), আর agent মানে LLM নিজেই ঠিক করে পরের ধাপে কোন tool চালাবে — শক্তিশালী, কিন্তু ভুল হলে ধরা কঠিন। তাই নিয়মটা মনে রাখো: আগে chain বানাও, agent তখনই ধরো যখন বাঁধা রুটে কাজটা সত্যিই হয় না।

## 4. Embeddings — meaning as coordinates (the retrieval key)
An **embedding model** turns any text (a word, sentence, or paragraph) into a vector where SIMILAR MEANINGS get NEARBY vectors — Word2Vec's idea (Lesson 1), extended to whole passages:
```
embed("students adopt AI learning tools")     → [0.12, -0.83, 0.44, ...]
embed("technology acceptance in education")   → [0.10, -0.79, 0.48, ...]   ← close!
embed("mango cultivation in Rajshahi")        → [-0.67, 0.21, -0.05, ...]  ← far away
```
Similarity is measured by comparing vectors (typically cosine similarity — closely related to the dot product from Phase 0's Linear Algebra lesson).

> 🇧🇩 **সহজ বাংলায়:** Embedding মানে যেকোনো টেক্সটকে একটা map-এর coordinate-এ বসানো — কাছের অর্থ, কাছের বিন্দু। উদাহরণটা খেয়াল করো: "AI learning tools" আর "technology acceptance" — word আলাদা, কিন্তু vector কাছাকাছি, কারণ অর্থ কাছাকাছি; আর "আম চাষ" অনেক দূরের বিন্দু। মিল মাপা হয় cosine similarity দিয়ে — Phase 0-এর সেই dot product-এরই আত্মীয়।

## 5. Vector stores — a database you query by meaning
A **vector store** (Chroma, FAISS...) saves your documents' embeddings and answers the query: *"give me the k stored chunks whose vectors are NEAREST to this question's vector."* It's KNN from Phase 3 — the same nearest-neighbor idea, applied to meaning-vectors instead of raw features.

> 🇧🇩 **সহজ বাংলায়:** Vector store (Chroma, FAISS) হলো এমন এক database যেটাকে keyword দিয়ে না, অর্থ দিয়ে প্রশ্ন করা যায়: "এই প্রশ্নের সবচেয়ে কাছের k-টা chunk দাও।" ভেতরে আসলে Phase 3-এর KNN-ই কাজ করছে — সেই nearest neighbor খোঁজা, শুধু এবার meaning-vector-এর দুনিয়ায়।

## 6. RAG — Retrieval-Augmented Generation, the full pipeline
RAG solves both problems from Lesson 2 (context window too small for your whole library + hallucination):
```
INDEXING (once):
  your PDFs → split into chunks (~500-1000 tokens each)
            → embed each chunk → store in a vector store

ANSWERING (each question):
  question → embed it
           → retrieve top-k most similar chunks from the store
           → build a prompt: "Answer ONLY from this context: [chunks] Question: [q]"
           → LLM generates the answer, grounded in YOUR documents
```
🔑 **Why each piece exists:** chunking because whole PDFs don't fit the context window · embeddings + vector store to FIND the relevant chunks by meaning, not keywords · the "answer only from context" instruction to keep the model from filling gaps with plausible inventions.

**Where RAG still fails (know before the capstone):** the answer spans many chunks and retrieval only grabs some · the question's wording is too different from the document's wording (retrieval misses) · the retrieved context is right but the model summarizes it wrong. Always show WHICH chunks were retrieved — it makes failures debuggable.

> 🇧🇩 **সহজ বাংলায়:** RAG-এর দুই ভাগ মনে রাখো: আগে একবার INDEXING (PDF ভেঙে chunk → embed → vector store-এ রাখা), তারপর প্রতি প্রশ্নে ANSWERING (প্রশ্ন embed → কাছের chunk-গুলো আনা → "শুধু এই context থেকে উত্তর দাও" বলে LLM-কে দেওয়া)। ধরো এটা open-book পরীক্ষা — মডেলকে মুখস্থ থেকে না বলিয়ে বই খুলে দেখে উত্তর দিতে বলা। আর ব্যর্থতাগুলোও জেনে রাখো: কোন chunk আনা হলো সেটা সবসময় দেখাও, তাহলে ভুল হলে সেটা আর রহস্য থাকে না।

---

## 🎓 Recap
- Prompting is the cheapest lever: role + task, few-shot examples, "answer only from the provided text"
- LangChain composes LLM calls into chains; agents let the LLM pick tools — chains first, agents sparingly
- Embeddings = meaning as coordinates; vector stores = KNN over meaning-vectors (Phase 3's idea, upgraded)
- RAG = chunk → embed → store → retrieve → grounded prompt — the fix for context limits AND hallucination

✅ **Before Lesson 4:** sketch the RAG pipeline from memory (both the indexing half and the answering half), then get a free Gemini API key from aistudio.google.com and run one `generate_content` call.

> 🇧🇩 **সহজ বাংলায়:** এই লেসনই capstone-এর ইঞ্জিন: ভালো prompt → LangChain দিয়ে ধাপ জোড়া → embedding দিয়ে অর্থের coordinate → vector store দিয়ে খোঁজা → সব মিলিয়ে RAG। এখনই ছোট দুটো কাজ সেরে ফেলো — মুখস্থ থেকে RAG pipeline-টা এঁকে দেখো (indexing আর answering দুই ভাগই), আর একটা ফ্রি Gemini key নিয়ে জীবনের প্রথম generate_content call-টা চালাও।
