\# OverTheWire: Bandit, Level 5 → 6



\## Goal

To find the file with these conditions: human readable, 1033 bytes in size and not executable.



\## Approach

The `find` command was introduced here. I used it with the size and executable conditions.



\## Steps

1\. `find`: I typed the wrong parameters at first.

2\. `man find`: checked the correct usage.

3\. `find . -size 1033c ! -executable`: searched for files of 1033 bytes that are not executable. I referred to Google and found that `c` means bytes.

4\. We got one file.

5\. `file <path>`: checked if it was human readable.

6\. `cat <path>`: read the file.



\## What didn't work

I typed the wrong parameters for `find`. I solved it by using `man find` to see the correct usage.



\## Solution

Use `find` with `-size 1033c` and `! -executable`, then check the result with `file`.



\## What I learned

\- `find` can search for files using conditions.

\- `-size 1033c` means exactly 1033 bytes.

\- `! -executable` means not executable.

\- `man` shows the manual of the command.

