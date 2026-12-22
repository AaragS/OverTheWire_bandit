\# OverTheWire: Bandit, Level 4 → 5



\## Goal

To find the human readable file from the given files.



\## Approach

I used the `file` command to check the type of each file. I referred to Google for this.



\## Steps

1\. `file ./\*`: showed the type of every file in a single command. I used `./` because every filename started with `-`.

2\. `cat ./<filename>`: read the human readable one.



\## What didn't work

`file \*` won't work properly here, because the filenames start with `-` and get read as options.



\## Solution

Use `file ./\*` to find the human readable file, then `cat` to read it.



\## What I learned

\- `file` tells the type of a file.

\- `\*` checks all files at once, and `./` helps when names start with `-`.

