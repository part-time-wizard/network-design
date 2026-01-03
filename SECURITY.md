# Security Policy

## Scope

This repository contains **enterprise network design guidance, reference architectures, and example code** intended to support planning, evaluation, and implementation discussions.

Content in this repository:
- Is **illustrative and educational**
- May intentionally omit controls (e.g., authentication, authorization, logging) for clarity
- **Must be reviewed, tested, and validated** before use in production environments

This repository does **not** provide production-ready, compliance-certified, or fully hardened implementations.

---

## Supported Versions

Security updates apply only to content actively maintained on the default branch.

| Version / Branch | Security Support |
|------------------|------------------|
| `main` (current) | ✅ Yes |
| Tagged releases  | ⚠️ Best effort |
| Deprecated / archived content | ❌ No |
| Forks | ❌ No |

Previously published examples may remain available for historical or instructional value and **should not be assumed secure**.

---

## Reporting a Security Vulnerability

We follow **GitHub’s Security Advisory (GHSA) workflow** and **coordinated vulnerability disclosure** practices.

### Preferred Reporting Method (Recommended)

Use **GitHub Private Vulnerability Reporting**:

1. Go to the repository’s **Security** tab
2. Select **“Report a vulnerability”**
3. Submit a private report with:
   - A clear description of the issue
   - Affected files, examples, or design sections
   - Expected vs. actual behavior
   - Potential enterprise impact
   - Suggested remediation (if known)

This ensures the report remains private while we assess and remediate the issue.

---

### Alternate Reporting Method

If private reporting via GitHub is unavailable:

- Email: **[ADD SECURITY CONTACT EMAIL HERE]**
- Include the same details listed above
- Do **not** disclose publicly until coordinated remediation is complete

---

## Response and Remediation Process

| Step | Target Timeline |
|-----|----------------|
| Initial acknowledgment | Within **5 business days** |
| Triage and severity assessment | Within **10 business days** |
| Mitigation or fix (if accepted) | As soon as reasonably possible |
| Security Advisory publication | Coordinated with fix release |

If the issue is accepted:
- A **GitHub Security Advisory (GHSA)** will be created
- CVE assignment may be requested if appropriate
- Credit will be provided upon request

If declined:
- A rationale will be shared with the reporter

---

## Severity Assessment

Reported issues are evaluated using an **enterprise risk model**, considering:
- Likelihood of exploitation
- Impact to confidentiality, integrity, and availability
- Applicability to real-world enterprise deployments
- Whether the issue represents:
  - A vulnerable pattern
  - A misleading design assumption
  - An insecure default in example code

---

## Responsible Disclosure Expectations

We request that reporters:
- Avoid public disclosure until remediation is complete
- Allow reasonable time for investigation and fixes
- Coordinate disclosure timelines for high-impact findings

This helps protect organizations that may rely on this guidance.

---

## Out of Scope

The following are generally **out of scope**:
- Issues in third-party platforms, vendors, or products referenced
- Vulnerabilities introduced by user modifications
- Missing enterprise controls explicitly documented as out of scope
- Theoretical or academic attacks without realistic enterprise impact

---

## Enterprise Security Disclaimer

This repository:
- Does **not** guarantee compliance with frameworks such as:
  - NIST
  - ISO 27001
  - PCI DSS
  - HIPAA
  - SOC 2
- Should be reviewed by:
  - Network security architects
  - Risk and compliance teams
  - Platform owners

---

## Security Questions and Design Discussions

For **non-sensitive security questions, design tradeoffs, or clarification**:
- Use **GitHub Discussions**
- Do **not** use vulnerability reporting for general questions
