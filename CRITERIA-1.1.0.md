---
type: specification
title: OKF Folder Criteria v1.1.0
description: The public check rules for a folder of working documents used by AI tools.
timestamp: 2026-12-22
owner: JidoSeal
status: published
review_policy: Reviewed at each version and at least every 12 months
reviewed_at: 2026-12-22
next_review_at: 2027-12-22
---

# OKF Folder Criteria, version 1.1.0

| | |
|---|---|
| Version | 1.1.0 |
| Date | 2026-12-22 |
| Scheme owner | JidoSeal |
| Written for | Folders in Open Knowledge Format (OKF) v0.2 or v0.3 |
| Change log | [CHANGELOG.md](CHANGELOG.md). Version 1.1.0 checks two OKF versions and grades only files that carry OKF frontmatter with a `type`. Section 12 lists what changed. |
| Machine-readable form | [schema/okf-folder-criteria-1.0.schema.json](schema/okf-folder-criteria-1.0.schema.json) (a partial aid; this document is the rule). The fields of each grade did not change, so v1.1.0 uses the v1.0.0 schema for one graded file. |
| Previous version | [v1.0.0](CRITERIA.md), unchanged. It stays in force for every contract and certificate that names it. |

## 1. What this is

A folder of documents can guide an AI tool's work. These criteria say what each document must state, and what evidence must tie the folder to its source.

There are four grades, each built on the one below: OKF Certified, Bronze, Silver and Gold.

The check covers two versions of OKF: **v0.2 and v0.3**. A folder can meet one of them, both or neither. The check tests every folder against both. If a folder declares an OKF version, the check does not use it.

**This is not full OKF validation.** The check covers the conformance rules in section 11 of each OKF version only. Section 7 says how each is read.

This is not a Google document. It is not an ISO standard. JidoSeal holds no ISO accreditation. Nobody endorses these criteria, and JidoSeal is not affiliated with Google, ISO or anyone else named here.

## 2. Terms

- **Folder**: the set of files named as the subject of the evidence.
- **In-scope file**: a file that scope rules S1 to S4 leave in.
- **Graded file**: an in-scope file that passes O1 and O2. It has YAML frontmatter that parses, with a populated `type`.
- **File that is not graded**: any other in-scope file, such as a plain note with no frontmatter. It gets no grade, does not lower the folder grade, and does not count toward a certificate.
- **Passes a version's rules**: the folder passes every rule that section 5 lists for that OKF version.
- **Meets a version**: the folder passes that version's rules **and** has at least 25 graded files.
- **Populated**: a value that passes rule P2.
- **Scan date**: the UTC date the scan starts. The evidence records it (rule R3).
- **ISO date**: a value that matches `^\d{4}-\d{2}-\d{2}(T[0-9:.]+(Z|[+-]\d{2}:\d{2}))?$` and is a real calendar date. An unquoted YAML date, which a YAML parser reads as a date, also counts as an ISO date.
- **Rule ID**: a stable name for one rule. Quote it in a contract, a report or an error report.
- **Checked by tool**: the scanner tests it. **Recorded by supplier**: the supplier states it, and the scanner does not test it.

## 3. How to run the check

Pick a folder, scan it, and compare the result with these rules.

**Check which version your tool applied.** A scan result under v1.0.0 or later names the criteria version it applied. The [change log](CHANGELOG.md) records when each JidoSeal tool began to apply v1.1.0. Command line version 0.2.0 and earlier do not. If your tool applied an earlier version, cite the version it applied, or apply these rules by hand (section 6).

## 4. Scope and parsing rules

| ID | Rule | Who checks |
|---|---|---|
| S1 | A file is in scope if its name ends in `.md`, in lower case. | Tool |
| S2 | `index.md` and `log.md` are out of scope at any depth. OKF reserves these names. The rules for each OKF version check them (section 5). They are never graded. | Tool |
| S3 | Files and folders whose names start with a dot are out of scope. | Tool |
| S4 | The supplier may exclude paths by regular expression, under `machine_extra_excludes` in `.jidoseal/config.yaml`. A reader should ask to see this file. If the file has an unknown key, a wrong type or a pattern that will not compile, the scan is refused. | Tool (section 8 lists the differences) |
| S5 | A symbolic link that leads outside the folder stops the whole scan. | Tool, command line only |
| P1 | Frontmatter is the block between a first line that is `---` and a later line that is `---`. Nothing may come before the `---` on either line, and only spaces or tabs may follow it. A byte order mark is removed first. For the field rules (F, G and V), leading tabs are expanded and full-width colons on recognised keys are repaired. Rules O1 and N1 make no repairs. | Tool |
| P2 | A value is populated unless it is null, a blank or whitespace-only string, an empty list or an empty mapping. Numbers, booleans and dates are populated. | Tool |
| P3 | If there is no frontmatter, the block has no closing line, the YAML does not parse, or the block is not a mapping, nothing in the file is populated. | Tool (section 8 lists the differences) |

