# Contributing to the Cybersecurity Knowledge Base

We welcome contributions to expand this encyclopedic resource. To maintain the quality, safety, and reliability of the database, please adhere to the following guidelines.

## 🚦 Source Criteria
We aim for a high-volume, high-quality dataset (>90,000 sources). Valid sources include:
- **GitHub Repositories:** Security tools, PoCs (Proof of Concept), and analysis scripts.
- **Research Papers:** Academic and industry whitepapers.
- **APT Reports:** Official reports from vendors (Mandiant, CrowdStrike, Microsoft, etc.).
- **CVE Databases:** Vulnerability details.
- **Threat Intelligence Feeds:** IOC lists and actor profiles.
- **Technical Blogs:** Reputable security research blogs.

### 🚫 Prohibited Content
- **Live Malware:** Do NOT commit executable malware binaries (exe, dll, elf, etc.). Use hashes (SHA256) or password-protected archives if absolutely necessary for a private lab (though this repo is text-only).
- **Illegal Credentials:** Do NOT post dumped credentials, API keys, or personal data (PII).
- **Black Hat Tutorials:** Do NOT provide "How-to" guides for criminal activity. Focus on "How it works" and "How to stop it."

## 🧩 Deduplication & Validation
Before adding a new source:
1. **Search:** Check if the tool or technique is already documented.
2. **Verify:** Ensure the source is credible.
3. **Categorize:** Place it in the correct subdirectory (e.g., Network Attacks vs. C2).

## 📝 Contribution Format
When adding a new tool or technique analysis, please use the standard template found in the directory's `README.md`.

**Required Fields:**
- **Name:**
- **Type:** (e.g., Ransomware, Port Scanner)
- **Description:**
- **MITRE ATT&CK Mapping:** (ID and Name)
- **Detection:** (Log sources, Sigma rules)
- **Mitigation:** (Configuration, Patch)
- **References:** (Link to original sources)

## 🔄 Workflow
1. Fork the repository.
2. Create a feature branch.
3. Add your markdown analysis.
4. Run validation checks (ensure no binaries are included).
5. Submit a Pull Request.
