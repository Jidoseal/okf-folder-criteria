---
type: reference
title: OKF Folder Criteria
description: Public, versioned criteria for a folder of working documents used by AI tools.
timestamp: 2026-12-22
owner: JidoSeal
status: draft
review_policy: Reviewed at each version and at least every 12 months
reviewed_at: 2026-12-22
next_review_at: 2027-12-22
---

# OKF Folder Criteria

Public, versioned criteria for the documents your AI tools work from. Current version: **[1.1.0](CRITERIA-1.1.0.md)**. It has four grades: OKF Certified, Bronze, Silver and Gold.

**Does your contract or certificate say 1.0.0?** Then read **[1.0.0](CRITERIA.md)**. It is unchanged and stays in force for every contract and certificate that names it. The [change log](CHANGELOG.md) says what 1.1.0 changes.

Version 1.0.0 renamed the grades, so read the name map in the change log before you compare 1.0.0 or 1.1.0 with [v0.9.2](https://github.com/Jidoseal/okf-folder-criteria/blob/v0.9.2/CRITERIA.md).

Version 1.1.0 checks a folder against two OKF versions, v0.2 and v0.3. The folder can meet one, both or neither. Only files with YAML frontmatter and a `type` are graded. A plain note is not graded. A JidoSeal certificate, free or paid, needs at least 25 graded files.

OKF Certified checks the OKF section 11 rules. For conformity, each graded document must also state its type, title, description, date and accountable owner (Bronze), and the folder needs a fingerprint tied to a source revision. Silver adds review fields. Gold adds AI-provenance fields.

Pick a folder, scan it, and compare the result with these rules. Or apply the rules by hand and keep a technical file.

**This is not full OKF validation.** OKF Certified covers the section 11 rules of OKF v0.2 and v0.3 only. See [section 7](CRITERIA-1.1.0.md#7-the-okf-check).

A scan result under 1.0.0 or later names the criteria version it applied. The [change log](CHANGELOG.md) records when each JidoSeal tool began to apply 1.1.0. Command line version 0.2.0 and earlier do not. See [section 3](CRITERIA-1.1.0.md#3-how-to-run-the-check).

| File | What it is |
|---|---|
| [CRITERIA-1.1.0.md](CRITERIA-1.1.0.md) | The criteria and check rules, version 1.1.0 (current) |
| [CRITERIA.md](CRITERIA.md) | Version 1.0.0, word for word as published |
| [CHANGELOG.md](CHANGELOG.md) | What changed, by version |
| [schema/](schema/) | JSON Schema for parsed frontmatter and for the evidence record |
| [data/key-aliases.json](data/key-aliases.json) | Native-language field spellings the scanner accepts |
| [data/spdx-licenses.json](data/spdx-licenses.json) | SPDX License List 3.29.0 ids, used by Gold check V5 |
| [examples/](examples/) | Small folders with expected results (`expected-1.1.json` for v1.1.0; `expected-1.0.json` for v1.0.0, worked out by hand) |

**Report an error:** [open an issue](https://github.com/Jidoseal/okf-folder-criteria/issues) or write to support@jidoseal.com. See [section 11](CRITERIA-1.1.0.md#11-report-an-error-or-comment).

**Scheme owner:** JidoSeal, which also sells certificates against these criteria. See [section 10](CRITERIA-1.1.0.md#10-how-jidoseal-uses-these-criteria).

These criteria are not a Google document or an ISO standard. JidoSeal holds no ISO accreditation. Nobody endorses them, and JidoSeal is not affiliated with Google or ISO.

**Licence:** [CC BY 4.0](LICENSE). The licence covers this repository only. It does not give any right to the JidoSeal name or marks.

The scanner's source is not part of this repository. This repository holds the rules, the schema, the data and the examples.

The `examples` folders contain files that fail on purpose. Both scan paths skip them here, through `.jidoseal/config.yaml`.