## 5. Rules

### OKF rules: one set for each OKF version

A folder passes a version's rules only if it passes every rule in that version's table.

**OKF v0.2.** These are the v1.0.0 rules, unchanged.

| ID | Rule | Applies to |
|---|---|---|
| O1 | The file has a frontmatter block that parses as a YAML mapping when read strictly: a byte order mark is removed, and nothing else is repaired. | Each in-scope file |
| O2 | The frontmatter has a populated key spelled exactly `type`. A native-language spelling does not count here. | Each in-scope file |
| O3 | Every `index.md` and `log.md` in the folder follows its section of OKF v0.2. Section 7 says how. A folder with neither file passes. | The folder |

**OKF v0.3.** These rules are new in v1.1.0.

| ID | Rule | Applies to |
|---|---|---|
| N1 | If the file has a frontmatter block, the block has a closing line and parses as a YAML mapping when read strictly, as in O1. An empty block passes. A file with no block passes. | Each in-scope file, and each `index.md` and `log.md` |
| N2 | Every `index.md` and `log.md` in the folder follows its section of OKF v0.3. Section 7 says how. A folder with neither file passes. | The folder |
| N3 | No `log.md` has a frontmatter block. | Each `log.md` |

So a plain note with no frontmatter fails v0.2 and does not fail v0.3. A file that has frontmatter and no `type` also fails v0.2 and does not fail v0.3. Neither file is graded.

**A broken block fails both versions.** One file whose frontmatter does not parse, or has no closing line, is enough for the folder to pass neither version's rules. This includes a plain note whose first line is `---` used as a horizontal rule. To correct it, remove that first line or make the block valid.

### Which files are graded

O1 and O2 also decide which files are graded, whichever OKF version the folder passes. The field rules below decide the grade of a graded file. A file that is not graded needs none of these fields.

### Bronze fields

Each rule passes if at least one listed key is populated.

| ID | Field | Keys that count |
|---|---|---|
| F1 | Type | `type` |
| F2 | Title | `title` |
| F3 | Description | `description`, `desc` |
| F4 | Date | `timestamp`, `updated`, `created`, `date`, `generated.at` |
| F5 | Accountable owner | `owner`, `author`, `generated.by` |

### Silver fields

| ID | Field | Keys that count |
|---|---|---|
| G1 | Lifecycle status | `status` |
| G2 | Review policy | `review_policy` |
| G3 | Last review date | `reviewed_at` |
| G4 | Next review date | `next_review_at` |

The four grades need the same fields as in v1.0.0. No field is added for OKF v0.3. Any other field in a file is ignored.

The scanner also accepts native-language spellings for F1 to F5 and G1. They are listed in [data/key-aliases.json](data/key-aliases.json), for 11 locales. G2, G3 and G4 have none. A file that spells `type` in another language passes F1 and fails O2, so it is not graded. `stale_after` is recognised, and is not required.

### Gold checks: AI provenance

Each check fails if a field it needs is missing. No check makes a network call: a URL is checked for form only, and never fetched.

| ID | Field | Check |
|---|---|---|
| V1 | `ai_involvement` | Exactly one of `none`, `assisted`, `generated`. |
| V2 | `sources` | Present and a list. Each entry has `author`, a non-empty string, and `resource`, which is one of: a URL matching `^https?://[^\s]+$`; a path, relative to the folder root, to a file that exists in the folder; or a scheme id matching `^(doi\|isbn\|urn\|arxiv\|issn):[^\s]+$`. Anything else fails. An empty list passes only when `ai_involvement` is `none`. |
| V3 | `sources[].retrieved_at` | Required on each entry whose `resource` is a URL. An ISO date, not after the scan date. |
| V4 | `generated`, `verified` | When `ai_involvement` is `assisted` or `generated`: `generated.by` and `generated.at` are present, `generated.at` is an ISO date, and `verified` is a list with at least one entry whose `by` matches `^human:[A-Za-z0-9._@-]+$` and whose `at` is an ISO date on or after `generated.at` and not after the scan date. |
| V5 | `license` | One of `proprietary`, `internal`, `LicenseRef-` followed by letters, digits, dots or hyphens, or a current id in the SPDX License List version 3.29.0, as copied in [data/spdx-licenses.json](data/spdx-licenses.json). Expressions with `AND`, `OR` or `WITH` are not accepted. |
| V6 | `generated.by` | When present, matches `^(human\|process\|team):[A-Za-z0-9._@-]+$`. |

