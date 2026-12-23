\# OverTheWire: Bandit, Level 7 → 8



\## Goal

To find the password which is next to the word `millionth`.



\## Approach

I used the `grep` command and referred to its manual page.



\## Steps

1\. `man grep`: checked how to use it.

2\. `grep millionth data.txt`: searched for the word in the file and got the password with ease.



\## What didn't work

None.



\## Solution

Use `grep <string> <filename>` to find the line with the word.



\## What I learned

\- `grep` searches for a word inside a file.

\- It shows the whole line where the word is, so I don't have to read the full file.

