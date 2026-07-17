# 02 — Lesson: Functions, Lambda, Iterators &amp; Generators

🇧🇩 **সহজ বাংলায়:** ফাংশন, ছোট এক-লাইনের ফাংশন (lambda), আর "লেজি" ভ্যালু তৈরি করা (generator) — মেমোরি বাঁচানোর কৌশল।

---

## 1. Functions — mostly familiar, two Python-specific features
```python
def greet(name, greeting="Hello"):   # default argument, like JS default params
    return f"{greeting}, {name}!"

greet("Ariful")                # "Hello, Ariful!"
greet("Ariful", "স্বাগতম")      # positional
greet(name="Ariful", greeting="Hi")  # keyword arguments — call by name, any order
```
**`*args` and `**kwargs`** — Python's version of JS rest/spread, but split into two:
```python
def total(*args):              # *args collects extra POSITIONAL args into a tuple
    return sum(args)
total(1, 2, 3)                 # 6

def show(**kwargs):            # **kwargs collects extra KEYWORD args into a dict
    for k, v in kwargs.items():
        print(k, v)
show(name="Ariful", lab="GCIRAI")
```

> 🇧🇩 **সহজ বাংলায়:** Default argument মানে — কেউ মান না দিলে আগে থেকে ঠিক করা মানটাই ব্যবহার হবে; চায়ের দোকানে কিছু না বললে যেমন দুধ চা-ই আসে। Keyword argument দিয়ে নাম ধরে মান পাঠানো যায়, order মেলানোর দরকার নেই। আর `*args` বাড়তি positional মানগুলো একটা tuple-এ জমা করে, `**kwargs` বাড়তি নাম-দেওয়া মানগুলো একটা dict-এ — ভাবো JS-এর rest/spread দুই ভাগে ভাগ হয়ে গেছে।

