# Issue management

This document defines the common issue management conventions for BezotCorp repositories.

## Independent concerns

- Status: the current state of work.
- Nature: the purpose of an issue, independent of the template used.
- Hierarchy: the relationship between issues.
- Classification: the functional domains concerned by an issue.

GitHub native statuses, including Backlog and Todo, describe the state of work, not its nature or hierarchy.

## Issue templates

- Bug report: report unexpected behavior with reproduction steps and expected behavior.
- Issue: define operational work, including new functionality, maintenance and refactoring, using Description, Scope, Requirements, Breaking changes and Hierarchy.
- Backlog / TODO: organize existing or potential work from which operational issues may be derived, including before those issues exist.

## Hierarchy

Declare the hierarchy using the following Markdown section:

```markdown
## Hierarchy
Parent: none
```

| Value | Meaning |
| --- | --- |
| `none` | Independent issue without a parent. |
| `base` | Root issue from which a cascade of issues originates. |
| `epic` | Large undertaking composed of multiple issues. |
| `reference` | Reference Backlog / TODO issue from which operational issues may be derived. |
| `#<number>` | Issue attached to the identified direct parent. |

Use lowercase canonical values.

A base issue originates a cascade of work. An epic groups the work required to achieve an overall objective. A reference provides a plan from which operational work is derived.

Backlog / TODO issues maintained in Backlog or Todo use `Parent: reference` when they serve as the origin of operational issues.

```markdown
## Hierarchy
Parent: reference
```

An operational issue derived from issue 68 declares:

```markdown
## Hierarchy
Parent: #68
```

A reference is an actual parent issue, not merely a textual reference. GitHub native parent-child relationships represent the declared hierarchy.

Changing an issue's status does not change its hierarchy.

## Functional classification

Use labels in the following formats:

```text
domain: <name>
subdomain: <name>
```

A domain identifies a broad functional responsibility. A subdomain identifies a more specific responsibility within a domain.

Names are lowercase English and remain identical across translations. Subdomain labels do not repeat their parent domain name. Each repository documents its domains, subdomains, their relationships and their responsibilities.

An issue may concern multiple domains and subdomains. Assign the corresponding domain whenever assigning a subdomain.

Classification is independent of status, nature and hierarchy.

## Backlog / TODO

A Backlog / TODO issue contains the following sections:

- Objective.
- Backlog / TODO.
- Completion criteria.
- Hierarchy.

Operational issues derived from a plan use the appropriate issue template and declare their parent in the Hierarchy section. Parent and child issues retain independent statuses and classifications.

## Automation

The reference hierarchy extends the existing none, base, epic and numbered-parent conventions without changing their meaning.

Automation support for reference may be implemented separately. This document does not define new automatic closure rules.

## Documentation ownership

This document is the common source of truth for issue management conventions across BezotCorp repositories.

Repository documentation defines repository-specific taxonomies and references these common conventions rather than duplicating them. Templates and automations must remain consistent with the documented conventions.
