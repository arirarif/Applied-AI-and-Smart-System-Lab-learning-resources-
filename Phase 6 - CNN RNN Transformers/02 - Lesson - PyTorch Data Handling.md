# 02 — Lesson: PyTorch Data Handling — Dataset, DataLoader &amp; Transforms

The outline item nothing else covers: how data actually FLOWS into a PyTorch training loop. Every project from MNIST to Bangla BERT uses this machinery — understanding it turns "mysterious boilerplate" into three simple ideas.

🇧🇩 **সহজ বাংলায়:** ডেটা কীভাবে training loop-এ ঢোকে — তিনটা সহজ ধারণা: Dataset (কোথায় ডেটা), DataLoader (ব্যাচে ভাগ), Transform (প্রস্তুতি)।

---

## 1. Dataset — "how to get ONE example"
A PyTorch `Dataset` answers exactly two questions: *how many examples are there?* (`__len__`) and *give me example number i* (`__getitem__`):
```python
from torch.utils.data import Dataset

class SurveyDataset(Dataset):
    def __init__(self, dataframe):                 # e.g. your cleaned Pandas df (Phase 2!)
        self.X = dataframe[["q1","q2","q3"]].values
        self.y = dataframe["label"].values

    def __len__(self):
        return len(self.y)                          # how many examples?

    def __getitem__(self, i):
        return (torch.tensor(self.X[i], dtype=torch.float32),
                torch.tensor(self.y[i], dtype=torch.long))   # one (features, label) pair
```
Built-in datasets (`torchvision.datasets.MNIST` etc.) are just pre-written versions of this same class — nothing magical.

> 🇧🇩 **সহজ বাংলায়:** Dataset হলো একটা সহজ চুক্তি — ক্লাসটাকে শুধু দুটো প্রশ্নের উত্তর জানতে হবে: মোট কয়টা example আছে (`__len__`) আর "i নম্বর example-টা দাও" (`__getitem__`)। ধরো একটা দোকানের খাতা — কত এন্ট্রি আছে জানা যায়, আর যেকোনো নম্বর বললে সেই এন্ট্রিটা বের করে দেওয়া যায়। MNIST-এর মতো built-in dataset-ও ভেতরে এই একই দুই method — কোনো জাদু নেই।

## 2. DataLoader — "batch, shuffle, and feed"
Wrapping a Dataset in a `DataLoader` handles batching, shuffling, and (optionally) parallel loading:
```python
from torch.utils.data import DataLoader

loader = DataLoader(dataset, batch_size=64, shuffle=True)

for X_batch, y_batch in loader:      # each iteration = ONE batch of 64
    pred = model(X_batch)
    loss = loss_fn(pred, y_batch)
    ...                               # the training pipeline from the DL folder's Lesson 04
```
- **`batch_size`** — mini-batching from Phase 0's Gradient Descent lesson, made real: each optimizer step uses one batch, not the whole dataset
- **`shuffle=True`** — reshuffle every epoch so the model never sees examples in a fixed order (order patterns are fake signal). Shuffle TRAIN data; never bother for test data
- **`num_workers`** — parallel data loading in background processes; matters for images (disk reads are slow), irrelevant for small tabular data

> 🇧🇩 **সহজ বাংলায়:** DataLoader হলো সাপ্লাই ভ্যান — Dataset থেকে ৬৪টা করে example তুলে (batch), প্রতি epoch-এ নেড়েচেড়ে (shuffle), training loop-এর দরজায় পৌঁছে দেয়। খেয়াল করো: shuffle শুধু train ডেটায় — ডেটা যে ক্রমে সাজানো সেটা একটা ভুয়া প্যাটার্ন, মডেল যেন ওটা শিখে না ফেলে। আর num_workers ছবির বেলায় কাজে লাগে, ছোট tabular ডেটায় দরকারই নেই।

