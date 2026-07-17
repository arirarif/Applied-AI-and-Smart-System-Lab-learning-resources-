# 01 — Lesson: The NLP Pipeline — Tokenization to Word2Vec

Before transformers, NLP was a pipeline of hand-built steps turning raw text into numbers a model could use. Modern LLMs replaced most of it, but every step here still matters: tokenization survives inside every LLM, and TF-IDF remains a strong, cheap baseline you should try BEFORE reaching for a heavy model.

🇧🇩 **সহজ বাংলায়:** টেক্সটকে সংখ্যায় রূপান্তরের ধাপগুলো — আধুনিক LLM-এর ভেতরেও tokenization বেঁচে আছে, আর TF-IDF এখনো সস্তা-শক্তিশালী baseline।

---

## 1. Tokenization — splitting text into units
```python
"AI improves my learning" → ["AI", "improves", "my", "learning"]
```
Word-level is the simple version; modern LLMs use **subword tokenization** (e.g., "improves" → "improve" + "s") so rare/unknown words can still be represented from known pieces. Every prompt you've ever sent to an LLM was tokenized this way first.

> 🇧🇩 **সহজ বাংলায়:** Tokenization মানে বাক্যটাকে ছোট ছোট টুকরায় ভাঙা — যেমন একটা রুটি টুকরা করে খাওয়া হয়। আধুনিক LLM পুরো word না ভেঙে subword ভাঙে: "improves" → "improve" + "s"। এতে লাভ হলো — একদম নতুন বা বিরল word এলেও চেনা টুকরা জোড়া দিয়ে মডেল সেটা বুঝে ফেলে। মনে রাখো, তুমি কোনো LLM-কে যা-ই লেখো, সবার আগে সেটা token-এ ভাঙা হয়।

## 2. Text preprocessing — normalizing before counting
- **Lowercasing:** "Learning" and "learning" become one token
- **Stopword removal:** dropping ultra-common words ("the", "is", "my") that carry little meaning for tasks like topic classification
- **Stemming:** chop endings crudely — "studies"/"studying" → "studi" (fast, sometimes produces non-words)
- **Lemmatization:** reduce to the true dictionary form — "studies"/"studying" → "study" (slower, cleaner)

⚠️ Preprocessing choices depend on the task — sentiment analysis NEEDS "not" (a stopword on many lists!), so never apply these steps blindly.

> 🇧🇩 **সহজ বাংলায়:** গোনার আগে টেক্সটটাকে পরিষ্কার করা — রান্নার আগে চাল ধোয়ার মতো। Lowercase করা, "the/is"-এর মতো কাজে-না-লাগা stopword ফেলে দেওয়া, আর "studying"-কে "study"-তে নামিয়ে আনা (lemmatization)। কিন্তু খেয়াল করো: sentiment analysis-এ "not" ফেলে দিলে "not good" আর "good" এক হয়ে যাবে! তাই কোন ধাপ লাগবে সেটা task দেখে ঠিক করো — চোখ বুজে সব ধাপ চালিয়ো না।

## 3. POS tagging &amp; NER — labeling structure
- **POS (Part-of-Speech) tagging:** label each token as noun/verb/adjective... — `"AI/NOUN improves/VERB learning/NOUN"`
- **NER (Named Entity Recognition):** find real-world entities — `"University of Hong Kong" → ORGANIZATION`, `"Bangladesh" → LOCATION`. Directly useful for extracting authors/institutions/methods from paper abstracts.

> 🇧🇩 **সহজ বাংলায়:** POS tagging মানে প্রতিটা word-এর গায়ে লেবেল লাগানো — কোনটা noun, কোনটা verb। আর NER খুঁজে বের করে বাস্তব দুনিয়ার নাম — "Bangladesh" একটা LOCATION, "University of Hong Kong" একটা ORGANIZATION। ধরো তোমার কাছে ১০০টা paper-এর abstract আছে — NER দিয়ে অটোমেটিক লেখকের নাম, প্রতিষ্ঠান, method বের করে ফেলা যায়; হাতে হাতে পড়ে খোঁজার দরকার নেই।

## 4. From text to numbers — the vectorization ladder

### One-Hot Encoding (from Phase 3, now for words)
Each word = a huge vector of 0s with a single 1. Problem: no notion of similarity — "king" and "queen" are as unrelated as "king" and "banana".

### Bag of Words (BOW) &amp; N-grams
Count each word's occurrences per document. **N-grams** keep short word sequences ("machine learning" as one unit) so SOME word order survives.
```
Doc1: "good research paper"   → {good:1, research:1, paper:1}
Doc2: "good good results"     → {good:2, results:1}
```

