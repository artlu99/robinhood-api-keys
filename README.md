# Robinhood API keys

## Project Overview

A Python utility for generating Ed25519 cryptographic keypairs, intended for Robinhood API key authentication.

Follows official sample code March 2026.

## Commands

Uses `uv` for package management (Python 3.12):

```bash
# Run the key generation script
uv run sign.py

```

## Architecture

- `sign.py` - Ed25519 keypair generation using PyNaCl, outputs base64-encoded private and public keys to terminal
