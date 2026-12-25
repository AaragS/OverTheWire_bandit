\# OverTheWire: Bandit, Level 10 → 11



\## Goal

To find the password for the next level, which was stored in `data.txt` as base64 encoded data.



\## Approach

I used the `base64` command and referred to its manual page.



\## Steps

1\. `base64 data.txt`: this was my mistake, it encoded the data again.

2\. `man base64`: found `-d` as the option to decode.

3\. `base64 -d data.txt`: decoded the data and gave me the output.



\## What didn't work

Just using `base64` on the file, which encoded it again.



\## Solution

`base64 -d data.txt`, where `-d` means decode.



\## What I learned

\- `base64` encodes by default, and `-d` decodes it.

\- Base64 is encoding, not encryption, so anyone can decode it.

