## 🧠 Why Use a Virtual Environment?

A **virtual environment**:

* Creates an isolated Python environment for your project.
* Keeps dependencies specific to the project, avoiding conflicts with other projects or system packages.
* Makes your project easier to manage, reproduce, and deploy.

---

## ✅ Updated Step-by-Step Guide (with Virtual Environment)

---

### **Step 1: Create Your Project Folder**

Open your terminal and run:

```bash
mkdir hello_world_web
cd hello_world_web
```

---

### **Step 2: Create a Virtual Environment**

```bash
python3 -m venv venv
```

This creates a folder named `venv` with a standalone Python interpreter and environment.

---

### **Step 3: Activate the Virtual Environment**

* **Windows:**

```bash
venv\Scripts\activate
```

* **macOS/Linux:**

```bash
source venv/bin/activate
```

You should see `(venv)` appear in your terminal prompt, showing the virtual environment is active.

---

### **Step 4: Install Flask inside the Virtual Environment**

```bash
pip install flask
```

You can confirm it's installed with:

```bash
pip freeze
```

You’ll see `Flask==...` listed.

---

### **Step 5: Create `app.py`**

Create the a new file in Visual Studio Code of `app.py`.

Paste the following code:

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello, World!'

if __name__ == '__main__':
    app.run(debug=True)
```

---

### **Step 6: Run the Web Server**

While your virtual environment is active:

```bash
python3 app.py
```

You’ll see:

```
 * Running on http://127.0.0.1:5000/
```

---

### **Step 7: View in Your Browser**

Go to:

```
http://127.0.0.1:5000/
```

You’ll see:

```
Hello, World!
```

---

### Exit ###

Exit with `CTRL+C`.

Sure! Let's break down the Flask **"Hello, World!"** code line by line and explain what each part does:

---

```python
from flask import Flask
```

* This imports the `Flask` class from the `flask` module.
* `Flask` is the main class that acts as your web application.

---

```python
app = Flask(__name__)
```

* Here, you're **creating a Flask app instance**.
* `__name__` is a special Python variable. It gets the name of the current module.
* Flask uses this to know where to find things like templates or static files.
* This line initializes your web app.

---

```python
@app.route('/')
```

* This is a **decorator** that tells Flask:

  * “When someone visits the `/` URL (i.e., the homepage), call the function below.”
* `@app.route()` is how Flask maps URLs to functions.

---

```python
def hello():
    return 'Hello, World!'
```

* This function is called when someone visits `http://localhost:5000/`.
* It returns the string `'Hello, World!'`, which Flask sends as an HTTP response to the browser.

---

```python
if __name__ == '__main__':
    app.run(debug=True)
```

* This block ensures that the app only runs if the script is **executed directly** (not imported as a module elsewhere).
* `app.run()` starts the development server.
* `debug=True`:

  * Enables **debug mode**.
  * Automatically reloads the server when you make changes.
  * Shows helpful error messages in the browser.

---

### 🧠 Summary

| Part                  | Purpose                                   |
| --------------------- | ----------------------------------------- |
| `Flask(__name__)`     | Creates the web app                       |
| `@app.route('/')`     | Sets up a route (URL)                     |
| `def hello()`         | Handles requests to `/`                   |
| `app.run(debug=True)` | Starts the dev server with debug features |

---

Let me know if you want to see how to add routes for other pages, return HTML, or use templates!


### ✅ Bonus Tips

* To **deactivate** the virtual environment:

  ```bash
  deactivate
  ```

* To **save your dependencies**, run:

  ```bash
  pip freeze > requirements.txt
  ```

  Later, anyone can recreate your environment with:

  ```bash
  pip install -r requirements.txt
  ```

