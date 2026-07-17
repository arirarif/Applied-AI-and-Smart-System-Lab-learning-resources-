# 05 — Lesson: Activations, Tuning & CNN Foundations (Phase 3)

## Activation functions — picking the right one
| Function | Shape | Problem it has | When it's used |
|---|---|---|---|
| **Sigmoid** | squashes to (0, 1) | Vanishing gradient (very flat at extremes) | Output layer for binary classification |
| **Tanh** | squashes to (−1, 1), zero-centered | Still vanishes at extremes, just less than Sigmoid | Older hidden-layer default |
| **ReLU** `max(0, x)` | 0 for negatives, linear for positives | "Dying ReLU" — a neuron stuck outputting 0 stops learning forever | **Default choice for hidden layers today** |
| **Leaky ReLU** | small negative slope instead of flat 0 | Fixes dying ReLU | Drop-in ReLU replacement when dying neurons are a problem |
| **ELU / SELU** | smooth negative curve instead of a hard cutoff | More compute cost than ReLU | Used when a smoother negative response helps training stability |

🇧🇩 **সহজ বাংলায়:** ReLU-ই আজকাল ডিফল্ট — সহজ, দ্রুত। Sigmoid/Tanh এখন বেশিরভাগ শুধু output layer-এ থাকে।

## Hyperparameter tuning
"Hyperparameters" = settings YOU choose before training (not learned by the network): learning rate, batch size, number of layers/neurons, number of epochs, choice of optimizer. Tune by trying a small grid of values (grid search) or random combinations (random search) and comparing validation performance — never tune by staring at training loss alone.

> 🇧🇩 **সহজ বাংলায়:** hyperparameter হলো রান্নার চুলার আঁচের মতো — network নিজে শেখে না, তুমি আগে থেকে ঠিক করে দাও: learning rate, batch size, কয়টা layer, কোন optimizer। কয়েকটা combination try করে দেখো (grid search বা random search), তবে বিচার করবে validation-এর ফল দিয়ে — শুধু training loss দেখে খুশি হয়ো না, ওটা প্রশ্নব্যাংক-মুখস্থ ছাত্রের নম্বরের মতো ধোঁকা দিতে পারে।

## Why images need a different kind of layer
Feeding raw pixels into an MLP has two problems: (1) a modest 224×224 color image has ~150,000 pixel values — the first layer alone would need millions of weights; (2) an MLP treats every pixel as independent, throwing away the fact that NEARBY pixels are related (an edge is a local pattern, not a global one). **Convolutional layers** fix both: a small filter is reused across the whole image (few parameters) and only looks at local neighborhoods (keeps spatial structure).

> 🇧🇩 **সহজ বাংলায়:** ছবিকে সোজা MLP-তে দিলে দুই বিপদ — পিক্সেল এত বেশি যে প্রথম layer-েই লাখ লাখ weight লাগে, আর MLP জানেই না কোন পিক্সেল কার পাশে বসে আছে। Convolution-এর চালাকি হলো: একটাই ছোট filter পুরো ছবিতে ঘুরিয়ে-ফিরিয়ে ব্যবহার করা — weight অনেক কম লাগে, আর পাশাপাশি পিক্সেলের সম্পর্কটাও (edge, দাগ) ধরা পড়ে।

## The convolution operation — worked example
A **filter** (small grid of numbers, e.g. 3×3) slides over the image; at each position, multiply the filter with the pixels underneath it, element by element, and sum — that sum is one pixel of the output **feature map**.

**4×4 image**, **3×3 filter**, sliding by 1 pixel at a time (stride 1), no padding → output is **2×2**:
```
Image:            Filter:
1 2 3 0            1  0 -1
0 1 2 3            1  0 -1
3 0 1 2            1  0 -1
2 3 0 1
```
**Top-left position** (rows 0-2, cols 0-2):
```
1 2 3        1·1 + 2·0 + 3·(−1)
0 1 2   ×    1·1 + 1·0 + 2·(−1)   = (1+0−3) + (0+0−2) + (3+0−1) = −2−2+2 = −2
3 0 1        1·1 + 0·0 + 1·(−1)
```
Sliding the same filter across all 4 valid positions gives the full output feature map:
```
-2  -2
 2  -2
```
Every value in the filter is a **learned weight** — during training, the network figures out what patterns (edges, textures, later whole shapes) are useful to detect, exactly the way `w1`/`w2` were learned in the previous lesson.

