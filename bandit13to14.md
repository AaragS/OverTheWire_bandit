\# OverTheWire: Bandit, Level 13 → 14



\## Goal

The password for the next level was in `/etc/bandit\_pass/bandit14`, which only user `bandit14` can read. In this level I didn't get a password, but a private SSH key to log into the next level.



\## Approach

I referred to the `ssh` and `scp` manual pages, copied the key to my Windows system and used it to log in.



\## Steps

1\. `scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .`: copied the key to my system.

2\. `ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org`: login failed, because the permission of the key file was too loose.

3\. It said to change the permission using `chmod`, but I was on Windows, so I found the alternative `icacls` in PowerShell.

4\. `icacls sshkey.private /inheritance:r /grant:r "$($env:USERNAME):(R)"`: made the file readable only by me.

5\. Ran the `ssh -i` command again and it was a success.



\## What didn't work

\- Copying directly to the `C:` drive root gave permission denied.

\- I didn't give the port number, so it tried the default port 22 and was refused.

\- The key permission was too loose.



\## Solution

Copy the key with `scp -P 2220`, restrict its permission with `icacls`, then log in with `ssh -i`.



\## What I learned

\- `scp` copies files between systems, using the syntax `scp -P <port> <user@host:file> <destination>`.

\- `scp` uses `-P` for the port, but `ssh` uses `-p`.

\- SSH won't use a private key that others can access.

\- `icacls` changes file permissions on Windows.

