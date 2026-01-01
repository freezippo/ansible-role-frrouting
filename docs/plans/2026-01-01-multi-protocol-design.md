# Multi-Protocol Scenario Design

**Date:** 2026-01-01
**Phase:** 3.1 - Multi-Protocol Testing
**Status:** Design Complete

## Overview

This design document describes a comprehensive multi-protocol test scenario that validates BGP and OSPF coexistence in a real-world edge network topology. The scenario tests protocol interaction, route redistribution, and end-to-end connectivity.

## Objectives

1. **Coexistence Validation:** Verify BGP and OSPF can run simultaneously on the same router without conflicts
2. **Route Redistribution:** Test one-way redistribution of BGP default route into OSPF
3. **Real-World Topology:** Model a typical dual-homed edge network with redundancy
4. **End-to-End Verification:** Prove internal routers can reach "internet" via redistributed routes

## Network Topology

### Architecture

```
    [upstream-isp]
    AS 65000, BGP only
         |
    (BGP peering network: 172.20.0.0/24)
         |
    +---------+---------+
    |                   |
[edge-r1]           [edge-r2]
AS 65001            AS 65001
BGP + OSPF          BGP + OSPF
    |                   |
    +----(OSPF Area 0: 172.21.0.0/24)--+
              |
         [internal-r1]
         OSPF only
```

### Node Roles

**upstream-isp:**
- Simulates ISP router
- Runs BGP only (AS 65000)
- Advertises static default route 0.0.0.0/0 to edge routers
- No OSPF configuration

**edge-r1 & edge-r2:**
- Dual-homed edge routers (redundancy)
- Run both BGP and OSPF
- BGP: AS 65001, peer with upstream-isp
- OSPF: Area 0 backbone participant
- Redistribute BGP default route into OSPF
- Router IDs: 10.0.0.1, 10.0.0.2

**internal-r1:**
- Internal network router
- OSPF only (no BGP)
- Should receive default route via OSPF from edge routers
- Router ID: 10.0.0.3

### Network Assignments

| Network | CIDR | Purpose |
|---------|------|---------|
| bgp-peering | 172.20.0.0/24 | BGP peering between upstream and edge routers |
| ospf-backbone | 172.21.0.0/24 | OSPF Area 0 backbone connecting edge and internal routers |

**IP Assignments:**

BGP Peering Network (172.20.0.0/24):
- upstream-isp: 172.20.0.1
- edge-r1: 172.20.0.10
- edge-r2: 172.20.0.11

OSPF Backbone Network (172.21.0.0/24):
- edge-r1: 172.21.0.10
- edge-r2: 172.21.0.11
- internal-r1: 172.21.0.20

## Protocol Configuration

### BGP Configuration

**upstream-isp (AS 65000):**
```yaml
frr_bgpd_config:
  - "router bgp 65000"
  - " bgp router-id 10.0.0.254"
  - " neighbor 172.20.0.10 remote-as 65001"
  - " neighbor 172.20.0.11 remote-as 65001"
  - " address-family ipv4 unicast"
  - "  network 0.0.0.0/0"
  - " exit-address-family"

frr_staticd_routes:
  - "ip route 0.0.0.0/0 Null0"  # Static default for advertisement
```

**edge-r1 (AS 65001):**
```yaml
frr_bgpd_config:
  - "router bgp 65001"
  - " bgp router-id 10.0.0.1"
  - " neighbor 172.20.0.1 remote-as 65000"
  - " address-family ipv4 unicast"
  - "  neighbor 172.20.0.1 activate"
  - " exit-address-family"
```

**edge-r2 (AS 65001):**
```yaml
frr_bgpd_config:
  - "router bgp 65001"
  - " bgp router-id 10.0.0.2"
  - " neighbor 172.20.0.1 remote-as 65000"
  - " address-family ipv4 unicast"
  - "  neighbor 172.20.0.1 activate"
  - " exit-address-family"
```

### OSPF Configuration

**edge-r1:**
```yaml
frr_ospf:
  enabled: true
  router_id: 10.0.0.1
  networks:
    - network: 172.21.0.0/24
      area: 0.0.0.0
  redistribute:
    - protocol: bgp
  log_adjacency_changes: true
```

**edge-r2:**
```yaml
frr_ospf:
  enabled: true
  router_id: 10.0.0.2
  networks:
    - network: 172.21.0.0/24
      area: 0.0.0.0
  redistribute:
    - protocol: bgp
  log_adjacency_changes: true
```