- **Padding** — add a border of zeros around the image so the output doesn't shrink every layer (and edge pixels get looked at as often as center pixels).
- **Stride** — how many pixels the filter jumps each step; stride 2 shrinks the output faster and reduces compute.

> 🇧🇩 **সহজ বাংলায়:** filter হলো ৩×৩ ঘরের একটা ছোট ছাঁকনি — ছবির ওপর বসাও, ঘরে ঘরে গুণ করে সব যোগ করো, এক ঘর সরাও, আবার করো; প্রতিটা যোগফল output feature map-এর এক ঘর। সবচেয়ে বড় কথা: filter-এর সংখ্যাগুলো কেউ হাতে বসায় না — এগুলোও আগের lesson-এর w1/w2-এর মতোই শেখা weight; training-এ network নিজেই ঠিক করে কোন pattern খুঁজবে। আর padding মানে চারপাশে শূন্যের বর্ডার (ছবি ছোট হয়ে যায় না), stride মানে filter-এর লাফের মাপ।

## Pooling — shrinking while keeping the signal
**Max pooling** slides a small window (e.g., 2×2) and keeps only the LARGEST value in each window:
```
1 3 2 0          Max-pool 2×2, stride 2:
4 2 1 1    →      4  2
0 1 3 2           1  3
2 0 1 1
```
This shrinks the feature map (less compute downstream) and makes the network slightly robust to small shifts in the image (a feature detected a pixel or two to the left still gets picked up).

> 🇧🇩 **সহজ বাংলায়:** max pooling হলো প্রতি ২×২ জানালা থেকে শুধু সবচেয়ে বড় সংখ্যাটা রেখে বাকিগুলো ফেলে দেওয়া — ক্লাসের প্রতি বেঞ্চ থেকে শুধু first boy-কে রেখে দেওয়ার মতো। ফল: feature map ছোট হয় (পরের ধাপে কম হিসাব), আর ছবি এক-দুই পিক্সেল সরে গেলেও signal-টা ঠিকই থেকে যায়।

## Typical CNN architecture
```
Input image → [Conv → activation → Pool] → [Conv → activation → Pool] → ... → Flatten → Dense (MLP) → Output
```
Early conv layers learn simple patterns (edges, colors); deeper conv layers combine those into complex shapes (eyes, wheels, text). The final Flatten + Dense layers work exactly like the MLP from Lesson 1 — they take the extracted features and make the final decision.

> 🇧🇩 **সহজ বাংলায়:** পুরো CNN-এর গল্প এক লাইনে — Conv দিয়ে pattern খোঁজো → Pool দিয়ে ছোট করো → আবার Conv-Pool → শেষে Flatten করে Lesson 1-এর সেই চেনা MLP সিদ্ধান্ত নেয়। প্রথম দিকের layer চেনে সরল জিনিস (edge, রং), আর গভীরের layer সেগুলো জোড়া দিয়ে চেনে জটিল আকৃতি (চোখ, চাকা, লেখা)।

## Data augmentation & transfer learning
- **Data augmentation** — artificially multiply your training data by randomly flipping, rotating, cropping, or adjusting the brightness of existing images. Free extra data, and it teaches the network to ignore irrelevant variations.
- **Transfer learning** — instead of training a CNN from scratch (needs huge datasets + compute), start from a model already trained on millions of images (e.g., **ResNet**) and fine-tune only the last few layers on YOUR smaller dataset. This is the realistic, practical approach almost everyone actually uses.

✅ **Before Phase 4:** you should be able to compute one convolution position by hand, AND explain in one sentence why transfer learning beats training a CNN from scratch for a small dataset.

> 🇧🇩 **সহজ বাংলায়:** data augmentation মানে ফ্রি-তে ডেটা বাড়ানো — একই ছবি উল্টে, ঘুরিয়ে, আলো কমিয়ে-বাড়িয়ে নতুন ছবি বানানো; network-ও শেখে কোন পরিবর্তনগুলো আসলে গুরুত্বহীন। আর transfer learning হলো সবচেয়ে বড় shortcut: ResNet-এর মতো model লাখ লাখ ছবি দেখে আগেই শিখে বসে আছে — তুমি শুধু শেষ কয়েকটা layer নিজের ছোট dataset-এ fine-tune করবে। ছোট dataset-এ শূন্য থেকে train করার চেয়ে এটা প্রায় সবসময়ই ভালো — বাস্তবে সবাই এটাই করে।
