```python
# Python Crash Lab — Agentic AI Foundations
# Complete each section in order. Run cells with Shift+Enter.
```

# 1. Variables and Data Types
```python
x = 42
y = 3.14
name = "Agentic AI"
print(type(x), type(y), type(name))

is_agent = True
print("Is this an AI Agent?", is_agent)
```

# Practice: change the values and inspect their types.

# 2. Lists, Dictionaries, and Loops
```python
tools = ["search", "calculator", "database"]
tools.extend(["python", "email", "weather"])

for tool in tools:
    print("Tool:", tool)

agent = {
    "name": "HelperBot",
    "version": 1.0,
    "skills": ["memory", "reasoning", "planning"],
    "framework": "LangChain"
}

agent["skills"].append("decision_making")
print(agent["name"], "skills:", agent["skills"])
print("Framework:", agent["framework"])
print("Number of tools:", len(tools))
print("Dictionary keys:", list(agent.keys()))
```

# 3. Functions and Imports
```python
def greet_agent(agent_name):
    return f"Hello, {agent_name}! Ready to build?"

def add_two_numbers(a, b):
    return a + b

def multiply_numbers(a, b):
    return a * b

print(greet_agent("Agent Alpha"))
print("Addition:", add_two_numbers(20, 30))
print("Multiplication:", multiply_numbers(6, 7))

import math
print("Square root of 16:", math.sqrt(16))
print("2 to the power of 3:", math.pow(2, 3))
```

# 4. File Handling
```python
with open("agent_notes.txt", "w", encoding="utf-8") as file:
    file.write("My first AI Agent project\n")
    file.write("Tools: Search, Calculator, Database\n")
    file.write("Goal: Learn Agentic AI\n")

with open("agent_notes.txt", "r", encoding="utf-8") as file:
    for line in file:
        print(line.strip())
```

# 5. JSON
```python
import json

agent_data = {
    "agent": "Alpha",
    "role": "assistant",
    "goals": ["plan", "analyze", "act"]
}

json_str = json.dumps(agent_data, indent=4)
print("JSON string:\n", json_str)

parsed = json.loads(json_str)
print("Agent goals:", parsed["goals"])
```

# 6. API Basics — requires internet access
```python
import requests

url = "https://api.github.com"
try:
    response = requests.get(url, timeout=15)
    print("Status:", response.status_code)
    print("Content type:", response.headers.get("content-type"))
    response.raise_for_status()
    data = response.json()
    print("GitHub API response received.")
    print("Current API URL:", data.get("current_user_url"))
except requests.exceptions.RequestException as error:
    print("API error:", error)
```

# 7. Mini-project: Agent To-Do List
```python
import json
import os

tasks = []

def add_task(task):
    if task.strip():
        tasks.append(task.strip())
        print("Task added:", task)
    else:
        print("Task cannot be empty.")

def list_tasks():
    if not tasks:
        print("No tasks available.")
        return
    print("\n--- Agent Tasks ---")
    for number, task in enumerate(tasks, start=1):
        print(f"{number}. {task}")

def remove_task(task_number):
    if 1 <= task_number <= len(tasks):
        removed = tasks.pop(task_number - 1)
        print("Removed:", removed)
    else:
        print("Invalid task number.")

def save_tasks(filename="agent_tasks.json"):
    with open(filename, "w", encoding="utf-8") as file:
        json.dump(tasks, file, indent=4)
    print("Tasks saved successfully!")

def load_tasks(filename="agent_tasks.json"):
    global tasks
    if os.path.exists(filename):
        with open(filename, "r", encoding="utf-8") as file:
            tasks = json.load(file)
        print("Tasks loaded successfully!")
    else:
        tasks = []

load_tasks()
add_task("Collect user query")
add_task("Analyze user request")
add_task("Call LLM")
add_task("Return result")
list_tasks()
remove_task(2)
list_tasks()
save_tasks()
```

# Self-check
- Can I explain the difference between a list and a dictionary?
- Can I write a function that accepts parameters and returns a value?
- Can I read and write a text file?
- Can I convert a dictionary to JSON and back?
- Can I make an HTTP GET request and inspect its response?
- Can I explain how these pieces could be used by an AI agent?

# Next lab: Connect an LLM API, define a tool, and build a simple tool-using agent.