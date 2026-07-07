# python-one-liners
A collection of clean, efficient, and robust Python one-liners for everyday programming challenges.
# Python One-Liners 🐍

Welcome to a curated collection of clean, efficient, and robust Python one-liners. This repository is dedicated to minimizing lines and maximizing logic, showcasing how complex data manipulation, string filtering, and mathematical operations can be elegantly packed into a single line of Python code.

Inspired by *The Zen of Python*—specifically that **"Simple is better than complex"** and **"Readability counts"**—these solutions span pure Python, list comprehensions, lambda expressions, and advanced NumPy broadcasting.

---

## 🚀 Featured One-Liners Showcase

Here are a few highlights of the solutions included in this repository:

### 1. Conditional Dictionary & List Comprehensions
Filter a dictionary of employees based on their salaries and return customized outputs inline.
```python
# Filter and map dictionary data seamlessly
above10k = [{x: y} for x, y in employees.items() if y >= 100000]

find = lambda text, query: text[text.find(query)-18 : text.find(query)+18] if query in text else -1
newprice = [[x[i] for i in range(1, len(x), 2)] for x in price]
temp.reshape(3, 7)[:, 6] = np.average(temp.reshape(3, 7)[:, :6], axis=1)

git clone [https://github.com/sakshamdubey-byte/python-one-liners.git](https://github.com/sakshamdubey-byte/python-one-liners.git)

cd python-one-liners
jupyter notebook python_one_liners.ipynb
