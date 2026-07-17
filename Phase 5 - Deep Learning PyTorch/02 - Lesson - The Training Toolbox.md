# 02 — Lesson: The Training Toolbox — Optimizers, Regularization &amp; Stability, In Depth

The DL folder's Lesson 04 introduced these as a summary table. This lesson is the deep version: HOW each technique actually works, with the update math written out — because when training misbehaves (and it will), you debug by understanding the mechanism, not by cargo-culting settings.

🇧🇩 **সহজ বাংলায়:** DL ফোল্ডারে এগুলো ছিল সারণি আকারে — এখানে প্রতিটার ভেতরের হিসাব। ট্রেনিং বিগড়ে গেলে (যাবেই) সেটিং মুখস্থ নয়, মেকানিজম বুঝে ঠিক করতে হয়।

---

## 1. Optimizers — the update rules, written out

### SGD (the baseline, from Phase 0)
```
w = w − lr · g          (g = the gradient for this weight)
```

### Momentum — adding memory
Keep a running "velocity" that accumulates past gradients; update with the velocity, not the raw gradient:
```
v = β·v + g             (β ≈ 0.9 — how much history to keep)
w = w − lr · v
```
**Worked example** (lr=0.1, β=0.9, starting v=0, gradients arriving: 1.0, 1.0, 1.0):
```
Step 1: v = 0.9(0) + 1.0 = 1.0      → update = 0.1 × 1.0  = 0.100
Step 2: v = 0.9(1.0) + 1.0 = 1.9    → update = 0.1 × 1.9  = 0.190
Step 3: v = 0.9(1.9) + 1.0 = 2.71   → update = 0.1 × 2.71 = 0.271
```
Consistent gradients → the updates GROW (the ball picks up speed downhill). If gradients flip sign, the velocity partially cancels — smoothing out zig-zags. That's the whole trick.

### AdaGrad — a personal learning rate per weight
Divide each weight's update by the square root of its ACCUMULATED squared gradients:
```
G = G + g²
w = w − lr · g / (√G + ε)
```
Weights with a history of big gradients get smaller steps; rarely-updated weights keep bigger steps. **Known flaw:** G only ever grows, so the effective learning rate eventually shrinks toward zero — training stalls.

### RMSProp — AdaGrad, fixed
Same idea, but use a DECAYING average of squared gradients instead of a forever-growing sum:
```
G = β·G + (1−β)·g²       (recent gradients matter most; old ones fade)
w = w − lr · g / (√G + ε)
```

### Adam — Momentum + RMSProp combined
Keeps BOTH a momentum-style average of gradients (m) and an RMSProp-style average of squared gradients (G), plus a bias-correction for early steps:
```
m = β1·m + (1−β1)·g          (direction memory, β1≈0.9)
G = β2·G + (1−β2)·g²         (per-weight scaling, β2≈0.999)
w = w − lr · m̂ / (√Ĝ + ε)    (m̂, Ĝ = bias-corrected versions)
```
**Why it's the default:** direction smoothing AND per-weight adaptive step sizes, with almost no tuning needed. Start every project with `Adam(lr=0.001)`; only deviate with a reason.

> 🇧🇩 **সহজ বাংলায়:** Optimizer মানে — প্রতি step-এ weight কতটুকু আর কোন দিকে বদলাবে, সেই নিয়ম। SGD সোজাসুজি gradient ধরে হাঁটে; Momentum আগের গতি মনে রাখে — ঢাল বেয়ে নামা বলের মতো, একই দিকে gradient এলে speed জমে; AdaGrad প্রতিটা weight-কে নিজস্ব learning rate দেয় কিন্তু G শুধু বাড়ে বলে একসময় থেমে যায়; RMSProp পুরনো gradient আস্তে আস্তে ভুলে গিয়ে সেটা ঠিক করে; আর Adam দুই সুবিধাই একসাথে নেয়। তাই নিয়ম একটাই — শুরু করো `Adam(lr=0.001)` দিয়ে, কারণ থাকলে তবেই বদলাও।

## 2. Regularization — fighting overfitting at the loss function

### L2 (weight decay) — penalize BIG weights
```
Loss_total = Loss_data + λ · Σ(w²)
```
Large weights now COST something, so the optimizer prefers many small weights over a few huge ones — smoother functions that generalize better. λ controls the strength (typical: 1e-4 to 1e-2).

### L1 — penalize weights toward exactly zero
```
Loss_total = Loss_data + λ · Σ|w|
```
The absolute value pushes small weights all the way to ZERO (L2 only shrinks them) — effectively deleting useless connections. Use when you suspect many features are irrelevant.

### Dropout — random sabotage during training
Each training step, randomly zero out a fraction (e.g., p=0.5) of neurons. The network can't rely on any single neuron existing, so it's forced to learn REDUNDANT, robust features:
```python
nn.Dropout(p=0.5)    # active during training; automatically disabled during evaluation
```
⚠️ **The classic bug:** forgetting `model.eval()` before testing — dropout stays on and your test accuracy looks mysteriously bad. `model.train()` / `model.eval()` toggle this.