**internal-r1:**
```yaml
frr_ospf:
  enabled: true
  router_id: 10.0.0.3
  networks:
    - network: 172.21.0.0/24
      area: 0.0.0.0
  log_adjacency_changes: true
```

## Route Redistribution Strategy

### One-Way Redistribution (BGP → OSPF)

**What Gets Redistributed:**
- Default route 0.0.0.0/0 learned via BGP from upstream-isp
- Redistributed by edge routers into OSPF as Type-5 External (E2)

**What Does NOT Get Redistributed:**
- OSPF routes are NOT redistributed into BGP (security best practice)
- Internal networks stay internal, not advertised to upstream

**Redistribution Configuration:**
- Configured via `frr_ospf.redistribute: [{protocol: bgp}]` on edge routers
- No route-maps needed for this simple scenario
- OSPF metric defaults apply (E2 routes with default cost)

**Expected Behavior:**
1. upstream-isp advertises 0.0.0.0/0 via BGP
2. edge-r1 and edge-r2 learn default route via BGP
3. edge-r1 and edge-r2 redistribute default into OSPF
4. internal-r1 learns default route via OSPF (sees two paths, one via each edge router)
5. internal-r1 uses OSPF cost to choose best path (or ECMP if costs equal)

## Verification Tests

### Phase 1: Daemon Health Checks

**Test:** Verify all FRR daemons are running correctly

- upstream-isp: bgpd running, ospfd NOT running
- edge-r1: bgpd AND ospfd both running
- edge-r2: bgpd AND ospfd both running
- internal-r1: ospfd running, bgpd NOT running

**Commands:**
```bash
vtysh -c 'show daemons'
```

**Expected Output:**
- Each router shows only expected daemons
- No unexpected daemon starts or failures

### Phase 2: Protocol Adjacencies

**BGP Peering Test:**

Check BGP sessions between edge routers and upstream:
```bash
vtysh -c 'show ip bgp summary'
```

**Expected:**
- edge-r1 → upstream-isp: State = Established
- edge-r2 → upstream-isp: State = Established
- Uptime > 0, routes received > 0

**OSPF Neighbor Test:**

Check OSPF adjacencies:
```bash
vtysh -c 'show ip ospf neighbor'
```

**Expected:**
- All OSPF routers show neighbors in Full state
- edge-r1 sees: edge-r2, internal-r1
- edge-r2 sees: edge-r1, internal-r1
- internal-r1 sees: edge-r1, edge-r2

### Phase 3: Route Learning

**BGP Route Verification (edge routers):**

```bash
vtysh -c 'show ip bgp'
```

**Expected:**
- Default route 0.0.0.0/0 present with next-hop 172.20.0.1 (upstream-isp)
- Status: valid, best

**OSPF Database Verification (edge routers):**

```bash
vtysh -c 'show ip ospf database'
```

**Expected:**
- Type-5 AS External LSA for 0.0.0.0/0
- Advertising router: edge-r1 and edge-r2

**Routing Table Verification (internal-r1):**

```bash
vtysh -c 'show ip route'
```

