# 07 — Lesson: Transformers & Attention (Phase 5)

## The RNN bottleneck this architecture solves
LSTM/GRU still process a sequence ONE step at a time — step 50 must wait for step 49 to finish. That means (1) training can't be parallelized across the sequence, and (2) even with gates, very long-range connections (word 1 influencing word 200) are still a stretch. **Attention** solves both: let the model look directly at ANY other position in the sequence, all at once, weighted by how relevant it is — regardless of distance.

🇧🇩 **সহজ বাংলায়:** RNN এক এক ধাপে পড়ে; attention পুরো বাক্যটা একসাথে দেখে, কোন শব্দ কতটা গুরুত্বপূর্ণ তা বের করে।

## Self-attention, mechanically
Every word is turned into THREE vectors (via three separate learned weight matrices — not shown here, just the mechanism once you have them):
- **Query (Q)** — "what am I looking for?"
- **Key (K)** — "what do I contain, that others might want?"
- **Value (V)** — "the actual information I'll hand over if picked"

**Attention score** between two words = dot product of one word's Query with another's Key, scaled down by `√d_k` (dimension of the vectors, to keep numbers stable), then turned into weights via **softmax** (forces everything to sum to 1). The output for a word = the weighted sum of ALL words' Value vectors, using those weights.

**Worked toy example** — a 2-word sentence, 2-dimensional Q/K/V (real models use hundreds of dimensions; the mechanism is identical):
```
Word 1 ("cat"): Q1=[1,0]  K1=[1,0]  V1=[1,2]
Word 2 ("sat"): Q2=[0,1]  K2=[0,1]  V2=[3,1]
```
Computing word 1's ("cat") attention output — how much should it attend to itself vs. "sat"?
```
score(1→1) = Q1·K1 = (1×1)+(0×0) = 1
score(1→2) = Q1·K2 = (1×0)+(0×1) = 0

scale by √2 ≈ 1.414:   [0.707, 0]
softmax([0.707, 0]):   e^0.707≈2.028, e^0=1, sum=3.028
                       weights ≈ [0.670, 0.330]

output = 0.670×V1 + 0.330×V2
       = 0.670×[1,2] + 0.330×[3,1]
       = [0.670,1.339] + [0.990,0.330]
       ≈ [1.66, 1.67]
```
"Cat" ends up attending mostly to itself (67%) and partly to "sat" (33%) — its final representation is a BLEND of both words' Value vectors, weighted by relevance. This is the entire idea; everything else in a Transformer is scaffolding around this one operation.

> 🇧🇩 **সহজ বাংলায়:** প্রতিটা শব্দ তিনটা vector পায় — Query (আমি কী খুঁজছি?), Key (আমার কাছে কী আছে?), Value (নিলে যা পাবে)। লাইব্রেরিতে বই খোঁজার মতো: তোমার প্রশ্ন (Q) মেলানো হয় প্রতিটা বইয়ের লেবেলের (K) সাথে — যত মিল, তত score; softmax সেই score-গুলোকে মোট 1 হওয়া weight বানায়, আর শেষ output হয় সব বইয়ের ভেতরের কথার (V) weighted মিশ্রণ। worked example-এ দেখো — "cat" নিজেকে দিল 67%, "sat"-কে 33%। এই একটা হিসাবই পুরো transformer-এর প্রাণ।

## Multi-head attention
Instead of computing self-attention once, run it several times IN PARALLEL, each with its own learned Q/K/V projections ("heads"), then concatenate the results and project back down. Different heads tend to specialize — one might track grammatical structure, another might track which pronoun refers to which noun — giving the model several "perspectives" on the same sentence at once.

> 🇧🇩 **সহজ বাংলায়:** একই attention হিসাব একসাথে কয়েকবার চালানো হয়, প্রতিবার আলাদা শেখা Q/K/V নিয়ে — প্রতিটাকে বলে head। ক্রিকেট ম্যাচে একাধিক ক্যামেরার মতো: একটা ধরে ব্যাটসম্যান, একটা ফিল্ডিং — তেমনি এক head হয়তো ব্যাকরণ খেয়াল করে, আরেকটা ধরে কোন সর্বনাম কোন বিশেষ্যকে বোঝাচ্ছে। শেষে সবগুলোর দেখা জোড়া লাগিয়ে পূর্ণ ছবিটা পাওয়া যায়।

## Positional encoding
Attention has no built-in sense of word ORDER — swap two words and the attention math gives identical scores. To fix this, a **positional encoding** (a pattern built from sine and cosine waves at different frequencies) is added directly to each word's embedding before attention runs, injecting "this is word #3" information mathematically.

> 🇧🇩 **সহজ বাংলায়:** attention-এর একটা অদ্ভুত দুর্বলতা — শব্দের ক্রম সে জানেই না; দুটো শব্দ অদলবদল করলেও score একই আসে। সমাধান: প্রতিটা শব্দের embedding-এর সাথে sine/cosine wave দিয়ে বানানো positional encoding যোগ করে দেওয়া — যেন প্রতিটা শব্দের গায়ে roll number সেঁটে দেওয়া হলো: "আমি ৩ নম্বর শব্দ"।

## Encoder-decoder architecture
- **Encoder** — a stack of self-attention layers that turns the input sequence into rich contextual representations (used alone in models like BERT, great for understanding tasks).
- **Decoder** — generates the output sequence one token at a time, using **masked self-attention** (can only look at earlier tokens it has already generated, not future ones — this is what makes GPT-style generation possible) plus **cross-attention** (attends to the encoder's output, connecting input and output).
- **Transformer inference** — feed the input through the encoder once, then generate output tokens one at a time through the decoder, each new token attending back to everything generated so far.

> 🇧🇩 **সহজ বাংলায়:** encoder পুরো input পড়ে গভীরভাবে বোঝে (BERT এই অংশটাই — বোঝার কাজে ওস্তাদ), আর decoder এক token করে উত্তর লেখে। masked self-attention-এর কারণে decoder শুধু নিজের আগে-লেখা অংশ দেখতে পারে, ভবিষ্যৎ নয় — GPT-র লেখার কায়দা এটাই; সাথে cross-attention দিয়ে সে encoder-এর বোঝা জিনিস দেখে নেয়। inference মানে: input একবার encoder-এ ঢোকাও, তারপর decoder এক এক করে token বানায়।

## Why Transformers took over
1. **Fully parallelizable** — unlike RNN's step-by-step dependency, every position's attention can be computed simultaneously.
2. **Direct long-range connections** — word 1 and word 500 connect in ONE attention step, no vanishing-gradient chain to travel through.
3. **Scales beautifully** — performance keeps improving as you add more data and compute, which is exactly why bigger Transformers became bigger LLMs (BERT, GPT, Gemini all use this same core mechanism).

✅ **Before the capstone:** you should be able to explain self-attention in one sentence in Bangla, and know the difference between BERT (encoder-only, understanding) and GPT (decoder-only, generation).

> 🇧🇩 **সহজ বাংলায়:** জেতার তিন কারণ মনে রাখো — (১) সব position-এর হিসাব একসাথে চলে, তাই GPU-তে train অনেক দ্রুত; (২) ১ নম্বর আর ৫০০ নম্বর শব্দ এক লাফে যুক্ত হয়, vanishing gradient-এর লম্বা শিকল নেই; (৩) ডেটা আর compute বাড়ালে ফলও বাড়তে থাকে — সেই scaling-ই আজকের বড় বড় LLM-এর জন্ম দিয়েছে। আর পার্থক্যটা মুখস্থ রাখো: BERT = encoder-only (বোঝে), GPT = decoder-only (লেখে)।
