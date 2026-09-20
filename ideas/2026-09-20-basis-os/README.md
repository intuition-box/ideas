---
title: "Basis OS"
tagline: "The operating system for developer reputation."
author: "zed"
date: "2026-09-20"
status: "draft"
tags:
  - identity
  - reputation
  - developers
  - hackathons
  - hiring
  - knowledge-graph
intuition_atoms: []
github_discussion: ""
---

# Basis OS

> The operating system for developer reputation.

## Problem

**What problem does this solve?**

A developer's track record is scattered across platforms that don't talk to each other and that the developer doesn't own. Commits live on GitHub, hackathon wins live in a Devfolio or ETHGlobal page that nobody revisits, DAO contributions live in Discord threads, and deployed contracts live on a dozen chains under wallets nobody can connect to a person. Every time a developer joins a new team, applies for a grant, or enters a hackathon, they start from zero and re-prove themselves. Meanwhile the people deciding (hiring managers, judges, grant committees, potential teammates) have no reliable way to tell a builder who ships from one who just talks.

**How are people dealing with it today?**

- GitHub profiles: show activity, not quality. Green squares can be gamed and say nothing about whether the person is good to work with.
- LinkedIn: self-reported, endorsements are free and meaningless.
- Gitcoin Passport: proves you are a unique human, not that you are a capable developer.
- Hackathon platforms (ETHGlobal, Devfolio): each keeps its own siloed record. Wins don't travel.
- Talent Protocol: a "Builder Score" aggregated from GitHub and on-chain activity. Useful, but it's a black-box number controlled by one company, not claims from named people you can inspect or dispute.
- Karma GAP: tracks grant accountability for projects, not individual developer reputation.
- Word of mouth: works, but doesn't scale and is invisible to anyone outside the network.

---

## Solution

**What does the product do?**

Basis OS is a portable developer passport built on the Intuition knowledge graph. A developer creates one on-chain identity, links their accounts to it (GitHub, wallets on any chain, hackathon profiles, DAO memberships), and the passport fills with stamps: things they shipped, events they entered or won, people they worked with, skills they have. The key difference from a profile page: other people can stake $TRUST on those stamps to back them, or stake against them to dispute them. A stamp backed by five former teammates is worth more than a self-declared one, and everyone can see the difference.

Because the data lives in the open Intuition graph rather than in Basis OS's database, any other app (a hiring board, a hackathon judging tool, a grant committee dashboard, an AI agent looking for a collaborator) can read it without asking permission. Basis OS is the layer that makes the identity coherent; the ecosystem builds on top.

**User journey (simplified):**

1. A developer connects a wallet and links their GitHub (via OAuth proof) and any other wallets. This creates their passport atom and the identity-link triples.
2. They import their history: repos, hackathon submissions, deployed contracts. Each becomes a stamp (a triple like `[dev] → built → [project]`). Where possible, Basis OS verifies automatically (commit authorship, contract deployer address, hackathon submission page).
3. They invite collaborators to back stamps. A teammate stakes on `[dev] → has worked with → [teammate]` or `[dev] → is skilled in → [Solidity]`. The stamp now carries real weight.
4. Anyone can view the passport, and any app can query it. The developer shares one link instead of five.

---

## How It Uses Intuition

**How does this use the Intuition Protocol?**

| Protocol Feature | How It's Used |
|-----------------|---------------|
| Atoms | Each developer is an atom (pinned with name, avatar, bio). Each linked account (GitHub profile, wallets as CAIP-10) is an atom. Projects, repos, hackathons, and skills are atoms. Many already exist: 730 GitHub URL atoms, 140 `is skilled in` triples, ETHGlobal and other hackathon atoms are all on mainnet today. |
| Triples | Identity links: `[dev] → controls → [wallet]`, `[dev] → owns GitHub → [github.com/user]`. Stamps: `[dev] → built → [project]`, `[dev] → participated in → [hackathon]`, `[dev] → won → [hackathon]`, `[dev] → has worked with → [dev]`, `[dev] → is skilled in → [skill]`. Reuses existing predicates (`contributed to`, `is skilled in`) where they exist. |
| Staking/Vaults | Backing a stamp means depositing $TRUST into that triple's vault. Disputing means depositing into the counter-triple. The passport shows stake-weighted confidence for every claim, not just a checkmark. Self-stakes are shown separately from third-party stakes so viewers can tell the difference. |
| Knowledge Graph | Basis OS both reads (pulls existing atoms, triples, and stakes to assemble a passport) and writes (creates identity-link and stamp triples). Other apps query the same graph, so a passport built here is readable everywhere. |

**Verification model (stated honestly):**

The Intuition Protocol records claims; it cannot verify anything off-chain. Verification happens in Basis OS's own service and in the hands of issuers. Every stamp therefore shows *who* issued or backed it, never a generic checkmark:

- **Self-issued**: the developer created the stamp. Shown, but visually separated from backed stamps.
- **Basis OS verified**: Basis OS checked public evidence (GitHub OAuth proves account control, explorer data proves contract deployer, a public submission page proves hackathon entry). This means "Basis OS the issuer says so," not "the chain proves it."
- **Org-issued**: a hackathon or DAO wallet created the stamp for the developer. Trust in the stamp equals trust in that org.
- **Peer-backed**: named individuals have staked $TRUST on the stamp. This is the strongest signal, and it is the one that only Intuition can provide.

