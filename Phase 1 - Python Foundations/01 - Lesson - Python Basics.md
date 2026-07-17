# 01 — Lesson: Python Basics (for a web developer)

You already know what variables, loops, and functions ARE — you've written them in JS/PHP for years. This lesson focuses on where **Python's syntax and idioms differ** from what you already know, not on re-teaching programming from zero.

🇧🇩 **সহজ বাংলায়:** আপনি ইতিমধ্যে জানেন variable, loop কী — এই লেসন শুধু দেখাবে Python-এ এগুলো JS/PHP থেকে কোথায় আলাদা।

---

## 1. Variables & the biggest syntax shift: indentation

```python
name = "Ariful"      # no let/var/const, no semicolons
age = 28
is_researcher = True # capital True/False, not lowercase
```
**The big one:** Python uses **indentation** (not `{}`) to define code blocks. Get the spacing wrong and the code breaks or means something different:
```python
if age > 18:
    print("adult")   # this line belongs to the if — indented 4 spaces
print("done")         # this line is OUTSIDE the if — no indent
```

> 🇧🇩 **সহজ বাংলায়:** JS-এ যেমন `{ }` দিয়ে বোঝাও কোন লাইনগুলো একসাথে, Python-এ সেটা বোঝায় শুধু space দিয়ে — একে বলে indentation। ধরো খাতায় লেখার সময় ভেতরের কথাগুলো একটু ডানে সরিয়ে লেখো — Python ঠিক সেভাবেই বোঝে কোন লাইন `if`-এর ভেতরে আর কোনটা বাইরে। মনে রাখো: space এদিক-ওদিক হলেই কোড ভেঙে যাবে বা অন্য মানে দাঁড়াবে, তাই সবসময় ৪ space-এর অভ্যাস করো। আর variable বানাতে `let`/`var`/`const` কিছুই লাগে না — শুধু নাম লিখে `=` দিয়ে মান বসাও।

## 2. Operators — mostly familiar, three differences
```python
7 // 2   # = 3   floor division (rounds down) — JS has no direct equivalent
7 % 2    # = 1   modulo, same as JS
2 ** 8   # = 256 power — JS uses ** too, but Python has no ++ or --
x += 1   # fine — but x++ does NOT exist in Python
```

> 🇧🇩 **সহজ বাংলায়:** `//` মানে ভাগ করে দশমিকের পরের অংশ ফেলে দাও — ৭টা চকলেট ২ জনে ভাগ করলে প্রত্যেকে পায় ৩টা করে, এটাই `7 // 2 = 3`। আর `%` দেয় ভাগশেষ — ওই বেঁচে-যাওয়া ১টা চকলেট। `**` হলো power (`2 ** 8` মানে ২-কে ৮ বার গুণ)। শুধু খেয়াল রেখো — Python-এ `x++` বলে কিছু নেই, লিখতে হবে `x += 1`।

## 3. Loops — `for` works differently than JS
Python's `for` always iterates over a SEQUENCE (like JS's `for...of`, never like JS's classic `for(i=0;...)`):
```python
for i in range(5):          # 0,1,2,3,4 — range(5) generates the sequence
    print(i)

for item in ["a", "b", "c"]:  # loop directly over list values
    print(item)

for i, item in enumerate(["a", "b", "c"]):  # need the index too? use enumerate
    print(i, item)
```
`while` and `break`/`continue` work exactly like JS. One Python-only extra: **`for...else`** — the `else` block runs only if the loop finished WITHOUT hitting `break`:
```python
for n in [2, 4, 6, 8]:
    if n % 2 != 0:
        print("found an odd number")
        break
else:
    print("all even")   # runs because break never happened
```

> 🇧🇩 **সহজ বাংলায়:** Python-এর `for` loop সবসময় একটা sequence-এর উপর দিয়ে হাঁটে — ক্লাসের রোল কলের মতো: লিস্টে যত নাম আছে, একটার পর একটা ডাকা হয়। সংখ্যা গুনতে চাইলে `range(5)` তোমাকে 0 থেকে 4 বানিয়ে দেয়, আর index-ও দরকার হলে `enumerate` ব্যবহার করো। `for...else` জিনিসটা নতুন লাগবে — `else` অংশটা তখনই চলে যখন loop-টা `break` ছাড়া পুরোটা শেষ করেছে; যেমন পুরো লিস্ট খুঁজে কিছু না পেলে "পাওয়া যায়নি" বলা।

## 4. Strings — indexing, slicing, f-strings
```python
s = "hello"
s[0]        # 'h'
s[-1]       # 'o'   ← negative index counts from the end (no JS equivalent)
s[1:4]      # 'ell' ← slicing: [start:end], end NOT included
s[:3]       # 'hel' ← omit start = from the beginning
s[::-1]     # 'olleh' ← step -1 = reversed string, a common Python trick

name, hrs = "Ariful", 12
f"{name} studied {hrs} hours"   # f-strings, like JS template literals but with f"..."
```
Common methods: `.upper()`, `.lower()`, `.strip()`, `.split(",")`, `.join()`, `.replace(a,b)` — same idea as JS's `String` methods, different names.

> 🇧🇩 **সহজ বাংলায়:** String-কে ভাবো ট্রেনের বগির লাইন — প্রতিটা অক্ষরের একটা নম্বর (index) আছে: সামনে থেকে 0, 1, 2... আর পেছন থেকে -1, -2। Slicing মানে কাঁচি দিয়ে কাটা: `s[1:4]` বললে ১ নম্বর থেকে ৪-এর আগ পর্যন্ত কেটে নাও (শেষের ঘরটা বাদ)। আর f-string হলো JS-এর template literal-এর ভাই — `f"{name} studied {hrs} hours"` লিখলেই variable-এর মান বসে যায়।

