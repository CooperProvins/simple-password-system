# Simple Password System

A small Python example that creates and authenticates users using a CSV-backed database.

## Features

- Create a username and password
- Generate a unique 16-byte salt for each password
- Store passwords as SHA3-256 hashes
- Compare login hashes with constant-time comparison
- Store user records in `database.csv`

## Requirements

- Python 3

No third-party packages are required.

## Run

From the repository directory:

```bash
python main.py
```

The program asks you to create a user and then log in with that username and password.

## Storage Format

`database.csv` contains one row per user:

```csv
username,salt,password
```

- `salt` is a hexadecimal representation of the 16-byte random salt
- `password` is the hexadecimal SHA3-256 hash of the password and salt

## Security Note

This project is a simple learning example, not a production authentication system. Store no real passwords in `database.csv`, and do not use this implementation for sensitive applications. Production systems should use a dedicated password-hashing algorithm such as Argon2, bcrypt, or scrypt, along with appropriate database security and account protections.
