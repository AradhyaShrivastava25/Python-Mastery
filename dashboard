import { useState, useEffect, useRef } from "react";

const curriculum = [
  {
    level: "🌱 Beginner",
    color: "#4ade80",
    bg: "#052e16",
    topics: [
      {
        title: "What is Python?",
        icon: "🐍",
        theory: `Python is a high-level, easy-to-read programming language created by Guido van Rossum in 1991. It's used everywhere — web apps, data science, AI, automation, and more.

Think of Python as giving instructions to a very obedient robot. The robot (your computer) does exactly what you tell it — no more, no less.

Key features:
• Simple, English-like syntax
• Interpreted (runs line by line)
• No need to declare variable types
• Huge community & libraries`,
        code: `# This is a comment (ignored by Python)
# Let's print our first message!

print("Hello, World!")
print("Welcome to Python!")

# Python can do math too
print(2 + 3)
print(10 * 5)`,
        output: `Hello, World!\nWelcome to Python!\n5\n50`,
        quiz: { q: "What symbol starts a comment in Python?", options: ["//", "#", "/*", "--"], answer: 1 }
      },
      {
        title: "Variables & Data Types",
        icon: "📦",
        theory: `Variables are containers that store data. In Python, you don't need to declare a type — Python figures it out!

Main data types:
• int — whole numbers (5, -3, 100)
• float — decimal numbers (3.14, -0.5)
• str — text, in quotes ("hello", 'world')
• bool — True or False only

Python uses = to assign values (not ==, which checks equality).`,
        code: `# Creating variables
name = "Alice"
age = 25
height = 5.7
is_student = True

# Printing variables
print(name)
print(age)
print(height)
print(is_student)

# Check the type
print(type(name))
print(type(age))

# String + number? Use str()
print("I am " + str(age) + " years old")`,
        output: `Alice\n25\n5.7\nTrue\n<class 'str'>\n<class 'int'>\nI am 25 years old`,
        quiz: { q: "Which data type stores True or False?", options: ["int", "str", "bool", "float"], answer: 2 }
      },
      {
        title: "Operators & Expressions",
        icon: "🔢",
        theory: `Operators let you perform operations on values.

Arithmetic: + - * / // % **
  // = floor division (no remainder)
  % = modulus (remainder only)
  ** = exponent (power)

Comparison: == != < > <= >=
  These return True or False

Logical: and, or, not
  Combine conditions together`,
        code: `# Arithmetic operators
x = 17
y = 5

print(x + y)   # Addition: 22
print(x - y)   # Subtraction: 12
print(x * y)   # Multiply: 85
print(x / y)   # Division: 3.4
print(x // y)  # Floor div: 3
print(x % y)   # Remainder: 2
print(x ** 2)  # Squared: 289

# Comparison
print(x > y)   # True
print(x == y)  # False

# Logical
print(x > 10 and y < 10)  # True`,
        output: `22\n12\n85\n3.4\n3\n2\n289\nTrue\nFalse\nTrue`,
        quiz: { q: "What does 10 % 3 return?", options: ["3", "1", "0", "3.33"], answer: 1 }
      },
      {
        title: "If / Else Conditions",
        icon: "🔀",
        theory: `Conditions let your program make decisions. Think of it like a fork in the road.

Syntax:
  if condition:
      do this
  elif other_condition:
      do this
  else:
      do this

⚠️ INDENTATION MATTERS in Python! Use 4 spaces (or 1 tab) inside blocks. Python uses whitespace, not {} like other languages.`,
        code: `age = 18

if age >= 18:
    print("You are an adult")
elif age >= 13:
    print("You are a teenager")
else:
    print("You are a child")

# Nested conditions
score = 85
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print("Your grade is:", grade)`,
        output: `You are an adult\nYour grade is: B`,
        quiz: { q: "What keyword handles additional conditions after 'if'?", options: ["else if", "elseif", "elif", "orif"], answer: 2 }
      },
      {
        title: "Loops",
        icon: "🔄",
        theory: `Loops repeat code multiple times. Two main types:

for loop — use when you know how many times to loop
  range(5) → 0,1,2,3,4
  range(1,6) → 1,2,3,4,5
  range(0,10,2) → 0,2,4,6,8

while loop — use when you loop until a condition is false
  ⚠️ Be careful of infinite loops!

break — exit loop immediately
continue — skip to next iteration`,
        code: `# For loop with range
for i in range(5):
    print("Count:", i)

# Loop through text
for char in "Python":
    print(char)

# While loop
countdown = 3
while countdown > 0:
    print("T-minus", countdown)
    countdown -= 1
print("Liftoff! 🚀")

# Break example
for num in range(10):
    if num == 5:
        break
    print(num)`,
        output: `Count: 0\nCount: 1\nCount: 2\nCount: 3\nCount: 4\nP\ny\nt\nh\no\nn\nT-minus 3\nT-minus 2\nT-minus 1\nLiftoff! 🚀\n0\n1\n2\n3\n4`,
        quiz: { q: "What does range(2, 8, 2) produce?", options: ["2,4,6,8", "2,4,6", "0,2,4,6", "2,3,4,5,6,7"], answer: 1 }
      },
    ]
  },
  {
    level: "🌿 Intermediate",
    color: "#60a5fa",
    bg: "#0c1a2e",
    topics: [
      {
        title: "Lists & Tuples",
        icon: "📋",
        theory: `Lists are ordered, changeable collections. Tuples are like lists but immutable (can't change).

Lists use [] — mutable (can add/remove/change)
Tuples use () — immutable (fixed after creation)

Indexing starts at 0!
  list[0] → first item
  list[-1] → last item
  list[1:3] → items at index 1 and 2 (slicing)

Common list methods:
  .append() .remove() .pop() .sort() .len()`,
        code: `# Creating lists
fruits = ["apple", "banana", "cherry"]
numbers = [10, 20, 30, 40, 50]

# Accessing items
print(fruits[0])      # apple
print(fruits[-1])     # cherry
print(numbers[1:4])   # [20, 30, 40]

# Modifying lists
fruits.append("mango")
fruits.remove("banana")
print(fruits)

# List operations
nums = [3, 1, 4, 1, 5, 9, 2, 6]
print(len(nums))
print(max(nums))
print(sorted(nums))

# Tuples (immutable)
point = (10, 20)
print(point[0], point[1])`,
        output: `apple\ncherry\n[20, 30, 40]\n['apple', 'cherry', 'mango']\n8\n9\n[1, 1, 2, 3, 4, 5, 6, 9]\n10 20`,
        quiz: { q: "Which is immutable — list or tuple?", options: ["List", "Tuple", "Both", "Neither"], answer: 1 }
      },
      {
        title: "Dictionaries",
        icon: "📖",
        theory: `Dictionaries store key-value pairs — like a real dictionary where you look up a word (key) to find its definition (value).

Use {} with colons: {"key": value}

Keys must be unique and immutable (usually strings or numbers). Values can be anything.

Common operations:
  dict["key"] → get value
  dict["key"] = val → set value
  dict.keys() → all keys
  dict.values() → all values
  dict.get("key", default) → safe access`,
        code: `# Creating a dictionary
person = {
    "name": "Alice",
    "age": 25,
    "city": "New York"
}

# Accessing values
print(person["name"])
print(person.get("age"))

# Adding / updating
person["email"] = "alice@example.com"
person["age"] = 26
print(person)

# Looping through dict
for key, value in person.items():
    print(f"{key}: {value}")

# Nested dictionary
student = {
    "name": "Bob",
    "grades": {"math": 90, "english": 85}
}
print(student["grades"]["math"])`,
        output: `Alice\n25\n{'name': 'Alice', 'age': 26, 'city': 'New York', 'email': 'alice@example.com'}\nname: Alice\nage: 26\ncity: New York\nemail: alice@example.com\n90`,
        quiz: { q: "How do you safely get a value that might not exist in a dict?", options: ["dict['key']", "dict.get('key')", "dict.find('key')", "dict.fetch('key')"], answer: 1 }
      },
      {
        title: "Functions",
        icon: "⚙️",
        theory: `Functions are reusable blocks of code. Define once, call many times!

def keyword creates a function.
return sends a value back to the caller.
Parameters are the inputs.
Arguments are the actual values passed in.

Types of arguments:
  • Positional — order matters
  • Keyword — use name=value
  • Default — has a fallback value
  • *args — unlimited positional
  • **kwargs — unlimited keyword`,
        code: `# Basic function
def greet(name):
    return f"Hello, {name}!"

print(greet("Alice"))
print(greet("Bob"))

# Default parameter
def power(base, exp=2):
    return base ** exp

print(power(3))      # 9 (exp defaults to 2)
print(power(3, 3))   # 27

# Multiple return values
def min_max(numbers):
    return min(numbers), max(numbers)

low, high = min_max([4, 1, 7, 2, 9])
print(f"Min: {low}, Max: {high}")

# *args — variable arguments
def total(*args):
    return sum(args)

print(total(1, 2, 3, 4, 5))`,
        output: `Hello, Alice!\nHello, Bob!\n9\n27\nMin: 1, Max: 9\n15`,
        quiz: { q: "What keyword is used to define a function?", options: ["function", "func", "def", "fn"], answer: 2 }
      },
      {
        title: "String Methods",
        icon: "✍️",
        theory: `Strings are immutable sequences of characters. Python has tons of built-in string methods.

Useful methods:
  .upper() / .lower() — change case
  .strip() — remove whitespace
  .split(x) — split into list
  .join(list) — join list into string
  .replace(old, new) — replace text
  .find(x) — find index of substring
  .startswith() / .endswith()
  .format() or f-strings (modern)`,
        code: `text = "  Hello, Python World!  "

# Clean up
print(text.strip())
print(text.strip().lower())
print(text.strip().upper())

# Split and join
words = "apple,banana,cherry"
fruits = words.split(",")
print(fruits)
print(" | ".join(fruits))

# Replace
msg = "I love Java"
print(msg.replace("Java", "Python"))

# f-strings (modern formatting)
name = "Alice"
score = 95.678
print(f"Student: {name}, Score: {score:.2f}")

# Check content
email = "user@example.com"
print(email.endswith(".com"))
print("@" in email)`,
        output: `Hello, Python World!\nhello, python world!\nHELLO, PYTHON WORLD!\n['apple', 'banana', 'cherry']\napple | banana | cherry\nI love Python\nStudent: Alice, Score: 95.68\nTrue\nTrue`,
        quiz: { q: "What does 'hello world'.split() return?", options: ["['hello world']", "['hello', 'world']", "'hello','world'", "Error"], answer: 1 }
      },
      {
        title: "File Handling",
        icon: "📁",
        theory: `Python can read and write files easily using the open() function.

Modes:
  "r" — read (default)
  "w" — write (overwrites!)
  "a" — append
  "r+" — read and write

Always use with open() — it auto-closes the file.

readline() → one line
readlines() → all lines as list
read() → entire file as string`,
        code: `# Writing a file
with open("demo.txt", "w") as file:
    file.write("Line 1: Hello\\n")
    file.write("Line 2: Python\\n")
    file.write("Line 3: File IO\\n")

print("File written!")

# Reading entire file
with open("demo.txt", "r") as file:
    content = file.read()
    print(content)

# Reading line by line
with open("demo.txt", "r") as file:
    for line in file:
        print(line.strip())

# Appending to file
with open("demo.txt", "a") as file:
    file.write("Line 4: Appended!\\n")

print("Appended successfully!")`,
        output: `File written!\nLine 1: Hello\nLine 2: Python\nLine 3: File IO\n\nLine 1: Hello\nLine 2: Python\nLine 3: File IO\nAppended successfully!`,
        quiz: { q: "Which mode appends to a file without overwriting?", options: ["w", "r", "a", "x"], answer: 2 }
      },
    ]
  },
  {
    level: "🌳 Advanced",
    color: "#f97316",
    bg: "#1c0a00",
    topics: [
      {
        title: "Object-Oriented Programming",
        icon: "🏗️",
        theory: `OOP organizes code into classes — blueprints for objects.

Class — the blueprint (e.g., Dog)
Object — an instance (e.g., my_dog)
Attributes — properties (name, breed)
Methods — behaviors (bark, fetch)

__init__ — constructor, runs when object is created
self — refers to the current instance
Inheritance — a class can inherit from another

4 Pillars: Encapsulation, Inheritance, Polymorphism, Abstraction`,
        code: `class Animal:
    def __init__(self, name, species):
        self.name = name
        self.species = species
    
    def speak(self):
        return f"{self.name} makes a sound"
    
    def __str__(self):
        return f"{self.name} ({self.species})"

# Inheritance
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name, "Dog")
        self.breed = breed
    
    def speak(self):  # Override parent method
        return f"{self.name} says: Woof!"
    
    def fetch(self, item):
        return f"{self.name} fetched the {item}!"

# Using classes
dog = Dog("Rex", "Labrador")
print(dog)
print(dog.speak())
print(dog.fetch("ball"))
print(isinstance(dog, Animal))`,
        output: `Rex (Dog)\nRex says: Woof!\nRex fetched the ball!\nTrue`,
        quiz: { q: "What is __init__ called in Python OOP?", options: ["Destructor", "Constructor", "Initializer", "Builder"], answer: 1 }
      },
      {
        title: "Error Handling",
        icon: "🛡️",
        theory: `Errors (exceptions) crash your program. Exception handling lets you deal with them gracefully.

try — code that might fail
except — what to do if it fails
else — runs if no error occurred
finally — ALWAYS runs (cleanup)

Common exceptions:
  ValueError — wrong value type
  TypeError — wrong data type
  KeyError — missing dict key
  IndexError — list index out of range
  FileNotFoundError — file missing
  ZeroDivisionError — divide by zero

raise — throw your own exception`,
        code: `# Basic try/except
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero!")

# Multiple exceptions
def safe_convert(value):
    try:
        return int(value)
    except ValueError:
        return f"'{value}' is not a number"
    except TypeError:
        return "Invalid type provided"

print(safe_convert("42"))
print(safe_convert("hello"))

# try/except/else/finally
try:
    num = int("123")
except ValueError as e:
    print(f"Error: {e}")
else:
    print(f"Success! Got: {num}")
finally:
    print("This always runs")

# Custom exceptions
class AgeError(Exception):
    pass

def set_age(age):
    if age < 0:
        raise AgeError("Age cannot be negative!")
    return age`,
        output: `Cannot divide by zero!\n42\n'hello' is not a number\nSuccess! Got: 123\nThis always runs`,
        quiz: { q: "Which block ALWAYS executes regardless of errors?", options: ["try", "except", "else", "finally"], answer: 3 }
      },
      {
        title: "List Comprehensions & Lambdas",
        icon: "⚡",
        theory: `List comprehensions are a concise way to create lists — Pythonic and fast!

Syntax: [expression for item in iterable if condition]

Lambda functions are small, anonymous one-line functions:
  lambda args: expression

map() — apply function to each item
filter() — keep items that pass a test
sorted() with key — custom sort
zip() — pair up two iterables`,
        code: `# List comprehension
squares = [x**2 for x in range(1, 6)]
print(squares)

# With condition
evens = [x for x in range(20) if x % 2 == 0]
print(evens)

# Nested comprehension
matrix = [[i*j for j in range(1,4)] for i in range(1,4)]
for row in matrix:
    print(row)

# Lambda functions
double = lambda x: x * 2
print(double(7))

# map() with lambda
nums = [1, 2, 3, 4, 5]
doubled = list(map(lambda x: x * 2, nums))
print(doubled)

# filter() with lambda
big = list(filter(lambda x: x > 10, [5, 15, 3, 20, 8, 12]))
print(big)

# sorted with key
words = ["banana", "apple", "kiwi", "cherry"]
print(sorted(words, key=lambda w: len(w)))`,
        output: `[1, 4, 9, 16, 25]\n[0, 2, 4, 6, 8, 10, 12, 14, 16, 18]\n[1, 2, 3]\n[2, 4, 6]\n[3, 6, 9]\n14\n[2, 4, 6, 8, 10]\n[15, 20, 12]\n['kiwi', 'apple', 'banana', 'cherry']`,
        quiz: { q: "What does [x*2 for x in range(3)] produce?", options: ["[0,2,4]", "[2,4,6]", "[1,2,3]", "[0,1,2]"], answer: 0 }
      },
      {
        title: "Decorators & Generators",
        icon: "🎯",
        theory: `Decorators are functions that wrap other functions to add behavior without modifying them. They use the @ symbol.

Common uses: logging, timing, authentication, caching.

Generators are functions that yield values one at a time instead of returning all at once — very memory efficient!

Use yield instead of return.
Generators are lazy — they produce values on demand.
Perfect for large datasets or infinite sequences.`,
        code: `import time

# Decorator example
def timer(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end-start:.4f}s")
        return result
    return wrapper

@timer
def slow_sum(n):
    return sum(range(n))

result = slow_sum(100000)
print(f"Sum: {result}")

# Generator
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for val in countdown(5):
    print(val, end=" ")
print()

# Infinite generator
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

fib = fibonacci()
print([next(fib) for _ in range(8)])`,
        output: `slow_sum took 0.0023s\nSum: 4999950000\n5 4 3 2 1\n[0, 1, 1, 2, 3, 5, 8, 13]`,
        quiz: { q: "What keyword makes a function a generator?", options: ["return", "yield", "generate", "produce"], answer: 1 }
      },
    ]
  },
  {
    level: "🚀 Expert",
    color: "#e879f9",
    bg: "#1a0020",
    topics: [
      {
        title: "Async Programming",
        icon: "⚡",
        theory: `Async programming allows doing multiple things concurrently without blocking.

asyncio — Python's async library
async def — defines a coroutine
await — pause and wait for async operation
asyncio.run() — run the main async function

Use cases:
  • Web requests (aiohttp)
  • Database queries
  • I/O-bound operations
  • Web scraping at scale

asyncio.gather() — run multiple tasks simultaneously`,
        code: `import asyncio

# Basic async function
async def say_hello(name, delay):
    await asyncio.sleep(delay)
    print(f"Hello, {name}!")

# Running single coroutine
async def main():
    await say_hello("Alice", 1)
    await say_hello("Bob", 0.5)

# Run concurrently (faster!)
async def main_concurrent():
    await asyncio.gather(
        say_hello("Alice", 1),
        say_hello("Bob", 0.5),
        say_hello("Charlie", 0.2)
    )

# Async with return values
async def fetch_data(url):
    await asyncio.sleep(0.1)  # Simulate network delay
    return f"Data from {url}"

async def pipeline():
    results = await asyncio.gather(
        fetch_data("api/users"),
        fetch_data("api/posts"),
        fetch_data("api/comments")
    )
    for r in results:
        print(r)

asyncio.run(pipeline())`,
        output: `Data from api/users\nData from api/posts\nData from api/comments`,
        quiz: { q: "What keyword pauses an async function to wait for a result?", options: ["pause", "wait", "await", "async"], answer: 2 }
      },
      {
        title: "Context Managers",
        icon: "🔒",
        theory: `Context managers handle setup and teardown automatically. The with statement uses them.

__enter__ — setup code (runs at start of with block)
__exit__ — cleanup code (always runs at end)

Create your own with:
  1. Class with __enter__ and __exit__
  2. @contextmanager decorator from contextlib

Use cases:
  • File handling
  • Database connections
  • Locks (threading)
  • Temporary state changes
  • Resource management`,
        code: `from contextlib import contextmanager
import time

# Custom class-based context manager
class Timer:
    def __enter__(self):
        self.start = time.time()
        print("⏱ Timer started")
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        elapsed = time.time() - self.start
        print(f"⏱ Elapsed: {elapsed:.4f}s")
        return False  # Don't suppress exceptions

# Using the context manager
with Timer() as t:
    total = sum(range(1000000))
    print(f"Sum: {total}")

# Generator-based context manager
@contextmanager
def managed_resource(name):
    print(f"Acquiring {name}")
    try:
        yield name.upper()
    finally:
        print(f"Releasing {name}")

with managed_resource("database") as res:
    print(f"Using: {res}")`,
        output: `⏱ Timer started\nSum: 499999500000\n⏱ Elapsed: 0.0412s\nAcquiring database\nUsing: DATABASE\nReleasing database`,
        quiz: { q: "Which method runs when entering a 'with' block?", options: ["__start__", "__init__", "__enter__", "__open__"], answer: 2 }
      },
      {
        title: "Metaclasses & Descriptors",
        icon: "🧬",
        theory: `Metaclasses are "classes of classes" — they control how classes are created. type is the default metaclass.

Descriptors control how attribute access works. Implement __get__, __set__, __delete__.

Property (@property) is a built-in descriptor.

These are deep Python internals, used for:
  • ORMs (like SQLAlchemy)
  • Frameworks (like Django)
  • Validation libraries
  • API design

Understanding this level = true Python mastery! 🎓`,
        code: `# Descriptor for validation
class Validator:
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return getattr(obj, f"_{self.name}", None)
    
    def __set__(self, obj, value):
        self.validate(value)
        setattr(obj, f"_{self.name}", value)
    
    def validate(self, value):
        pass

class PositiveInt(Validator):
    def validate(self, value):
        if not isinstance(value, int) or value <= 0:
            raise ValueError(f"Must be positive int, got {value}")

class Person:
    age = PositiveInt()
    
    def __init__(self, name, age):
        self.name = name
        self.age = age  # Goes through descriptor!

p = Person("Alice", 30)
print(f"{p.name} is {p.age}")

try:
    p.age = -5
except ValueError as e:
    print(f"Error: {e}")

# Metaclass example
class SingletonMeta(type):
    _instances = {}
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Config(metaclass=SingletonMeta):
    def __init__(self):
        self.debug = False

c1 = Config()
c2 = Config()
print(c1 is c2)  # True — same object!`,
        output: `Alice is 30\nError: Must be positive int, got -5\nTrue`,
        quiz: { q: "What is the default metaclass in Python?", options: ["object", "meta", "type", "class"], answer: 2 }
      },
      {
        title: "Design Patterns",
        icon: "🏛️",
        theory: `Design patterns are reusable solutions to common programming problems.

Creational (how objects are made):
  • Singleton — one instance only
  • Factory — create objects without specifying exact class
  • Builder — construct complex objects step by step

Structural (how objects are organized):
  • Decorator — add behavior dynamically
  • Adapter — make incompatible interfaces work

Behavioral (how objects communicate):
  • Observer — notify many objects of changes
  • Strategy — swap algorithms at runtime
  • Command — encapsulate actions as objects`,
        code: `from abc import ABC, abstractmethod

# Strategy Pattern
class SortStrategy(ABC):
    @abstractmethod
    def sort(self, data):
        pass

class BubbleSort(SortStrategy):
    def sort(self, data):
        arr = data.copy()
        n = len(arr)
        for i in range(n):
            for j in range(n-i-1):
                if arr[j] > arr[j+1]:
                    arr[j], arr[j+1] = arr[j+1], arr[j]
        return arr

class PythonSort(SortStrategy):
    def sort(self, data):
        return sorted(data)

class Sorter:
    def __init__(self, strategy: SortStrategy):
        self.strategy = strategy
    
    def sort(self, data):
        return self.strategy.sort(data)

# Observer Pattern
class EventSystem:
    def __init__(self):
        self._listeners = {}
    
    def on(self, event, callback):
        self._listeners.setdefault(event, []).append(callback)
    
    def emit(self, event, data=None):
        for cb in self._listeners.get(event, []):
            cb(data)

events = EventSystem()
events.on("login", lambda u: print(f"User logged in: {u}"))
events.on("login", lambda u: print(f"Sending welcome email to {u}"))
events.emit("login", "alice@example.com")

data = [64, 34, 25, 12, 22, 11, 90]
s = Sorter(PythonSort())
print(s.sort(data))`,
        output: `User logged in: alice@example.com\nSending welcome email to alice@example.com\n[11, 12, 22, 25, 34, 64, 90]`,
        quiz: { q: "Which pattern ensures only one instance of a class exists?", options: ["Factory", "Observer", "Singleton", "Adapter"], answer: 2 }
      },
    ]
  }
];

