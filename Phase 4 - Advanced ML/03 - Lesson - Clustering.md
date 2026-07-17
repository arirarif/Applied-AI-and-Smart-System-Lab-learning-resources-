# 03 — Lesson: Clustering — K-Means, Hierarchical &amp; DBSCAN

Everything so far (Phase 3 + this phase's Lessons 1-2) was **supervised** — you had labeled answers (`Survived`, `Spam`) to learn from. Clustering is **unsupervised** — there are NO labels; the algorithm finds groups in the data by itself.

🇧🇩 **সহজ বাংলায়:** এতদিন লেবেল (উত্তর) দেখে শেখানো হয়েছে (supervised)। Clustering-এ কোনো লেবেল নেই — অ্যালগরিদম নিজেই দল খুঁজে বের করে (unsupervised)।

---

## 1. K-Means — group by nearest center
**Algorithm:** pick `k` starting center points ("centroids"), assign every data point to its NEAREST centroid, recompute each centroid as the average of its assigned points, repeat until nothing changes.

**Worked example** — 1D data `[1, 2, 4, 5]`, `k=2`, starting centroids `c1=1, c2=5`:
```
ITERATION 1 — assign each point to nearest centroid:
  1 → |1-1|=0, |1-5|=4 → assign to c1
  2 → |2-1|=1, |2-5|=3 → assign to c1
  4 → |4-1|=3, |4-5|=1 → assign to c2
  5 → |5-1|=4, |5-5|=0 → assign to c2

  Cluster 1 = {1, 2}, Cluster 2 = {4, 5}
  New centroids: c1 = (1+2)/2 = 1.5,  c2 = (4+5)/2 = 4.5

ITERATION 2 — reassign with new centroids:
  1 → dist to 1.5=0.5, to 4.5=3.5 → c1
  2 → dist to 1.5=0.5, to 4.5=2.5 → c1
  4 → dist to 1.5=2.5, to 4.5=0.5 → c2
  5 → dist to 1.5=3.5, to 4.5=0.5 → c2

  Same assignment as before → CONVERGED. Final centroids: 1.5 and 4.5.
```
🔑 **Choosing k:** you must decide `k` beforehand — unlike supervised learning, there's no "correct answer" to check against. The **elbow method** helps: plot total within-cluster distance for several `k` values, and pick the `k` where the improvement sharply "elbows" and flattens out.

> 🇧🇩 **সহজ বাংলায়:** ধরো মেলার মাঠে দুইজন মাইকওয়ালা দুই জায়গায় দাঁড়াল (এরাই centroid) — প্রত্যেক মানুষ তার কাছের মাইকওয়ালার দিকে গেল, তারপর মাইকওয়ালা তার ভিড়ের ঠিক মাঝখানে সরে দাঁড়াল। এভাবে বারবার চলে, যতক্ষণ না আর কেউ দল বদলায় — এটাই K-Means। আর কয়টা দল (k) বানাবে তা আগে থেকেই ঠিক করতে হয়; elbow method সেই k বাছতে সাহায্য করে — যেখানে উন্নতি হঠাৎ থেমে যায়, সেই k-ই নাও।

## 2. Hierarchical clustering — building a family tree of groups
Instead of picking `k` upfront, **agglomerative hierarchical clustering** starts with every point as its OWN cluster, then repeatedly merges the two CLOSEST clusters, one merge at a time, until everything is one big cluster. The result is a **dendrogram** — a tree diagram showing every merge:
```
      ┌───────────────┐
   ┌──┤               │
 ┌─┤  └── 4,5          ├── everything
 │ └───────────────────┘
 1  2
```
You then decide `k` AFTER the fact, by "cutting" the dendrogram at whatever height gives the number of groups you want — a big advantage over K-Means when you're not sure how many clusters actually exist.

> 🇧🇩 **সহজ বাংলায়:** এখানে শুরুতে প্রত্যেক point একা একা একটা দল — তারপর সবচেয়ে কাছের দুই দল মিশে যায়, বারবার, যতক্ষণ না সবাই এক দলে চলে আসে। পুরো মেশার ইতিহাসটা একটা গাছের ছবিতে (dendrogram) আঁকা থাকে — অনেকটা পারিবারিক বংশলতিকার মতো। বড় সুবিধা: k আগে ঠিক করতে হয় না — গাছটা পরে যেখানে খুশি কেটে যত খুশি দল নিতে পারো।

## 3. DBSCAN — clusters by density, no k required
**DBSCAN** (Density-Based Spatial Clustering) doesn't need `k` at all — it groups points that are densely packed together and marks isolated points as **noise/outliers**.
- **Core point** — has at least `min_samples` other points within distance `eps`
- **Border point** — within `eps` of a core point, but doesn't have enough neighbors itself
- **Noise point** — neither — doesn't belong to any cluster

🔑 **Why this matters:** DBSCAN automatically finds ODD-SHAPED clusters (K-Means assumes roughly round/blob-shaped groups) and explicitly flags outliers instead of forcing every point into a cluster — genuinely useful for fraud/anomaly detection, where the "noise" points ARE the interesting ones.

> 🇧🇩 **সহজ বাংলায়:** DBSCAN দল বানায় ঘনত্ব দেখে — যেখানে point-রা গায়ে গায়ে লেগে আছে, সেটা একটা cluster; আর যারা একা একা দূরে পড়ে আছে, তাদের সরাসরি noise/outlier বলে দেয়। এতে k বলে দিতে হয় না, আর আঁকাবাঁকা যেকোনো আকৃতির cluster-ও ধরা পড়ে (K-Means শুধু গোল-গোল দল ধরে)। Fraud detection-এ এটা দারুণ কাজের — কারণ ওই একা-পড়ে-থাকা "noise" লেনদেনগুলোই তো আসল সন্দেহভাজন!

## 4. Validation &amp; visualization — did the clustering actually work?
Since there are no labels to check accuracy against, clustering uses different validation tools:
```python
from sklearn.metrics import silhouette_score
score = silhouette_score(X, labels)   # -1 to +1: how well-separated are the clusters?
```
**Silhouette score** compares how close each point is to its OWN cluster vs. the NEAREST other cluster — closer to +1 means tight, well-separated clusters; near 0 means clusters overlap; negative means points are probably in the wrong cluster.

**Visualization:** for 2D data, a scatter plot colored by cluster label (Matplotlib, Phase 2) is the standard first check — does the coloring visually match distinct groups, or does it look arbitrary?

> 🇧🇩 **সহজ বাংলায়:** লেবেল নেই, তাই accuracy মাপার উপায়ও নেই — তখন silhouette score দেখো: প্রতিটা point নিজের cluster-এর কতটা কাছে আর পাশের cluster থেকে কতটা দূরে। +1-এর কাছাকাছি মানে দলগুলো টাইট আর সুন্দর আলাদা, 0 মানে দলে দলে জড়াজড়ি, আর negative মানে point-টা সম্ভবত ভুল দলে পড়েছে। সাথে একটা scatter plot এঁকে নিজের চোখে দেখাও সবসময় জরুরি।

---

## 🎓 Recap
- Clustering is unsupervised — no labels, the algorithm finds groups itself
- K-Means: pick k, assign to nearest centroid, recompute centroids, repeat until stable — the elbow method helps choose k
- Hierarchical clustering builds a full dendrogram; you choose k afterward by cutting at a chosen height
- DBSCAN groups by density, needs no k, and explicitly flags outliers — useful for fraud/anomaly detection
- Silhouette score validates cluster quality when there are no ground-truth labels to check against

✅ **Before the projects:** run K-Means (k=2 or 3) on a small 2D dataset of your own, plot it colored by cluster, and compute its silhouette score.

> 🇧🇩 **সহজ বাংলায়:** সারকথা: লেবেল ছাড়া দল খোঁজাই clustering। K-Means-এ k আগে লাগে, hierarchical-এ গাছ (dendrogram) বানিয়ে পরে কাটো, DBSCAN-এ k লাগেই না আর outlier ফ্রি-তে পাও — আর silhouette score বলে দেয় দলভাগ কেমন হলো। প্রজেক্টে যাওয়ার আগে ছোট একটা ডেটায় নিজে K-Means চালিয়ে দেখো — হাতে করলেই পুরোটা পরিষ্কার হয়ে যাবে।
