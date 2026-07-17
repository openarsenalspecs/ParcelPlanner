# Contributing to ParcelPlanner

Thank you for your interest in contributing to ParcelPlanner. This project is an AGPL 3.0+ open-source platform built on official public law to help users understand what can be built, developed, or purchased on a parcel of land.

We welcome contributions that improve zoning analysis, legal research accuracy, jurisdiction coverage, AI reasoning, data parsing, and system architecture.

---

## How to Contribute

### 1. Fork the Repository
Create your own fork of ParcelPlanner to begin development.

### 2. Create a Feature Branch
Use a descriptive branch name related to your change:
- feature/zoning-parser-improvements
- feature/adu-rule-engine
- fix/jurisdiction-mapping-bug

### 3. Make Your Changes
Ensure your contributions align with the system design:
- All legal and zoning logic must rely on official government sources
- No third-party summaries may be used as authoritative data
- Modules should remain independent and reusable

### 4. Test Your Changes
Before submitting:
- Validate jurisdiction mapping accuracy
- Ensure zoning logic is consistent with official ordinances
- Verify no prohibited data sources are used

### 5. Submit a Pull Request
Clearly describe:
- What was changed
- Why it was changed
- Which jurisdiction or module it affects
- Any legal sources used

---

## Contribution Standards

All contributions must follow these rules:

- Must comply with AGPL 3.0+ licensing
- Must not introduce non-governmental sources as authoritative legal references
- Must preserve modular architecture
- Must maintain separation between data ingestion, legal parsing, and AI reasoning layers
- Must document any new jurisdiction support clearly

---

## Code Quality Expectations

- Write modular, reusable components
- Avoid hardcoding jurisdiction-specific rules where possible
- Prefer plugin-based extensions
- Include clear documentation for new modules
- Maintain strict separation of concerns between:
  - Location processing
  - Legal parsing
  - Financial modeling
  - AI reasoning

---

## Legal Data Requirements

Any code dealing with zoning or legal interpretation must:

- Reference official government documents
- Include jurisdiction, section, and effective date where applicable
- Avoid assumptions not supported by law
- Be traceable to source material

---

## Code of Conduct

- Be respectful and constructive
- Focus on improving property intelligence and legal clarity
- Avoid introducing biased or non-verifiable real estate interpretations
- Collaborate in good faith with other contributors

---

## License & Notice Requirements

ParcelPlanner is released under the **GNU Affero General Public License v3.0 or later (AGPL-3.0+)**.   
By contributing to this project, you agree that your contributions will also be released under this license.

Please note the following:

- All contributions must comply with the **AGPL-3.0+** terms.  
- Under **Section 7** of the license, all redistributions, forks, and derivative works must preserve attribution to:  
  **Roxanne Ardary** and **[roxanneardary.com](https://www.roxanneardary.com/)**.  
- ParcelPlanner specificiations are free to use with attribution. A Specification Branding License can be negotiated upon request.
- The project's **notice.md** file tracks attribution requirements and contributor acknowledgments.   
  Any update that adds new contributors or modifies attribution should also update `notice.md`. 
- When submitting a pull request, ensure that any new files maintain the attribution headers where applicable.
- Network-deployed versions of this software must also remain fully AGPL-3.0+ compliant, including exposure of source code modifications when applicable under the license.

For full legal details, please refer to the AGPL-3.0+ license and the project's `notice.md` file.

**Open Arsenal Hub**  
[https://gitlab.com/Roxanne_Ardary/open-arsenal-specs](https://gitlab.com/Roxanne_Ardary/open-arsenal-specs) 