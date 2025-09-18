# 🔐 Password Manager (Day 30 - Python Bootcamp)

This is my **Day 30 Python Bootcamp project** 🚀
It is a **Password Manager** built with **Tkinter**, **Random**,
**JSON**, and **Pyperclip**.

Compared to the previous version (Day 29, which saved data in a `.txt`
file), this one now uses a **JSON database** 📂 for better structure and
reliability. I also added **exception handling** ⚠️ to make the app more
robust.

---

## 📌 Features

- 🔑 **Generate secure random passwords** (letters, numbers, and
  symbols).
- 📋 **Automatically copy passwords** to your clipboard.
- 📝 **Save website, email/username, and password** into a local JSON
  file (`data.json`).
- 🔎 **Search functionality**: Look up saved credentials by website
  name.
- ⚠️ **Validation & Error Handling**:
  - ❌ Warns you if fields are empty.
  - 📂 Handles missing files (`FileNotFoundError`).
  - 🔍 Handles missing entries (`KeyError`).
- 🖥️ **User-friendly Tkinter GUI** with labels, entry fields, and
  buttons.

---

## 🛠️ Code Overview

### 1. **Imports**

```python
from tkinter import *
from tkinter import messagebox
import random
import pyperclip
import json
```

---

### 2. **Password Generator 🔑**

- Generates strong passwords with:
  - 8--10 random letters
  - 2--4 random symbols
  - 2--4 random numbers
- Uses **list comprehensions** and `random.choice()`.
- Shuffles the list for extra randomness.
- Inserts the password into the input field and copies it to the
  clipboard.

```python
letters_list = [random.choice(letters) for _ in range(nr_letters)]
# ...
random.shuffle(password_list)
password = "".join(password_list)
password_entry.insert(0, password)
pyperclip.copy(password)
```

---

### 3. **Saving Passwords 💾**

- Collects website, email, and password from inputs.
- Validates that fields aren't empty.
- Asks for confirmation ✅ before saving.
- Saves data into `data.json` in structured dictionary format.

```python
new_data = {
    website_input: {
        "Email": email_input,
        "Password": password_input
    }
}
try:
    with open("data.json", "r") as data_file:
        data = json.load(data_file)
except FileNotFoundError:
    with open("data.json", "w") as data_file:
        json.dump(new_data, data_file, indent=4)
else:
    data.update(new_data)
    with open("data.json", "w") as data_file:
        json.dump(data, data_file, indent=4)
```

---

### 4. **Searching Passwords 🔍**

- User enters a website name → program looks it up in `data.json`.
- If found → shows saved **Email/Username and Password**.
- If not found → shows an error message ❌.
- If file doesn't exist → shows "No Data File Found."

```python
try:
    with open("data.json", "r") as data_file:
        data = json.load(data_file)
        details = data[website_input]
except FileNotFoundError:
    messagebox.showinfo(title="Error", message="No Data File Found.")
except KeyError:
    messagebox.showinfo(title="Error", message="No details for this website.")
else:
    messagebox.showinfo(title=website_input, message=f"Email: {details['Email']}\nPassword: {details['Password']}")
```

---

### 5. **User Interface 🎨**

- **Canvas**: Displays a logo (`logo.png`).
- **Labels**: Website, Email/Username, Password.
- **Entries**: Input fields.
- **Buttons**:
  - _Generate Password_ → calls `generate_password()`
  - _Add_ → calls `save()`
  - _Search_ → calls `find_password()`

---

## 📂 Files

- `main.py` → The main program.
- `data.json` → Stores saved credentials in dictionary format.
- `logo.png` → Logo displayed in the GUI.

---

## 🧠 Learning Reflection

- Learned how to use **JSON 📂 for structured data storage** instead
  of plain text.
- Improved error handling with **try/except** ⚠️ (`FileNotFoundError`,
  `KeyError`).
- Added **search functionality 🔍** to retrieve saved credentials.
- Practiced **Tkinter layout management 🎨** and **form validation**.
- Enhanced project realism 💡 --- this feels closer to a real password
  manager app.
