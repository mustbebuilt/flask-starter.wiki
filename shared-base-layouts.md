Creating a **shared base layout** helps you **avoid repeating common HTML structure** (like headers, footers, CSS links, nav bars) across your pages. This is a key feature of Flask’s **Jinja2 templating engine**, using **template inheritance**.

---

## ✅ Step-by-Step: Add a Shared Base Layout in Flask

---

### 🗂 Updated Project Structure

```
hello_world_web/
├── app.py
├── venv/
├── static/
│   ├── css/
│   │   └── styles.css
│   └── images/
│       └── flask-logo.png
└── templates/
    ├── base.html       <-- Shared layout
    ├── hello.html      <-- Extends base
    └── about.html      <-- Extends base
```

---

### **1. Create `base.html`**

**`templates/base.html`**

```html
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}My Flask App{% endblock %}</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/styles.css') }}">
</head>
<body>
    <nav>
        <a href="/">Home</a> |
        <a href="/about">About</a>
    </nav>
    <hr>

    {% block content %}
    <!-- Page-specific content goes here -->
    {% endblock %}
</body>
</html>
```

---

### **2. Update `hello.html` to Extend `base.html`**

**`templates/hello.html`**

```html
{% extends "base.html" %}

{% block title %}Home{% endblock %}

{% block content %}
    <h1>Hello, {{ name }}!</h1>
{% endblock %}
```

---

### **3. Update `about.html` to Extend `base.html`**

**`templates/about.html`**

```html
{% extends "base.html" %}

{% block title %}About{% endblock %}

{% block content %}
    <h1>{{ title }}</h1>
    <p>{{ description }}</p>
    <img src="{{ url_for('static', filename='images/flask-logo.png') }}" alt="Flask Logo">
{% endblock %}
```

---

### 🔍 How Template Inheritance Works

| Block Name                  | Used For                               |
| --------------------------- | -------------------------------------- |
| `{% block title %}`         | Sets the page title in the browser tab |
| `{% block content %}`       | Injects unique content for each page   |
| `{% extends "base.html" %}` | Inherits from the shared base layout   |

---

### ✅ Now You Have:

* A consistent **layout and navigation** across all pages.
* Just the **unique content** written in each page template.
* Centralized styling, scripts, headers, and links in `base.html`.


