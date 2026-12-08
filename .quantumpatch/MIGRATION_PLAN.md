# QuantumPatch — Post-Quantum Migration Plan

- **Repository:** https://github.com/mubeen200/dvna
- **Compliance profile:** NIST_PQC · data shelf-life 10 years
- **Quantum readiness:** 42.0 → 58.0

## Wave 1

| | Algorithm | Location | Risk | Target | Tier |
|---|---|---|---|---|---|
| 🟠 | MD5 | `core/authHandler.js:3` | 72 | SHA-256 (or Argon2id/bcrypt for passwords) | tier_1_auto |
| 🟠 | MD5 | `core/authHandler.js:49` | 72 | SHA-256 (or Argon2id/bcrypt for passwords) | tier_1_auto |
| 🟠 | MD5 | `core/authHandler.js:78` | 72 | SHA-256 (or Argon2id/bcrypt for passwords) | tier_1_auto |

