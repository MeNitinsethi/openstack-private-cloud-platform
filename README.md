# OpenStack Private Cloud Platform

## The story first: from one kitchen to owning the whole food court

You already know the restaurant analogy for Kubernetes: a **pod is a cook**,
a **node is a kitchen**, and **Kubernetes is the manager** who decides which
cook works in which kitchen, replaces a cook who falls sick, and adds more
cooks when the dinner rush arrives.

Now imagine the business grows. You no longer run one restaurant. You own
the **whole food court building** and rent out entire kitchens to different
restaurant brands. Each brand wants its own kitchen, its own storage room,
its own doors and corridors, and a guarantee that the brand next door cannot
walk in. That building-owner job is what **OpenStack** does for computing:
it turns a pile of physical servers into a private cloud where different
teams (tenants) can order whole virtual machines on demand, each isolated
from the others, without anyone buying or racking new hardware.

Extending the analogy to the OpenStack services modelled in this project:

| Restaurant world | OpenStack service | What it actually does |
|---|---|---|
| Pod = cook, node = kitchen, Kubernetes = manager | (runs *inside* a VM later) | Containers run inside the kitchens OpenStack rents out |
| The building owner / landlord | **OpenStack** overall | Turns physical servers into a rentable private cloud |
| Front-desk ID check: "Are you on the tenant list?" | **Keystone** (identity) | Authenticates tenants and issues tokens |
| The catalogue of standard kitchen layouts | **Glance** (images) | Stores the machine images VMs boot from |
| The seating host: "Which dining room can fit this party?" | **Nova** (compute) | Schedules each VM onto a physical host |
| Corridors, doors and table numbers | **Neutron** (networking) | Gives each VM network ports and IP addresses |
| Lockable storage shelves that stay yours | **Cinder** (block storage) | Attaches persistent volumes to VMs |
| A banquet setup blueprint | **Heat** (orchestration, discussed, not simulated) | Builds a whole stack of resources from one template |

The one-line version: **Kubernetes manages cooks inside a kitchen;
OpenStack is the landlord who builds and rents out the kitchens themselves.**

## What this project is

A deterministic, standard-library-only **simulator** of an OpenStack private
cloud control plane. It models the real decision flow of a VM request:

1. **Keystone** rejects unknown tenants before anything else happens.
2. **Glance** rejects images that are not in the catalogue.
3. **Nova** schedules the VM using the real two-step pattern: *filter* out
   hosts that cannot fit the request, then *weigh* the survivors (here,
   70% free RAM + 30% free vCPU) and pick the best. Anti-affinity groups
   (replicas that must not share a host) are spread when possible and
   counted as violations when not.
4. **Neutron** allocates an IP address from a finite pool and rejects the
   request if the pool is exhausted.
5. Provisioning latency is modelled per service (identity, image lookup,
   scheduling, network port, volume attach, boot).

It also runs a **host-failure evacuation drill**: the busiest host is
"lost" and the simulator tries to re-place its VMs on the survivors.

**Honest limit:** this is a simulator, not a live OpenStack cluster. No real
hypervisor, network, or storage is touched, and the latencies are modelled
service times, not measurements from real hardware. What is real is the
scheduling logic, the capacity arithmetic, and the failure behaviour.

## Measured results (from `outputs/metrics.json`)

One run: 8 compute hosts (40 vCPU / 128 GB RAM / 2 TB disk each), 100 tenant
requests, seed 42, vCPU overcommit 2.0, RAM overcommit 1.0.

| Metric | Measured value |
|---|---|
| Requests | 100 |
| Provisioned | **96 (96.0%)** |
| Rejected | 4 — 2 by Keystone (unknown tenant), 2 by Glance (missing image), 0 by Nova capacity, 0 by Neutron IP pool |
| Average provisioning latency (simulated) | 7,476.6 ms |
| p95 provisioning latency (simulated) | 9,785.6 ms |
| Average RAM utilisation | **86.7%** |
| Average vCPU utilisation (after 2x overcommit) | 69.4% |
| IPs used | 96 of 200 |
| Anti-affinity violations | 0 |
| Evacuation drill | Busiest host (`compute-02`, 15 VMs) lost: **13 recovered, 2 could not be placed** |

### The engineering lesson in those numbers

Provisioning looked healthy — 96.0% success, no capacity rejections — but
the evacuation drill exposes the real risk: at 86.7% average RAM
utilisation, losing one of eight hosts leaves seven hosts that must absorb
the eighth host's load. In theory 7/8 = 87.5% is the ceiling for surviving
one host loss, and in practice fragmentation means 2 of 15 VMs had nowhere
to go. **A private cloud that is "efficiently full" is a cloud that cannot
survive a host failure.** Capacity policy (for example, keep RAM utilisation
at or below roughly 75-80% with this host count, i.e. N+1 headroom) is not
waste; it is the insurance premium. That trade-off — utilisation versus
survivability — is the core capacity-planning decision in any private
cloud, and this simulator makes it visible with numbers instead of opinions.

## How to run

```bash
# From this folder. Python 3.10+, no packages to install.
python3 src/evaluate.py                    # runs simulation, writes outputs/metrics.json
python3 -m unittest discover -s tests -v   # 11 tests
```

Open `notebook.ipynb` and choose **Run All** for the visual walkthrough:
placement, utilisation charts, rejection breakdown, and the evacuation
drill. The notebook is self-contained (standard library + matplotlib only).

## Project structure

```text
openstack-private-cloud-platform/
|-- README.md               # this file: story, design, measured results
|-- LAYMAN-GUIDE.md         # plain-English guide + interview scripts
|-- notebook.ipynb          # executed walkthrough with charts (Run All)
|-- src/
|   |-- openstack_simulator.py   # Keystone/Glance/Nova/Neutron model + scheduler
|   `-- evaluate.py              # runs the simulation, writes metrics
|-- outputs/
|   `-- metrics.json        # measured results quoted above
`-- tests/
    `-- test_openstack_simulator.py   # 11 unit tests
```

## Design decisions worth defending in a review

- **Filter, then weigh** mirrors Nova's real scheduler instead of a naive
  "first host that fits", so placement quality is a policy choice, not luck.
- **RAM is not overcommitted (1.0x) while vCPU is (2.0x)**, matching common
  production policy: CPU time can be shared, memory cannot be invented.
- **Rejections are typed by service** (`keystone_unknown_tenant`,
  `glance_image_not_found`, `nova_no_valid_host`,
  `neutron_ip_pool_exhausted`), because "it failed" is not an operable
  answer; the owning service and reason are.
- **Anti-affinity violations are counted, not hidden**, so a placement that
  silently co-locates replicas shows up in metrics.
- **Deterministic seed**: every number in this README reproduces exactly.

## Honest limits

- Simulator only: no live OpenStack, hypervisor, SDN, or storage backend.
- Latencies are modelled, not benchmarked; do not quote them as real
  OpenStack performance.
- Single region, identical hosts, no live migration, no quotas per tenant,
  no Ceph/storage replication, no Heat orchestration in code.
- The value is the control-plane logic and capacity/failure reasoning,
  which transfer directly to operating a real deployment.
