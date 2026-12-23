\# OverTheWire: Bandit, Level 8 → 9



\## Goal

To find the unique line in a file, which was the password. There were a lot of similar lines scattered.



\## Approach

I tried the `uniq` command first, then used `sort` so that the duplicate lines come together.



\## Steps

1\. `uniq -u data.txt`: the output was wrong, because the same lines had other lines between them and seemed unique.

2\. `sort data.txt | uniq data.txt -u`: still wrong output.

3\. I referred to \[this page on piping](https://ryanstutorials.net/linuxtutorial/piping.php).

4\. `sort data.txt | uniq -u`: got the password.



\## What didn't work

\- `uniq` alone, because it only compares lines that are next to each other.

\- `sort data.txt | uniq data.txt -u`: I gave the file to both commands, so there was no real piping. `uniq` read the file again and ignored the output of `sort`.



\## Solution

`sort data.txt | uniq -u`, where the output of `sort` is the input of `uniq`.



\## What I learned

\- `sort` brings duplicate lines together.

\- `uniq -u` shows only the lines that appear once.

\- `|` passes the output of one command to the next, so the second command doesn't need the filename.