When an ISO date has a time, V3 and V4 compare only its date part, in UTC. SPDX ids match case-sensitively. A V2 path may not start with `/` or contain a `..` segment.

`sources`, `generated` and `verified` are OKF v0.2 fields. `ai_involvement`, `license` and `retrieved_at` inside a `sources` entry are JidoSeal fields. V1 to V6 have no native-language spellings.

### What these rules do not check

- **Form only.** The scanner does not judge whether any value is true.
- A `next_review_at` date in the past still passes G4.
- F5 passes on any populated value. The owner need not be a real person.
- F4 passes on any populated value. It need not be a valid date.
- V2 does not check that a source exists, says what the file says, or was written by its `author`. V4 does not check that a person reviewed the file.
- The scanner does not read the body of a document, except the headings in `index.md` and `log.md`.
- The OKF version that a folder declares is not used, and not compared with the result.

## 6. Grades and conformity

### File grade

This table is the same as in v1.0.0. Each grade needs everything the grade below it needs.

| Grade | A file needs |
|---|---|
| none (not graded) | O1 or O2 fails |
| OKF Certified | O1 and O2 |
| Bronze | O1, O2 and F1 to F5 |
| Silver | O1, O2, F1 to F5 and G1 to G4 |
| Gold | O1, O2, F1 to F5, G1 to G4 and V1 to V6 |

In machine-readable output the grades are written `none`, `okf-certified`, `bronze`, `silver` and `gold`.

### Folder result

- **OKF versions**: v0.2, v0.3, both or neither. The result keeps two things apart: the versions whose rules the folder passes, and the versions it meets (section 2). A folder that passes a version's rules with fewer than 25 graded files does not meet that version yet.
- **Folder grade**: the lowest grade of any graded file. A file that is not graded does not lower it. The folder grade is `none` if the folder passes neither version's rules, or if it has no graded files.
- **Coverage**: for each of OKF Certified, Bronze, Silver and Gold, the percentage of in-scope files at that grade or above, to one decimal place.
- **Score**: the mean of the four coverage figures, taken before rounding, then rounded half up to a whole number. The method is the same as in v1.0.0.

**Coverage and score still use every in-scope file.** A file that is not graded counts there as `none`. So plain notes lower the score, and do not lower the grade.

The folder grade needs no minimum file count. Meeting an OKF version does, and so does a JidoSeal certificate (section 10).

### Evidence rules

| ID | Rule | Who checks |
|---|---|---|
| R1 | **Fingerprint.** Record the root hash of the folder's in-scope files, computed as below. It covers every in-scope file, graded or not. | Tool |
| R2 | **Revision tie.** Record the source revision the scan ran on: a git commit or a dated snapshot. | Recorded by supplier |
| R3 | **Which folder.** Record the folder path that the evidence covers. Also record the criteria version and the scan date. | Recorded by supplier |

The fingerprint does not read git. The scanner does not test R2 or R3. They are a statement by the supplier, in the form of [schema/evidence-1.1.schema.json](schema/evidence-1.1.schema.json). The form also has optional places for the OKF versions passed and met, and for the number of files that are graded and not graded.

**R1 method.**

1. For each in-scope file, take the SHA-256 of its raw bytes. The leaf is `sha256:` plus the first 16 hex characters.
2. Order the leaves by sorted relative path.
3. To join a pair, take the SHA-256 hex of the two strings joined left then right, as UTF-8. If a level has an odd count, repeat its last entry.
4. Repeat until one value is left. That is the root.
5. A folder with no in-scope files has the SHA-256 of empty input as its root.

A one-byte change in a file changes the root. So does adding or removing an in-scope file.

### Conformity

A folder conforms to OKF Folder Criteria v1.1.0 if:

1. the folder passes the rules of at least one OKF version, v0.2 or v0.3,
2. it has at least one graded file, and every graded file is Bronze or above, and
3. the evidence records R1, R2 and R3.

