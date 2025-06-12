To further improve code reusability and cleanliness, we’ll **extract repeated parts** (like the header and footer) into **partials**—small reusable templates that you can include in multiple pages.

In Flask/Jinja2, this is typically done with `{% include %}`.

---

## ✅ Step-by-Step: Add Partials (Header & Footer)

---

### 🗂 Updated Project Structure

```
hello_world_web/
├── app.py
├── venv/
├── static/
│   ├── css/
│   └── images/
└── templates/
    ├── base.html
    ├── hello.html
    ├── about.html
    └── partials/
        ├── header.html   <-- New partial
        └── footer.html   <-- New partial
```

---

### **1. Create the `partials/` Folder**

In your `templates` directory:

```bash
mkdir templates/partials
```

---

### **2. Create `header.html` Partial**

**`templates/partials/header.html`**

```html
<nav>
    <a href="/">Home</a> |
    <a href="/about">About</a>
</nav>
<hr>
```

---

### **3. Create `footer.html` Partial**

**`templates/partials/footer.html`**

```html
<hr>
<footer>
    <p>&copy; {{ current_year }} My Flask App</p>
</footer>
```

You’ll need to pass `current_year` from your route, which we’ll do shortly.

---

### **4. Update `base.html` to Use Includes**

**`templates/base.html`**

```html
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}My Flask App{% endblock %}</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/styles.css') }}">
</head>
<body>

    {% include 'partials/header.html' %}

    {% block content %}{% endblock %}

    {% include 'partials/footer.html' %}

</body>
</html>
```

---

### **5. Update `app.py` to Pass `current_year`**

**Option 1: Pass it manually to each route**

Update `app.py`:

```python
from flask import Flask, render_template
from datetime import datetime

app = Flask(__name__)

@app.route('/')
def hello():
    return render_template(
        'hello.html',
        name='World',
        current_year=datetime.now().year
    )

@app.route('/about')
def about():
    return render_template(
        'about.html',
        title='About',
        description='This is a simple Flask web app.',
        current_year=datetime.now().year
    )

if __name__ == '__main__':
    app.run(debug=True)
```

**Option 2 (Better): Use a Context Processor to Inject Globally**

Add this to `app.py` instead of passing `current_year` to every route:

```python
@app.context_processor
def inject_globals():
    return {'current_year': datetime.now().year}
```

Now `{{ current_year }}` is available in *all* templates automatically.

---

### ✅ Result

* **Header and footer** are defined once but used everywhere.
* DRY (Don't Repeat Yourself) code structure.
* Cleaner, easier to maintain templates.


