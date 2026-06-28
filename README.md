# Password Cracking Lab - John the Ripper

## Objective

Learn how dictionary attacks work by cracking a password hash that I generated myself.

## Tools

- Kali Linux
- John the Ripper
- OpenSSL

## Commands Used

```bash
openssl passwd -6
john --wordlist=words.txt hash.txt
john --show hash.txt
```

## What I Learned

- Passwords are stored as hashes, not plain text.
- John the Ripper performs a dictionary attack by hashing candidate passwords and comparing them with the stored hash.
- Weak passwords can be recovered quickly if they appear in a wordlist.

## Disclaimer

This lab was performed only on a password hash that I created myself for educational purposes.
