# 04 — Lesson: Local LLMs (Ollama) &amp; Deployment (Streamlit/Gradio)

The last two pieces before the capstone: running an LLM on your OWN machine (no API costs, no data leaving your computer), and wrapping your work in a web interface someone else can actually use.

🇧🇩 **সহজ বাংলায়:** নিজের কম্পিউটারে LLM চালানো (খরচ নেই, ডেটা বাইরে যায় না), আর কাজটাকে ওয়েব অ্যাপে মুড়ে দেওয়া যাতে অন্যরাও ব্যবহার করতে পারে।

---

## 1. Why run an LLM locally at all?
| | Hosted API (Gemini) | Local (Ollama) |
|---|---|---|
| Cost | Per-token (free tier exists) | Free after download |
| Privacy | Your text goes to the provider | Everything stays on your machine |
| Quality | Frontier-level | Smaller models — good, not frontier |
| Speed/setup | Instant, zero install | Needs a decent machine, one-time setup |

🔑 **When local matters for YOU:** unpublished research ideas and draft papers are exactly the data your standing rules say never leaves your control — a local model can read them with zero exposure. For everything non-sensitive, the hosted API's quality usually wins.

> 🇧🇩 **সহজ বাংলায়:** Hosted API মানে তোমার টেক্সট প্রোভাইডারের সার্ভারে যায় — quality সেরা, কিন্তু ডেটা বাইরে। Local (Ollama) মানে মডেল তোমার নিজের কম্পিউটারে চলে — নামানোর পর পুরো ফ্রি, ডেটা ঘর থেকে বেরোয় না, তবে ছোট মডেল বলে quality একটু কম। তাই নিয়মটা সহজ: unpublished draft বা গোপন research idea → local; সাধারণ কাজ → hosted API।

## 2. Ollama — local LLMs in two commands
```bash
# install from ollama.com, then:
ollama pull llama3.2        # download a small open model (one-time)
ollama run llama3.2          # chat with it in the terminal
```
And from Python, it looks almost identical to the Gemini call from Lesson 3:
```python
import ollama
response = ollama.chat(model="llama3.2",
    messages=[{"role": "user", "content": "Explain UTAUT in two sentences."}])
print(response["message"]["content"])
```
Because LangChain supports Ollama as a drop-in model, your whole RAG chain from Lesson 3 can switch between Gemini and a local model by changing ONE line — build once, run either way.

**Hardware reality check:** small models (3B-8B parameters) run fine on a typical laptop with 8-16GB RAM; bigger ones need more. Start small — a 3B model doing RAG over your own documents is surprisingly capable, because RAG supplies the facts and the model only has to read and summarize.

> 🇧🇩 **সহজ বাংলায়:** মাত্র দুই কমান্ড — ollama pull দিয়ে মডেল নামাও (একবারই), ollama run দিয়ে চ্যাট শুরু। Python থেকেও call-টা প্রায় Gemini-র মতোই দেখতে, আর LangChain-এ Ollama drop-in বলে এক লাইন বদলেই Gemini ↔ local অদল-বদল হয় — একবার বানাও, দুইভাবেই চালাও। ভয় পেয়ো না: ৩B-৮B-র ছোট মডেল সাধারণ ৮-১৬GB RAM-এর ল্যাপটপেই চলে, আর RAG যেহেতু facts জুগিয়ে দেয়, ছোট মডেলও দিব্যি কাজ চালিয়ে নেয়।

