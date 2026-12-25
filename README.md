# Open NET

**English** | [Deutsch](README.de.md)

Open NET is an open-source, embeddable framework for network access governance, currently in its requirements phase. It
is meant to manage communication relationships authorised by the business and to derive declarative policies for
external network target systems from them. The focus is on workloads, services and endpoints and on who may communicate
with whom, not on administering individual devices. It is planned as a library for Kotlin/JVM applications; the domain
core needs no separate server.

Open NET is part of IDA (Identity Driven Architecture).

> **Status: requirements phase. There is no code and no release yet.** The requirements specification and the
> architecture view exist as drafts; the technical specification so far covers part of the requirements (see below).
> All capabilities below describe the goal. Project documents are written in German.

## Why Open NET?

A firewall rule shows what is allowed, but often not who approved it, for what purpose and for how long. Open NET is
meant to close that gap: every managed permission goes back to a business decision, and when the need ends, revocation
is triggered.

## Core idea

1. **Approve:** a communication permission describes source, destination, direction, service and validity. It is
   requested, then approved according to configurable rules.
2. **Derive:** valid permissions are merged into one unambiguous, versioned desired state per target resource.
3. **Apply:** interchangeable adapters reconcile the target system with the desired state. The rules are enforced in
   the target system, not in Open NET.
4. **Verify:** a change counts as successful only once it has been read back from the target and matches the desired
   state.

When in doubt, access is not extended: without a valid approval no policy that allows access is created, and
whatever a target cannot implement safely is rejected rather than weakened.

## What it is meant to do

- **Model:** endpoints, workloads, services, zones and target bindings as typed, tenant-bound objects
- **Governance:** requests with approval, segregation of duties, time limits, revocation and recertification
- **Rules:** declarative, versioned customer rules; executable customer code is rejected
- **Provisioning:** ingress, egress and firewall permissions, with controlled handling of partial effects, timeouts and
  resumption
- **Inventory and drift:** detect deviations; report rules owned by others, never change them
- **Audit and operations:** a traceable chain of decisions, clear reporting of access that may still be possible after
  revocation, safe resumption after a restore

Not included: a firewall or packet filter of its own, routing, NAT, load balancing, sign-in and identity management.
Scope and limits are defined in the [requirements specification](spec/lastenheft.md).

## How it fits in

- **BLF (Business Logic Framework):** the domain-neutral foundation. Open NET relies on its generic provisioning and
  does not build its own. That provisioning is an external prerequisite whose availability has not been demonstrated
  yet.
- **[Open IAM](https://github.com/ida-open/open-iam):** not a dependency. An application should be able to use both
  together, or Open NET on its own.
- **Target adapters:** developed in separate projects against public port contracts. Open NET is meant to provide a
  test kit and a simulated network target for this, but no adapters for specific products.

## Project status

- The [requirements specification](spec/lastenheft.md) is a draft (version 0.1.0) and has not been accepted. Open
  points include the binding operational limits and the load profile.
- The [technical specification](spec/specification.md) covers how network objects and their addresses are managed, how
  permissions are checked, approved, resolved and recertified, how target adapters are integrated and replaced, and
  withdrawal, the handling of deviations in the target and reconciliation after a restore. It also covers contract
  tests, releases, telemetry and operating limits; the limit values are not set yet. No target can be written to until
  the BLF provisioning is available as code; its contract is specified, and no known gap in it prevents writing or
  withdrawing. The [architecture view](spec/architecture.md) is a first draft.
- The [roadmap](docs/plan/planning/in-progress/roadmap.md) is still a template to be filled in.
- The [architecture decisions](docs/plan/adr/README.md) are listed with their status in the index.
- The [user documentation](docs/user/README.md), in German, contains a first guide for operators, on the archive and
  restore.
- `make gates` checks the required tools, the documents and the integrity of the bundled rules and templates for the
  development process (`.harness/baseline/`). There are no code gates yet.

## Contributing

You need Linux (x86_64 or arm64) with `bash` 4.0 or later, `git`, GNU `make`, `sha256sum`, `curl` and `tar`. The steps
below do not need Docker.

```bash
make dcheck-fetch    # fetches the documentation checker, needs network once
make hooks-install   # activates the commit-msg hook
make gates           # runs without network
```

Every commit message must name the requirement or architecture decision it relates to, for example `LH-FA-01` from the
requirements specification; the hook checks that an identifier is present. Rules and working practice are in
[`AGENTS.md`](AGENTS.md) and [`harness/README.md`](harness/README.md); `make help` lists all targets.

Both README versions have the same content and are changed together.

## License

[MIT](LICENSE)
