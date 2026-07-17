# 04 — Lesson: Backpropagation & PyTorch (Phase 2)

## The idea in one sentence
**Backpropagation = blame assignment.** After a forward pass gives a (wrong) prediction, backprop works BACKWARD from the loss to figure out exactly how much each individual weight contributed to that error — using the chain rule from calculus — so gradient descent knows which direction to nudge each weight.

🇧🇩 **সহজ বাংলায়:** ভুল উত্তর এলে, backprop পেছন দিকে হেঁটে বলে দেয় — কোন weight-টা কতটা দোষী। তারপর সেই weight-কে ঠিক দিকে একটু ঠেলে দেওয়া হয় (gradient descent)।

## Gradient descent — the update rule
```
new_weight = old_weight − learning_rate × (dLoss/dWeight)
```
Picture a ball rolling downhill on the loss "landscape" — the gradient tells you the slope's direction, and you take a small step (`learning_rate`) opposite to it, always heading toward lower loss.

> 🇧🇩 **সহজ বাংলায়:** নিয়মটা এক লাইনের — নতুন weight = পুরনো weight − learning_rate × gradient। ধরো তুমি কুয়াশার মধ্যে পাহাড় থেকে নামছ: পায়ের নিচের ঢাল (gradient) যেদিকে নামছে, সেদিকে ছোট ছোট পা ফেলছ। learning_rate হলো সেই পায়ের মাপ — বেশি বড় পা ফেললে উপত্যকা পার হয়ে ওপাশে উঠে যাবে, বেশি ছোট হলে নামতে সারাদিন লাগবে।

## Fully worked example — one input, one hidden neuron, one output neuron
Network: `x → [w1, sigmoid] → h → [w2, sigmoid] → ŷ`, true label `y=1`, MSE loss `L = ½(ŷ−y)²`.

**Setup:** `x=1.0, w1=0.5 (b1=0), w2=0.8 (b2=0)`, learning rate `= 0.1`.

**Forward pass:**
```
z1 = w1·x = 0.5          h = sigmoid(0.5)        ≈ 0.6225
z2 = w2·h = 0.8×0.6225 = 0.498    ŷ = sigmoid(0.498) ≈ 0.6220
L  = ½(0.6220 − 1)² ≈ 0.0714
```

**Backward pass** (chain rule, step by step):
```
dL/dŷ   = (ŷ − y)                = 0.6220 − 1     = −0.3780
dŷ/dz2  = ŷ(1−ŷ)  [sigmoid' ]    = 0.6220×0.3780  ≈  0.2351
dz2/dw2 = h                       = 0.6225

dL/dw2  = (dL/dŷ)(dŷ/dz2)(dz2/dw2) = (−0.3780)(0.2351)(0.6225) ≈ −0.0553

dz2/dh  = w2 = 0.8
dL/dh   = (dL/dŷ)(dŷ/dz2)(dz2/dh)  = (−0.3780)(0.2351)(0.8)    ≈ −0.0711

dh/dz1  = h(1−h) = 0.6225×0.3775 ≈ 0.2350
dz1/dw1 = x = 1.0
dL/dw1  = (dL/dh)(dh/dz1)(dz1/dw1) ≈ (−0.0711)(0.2350)(1.0)    ≈ −0.0167
```

