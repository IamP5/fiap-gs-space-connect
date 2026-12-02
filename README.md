# SwarmBuild

A swarm of rovers builds a lunar habitat with no operator, and reassigns a failed rover's work by itself.

![SwarmBuild surface view: a habitat dome under construction, live rovers ringed green, a failed rover ringed red, and the mission HUD with build progress and Earth-uplink delay](./docs/readme/swarmbuild-surface.jpg)

**Live demo:** [fiap-gs-space-connect.vercel.app](https://fiap-gs-space-connect.vercel.app). The hosted demo renders the 3D dashboard from a built-in sample snapshot, with no backend. To watch the swarm build and recover, [run the full stack](#run-the-stack).

![SwarmBuild orbit view: the Moon with the Earth behind it, and markers for the operational Lunar Base and the Shackleton site under construction](./docs/readme/swarmbuild-orbit.jpg)

## What it is

Rovers on the Moon must build a habitat before humans arrive, and Earth is too far away to steer them in real time. In SwarmBuild, a coordinator auctions each construction task, and the rovers bid for it. If you kill a rover in the middle of a wall, its claim on the task expires, the task goes back to auction, and another rover finishes the wall. The dome still closes.

## Technical highlights

- **Contract Net auction.** The coordinator announces a task, and each eligible rover bids `cost = w_dist·dist + w_bat·(1/battery) + w_load·load`. The lowest cost wins, and a tie goes to the lower `RobotID` ([`internal/core/allocation`](./internal/core/allocation)).
- **Leases instead of locks.** A rover holds a task through a lease with a TTL that its heartbeats renew. When the heartbeats stop, the lease expires and the task is released exactly once ([`internal/core/lease`](./internal/core/lease)).
- **Lamport-versioned world state.** Every task carries a Lamport version that the coordinator increments on each award, completion, and failure. The world model merges task states with a CRDT `Merge` that `testing/quick` property tests check for commutativity, idempotence, and associativity ([`internal/core/world`](./internal/core/world)).
- **Pure core with no I/O.** The four core modules import only the shared domain package and the Go standard library. They have no NATS, no simulation, and no wall clock, so the unit tests run them on an injected logical clock.
- **Real message bus, one Pod per rover.** The coordinator, the rovers, and the gateway talk over NATS. The dashboard reaches them through the gateway's WebSocket. On Kubernetes, each of the six rovers runs as its own Pod ([`deploy/k8s`](./deploy/k8s)).
- **Tested and linted in CI.** Integration tests start an embedded NATS server and check that a task moves to a surviving rover after a TTL expiry or a reported failure. CI runs `go test -race -shuffle=on` on Go 1.25 and stable, `go vet`, and `golangci-lint` with `gosec`, `staticcheck`, and `errcheck`, plus ESLint, a TypeScript typecheck, and Vitest for the dashboard ([`.github/workflows/ci.yml`](./.github/workflows/ci.yml)).

## How it fits together

```mermaid
flowchart LR
    subgraph rovers["Rover Pods (agent x6)"]
        R1["agent R1"]
        R2["agent R2"]
        R6["agent R6"]
    end
    NATS[("NATS bus")]
    C["coordinator<br/>auction, leases, world model"]
    G["gateway<br/>NATS to WebSocket"]
    W["web dashboard<br/>React + react-three-fiber"]

    R1 <-->|"bids, heartbeats, telemetry"| NATS
    R2 <--> NATS
    R6 <--> NATS
    C <-->|"announce, award, world.snapshot"| NATS
    NATS -->|"world.snapshot, earth.uplink"| G
    G -->|"WebSocket"| W
    W -->|"kill, latency, blueprint commands"| G
    G -->|"control.command"| NATS
```

The coordinator is the single writer of world state. It runs a 50 ms tick and publishes a full `world.snapshot` 10 times per second. The gateway forwards each snapshot to the browser over a WebSocket, and the dashboard only renders the latest snapshot. It runs no simulation of its own.

### A rover fails, message by message

![Sequence diagram: the coordinator announces a task over NATS, two rovers bid, Rover A wins a lease and renews it with heartbeats, Rover A is killed, the lease expires, the task is announced again, and Rover B wins and completes it](./docs/readme/self-healing.svg)

The auction window and the heartbeat interval are configuration values. The diagram shows the coordinator defaults. The source is [`docs/readme/self-healing.mmd`](./docs/readme/self-healing.mmd), rendered with [Pele](https://pele.run).

## Tech stack

- **Backend:** Go 1.25, NATS (`nats.go`, embedded `nats-server` for tests), `log/slog`.
- **Frontend:** React 18, TypeScript, Vite, three.js with react-three-fiber and drei, Vitest.
- **Infrastructure:** Docker, Kubernetes on kind with Kustomize, GitHub Actions, Vercel for the hosted dashboard.

## Architecture

The engineering work is in four pure, unit-tested deep modules. A thin simulation, the NATS bus, and the 3D dashboard exist to make those modules visible. See [TECHSPEC §3](./docs/00-mvp/TECHSPEC.md).

```
/cmd                  Go: coordinator, agent, and gateway binaries (thin mains)
/internal/core        Go: deep modules (allocation, lease, world, planner)
/internal/wire        Go: NATS subjects and the JSON message and snapshot contract
/internal/bus         Go: NATS wrapper (connect and retry, pub/sub, KV) and server
/internal/agent       Go: rover agent (bid, execute, heartbeat, deterministic build)
/internal/coordinator Go: single-writer tick, auction, lease, world, KV
/internal/gateway     Go: NATS-to-WebSocket fan-out and /healthz
/internal/demo        Go: pacing and scenario assembly for the sandbox
/web                  React + Vite: 3D dashboard (react-three-fiber)
/deploy               Kubernetes manifests and kind bring-up (pod-per-rover swarm)
```

Application code lives under `internal/`, the standard Go layout for packages that other modules cannot import. The `main` packages stay thin under `cmd/`.

## Run the stack

You can run SwarmBuild in two ways.

```sh
# 1. Full stack on a local kind cluster (NATS, coordinator, gateway, web, and
#    six Rover Pods). Builds the images, loads them into kind, applies the
#    manifests, and port-forwards web to :5173 and the gateway to :8080.
./deploy/k8s/up.sh           # then open http://localhost:5173
./deploy/k8s/down.sh         # tear down (add --cluster to delete the kind cluster)

# 2. Dashboard only, no backend (a hardcoded in-browser mock snapshot):
cd web && VITE_MOCK=1 npm run dev
```

The board starts empty. Drop a Blueprint (dome, solar-array, or comms-mast) from the dashboard hotbar, and the Rover Pods drive over and build it. Mid-build, KILL a rover. It goes dark in place, its Lease expires, the swarm self-heals onto a neighbour, and the same rover revives after about 6 seconds. Every placement builds from the built-in deterministic specs.

See [deploy/k8s/README.md](./deploy/k8s/README.md) for the pod-per-rover details.

## Deep core

Four pure modules live under `internal/core/`. They import only `swarmbuild/internal/core/domain` and the standard library: no NATS, no simulation, and no wall clock.

| Module | Package | What it does |
|---|---|---|
| **Domain contract** | `internal/core/domain` | Shared types: `Task`, `RobotID`, `TaskStatus`, `Vec2`, `Lamport`, `Clock`/`Tick`, `RoverState`. The single contract the four modules agree on. |
| **Allocation Engine** | `internal/core/allocation` | Contract Net auction. `cost = w_dist·dist + w_bat·(1/battery) + w_load·load`; ineligible rovers (capability ∞) don't bid; lowest cost wins; tie → lower `RobotID`. |
| **Lease Manager** | `internal/core/lease` | TTL + heartbeat over an injectable logical clock. Grant → renew → complete; expiry on heartbeat silence releases the task **exactly once** (idempotent). |
| **World Model** | `internal/core/world` | Authoritative single-writer task state + a pure, property-tested CRDT `Merge` (commutative, idempotent, associative; concurrent-claim tiebreak by lower rover id). |
| **Task Planner** | `internal/core/planner` | Blueprint → DAG. Rejects cycles and dangling deps at load; computes the **ready set** (deps all DONE); marking a task DONE unblocks dependents; deterministic topological order. |

### Run the tests

```sh
go test -race ./...
go vet ./...
(cd web && npm test)
```

## Project documents

- Product thesis and domain language: [CONTEXT.md](./CONTEXT.md)
- Product requirements: [PRD-SwarmBuild-MVP.md](./docs/00-mvp/PRD-SwarmBuild-MVP.md)
- Technical spec: [TECHSPEC.md](./docs/00-mvp/TECHSPEC.md)
- Architecture decision records: [docs/00-mvp/adr/](./docs/00-mvp/adr/)
- C4 architecture diagrams: [docs/C4.md](./docs/C4.md)

## Working in this repo

This repo is set up for AI coding agents. The agent workflow lives in [AGENTS.md](./AGENTS.md), [feature_list.json](./feature_list.json), and [docs/harness/](./docs/harness/).
