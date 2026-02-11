# HAPR Wiki

**HAPR** (HAProxy Audit & Reporting Tool) is a Python CLI that audits HAProxy configurations against a security baseline across 13 categories. It parses configs, scores them, optionally performs live TLS scanning and CVE lookups, generates topology graphs, and produces self-contained HTML reports.

## Research Documents

- [Advanced Security Features Research](Advanced-Security-Features-Research) — In-depth research on HAProxy advanced security features including SPOE/SPOA, Lua scripting, mTLS, JWT validation, HTTP/2 hardening, and more, organized by assessment tier.
- [Gap Assessment Report](Gap-Assessment-Report) — Comprehensive gap assessment of the HAPR security baseline against HAProxy official documentation, DISA STIG, NIST, OWASP, PCI DSS, and other industry frameworks. Includes tiered level definitions, reclassification recommendations, and an implementation roadmap.
