# Sudeep Ravichandran

**Security Engineering · Detection & Response · AI Security**

I build security tools and research defensive systems across AI agents, network infrastructure, and security operations.

Currently pursuing an M.S. in Cybersecurity Risk Management at Indiana University Bloomington and conducting AI agent security research at ASPIRE Lab.

[Portfolio](https://sudeepdev.netlify.app) · [LinkedIn](https://linkedin.com/in/sudeep72) · [Email](mailto:sudeep7217@gmail.com)

## Areas of Focus

- Detection engineering and detection-as-code
- AI agent security and adversarial evaluation
- Security infrastructure and runtime isolation
- Security automation and applied machine learning

## Open Source Contributions

[![OpenShell](https://img.shields.io/badge/OpenShell-Contributor-76B900?style=flat-square&logo=github&logoColor=white)](https://github.com/ai-openshell) [![NVIDIA](https://img.shields.io/badge/NVIDIA-OpenShell-76B900?style=flat-square&logo=nvidia&logoColor=white)](https://github.com/ai-openshell)

External contributor to [OpenShell](https://github.com/ai-openshell/openshell), a runtime for running autonomous AI agents safely and privately. Each change below was reviewed and merged by project maintainers.

**[ai-openshell/openshell #6761](https://github.com/ai-openshell/openshell/pull/6761): fix(cli): explain how running processes pick up rotated provider credentials** · ✅ Merged Dec 19, 2026

- **Problem:** after `openshell provider update` rotated a static provider credential, the CLI didn't say that processes already running in attached sandboxes keep using their old credential reference, so operators could think the rotation was finished when it wasn't ([#5293](https://github.com/ai-openshell/openshell/issues/5293)).
- **Change:** the command now prints a short reminder after a successful update. It tells operators to use `sandbox exec` for new clients, or `sandbox stop`/`start` to restart a sandbox's main process. It also mentions stable placeholders or gateway-managed refresh for live rotation. The reminder only appears in table output when sandboxes are attached. JSON/YAML output and permissions don't change.
- **Verification:** added integration tests that check when the reminder appears and confirm that no credential values are printed and no extra profile reads happen. Also tested by hand on a rootless Podman gateway, where an existing process kept the old credential and a new or restarted process picked up the new one. Provider docs were updated to match.
- **Tech:** Rust · CLI · credential rotation · secrets handling · sandbox lifecycle

**[ai-openshell/sdk-python #100](https://github.com/ai-openshell/sdk-python/pull/100): fix(sdk): send gateway oidc_scopes on OIDC token refresh** · ✅ Merged Dec 18, 2026

- Fixed the SDK's OIDC refresh-token grant, which left out the gateway's configured scopes. Without them, automatic token refresh could fail with identity providers that require `scope`, such as Microsoft Entra ID. The change also shares the scope-parsing logic and adds regression tests.
- **Tech:** Python · OAuth 2.0 / OIDC · authentication

**Review and testing:** validated Docker and Podman runtime changes (sandbox lifecycle, cleanup, gateway recovery) on Linux for the merged [openshell #6491](https://github.com/ai-openshell/openshell/pull/6491).

## Selected Projects

| Project | Description |
| :--- | :--- |
| AgentSec | Adversarial evaluation and layered defenses for autonomous AI agents |
| [NanoSIEM](https://github.com/Sudeep72/nano-siem) | Detection-as-code, event correlation, and AI-assisted security analytics |
| [NanoVault](https://github.com/Sudeep72/nano-vault) | Secure secrets management, encrypted credential storage, and MCP integration for AI agents |
| [ZeroSight](https://github.com/Sudeep72/zerosight) | Explainable network anomaly detection and behavioral analytics |
| [SecureZone](https://github.com/Sudeep72/SecureZone_SNS_Project) | Multi-layer network security and automated threat response |

## Research

- **LogREx:** LLM and knowledge graph-based log anomaly detection. Springer LNNS, CIS 2025.
- **PCMedIR:** Privacy-preserving cross-modal medical image retrieval. Springer LNNS, ICCIS 2024.
- **Ongoing Research:** AI agent security, indirect prompt injection, and defense-in-depth at ASPIRE Lab.

## Technologies

`Python` `Linux` `FastAPI` `React` `Sigma` `MITRE ATT&CK` `Splunk` `scikit-learn` `LLMs` `Git`

---

Building secure, observable, and resilient systems.
