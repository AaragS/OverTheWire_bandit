\# OverTheWire: Bandit, Level 1 → 2



\## Goal

To read a file. It was a tricky one because the filename was just `-`.



\## Approach

I first tried the plain `cat` command with the filename.



\## Steps

1\. `cat -`: it did not work.

2\. I referred to Google to find out how to read it.

3\. `cat ./-`: this worked and I could read the file.



\## What didn't work

The plain `cat` command with `-` as the filename. `cat` takes `-` to mean "read what I type", not a file, so it just waits for input.



\## Solution

`cat ./-`, where `./` means "in the current directory".



\## What I learned

\- A file named `-` has to be given with its path, like `./-`.

\- How a filename is written can change how a command reads it.