**Why does this need Intuition?**

Without Intuition, Basis OS is another siloed profile site, exactly the problem it's solving. Three things break without the protocol:

1. **Portability.** The passport has to live somewhere no single company controls, or it's just LinkedIn with a wallet login. The open graph means a hiring tool built by someone else can read a Basis OS passport with no API deal.
2. **Credibility with cost.** A free endorsement is worthless. Staking makes a backing cost something, and counter-triples let the community dispute a false claim. Neither exists on Web2 platforms.
3. **Composability.** Stamps reuse atoms that already exist (hackathon events, repos, skills). A `[dev] → won → [ETHGlobal Cannes]` triple links to the same event atom other apps use, so reputation connects to the wider graph instead of a private schema.

---

## Target Users

**Primary audience:**

Crypto-native developers who regularly enter hackathons, contribute to DAOs, or take on contract work, and the people who evaluate them: hackathon judges, grant committees, and small teams hiring.

**First 100 users would be:**

Hackathon participants at buildathons in the next two quarters (Arbitrum Open House SG, ETHGlobal events, Intuition's own ecosystem events). They already have wallets, already understand staking, and the "I worked with them" claims are verifiable against public data (team submissions, shared repos). Reach them by partnering with one hackathon to issue `[dev] → participated in → [event]` stamps to every participant at check-in, and `won` stamps to winners. Judges back the winners. That seeds a few hundred backed stamps in one weekend. The long-term vision is any developer, anywhere, but launch is builders who are already in the room.

---

## Business Model

**How could this sustain itself?**

- [x] Transaction fees: a small fee on stamp creation and backing (on top of protocol fees).
- [x] Subscription / premium features: paid verification tiers for organizations (a hackathon or DAO pays to issue verified stamps in bulk), and a query API for hiring tools.
- [x] Protocol incentives (staking rewards): early backers of a developer who later gets heavily backed benefit from the bonding curve.
- [x] Grants / ecosystem funding: Intuition ecosystem grants for building identity infrastructure the whole graph benefits from.
- [ ] Other

Launch plan: grants plus organization tier. Individual developers should never pay to have a passport; the people who want to read passports at scale (orgs, hiring tools) are the customers.

---

## Technical Overview

**What needs to be built?**

| Component | Description | Complexity |
|-----------|-------------|------------|
| Web app | Passport creation, account linking, stamp import, stamp backing UI, public passport pages | Medium |
| Identity linking service | GitHub OAuth proof, cross-chain wallet signature verification, produces the identity-link triples | Medium |
| Stamp verifier | Checks a claim against public evidence (commit author, contract deployer, hackathon submission page) before Basis OS marks it "verified" | High |
| Graph indexer / API | Reads the Intuition GraphQL endpoint, assembles a passport view, exposes it for third-party apps | Medium |
| Org issuer tool | Lets a hackathon or DAO bulk-issue stamps to a list of wallets | Low |

**Key dependencies:**

- Intuition Protocol: atoms, triples, deposit/redeem, counter-triples, GraphQL API, IPFS pinning for structured atoms
- External services: GitHub OAuth and API, block explorers for contract deployer lookups, hackathon platform APIs where available (ETHGlobal, Devfolio)
- Team/skills needed: full-stack web (React + viem), Solidity familiarity for reading chain data, someone with hackathon organizer relationships for distribution

---

## Strengths & Risks

**Strengths** (from the challenge phase):
- Genuinely needs a shared graph: portability is the whole point, so a siloed version would recreate the problem
- Reuses existing mainnet data (730 GitHub atoms, `is skilled in`, `contributed to`, hackathon event atoms) instead of starting empty
- The hackathon-issuer wedge solves cold start and onboarding in one move: the org creates the first stamps, the dev just claims them
- Sharp differentiator vs Talent Protocol: named, staked, disputable claims instead of a black-box score

**Risks to address:**
- "Verified" is only as good as the issuer → Mitigation: every stamp displays who issued and who backed it; no generic checkmark exists in the UI
- The first organizer partnership is the real gate, not the code → Mitigation: make it milestone #1 and pick an event the team already has access to
- Overlap with Talent Protocol → Mitigation: position Basis OS as the open data layer a score like theirs should be reading, not a competing score
- Bonding curve makes backing a popular dev progressively more expensive, which can turn vouching into speculation → Mitigation: display backer *count* more prominently than stake amount, and explore flatter curve options for stamp vaults
- "Stake $TRUST to endorse a colleague" is foreign to non-crypto developers → Mitigation: target crypto-native builders first; add org-sponsored or gasless backing before expanding

---

## Next Steps

If this idea moves forward, the first three things to do would be:

1. [ ] Secure one hackathon organizer partnership to issue participation and winner stamps at a live event
2. [ ] Build the identity-linking core: one wallet + one GitHub → passport atom + link triples on testnet
3. [ ] Ship a public passport page and a read-only API so one other app can consume it

---

*Submitted via the [Intuition Ideation Skill](https://github.com/0xIntuition/agent-skills)*
