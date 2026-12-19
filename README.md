# Password Breach Checker

An AI-agent skill that checks whether a password has already appeared in
known data breaches, and how many times, without the password ever leaving
your machine.

**Get the skill on Agensi ($2.00 one-time):**
https://agensi.io/skills/password-breach-checker

This repository is the showcase. The full skill package, including the
checker script, is delivered through Agensi.

## Why this check matters

Attackers do not guess blindly. They start with passwords that have already
appeared in data breaches, because people reuse them. If your password is in
that pile, it is one of the first things tried against your accounts.

## How it works

Your password is hashed locally with SHA-1. Only the first 5 characters of
the hash are sent to the Have I Been Pwned range API. About 2,000 possible
matches come back, and the real comparison happens on your machine. The
password is never sent, never printed in the reply, and never saved. This
method is called k-anonymity, and it is the same approach password managers
use for breach checks.

Real results from a real test:

- The famous weak password `password` was found **52,373,976 times**.
- Even the well-known example phrase `correct horse battery staple` was
  found **391 times**, because people copy examples.
- A random 32-character string came back **not found**.

That is the kind of answer you get: a count, and what to do about it.

## What it does

- Checks a password against known breach data and reports the count.
- Hashes locally, so the password itself is never sent or printed.
- Checks several passwords at once and flags any that are reused.
- Explains what a zero result does and does not mean.
- Gives the order to fix things: email first, then banking, then 2FA.

## Honest limits

Not found means not in this dataset. It does not prove a password is safe,
strong, or unique, and the skill says so every time. It checks the exact
password only, so a small variation of a leaked password is still a bad
idea. It also cannot tell you whether an account was hacked; it tells you
the password itself has been seen.

One more thing, stated plainly: a chat window is not a vault. The included
script can run in a terminal with hidden input, which is the better route
for a banking or email password.

## Requirements

Python 3 (standard library only) or another way for your agent to hash
locally and make one HTTPS request per password to
`api.pwnedpasswords.com`. No account, no API key, nothing to install.
