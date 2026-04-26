#  Writeup: 8bit quest


**Category:** WEB 
**Solver:** ItzSpite
## 📜 Challenge Description

> Every chamber redraws itself in chunky colors, torches blink in strange patterns, and the doors never seem to lead where they should. Somewhere past the false halls and looping corridors, the princess is waiting in a room the palace refuses to show. Read what the rooms are trying to say, and find the hidden chamber before the last light goes out.

---

## 🔍 Initial Analysis 

At first glance, the website appeared to be a simple navigation system between rooms. Each room had a URL format like: `<base_url>/<number_hash>`. However, the key observation was that each room visually contained **8 torches**, each either lit or unlit. This immediately suggested a **binary encoding system**.

After further inspection, it became clear that:
* Each room corresponds to an **8-bit binary value**.
* That means there are only **256 unique rooms** (2⁸).
* Even if the room number appears large (e.g., room 1430), it still maps back to one of these 256 binary configurations.

This hinted that the numbering system was misleading, and the real structure was **binary-based**.

## 💡 Vulnerability & Solution

I wrote a script to crawl and map out the rooms based on their binary representations printing out the letters showed on each unique page in order (0-255).
```python
import requests
from bs4 import BeautifulSoup
from urllib.parse import urljoin
from collections import defaultdict

BASE_URL = "URL_HERE"

def crawl_maze():
    session = requests.Session()
    start = BASE_URL + "/"
    stack = [start]
    visited = set()
    rooms = {}
    graph = defaultdict(list)

    print("[*] Crawling maze...")

    while stack:
        url = stack.pop()
        rid = url.split("/")[-1] or "START"

        if rid in visited:
            continue
        visited.add(rid)

        r = session.get(url)
        if r.status_code != 200:
            continue

        soup = BeautifulSoup(r.text, "html.parser")
        glyph = soup.find(class_="salt-glyph")
        torch = soup.find(class_="torches")
        
        glyph_text = glyph.text.strip() if glyph else ""

        torch_val = None
        if torch:
            bits = "".join("1" if "is-lit" in t.get("class", []) else "0"
                           for t in torch.find_all("span", class_="torch"))
            torch_val = int(bits, 2) if bits else None

        rooms[rid] = {
            "glyph": glyph_text,
            "torch": torch_val
        }

        for d in soup.find_all("a", class_="door"):
            nxt = urljoin(BASE_URL, d.get("href"))
            nid = nxt.split("/")[-1]
            graph[rid].append(nid)
            if nid not in visited:
                stack.append(nxt)

    print(f"[*] Rooms: {len(rooms)} | Graph edges: {sum(len(v) for v in graph.values())}")
    return rooms

def get_torch_message(rooms):
    order = sorted(rooms.keys(), key=lambda r: rooms[r]["torch"] or 0)
    return "".join(rooms[r]["glyph"] for r in order)

if __name__ == "__main__":
    rooms = crawl_maze()
    message = get_torch_message(rooms)
    
    print(message)
```


Once all unique room states were collected and ordered properly, they revealed the following message:

```
I AM WRITING THIS SPECIFIC SENTENCE TO INFORM YOU THAT THE CRYPTOGRAPHIC SALT YOU NEED TO USE FOR YOUR CURRENT APPLICTIONS IS EXACTLY PRINESSBITS,AND I AM ADDING THE REST OF THIS TEXT WITH EXTRA WORDS TO ENSURE IS HITS EXACTLY TWO HUNDRD FIFTY FOUR.
```

Now that the salt was known, we need to traverse the castle using:

`room_hash = hash(room_number + salt)`

So the goal became to brute-force room numbers until we find one that corresponds to the flag room.


```python
import requests
import hashlib

BASE_URL = "URL_HERE"
SALT = "PRINCESSBITS"

def find_flag():
    print(f"[*] Hunting for the hidden chamber using salt '{SALT}'...")
    session = requests.Session()
    
    for i in range(2000):
        payload = f"{i}{SALT}"
        h = hashlib.sha256(payload.encode()).hexdigest()
        url = f"{BASE_URL}{h}"
        
        try:
            r = session.get(url, timeout=3)
            
            # Look directly for the flag format
            if r.status_code == 200 and "CTFAC{" in r.text:
                print(f"\n[+] SUCCESS! Found the hidden chamber: Room {i}")
                print(f"[+] Payload used: {payload}")
                print(f"[+] URL: {url}")
                
                # Extract and print just the flag
                start_idx = r.text.find("CTFAC{")
                end_idx = r.text.find("}", start_idx) + 1
                flag = r.text[start_idx:end_idx]
                
                print(f"\n[🏆] FLAG: {flag}\n")
                return
                
        except requests.RequestException:
            pass # Ignore connection drops and keep going
            
        if i % 200 == 0 and i > 0:
            print(f"[*] Checked up to room {i}...")

    print("[-] Exploit finished. Flag not found.")

if __name__ == "__main__":
    find_flag()
```
![alt text](image.png)

## 🚩 Flag

`CTFAC{97d1d463deca99964cbc7a649d9ffc1a675e1f2bfe5cfc52fb461a954bce769d}`

