# SITORA

Strategic Intent → Operational Reality Alignment.

SITORA is the open-core alignment framework behind
[OrcaEIS](https://orcaeis.com), an **Enterprise Infrastructure Solutions for AI+**
company. SITORA defines how to represent and evaluate whether an
organization's Operational Reality remains aligned with its Strategic Intent,
using attributable evidence and deterministic checks.

## OrcaEIS: enterprise infrastructure for AI+

OrcaEIS is developing an independent, complementary fourth layer of enterprise
infrastructure for intelligent enterprise environments, designed to operate
across existing compute, data, and operational systems. AI+ encompasses human
and artificial intelligence, AI agents, automation, synthetic intelligence,
enterprise applications, and connected technologies. The architectural
objective is to enable enterprises to retain sovereignty, establish verifiable
trust, and maintain operational integrity as intelligence evolves.

The proposed OrcaEIS Core (AEIS + SITORA) is designed to be independent of
individual AI models, enterprise platforms, and technology providers; to
leverage customer-controlled cloud, on-premises, or hybrid infrastructure and
existing enterprise applications; and to be progressively reusable across
business functions without sharing customer operational data.

OrcaEIS's six interconnected strategic pillars are Enterprise Sovereignty,
Enterprise Alignment, Enterprise Verifiability, Enterprise Accountability,
Enterprise Continuity, and Generational AI. Continuous Enterprise Alignment
is a foundational capability within this broader infrastructure vision, not
the entirety of OrcaEIS.

SITORA has a distinct role within that architecture: it makes evidence-backed
intent-to-reality evaluation inspectable and reproducible. The public SITORA
reference evaluator is not the full commercial OrcaEIS Core. Live integrations,
customer-controlled deployments, authenticated evidence collection, Gated
Trust, and governed autonomy are architectural and commercial development
objectives subject to scoped implementation and validation.

> **Open the alignment framework. Protect the enterprise control plane.**

## The control loop

```
Intent → Evidence → Deterministic Evaluation → Explainable Finding → Governed Action → Auditable Outcome
```

> AI can assist the alignment process. SITORA makes the alignment conclusion
> inspectable.

This is the conceptual control loop. The current open reference evaluator
evaluates supplied evidence in a controlled environment; it does not authorize
or execute consequential enterprise actions. A reported completion is not
proof that the intended enterprise outcome was achieved.

## Status taxonomy

| Status | Meaning |
|---|---|
| **Aligned** | Available attributable evidence satisfies the configured condition. |
| **Drifting** | Evidence indicates a condition is no longer being met. |
| **Incomplete** | Required evidence or obligation data is missing. |
| **Conflicting** | Relevant evidence sources materially contradict one another. |
| **Unverifiable** | Insufficient attributable evidence to determine the condition. |

## Quickstart

```bash
# Run the bundled synthetic example (Python 3.10+, no dependencies)
python -m evaluator --demo

# Emit findings as JSON
python -m evaluator --demo --json
```

See [examples/training-obligation-alignment/README.md](examples/training-obligation-alignment/README.md)
for the input→output walkthrough. The demo exercises all five statuses.

## Controlled evaluation by design

SITORA's open reference evaluator is non-invasive by design: it reads local
files, writes only to an explicit output path, uses no network access or
credentials, and never writes back to evidence sources. You do not have to
install OrcaEIS in production to test SITORA — and you do not need a formal
sandbox. Run the open evaluator against exported evidence in any controlled
environment you choose. See [SANDBOX.md](SANDBOX.md).

## Repository layout

```
sitora/
├── LICENSE                 # Apache-2.0
├── NOTICE                  # Attributions + trademark notice
├── CONTRIBUTING.md         # CLA + DCO + how to contribute
├── CODE_OF_CONDUCT.md      # Contributor Covenant 2.1
├── SECURITY.md             # Responsible disclosure
├── GOVERNANCE.md           # Decision rights, RFC process, releases
├── ROADMAP.md              # v0.1-alpha → v1.0
├── TRADEMARKS.md           # Mark usage policy
├── COMMERCIAL_BOUNDARY.md  # What is open vs. paid
├── SANDBOX.md              # Controlled evaluation trust guarantee
├── spec/                   # SITORA specification
├── schemas/                # JSON Schemas (intent, evidence, rule, finding, action, outcome)
├── evaluator/              # Reference evaluator (Python)
├── examples/training-obligation-alignment/  # Synthetic demo data + walkthrough
├── alignment-pack-template/ # Reusable generic Alignment Pack structure
├── conformance/            # Conformance tests + sandbox-safety guard
├── connector-contracts/    # Open connector interface contracts
├── rfcs/                   # RFC template + proposals
├── adr/                     # Architecture decision records
└── docs/                    # Documentation index
```

## What is open vs. paid

See [COMMERCIAL_BOUNDARY.md](COMMERCIAL_BOUNDARY.md). In short:

- **Open:** schemas, taxonomy, reference evaluator, synthetic data, connector
  interface contracts, documentation, community extensions.
- **Paid / proprietary commercial scope (OrcaEIS; subject to scoped implementation and validation):** live enterprise connectors, credential handling,
  behind-login evidence collection, governance workflows, audit-evidence
  management, deployment orchestration, partner certification, and managed
  implementation.

## Try SITORA with your use case

Exploring whether operational reality remains aligned with strategic intent?

Run the bundled training-obligation example, then tell us what alignment
question you would like to evaluate in your organization.

We welcome feedback from developers and conversations with potential
OrcaEIS design partners.

Contact Stephanie Sanders at stephanie@orcaeis.com.
Please do not include confidential data or credentials in public issues.

## Contributing

Contributions require a signed CLA under the contribution process. DCO
sign-off is optional and may be requested by maintainers for traceability.
See [CONTRIBUTING.md](CONTRIBUTING.md). Schema and spec changes follow the
[RFC process](rfcs/0000-template.md).

## License

Apache-2.0. See [LICENSE](LICENSE). The project marks "OrcaEIS," "SITORA,"
and "OrcaTrain" are governed by [TRADEMARKS.md](TRADEMARKS.md) and are not
licensed under the Apache-2.0 copyright license.

## Status

v0.1-alpha. Pre-1.0; breaking changes are allowed between minor versions with
a documented migration note. See [ROADMAP.md](ROADMAP.md).