OKF Certified is not enough for conformity. Silver and Gold are optional higher grades. Conformity needs no minimum file count. A JidoSeal certificate does (section 10).

**A folder can conform and still hold files that are not graded.** Those files need not state a type, a date or an owner. Ask the supplier how many there are. A buyer who needs every in-scope file to carry the Bronze fields can cite [v1.0.0](CRITERIA.md), or say so in the contract.

A supplier may show conformity without any JidoSeal tool. Apply the rules in this document and keep a technical file: one entry per rule ID, the result, and how it was found. [examples/expected-1.1.json](examples/expected-1.1.json) shows the expected v1.1.0 result for three small folders.

## 7. The OKF check

Section 11 of each OKF version sets its conformance rules. Rules O1, O2 and O3 are the v0.2 rules, as read here. Rules N1, N2 and N3 are the v0.3 rules, as read here. They apply to in-scope files, and to the `index.md` and `log.md` files that S3 and S4 leave in.

| What is checked | OKF v0.2 | OKF v0.3 |
|---|---|---|
| A document with no frontmatter block | Fails (O1, O2) | Passes, and is not graded |
| A document with frontmatter and no populated `type` | Fails (O2) | Passes, and is not graded |
| A document with a block that does not parse, or has no closing line | Fails (O1, O2) | Fails (N1) |
| `index.md` at the folder root | Any frontmatter may carry only `okf_version`. At least one heading (O3). | Frontmatter may carry any keys, and must parse (N1). At least one heading (N2). |
| `index.md` in a subfolder | No frontmatter. At least one heading (O3). | No frontmatter. At least one heading (N2). |
| `log.md` | Any frontmatter must parse. `##` headings must be dates in `YYYY-MM-DD` form, newest first (O3). | No frontmatter (N3). `##` headings must be dates in `YYYY-MM-DD` form, newest first (N2). |

A document here is any in-scope file. The key must be spelled `type`: a native-language key passes F1 but does not count as `type`.

Passing v0.3 does not always follow from passing v0.2. A folder whose `log.md` has valid frontmatter can pass v0.2 and fail v0.3.

**How versions are named.** A result or a certificate that states OKF versions names each version the folder meets, lowest first: "OKF v0.2", "OKF v0.3", or "OKF v0.2 and v0.3". It does not name a version the folder does not meet. OKF versions and the criteria version are different numbers: "1.1.0" is the version of this document.

F2 to F5, G1 to G4 and V1 to V6 go beyond OKF. OKF requires no document field except `type`. Missing these fields does not make a file fail OKF.

## 8. Where the two scan paths differ

These are differences in how the two paths read a folder. They apply to the JidoSeal tools that apply v1.0.0, and to the first tools that apply v1.1.0. The effects on OKF versions are those under v1.1.0. Under v1.0.0, a broken block gives the file grade `none`. These differences are not extra rules. Compare like with like, and name the path in the evidence.

The two paths agree on `index.md` and `log.md`, on dot-files and dot-folders, and on `.jidoseal/config.yaml` excludes. They agree on most malformed YAML: `type: [unclosed` is a broken block on both paths. The table lists the cases we know where they do not agree. Some of these cases can change the OKF versions a folder passes: a broken block fails both, and a skipped folder is not checked at all.

| Case | Command line | Browser Self-Check |
|---|---|---|
| Folders `node_modules`, `.git`, `.github`, `.next`, `dist`, `build`, `extensions`, `venv`, `.venv`, `virtualenv`, `site-packages`, `__pycache__`, `.openclaw`, and `docs/plugins`, `docs/providers`, `docs/reference` | Read, unless a dot-folder or excluded | Skipped |
| Fingerprint of a file with a byte order mark | Hashes raw bytes | Hashes the decoded text, so the root can differ |
| Frontmatter written with an explicit key (`? type`) or as one flow mapping (`{type: note}`) | Parses | Refused as a broken block, so the folder passes neither OKF version |
| An unquoted date in frontmatter that is not a real date (`reviewed_at: 2026-02-31`) | Version 0.2.0 stops the whole scan with an error. The first version that applies v1.1.0 reads it as text, as the browser does | Read as text. The field is populated, and the value is not an ISO date |
| Patterns in `machine_extra_excludes` | Python regular expressions | JavaScript regular expressions. Python-only syntax such as `\A`, `\Z` and `(?P` is refused. `\w`, `\d` and `\b` read only ASCII, so a file name with other characters can match differently |
| Record of `.jidoseal/config.yaml` | sha256 written to the manifest | sha256 shown on the results screen, and stored in JidoSeal's record of a certificate bought from the browser. The public certificate page does not show it |

