# QuantumPatch — Post-Quantum Migration Plan

- **Repository:** https://github.com/mubeen200/dvna
- **Compliance profile:** NIST_PQC · data shelf-life 10 years
- **Quantum readiness:** 65.1 → 100.0

## Wave 1

| | Algorithm | Location | Risk | Target | Tier |
|---|---|---|---|---|---|
| 🟠 | MD5 | `core/authHandler.js:78` | 47 | SHA-256 | tier_1_auto |
| 🟡 | MD5 | `core/authHandler.js:49` | 41 | SHA-256 | tier_1_auto |
| 🟡 | MD5 | `core/authHandler.js:3` | 40 | SHA-256 | tier_1_auto |

