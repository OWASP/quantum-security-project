## QS06:2026 - Hardware Crypto-Agility Failures
(was "Hardware Roots of Trust")

**Description:**

Hardware roots of trust are cryptographic anchors burned into silicon, firmware, or sealed devices: TPM endorsement keys, UEFI Secure Boot platform keys, smart-card root certificates, HSM device identities, embedded SSL certificates in IoT devices, signed firmware in vehicles and industrial controllers. They are designed to be tamper-resistant and difficult to update - the opposite of what PQC migration requires - and they have the longest replacement cycle of any cryptographic asset class. The ML-DSA and SLH-DSA schemes have substantially larger keys and signatures than RSA or ECDSA, with material implications for HSMs, smart cards, and constrained devices that may lack capacity for the new primitives. Devices in service today will likely outlive any practical PQC deadline: operational technology and industrial control systems often run for 15-20 years, so hardware shipped in 2026 will still be in service in 2041.

**Common Examples of Vulnerability:**

1. Hardware roots of trust with no in-place upgrade path: TPMs, UEFI keys, smart cards, HSMs, embedded device certificates, signed firmware, automotive and industrial control system certificates.
2. Devices whose expected replacement cycle crosses the 2030 or 2035 PQC deadline applicable to their sector but which cannot be re-anchored.
3. HSMs and smart cards without capacity to hold ML-DSA keys (typically 2-4 KB) or produce ML-DSA signatures (2.4-4.5 KB).
4. IoT and OT devices - industrial controllers, smart meters, connected vehicles - treated as out of scope despite hardware-anchored cryptography.
5. Hardware modules that expose a raw RSA signing or decryption interface while holding an RSA key that cannot be re-anchored to a PQC algorithm, so the only response available in hardware is a larger modulus.

**How to Prevent:**

1. Begin procurement transition now: new hardware should support PQC algorithms or be crypto-agile by design.
2. For existing devices with upgrade paths, plan and test firmware updates that introduce PQC trust anchors before existing trust is compromised.
3. For devices without upgrade paths, plan retirement or compensating-control wraps (network segmentation, restricted-lifetime certificates above the hardware anchor, additional cryptographic layers).
4. Engage TPM, HSM, smart-card, and embedded-device suppliers on PQC roadmaps during procurement.
5. Track Trusted Computing Group, UEFI Forum, and 3GPP work on PQC adaptations of hardware-anchored standards.
6. Where a hardware module exposes a raw RSA signing or decryption interface, do not treat a larger modulus as the mitigation. Require the supplier to state whether the module's signing key can be re-anchored to ML-DSA or SLH-DSA and on what timescale, restrict and audit which services can reach the interface, and record the module as unmitigable in hardware where the algorithm cannot be changed.

**Example Attack Scenarios:**

Scenario #1: A fleet of industrial controllers with a 20-year service life ships in 2026 with ECDSA-based signed-firmware verification and no field-update path for the trust anchor. After a CRQC exists, an attacker forges firmware signatures that the controllers accept, and there is no mechanism to rotate the anchor short of physical replacement.

Scenario #2: An organisation attempts to migrate smart cards to ML-DSA but discovers the deployed cards lack the memory and compute to hold the larger keys and produce the larger signatures. The cards cannot be upgraded in place, so the classical root remains trusted until the entire card base is physically reissued.

Scenario #3: A hardware signing module holds a 1024-bit RSA key and exposes a raw RSA signing interface to a service that accepts a high volume of signing requests, such as a blind-signing service, which the published work names as providing the same oracle. An attacker with temporary access to that interface, no physical access to the module and no quantum computer, issues 2^32 oracle queries and spends 1380 CPU core-years in total, most of it precomputation, after which any signature of choice is forged offline in 180 core-years, with the key never leaving the module. Under NIST SP 800-131A Rev. 2 a 1024-bit RSA key is Disallowed for signature generation and permitted as Legacy use for verification, which is why anchors of this size are still trusted by deployed verifiers that cannot be re-anchored. The hardware bounds the response: the module cannot be moved to ML-DSA or SLH-DSA, and a larger modulus does not restore the margin, since the same work extrapolates that even 4096-bit RSA does not reach a 128-bit security level in this attack model.

**Reference Links:**

<!-- References verified 2026-07-13 against authoritative canonical sources. -->

<!-- Items 6 and 7 added 2026-11-30, each verified against its primary source on that date. -->

1. [UK NCSC - Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines): Identifies TPM, X.509 PKI, UEFI Secure Boot, and 6G as needing new PQC standards by 2028.
2. [NSA Commercial National Security Algorithm Suite 2.0 (CNSA 2.0)](https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/3148990/nsa-releases-future-quantum-resistant-qr-algorithm-requirements-for-national-se/): Niche equipment and constrained devices CNSA 2.0 by 2033.
3. [Trusted Computing Group](https://trustedcomputinggroup.org/): Work on PQC TPM specifications.
4. [EU Cyber Resilience Act, Annex IV](https://eur-lex.europa.eu/eli/reg/2024/2847/oj/eng): Critical product categories including smart-card and smart-meter gateways.
5. [IETF LAMPS Working Group](https://datatracker.ietf.org/wg/lamps/about/): PQC X.509 profiles.
6. [Shea, Haller, Suhl, Heninger and Thome - Forging 1024-bit RSA signatures in nearly SNFS time (IACR ePrint 2026/2131)](https://eprint.iacr.org/2026/2131): Implements the 2007 Joux, Naccache and Thome algorithm against 1024-bit RSA, carried out with a hardware security module as the signing oracle, demonstrating "the ability to impersonate the HSM through black-box API interactions, without exfiltrating the key". 1380 CPU core-years in total, most of it precomputation, and 2^32 oracle queries, then any signature forged offline in 180 core-years, with no factoring of the key. Extrapolates that concrete security with a signing oracle is 15 to 30 bits below factoring-based estimates across 1024 to 4096-bit RSA, so even 4096-bit RSA does not appear to reach a 128-bit security level in this attack model. Requires no CRQC.
7. [NIST SP 800-131A Rev. 2 - Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://doi.org/10.6028/NIST.SP.800-131Ar2): Table 2 places RSA with len(n) < 2048 as Disallowed for digital signature generation and RSA with 1024 <= len(n) < 2048 as Legacy use for verification, stating that modulus lengths of 1024, 1280, 1536 and 1792 bits "may continue to be used for signature verification but not signature generation". This is why a 1024-bit hardware anchor is still accepted by deployed verifiers.

**Standards and Regulatory Mapping:**

> **TODO:** This section is carried over from the source document and is not part of `_template.md`. Confirm whether to keep it in the final entry format, and verify each standard/citation.

NCSC Timelines for migration explicitly identifies hardware roots of trust. NSA CNSA 2.0: niche equipment and constrained devices CNSA 2.0 by 2033. IETF LAMPS for X.509 PQC. Trusted Computing Group work on PQC TPM specifications. UEFI Forum Secure Boot evolution. EU CRA Annex IV critical product categories (smart meter gateways, smart cards). 3GPP work on PQC for 6G and post-5G cellular. NIST SP 800-131A Rev. 2 Table 2 for the generation and verification status of RSA below 2048 bits, which is the rule that keeps legacy hardware anchors in the verification path.

