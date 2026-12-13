🔐 PassGuard

> My first project: a Python password strength checker, built to learn Git, Github and better Python.

![Python](https://img.shields.io/badge/Python-3.6%2B-blue)
![Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen)
![Project](https://img.shields.io/badge/Project-First%20One-orange)


---

## 🎯 Why I Built This

This is the **first project I ever put on GitHub**. I made it for two reasons:

1. **To understand Git and GitHub:** creating a repo, committing, pushing and writing a README.
2. **To get better at Python:** practicing strings, loops, conditions and file handling on something real.

I picked a password checker because it is small enough to finish, but has enough logic to learn from.

---

## 📖 What It Does

You type a password. PassGuard tells you:

- which checks your password **passed** ✅
- what you should **improve**
- a final **score out of 10** with a rating from *Very Weak* to *Perfect*

It uses only Python's standard library, so there is nothing extra to install.

---

## 📸 Demo

```text
 ===========================WELCOME TO PASSWORD CHECKER==================================

Enter your pass: Hello@World2024
len    passed✅
uppercase    passed✅
lowercase    passed✅
Numeric    passed✅
special_char    passed✅
No_common_pass    passed✅
Avoid repetition in password

..........................................................................

STRONG PASSWORD 🙂
RATE=8/10
================================THANKS FOR USING================================
```

---

## ✨ Features

- Checks **length** (short, ok, good, best)
- Checks for **uppercase**, **lowercase**, **numbers** and **special characters**
- Compares the password with a list of **1000 commonly used passwords**
- Detects **repeated characters**
- Gives a **suggestion** for every failed check
- Shows a **final rating** with an emoji

---

## 🧠 What I Learned

### Python concepts I practiced

| Concept | Where I used it |
|---|---|
| `input()` and `print()` | Taking the password and showing results |
| `if / elif / else` | Length bands and result bands |
| `for` loops and `range()` | Checking every character, and finding 3 repeated characters in a row |
| String methods (`isupper()`, `islower()`, `isnumeric()`, `strip()`) | Checking character types, cleaning lines from the file |
| `string.punctuation` | Detecting special characters |
| `set()` | Counting distinct characters |
| File handling (`with open(...)`, `readlines()`) | Reading `commonpass.txt` |
| f-strings | Printing the final rating |

### Git and GitHub skills I practiced

- Creating a repository and adding project files
- Making commits with clear messages
- Pushing code from my computer to GitHub
- Writing a README so other people can understand and run my project

The basic workflow I follow:

```bash
git add .
git commit -m "Describe what I changed"
git push
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.6 or newer. Check with:

```bash
python --version
```

### Installation

1. Clone the repository

```bash
git clone https://github.com/himanshujhait/passguard.git
```

2. Go into the project folder

```bash
cd passguard
```

3. Run the program

```bash
python pass.py
```

> ⚠️ Run it **from inside the project folder**, because the program looks for `commonpass.txt` in the folder you run it from.

---

## 💻 Usage

1. Run `python pass.py`
2. Type a password when asked
3. Read the checklist and the final score

### Sample results (tested by me)

| Password | Score | Rating |
|---|---|---|
| `abc` | 0/10 | Very Weak |
| `password` | -4/10 | Very Weak |
| `Hello@World2024` | 8/10 | Strong |
| `Zq7@Lm4#Rt9!Kp2w` | 10/10 | Perfect |

---

## 📊 How the Score Works

The maximum score is **10**. The score can go **below zero** when a password fails many checks.

| Check | If passed | If failed |
|---|---|---|
| Length under 10 | | -1 |
| Length 10 to 12 | 0 | |
| Length 13 to 14 | +2 | |
| Length 15 or more | +3 | |
| Has an uppercase letter | +1 | -1 |
| Has a lowercase letter | +1 | -1 |
| Has a number | +1 | -1 |
| Has a special character | +1 | -1 |
| Not in the common-password list | +2 | -2 |
| No heavy repetition | +1 | -1 |

**"No heavy repetition"** means two things are both true:

1. No character appears 3 times in a row (like `aaa`)
2. The number of distinct characters is within 3 of the password length

### Rating bands

| Score | Rating |
|---|---|
| 3 or less | VERY WEAK PASSWORD ☹️ |
| 4 to 6 | WEAK PASSWORD 🥲 |
| 7 to 9 | STRONG PASSWORD 🙂 |
| 10 or more | THAT'S A PERFECT PASSWORD 😇 |

---

## 📁 Project Structure

```text
passguard/
├── pass.py          # The whole program: input, scoring and output
├── commonpass.txt   # 1000 common passwords, one per line
└── README.md        # You are here
```

---

## ⚠️ What Is Not Perfect Yet

Since this is a learning project, here is what I already know needs work:

- The password is **visible on screen** while typing (I used `input()`). Please don't test your real passwords.
- The common-password check is an **exact match**, so `password` is caught but `Password` is not.
- The common list has only **1000 entries**.
- The repetition rule is rough. Normal repeated letters (like the two `l`s in `Hello`) can cost a point.
- If `commonpass.txt` is missing, the program crashes with `FileNotFoundError`.
- The file name `pass.py` cannot be imported by other Python files, because `pass` is a reserved word in Python.

---

## 🗺 Next Steps (My Learning Plan)

- [ ] Hide the password while typing using `getpass`
- [ ] Move the code into functions so it can be reused
- [ ] Handle a missing `commonpass.txt` with a friendly message
- [ ] Rename `pass.py` to `passguard.py`
- [ ] Use clearer variable names
- [ ] Learn to write unit tests and add some
- [ ] Use a larger common-password list
- [ ] Improve the repetition rule

---

## 🙏 Feedback

I'm still learning, so suggestions, code reviews and tips are very welcome. You can open an **Issue** or send a **Pull Request**.

---

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

## 📬 Author

**Himanshu**
GitHub: [@himanshujhait](https://github.com/himanshujhait)

---

⭐ If you liked this beginner project, a star would make my day!


> My first project: a Python password strength checker, built to learn Git, Github and better Python.

![Python](https://img.shields.io/badge/Python-3.6%2B-blue)
![Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen)
![Project](https://img.shields.io/badge/Project-First%20One-orange)


---

 ## 🎯 Why I Built This
