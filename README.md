# Quantum Encryption Threat Assessment

A structured knowledge base tracking when quantum computers will break modern encryption, what breaks, what survives, who's preparing, and what you should do about it.

## What This Is

A curated, sourced assessment of the quantum threat to encryption — not clickbait doom, not vendor hype. Evidence-based timelines, probability estimates, and sector vulnerability analysis from NSA, NIST, IBM, Google, academic consensus, and independent researchers.

**Live page:** [scovert.com/quantum-encryption.html](https://scovert.com/quantum-encryption.html)

## The Bottom Line

- **Timeline:** Q-Day (quantum breaks RSA/ECC) most likely in the 2030s. ~5-10% chance by 2030, ~30-50% by 2035, >70% by 2040.
- **What breaks:** All public-key cryptography (RSA, ECC, Diffie-Hellman). Every website login, VPN, Bitcoin wallet, and digital signature.
- **What survives:** Symmetric encryption (AES-256) and hash functions (SHA-256). Just use bigger keys.
- **Migration status:** Behind schedule. NIST standards finalized Aug 2024. 90% of companies have no plan. We're at roughly 1995 in Y2K terms.
- **What breaks first:** Cryptocurrency wallets and legacy VPN connections.
- **The real threat happening NOW:** "Harvest now, decrypt later" — nation-states are recording encrypted traffic today to decrypt when quantum arrives.

## Brain Structure

`brain.json` contains 7 entries with 60 key facts across these categories:

| Entry | Topic | Key Data Points |
|-------|-------|----------------|
| 1 | Current quantum state | Qubit counts, error rates, IBM/Google progress, gap to RSA-breaking |
| 2 | What breaks vs survives | RSA/ECC broken (Shor's), AES-256 safe (Grover's), harvest-now-decrypt-later confirmed |
| 3 | Timelines (8 sources) | NSA 2035 deadline, Google 2029-2033, Mosca 50% by 2031, Aaronson realist view |
| 4 | PQC migration status | NIST algorithms, Chrome/AWS adoption, Bitcoin/Ethereum doing nothing, 90% unprepared |
| 5 | Sector vulnerability | 11 sectors rated: Bitcoin very high, code signing very high, banking high, IoT high |
| 6 | Government actions + assessment | US/EU/China efforts, Trump policy reversal, most likely scenario: partial exposure |
| 7 | Investment angle + individual actions | Cybersecurity vendors win, PQC is real market, practical advice for individuals |

## Sources

Research synthesized from 52+ sources including:
- NSA CNSA 2.0 documentation
- NIST PQC standards (FIPS 203, 204, 205)
- IBM quantum roadmap and milestones
- Google Quantum AI (Willow chip, Q-Day estimates)
- Michele Mosca (quantum risk probability estimates)
- Scott Aaronson (quantum computing realist/skeptic)
- Chinese Academy of Sciences quantum programs
- SWIFT quantum security working groups
- Multiple academic surveys and expert panels

## Schema

Each entry contains:
- `source`: Origin of the data
- `sourceType`: Type of source (research, educational, etc.)
- `date`: When processed
- `content`: Summary paragraph
- `keyFacts`: Array of specific, citable data points
- `tags`: Topic tags for cross-referencing
- `confidence`: high / medium-high / medium

## Pattern Worth Noting

Quantum computing predictions have been consistently too conservative, not too aggressive. The 2019 estimate of 20 million qubits needed for RSA-2048 dropped to ~10,000 by 2025 — a 2,000x reduction from algorithmic improvements alone. IBM has hit every qubit milestone on schedule. This puts quantum in the same category as AI: predictions consistently underestimate the pace of progress.

## Usage

This brain is designed to be:
1. **A reference** for the [scovert.com quantum page](https://scovert.com/quantum-encryption.html)
2. **Context for AI chat** — feed it to Claude/ChatGPT for grounded quantum security Q&A
3. **A structured dataset** for researchers tracking the quantum encryption timeline

## License

Data is curated from public sources. Brain structure and synthesis by Scott Covert. Free to use with attribution.

## Related

- [AI Revolution Intelligence Database](https://github.com/scottcovert/ai-revolution-tracker) — 430+ entries on the AI revolution
- [Climate Fact Database](https://github.com/scottcovert/climate-fact-db) — 238 entries on climate science
