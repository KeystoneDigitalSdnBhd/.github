# Security Policy | Keystone Digital Sdn. Bhd.

**Public policy · 1 January 2027**

The uncompromisable trust in the post-quantum era.

## Scope and responsible entities

This public policy is the organization-wide default for repositories owned by [Keystone Digital Sdn. Bhd.](https://github.com/KeystoneDigitalSdnBhd) unless a repository publishes its own more specific policy. It covers Keystone Digital's software, public specifications and services it controls. This is public guidance, not proof of the deployment of any particular control or a disclosure of internal infrastructure.

Keystone Digital Sdn. Bhd. (Malaysia), Keystone Intelligence Global (Malaysia sole proprietorship), and Keystone Insights Corp. (Delaware, US) operate independently. Report an issue to the entity that owns or operates the affected asset. Shared heritage, domains, identifiers and technical integrations do not authorize cross-entity access or transfer of data.

## Where to report

| Entity / web properties | Vulnerability disclosure | Data protection enquiries | Abuse |
| --- | --- | --- | --- |
| Keystone Digital Sdn. Bhd. — keystonedigital.com.my | [admin@keystonedigital.com.my](mailto:admin@keystonedigital.com.my) | [owenlim@keystonedigital.com.my](mailto:owenlim@keystonedigital.com.my) | [contact@keystonedigital.com.my](mailto:contact@keystonedigital.com.my) |
| Keystone Intelligence Global — keystoneinsights.org / keystoneinsights.xyz | [admin@keystoneinsights.org](mailto:admin@keystoneinsights.org) (entity-level) | [owenlim@keystoneinsights.org](mailto:owenlim@keystoneinsights.org) | Dedicated property-specific contact not yet confirmed |
| Keystone Insights Corp. — keystoneinsights.us | [admin@keystoneinsights.us](mailto:admin@keystoneinsights.us) | [owenlim@keystoneinsights.us](mailto:owenlim@keystoneinsights.us) | [contact@keystoneinsights.us](mailto:contact@keystoneinsights.us) |

The data protection contacts are designated points of contact supplied by Keystone; applicable statutory appointment and notification requirements remain subject to entity-specific verification. No distinct `.xyz` property mailbox is asserted.

If GitHub private vulnerability reporting is enabled in the affected repository, use that channel or the designated security email. Do **not** post vulnerability details, secrets or affected personal data in public issues, discussions or pull requests. Do not send passwords, private keys, full data dumps or other unnecessary confidential material.

Include the affected repository, URL or service; affected version/commit if known; discovery date; minimal safe reproduction steps; expected and observed behavior; potential impact; and a secure reply channel.

## Responsible disclosure and authorized scope

We welcome good-faith reports. Publishing a security policy is not authorization to test live systems. Obtain explicit authorization for testing beyond ordinary permitted access. Use synthetic data and isolated environments where possible.

- Do not access, alter, copy or exfiltrate another person's information, credentials or records.
- Do not disrupt services, perform denial-of-service, phishing, social engineering or destructive activity.
- Stop and report immediately if you encounter sensitive data or unintended access.
- Third-party platforms, cloud providers, government and financial services, and other entities' systems are not made in scope by a Keystone link or integration.
- Coordinate disclosure with the responsible entity. No bounty, safe-harbor undertaking, guaranteed response time or guaranteed resolution is implied.

## Security boundaries and required properties

These are design and review requirements; assess implementation against evidence.

- **Identity and access:** least privilege, explicit authorization before access or mutation, role and entity segregation, strong authentication, scoped credentials and revocable permissions. Technical access alone is not authorization.
- **Trust and confidentiality:** preserve entity, tenant and user boundaries. Verify the source and intended audience before exporting or sharing information. Use authenticated, encrypted transport and appropriate protection at rest.
- **Post-quantum readiness:** maintain algorithm and key inventories, cryptographic agility, secure key storage, rotation and revocation. Assess migration to standardized post-quantum algorithms (see [NIST PQC standards](https://csrc.nist.gov/projects/post-quantum-cryptography)) through compatibility and risk review. Do not claim post-quantum deployment or certification without evidence.
- **Software supply chain:** review dependencies and licenses, verify provenance, protect signing and release authority, separate test and production, use minimal CI permissions, review changes, and maintain rollback paths.
- **Data sovereignty:** Malaysia and the United States are approved jurisdiction candidates, not blanket permission for cross-border transfer. Identify the responsible entity, data class, purpose, actual storage and processing locations, and applicable law before sharing or moving records.
- **Automation and AI:** no unrestricted agent access, unauthorized live retrieval, collection or model training. Human reading and ordinary public search indexing are permitted subject to published access rules and applicable licenses. Robots directives do not replace authentication or authorization.
- **Secure handling:** validate untrusted input; prevent injection, unauthorized actions, credential disclosure and unintended cross-entity data flows. Agents and automated tools require scoped authority and human approval at material decision boundaries.

Report real control failures, including unauthorized data or account access, insecure secret handling, cross-entity isolation failures, unauthorized command execution or release, exploitable input handling, and compromised supply-chain integrity. Assess severity using demonstrated reachability, affected assets, likelihood and impact; no blanket exclusions for dependency or configuration vulnerabilities.

Supported versions are identified in each project's release and maintenance documentation; no support window is asserted here for undocumented versions.

## Personal data incident response

The responsible entity should receive and record a suspected incident, contain exposure while preserving evidence, assess affected data and potential harm, escalate to its authorized incident lead and data protection contact, determine legally applicable notification requirements, remediate, recover and document decisions. Notifications to regulators and affected persons are made where legally required. Do not publish sensitive incident information or imply a fixed notification deadline across all jurisdictions.

Data protection requests (including access, correction and withdrawal of consent) should be routed to the appropriate entity's data protection contact above; abuse and vulnerability channels remain separate. Applicable Malaysian PDPA requirements and US law must be assessed by the relevant entity.

## Public reference and limitations

- [Keystone Digital organization profile](https://github.com/KeystoneDigitalSdnBhd)
- [Public registry, social, trust and policy kit](https://github.com/KeystoneDigitalSdnBhd/whatwedo/blob/7e0ef5dff48423e675f2e816f77b44d8be3ada65/keystone_public_registry_trust_policy_kit.txt) — source snapshot; its draft proposals do not establish live controls, statutory compliance or authorization. Current entity assignments and contact directions above supersede conflicting draft placeholders.
- [RFC 9116 security.txt](https://www.rfc-editor.org/rfc/rfc9116) — verify actual availability, scope and expiry on a domain before relying on it.

No secret material, internal network details, credentials, personal recovery methods, billing information, or private incident records belong in this public policy. Internal standards and deployment evidence remain separately controlled by the responsible entity.
