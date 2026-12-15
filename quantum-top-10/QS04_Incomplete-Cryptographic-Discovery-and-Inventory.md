## QS04:2026 - Incomplete Cryptographic Discovery and Inventory

**Description:**
 
Organizations cannot migrate cryptography they have not found. A cryptographic inventory records where cryptography is used (applications, certificates, keys, protocols, libraries, hardware, and third-party services), along with the algorithm, key details, owner, data sensitivity, and required confidentiality period. Without one, an organization cannot scope, prioritize, or plan a migration.
 
These gaps already cause incidents. An expired certificate left an Equifax traffic-inspection device unable to inspect encrypted traffic, so attackers removed data undetected in 2017, and a Microsoft signing key due for retirement in 2021 was still trusted when attackers used it to forge tokens in 2023. A 2026 US GAO report found that only one of 24 major federal agencies fully met its criteria for a prioritized cryptographic inventory.
 
**Common Examples of Vulnerability:**
 
1. No machine-readable inventory, or a one-time inventory that is never updated.
2. Whole classes left out, such as hardware security modules (HSMs), Trusted Platform Modules (TPMs), firmware and hardware roots of trust, embedded devices, cloud key services, SaaS, SSH keys, VPNs, and test environments.
3. Records that list an algorithm but not the key behind it, so a short-lived session key and a decade-old CA key look the same.
4. Scans that omit what the tool could not read or recognize, so gaps look like "no cryptography here."
5. Inventories built only from configuration and code, showing what a system supports, not what it uses.
6. Relationships between algorithms not recorded, so AES-encrypted data looks safe even when its key is protected by RSA.
 
**How to Prevent:**
 
1. Use a standard, machine-readable format such as CycloneDX CBOM.
2. Combine scanning, certificate transparency logs, and live traffic observation, require each scan to state what it skipped, and test tools against known cryptography.
3. Record each critical key as its own entry, with its purpose, lifecycle state, origin, lifetime, and what protects it, but never the key itself.
4. Give every entry an owner, link it to the CMDB, and update it through change management, procurement, and CI/CD.
5. Record how sensitive the protected data is and how long it must stay confidential, to set migration order (see QS01).
6. Require suppliers to declare their products' cryptography, including hardware keys and whether they can be replaced (see QS06). Treat a missing declaration as a gap.
7. Restrict access to the inventory, since it shows attackers where the weak points are.
 
**Example Attack Scenarios:**
 
Scenario #1: An organization never inventoried an old intermediate CA. Once a quantum computer can break RSA or ECC, attackers forge certificates under it that every system still trusts.
 
Scenario #2: A SaaS provider uses quantum-vulnerable TLS, but the inventory covers only systems the organization runs. Attackers record that traffic now to decrypt it later.

**Reference Links:**

<!-- References verified 2026-12-14 against canonical sources. The Equifax sources disagree on how long the traffic-inspection device was down (House Oversight report: 19 months; GAO-18-559: certificate expired about 10 months before the breach), so the entry gives no duration. Recorded here so a number is not added back. -->

1. [UK NCSC - Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines): 2028 milestone for completing discovery and assessment.
2. [EU Coordinated Implementation Roadmap for PQC](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography): End-2026 milestone for cryptographic inventories and dependency maps.
3. [CISA, NSA, NIST - Quantum-Readiness: Migration to Post-Quantum Cryptography (August 2023)](https://www.cisa.gov/resources-tools/resources/quantum-readiness-migration-post-quantum-cryptography): Recommends that organizations build a cryptographic inventory.
4. [CISA - Strategy for Migrating to Automated Post-Quantum Cryptography Discovery and Inventory Tools (August 2024)](https://www.cisa.gov/resources-tools/resources/strategy-migrating-automated-post-quantum-cryptography-discovery-and-inventory-tools): Adds automated discovery tools to the US federal CDM program and notes that CISA could not confirm the full scope of their algorithm detection.
5. [NIST IR 8547 - Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final): Deprecation schedule for quantum-vulnerable algorithms.
6. [NIST SP 1800-38B (Preliminary Draft) - Quantum Readiness: Cryptographic Discovery](https://www.nccoe.nist.gov/sites/default/files/2023-12/pqc-migration-nist-sp-1800-38b-preliminary-draft.pdf): Practice guide for cryptographic discovery tools.
7. [NIST SP 800-57 Part 1 Rev. 5 - Recommendation for Key Management (May 2020)](https://doi.org/10.6028/NIST.SP.800-57pt1r5): Key lifecycle states and cryptoperiods.
8. [CycloneDX CBOM](https://cyclonedx.org/capabilities/cbom/), standardized as [ECMA-424](https://ecma-international.org/publications-and-standards/standards/ecma-424/): Cryptography Bill of Materials format, part of the CycloneDX standard.
9. [US GAO - Quantum Computing: Federal Actions Needed to Prepare for Emerging Cyber Threat, GAO-27-108740 (October 2026)](https://files.gao.gov/reports/GAO-27-108740/index.html): Only one of 24 major federal agencies fully addressed the inventory practice, and 23 had no documented process to maintain their inventory.
10. [US House Oversight Committee - The Equifax Data Breach (December 2018)](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf): More than 300 certificates had expired, including one that left a traffic-inspection device unable to inspect encrypted traffic.
11. [Cyber Safety Review Board - Review of the Summer 2023 Microsoft Exchange Online Intrusion (March 2024)](https://www.cisa.gov/resources-tools/resources/CSRB-Review-Summer-2023-MEO-Intrusion): A 2016 signing key was still trusted in 2023 after key rotation was paused.
