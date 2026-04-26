#  Writeup: palimpsest

**Category:** WEB 
**Solver:** ItzSpite
## 📜 Challenge Description

> Welcome to the Palimpsest Document Service, where we archive every single revision of your files. Upload your payloads, browse the version history, and track exactly how your documents evolve over time.
>But in an archiving pipeline with this many moving parts, the final draft rarely tells the whole story. Can you read between the layers and uncover the hidden ink?

---

## 🔍 Initial Analysis 

Reading through the provided frontend code (`app.js`), I focused on how the application structured and handled document data. By inspecting the raw JSON payloads interacting with the API, two fields immediately stood out as highly suspicious: a `yaml` field and a `script` field containing a custom Domain Specific Language (DSL). 

The real smoking gun appeared when I intercepted an unredacted, raw document payload from the API. Inside the `script` field was a test string running `system('id')`. This made the objective crystal clear: the challenge wasn't just about reading hidden files; it was explicitly begging for **Remote Code Execution (RCE)** by exploiting how the backend parsed and evaluated these data fields.

## 💡 Vulnerability & Solution

Knowing the target vectors were the `yaml` and `script` fields, the goal was to figure out how the backend parsed them. 

It turned out the backend was written in Python and suffered from **Unsafe YAML Deserialization**. By using a vulnerable parsing method (like PyYAML's default `load()` function instead of `safe_load()`), the server allowed attackers to instantiate arbitrary Python objects and run system commands.

### Exploitation Steps:

1. I crafted a custom JSON payload designed to exploit the PyYAML vulnerability.

2. I used the `!!python/object/apply` tag to call the `subprocess.getoutput` module, which allows shell commands to be executed on the server.

3. I uploaded the following payload to list the directory contents and print the flag:

```json
{
  "author": "ItzSpite",
  "yaml": "flag_leak: !!python/object/apply:subprocess.getoutput [\"ls -la /app/ && cat /app/*flag* || env\"]",
  "script": "render {\ntext: \"flag\"\n}"
}
```

![alt text](image.png)

## 🚩 Flag

`CTFAC{068be370859159696fed9cdad7fc763a5d39c0e3acf0ebf763d2a95e6a6be627}`

