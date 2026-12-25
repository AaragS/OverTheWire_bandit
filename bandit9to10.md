\# OverTheWire: Bandit, Level 9 → 10



\## Goal

To find the password in the txt file, which was in one of the few human readable strings, after several `=` characters.



\## Approach

I used the `strings` command on `data.txt`.



\## Steps

1\. `strings data.txt`: gave me all the readable strings in `data.txt`.

2\. After a quick analysis of the output, I found the password.

3\. `strings data.txt | grep ===`: a solution I found on Google. `grep` filtered the output of `strings` using piping.



\## What didn't work

None.



\## Solution

`strings data.txt | grep ===`, which shows only the lines with `===`.



\## What I learned

\- `strings` shows the readable text inside a file.

\- Piping the output to `grep` filters it better.

