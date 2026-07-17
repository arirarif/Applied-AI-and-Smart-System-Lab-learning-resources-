# 06 — Lesson: RNN, LSTM & GRU (Phase 4)

## Why sequences need a different kind of network
A sentence, a stock price series, or an audio clip has ORDER — "dog bites man" ≠ "man bites dog" even though both use the same words. An MLP or CNN has no built-in sense of "what came before"; a **Recurrent Neural Network (RNN)** fixes this by carrying a **hidden state** forward from one step to the next — a running memory of everything seen so far.

🇧🇩 **সহজ বাংলায়:** RNN-এর একটা "স্মৃতি" (hidden state) থাকে যেটা এক ধাপ থেকে পরের ধাপে বহন হয় — তাই এটা ক্রম (order) মনে রাখতে পারে।

## The RNN equation and forward propagation
At every time step, the SAME weights are reused:
```
h_t = tanh(Wx·x_t + Wh·h_(t-1) + b)
```
**Worked example** — `Wx=0.5, Wh=0.8, b=0`, starting hidden state `h0=0`, feeding in `x=1` three times in a row:
```
Step 1: h1 = tanh(0.5×1 + 0.8×0)      = tanh(0.5)    ≈ 0.4621
Step 2: h2 = tanh(0.5×1 + 0.8×0.4621) = tanh(0.8697)  ≈ 0.7014
Step 3: h3 = tanh(0.5×1 + 0.8×0.7014) = tanh(1.0611)  ≈ 0.7863
```
Notice the hidden state keeps climbing — it's accumulating information from every past step. This "unrolling through time" is exactly the same weighted-sum-plus-activation idea from Lesson 1, just applied repeatedly with the previous output fed back in.

> 🇧🇩 **সহজ বাংলায়:** সূত্র দেখে ঘাবড়িও না — প্রতি ধাপে নতুন input (x_t) আর আগের স্মৃতি (h_(t-1)) মিশিয়ে নতুন স্মৃতি (h_t) বানানো হয়, আর প্রতি ধাপে একই weight-ই বারবার ব্যবহার হয়। worked example-এ দেখো h1 → h2 → h3 ক্রমে বাড়ছে — স্মৃতিতে আগের সব ধাপের তথ্য জমা হচ্ছে। এটা Lesson 1-এর সেই গুণ-যোগ-activation-ই, শুধু আগের output ঘুরে এসে input-এর সাথে যোগ হচ্ছে।

## Types of RNN (by input/output shape)
| Type | Example |
|---|---|
| One-to-many | Image → caption (one input, sequence of output words) |
| Many-to-one | Sentence → sentiment score (whole sequence in, one output) |
| Many-to-many | Language translation, per-frame video labeling |

> 🇧🇩 **সহজ বাংলায়:** ভাগগুলো আসলে শুধু input-output-এর আকার নিয়ে — এক ছবি থেকে এক লাইন caption (one-to-many), পুরো বাক্য থেকে একটা sentiment নম্বর (many-to-one), পুরো বাক্য থেকে পুরো অনুবাদ (many-to-many)। কাজটা কী, ঠিক করলেই আকার নিজে থেকে বলে দেবে কোনটা লাগবে।

## Bidirectional RNN
A normal RNN only knows the past. A **Bidirectional RNN** runs two RNNs — one reading left-to-right, one reading right-to-left — and combines both hidden states at each step. Useful whenever the FULL sequence is available upfront (e.g., classifying a complete sentence), since future words can clarify the meaning of earlier ones.

> 🇧🇩 **সহজ বাংলায়:** সাধারণ RNN শুধু পেছনের কথা জানে, কিন্তু বাক্যের মানে অনেক সময় সামনের শব্দে গিয়ে খোলে। Bidirectional RNN তাই দুটো RNN চালায় — একটা বাঁ থেকে ডানে, একটা ডান থেকে বাঁয়ে — তারপর দুই স্মৃতি জোড়া দেয়। শর্ত একটাই: পুরো sequence আগে থেকে হাতে থাকতে হবে (যেমন সম্পূর্ণ একটা বাক্য classify করা)।

