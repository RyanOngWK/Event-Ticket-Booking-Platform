---
title: "PII Encryption"
category: "concept"
tags: [security, encryption, pii, aes-256-gcm, cryptography]
source_count: 8
updated: 2026-12-18
---

# PII Encryption

## Overview

The user profile contains personally identifiable information (PII). Three different questions need three different mechanisms. Can the service recover an address for delivery? Can it find an account by email? Can it verify a password without recovering it?

## Implementation

| Need | Actual representation | Why this choice matters |
|---|---|---|
| Read name and email | `name_enc` and `email_enc` in `VARBINARY(512)` | AES-256-GCM encrypts and authenticates the value. A reader with the key can recover it and detect tampering |
| Match an email | Unique hex SHA-256 in `email_hash` | Same input yields the same digest for indexed equality. The code hashes the supplied string without lowercasing or trimming |
| Check a password | bcrypt hash with cost 12 | Deliberately expensive verification makes guessing costlier. It also consumes login CPU, so benchmark under expected concurrency |

[AuthService](../../services/user/internal/service/auth_service.go) calls the [shared crypto package](../../services/shared/pkg/crypto/crypto.go). It decodes `ENCRYPTION_KEY` from base64 and requires 32 bytes. Base64 only encodes the key. User and Email use the configured key directly. There is no per-user derivation or key version.

A nonce is a value that must be unique for each encryption under a given key. The helper draws a fresh random nonce, prefixes it to the ciphertext and authentication tag, and uses `Open` to verify before returning plaintext. The same address normally encrypts differently twice. That is why looking up a freshly encrypted value would fail. No additional authenticated data binds the ciphertext to a particular account or field. See [OWASP cryptographic storage guidance](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html).

## Rationale and alternatives

**Threat model.** If someone obtains only a copy of the user table, application encryption keeps profile values unreadable without the key. Disk encryption protects a different boundary, such as lost storage media. A database returning ordinary decrypted columns to a query would still expose those values. The controls can coexist. Neither protects data after a trusted application decrypts it.

**Why accept an equality index?** Scanning and decrypting every account would make login work proportional to user count and expose unrelated records to the application. The digest preserves an indexed lookup but leaks equality and allows candidate emails to be checked offline. A separately keyed HMAC would require a secret to check guesses against a database dump. Equality leakage remains. Decide normalization semantics first, check collisions in existing accounts and migrate with dual reads before dropping the old index.

## Trade-offs and gaps

Follow one address past the encrypted column. [Email](../../services/email/internal/consumer/consumer.go) decrypts it, assigns plaintext to `RecipientHash` and passes it to the [log provider](../../services/email/internal/sender/sender.go). Both the status table and logs can therefore expose the recipient. This violates the stated [[constitution]] goal. Use synthetic data locally. Prefer a reference with protected resolution or encrypted delivery state, redact logs and define what to do after account deletion. Inspect downstream stores and backups before making any erasure claim.

**Rotation plan, proposed.** Store a key version, write with the new key, support reads of both versions and re-encrypt in resumable batches. Verify decryption and recovery of retained backups before retiring old key material. A managed key service can wrap data keys and audit access but adds permissions, operational dependencies and failure modes. Test wrong keys, modified ciphertext and redacted records. Treat decryption failures explicitly instead of displaying empty data.

## Cross-references

[[user-service]] and [[email-service]] share this trust boundary. [[mysql]] enforces uniqueness. [[session-management]] explains why redaction leaves sessions active.
