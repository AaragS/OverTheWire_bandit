\# OverTheWire: Bandit, Level 3 → 4



\## Goal

It was simple, the task was to find the hidden file in the folder.



\## Approach

I navigated to the folder and listed all the files, including the hidden ones.



\## Steps

1\. `cd inhere`: went into the folder.

2\. `ls -a`: showed all files, including hidden ones.

3\. `cat <hidden filename>`: read the file.



\## What didn't work

None.



\## Solution

Using `ls -a` to find the hidden file and `cat` to read it.



\## What I learned

\- `ls -a` shows all files, including hidden ones.

\- Hidden files start with a `.`, so plain `ls` doesn't show them.

