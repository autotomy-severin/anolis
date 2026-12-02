# Anolis: A Censorship-Resistant Anonymous Communication System with Zero-Knowledge Streaming Settlements and Asymmetric Rendezvous

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24031117.svg)](https://doi.org/10.5281/zenodo.24031117)
![Status](https://img.shields.io/badge/Status-Preprint%20%2F%20Working%20Paper-blue)

---

## Overview

**Anolis** is a research paper on a **paid peer-to-peer anonymous communication system**, designed to mitigate three structural tensions in traditional low-latency anonymity networks:

1. **Directory Blocking and Lack of Incentives**: Tor-style networks rely on covertly distributed directories and unpaid volunteer relays, making them susceptible to directory blocking and supply inertia;
2. **Enumeration Blocking via Public Ledgers**: While mixnets such as Nym and Lokinet introduce on-chain incentives and topology maintenance, their public gateway and relay lists allow censors to perform low-cost enumeration and blocking;
3. **Linkability of Anonymous Payments**: When purchasing relay services on demand, on-chain payment actions themselves can leave linkable traces between communicating parties or across hop-by-hop channels.

To address these issues, Anolis proposes a protocol framework centered on **zero-knowledge streaming payments**, **pay-to-discover off-chain endpoints**, **asymmetric on-chain-anchored rendezvous**, and a **pluggable transport interface contract**. Once established, circuits detach from the consensus layer and forward traffic independently. Each communicating party constructs its own multi-hop relay chain and splices them into a bidirectional circuit at a rendezvous point, without either party learning the other's network location.

## Next Step

Building on the current Anolis architecture, explore the feasibility of multi-hop proxy-level pluggable transport layers and distributed proxies under GFW-like network restrictions.

## Contact

E-Mail: qlel@proton.me
PGP Fingerprint: 4B38 3153 0A12 4B83 D839 E404 B75F 7B70 DC12 846D
