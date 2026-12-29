# Layman Guide: OpenStack Private Cloud Platform

Plain-English companion to the README. No prior cloud knowledge assumed.

## The idea in one paragraph

A company owns a room full of physical servers. Without a private cloud,
every team that needs a server files a ticket and waits days while someone
installs an operating system by hand. OpenStack turns that server room into
a self-service cloud, like a public cloud but on hardware the company owns:
teams order a virtual machine (VM) from a catalogue, it appears in minutes,
it is isolated from other teams, and when they are done they hand it back.
Using the restaurant analogy: a pod is a cook, a node is a kitchen, and
Kubernetes is the manager — OpenStack is the landlord who owns the whole
food court and rents out entire kitchens to different restaurant brands.

## Why is it used?

- **Self-service speed:** a VM in minutes instead of a ticket in days.
- **Data control:** data stays on company hardware, in a chosen country,
  which matters for banking, government, healthcare, and data-residency
  rules (for example, Saudi PDPL or similar local regulations).
- **Cost predictability:** for steady, large, long-running workloads,
  owned hardware can be cheaper than renting public cloud by the hour.
- **Isolation between teams:** each tenant (team or customer) gets its own
  networks, storage, and identity boundary, like separate rented kitchens
  with their own locks.
- **A home for Kubernetes:** the VMs OpenStack provides are often exactly
  where Kubernetes nodes (kitchens) run, so the two technologies stack.

## Where else is this usable? Concrete examples

1. **A bank's internal platform:** payment, risk, and HR systems each get
   isolated VMs on bank-owned hardware; auditors can point at the physical
   building where the data lives.
2. **A telecom operator:** network functions that once needed special
   appliances now run as VMs on standard servers, scaled up for peak
   traffic events and down afterwards.
3. **A university or research lab:** students and researchers spin up VMs
   for experiments and delete them after, instead of sharing one fragile
   shared server.
4. **A government cloud:** ministries are tenants of one national private
   cloud, each isolated, with data residency guaranteed by construction.
5. **A software company with steady load:** build/test fleets and internal
   tools run on owned capacity at predictable cost, bursting to public
   cloud only for spikes.
6. **Disaster-recovery site:** a second private cloud in another city holds
   standby VMs that can be started when the primary site fails — the
   evacuation drill in this project is the small-scale version of that idea.

## When is it needed, and when is it not?

**Needed when:** data must stay on owned hardware or in-country; workloads
are large and steady enough to justify owning servers; many teams need
isolated, self-service infrastructure; or regulation forbids public cloud
for the data involved.

**Not needed when:** a small team can simply rent public cloud; workloads
are tiny or spiky with long idle periods; or nobody is available to operate
the platform — a private cloud is a product you run, with upgrades,
hardware failures, and on-call. Renting someone else's cloud is often the
right answer, and saying so is part of the engineering judgement.

## Interview explanation: 30 seconds

> "OpenStack is open-source software that turns a company's own servers into
> a private cloud. Teams self-service virtual machines from a catalogue
> instead of raising tickets. Keystone handles identity, Glance stores the
> images, Nova schedules VMs onto hosts, Neutron gives them networking, and
> Cinder attaches storage. In my project I simulated that control plane:
> 100 tenant requests across 8 hosts, 96 provisioned, and a host-failure
> drill showing why you keep capacity headroom instead of packing hosts
> full. It is a simulator, so the logic and capacity reasoning are real,
> but no live cluster was involved."

## Interview explanation: 2 minutes

> "Start with the problem: a server room without a cloud means tickets,
> manual installs, and teams blocking each other. OpenStack solves it by
> giving the company its own cloud on its own hardware, which matters when
> data residency, regulation, or steady-state cost rules out public cloud.
>
> The request flow is the interesting part. Keystone first checks who you
> are. Glance checks the image you asked for exists. Nova then schedules
> the VM in two steps — filter out hosts that cannot fit it, then weigh the
> rest and pick the best — while honouring anti-affinity so replicas do not
> share a host. Neutron allocates the network port and IP, and Cinder
> attaches persistent storage.
>
> In this project I built a deterministic simulator of that flow in pure
> Python. Eight hosts, one hundred requests: 96 provisioned, 4 rejected —
> 2 unknown tenants stopped by Keystone, 2 missing images stopped by
> Glance, none by capacity. Average RAM utilisation reached 86.7 percent.
> Then I ran the failure drill: lose the busiest host with 15 VMs, and only
> 13 could be re-placed. That is the capacity lesson — with eight hosts,
> running above roughly seven-eighths full means one host failure cannot be
> absorbed, so N+1 headroom is a design requirement, not waste.
>
> To be clear about scope: this is a simulator, not a live OpenStack
> deployment. The scheduling logic, typed rejections, and capacity and
> evacuation reasoning are genuinely implemented and tested — 11 unit
> tests — but I have not operated a production OpenStack control plane, and
> the latencies are modelled, not benchmarked."

## What not to claim

- Do **not** claim you deployed or operated a live/production OpenStack
  cluster based on this project. It is a simulator of the control-plane
  logic.
- Do **not** quote the provisioning latencies (7,476.6 ms average) as real
  OpenStack performance; they are modelled service times.
- Do **not** claim hands-on experience with Ceph, Neutron SDN plugins,
  live migration, or OpenStack upgrades from this work; none are simulated.
- Do **not** present the 96.0% provisioning success as a production SLA; it
  is the outcome of one seeded simulation run.
- **Safe to claim:** you designed and tested the filter-and-weigh
  scheduling model, tenant/image/IP rejection paths, anti-affinity
  placement, utilisation accounting, and a host-evacuation drill, and you
  can explain the capacity-versus-survivability trade-off with numbers.

## Small glossary

- **Tenant:** a team or customer with its own isolated slice of the cloud.
- **Flavour:** a named VM size, for example "medium" = 4 vCPU, 8 GB RAM.
- **Image:** the template a VM boots from, for example Ubuntu 22.04.
- **Host:** one physical server that runs many VMs.
- **Overcommit:** promising more vCPU than physically exists, betting not
  every VM uses its CPU at once. Risky for RAM, common for CPU.
- **Anti-affinity:** a rule that replicas must sit on different hosts, so
  one failure cannot kill them all.
- **Evacuation:** re-placing a failed host's VMs onto surviving hosts.
