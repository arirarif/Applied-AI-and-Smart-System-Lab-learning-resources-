# 01 — Project: One Vision + One NLP Model, Fine-Tuned

The outline lists four candidate projects — Skin Lesion Classification, Tweet Sentiment, Text Generation, Hate Speech with Bangla BERT 🇧🇩. **The requirement is ONE vision project + ONE NLP project, both using fine-tuning** (adapting a pre-trained model, not training from scratch) — that's the realistic industry/research skill, per the DL folder's Lessons 05 and 07.

🇧🇩 **এক কথায়:** চারটার মধ্যে অন্তত একটা ছবির (vision) আর একটা ভাষার (NLP) প্রজেক্ট — দুটোই fine-tuning দিয়ে, শূন্য থেকে ট্রেইন করে নয়।

---

## Vision track — pick one

### Option A: Skin Lesion Classification (recommended)
- **Data:** Kaggle "HAM10000" — 10,000 dermatoscope images across 7 lesion categories
- **Approach:** transfer learning (DL folder Lesson 05): load a pre-trained **ResNet18** via `torchvision.models`, replace the final layer with a 7-class output, fine-tune on HAM10000 with data augmentation (flips/rotations — skin lesions have no "correct" orientation, making augmentation especially safe here)
- **Reality check to include:** class imbalance is severe (most images are benign nevi) — report per-class recall, not just overall accuracy; a model that misses melanoma while acing the majority class is worse than useless, and saying so in the README shows real understanding

✅ **Done-when:** fine-tuned model evaluated with per-class metrics + a confusion matrix, on GitHub.

> 🇧🇩 **সহজ বাংলায়:** Fine-tuning মানে — কেউ আগেই লাখ লাখ ছবিতে ট্রেইন করা ResNet18 বানিয়ে রেখেছে, তুমি শুধু শেষ লেয়ারটা বদলে ৭-ক্লাস output বসিয়ে নিজের স্কিন ডেটায় অল্প ট্রেইন করবে — অভিজ্ঞ রাঁধুনিকে নতুন একটা রেসিপি শেখানোর মতো, শূন্য থেকে রান্না শেখানো নয়। আর খেয়াল করো: বেশিরভাগ ছবি benign, তাই per-class recall দেখো — melanoma মিস করা মডেল overall accuracy ভালো দেখালেও আসলে বিপজ্জনক, আর সেটা README-তে লিখলেই বোঝা যায় তুমি সত্যি বুঝেছ।

## NLP track — pick one

### Option B: Hate Speech Detection with Bangla BERT 🇧🇩 (recommended — it's YOUR language)
- **Model:** `sagorsarker/bangla-bert-base` on Hugging Face — a Bangladeshi model, for a Bangladeshi researcher
- **Data:** search Hugging Face Datasets or Kaggle for "Bengali hate speech" (public datasets exist)
- **Approach:** Hugging Face course ch. 1–3 pattern — `AutoTokenizer` + `AutoModelForSequenceClassification`, fine-tune with the `Trainer` API on the labeled dataset
- **Why this one:** a fine-tuned Bangla-language model is a genuinely distinctive portfolio piece — very few applicants to Canadian Master's programs will have one, and it connects to real harm-reduction work in your own language community

> 🇧🇩 **সহজ বাংলায়:** এটা সবচেয়ে দারুণ অপশন, কারণ এটা তোমার নিজের ভাষা! Bangla BERT already বাংলা "বোঝে" — তুমি Hugging Face-এর AutoTokenizer + Trainer API দিয়ে ওকে শুধু hate speech চেনা শেখাবে। এমন প্রজেক্ট portfolio-তে খুব কম মানুষের থাকে — এটাই তোমাকে ভিড়ের মধ্যে আলাদা করে চেনাবে।

### Option C: Tweet Sentiment Analysis (simpler fallback)
- Standard English sentiment fine-tune on any Kaggle tweet-sentiment dataset with `distilbert-base-uncased` — smaller, faster, well-documented everywhere. A fine first NLP fine-tune if the Bangla datasets prove hard to work with; you can always come back for Option B.

> 🇧🇩 **সহজ বাংলায়:** বাংলা ডেটাসেট নিয়ে ঝামেলায় পড়লে এটা সহজ বিকল্প — distilbert ছোট, দ্রুত, আর টিউটোরিয়াল সব জায়গায় পাবে। এটা দিয়ে হাত পাকিয়ে পরে Option B-তে ফিরে যেতে পারো।

### Option D: Text Generation (stretch, optional)
- Fine-tune a small GPT-2 via Hugging Face on any text corpus you like — fun, but generation quality is hard to evaluate rigorously; treat as a bonus after B or C, not a substitute.

> 🇧🇩 **সহজ বাংলায়:** টেক্সট generate করা মজার, কিন্তু "কতটা ভালো হলো" সেটা মাপা কঠিন — তাই এটা মূল কাজ (B বা C) শেষ করার পরের বোনাস, বিকল্প নয়।

✅ **Done-when (NLP track):** fine-tuned model with accuracy/F1 on a held-out test set + 5 example predictions shown (including at least one error), on GitHub.

---

## 📌 Done-when checklist
- [ ] One vision project: fine-tuned, per-class metrics + confusion matrix
- [ ] One NLP project: fine-tuned, accuracy/F1 + example predictions with at least one failure shown
- [ ] Both READMEs state: base model used, what was replaced/frozen, final metrics, one limitation
- [ ] Colab notebooks linked or committed (fine-tuning needs the free GPU — Colab, not your laptop)

🇧🇩 **সহজে:** প্রতিটা README-তে লিখুন — কোন pre-trained মডেল, কী বদলেছেন, ফলাফল কত, আর একটা সৎ সীমাবদ্ধতা। ট্রেনিং Colab-এর ফ্রি GPU-তে করুন।
