# Software Supply Chain Attacks Explained

- Pillar: Cybersecurity
- Status: Evergreen / research required
- Audience: Developers, IT students, security learners, engineering teams
- Series: Security in 40 Seconds

## Editorial angle
Explain how modern software relies on deep trees of open-source and third-party dependencies, how a single compromised package or build pipeline can affect downstream users, and which defensive practices reduce exposure.

## Key questions
- Why does a small application often pull in hundreds of transitive dependencies?
- How can compromised maintainer accounts, typosquatted packages, or build-step tampering introduce risk?
- What defensive value do lockfiles, pinned versions, signed artifacts, and Software Bills of Materials (SBOMs) provide?
- How can engineering teams limit damage through minimal CI/CD permissions and dependency review?

## Accuracy notes
Explain acronyms such as SBOM and CI/CD on first use. Focus on root causes, documented supply-chain frameworks, and defensive controls; never provide instructions for poisoning packages or compromising build systems.
