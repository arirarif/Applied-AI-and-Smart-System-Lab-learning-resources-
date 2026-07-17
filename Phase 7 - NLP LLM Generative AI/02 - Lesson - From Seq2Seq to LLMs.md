# 02 — Lesson: From Seq2Seq to LLMs

This lesson connects the DL folder's RNN and Transformer lessons into the story of how today's LLMs came to be — and what "using an LLM" actually means mechanically.

🇧🇩 **সহজ বাংলায়:** RNN থেকে আজকের LLM পর্যন্ত পুরো গল্প — আর LLM "ব্যবহার করা" মানে যন্ত্রের ভেতরে আসলে কী ঘটে।

---

## 1. Seq2Seq — the encoder-decoder idea, pre-transformer
For translation-style tasks (input sequence → output sequence of different length), the **Seq2Seq** architecture used TWO RNNs:
- **Encoder RNN** reads the input sentence and compresses it into one final hidden-state vector (the "thought vector")
- **Decoder RNN** starts from that vector and generates the output sequence one token at a time

**The bottleneck:** the ENTIRE input sentence had to squeeze through that one fixed-size vector — long sentences lost information, like summarizing a whole book into one sentence and then translating from the summary.

> 🇧🇩 **সহজ বাংলায়:** Seq2Seq-এ দুইটা RNN — encoder পুরো বাক্য পড়ে একটামাত্র vector-এ চেপে ভরে, আর decoder সেই vector থেকে output বানায় এক token করে। সমস্যাটা ধরো এভাবে: পুরো একটা বই এক লাইনে summary করে, তারপর শুধু সেই এক লাইন দেখে অনুবাদ করতে বললে যা হয় — লম্বা বাক্যের তথ্য হারিয়ে যায়। এটাই সেই বিখ্যাত bottleneck।

## 2. Attention — the fix that changed everything
**Attention** (first added ON TOP of Seq2Seq, before transformers existed) let the decoder look back at ALL the encoder's hidden states at every step, weighting the relevant ones — no more single-vector bottleneck. The 2017 insight ("Attention Is All You Need") was that you could **drop the RNNs entirely** and build the whole model from attention — the Transformer, exactly as covered in the DL folder's Lesson 07.

> 🇧🇩 **সহজ বাংলায়:** Attention decoder-কে ক্ষমতা দিলো প্রতি ধাপে encoder-এর সব hidden state-এ ফিরে তাকানোর — এক-vector-এর বাধা শেষ। তারপর ২০১৭-তে গবেষকরা দেখলেন: RNN-ই তো আসলে লাগে না, শুধু attention দিয়েই পুরো মডেল বানানো যায় — সেটাই Transformer। "Attention Is All You Need" নামটা আক্ষরিক অর্থেই সত্যি।

## 3. Transformer language models — the modern family tree
| Model type | Architecture | Trained to... | Best at |
|---|---|---|---|
| **BERT-style** | Encoder-only | Fill in masked words ("The [MASK] sat on the mat") | UNDERSTANDING: classification, NER, search |
| **GPT-style** | Decoder-only | Predict the NEXT token, over and over | GENERATION: writing, chat, code |
| **T5/translation-style** | Encoder-decoder | Map input sequence → output sequence | Translation, summarization |

**What makes an LLM "large":** the same decoder-only architecture, scaled up — billions of parameters, trained on enormous text corpora to predict the next token. Everything an LLM does (answering, coding, reasoning-like behavior) emerges from that one training objective plus scale, then refined with instruction-tuning and human feedback.

> 🇧🇩 **সহজ বাংলায়:** তিন ভাইয়ের পরিবার ভাবো: BERT (encoder-only) টেক্সট বোঝায় ওস্তাদ, GPT (decoder-only) পরের token অনুমান করতে করতে লিখে যায়, আর T5 (encoder-decoder) এক sequence থেকে আরেক sequence বানায় — যেমন অনুবাদ। LLM মানে সেই GPT-স্টাইল architecture-ই, শুধু বিশাল স্কেলে — billions of parameters। মজার ব্যাপার হলো: শুধু "পরের token কী" শেখানো থেকেই লেখা, কোডিং, যুক্তির মতো সব ক্ষমতা বেরিয়ে আসে।

