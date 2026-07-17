# 04 — Lesson: OOP — Classes, Inheritance, Polymorphism, Encapsulation, Abstraction

🇧🇩 **সহজ বাংলায়:** OOP মানে বাস্তব জিনিসকে কোডে মডেল করা — একটা "ব্লুপ্রিন্ট" (class) থেকে অনেক "জিনিস" (object) বানানো।

---

## 1. Classes &amp; Objects — the blueprint and the thing built from it

A **class** is a blueprint; an **object** (instance) is one actual thing built from that blueprint.
```python
class Student:
    def __init__(self, name, age):   # __init__ runs automatically when creating an object
        self.name = name              # self = "this specific object" (like JS's `this`)
        self.age = age

    def introduce(self):
        return f"I'm {self.name}, {self.age} years old."

s1 = Student("Ariful", 28)    # creating an object (an "instance")
s2 = Student("Fatima", 24)
s1.introduce()                 # "I'm Ariful, 28 years old."
```
`self` must be the first parameter of every method — Python passes the object itself in automatically; you never pass it explicitly when calling.

> 🇧🇩 **সহজ বাংলায়:** Class হলো ছাঁচ বা নকশা, আর object হলো সেই ছাঁচে বানানো জিনিস — একটা বিল্ডিংয়ের নকশা (class) থেকে যেমন অনেকগুলো ফ্ল্যাট (object) বানানো যায়। `__init__` হলো জন্মের মুহূর্তের কাজ — object বানানোর সাথে সাথেই নিজে থেকে চলে। আর `self` মানে "এই নির্দিষ্ট object-টা" — JS-এর `this`-এর মতো; method-এর প্রথম parameter হিসেবে লিখতে হয়, কিন্তু ডাকার সময় Python নিজেই সেটা পাঠিয়ে দেয়।

## 2. Class attributes vs instance attributes
```python
class Student:
    lab = "GCIRAI"              # CLASS attribute — shared by ALL instances

    def __init__(self, name):
        self.name = name         # INSTANCE attribute — unique to each object

s1 = Student("Ariful")
s2 = Student("Fatima")
s1.lab   # "GCIRAI" — same for both, since it belongs to the class itself
s1.name  # "Ariful" — different per object
```

> 🇧🇩 **সহজ বাংলায়:** Class attribute সবার জন্য এক — একই স্কুলের সব ছাত্রের স্কুলের নাম যেমন একটাই। Instance attribute প্রত্যেকের নিজের — যেমন যার যার রোল নম্বর আলাদা। নিয়মটা সহজ: `__init__`-এর ভেতরে `self.` দিয়ে লিখলে সেটা ওই object-এর নিজস্ব, আর class-এর গায়ে সরাসরি লিখলে সেটা সবার ভাগের।

## 3. Inheritance — building on top of an existing class
```python
class Animal:
    def __init__(self, name):
        self.name = name
    def speak(self):
        return "..."

class Dog(Animal):              # Dog INHERITS from Animal
    def speak(self):             # OVERRIDES the parent's method
        return f"{self.name} says Woof!"

class Cat(Animal):
    def speak(self):
        return f"{self.name} says Meow!"

Dog("Rex").speak()    # "Rex says Woof!"
Cat("Momo").speak()   # "Momo says Meow!"
```
Use `super()` to call the PARENT's version of a method from inside a child class (useful when extending, not fully replacing, behavior):
```python
class Puppy(Dog):
    def speak(self):
        return super().speak() + " (but smaller)"
```

> 🇧🇩 **সহজ বাংলায়:** Inheritance মানে উত্তরাধিকার — `Dog(Animal)` লিখলেই `Animal`-এর সব method আর attribute `Dog` এমনিতেই পেয়ে যায়, নতুন করে লিখতে হয় না। Child চাইলে কোনো method নিজের মতো করে নতুন করে লিখতে পারে — একে বলে override। আর parent-এর version-টাও দরকার হলে `super()` দিয়ে ডাকা যায় — পুরোটা বদলে না ফেলে উপরে কিছু যোগ করার জন্য।

## 4. Polymorphism — same method name, different behavior
"Poly" (many) + "morph" (forms) — different classes can share a method NAME, and calling it does the right thing for whichever object you actually have:
```python
animals = [Dog("Rex"), Cat("Momo")]
for a in animals:
    print(a.speak())   # each object calls ITS OWN version — no if/else needed
```
This is the direct payoff of overriding methods in section 3: you write ONE loop, and each object behaves correctly for its own type, without you checking "is this a Dog or a Cat?" anywhere.

> 🇧🇩 **সহজ বাংলায়:** Polymorphism মানে এক নাম, ভিন্ন কাজ — সবাইকে "ডাক দাও" বললে কুকুর করে ঘেউ, বিড়াল করে মিয়াঁও; নামটা এক (`speak`), কাজটা যার যার নিজের। কোডে লাভটা হলো: একটাই loop লিখবে, প্রতিটা object নিজেই জানে তার `speak()` কেমন হবে — তোমাকে কোথাও "এটা Dog নাকি Cat" check করতে হয় না।

