\# OverTheWire: Bandit, Level 6 → 7



\## Goal

To find the file based on these hints: owned by user bandit7, owned by group bandit6 and 33 bytes in size.



\## Approach

I referred to the manual page of `find` and found the `-user` and `-group` parameters to filter based on ownership.



\## Steps

1\. `man find`: looked up the parameters.

2\. `find / -user bandit7 -group bandit6 -size 33c`: searched for the file.

3\. I found the file by looking through the results.

4\. `cat <path>`: read the file.



\## What didn't work

The results had a lot of "Permission denied" lines, so I had to search through them for the file.



\## Solution

Use `find` with `-user`, `-group` and `-size 33c`. An alternative I found on Google was to add `2>/dev/null` at the end, which removes the permission denied results and narrows it down.



\## What I learned

\- `find` can filter files by owner and group.

\- `2>/dev/null` hides the error messages.

