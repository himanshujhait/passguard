🔐 PassGuard

> My first project: a Python password strength checker, built to learn Git, Github and better Python.

![Python](https://img.shields.io/badge/Python-3.6%2B-blue)
![Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen)
![Project](https://img.shields.io/badge/Project-First%20One-orange)


---

## 🧠 What I Learned

> Building PassGuard taught me more than just reading tutorials. Here is what I picked up along the way.

### 🐍 Python: Concepts I Practiced

| Concept | In simple words | Where I used it |
|---|---|---|
| `input()` and `print()` | Take text from the user and show output | Taking the password and showing the results |
| `if / elif / else` | Make decisions in code | Length bands and result bands |
| `for` loops and `range()` | Repeat a step many times | Checking every character, and finding 3 repeated characters in a row |
| String methods: `isupper()`, `islower()`, `isnumeric()`, `strip()` | Check what type a character is, or clean up text | Checking character types, cleaning lines from the file |
| `string.punctuation` | A ready-made list of all special characters | Detecting special characters |
| `set()` | Keeps only unique items | Counting distinct characters |
| File handling: `with open(...)`, `readlines()` | Open a file safely and read its lines | Reading `commonpass.txt` |
| f-strings | Put variables inside text easily | Printing the final rating |

### 🌱 Git and GitHub: Skills I Practiced

- 📁 **Creating a repository and adding project files:** a folder on GitHub that holds my project
- 🔗 **Connecting my GitHub project using Git:** linking my computer's folder to the GitHub repo
- 💾 **Making commits with clear messages:** saving snapshots of my work with meaningful notes
- 🚀 **Pushing code from my computer to GitHub:** uploading my latest work
- 📝 **Writing a README:** so other people can understand and run my project
- 🔀 **Creating Pull Requests:** proposing my changes on GitHub so they can be reviewed before merging
- 🌿 **Merging two branches:** combining work from different branches into one
- ➕ **...and many more** as I keep exploring Git and GitHub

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

📬 Author
Himanshu GitHub: @himanshujhait
________________________________________
⭐ If you liked this beginner project, a star would make my day!