## 4. What actually happens when you use an LLM
```
Your prompt → tokenized (Lesson 1) → each token embedded (Word2Vec's descendant)
→ layers of self-attention (DL Lesson 07) → probability distribution over next token
→ sample one token → append it → repeat until done
```
Generation is a LOOP of next-token predictions — each new token attends back over everything before it (masked self-attention). "Temperature" and similar settings just control how randomly that next token is sampled from the probability distribution.

> 🇧🇩 **সহজ বাংলায়:** তুমি Enter চাপলে যা ঘটে: prompt-টা token-এ ভাঙে → প্রতিটা token embedding হয় → attention layer-গুলো ঘুরে মডেল পরের token-এর probability বের করে → একটা token বাছে → সেটা জুড়ে দিয়ে আবার একই কাজ। মানে পুরো উত্তরটা আসে এক-token-করে লুপে — যেমন ক্রিকেটে রান ওঠে বল-by-বল, একবারে পুরো ইনিংস না। আর temperature শুধু ঠিক করে token বাছাইটা কতটা সাহসী/এলোমেলো হবে।

## 5. Key practical concepts for the GenAI lesson ahead
- **Context window:** the maximum number of tokens the model can attend over at once — everything (your prompt + its answer so far) must fit. This limit is WHY RAG (next lesson) exists: you can't paste your whole research library into a prompt.
- **Hallucination:** the model always outputs the most PLAUSIBLE next token — plausible ≠ true. It has no built-in fact-checker; grounding it in real documents (RAG) is the standard mitigation.
- **Fine-tuning vs prompting:** fine-tuning changes the model's WEIGHTS on your data (Phase 6's projects); prompting/RAG changes only the INPUT. Try prompting/RAG first — it's cheaper and usually enough.

> 🇧🇩 **সহজ বাংলায়:** Context window হলো মডেলের "এক নজরে দেখার সীমা" — তোমার prompt + মডেলের উত্তর সব এর ভেতরে আঁটতে হবে; তাই পুরো লাইব্রেরি পেস্ট করা যায় না, আর ঠিক এজন্যই RAG লাগে। Hallucination মনে রাখো এভাবে: মডেল সবসময় সবচেয়ে "বিশ্বাসযোগ্য শোনায়" এমন token দেয় — বিশ্বাসযোগ্য মানেই কিন্তু সত্যি না। আর fine-tuning মানে মডেলের weight বদলানো (দামি), prompting/RAG মানে শুধু input বদলানো (সস্তা) — আগে সস্তাটা try করো।

## 6. Applications &amp; deployment (the outline's last item, briefly)
Real LLM applications are mostly ENGINEERING around the model: chat interfaces, document Q&A, summarization pipelines, extraction tools. Deployment options range from calling a hosted API (Gemini — next lesson) to running smaller open models locally (Ollama — Lesson 4). The capstone project combines both decisions.

> 🇧🇩 **সহজ বাংলায়:** আসল LLM অ্যাপ বানানো মানে বেশিরভাগটাই মডেলের চারপাশের engineering — chat interface, document Q&A, summarizer, extraction tool। মডেল চালানোর দুই রাস্তা: hosted API (যেমন Gemini — পরের লেসনে) অথবা নিজের মেশিনে ছোট open model (Ollama — Lesson 4)। Capstone-এ দুটো রাস্তাই ব্যবহার করবে।

---

## 🎓 Recap
- Seq2Seq = two RNNs with a single-vector bottleneck; attention removed the bottleneck; transformers removed the RNNs
- BERT-style = encoder/understanding · GPT-style = decoder/generation · encoder-decoder = translation-style mapping
- An LLM is next-token prediction at massive scale; generation is a loop of predictions
- Context window limits and hallucination are WHY RAG exists — the bridge to the next lesson

✅ **Before Lesson 3:** explain in two sentences (English or Bangla) what happens between pressing Enter on a prompt and seeing the first word of the answer.

> 🇧🇩 **সহজ বাংলায়:** গল্পটা এক লাইনে: Seq2Seq-এর bottleneck → attention এসে সারালো → transformer RNN-ই বাদ দিলো → সেটাকে বিশাল স্কেলে বানালেই LLM। আর মনে রাখো, LLM মানে next-token prediction-এর একটা লুপ — এটা মাথায় গেঁথে নাও, কারণ সামনের সব লেসন এর ওপরেই দাঁড়িয়ে। এবার নিজের ভাষায় দুই লাইনে লিখে ফেলো Enter চাপার পর কী ঘটে — পারলেই এই লেসন তোমার হয়ে গেছে।