## The vanishing gradient problem in RNNs
Just like in Lesson 2, gradients here are computed via the chain rule — but now the chain stretches across every time step. For a long sequence, that means multiplying many small numbers together, and the gradient shrinks toward zero before it reaches the early time steps. **Practical effect: plain RNNs "forget" anything more than ~10-20 steps back.** This is exactly the problem LSTM and GRU were invented to fix.

> 🇧🇩 **সহজ বাংলায়:** Lesson 2-এর সেই একই রোগ, কিন্তু এখানে chain rule-এর শিকল প্রতিটা time step পেরিয়ে আরও লম্বা হয় — অনেকগুলো ১-এর-কম সংখ্যা গুণ হতে হতে gradient শূন্যের কাছে মিলিয়ে যায়। কানে-কানে-খবর পাঠানোর খেলার মতো — ২০ জন পেরোতেই আসল কথা হারিয়ে যায়। তাই plain RNN ১০–২০ ধাপের বেশি পেছনের কথা মনে রাখতে পারে না।

## LSTM — Long Short-Term Memory
LSTM adds a second, more protected memory line called the **cell state**, plus three "gates" (each just a Sigmoid layer, outputting 0-1 values that act like valves):

| Gate | Question it answers | Formula |
|---|---|---|
| **Forget gate** | What should I THROW AWAY from the old cell state? | `f_t = sigmoid(Wf·[h_(t-1), x_t] + bf)` |
| **Input gate** | What NEW information should I ADD? | `i_t = sigmoid(Wi·[h_(t-1), x_t] + bi)` |
| **Output gate** | What should I actually OUTPUT this step? | `o_t = sigmoid(Wo·[h_(t-1), x_t] + bo)` |

Cell state update: `c_t = f_t × c_(t-1) + i_t × candidate_c_t`, then `h_t = o_t × tanh(c_t)`.

**Conveyor belt analogy:** the cell state is a conveyor belt running straight through the whole sequence, largely untouched. The forget gate is a valve that lets old items fall off the belt; the input gate is a valve that lets new items on; the output gate decides how much of the belt's current contents to reveal as this step's output. Because the belt has no repeated multiplication through an activation function at every step (unlike the plain RNN's hidden state), gradients can flow much further back without vanishing.

> 🇧🇩 **সহজ বাংলায়:** LSTM-এর কৌশল হলো আলাদা একটা সুরক্ষিত স্মৃতির লাইন — cell state — যেটা conveyor belt-এর মতো পুরো sequence-এর ভেতর দিয়ে প্রায় না-ঘেঁটে সোজা চলে যায়। তিনটা gate (আসলে তিনটা sigmoid, 0–1 মানের ভালভ) ঠিক করে belt থেকে কী ফেলবে (forget gate), কী তুলবে (input gate), আর কতটুকু দেখাবে (output gate)। belt-এ প্রতি ধাপে বারবার গুণ হয় না বলেই gradient অনেক দূর পর্যন্ত টিকে থাকে — এটাই LSTM-এর বেশি মনে রাখার রহস্য।

## GRU — Gated Recurrent Unit
GRU simplifies LSTM into two gates instead of three:
- **Update gate** `z_t` — combines LSTM's forget + input gates into one: how much of the old state to keep vs. replace.
- **Reset gate** `r_t` — controls how much past information to ignore when computing the new candidate state.

Fewer parameters than LSTM, trains faster, and performs similarly on many tasks — a reasonable default when you don't have a specific reason to need LSTM's extra expressiveness.

✅ **Before Phase 5:** you should be able to explain in one sentence why an LSTM remembers longer than a plain RNN (hint: the cell state's conveyor belt avoids the repeated multiplication that causes vanishing gradients).

> 🇧🇩 **সহজ বাংলায়:** GRU হলো LSTM-এর হালকা version — তিন gate-এর বদলে দুই gate: update gate (পুরনো স্মৃতি কতটা রাখব বনাম বদলাব) আর reset gate (নতুন হিসাবের সময় পুরনোটা কতটা ভুলব)। parameter কম, train দ্রুত, আর অনেক কাজে ফলাফল প্রায় সমান — বিশেষ কারণ না থাকলে GRU দিয়ে শুরু করাই যায়। Phase 5-এ যাওয়ার আগে এক লাইনে বলতে শেখো: LSTM কেন plain RNN-এর চেয়ে বেশি মনে রাখে।
