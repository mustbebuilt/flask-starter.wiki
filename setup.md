### 🔧 Prerequisites

* Python installed (3.7 or higher recommended)
* Basic command-line knowledge

### **Step 1: Install Flask**

Open your terminal or command prompt and run:

```bash
pip install flask
```

---

### **Step 2: Create Your Project Folder**

Create a new directory for your project:

```bash
mkdir hello_world_web
cd hello_world_web
```

---

### **Step 3: Create a Python File**

Create a new Python file, e.g., `app.py`:

```bash
touch app.py  # On Linux/macOS
# OR
notepad app.py  # On Windows
```

---

### **Step 4: Write the Flask Code**

Paste the following code in `app.py`:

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

### **Step 5: Run the Web Server**

In your terminal, run:

```bash
python app.py
```

You should see output like:

```
 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```

---

### **Step 6: View in Browser**

Open your browser and go to:

```
http://127.0.0.1:5000/
```

You’ll see:

```
Hello, World!
```

---

### ✅ Bonus: Project Structure (Optional)

```
hello_world_web/
├── app.py
```

---

Let me know if you want to expand this to use HTML templates or host it online!
