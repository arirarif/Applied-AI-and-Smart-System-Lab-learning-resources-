# 03 — Lesson: File Handling &amp; Exceptions

🇧🇩 **সহজ বাংলায়:** ফাইল খোলা/পড়া/লেখা, আর ভুল হ্যান্ডেল করা (exceptions) — প্রোগ্রাম ক্র্যাশ না করে সুন্দরভাবে সামলানো।

---

## 1. Opening files — the `with` block (Python's safety net)
```python
with open("notes.txt", "r") as f:   # "r" = read mode
    content = f.read()
# file is AUTOMATICALLY closed here, even if an error happened inside the block
```
**Why `with` matters:** without it, you'd need to manually call `f.close()` — and if an error happens before that line runs, the file stays open (a resource leak). `with` guarantees cleanup no matter what. Always prefer `with open(...)` over manual open/close.

**Modes:**
| Mode | Meaning |
|---|---|
| `"r"` | Read (default) — file must exist |
| `"w"` | Write — creates the file, OVERWRITES if it exists |
| `"a"` | Append — adds to the end, creates if missing |
| `"r+"` | Read AND write, file must exist |

> 🇧🇩 **সহজ বাংলায়:** ফাইল খোলা মানে একটা ঘরে ঢোকা — কাজ শেষে দরজা বন্ধ করতেই হবে। `with` block হলো অটোমেটিক দরজা: কাজ শেষ হোক বা মাঝপথে error হোক, ফাইলটা নিজে থেকেই বন্ধ হয়ে যায় — তাই কখনো manually `f.close()` লেখার ঝামেলায় যেও না। Mode-গুলো মনে রাখো: `"r"` পড়া, `"w"` নতুন করে লেখা (আগেরটা মুছে যায়, সাবধান!), `"a"` শেষে যোগ করা।

## 2. Reading — three ways
```python
with open("notes.txt") as f:
    all_text = f.read()          # entire file as one string

with open("notes.txt") as f:
    first_line = f.readline()    # just one line

with open("notes.txt") as f:
    lines = f.readlines()        # list of every line, each with trailing \n

with open("notes.txt") as f:
    for line in f:                # most common pattern: iterate directly, memory-efficient
        print(line.strip())       # .strip() removes the trailing newline
```

> 🇧🇩 **সহজ বাংলায়:** পড়ার তিনটা রাস্তা — `read()` পুরো ফাইল একসাথে এক string-এ, `readline()` শুধু এক লাইন, `readlines()` সব লাইনের একটা list। কিন্তু সেরা অভ্যাসটা হলো `for line in f:` — এতে এক লাইন করে পড়া হয়, পুরো ফাইল RAM-এ ওঠে না; ১ GB-র ফাইলেও সমস্যা নেই। আর `.strip()` লাইনের শেষে লেগে থাকা `\n`-টা ঝেড়ে ফেলে।

## 3. Writing
```python
with open("output.txt", "w") as f:
    f.write("Line one\n")
    f.writelines(["Line two\n", "Line three\n"])
```

> 🇧🇩 **সহজ বাংলায়:** লেখার জন্য `"w"` mode-এ ফাইল খোলো, তারপর `write()` দিয়ে এক টুকরো text বা `writelines()` দিয়ে একসাথে অনেক লাইন লেখো। একটা জিনিস খেয়াল রাখো — নতুন লাইনে যেতে চাইলে `\n` তোমাকে নিজে লিখে দিতে হবে, Python নিজে থেকে দেয় না।

## 4. The file cursor (brief)
The file object tracks a "cursor" position — as you read, it moves forward. `f.tell()` reports the current position; `f.seek(0)` jumps back to the start. Rarely needed for basic scripts, but explains WHY reading twice in a row without seeking back gives you an empty result the second time.

> 🇧🇩 **সহজ বাংলায়:** ফাইল পড়ার সময় একটা অদৃশ্য আঙুল (cursor) এগোতে থাকে — বই পড়ার সময় লাইন ধরে আঙুল টানার মতো। একবার পুরোটা পড়ে ফেললে আঙুল শেষ পাতায় চলে যায়, তাই দ্বিতীয়বার `read()` করলে খালি string আসে। `f.seek(0)` মানে আঙুলটা আবার প্রথম পাতায় ফিরিয়ে নাও, আর `f.tell()` বলে দেয় আঙুল এখন কোথায়।

---

## 5. Exceptions — handling things going wrong