See [examples/expected-1.1.json](examples/expected-1.1.json) for both results on one folder.

## 9. What these criteria do not show

A pass does not show that the content is correct or that any instruction is safe. It does not show that the supplier is secure or complies with any law. It does not show that an AI tool reads the folder.

A pass says nothing about files that are not graded, except that they did not make the folder fail the OKF version it passed.

A result that names an OKF version means only that the folder met that version's rules as read in section 7, with at least 25 graded files. It is not approval by the authors of OKF.

Bronze checks fields that help evidence identification of documented information, of the kind ISO 9001 clause 7.5 describes. Silver adds review and change fields. Neither shows conformity with ISO 9001 or with ISO 30401.

Gold checks that provenance and AI-involvement fields exist, are well-formed and agree with each other. It does not check that the fields are true. It is not ISO/IEC 42001 certification, an AI Act conformity assessment, or legal advice.

## 10. How JidoSeal uses these criteria

- JidoSeal writes these criteria, grades against them and sells certificates. Its tools can also fill in missing fields. That is a conflict of interest. Weigh it.
- A buyer's clause may require an assessor that did not fix or advise on the folder. Check that before you rely on any certificate, including ours.
- JidoSeal issues a certificate from the grade, score and root that the customer's own scan reports. JidoSeal does not see the files and does not compute the result again. A person reviews after issue.
- **At least 25 graded files.** JidoSeal issues a certificate, free or paid, only for a folder that meets at least one OKF version. So the folder needs at least 25 graded files. The same is needed to renew a certificate under v1.1.0. Files that are not graded do not count. This is not part of any grade.
- A certificate can be earned at any grade on OKF v0.2, on v0.3 or on both. JidoSeal records with the certificate the OKF versions that the folder met.
- A certificate names the criteria version it was issued under, and keeps that version's grade name.
- **Certificates issued under v1.0.0 stay as issued.** They keep saying v1.0.0 and are not graded again. If the holder renews from a new scan made under v1.1.0, the renewed certificate says v1.1.0.
- A certificate issued as Gold under v0.9.2 stays a v0.9.2 Gold certificate. It is not a v1.0.0 or v1.1.0 Gold certificate.
- These criteria do not name a sole assessor. Anyone may assess against them.

## 11. Report an error, or comment

We want comments, above all from buyers and from people who build checkers.

- Open an issue: <https://github.com/Jidoseal/okf-folder-criteria/issues>
- Or write to support@jidoseal.com

To report an error, give the version, the rule ID, a small example file, what you expected and what you saw. If the scanner and this document disagree, tell us which path you used. We will correct one of them and record it in the change log.

There is no appeals process, because the checks are binary and repeatable. Anyone can re-run the published check on the same folder and get the same grade. If you think the tool got it wrong, email support@jidoseal.com with the folder's result. A confirmed tool error is fixed, and the folder is re-run at no charge. Details: <https://jidoseal.com/vendors#conflict-and-errors>.

## 12. Versions

Each version is a tagged release that does not change once published. A correction gets a new version and a change log line. Cite the version number in a contract. Earlier versions stay published at their tags. Version 1.0.0 also stays in this folder, word for word, as [CRITERIA.md](CRITERIA.md).

**What changed since v1.0.0**

- The check covers OKF v0.2 and v0.3. Version 1.0.0 covers v0.2 only. Rules N1, N2 and N3 are new. O1, O2 and O3 did not change.
- Only files with frontmatter that parses and a populated `type` are graded. Under v1.0.0 a plain note made the folder grade `none`. Under v1.1.0 it is not graded, and the folder can still pass OKF v0.3.
- The folder grade is the lowest grade of the graded files, and needs at least one OKF version's rules to pass.
- The 25 files that a JidoSeal certificate needs are now graded files, not in-scope files.
- Conformity needs one OKF version's rules, not O3 alone, and Bronze on every graded file, not on every in-scope file.

**What did not change:** the scope rules, the fields of the four grades, coverage, score, the fingerprint and rules R1 to R3.

A folder with at least one in-scope file that conforms to v1.0.0 also conforms to v1.1.0. The reverse is not always true: a folder that passes only OKF v0.3 does not conform to v1.0.0.