> 🇧🇩 **সহজ বাংলায়:** Overfitting মানে মডেল মুখস্থ করে ফেলেছে — যে ছাত্র শুধু গাইড বইয়ের প্রশ্ন মুখস্থ করে, SSC-তে নতুন প্রশ্ন এলেই আটকে যায়। L2 বড় weight-গুলোকে জরিমানা করে ছোট রাখে, L1 অকাজের weight-গুলোকে একদম শূন্য করে দেয়, আর Dropout ট্রেনিংয়ের সময় ইচ্ছা করে কিছু neuron বন্ধ রাখে — যাতে network কোনো একটা neuron-এর উপর ভরসা করে বসে না থাকে। আর ক্লাসিক ভুলটা মনে রাখো: টেস্টের আগে `model.eval()` না দিলে dropout চালু থেকে যায়, ফলাফল রহস্যজনকভাবে খারাপ দেখায়।

## 3. Stability — batch norm and initialization

### Batch Normalization
After a layer, re-normalize its outputs across the batch (subtract batch mean, divide by batch std), then let the network re-scale via two learned parameters (γ, β):
```
x̂ = (x − μ_batch) / σ_batch
out = γ·x̂ + β
```
**Effect:** each layer receives inputs in a stable range regardless of what earlier layers are doing — training tolerates higher learning rates, converges faster, and is less sensitive to initialization. Standard placement: after the linear/conv layer, before (or after — both used) the activation.

### Weight Initialization
Why not zeros? If every weight starts identical, every neuron in a layer computes the SAME output and receives the SAME gradient — they never differentiate (the "symmetry problem"). Why not just any random numbers? Too large → activations saturate/explode; too small → signals vanish layer by layer.

The fix: scale the random init to the layer's size. **Xavier/Glorot** (for tanh/sigmoid) and **Kaiming/He** (for ReLU — PyTorch's default for `nn.Linear`) both choose the variance so signal strength stays roughly constant flowing through layers. Practical takeaway: PyTorch's defaults are already sensible — know WHY they exist, don't hand-roll your own.

> 🇧🇩 **সহজ বাংলায়:** Batch Normalization প্রতিটা লেয়ারের output-কে একটা স্থির মাপে এনে দেয় — ফলে পরের লেয়ার সবসময় "চেনা রেঞ্জের" input পায়, ট্রেনিং দ্রুত আর স্থির হয়। আর weight initialization-এ সব শূন্য দিলে প্রতিটা neuron হুবহু একই জিনিস শেখে (symmetry problem); খুব বড় random দিলে signal ফেটে যায়, খুব ছোট দিলে লেয়ার পেরোতে পেরোতে মিলিয়ে যায়। ভালো খবর: PyTorch-এর default (Kaiming) already ঠিকঠাক — কেন আছে সেটা বোঝো, নিজে বানাতে যেও না।

## 4. Debugging cheat-sheet — symptom → likely fix
| Symptom | First things to try |
|---|---|
| Loss is NaN / exploding | Lower the learning rate; check for exploding gradients (clip); check data for bad values |
| Loss flat from the start | Learning rate too low, OR labels/data wired wrong (check a single batch by hand) |
| Train great, test bad | Overfitting → dropout, L2, more data/augmentation, smaller model |
| Loss oscillates wildly | Learning rate too high; try Adam if on SGD; batch too small |
| Test accuracy mysteriously awful | Forgot `model.eval()` (dropout/batch-norm still in training mode) |

> 🇧🇩 **সহজ বাংলায়:** এই টেবিলটা ডাক্তারের চেম্বারের মতো — উপসর্গ দেখে ওষুধ। Loss NaN হলে আগে learning rate কমাও; loss একদম নড়ে না মানে হয় lr খুব ছোট, নয়তো ডেটা/label ভুলভাবে জোড়া লেগেছে (এক batch হাতে চেক করো); train ভালো কিন্তু test খারাপ মানে overfitting; আর test accuracy হঠাৎ রহস্যজনক খারাপ হলে ৯০% সময় তুমি `model.eval()` ভুলে গেছ। টেবিলটা হাতের কাছে রাখো — লাগবেই।

---

## 🎓 Recap
- Momentum smooths direction; RMSProp adapts per-weight step size; Adam does both — the default
- L2 shrinks weights, L1 zeroes them, dropout forces redundancy — all fight overfitting differently
- Batch norm stabilizes each layer's input range; proper init prevents symmetry and vanishing/exploding signals
- Debug by symptom: NaN → lr/clipping · flat → lr/data wiring · train-test gap → regularization

✅ **Before/alongside the projects:** run the momentum worked example two more steps by hand, and deliberately trigger the `model.eval()` bug once in a notebook so you recognize it forever.

> 🇧🇩 **সহজ বাংলায়:** এক লাইনে মনে রাখো — Adam হলো default optimizer, overfitting ঠেকাতে L2/L1/dropout, ট্রেনিং স্থির রাখতে batch norm আর ঠিকঠাক init, আর সমস্যা হলে উপসর্গ ধরে টেবিল দেখে ঠিক করো। আর উপরের কাজ দুটো সত্যিই করো — momentum-এর হিসাবটা হাতে করলে আর `model.eval()` bug-টা একবার ইচ্ছা করে বাধালে এগুলো আর কোনোদিন ভুলবে না।