Without handling, an error CRASHES the whole program:
```python
x = 10 / 0    # ZeroDivisionError: division by zero — program stops here
```

**try/except** catches it and lets the program continue:
```python
try:
    x = 10 / 0
except ZeroDivisionError:
    print("Can't divide by zero!")
print("Program keeps running")   # this line still executes
```

**Full structure — try/except/else/finally:**
```python
try:
    f = open("notes.txt")
    data = f.read()
except FileNotFoundError:
    print("File doesn't exist!")
else:
    print("Read successfully:", len(data), "characters")   # runs ONLY if no exception
finally:
    print("This always runs")   # runs whether there was an error or not — cleanup code
```
- **`except`** — runs only if that specific error type occurred
- **`else`** — runs only if NO error occurred in the `try` block
- **`finally`** — ALWAYS runs, error or not (closing connections, releasing resources)

**Catching multiple / specific exception types:**
```python
try:
    value = int(input("Enter a number: "))
    result = 10 / value
except ValueError:
    print("That's not a valid number")
except ZeroDivisionError:
    print("Can't divide by zero")
```
Always catch the SPECIFIC exception type you expect, not a bare `except:` — a bare except silently swallows bugs you'd want to know about.

**Raising your own exceptions:**
```python
def set_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    return age
```

> 🇧🇩 **সহজ বাংলায়:** Exception মানে প্রোগ্রাম চলার মাঝপথে হওয়া ভুল — handle না করলে প্রোগ্রাম সেখানেই মরে যায়। তাই ঝুঁকির কাজটা `try` block-এ রাখো: ভুল হলে `except` সেটা ধরে ফেলে আর প্রোগ্রাম চলতে থাকে। `else` চলে শুধু কোনো ভুল না হলে, আর `finally` চলে সবসময় — ভুল হোক বা না হোক (connection বন্ধ করার মতো পরিষ্কারের কাজের জন্য)। আরেকটা নিয়ম মনে রাখো: খালি `except:` লিখো না — কোন ভুলটা expect করছ তার নাম ধরে ধরো, নইলে লুকানো bug চুপচাপ গিলে ফেলবে। আর নিজের নিয়ম কেউ ভাঙলে `raise` দিয়ে নিজেই error ছুড়তে পারো — যেমন বয়স negative হলে।

## 6. Common built-in exceptions to recognize
| Exception | When it happens |
|---|---|
| `FileNotFoundError` | Opening a file that doesn't exist |
| `ValueError` | Right type, wrong value (e.g. `int("abc")`) |
| `TypeError` | Wrong type entirely (e.g. `"5" + 5`) |
| `ZeroDivisionError` | Dividing by zero |
| `KeyError` | Accessing a dict key that doesn't exist |
| `IndexError` | Accessing a list index out of range |

> 🇧🇩 **সহজ বাংলায়:** এই টেবিলটা মুখস্থ করার দরকার নেই — চেনা দরকার, যাতে error message-এ নামগুলো দেখলেই বুঝে যাও কী হয়েছে। যেমন `FileNotFoundError` মানে ফাইলটাই নেই, `KeyError` মানে dict-এ ওই নামের key নেই, `IndexError` মানে list-এর সীমার বাইরের ঘর চেয়েছ। মনে রাখো — error message ভয়ের জিনিস না, ওটা আসলে Python-এর দেওয়া clue: কোথায় কী ঠিক করতে হবে তা বলে দিচ্ছে।

---

## 🎓 Recap
- `with open(...) as f:` guarantees the file closes even if an error occurs — always prefer it
- Reading line-by-line (`for line in f:`) is the most memory-efficient pattern for large files
- `try/except/else/finally` — except handles specific errors, else runs on success, finally always runs
- Catch specific exception types, not a bare `except:` — you want to know about unexpected bugs

✅ **Before Lesson 4 (OOP):** write a small script that tries to read a file that doesn't exist, catches `FileNotFoundError` gracefully, and prints a friendly message instead of crashing.

> 🇧🇩 **সহজ বাংলায়:** এই লেসনের সারকথা — ফাইল সবসময় `with` দিয়ে খোলো, বড় ফাইল লাইন-বাই-লাইন পড়ো, আর ঝুঁকির কোড `try/except`-এ মুড়ে specific error-টা নাম ধরে ধরো। উপরের ছোট script-টা (নেই এমন ফাইল পড়তে গিয়ে `FileNotFoundError` ধরা) লিখে ফেললেই পুরো ব্যাপারটা হাতে চলে আসবে — তারপর OOP-এ যাও।
