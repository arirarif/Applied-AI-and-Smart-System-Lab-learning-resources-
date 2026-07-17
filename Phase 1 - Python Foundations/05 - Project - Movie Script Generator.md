# 05 — Project: Movie Script Generator

**One weekend build.** This project forces you to actually USE everything from Lessons 1-4 together — file handling, OOP, and exceptions — instead of each staying an isolated demo.

🇧🇩 **এক কথায়:** এক সপ্তাহান্তে বানানো এই প্রজেক্টে Lesson ১-৪-এর সবকিছু একসাথে ব্যবহার হবে — শুধু আলাদা আলাদা ডেমো নয়।

---

## What it does
A Python program that reads character and dialogue templates from a text file, uses OOP classes to model `Scene` and `Character`, randomly (or rule-based) assembles a short movie script from the templates, and handles bad/missing input gracefully instead of crashing.

> 🇧🇩 **সহজ বাংলায়:** প্রোগ্রামটা একটা text ফাইল থেকে চরিত্রদের নাম আর সংলাপ পড়বে, `Character` আর `Scene` class দিয়ে সেগুলো সাজাবে, তারপর একটা ছোট মুভি স্ক্রিপ্ট বানিয়ে দেখাবে। আর ফাইল খুঁজে না পেলে ক্র্যাশ না করে ভদ্রভাবে জানাবে — এটাই পুরো খেলা। ধরো তুমি একজন পরিচালক: script-এর কাঁচামাল ফাইলে, আর তোমার কোড সেটাকে সাজিয়ে মঞ্চে তোলে।

## Requirements checklist (maps directly to Lessons 1-4)
- [ ] **File handling (Lesson 3):** read character names and dialogue lines from a `.txt` file using `with open(...)`
- [ ] **OOP (Lesson 4):** at minimum a `Character` class (name, a list of lines) and a `Scene` class (holds a list of `Character` objects, has a method to print the full scene)
- [ ] **Exceptions (Lesson 3):** handle the case where the input file is missing (`FileNotFoundError`) with a friendly message, not a crash
- [ ] **Basics (Lesson 1):** use a list comprehension somewhere (e.g., building the list of dialogue lines from the raw file text)
- [ ] **Functions/lambda (Lesson 2, optional stretch):** a function that shuffles/picks lines — using `random.choice` is fine, a lambda-based sort/filter is a nice bonus

> 🇧🇩 **সহজ বাংলায়:** এই checklist-টা আসলে Lesson 1-4-এর ম্যাপ — ফাইল পড়া আসবে Lesson 3 থেকে, class বানানো Lesson 4 থেকে, `FileNotFoundError` ধরাও Lesson 3 থেকে, আর কোথাও অন্তত একটা list comprehension রাখবে Lesson 1 থেকে। কাজ শুরুর আগে একবার পড়ে নাও কোন ঘরে কী লাগবে, আর শেষে এই লিস্ট ধরেই নিজেকে যাচাই করবে — সব ঘরে টিক পড়লেই project শেষ।

## Suggested structure
```
movie_script_generator/
├── characters.txt        ← your input data: name + a few lines each
├── generator.py           ← the program
```

**`characters.txt`** example format (design your own — this is just a starting point):
```
HERO: I won't give up.
HERO: There has to be another way.
VILLAIN: You're too late.
VILLAIN: Everything you love will burn.
```

> 🇧🇩 **সহজ বাংলায়:** `characters.txt` হলো তোমার কাঁচামাল — প্রতি লাইনের format: `নাম: সংলাপ`। নিজের মতো চরিত্র আর সংলাপ বসাও — বাংলা সিনেমার ডায়ালগ দিলেও দিব্যি চলবে! ফাইলটা `generator.py`-এর পাশে একই folder-এ রাখতে ভুলো না।

**`generator.py`** skeleton to build from (fill in the logic yourself — don't copy-paste, type it out):
```python
class Character:
    def __init__(self, name):
        self.name = name
        self.lines = []

    def add_line(self, line):
        self.lines.append(line)

class Scene:
    def __init__(self):
        self.characters = {}   # name -> Character object

    def add_line(self, name, line):
        if name not in self.characters:
            self.characters[name] = Character(name)
        self.characters[name].add_line(line)

    def play(self):
        for char in self.characters.values():
            for line in char.lines:
                print(f"{char.name}: {line}")

def load_script(filename):
    scene = Scene()
    try:
        with open(filename) as f:
            for raw_line in f:
                raw_line = raw_line.strip()
                if not raw_line or ":" not in raw_line:
                    continue
                name, line = raw_line.split(":", 1)
                scene.add_line(name.strip(), line.strip())
    except FileNotFoundError:
        print(f"Couldn't find {filename} — check the file exists and try again.")
        return None
    return scene

if __name__ == "__main__":
    scene = load_script("characters.txt")
    if scene:
        scene.play()
```

> 🇧🇩 **সহজ বাংলায়:** Skeleton-টা copy-paste কোরো না — নিজে টাইপ করো, টাইপ করলেই মাথায় ঢোকে। ধারাটা খেয়াল করো: `load_script` ফাইল পড়ে প্রতিটা লাইন `split(":", 1)` দিয়ে ভেঙে `Scene`-এ জমা করে, `Scene` চরিত্রগুলোকে একটা dict-এ রাখে (নাম → `Character` object), আর `play()` সব সংলাপ ছাপায়। `try/except`-টাও দেখো — ফাইল না থাকলে সুন্দর একটা message দিয়ে `None` ফেরত দেয়, প্রোগ্রাম ক্র্যাশ করে না।

## Stretch goals (optional, only if the base version feels too easy)
- Randomize the ORDER lines are spoken instead of always in file order (`random.shuffle`)
- Add a `Villain(Character)` subclass with an overridden method that adds dramatic ALL CAPS (polymorphism, Lesson 4)
- Let the user pick which characters to include via input, with exception handling for invalid choices

> 🇧🇩 **সহজ বাংলায়:** Base version সহজ লাগলে তবেই এগুলো ধরো — `random.shuffle` দিয়ে সংলাপের order এলোমেলো করা, `Villain(Character)` subclass বানিয়ে Lesson 4-এর polymorphism হাতে-কলমে লাগানো, বা user-এর input নিয়ে exception handling-এর আরও চর্চা। মনে রাখো: আগে base version পুরো শেষ করো, তারপর সাজগোজ — উল্টোটা করলে কোনোটাই শেষ হয় না।

---

## ✅ Done-when
- The script runs end-to-end without crashing on a normal input file
- Deleting/renaming the input file produces a friendly error message, NOT a Python traceback
- You can point to at least one class, one exception handler, and one comprehension in your own code and explain what each does
- Pushed to GitHub with a short README explaining what it does

🇧🇩 **সহজে:** কোড চলবে, ফাইল না থাকলে সুন্দর মেসেজ দেবে (ক্র্যাশ না করে), আর নিজের কোডে class/exception/comprehension দেখিয়ে বোঝাতে পারবেন। GitHub-এ পুশ করুন।