## 3. Streamlit — a web app in pure Python
**Streamlit** turns a Python script into a web interface — no HTML/JS needed (though with your web-dev background, you'll recognize what it generates):
```python
import streamlit as st

st.title("📚 Chat with my Research Library")
question = st.text_input("Ask a question about my papers:")

if question:
    answer, sources = my_rag_chain(question)     # your Lesson 3 pipeline
    st.write(answer)
    with st.expander("📄 Retrieved chunks (sources)"):
        for s in sources:
            st.caption(s)                         # ← the debuggability rule from Lesson 3
```
```bash
streamlit run app.py    # opens in the browser at localhost:8501
```
**Sharing:** Streamlit Community Cloud deploys straight from a GitHub repo for free — that's the "deployed demo" your capstone needs.

> 🇧🇩 **সহজ বাংলায়:** Streamlit-এ HTML/JS ছাড়া শুধু Python লিখেই ওয়েব অ্যাপ — st.title, st.text_input লিখলেই UI হাজির। কোডে খেয়াল করো: expander দিয়ে retrieved chunk-গুলো দেখানো হচ্ছে — এটাই Lesson 3-এর সেই debuggability নিয়ম। আর Streamlit Community Cloud GitHub repo থেকে ফ্রি-তে deploy করে দেয় — capstone-এর live demo ওখানেই হবে।

## 4. Gradio — the alternative, briefly
**Gradio** does the same job with a different flavor — its `gr.Interface` wraps a single function into a UI in ~3 lines, and it's the standard for Hugging Face demos (Spaces). Rule of thumb: **Streamlit** for multi-element apps (chat + sources + settings), **Gradio** for wrapping one model function into a quick demo. For the capstone, Streamlit fits better.

> 🇧🇩 **সহজ বাংলায়:** Gradio একই কাজের আরেক স্বাদ — একটা function-কে মাত্র ৩ লাইনে UI বানিয়ে দেয়, Hugging Face Spaces-এর demo-র স্ট্যান্ডার্ড এটাই। সহজ নিয়ম মনে রাখো: অনেক element-এর অ্যাপ (chat + sources + settings) হলে Streamlit, এক function-এর ঝটপট demo হলে Gradio। Capstone-এর জন্য তাই Streamlit-ই ঠিক।

## 5. Deployment checklist (for any LLM app)
- **Never commit API keys** — load from environment variables (`st.secrets` in Streamlit); a key pushed to GitHub is compromised the moment it's pushed
- **Show your sources** — surface the retrieved chunks (RAG debuggability, Lesson 3)
- **Handle the empty case** — what happens when retrieval finds nothing relevant? Say "not found in the library," don't let the model improvise
- **State the model's limits in the UI** — one caption line ("Answers come only from the indexed PDFs, last updated [date]") prevents most misunderstanding

> 🇧🇩 **সহজ বাংলায়:** চারটা নিয়ম মুখস্থ করে ফেলো: API key কখনো git-এ commit করবে না (GitHub-এ উঠলেই ধরে নাও চুরি হয়ে গেছে — st.secrets ব্যবহার করো), sources সবসময় দেখাবে, retrieval কিছু না পেলে মডেলকে বানাতে না দিয়ে "লাইব্রেরিতে নেই" বলাবে, আর UI-তে এক লাইনে অ্যাপের সীমা লিখে দেবে। এই ছোট ছোট অভ্যাসই একটা student project-কে professional দেখায়।

---

## 🎓 Recap
- Local LLMs (Ollama) trade some quality for zero cost and full privacy — the right choice for unpublished research material
- LangChain makes Gemini ↔ local model a one-line swap — build the chain once
- Streamlit turns a Python script into a shareable web app; Community Cloud deploys free from GitHub
- Deployment hygiene: no keys in git, show sources, handle the empty case, state limits

✅ **Before the capstone:** install Ollama, pull one small model, and get one response from it via Python. Then create a hello-world Streamlit app (`st.title` + `st.text_input`) and run it locally.

> 🇧🇩 **সহজ বাংলায়:** এখন তোমার হাতে সব টুকরা আছে: local মডেল (privacy-র জন্য Ollama), এক-লাইনে মডেল বদল (LangChain), আর শুধু-Python-এ ওয়েব অ্যাপ (Streamlit)। capstone-এ নামার আগে ছোট দুটো কাজ সেরে নাও — Ollama থেকে Python দিয়ে একটা উত্তর আনো, আর একটা hello-world Streamlit অ্যাপ চালিয়ে দেখো। এই দুটো পারলেই তুমি capstone-এর জন্য পুরো তৈরি।
