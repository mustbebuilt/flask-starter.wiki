Adding a **template** lets you return **HTML** instead of plain text. Flask uses the **Jinja2 templating engine**, which is built in.

Update your "Hello, World!" Flask app to use a template.

---

## ✅ Updated Project Structure

```
hello_world_web/
├── app.py
├── venv/              # virtual environment
└── templates/
    └── hello.html     # HTML template
```

---

## 🧾 Step-by-Step Instructions

---

### **1. Create a `templates` Folder**

Flask looks for templates in a folder named `templates` by default.

```bash
mkdir templates
```

---

### **2. Create a Template File**

Inside the `templates` folder, create `hello.html`:

**`templates/hello.html`**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Hello</title>
</head>
<body>
    <h1>Hello, {{ name }}!</h1>
</body>
</html>
```

* `{{ name }}` is a Jinja2 placeholder that Flask will replace with a variable.

---

### **3. Update `app.py`**

**`app.py`**

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def hello():
    return render_template('hello.html', name='World')

if __name__ == '__main__':
    app.run(debug=True)
```

---

### 🔍 What Changed?

| Code                 | Explanation                                             |
| -------------------- | ------------------------------------------------------- |
| `render_template()`  | Loads and renders the `hello.html` file                 |
| `name='World'`       | Passes `'World'` to the template as the `name` variable |
| `{{ name }}` in HTML | Gets replaced with `"World"` in the final HTML          |

---

### ✅ Result

Visit:

```
http://127.0.0.1:5000/
```

You’ll see:

**Hello, World!** (in an HTML page)