**Update:**
```
w2_new = 0.8 − 0.1×(−0.0553) = 0.8055
w1_new = 0.5 − 0.1×(−0.0167) = 0.5017
```
Both weights increased slightly — makes sense: the prediction (0.622) was too LOW compared to the target (1), so backprop nudges both weights in the direction that would push the output higher next time. **Do this exact calculation yourself with different numbers before trusting PyTorch to do it for you.** Build a ~100-line version of this in plain Python (Karpathy's "micrograd" — pinned in file 02) — it's the single best way to make this feel like arithmetic, not magic.

> 🇧🇩 **সহজ বাংলায়:** ভয় পেয়ো না — এখানে যা হচ্ছে তা শুধুই chain rule: ভুলটা (loss) থেকে পেছন দিকে হেঁটে ছোট ছোট ভগ্নাংশ গুণ করে প্রতিটা weight-এর "দোষের ভাগ" (dL/dw) বের করা। খেয়াল করো, দুটো gradient-ই negative এসেছে, তাই update-এর পর দুটো weight-ই একটু বেড়েছে — কারণ prediction (0.622) target (1)-এর চেয়ে কম ছিল, network output বাড়াতে চায়। নিজের সংখ্যা দিয়ে পুরো হিসাবটা একবার নিজে করো — তারপরই কেবল PyTorch-কে বিশ্বাস করবে।

## PyTorch: the same thing, automated
```python
import torch

w1 = torch.tensor(0.5, requires_grad=True)
w2 = torch.tensor(0.8, requires_grad=True)
x, y = torch.tensor(1.0), torch.tensor(1.0)

h    = torch.sigmoid(w1 * x)
yhat = torch.sigmoid(w2 * h)
loss = 0.5 * (yhat - y) ** 2

loss.backward()          # ← this line IS everything you just did by hand
print(w1.grad, w2.grad)  # matches dL/dw1, dL/dw2 above

with torch.no_grad():
    w1 -= 0.1 * w1.grad
    w2 -= 0.1 * w2.grad
```
`requires_grad=True` tells PyTorch to build a **computational graph** as the forward pass runs; `.backward()` walks that graph backward, applying the chain rule automatically — exactly the arithmetic above, just instant and for networks with millions of weights.

**The full training pipeline** (repeat every step): forward pass → compute loss → `loss.backward()` → optimizer step → **zero the gradients** (PyTorch accumulates them by default, so reset before the next pass) → repeat.

> 🇧🇩 **সহজ বাংলায়:** ওপরে যেটা হাতে করলে, `loss.backward()` ঠিক সেটাই করে — এক নিমেষে, লাখ লাখ weight-এর জন্য। `requires_grad=True` মানে PyTorch-কে বলা: "হিসাবের খাতা রেখো" (computational graph), আর `.backward()` মানে সেই খাতা ধরে পেছনে হেঁটে সব gradient বের করা। Training loop-এর মন্ত্রটা মুখস্থ রাখো: forward → loss → backward → optimizer step → gradient zero করা → আবার।

## Optimizers — smarter versions of the update rule
- **SGD (plain gradient descent)** — the update rule above, nothing more.
- **Momentum** — adds a "velocity" term that remembers recent update directions, so the ball doesn't zig-zag and rolls through small bumps instead of getting stuck.
- **RMSProp** — gives each weight its OWN adaptive learning rate, shrinking it for weights whose gradients have been large recently (prevents overshooting).
- **Adam** — combines Momentum + RMSProp; the default choice for almost everything today unless you have a specific reason not to.

> 🇧🇩 **সহজ বাংলায়:** সবগুলোই সেই একই update নিয়মের smart version। Momentum হলো গড়ানো বলের গতি জমিয়ে রাখা — ছোট গর্তে আটকে যায় না; RMSProp প্রতিটা weight-কে তার নিজের মাপের learning rate দেয়; আর Adam এই দুটোকে মিলিয়ে দেয়। কোনটা নেব ভাবলে চোখ বন্ধ করে Adam দিয়ে শুরু করো — আজকাল এটাই সবার default।

## Training problems and how they're fixed
| Problem | What happens | Fix |
|---|---|---|
| **Vanishing gradients** | In deep networks, gradients get multiplied through many layers; if each piece is <1, the product shrinks toward zero — early layers stop learning | ReLU instead of Sigmoid/Tanh, better weight init, batch norm |
| **Exploding gradients** | Same multiplication, but pieces >1 — gradients blow up, weights become NaN | Gradient clipping, careful init |
| **Overfitting** (memorizing training data instead of learning general patterns) | Great training accuracy, poor validation/test accuracy | **L1/L2 regularization** (penalize large weights in the loss), **dropout** (randomly zero out neurons during training so the network can't over-rely on any one path), **weight decay**, **early stopping** (stop training once validation loss stops improving) |
| **Unstable training** | Loss jumps around, doesn't converge | **Batch normalization** (normalize each layer's inputs to stay in a stable range), sensible **weight initialization** (e.g., not starting all weights at zero or the same value) |

✅ **Before Phase 3:** you should be able to explain backprop as "blame assignment" out loud, and your MNIST project (Phase 2's capstone) should be training with a real PyTorch optimizer, not just a forward pass.

> 🇧🇩 **সহজ বাংলায়:** এই table-টা আসলে ডাক্তারের chart — রোগ আর ওষুধ। Gradient ছোট হতে হতে হারিয়ে গেলে vanishing (ওষুধ: ReLU, batch normalization), ফেটে বিশাল হয়ে গেলে exploding (ওষুধ: gradient clipping)। আর overfitting মানে ছাত্র প্রশ্নব্যাংক মুখস্থ করেছে কিন্তু নতুন প্রশ্ন এলেই ফেল — training-এ দারুণ, validation-এ খারাপ; ওষুধ: dropout, L1/L2 regularization, early stopping। নামগুলো এখন চিনে রাখো — প্রয়োগ আসবে project করার সময়।