## 3. Transforms — per-example preparation (and augmentation)
For images, `torchvision.transforms` chains preparation steps that run on EACH example as it's loaded:
```python
from torchvision import transforms

train_tf = transforms.Compose([
    transforms.RandomHorizontalFlip(),          # AUGMENTATION — training only!
    transforms.RandomRotation(10),
    transforms.ToTensor(),                       # PIL image → tensor, scales to 0-1
    transforms.Normalize((0.5,), (0.5,)),        # center around 0
])

test_tf = transforms.Compose([                   # NO augmentation at test time
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,)),
])
```
⚠️ **The rule that trips everyone:** augmentation belongs in the TRAINING transform only. Augmenting test data corrupts your evaluation — you'd be scoring the model on randomly flipped versions of the test set. Two separate transform pipelines, always.

> 🇧🇩 **সহজ বাংলায়:** Transform প্রতিটা example লোড হওয়ার সময় প্রস্তুত করে দেয় — tensor বানানো, normalize করা, আর ট্রেনিংয়ে augmentation (উল্টানো/ঘোরানো) দিয়ে ডেটা "বাড়ানো"। সবচেয়ে বড় নিয়মটা মনে রাখো: augmentation শুধু train pipeline-এ — টেস্টের ছবি এলোমেলো উল্টে দিলে পরীক্ষাটাই নষ্ট, যেন প্রশ্নপত্র ছিঁড়ে-জোড়া দিয়ে ছাত্রের মেধা মাপছ। তাই সবসময় দুটো আলাদা transform pipeline।

## 4. The full picture — how the three pieces snap together
```
Dataset  ("give me example i")
   ↓ wrapped by
DataLoader  (batches of 64, shuffled, loaded in parallel)
   ↓ feeds
Training loop  (forward → loss → backward → step, per batch)
   ↑ each example passed through
Transforms  (augment [train only] → tensorize → normalize)
```
One epoch = the DataLoader walking the whole Dataset once, batch by batch. Ten epochs = ten shuffled passes.

> 🇧🇩 **সহজ বাংলায়:** পুরো চেইনটা একসাথে দেখো — Dataset বলে "এই নাও example", Transform সেটাকে প্রস্তুত করে, DataLoader ব্যাচ বানিয়ে training loop-এ পাঠায়। DataLoader পুরো Dataset একবার ঘুরে এলে সেটাই এক epoch — ১০ epoch মানে ১০ বার shuffle-করা পুরো পাস।

## 5. Train/validation/test split — where it happens
```python
from torch.utils.data import random_split
train_ds, val_ds = random_split(full_dataset, [0.8, 0.2])
train_loader = DataLoader(train_ds, batch_size=64, shuffle=True)
val_loader   = DataLoader(val_ds, batch_size=64)          # no shuffle needed
```
Same discipline as Phase 3's `train_test_split` — the model NEVER trains on validation/test examples, and augmentation never touches them.

> 🇧🇩 **সহজ বাংলায়:** `random_split` দিয়ে ডেটা ৮০/২০ ভাগ করো — মডেল কখনোই validation/test ডেটা দেখে ট্রেইন হবে না, এটা Phase 3-এর সেই পুরনো শৃঙ্খলাই। মনে রাখো: validation loader-এ shuffle লাগে না, আর augmentation-ও সেখানে কখনো যাবে না।

---

## 🎓 Recap
- `Dataset` = "how to get one example" (`__len__` + `__getitem__`); built-ins are just pre-written versions
- `DataLoader` = batching + shuffling + parallel loading; one epoch = one full pass
- Transforms prepare each example; augmentation goes in the TRAIN pipeline only — never test
- `random_split` + separate loaders keep the train/val/test discipline from Phase 3 intact

✅ **Before/alongside the projects:** write a custom `Dataset` around any small DataFrame of your own (5 rows is fine), wrap it in a `DataLoader` with `batch_size=2`, and print the batches to see the machinery work.

> 🇧🇩 **সহজ বাংলায়:** তিনটা শব্দ মনে রাখো — Dataset (একটা example দাও), DataLoader (ব্যাচে ভাগ করে খাওয়াও), Transform (প্রস্তুত করো, augmentation শুধু train-এ)। আর ছোট homework-টা সত্যিই করো — ৫ সারির DataFrame দিয়ে নিজের Dataset লিখে batch print করলেই পুরো যন্ত্রটা চোখের সামনে পরিষ্কার হয়ে যাবে।
