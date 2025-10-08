# 🕓 ChronoSeal: Immutable Timestamp Registry

ChronoSeal is a Clarity smart contract that provides **tamper-proof, Bitcoin-anchored attestations** of digital document existence. Using SHA-256 hashing and anchoring to the Stacks blockchain, it offers **zero-knowledge, privacy-preserving timestamping** for compliance, audit trails, and data integrity without revealing the original content.

## ✨ Features

* ⛓️ **Bitcoin Finality**: Anchors data to Bitcoin via the Stacks chain.
* 🔐 **Zero-Knowledge Friendly**: Only the hash of content is recorded.
* 📜 **Verifiable Attestations**: Anyone can verify if a hash matches a registered document.
* 🔁 **Audit & Chain of Custody**: Optional verification tracking included.
* 🧑‍⚖️ **Admin Controls**: Protocol versioning secured by contract owner.
* 👤 **User Statistics**: Track number of attestations per principal.

---

## 📦 System Overview

ChronoSeal enables users to **register cryptographic hashes** (SHA-256, 32-byte buffers) representing digital content. Once registered, these hashes are stored immutably on-chain, along with metadata such as timestamp, block height, and the involved parties. The contract supports **verification** workflows and maintains **a hash index** for fast lookups and usage analytics.

Use cases include:

* Proving digital ownership or existence at a point in time
* Securing supply chain documentation
* Legal compliance and digital forensics
* Audit trails for enterprise data systems

---

## 🏗 Contract Architecture

### 📘 Core Modules

| Component             | Type  | Description                                            |
| --------------------- | ----- | ------------------------------------------------------ |
| `attestations`        | `map` | Stores full attestation records                        |
| `hash-index`          | `map` | Provides fast hash-based lookup and verification count |
| `user-stats`          | `map` | Tracks attestation count per user                      |
| `attestation-counter` | `var` | Global counter for attestation IDs                     |
| `protocol-version`    | `var` | Current protocol version, upgradable by admin          |

### 🔐 Error Codes

| Code   | Description                |
| ------ | -------------------------- |
| `u100` | Unauthorized               |
| `u101` | Invalid attestation ID     |
| `u102` | Attestation not found      |
| `u103` | Invalid hash               |
| `u104` | Invalid principal          |
| `u105` | Invalid version            |
| `u106` | Self-reference not allowed |

### 📑 Attestation Schema

Each attestation includes:

```clojure
{
  issuer: principal,
  subject: principal,
  content-hash: (buff 32),
  created-at: uint,
  block-height: uint,
  is-verified: bool
}
```

---

## 🔄 Data Flow

### 📝 1. Create Attestation

```clojure
(create-attestation subject content-hash)
```

* Validates input hash and recipient.
* Assigns unique ID.
* Stores attestation and hash index.
* Increments user stats and global counter.

### ✅ 2. Verify Attestation

```clojure
(verify-attestation attestation-id provided-hash)
```

* Compares provided hash with stored hash.
* Updates `is-verified` flag if match.
* Increments verification counter in `hash-index`.

### 🔍 3. Read-only Queries

* `get-attestation` - Full attestation by ID.
* `get-user-stats` - Number of attestations by user.
* `hash-exists` - Checks if a hash is registered.
* `get-verification-count` - Returns verification attempts for a hash.
* `get-total-attestations` - Global attestation count.
* `get-protocol-version` - Returns protocol version.

### ⚙️ 4. Admin: Protocol Version Update

```clojure
(update-protocol-version new-version)
```

* Only callable by contract owner.
* Ensures forward-only version upgrades.

---

## ✅ Security Considerations

* 📛 **No sensitive content** is stored on-chain—only hashes.
* 🔒 Ensures **burn address** cannot be used as subject or issuer.
* 🧾 All IDs validated to be non-zero before operation.
* 🔄 Immutable records with transparent verification history.
* 🧑‍✈️ Contract owner defined at deployment (`tx-sender`).

---

## 🧠 Best Practices for Users

* Hash documents **off-chain** using SHA-256.
* Avoid registering the same document multiple times—use `hash-exists`.
* Do not attempt to attest to yourself (`tx-sender == subject` is blocked).
* Verification can be performed by **any party** with the original document.

---

## 📌 Deployment Notes

* Set `CONTRACT_OWNER` to a governance address or multisig.
* Consider integrating off-chain components to handle:

  * File hashing
  * Batch attestation submissions
  * Client-side verification UIs
* Ensure proper frontend encoding for hashes as `(buff 32)` when interacting.

---

## 📚 Example Use

```clojure
;; Attest to a document for another user
(create-attestation 'SP2XYZ... (sha256 <your-document>))

;; Verify hash later
(verify-attestation u1 (sha256 <your-document>))

;; Check verification count
(get-verification-count (sha256 <your-document>))
```

---

## 🏁 Conclusion

**ChronoSeal** provides a foundational component for verifiable timestamping and document integrity on Stacks and Bitcoin. It’s lightweight, secure, and integrates well into broader digital trust systems without exposing sensitive information.