## 5. Encapsulation — controlling access to an object's data
Python doesn't enforce strict private/public like Java, but uses NAMING CONVENTIONS:
```python
class BankAccount:
    def __init__(self, balance):
        self._balance = balance     # single underscore = "protected" (convention: internal use)
        self.__pin = "1234"          # double underscore = "private" (name-mangled, harder to access)

    def get_balance(self):           # a controlled way to READ the private data
        return self._balance

    def deposit(self, amount):
        if amount > 0:                # controlling HOW the data can change
            self._balance += amount
```
- `_single_underscore` — a convention meaning "internal, don't touch directly from outside" (not enforced by Python, just a signal to other developers)
- `__double_underscore` — Python actively renames it internally (`_ClassName__pin`), making accidental outside access harder (not truly private, but discouraged strongly)

🔑 **Why encapsulation matters:** it protects an object's internal data from being changed in invalid ways from outside — `deposit()` can check `amount > 0` before changing the balance; direct access couldn't.

> 🇧🇩 **সহজ বাংলায়:** Encapsulation মানে object-এর ভেতরের data-য় সরাসরি হাত দিতে না দেওয়া — bKash-এ যেমন balance সরাসরি বদলাতে পারো না, শুধু cash in/cash out-এর মতো নির্দিষ্ট রাস্তা দিয়ে যেতে হয়। Python-এ `_` মানে "ভেতরের জিনিস, বাইরে থেকে ধরো না" (ভদ্রতার নিয়ম, জোর করা হয় না), আর `__` দিলে Python নামটাই ভেতরে ভেতরে বদলে লুকিয়ে ফেলে। লাভটা দেখো — `deposit()` টাকা যোগ করার আগে check করতে পারে অংকটা positive কি না; সরাসরি access-এ এই পাহারাটা থাকত না।

## 6. Abstraction — hiding complexity behind a simple interface
Abstraction means exposing only WHAT an object does, hiding HOW it does it. You've already been using it: calling `.introduce()` doesn't require knowing how the string formatting works inside. For enforcing "every subclass MUST implement this method," Python provides **abstract base classes**:
```python
from abc import ABC, abstractmethod

class Shape(ABC):                    # ABC = cannot be instantiated directly
    @abstractmethod
    def area(self):                   # subclasses are FORCED to implement this
        pass

class Circle(Shape):
    def __init__(self, r):
        self.r = r
    def area(self):
        return 3.14159 * self.r ** 2

# Shape()        ← this would ERROR: can't instantiate an abstract class
Circle(5).area()  # 78.54 — works, because Circle implemented area()
```

> 🇧🇩 **সহজ বাংলায়:** Abstraction মানে ভেতরের জটিলতা লুকিয়ে বাইরে সহজ বোতাম দেখানো — মোবাইলে call বোতাম চাপলেই কল হয়ে যায়, ভেতরে network কীভাবে কাজ করে জানা লাগে না। `ABC` আর `@abstractmethod` দিয়ে একটা নিয়ম জারি করা যায়: "আমার child class হতে চাইলে এই method-টা বানাতেই হবে" — না বানালে Python object-ই তৈরি হতে দেবে না। বড় project-এ এভাবেই নিশ্চিত করা হয় যে সব subclass দরকারি method-গুলো ভোলেনি।

---

## 🎓 Recap
- Class = blueprint, object = one instance built from it; `self` refers to "this specific object"
- Inheritance lets a child class reuse and override a parent's behavior; `super()` calls the parent's version
- Polymorphism = same method name, different behavior per class — write one loop, each object does its own thing
- Encapsulation controls access via naming conventions (`_protected`, `__private`) and getter/setter-style methods
- Abstraction hides implementation details; abstract base classes FORCE subclasses to implement required methods

✅ **Before the Movie Script Generator project:** build a tiny 2-class hierarchy of your own (e.g. `Vehicle` → `Car`, `Motorcycle`) with one overridden method, and call it polymorphically in a loop.

> 🇧🇩 **সহজ বাংলায়:** OOP-এর পাঁচটা স্তম্ভ এক নিঃশ্বাসে — class হলো ছাঁচ, inheritance উত্তরাধিকার, polymorphism এক নামে ভিন্ন কাজ, encapsulation data-র পাহারা, আর abstraction জটিলতা লুকানো। এগুলোই সামনের Movie Script Generator project-এ সরাসরি কাজে লাগবে — তাই আগে উপরের ছোট hierarchy-টা (`Vehicle` → `Car`, `Motorcycle`) নিজ হাতে বানিয়ে তারপর project-এ নামো।