## 5. Lists — Python's array
```python
nums = [3, 1, 4, 1, 5]
nums.append(9)          # like JS .push()
nums.sort()              # sorts in place: [1, 1, 3, 4, 5, 9]
nums[1:3]                # slicing works on lists too: [1, 3]
```

> 🇧🇩 **সহজ বাংলায়:** List হলো Python-এর array — বাজারের লিস্টের মতো, যখন খুশি নতুন জিনিস যোগ করা যায় (`append` = JS-এর `push`)। খেয়াল করো `sort()` লিস্টটাকে সেখানেই সাজিয়ে দেয়, নতুন কপি বানায় না। আর string-এর মতো slicing এখানেও একইভাবে চলে।

## 6. Tuples & Sets — two collection types JS doesn't really have
- **Tuple** — an IMMUTABLE ordered list, written with `()`: `point = (3, 4)`. Once created, you can't change its contents — used for things that shouldn't accidentally mutate (a coordinate, a fixed record).
- **Set** — an UNORDERED collection of UNIQUE values, written with `{}`: `unique = {1, 2, 2, 3}` → `{1, 2, 3}` (duplicates auto-removed). Fast membership testing (`5 in my_set`), useful for dedup.

> 🇧🇩 **সহজ বাংলায়:** Tuple হলো তালা মারা list — একবার বানালে আর বদলানো যায় না; যেমন তোমার জন্ম তারিখ, ওটা তো আর বদলায় না। Set হলো এমন ব্যাগ যেখানে একই জিনিস দুইবার রাখা যায় না — duplicate নিজে থেকেই বাদ পড়ে যায়। কোনো কিছু ব্যাগে আছে কি না (`5 in my_set`) চেক করাও set-এ খুব দ্রুত হয়।

## 7. Dictionaries — Python's object/Map
```python
student = {"name": "Ariful", "age": 28}
student["age"]              # 28 — access like JS
student["lab"] = "GCIRAI"   # add a new key
for key, value in student.items():   # iterate key+value together
    print(key, value)
```
Closest JS equivalent: a plain object, but dicts are more like JS `Map` in behavior (any hashable type can be a key, insertion order preserved).

> 🇧🇩 **সহজ বাংলায়:** Dictionary মানে key-value জোড়া — মোবাইলের contact list-এর মতো: নাম (key) দিয়ে খুঁজলেই নম্বর (value) পেয়ে যাও। দেখতে JS-এর object-এর মতোই, কিন্তু আচরণে বেশি মিল JS-এর `Map`-এর সাথে। `.items()` দিয়ে key আর value দুটোই একসাথে loop করা যায় — এই প্যাটার্নটা সামনে বারবার আসবে।

## 8. Comprehensions — the idiom JS doesn't cleanly have
This is the one truly Python-flavored habit worth internalizing: build a new list/dict/set in ONE line instead of a loop + `.push()`.
```python
squares = [x**2 for x in range(6)]              # [0, 1, 4, 9, 16, 25]
evens   = [x for x in range(10) if x % 2 == 0]   # [0, 2, 4, 6, 8]
doubled = {k: v*2 for k, v in student.items() if k != "name"}  # dict comprehension
```
Reads as: **"[expression for item in sequence if condition]"**. This replaces what would be a 3-4 line loop in JS, and you'll see it constantly in real Python/ML code (including inside the NumPy/Pandas work in Phase 2).

> 🇧🇩 **সহজ বাংলায়:** Comprehension মানে ৩-৪ লাইনের loop-কে এক লাইনে লেখা — "প্রতিটা x-এর জন্য হিসাবটা করো, যদি শর্ত মেলে"। পড়ার নিয়ম বাঁ থেকে ডানে: [কী বানাবো — কোথা থেকে নেবো — কোন শর্তে]। প্রথমে অদ্ভুত লাগবে, কিন্তু ML-এর কোডে এটা এত বেশি দেখবে যে কয়েক দিনেই চোখে সয়ে যাবে — তাই এখনই পড়তে ও লিখতে শিখে নাও।

---

## 🎓 Recap
- Indentation replaces `{}` — this is the #1 source of early bugs, watch it carefully
- `for` iterates over sequences, not counters; `range()` generates number sequences
- Strings/lists support slicing (`[start:end:step]`) and negative indices — no direct JS equivalent
- Tuples (immutable) and Sets (unique, unordered) fill gaps JS's array/object don't cover
- Comprehensions are Python's signature one-line loop-and-collect idiom — learn to read and write them fluently

✅ **Before Lesson 2:** rewrite one JS `.map()`/`.filter()` pattern you've written before as a Python list comprehension.

> 🇧🇩 **সহজ বাংলায়:** এই লেসনের সারকথা — Python-এ `{ }` নেই, space-ই সব; `for` চলে লিস্ট ধরে; slicing আর negative index দিয়ে string/list কাটাকাটি করা যায়; আর comprehension হলো এক লাইনের loop। মনে রাখো, এগুলো নিজ হাতে না লিখলে মনে থাকবে না — তাই উপরের ছোট কাজটা (একটা `.map()`/`.filter()` কে comprehension-এ বদলানো) করেই তবে Lesson 2-তে যাও।
