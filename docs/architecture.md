# Architecture policy

This policy defines the common architecture of BezotCorp libraries across repositories. It governs internal development, not the use of published libraries by external consumers.

## Levels

| Level | Responsibility |
| --- | --- |
| L-1 | Standard infrastructure: fundamental computing primitives, including language standard facilities and focused BezotCorp alternatives. |
| L0 | Autonomous, generic elementary technical mechanisms. |
| L1 | Meaningful generic abstractions or compositions of one or more L0 mechanisms. |

The responsibilities of L2 and higher levels remain to be defined. Level assignment follows responsibility, not merely the existing dependency graph.

L-1 is transversal: every level may use it directly when needed. It is not a mandatory dependency or a catch-all library. L0 may use L-1 or operate independently. L1 builds on at least one L0 and may also use L-1.

## Dependency rules

- Upward dependencies and dependency cycles are forbidden.
- Same-level dependencies are forbidden by default. Any exception requires explicit architectural approval and must not introduce a cycle or undermine the level's responsibility.
- Dependencies on the immediately lower level are allowed.
- A dependency may skip a lower level only when no suitable intermediate abstraction exists for the required operation. The reason must be documented and approved in the central policy. Direct access to L-1 does not constitute a level-skipping exception.
- When a suitable intermediate abstraction becomes available, review the exception and plan migration where appropriate.

A library must not reproduce an existing suitable abstraction or absorb responsibilities belonging to another library. A composite must provide real technical value; do not create empty forwarding libraries merely to satisfy the hierarchy.

## Missing abstractions

A justified level-skipping dependency is a potential signal of a missing intermediate abstraction. Consider opening an issue to investigate creating or extending a library. Group related needs when appropriate. Shared dependencies alone do not prove that a shared abstraction is useful; inspect actual usage first.

## Governance

The organization repository is the central authority. [The machine-readable policy](../architecture/dependency-policy.json) records the dependency rules and approved exceptions. [The library registry](../architecture/libraries.json) records classifications as they are established. Unclassified libraries are not implicitly assigned a level.

Record the responsibility, boundaries and level of each library before classifying it. Record approved exceptions with the consumer, dependency and justification. Proposed classifications and exceptions are not approvals.

The policy is initially applied through review. Future automated checks may verify dependency edges and recorded approvals; semantic suitability requires architectural judgment. No automated enforcement is introduced by this policy.
