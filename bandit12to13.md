\# OverTheWire: Bandit, Level 12 → 13



\## Goal

To find the password in `data.txt`, which is a hexdump of a file that has been repeatedly compressed.



\## Approach

First I reverted the hexdump, then decompressed the file layer by layer. I referred to the manual pages.



\## Steps

1\. `xxd -r data.txt data`: reverted the hexdump and got a gzip file.

2\. `mv data data.gz`: renamed it, because `gzip` needs the extension.

3\. `gzip -d data.gz`: got a bzip2 file.

4\. `mv data data.bz2`: renamed it to match its type.

5\. `bzip2 -d data.bz2`: got a tar archive.

6\. `tar -xf <filename>`: extracted it and got another tar archive.

7\. `tar -xf <filename>`: extracted the second one.

8\. Used `gzip -d` and `bzip2 -d` again as required, until I got the password.



\## What didn't work

None.



\## Solution

Revert the hexdump with `xxd -r`, then keep decompressing or extracting based on the type of each file.



\## What I learned

\- `xxd -r` turns a hexdump back into the original file.

\- `gzip -d` expects an extension like `.gz`, but `tar -xf` doesn't need one.

\- `bzip2 -d` works without `.bz2` too. It just adds `.out` to the output name.

\- `tar` here only bundles files, while `gzip` and `bzip2` compress them.

