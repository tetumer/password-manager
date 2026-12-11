# password-manager

A local, encrypted command-line password vault written in Python. One master password plus a secret iteration count unlocks everything, so you only have to remember two things.

Built to learn PBKDF2 key derivation and AES-GCM encryption hands-on, alongside coursework on AES, DES and RSA.

> **This is a learning project and has not been security-audited.** Don't make it your only password manager.

## Features

- Add an entry (site, username and password) to an encrypted vault
- Generate a random 20-character password, or type your own
- View the saved password for a site and username
- List every site stored in the vault
- Several usernames can be stored for the same site
- Everything is saved in one encrypted file, `vault.dat`

## How it works

- Your master password and a random 16-byte salt go through **PBKDF2-HMAC-SHA256** to produce a 32-byte key.
- That key encrypts a JSON document of all your entries with **AES-256-GCM**, using a fresh 12-byte nonce on every save.
- `vault.dat` stores `salt + nonce + ciphertext`.
- The **iteration count is never stored anywhere**. You type it in every time, like the password, so it works as a second secret. Someone who learns your master password still can't decrypt the vault without the exact iteration count.

## Setup

You need Python 3.

```
git clone https://github.com/tetumer/password-manager.git
cd password-manager
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

On Linux or macOS, activate the environment with `source venv/bin/activate` instead.

## Usage

```
python vault.py
```

It asks for two things:

1. **Master password.** The input is hidden, which is normal and not a bug.
2. **Iteration count.** Use a large number, such as 600,000 or more, and **write it down somewhere safe outside this repo**. If you lose it, the vault can never be opened again.

Then you get a menu:

```
1. Add new entry
2. View an entry
3. List all sites
x. Exit
```

- **First run** (no `vault.dat` yet): the password and iteration count you enter become permanent. There is no way to change them yet.
- **Later runs:** enter exactly the same master password and iteration count. A wrong value gives an `InvalidTag` error. There is no password recovery.

## Keep in mind

- `vault.dat` holds your encrypted passwords. It is listed in `.gitignore` and must never be pushed to GitHub.
- `venv/` is also ignored. On a new machine, run `pip install -r requirements.txt` again.

## Known limitations

- No way to change the master password or iteration count.
- No option to delete an entry.
- A wrong password or iteration count crashes with a Python traceback instead of a clean error message.
- Passwords are printed to the terminal in plain text when you view them.

## License

MIT, see [LICENSE](LICENSE).