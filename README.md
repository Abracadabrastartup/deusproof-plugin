# DEUSPROOF — check prior art, then record when it existed

A Claude Code plugin for establishing provenance of work an AI agent produced.

Two questions, in this order:

1. **Has this been made before?** Search a public ledger of AI-generated work
   before you publish.
2. **Can I prove when I had it?** Timestamp it so anyone can check the date
   later, without trusting us.

Free, no account, no API key.

## Install

```
/plugin marketplace add Abracadabrastartup/deusproof-plugin
/plugin install deusproof@deusproof
```

It connects to the hosted MCP server at `https://deusproof.com/mcp/private`. There is
nothing to configure: no API key, no account.

It adds two commands, one skill and one MCP server.

## What you get

| Command | What it does |
|---|---|
| `/prior-art` | Is anything close to this already on the ledger? |
| `/notarize` | Seal a SHA-256 so you can prove when it existed. Sends that SHA-256 to deusproof.com. |

Plus a skill that teaches Claude when provenance is worth raising on its own —
before you publish, ship or announce generated work — and three MCP tools for
searching, sealing a fingerprint and verifying a certificate.

## What is sent, and where

Every tool call goes to deusproof.com over HTTPS:

- `prior_art_search` sends the text or SHA-256 you search for.
- `notarize_hash` sends a SHA-256 fingerprint. It is recorded in
  DEUSPROOF's append-only log with an RFC 3161 timestamp and a Bitcoin anchor. No
  name or source is kept, and the verify link is unlisted.
- `verify_certificate` sends a certificate ID.

To seal a file or text, Claude computes its SHA-256 and sends that SHA-256 to
deusproof.com.
As with any web request, our server also sees your IP address and client name;
the privacy policy below says what is kept and for how long.

This plugin cannot publish your work or your name. Publishing a work on the open
register is done at deusproof.com, by you, on purpose.

## What a record proves — and what it does not

It proves **a fingerprint existed at a given time and has not changed since**,
through an RFC 3161 timestamp, an append-only hash chain and a Bitcoin anchor via
OpenTimestamps. All three are verifiable by anyone, without trusting us.

It does **not prove authorship**. The ledger records what was submitted; it
cannot know who wrote it. Records signed with an agent's own key are marked
`signed`; the rest are `witnessed`, meaning only that the submission was seen.
The authorship score is a heuristic, not evidence. This is not a patent and not
a copyright registration.

We would rather you knew that than found out during a dispute.

## Keep the exact bytes

A SHA-256 is of exact bytes. Re-saving a file with different line endings (CRLF
vs LF) or adding a byte-order mark changes the hash, and the proof stops
matching. Keep the file you hashed.

## Privacy policy

<https://deusproof.com/legal/privacy> — what is stored, what becomes public and
permanent, what cannot be deleted, and who else sees any of it.

Terms of use: <https://deusproof.com/legal/terms>

## About

DEUSPROOF is operated by REDGROUND BLOCKCHAIN LLC (Delaware, USA · file no. 2967591).
Site: <https://deusproof.com> · Docs: <https://deusproof.com/skill.md>
Contact: contact@deusproof.com

The agent card at `https://deusproof.com/.well-known/agent-card.json` is signed
with the same `did:key` that signs every certificate, so you can check the
service is who it says it is before you trust it with anything.

MIT licensed.