### TF-IDF — worked example
**TF-IDF** upweights words frequent in THIS document but rare across ALL documents (those are the words that characterize it):
```
TF-IDF = TF × IDF,   IDF = log(total docs / docs containing the word)

Corpus of 4 docs; the word "UTAUT" appears 3 times in Doc1 (50 words), and in only 1 of 4 docs:
TF  = 3/50 = 0.06
IDF = log(4/1) = 1.386
TF-IDF = 0.06 × 1.386 ≈ 0.083     ← high signal: rare overall, frequent here

The word "the": TF = 0.08, but appears in 4/4 docs → IDF = log(4/4) = 0
TF-IDF = 0.08 × 0 = 0              ← zero signal, exactly as it should be
```
🔑 TF-IDF + logistic regression (Phase 3) is still a strong first baseline for text classification — try it before any transformer; if a heavy model barely beats it, that's worth knowing.

> 🇧🇩 **সহজ বাংলায়:** মডেল তো বাংলা-ইংরেজি বোঝে না, বোঝে শুধু সংখ্যা — তাই word-কে সংখ্যা বানানোর এই সিঁড়ি। One-hot-এ শুধু "কোন word" সেটা বোঝা যায়, দুই word-এর মিল বোঝা যায় না; BOW শুধু গোনে; আর TF-IDF বলে দেয় কোন word-টা এই document-এর "বিশেষ" word। হিসাবটা খেয়াল করো: "the" সব document-এই আছে, তাই IDF = 0, স্কোরও 0 — যেমন ক্লাসের সবাই যে প্রশ্ন পারে, সেই প্রশ্ন দিয়ে ভালো ছাত্র চেনা যায় না; কিন্তু "UTAUT"-এর মতো বিরল word-ই document-টাকে আলাদা করে চেনায়।

## 5. Word2Vec — words as meaning-vectors
Word2Vec learns a DENSE vector per word such that words appearing in similar contexts get similar vectors — fixing one-hot's "no similarity" problem. Two training flavors:
- **CBOW:** predict a word from its surrounding context words
- **Skip-Gram:** predict the surrounding context from the word (better for rare words)

The famous result: `vector("king") − vector("man") + vector("woman") ≈ vector("queen")` — arithmetic on meaning.
```python
from gensim.models import Word2Vec
model = Word2Vec(sentences, vector_size=100, window=5, sg=1)   # sg=1 → Skip-Gram
model.wv.most_similar("research")   # words with the closest vectors
```
🔑 **The bridge to everything after:** Word2Vec's static vectors (one fixed vector per word, regardless of context) are the direct ancestor of the CONTEXTUAL embeddings inside transformers (DL folder Lesson 07) — where "bank" in "river bank" vs "bank loan" gets different vectors. Same idea, made context-aware.

> 🇧🇩 **সহজ বাংলায়:** Word2Vec প্রতিটা word-কে একটা meaning-vector দেয় — যে word-গুলো একই রকম জায়গায় বসে (যেমন "চা" আর "কফি"), তাদের vector-ও কাছাকাছি হয়। বিখ্যাত ম্যাজিকটা দেখো: king − man + woman ≈ queen — মানে অর্থ নিয়েও অঙ্ক করা যায়! আর মনে রাখো, transformer-এর ভেতরের embedding এই Word2Vec-এরই আধুনিক বংশধর — সেখানে একই word-এর vector context অনুযায়ী বদলায়।

---

## 🎓 Recap
- Tokenization (word → subword) is how ALL text enters any model, including today's LLMs
- Preprocessing (stopwords, lemmatization) is task-dependent — never apply blindly
- Vectorization ladder: one-hot (no similarity) → BOW/N-grams (counts) → TF-IDF (characteristic words) → Word2Vec (meaning-vectors)
- TF-IDF + logistic regression remains a strong cheap baseline; Word2Vec is the ancestor of transformer embeddings

✅ **Before Lesson 2:** compute TF-IDF by hand for one word in a 3-document toy corpus of your own.

> 🇧🇩 **সহজ বাংলায়:** পুরো লেসনের সারমর্ম — টেক্সট আগে token-এ ভাঙে, তারপর সংখ্যায় রূপ নেয়: one-hot → BOW → TF-IDF → Word2Vec, প্রতিটা ধাপ আগেরটার দুর্বলতা সারায়। আর একটা practical কথা মনে রাখো: ভারী transformer ধরার আগে TF-IDF + logistic regression চালিয়ে দেখো — এই সস্তা baseline-কে হারাতে না পারলে ভারী মডেলের দরকারই নেই। এবার নিজের ৩টা document-এর ছোট corpus বানিয়ে হাতে-কলমে একটা word-এর TF-IDF হিসাব করে ফেলো — তাহলেই শেখা পাকা হবে।
