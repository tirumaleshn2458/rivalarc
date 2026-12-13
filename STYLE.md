# Documentation standard

[Home](README.md) › Style

Every document follows the same frame so readers always know where they are and where to go next.

## Frame (generated)
1. **Title** (`# …`)
2. **Breadcrumb** and **previous / next** within the section, inside `<!-- nav -->` markers
3. **Body**
4. **Related documents**, generated from one relationship map and grouped by section, inside `<!-- related -->` markers

Do not edit the marker blocks by hand. The navigation and related-document blocks are generated from a single relationship table that is kept outside this repository.

## Body conventions by type
| Type | Required sections |
|---|---|
| **ADR** | Status · Context · Options · Decision · Consequences (positive / negative) · Revisit when |
| **Incident** | Summary table · Symptoms · Root cause · Why it was hard to find · Fix · Prevention · Takeaway |
| **System** | Goals · Data model · Flow · Failure modes · Limits and known gaps |
| **Product** | Summary · Evidence · What would change |

## Rules
- **Claim → evidence.** Cite the ADR, incident or system doc that backs a claim.
- **Numbers are measured**, with the source named, or they're omitted.
- **No secrets or identifiers**: no keys, bucket names, account ids, hostnames, tokens.
- **Unknowns are left out**, never guessed.
- **Gaps are documented** as plainly as strengths.
- **Terminology** follows the [glossary](GLOSSARY.md).
