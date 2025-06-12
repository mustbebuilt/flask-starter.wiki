Let's now **add an "About" page** to your Flask app using the same templating system. This will demonstrate routing, templates, and passing data to HTML.

---

## ✅ Updated Project Structure

```
hello_world_web/
├── app.py
├── venv/
└── templates/
    ├── hello.html
    └── about.html      <-- New template for the About page
```

---

## 🧾 Step-by-Step Instructions

---

### **1. Add a New Route in `app.py`**

Open `app.py` and update it to include an `about` route:

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def hello():
    return render_template('hello.html', name='World')

@app.route('/about')
def about():
    return render_template('about.html', title='About', description='This is a simple Flask web app.')

if __name__ == '__main__':
    app.run(debug=True)
```

---

### **2. Create the `about.html` Template**

Create a new file inside the `templates` folder called `about.html`.

**`templates/about.html`**

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ title }}</title>
</head>
<body>
    <h1>{{ title }}</h1>
    <p>{{ description }}</p>
    <a href="/">Back to Home</a>
</body>
</html>
```

---

### 🔍 What’s Happening?

| Template Variable   | Value Passed From Flask             |
| ------------------- | ----------------------------------- |
| `{{ title }}`       | `'About'`                           |
| `{{ description }}` | `'This is a simple Flask web app.'` |

---

### ✅ Running Your App

1. Make sure your virtual environment is activated:

   ```bash
   source venv/bin/activate   # macOS/Linux
   venv\Scripts\activate      # Windows
   ```

2. Run the app:

   ```bash
   python app.py
   ```

3. In your browser, visit:

   * Home: `http://127.0.0.1:5000/`
   * About: `http://127.0.0.1:5000/about`

---

### 🎉 You Now Have:

* A **Home page** using `hello.html`
* An **About page** using `about.html`
* Clean separation of logic (in Python) and presentation (in HTML)