**Expected:**
- Default route 0.0.0.0/0 present
- Protocol: OSPF External-2 (O E2)
- Next-hop: edge-r1 or edge-r2 (via 172.21.0.10 or 172.21.0.11)
- NO BGP routes should appear (internal-r1 doesn't run BGP)

### Phase 4: End-to-End Connectivity

**Routing Path Verification:**

Verify internal-r1 has a valid path to reach "internet":
```bash
vtysh -c 'show ip route 0.0.0.0/0'
```

**Expected:**
- Next-hop is reachable via OSPF backbone network
- Route is installed in kernel routing table

**Loop Detection:**

Verify no routing loops exist:
```bash
vtysh -c 'show ip ospf route'
```

**Expected:**
- No circular dependencies in route paths
- All routes have finite cost metrics
- No routes pointing back to originator

**Configuration Syntax:**

Verify all configurations are valid:
```bash
vtysh -C -f /etc/frr/frr.conf
```

**Expected:**
- All routers: exit code 0 (syntax valid)
- No errors or warnings

## File Structure

```
molecule/multi-protocol/
├── molecule.yml       # Docker topology, networks, host_vars
├── converge.yml       # Apply ansible-role-frrouting to all hosts
├── prepare.yml        # Install required packages
└── verify.yml         # 4-phase verification playbook
```

## Implementation Details

### molecule.yml Structure

**Platforms (4 nodes):**
- upstream-isp
- edge-r1
- edge-r2
- internal-r1

**Docker Networks:**
- bgp-peering: 172.20.0.0/24
- ospf-backbone: 172.21.0.0/24

**Host Variables:**
- All BGP and OSPF configuration defined in `provisioner.inventory.host_vars`
- No external inventory files needed
- Full configuration visible in molecule.yml

### converge.yml

Simple playbook applying role to all hosts:
```yaml
---
- name: Configure multi-protocol routing
  hosts: all
  roles:
    - role: ansible-role-frrouting
```

### prepare.yml

Install networking tools for verification:
```yaml
---
- name: Prepare test environment
  hosts: all
  tasks:
    - name: Install required packages
      ansible.builtin.apt:
        name:
          - iproute2
          - iputils-ping
          - traceroute
        state: present
        update_cache: true
```

### verify.yml

Multi-phase verification playbook with 4 test phases:
1. Daemon health checks (all hosts)
2. Protocol adjacencies (BGP on edges, OSPF on all OSPF routers)
3. Route learning (BGP on edges, OSPF routes on internal)
4. End-to-end connectivity (routing table verification)

Each phase uses assertions to validate expected state.

## Expected Test Runtime

**Estimated Duration:** 5-7 minutes

**Breakdown:**
- Create (4 containers): ~60s
- Prepare (apt install): ~30s
- Converge (FRR install + config): ~120s
- Wait for convergence: ~30s (20s for OSPF + 10s for BGP)
- Verify (all phases): ~30s
- Idempotence: ~45s
- Destroy: ~30s

**Total:** ~345-405 seconds (5.75-6.75 minutes)

## Success Criteria

### Required for Success

✅ All 4 daemon health checks pass
✅ BGP peering Established on both edge routers
✅ OSPF neighbors Full on all OSPF routers
✅ Default route learned via BGP on edge routers
✅ Default route redistributed into OSPF database
✅ internal-r1 has default route via OSPF (not BGP)
✅ No routing loops detected
✅ Configuration syntax valid on all routers
✅ Idempotence test shows changed=0

### Performance Targets

- Test completes in < 10 minutes
- No container crashes or daemon failures
- No spurious configuration changes on re-run

## Trade-offs and Design Decisions

### Why Dual-Homed (4 nodes) vs Simple (3 nodes)?

**Chosen:** Dual-homed with 2 edge routers

**Rationale:**
- Tests redundancy (real-world edge networks always have redundancy)
- Validates OSPF cost-based path selection with multiple options
- More realistic failure scenario testing potential
- Only adds 1 container vs single-edge setup

**Trade-off:** Slightly longer test runtime (~1 minute), but worth it for redundancy validation

### Why One-Way Redistribution Only?

**Chosen:** BGP → OSPF only (not bidirectional)

**Rationale:**
- Most common real-world pattern for edge networks
- Simpler, less risk of routing loops
- Security best practice (internal routes don't leak to upstream)
- Sufficient to validate multi-protocol coexistence

**Trade-off:** Doesn't test OSPF → BGP redistribution, but that can be added in future scenario if needed

### Why No Route-Maps?

**Chosen:** Simple `redistribute bgp` without filtering

**Rationale:**
- YAGNI - default route redistribution doesn't need complex filtering
- Keeps test focused on multi-protocol coexistence
- Route-map testing can be separate scenario if needed

**Trade-off:** Doesn't validate route-map functionality, but that's not the goal of this scenario

## Future Enhancements

**Potential additions (not in initial implementation):**

1. **Failover Testing:** Kill edge-r1, verify traffic shifts to edge-r2
2. **Route-Map Filtering:** Add selective redistribution with prefix-lists
3. **OSPF → BGP Redistribution:** Test bidirectional route exchange
4. **Multiple Areas:** Add OSPF Area 1 behind internal-r1
5. **IPv6 Support:** Dual-stack BGP and OSPFv3

**Priority:** Low - current design meets core objectives

## Implementation Plan

**Next Steps:**

1. Create `molecule/multi-protocol/` directory
2. Write `molecule.yml` with 4-node topology and full host_vars
3. Create `converge.yml`, `prepare.yml`, `verify.yml` playbooks
4. Test scenario: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s multi-protocol`
5. Debug and iterate until all verifications pass
6. Ensure idempotence (changed=0 on second run)
7. Git commit: "test(multi-protocol): add BGP+OSPF coexistence scenario"

**Implementation Approach:**

Use subagent-driven development for systematic implementation with code review between steps.

---

## Approval

**Design Status:** ✅ Complete and ready for implementation

**Reviewed By:** User (approved all 4 design sections)

**Ready to Proceed:** Yes
