---
title: soft3 projects
tags: cyber, soft3, project
crystal-type: process
crystal-domain: cyber
alias: projects, soft3 projects
---
# projects

there are no proposals, only projects (the owner, 2026-11-16; this folder was `proposals/` until that day). a page's `status:` says what it is: `proposed` — a draft, a decision still open, not yet a project of the state; `accepted` — a project: the apparatus collects it into [[cyberia/projects|cyberia's priority list]], and the owner orders it there; `executed` — delivered, the date beside it; `rejected` or `superseded` — history. the page is the project's declaration.

architecture changes that cross repositories are written here before they are built. a project fixes the picture, the moves, the acceptance criteria and the order; it closes on the **last merge**, not the first — all tests green in every repository it touches. the page then changes status and stays as the record.

| project | status | date | one line |
|---|---|---|---|
| [complete rewards](complete-rewards.md) | proposed | 2026-11-22 | a stake on a link earns and loses by the whole law of rewards on the public pussy chain, and the loop closes: what an epoch learns changes what the next epoch weighs; the parent project of [[activation]] and [[the hybrid economy at genesis]] |
| [the hybrid economy](hybrid-economy-at-genesis.md) | proposed | 2026-11-22 | an epoch's budget is a security floor derived from what an attack costs plus the fees, split between work and active stake by the allocation curve, with the floor, the exponent and the burn share moving by feedback — in place of a fixed subsidy with a hard cap |
| [activation — repair the valence](activation.md) | proposed | 2026-11-21 | a staked cyberlink must say both which side its author stands on and what its author expects of the crowd, else the truth serum has nothing to measure and the chain pays agreement as if it were knowledge |
| [receipt](receipt.md) | proposed | 2026-11-16 | the committed step boundary a proof attests: prev · statement · roots · effects · inclusion path; one per subject of a signal, kept by the holder, folded by the light client, verifiable after bodies are pruned |
| [the assumptions registry](assumptions-registry.md) | proposed | 2026-10-27 | one list of everything the stack assumes, classed, measured, with a response plan; the list is the axiom file of the stack's eidos corpus; eidos replaces lean, and what it lacks is built |
| [proofs of protocols](protocol-proofs.md) | draft | 2026-10-24 | completeness by `ring` in eidos, IOP soundness as a counting theorem, the argument's assumptions named; zippel as a search engine, never a dependency |
| [the metabolic oracle](metabolic-oracle.md) | proposed | 2026-10-23 | cap · syntropy · happiness as one compound in consensus; its derivative governs every parameter, its weights are the one vote; moved from cyberia's architecture, the agents cut |
| [a network is a repository, or a home](network-repos.md) | proposed | 2026-10-17 | true-cyber, bostrom, space-pussy define the shared networks; every name's home is raised from cy; cybernode runs them all |
| [cybernode](cybernode.md) | executed | 2026-10-27 | rung 7 renamed: soft3 is the stack, cybernode its node and cyberia's instance — the moves of § 9 made 2026-10-27, the compile proof of C2 waits on the hemera 0.4 tier |
| [the proven present](proven-present.md) | proposed | 2026-10-17 | every block proven, its proof verifying its parents': the present proves the past |
| [state economics — price the act, free the being](state-economics.md) | proposed | 2026-10-17 | spec-ifies [[steps-blocks-epochs]] §3e: writing state is energy (landauer) — net-new slots priced W₀×M(φ) on the 1-2-4-8 occupancy ladder, payable as burn (ephemeral) or lock (reservation, unlock on delete); holding is free forever — no rent, no dormancy, no death; expansion valve at sustained 75%; security funded by one asymptotic curve supply(h)=C(1−q^h), C ≤ field size — eternal budget, provable cap, rent as a class dies; nervos' two-layer structure + parano1d's pricing layer + the closing curve |
| [privacy, frozen](privacy-frozen.md) | proposed | 2026-10-16 | one shielded pool, one proof per block, hemera the only material |
| [rooted civilization](rooted-civilization.md) | proposed | 2026-10-13 | the properties the stack still owes, in four phases |
| [term](term.md) | proposed | 2026-10-13 | programmable rights and provable clearing |
| [present proves the past](present-proves-the-past.md) | proposed | 2026-10-13 | what to port from parano1d, and what to skip |
| [steps, blocks, epochs](steps-blocks-epochs.md) | proposed | 2026-10-12 | the consensus clock and the five specs before chain code |
| [one proof](proof-system-repair.md) | proposed | 2026-10-09 | the repair of zheng: ≤ 64 KB, post-quantum, constant size |
| [the network in planes](network-planes.md) | proposed | 2026-10-07 | foculus splits into sync, foculus and solong |
| [tade, one exchange format](tade-one-exchange.md) | proposed | 2026-10-07 | one format from the wire to the screen |
| [vault has its own home](vault-secret-custody.md) | superseded | 2026-09-16 | vault became a repository, now an organ of cy |
| [one component, one page](component-page-canon.md) | draft | 2026-08-12 | every component answers at one canonical address |
| [cybergraph + sync + tade](cybergraph-sync-tade-architecture.md) | implemented | 2026-06-07 | cybergraph as the one API over sync and tade |

statuses: **proposed** — agreed picture, not built · **draft** — still being argued · **executed** — the moves made in every repository, the receipts in § 9 of the page; the last gate (a compile proof, a fleet) still owed · **implemented** — closed by its last merge · **superseded** — overtaken by a later decision, kept as the record.

the ladder these projects shape is the front page of [soft3.org](https://soft3.org); the boundaries they respect are [[soft3/roadmap/component-boundaries|component boundaries]].