## 2. Lambda — anonymous one-line functions
```python
square = lambda x: x ** 2      # equivalent to: def square(x): return x**2
square(5)                      # 25
```
Like a JS arrow function `x => x**2`, but limited to a SINGLE expression — no multi-statement bodies, no `return` keyword (it's implicit). Used mainly as a quick throwaway function passed into another function (see next section).

> 🇧🇩 **সহজ বাংলায়:** Lambda হলো নামহীন এক-লাইনের function — JS-এর arrow function `x => x**2`-এর মতোই, কিন্তু শুধু একটাই expression লেখা যায়, `return` লিখতে হয় না। এর আসল কাজ হলো অন্য function-এর হাতে চটজলদি একটা ছোট নিয়ম ধরিয়ে দেওয়া — যেমন `sort` বা `filter`-কে বলা "এই নিয়ম মেনে কাজ করো"।

## 3. map, filter, reduce — Python's array-transform trio
```python
nums = [1, 2, 3, 4, 5]

list(map(lambda x: x**2, nums))          # [1, 4, 9, 16, 25]  — like JS .map()
list(filter(lambda x: x % 2 == 0, nums)) # [2, 4]             — like JS .filter()

from functools import reduce
reduce(lambda acc, x: acc + x, nums)     # 15                 — like JS .reduce()
```
**Note:** `map()` and `filter()` return LAZY iterators in Python 3, not lists — wrap in `list(...)` to see the values immediately. In practice, most Python developers prefer list comprehensions (Lesson 1) over `map`/`filter` for readability: `[x**2 for x in nums]` does the same job as the `map` line above, more idiomatically.

> 🇧🇩 **সহজ বাংলায়:** `map` মানে প্রত্যেকটার উপর একই কাজ চালাও, `filter` মানে শর্ত মেলে শুধু সেগুলো রাখো, আর `reduce` মানে সব মিলিয়ে একটা মান বানাও — ক্লাসের সবার নম্বর যোগ করে total বের করার মতো। খেয়াল করো, Python 3-এ `map`/`filter` সাথে সাথে ফল দেয় না — lazy iterator দেয়, তাই দেখতে চাইলে `list(...)` দিয়ে মুড়ে নাও। বাস্তবে অবশ্য বেশিরভাগ Python developer এসবের জায়গায় list comprehension-ই লেখে — পড়তে সহজ বলে।

## 4. Iterators — what actually powers `for`
An **iterator** is any object that can produce its values ONE AT A TIME, on demand, via a `__next__()` method, until it raises `StopIteration`. Every `for` loop you've written is secretly calling this machinery. You don't need to build these by hand often, but understanding the mechanism (see next section — generators are the easy way to build one) clarifies why some Python objects behave "lazily."

> 🇧🇩 **সহজ বাংলায়:** Iterator মানে এমন জিনিস যেটা চাইলে একবারে একটা করে মান দেয় — সব একসাথে না। ধরো টিকিট কাউন্টারের লাইন: "next!" বললে একজন করে আসে, লাইন শেষ হলে জানিয়ে দেয় আর কেউ নেই (`StopIteration`)। তোমার লেখা প্রতিটা `for` loop ভেতরে ভেতরে এই `__next__()` ডাকাডাকিই করে — তুমি এতদিন না জেনেই এটা ব্যবহার করছিলে।

## 5. Generators — building lazy sequences with `yield`
A **generator function** looks like a normal function but uses `yield` instead of `return` — each call to `yield` PAUSES the function, hands back one value, and resumes exactly where it left off next time a value is requested.
```python
def count_up_to(n):
    i = 1
    while i <= n:
        yield i          # pause here, hand back i
        i += 1

for num in count_up_to(5):   # 1, 2, 3, 4, 5 — computed one at a time
    print(num)
```
**Why this matters:** a plain list holds ALL its values in memory at once. A generator computes each value only when asked, so it can represent an INFINITE or huge sequence using almost no memory — crucial once you're streaming large datasets (Phase 2 onward) instead of loading everything into RAM.

**Generator expression** — the lazy cousin of a list comprehension, same syntax with `()` instead of `[]`:
```python
squares_list = [x**2 for x in range(1000000)]   # builds ALL 1M values in memory NOW
squares_gen  = (x**2 for x in range(1000000))   # builds each value only when iterated
```

> 🇧🇩 **সহজ বাংলায়:** Generator হলো iterator বানানোর সহজ রাস্তা — function-এ `return`-এর জায়গায় `yield` লেখো। `yield` মানে "একটা মান দিয়ে এখানেই থেমে থাকো, আবার চাইলে ঠিক এখান থেকেই চালু হও"। আসল লাভটা মেমোরিতে: list ১০ লাখ মান একসাথে RAM-এ রাখে, generator বানায় দরকারের সময় একটা একটা করে — Phase 2 থেকে বড় dataset নিয়ে কাজ করার সময় এটাই তোমাকে বাঁচাবে। আর `[ ]`-এর জায়গায় `( )` দিয়ে লিখলে comprehension-ও generator হয়ে যায়।

---

## 🎓 Recap
- `*args`/`**kwargs` collect extra positional/keyword arguments — Python's split version of JS rest/spread
- `lambda` = a single-expression anonymous function, used mainly as a throwaway passed into `map`/`filter`/`sort`
- `map`/`filter`/`reduce` mirror JS's array methods, but list comprehensions are usually the more idiomatic Python choice
- Generators (`yield`) produce values lazily, one at a time — essential for working with data too large to hold in memory at once

✅ **Before Lesson 3:** write one generator function from scratch (e.g., yielding the first N even numbers) and explain why it uses less memory than building the equivalent list.

> 🇧🇩 **সহজ বাংলায়:** এই লেসনের মনে রাখার জিনিস দুটো — `*args`/`**kwargs` বাড়তি argument জমা করে, আর `yield` দিয়ে generator বানালে মান তৈরি হয় শুধু দরকারের সময়, তাই মেমোরি বাঁচে। উপরের কাজটা নিজে করে দেখো — প্রথম N-টা জোড় সংখ্যার একটা generator লিখলেই পুরো ব্যাপারটা পানির মতো পরিষ্কার হয়ে যাবে।
