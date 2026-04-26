# 🏦 Writeup: Bank of AC


**Category:** MISC 
**Solver:** Madeiane
## 📜 Challenge Description

> The Bank of AC is gone. Its doors are closed, its ledgers are missing, and every public trace of the old branch vanished overnight. Former clients say the vaults used to open from a plain web page, but the https://bank-of-ac.github.io/ now answers with silence.

---

## 🔍 Initial Analysis 

Reading the description and analyzing the URL (`https://bank-of-ac.github.io/`), it is clear that the site was hosted for free using the **GitHub Pages** platform. 

My first instinct was to investigate the underlying source code. So, I searched for the public repository associated with this site: `https://github.com/bank-of-ac/bank-of-ac.github.io`. I was hoping to find a commit history where the author might have accidentally uploaded and then deleted sensitive information or even the flag. 

Unfortunately, this approach turned out to be a *rabbit hole*. The current source code contained nothing useful.

## 💡 Vulnerability & Solution

Rereading the description carefully, one clue stands out: *"every public trace of the old branch vanished overnight"*. This suggests that the information existed on the site in the past but was recently deleted entirely.

When dealing with websites that have changed content, been deleted, or gone offline (returning a 404 error), the best tool is the internet's "time machine": **The Wayback Machine** (Internet Archive). 

This service creates "snapshots" of web pages over time, saving the content exactly as it looked at that specific moment.

### Exploitation Steps:

1. I navigated to the **[Wayback Machine](https://web.archive.org/)** platform.
2. In the search bar, I entered the target web address: `https://bank-of-ac.github.io/` to see if the archive saved the site before it was taken down.
3. On the displayed calendar, I noticed there was a single valid snapshot, saved on **March 11th**.
4. Accessing that snapshot from March 11th, I was redirected to an older, fully functional version of the site. There, the flag was clearly displayed.

![alt text](bank.png)

## 🚩 Flag

`CTF{dc04c2197802d1375a3ddd78b66c0cf6b194ef645ecb657e505e555c9e121075}`

