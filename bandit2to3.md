\# OverTheWire: Bandit, Level 2 → 3



\## Goal

To read a file with spaces in its filename.



\## Approach

I first tried putting double quotes around the entire name with the `cat` command.



\## Steps

1\. `cat "--spaces in this filename--"`: it didn't work at first.

2\. Then I noticed it was because the filename started with `-`, so it needed `./`.

3\. `cat "./--spaces in this filename--"`: with `./` added, the quotes worked.

4\. I referred to Google search and found an alternative: `cat ./--spaces\\ in\\ this\\ filename--`



\## What didn't work

Double quotes without `./`, because the filename started with `-`.



\## Solution

Use `./` with the filename in quotes. The other way is to add the escape character `\\` before each space.



\## What I learned

\- A filename starting with `-` needs `./` in the `cat` command.

\- For spaces, I can use double quotes or `\\` before each space.

