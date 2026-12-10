# Related papers and projects

A reading list for taking this CLI further. Every link was opened when the entry was added.
**Read first** marks the three to start with.

## When is copying code better than depending on it?

| | Paper | What to take from it for this repo |
| --- | --- | --- |
| **Read first** | Russ Cox. *Our Software Dependency Problem.* Essay, 2019 (also in Communications of the ACM as "Surviving Software Dependencies"). [link](https://research.swtch.com/deps) | A checklist for judging a dependency and an argument for owning small pieces of code, which is the case for vendoring made in the README. |
| **Read first** | Yael Dubinsky, Julia Rubin, Thorsten Berger, Slawomir Duszynski, Martin Becker, Krzysztof Czarnecki. *An Exploratory Study of Cloning in Industrial Software Product Lines.* CSMR, 2013. [link](https://doi.org/10.1109/CSMR.2013.13) | What happens in practice when teams copy and own code: why they do it and where it hurts later (propagating fixes), the cost `olivaw update` exists to reduce. |
| | Markus Zimmermann, Cristian-Alexandru Staicu, Cam Tenny, Michael Pradel. *Small World with High Risks: A Study of Security Threats in the npm Ecosystem.* USENIX Security, 2019. [link](https://arxiv.org/abs/1902.09217) | Measures how many maintainers a project trusts through transitive dependencies; a registry of vendored components has the same trust question in a smaller form. |

## How do you update a copied file the user has edited?

| | Paper | What to take from it for this repo |
| --- | --- | --- |
| **Read first** | Sanjeev Khanna, Keshav Kunal, Benjamin C. Pierce. *A Formal Investigation of Diff3.* FSTTCS, 2007. [link](https://www.cis.upenn.edu/~bcpierce/papers/diff3-short.pdf) | The three-way merge behind every tool that reconciles local edits with upstream; it defines when a merge is safe, the natural next step after the three-hash check that today only detects drift. |
| | Chris Lamb, Stefano Zacchiroli. *Reproducible Builds: Increasing the Integrity of Software Supply Chains.* IEEE Software, 2021. [link](https://arxiv.org/abs/2104.06020) | How checksums and independent rebuilds establish that an artefact matches its source, the same idea as the per-file sha256 in `olivaw.toml` applied to the registry itself. |

## Open-source projects and datasets

| Project | What to read in it |
| --- | --- |
| [shadcn/ui](https://ui.shadcn.com/docs) | The model for this tool: a registry, an `add` command that copies source, and a diff command for updates. |
| [cargo-generate](https://github.com/cargo-generate/cargo-generate) | Template scaffolding for Rust projects, to compare with `olivaw init`. |
| [esp-generate](https://github.com/esp-rs/esp-generate) | Espressif's own `no_std` project generator; the reference for what an ESP32 scaffold should contain today. |
| [embedded-hal](https://github.com/rust-embedded/embedded-hal) | The trait boundary whose version churn motivates vendoring; components should be written against its 1.0 traits. |
| [probe-rs](https://probe.rs) | Flashing and debugging for the non-Espressif targets. |

## Where this could go next

- **Merge on update.** Keep the original of each vendored file and offer a three-way merge as analysed by Khanna et al., instead of only showing a diff.
- **A verifiable registry.** Sign or pin registry contents and verify them on `add`, following the supply-chain reasoning of Lamb and Zacchiroli, and Zimmermann et al.
- **Report drift across projects.** Dubinsky et al. show that the hard part of clone-and-own is knowing which copies are behind; `olivaw check` could report that for a whole workspace.
