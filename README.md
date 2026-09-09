# CyberVault

A console-based password vault written in Java, built as first-year Computer
Science coursework at KLH University.

**This is a learning project, not a secure password manager.** See
[Security](#security) before reading anything else into it.

## Team

[Shreyas Panjala](https://github.com/ShreyasPanjala)
[Sujit Vakkalanka]()
[Karthikeya]()
[Shashwath Bhogadi]()
[Abhinav Sunkara]()

## What it does

- Stores account / username / password entries against an owner
- Two access levels: a predefined admin, and predefined users
- Users see only their own entries; the admin sees all entries
- Entries persist to a local `vaultdata.txt` file between runs
- Menu-driven console interface with input validation and exception handling

## Structure

- `src/CyberVault.java` — entry point, login flow, menu loop
- `src/PasswordManager.java` — storage, retrieval, transformation, file persistence
- `src/PasswordEntry.java` — entry model

## Security

The stored password is transformed with a **Caesar cipher (shift +3)**. This is a
classical substitution cipher, not encryption:

- The shift is hardcoded in the source, so anyone with the source reverses it
- There is no key, no key management, no salt, no hashing
- The vault file is plain CSV; a stored value is recoverable by hand
- Demo user and admin credentials are hardcoded in `CyberVault.java`

Stored passwords should be treated as plaintext. The cipher satisfies the
string-manipulation requirement of the coursework; it does not provide
confidentiality.

## Known limitations

- The Caesar cipher provides no real confidentiality (above)
- Entries are held in a fixed-size array of 500, with no dynamic resizing
- A failed admin login falls back to guest access rather than denying the attempt
- Credentials are hardcoded rather than stored or hashed
- No unit tests

## What it demonstrates

Java fundamentals, object-oriented design across three classes, file I/O with
persistence, exception handling, and a role-based access model — at first-year
level.

## Running it

```
javac src/*.java -d out
java -cp out CyberVault
```