export default function PythonCourse() {
  const [selectedLevel, setSelectedLevel] = useState(0);
  const [selectedTopic, setSelectedTopic] = useState(0);
  const [quizAnswered, setQuizAnswered] = useState(null);
  const [completedTopics, setCompletedTopics] = useState(new Set());
  const [tab, setTab] = useState("theory");
  const [xp, setXp] = useState(0);
  const [particles, setParticles] = useState([]);
  const contentRef = useRef(null);

  const currentLevel = curriculum[selectedLevel];
  const currentTopic = currentLevel.topics[selectedTopic];
  const totalTopics = curriculum.reduce((s, l) => s + l.topics.length, 0);

  const handleQuiz = (idx) => {
    if (quizAnswered !== null) return;
    setQuizAnswered(idx);
    const topicKey = `${selectedLevel}-${selectedTopic}`;
    if (idx === currentTopic.quiz.answer && !completedTopics.has(topicKey)) {
      setCompletedTopics(prev => new Set([...prev, topicKey]));
      setXp(prev => prev + 50);
      spawnParticles();
    }
  };

  const spawnParticles = () => {
    const p = Array.from({length: 12}, (_, i) => ({
      id: Date.now() + i,
      x: Math.random() * 100,
      color: ["#f97316","#e879f9","#60a5fa","#4ade80","#fbbf24"][Math.floor(Math.random()*5)]
    }));
    setParticles(p);
    setTimeout(() => setParticles([]), 1500);
  };

  const selectTopic = (lIdx, tIdx) => {
    setSelectedLevel(lIdx);
    setSelectedTopic(tIdx);
    setQuizAnswered(null);
    setTab("theory");
    if (contentRef.current) contentRef.current.scrollTop = 0;
  };

  const nextTopic = () => {
    if (selectedTopic < currentLevel.topics.length - 1) {
      selectTopic(selectedLevel, selectedTopic + 1);
    } else if (selectedLevel < curriculum.length - 1) {
      selectTopic(selectedLevel + 1, 0);
    }
  };

  const topicKey = `${selectedLevel}-${selectedTopic}`;
  const isDone = completedTopics.has(topicKey);

  const progressPct = Math.round((completedTopics.size / totalTopics) * 100);

  return (
    <div style={{
      minHeight: "100vh",
      background: "#0a0a0f",
      fontFamily: "'Courier New', monospace",
      color: "#e2e8f0",
      display: "flex",
      flexDirection: "column",
      position: "relative",
      overflow: "hidden"
    }}>
      {/* Particles */}
      {particles.map(p => (
        <div key={p.id} style={{
          position: "fixed",
          left: `${p.x}%`,
          top: "50%",
          width: 10, height: 10,
          borderRadius: "50%",
          background: p.color,
          animation: "particlePop 1.5s ease-out forwards",
          zIndex: 9999,
          pointerEvents: "none"
        }}/>
      ))}

      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&family=Space+Grotesk:wght@400;700;900&display=swap');
        @keyframes particlePop {
          0% { transform: translateY(0) scale(1); opacity: 1; }
          100% { transform: translateY(-120px) scale(0); opacity: 0; }
        }
        @keyframes fadeIn { from { opacity:0; transform:translateY(8px);} to { opacity:1; transform:translateY(0);} }
        @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.6} }
        @keyframes glow { 0%,100%{box-shadow:0 0 10px currentColor} 50%{box-shadow:0 0 25px currentColor,0 0 50px currentColor} }
        .fade { animation: fadeIn 0.3s ease; }
        .topic-btn:hover { transform: translateX(4px); }
        .level-tab:hover { opacity:1 !important; }
        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-track { background: #111; }
        ::-webkit-scrollbar-thumb { background: #333; border-radius:2px; }
        pre { white-space: pre-wrap; word-break: break-word; }
      `}</style>

      {/* Header */}
      <div style={{
        padding: "16px 24px",
        borderBottom: "1px solid #1e1e2e",
        display: "flex",
        alignItems: "center",
        justifyContent: "space-between",
        background: "#0d0d15",
        position: "sticky",
        top: 0,
        zIndex: 100
      }}>
        <div style={{display:"flex",alignItems:"center",gap:12}}>
          <span style={{fontSize:28}}>🐍</span>
          <div>
            <div style={{fontFamily:"'Space Grotesk',sans-serif",fontWeight:900,fontSize:18,letterSpacing:1}}>
              PYTHON<span style={{color:"#4ade80"}}>MASTER</span>
            </div>
            <div style={{fontSize:10,color:"#666",letterSpacing:2}}>FROM ZERO TO EXPERT</div>
          </div>
        </div>
        <div style={{display:"flex",alignItems:"center",gap:20}}>
          <div style={{textAlign:"right"}}>
            <div style={{fontSize:10,color:"#666",marginBottom:4}}>PROGRESS</div>
            <div style={{
              width:120, height:6, background:"#1a1a2e", borderRadius:3, overflow:"hidden"
            }}>
              <div style={{
                width:`${progressPct}%`, height:"100%",
                background:"linear-gradient(90deg,#4ade80,#60a5fa)",
                borderRadius:3, transition:"width 0.5s ease"
              }}/>
            </div>
            <div style={{fontSize:10,color:"#666",marginTop:2}}>{completedTopics.size}/{totalTopics} topics</div>
          </div>
          <div style={{
            background:"#1a1a2e", border:"1px solid #333",
            borderRadius:8, padding:"6px 14px", textAlign:"center"
          }}>
            <div style={{fontSize:10,color:"#f97316",letterSpacing:2}}>XP</div>
            <div style={{fontWeight:700,color:"#fbbf24",fontSize:18}}>{xp}</div>
          </div>
        </div>
      </div>

      <div style={{display:"flex", flex:1, overflow:"hidden"}}>
        {/* Sidebar */}
        <div style={{
          width:260, background:"#0d0d15",
          borderRight:"1px solid #1e1e2e",
          overflowY:"auto",
          flexShrink:0
        }}>
          {curriculum.map((level, lIdx) => (
            <div key={lIdx}>
              <div style={{
                padding:"12px 16px",
                fontSize:11,
                fontWeight:700,
                color: level.color,
                letterSpacing:2,
                background:"#0a0a0f",
                borderBottom:"1px solid #1a1a2e",
                position:"sticky",
                top:0
              }}>
                {level.level}
              </div>
              {level.topics.map((topic, tIdx) => {
                const key = `${lIdx}-${tIdx}`;
                const active = selectedLevel === lIdx && selectedTopic === tIdx;
                const done = completedTopics.has(key);
                return (
                  <button
                    key={tIdx}
                    className="topic-btn"
                    onClick={() => selectTopic(lIdx, tIdx)}
                    style={{
                      width:"100%",
                      padding:"10px 16px",
                      textAlign:"left",
                      background: active ? `${level.bg}` : "transparent",
                      border:"none",
                      borderLeft: active ? `3px solid ${level.color}` : "3px solid transparent",
                      cursor:"pointer",
                      transition:"all 0.2s",
                      display:"flex",
                      alignItems:"center",
                      gap:10
                    }}
                  >
                    <span style={{fontSize:16}}>{topic.icon}</span>
                    <span style={{
                      fontSize:12,
                      color: active ? level.color : done ? "#aaa" : "#666",
                      fontFamily:"'JetBrains Mono',monospace",
                      flex:1
                    }}>
                      {topic.title}
                    </span>
                    {done && <span style={{color:"#4ade80",fontSize:12}}>✓</span>}
                  </button>
                );
              })}
            </div>
          ))}
        </div>

        {/* Main Content */}
        <div ref={contentRef} style={{flex:1, overflowY:"auto", padding:"28px 36px"}}>
          <div className="fade" key={`${selectedLevel}-${selectedTopic}`}>
            {/* Topic Header */}
            <div style={{marginBottom:24}}>
              <div style={{
                display:"inline-flex", alignItems:"center", gap:8,
                background:"#1a1a2e", border:`1px solid ${currentLevel.color}33`,
                borderRadius:6, padding:"4px 12px",
                fontSize:11, color:currentLevel.color, marginBottom:12,
                letterSpacing:2
              }}>
                {currentLevel.level}
              </div>
              <h1 style={{
                fontFamily:"'Space Grotesk',sans-serif",
                fontWeight:900, fontSize:32,
                margin:"0 0 8px",
                color:"#fff"
              }}>
                {currentTopic.icon} {currentTopic.title}
              </h1>
            </div>

            {/* Tabs */}
            <div style={{
              display:"flex", gap:4, marginBottom:24,
              borderBottom:"1px solid #1e1e2e", paddingBottom:0
            }}>
              {["theory","code","quiz"].map(t => (
                <button
                  key={t}
                  onClick={() => setTab(t)}
                  style={{
                    padding:"8px 20px",
                    background:"transparent",
                    border:"none",
                    borderBottom: tab===t ? `2px solid ${currentLevel.color}` : "2px solid transparent",
                    color: tab===t ? currentLevel.color : "#555",
                    cursor:"pointer",
                    fontSize:13,
                    fontFamily:"'JetBrains Mono',monospace",
                    fontWeight: tab===t ? 700 : 400,
                    transition:"all 0.2s",
                    textTransform:"uppercase",
                    letterSpacing:1
                  }}
                >
                  {t==="theory"?"📘 Learn":t==="code"?"💻 Code":"🧩 Quiz"}
                </button>
              ))}
            </div>

            {/* Theory Tab */}
            {tab === "theory" && (
              <div className="fade">
                <div style={{
                  background:"#0f0f1a",
                  border:"1px solid #1e1e2e",
                  borderRadius:12,
                  padding:"28px 32px",
                  lineHeight:1.9,
                  fontSize:14,
                  color:"#c8d3e0",
                  maxWidth:760
                }}>
                  {currentTopic.theory.split('\n').map((line, i) => (
                    <p key={i} style={{
                      margin: line.startsWith('•') ? "4px 0" : "10px 0",
                      paddingLeft: line.startsWith('•') ? 16 : 0,
                      color: line.startsWith('•') ? "#a0b0c0" : "#c8d3e0"
                    }}>
                      {line || <br/>}
                    </p>
                  ))}
                </div>
                <button
                  onClick={() => setTab("code")}
                  style={{
                    marginTop:20,
                    padding:"10px 24px",
                    background:currentLevel.color,
                    color:"#000",
                    border:"none",
                    borderRadius:8,
                    cursor:"pointer",
                    fontWeight:700,
                    fontFamily:"'JetBrains Mono',monospace",
                    fontSize:13
                  }}
                >
                  See Code Example →
                </button>
              </div>
            )}

            {/* Code Tab */}
            {tab === "code" && (
              <div className="fade">
                <div style={{display:"flex",gap:20,flexWrap:"wrap"}}>
                  <div style={{flex:1,minWidth:300}}>
                    <div style={{
                      background:"#0d1117",
                      border:"1px solid #2a2a3a",
                      borderRadius:"12px 12px 0 0",
                      padding:"10px 16px",
                      display:"flex",
                      alignItems:"center",
                      gap:8
                    }}>
                      <div style={{width:12,height:12,borderRadius:"50%",background:"#ff5f57"}}/>
                      <div style={{width:12,height:12,borderRadius:"50%",background:"#febc2e"}}/>
                      <div style={{width:12,height:12,borderRadius:"50%",background:"#28c840"}}/>
                      <span style={{marginLeft:8,fontSize:12,color:"#555",fontFamily:"'JetBrains Mono',monospace"}}>
                        main.py
                      </span>
                    </div>
                    <pre style={{
                      background:"#0d1117",
                      border:"1px solid #2a2a3a",
                      borderTop:"none",
                      borderRadius:"0 0 12px 12px",
                      padding:"20px 24px",
                      margin:0,
                      fontSize:13,
                      lineHeight:1.7,
                      color:"#e2e8f0",
                      fontFamily:"'JetBrains Mono',monospace",
                      overflowX:"auto"
                    }}>
                      {currentTopic.code.split('\n').map((line, i) => {
                        let color = "#e2e8f0";
                        if (line.trimStart().startsWith('#')) color = "#6a9955";
                        else if (/\b(def|class|import|from|return|if|elif|else|for|while|with|as|try|except|finally|raise|yield|async|await|and|or|not|in|is|lambda|pass|break|continue|True|False|None)\b/.test(line)) color = "#569cd6";
                        return (
                          <div key={i} style={{color, minHeight:"1.7em"}}>
                            {line.trimStart().startsWith('#')
                              ? <span style={{color:"#6a9955"}}>{line}</span>
                              : line.split(/(\b(?:def|class|import|from|return|if|elif|else|for|while|with|as|try|except|finally|raise|yield|async|await|True|False|None|print|range|len|str|int|float|list|dict|type|super)\b|"[^"]*"|'[^']*'|\d+)/).map((part, j) => {
                                  if (/^(def|class|import|from|return|if|elif|else|for|while|with|as|try|except|finally|raise|yield|async|await|True|False|None)$/.test(part))
                                    return <span key={j} style={{color:"#569cd6"}}>{part}</span>;
                                  if (/^(print|range|len|str|int|float|list|dict|type|super)$/.test(part))
                                    return <span key={j} style={{color:"#dcdcaa"}}>{part}</span>;
                                  if (/^["']/.test(part))
                                    return <span key={j} style={{color:"#ce9178"}}>{part}</span>;
                                  if (/^\d+/.test(part))
                                    return <span key={j} style={{color:"#b5cea8"}}>{part}</span>;
                                  return <span key={j}>{part}</span>;
                                })}
                          </div>
                        );
                      })}
                    </pre>
                  </div>

                  <div style={{flex:1,minWidth:280}}>
                    <div style={{
                      background:"#0a1a0a",
                      border:"1px solid #1a3a1a",
                      borderRadius:"12px 12px 0 0",
                      padding:"10px 16px",
                      display:"flex",
                      alignItems:"center",
                      gap:8
                    }}>
                      <span style={{color:"#4ade80",fontSize:13,fontFamily:"'JetBrains Mono',monospace"}}>
                        ▶ Output
                      </span>
                    </div>
                    <pre style={{
                      background:"#060f06",
                      border:"1px solid #1a3a1a",
                      borderTop:"none",
                      borderRadius:"0 0 12px 12px",
                      padding:"20px 24px",
                      margin:0,
                      fontSize:13,
                      lineHeight:1.7,
                      color:"#4ade80",
                      fontFamily:"'JetBrains Mono',monospace"
                    }}>
                      {currentTopic.output}
                    </pre>
                  </div>
                </div>

                <button
                  onClick={() => setTab("quiz")}
                  style={{
                    marginTop:20,
                    padding:"10px 24px",
                    background:currentLevel.color,
                    color:"#000",
                    border:"none",
                    borderRadius:8,
                    cursor:"pointer",
                    fontWeight:700,
                    fontFamily:"'JetBrains Mono',monospace",
                    fontSize:13
                  }}
                >
                  Take Quiz →
                </button>
              </div>
            )}

            {/* Quiz Tab */}
            {tab === "quiz" && (
              <div className="fade" style={{maxWidth:600}}>
                <div style={{
                  background:"#0f0f1a",
                  border:`1px solid ${currentLevel.color}44`,
                  borderRadius:12,
                  padding:28
                }}>
                  <div style={{
                    fontSize:11,color:currentLevel.color,
                    letterSpacing:2,marginBottom:12
                  }}>KNOWLEDGE CHECK</div>
                  <p style={{
                    fontSize:17,fontWeight:700,marginBottom:24,
                    fontFamily:"'Space Grotesk',sans-serif",
                    lineHeight:1.5
                  }}>
                    {currentTopic.quiz.q}
                  </p>
                  <div style={{display:"flex",flexDirection:"column",gap:10}}>
                    {currentTopic.quiz.options.map((opt, i) => {
                      let bg = "#1a1a2e";
                      let border = "#333";
                      let color = "#aaa";
                      if (quizAnswered !== null) {
                        if (i === currentTopic.quiz.answer) {
                          bg = "#0a2a0a"; border = "#4ade80"; color = "#4ade80";
                        } else if (i === quizAnswered && i !== currentTopic.quiz.answer) {
                          bg = "#2a0a0a"; border = "#f87171"; color = "#f87171";
                        }
                      }
                      return (
                        <button
                          key={i}
                          onClick={() => handleQuiz(i)}
                          style={{
                            padding:"12px 18px",
                            background: bg,
                            border:`1px solid ${border}`,
                            borderRadius:8,
                            color,
                            cursor: quizAnswered === null ? "pointer" : "default",
                            textAlign:"left",
                            fontFamily:"'JetBrains Mono',monospace",
                            fontSize:13,
                            transition:"all 0.2s",
                            display:"flex",
                            alignItems:"center",
                            gap:12
                          }}
                        >
                          <span style={{
                            width:24,height:24,borderRadius:"50%",
                            background:border+"33",
                            display:"flex",alignItems:"center",justifyContent:"center",
                            fontSize:11,fontWeight:700,color:border,flexShrink:0
                          }}>
                            {["A","B","C","D"][i]}
                          </span>
                          {opt}
                        </button>
                      );
                    })}
                  </div>

                  {quizAnswered !== null && (
                    <div className="fade" style={{
                      marginTop:20,
                      padding:"14px 18px",
                      background: quizAnswered === currentTopic.quiz.answer ? "#0a2a0a" : "#1a0a0a",
                      border: `1px solid ${quizAnswered === currentTopic.quiz.answer ? "#4ade80" : "#f87171"}`,
                      borderRadius:8
                    }}>
                      {quizAnswered === currentTopic.quiz.answer ? (
                        <div>
                          <span style={{color:"#4ade80",fontSize:18}}>🎉 Correct! </span>
                          <span style={{color:"#aaa",fontSize:13}}>+50 XP earned!</span>
                        </div>
                      ) : (
                        <div>
                          <span style={{color:"#f87171",fontSize:15}}>Not quite. </span>
                          <span style={{color:"#aaa",fontSize:13}}>
                            Correct: <strong style={{color:"#4ade80"}}>{currentTopic.quiz.options[currentTopic.quiz.answer]}</strong>
                          </span>
                        </div>
                      )}
                    </div>
                  )}
                </div>

                {quizAnswered !== null && (
                  <button
                    className="fade"
                    onClick={nextTopic}
                    style={{
                      marginTop:16,
                      padding:"12px 28px",
                      background:`linear-gradient(135deg, ${currentLevel.color}, ${currentLevel.color}aa)`,
                      color:"#000",
                      border:"none",
                      borderRadius:8,
                      cursor:"pointer",
                      fontWeight:700,
                      fontFamily:"'Space Grotesk',sans-serif",
                      fontSize:14
                    }}
                  >
                    Next Topic →
                  </button>
                )}
              </div>
            )}
          </div>
        </div>
      </div>
    </div>
  );
}
