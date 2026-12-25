\# OverTheWire: Bandit, Level 11 → 12



\## Goal

To find the password in `data.txt`, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions.



\## Approach

This was the ROT13 cipher, which I learned about on Wikipedia. I used the `tr` command and referred to its manual page on the terminal.



\## Steps

1\. `tr data.txt 'A-Ma-mN-Zn-z' 'N-Zn-zA-Ma-m'`: this was my mistake.

2\. `man tr`: checked the correct usage.

3\. `tr < data.txt 'A-Ma-mN-Zn-z' 'N-Zn-zA-Ma-m'`: fed the file to `tr` with `<` and got the password.



\## What didn't work

Giving the filename to `tr` as a parameter. It only takes 2 sets of characters, not a filename.



\## Solution

`tr < data.txt 'A-Ma-mN-Zn-z' 'N-Zn-zA-Ma-m'`



The other way is with a pipeline: `cat data.txt | tr 'A-Ma-mN-Zn-z' 'N-Zn-zA-Ma-m'`



\## What I learned

\- `tr` replaces characters from one set with another, and doesn't take a filename.

\- `<` feeds a file into a command as input.

\- ROT13 is not real security, since doing it again gives back the original text.

