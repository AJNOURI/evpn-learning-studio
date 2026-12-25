# EVPN Mastery — Knowledge Atlas

Version 0.2 | 2026-12-25 | Target: Arista cEOS 4.37.0F (ARM64)

Understand the mechanism. Predict the behavior. Verify the state.

This teaching atlas contains five question-driven knowledge cards. The examples below are synthetic, not configuration exports or CLI captures. The two logical VTEPs represent MLAG pairs; MLAG member behavior is outside the simplified models. Never copy illustrative settings into production. Use authorized read-only commands only, scoped to the real VRF, device and software version.

Evidence contract: ARISTA = official vendor documentation or vendor training example, with release caveats; RFC = protocol standard; MODEL = illustrative inference under stated assumptions; PENDING = no local cEOS 4.37.0F test. No command output or lab pass is claimed. Public Arista manual URLs are rolling: search results labeled 4.37.0F, but subsequent retrieval returned other versions. Exact release/platform behavior remains unverified. RFCs describe protocol behavior, not proof of EOS feature support. Check linked RFC updates and errata for future edits.

## EVPN-001 | A MAC is not an IP
Category: Foundations
Question: Why can Type-2 contain a MAC without an IP? Doesn't ARP always associate them?
Core: Ethernet learning and IP neighbor discovery are separate. A MAC may have zero, one or several known IP bindings.
Diagram: learning
Evidence: ARISTA, RFC, MODEL, PENDING
### What happens
- An eligible Ethernet frame can teach a leaf its source MAC and ingress bridge domain/interface before IP information is known. IPv4 ARP and IPv6 ND establish neighbor bindings; implementations may learn bindings by additional methods.
- The Type-2 MAC/IP route carries a MAC and optionally a single IPv4 or IPv6 address. The IP length is 0, 32 or 128 bits. Multiple bound IPs may lead to distinct advertisements.
- Arista describes separate MAC-only and MAC/IP advertisements in a typical implementation; expiration of an IP binding can leave MAC reachability intact. Exact timing, learning policy and coexistence need local verification. No IPv4 address is required to bridge Ethernet.
### Operational lens
CLI: show mac address-table vlan 20 | Local bridge domain: verify MAC and port. | A3
CLI: show ip arp vrf OVERLAY | Local tenant IPv4 neighbor cache: check IP-to-MAC binding. | A4
CLI: show ipv6 neighbors | IPv6 neighbor cache; check applicable VRF context on the device. | A5
CLI: show bgp evpn route-type mac-ip | Local or remote EVPN RIB: identify MAC-only and MAC/IP entries; inspect RD/next hop. | A2
### Prediction and proof
Predict the change after a host sends eligible L2 traffic and then ARP/ND. Capture MAC table, neighbor cache and EVPN RIB before/after; do not assume the precise advertisements or timers.
Sources: A1, A2, A3, A4, A5, R1, R3

## EVPN-002 | A prefix is not necessarily a subnet
Category: Foundations
Question: Why can Type-5 advertise a /32? What determines its prefix length?
Core: Type-5 advertises IP prefix reachability; the originated route and export policy determine the prefix length, not an endpoint MAC.
Diagram: prefix
Evidence: ARISTA, RFC, MODEL, PENDING
### What happens
- RFC 9136 permits prefix lengths 0–32 for IPv4 and 0–128 for IPv6. A /32 or /128 is a host-length prefix, not necessarily a directly attached Ethernet endpoint.
- Connected, static, learned or aggregated IP routes can be candidates for export, subject to the NOS, configuration and policy. A connected subnet, loopback or a BGP-learned service VIP are possible sources, not blanket promises of automatic redistribution.
- The Arista MLAG training example configures an IP-VRF EVPN export with connected redistribution. Whether our specific candidate routes are originated must be checked on cEOS 4.37.0F.
### Operational lens
CLI: show ip route vrf OVERLAY | Originating leaf: identify prefix, length and route source before export. | A2
CLI: show bgp evpn route-type ip-prefix ipv4 | Originating/receiving leaf: inspect Type-5 IPv4 advertisement and next hop. | A2
### Prediction and proof
Find a connected or static host prefix and a subnet prefix in the lab tenant VRF. Predict which exports are permitted by existing configuration, then compare the EVPN RIB. Do not change routing policy in production.
Sources: A2, R4

## EVPN-003 | Same IP, different route semantics
Category: Control plane
Question: If a Type-2 MAC/IP and Type-5 can both describe 10.20.20.100, are they equivalent?
Core: Type-2 describes an Ethernet endpoint and optional IP binding. Type-5 describes an IP prefix independently of the destination endpoint MAC.
Diagram: routes
Evidence: ARISTA, RFC, MODEL, PENDING
### What happens
- Type-2 can supply remote MAC forwarding, IP-to-MAC bindings and, when suitable symmetric IRB attributes and import exist, tenant IP host reachability. Type-5 does not supply an endpoint MAC/IP binding by itself.
- With symmetric IRB, Type-2 MAC/IP may include MAC-VRF and IP-VRF route targets, L2/L3 VNIs and router MAC information. The receiving leaf can import the IP route even if the corresponding MAC-VRF is absent. Arista's MLAG guide demonstrates this host-route behavior.
- Type-5 has a prefix field, not a destination host MAC field. It may also carry an EVPN router MAC for routed forwarding; some Type-5 designs require recursive overlay-index resolution. The direct VTEP resolution in this atlas is one model, not universal.
- A /32 in an IP RIB alone cannot establish the originating EVPN route type. If a valid installed /32 and covering /24 coexist, longest-prefix match favors the /32; equal prefixes require route-selection analysis, not a blanket Type-2 preference.
### Operational lens
CLI: show bgp evpn route-type mac-ip | Inspect endpoint advertisement and compare attributes with the originating VRF. | A2
CLI: show bgp evpn route-type ip-prefix ipv4 | Inspect prefix advertisements for the same or covering destination. | A2
CLI: show ip route vrf OVERLAY | Confirm the selected and installed tenant IP routes. | A2
### Prediction and proof
Compare one host MAC/IP route and one prefix route. Record RD, RT, next hop, VNI(s) and router MAC where displayed. Correlate with the tenant IP RIB. BGP visibility is not proof of successful import.
Sources: A1, A2, R1, R2, R3, R4

## EVPN-004 | Route once, or route at both ends?
Category: Data plane
Question: Can both IRB models work when only VLAN 10 exists at ingress and only VLAN 20 at egress?
Core: Classic asymmetric IRB transports the destination bridge domain; symmetric IRB transports the tenant IP-VRF using an L3VNI in this VXLAN model.
Diagram: irb
Evidence: ARISTA, RFC, MODEL, PENDING
### What happens
- Asymmetric: ingress routes to the destination bridge domain and bridges to the remote VTEP using destination L2VNI; egress bridges. For return traffic the other L2VNI is used. Both participating VTEPs need the respective bridge domains and routed interfaces for bidirectional traffic.
- Symmetric: ingress routes toward the remote VTEP using a tenant IP-VRF/L3VNI; egress routes toward its local destination bridge domain and delivers at L2. The inner destination MAC in the direct VXLAN routed model is the remote EVPN router MAC, not the host MAC. Classic asymmetric uses the destination host MAC. Physical path symmetry is irrelevant.
- With only local VLANs, classic asymmetric fails for this inter-subnet design. Symmetric can work if routes, route targets, L3VNI, next-hop/router MAC resolution and egress adjacency are valid. Type-5 is not mandatory; suitable Type-2 MAC/IP reachability is sufficient.
### Configuration comparison
Arista documents symmetric IRB for MLAG in its ATD guide. Its example uses an L3VNI under Vxlan1, IP-VRF import/export RTs in BGP and connected redistribution for Type-5. The official EOS manual has an asymmetric example in an EVPN Ethernet-segment topology, not our MLAG topology. Exact asymmetric CLI and MLAG capability in cEOS 4.37.0F are not established. Do not interpret removing an L3VNI as a working conversion. Compare real configs only after a controlled feasibility test.
Config: interface Vxlan1\n   vxlan vrf OVERLAY vni 50001 | Arista ATD syntax adapted to synthetic VRF/VNI; symmetric building block only. | A2
Config: router bgp 65001\n   vrf OVERLAY\n      route-target import evpn 65000:50001\n      route-target export evpn 65000:50001\n      redistribute connected | ATD syntax adapted to synthetic values; illustrative fragment, not deployable config. | A2
### Operational lens
CLI: show vxlan vni | Inspect VLAN/VNI and VRF/VNI mapping; check local display fields. | A6
CLI: show interfaces VXLAN 1 | Check tunnel interface and mapping/source state. | A6
CLI: show ip route vrf OVERLAY | Examine inter-subnet destination resolution. | A2
CLI: show vxlan address-table | Check remote MAC-to-VTEP forwarding state where relevant. | A6
### Prediction and proof
Compare forward and reverse packet captures: inner destination MAC, outer VTEP IPs, VNI, ingress/egress lookups. First qualify asymmetric IRB on the exact image and MLAG topology. Capture config diffs and both members' state; no live experiment has been run for this atlas.
Sources: A1, A2, A6, A7, R2, R3, R4

## EVPN-005 | Received ≠ installed ≠ forwarded
Category: Operations
Question: If a route appears in EVPN BGP, why might the packet still fail?
Core: Advertisement, import, route selection and resolved forwarding are different checkpoints.
Diagram: pipeline
Evidence: ARISTA, RFC, MODEL, PENDING
### What happens
- Check the EVPN RIB for the required advertised information. Matching route targets and valid route processing determine whether it can enter the relevant MAC-VRF or IP-VRF.
- Check the tenant IP RIB, then verify next-hop reachability, relevant VNI, router MAC and adjacency state. The conceptual chain is not a literal ASIC lookup sequence.
- A RIB entry does not prove forwarding. On a qualified lab, use packet captures and end-to-end traffic to corroborate. A cEOS result does not establish physical ASIC behavior. Exact FIB inspection syntax remains pending for this image; no unverified FIB commands are supplied.
### Operational lens
CLI: show bgp evpn route-type mac-ip | Control plane: endpoint reachability. | A2
CLI: show bgp evpn route-type ip-prefix ipv4 | Control plane: prefix reachability. | A2
CLI: show ip route vrf OVERLAY | Tenant RIB: route and next-hop resolution information. | A2
CLI: show ip route 192.0.2.22 | Underlay RIB: remote VTEP route, synthetic example address. | A2
CLI: show vxlan vtep | Inspect discovered remote VTEPs; presence alone does not establish all forwarding state. | A6
CLI: show vxlan vni | Verify relevant VNI mappings. | A6
### Prediction and proof
For a failing lab packet, isolate the first missing dependency. Save timestamp, device, software version, command, full actual output, configuration reference and packet capture. Production use requires local authorization and scoped commands; do not disrupt sessions to test a hypothesis.
Sources: A1, A2, A6, R3, R4

## Source register
A1 | Arista EOS User Manual — Integrated Routing and Bridging | https://www.arista.com/en/um-eos/eos-integrated-routing-and-bridging?searchword=eos+3+4+switch+platforms | Search indexed 4.37.0F; opened 4.37.1F. Asymmetric and symmetric forwarding, separate MAC-only/MAC-IP ads, IP-VRF imports. Rolling manual, not exact image validation.
A2 | Arista ATD Lab Guides — L2 and L3 EVPN, Symmetric IRB with MLAG (2026.3.0 guide) | https://labguides.testdrive.arista.com/2026.3.0/data_center/l2_l3_evpn_symm_mlag/ | Vendor training example; section Configure Layer 3 EVPN services and verification steps 4–8. Exact running EOS version not established. CLI and config examples documented, not executed here.
A3 | Arista EOS User Manual PDF — MAC address table | https://www.arista.com/assets/data/pdf/user-manual/EOS-User-Manual.pdf#page=1744 | Section 11.4.7.49; release not established; VLAN filter documented.
A4 | Arista EOS User Manual PDF — ARP | https://www.arista.com/assets/data/pdf/user-manual/EOS-User-Manual.pdf#page=2273 | Section 13.1.14.87; VRF filter documented; release not established.
A5 | Arista EOS User Manual PDF — IPv6 neighbors | https://www.arista.com/assets/data/pdf/user-manual/EOS-User-Manual.pdf#page=2411 | Section 13.2.4.46; release not established.
A6 | Arista EOS User Manual — VXLAN Commands | https://www.arista.com/en/um-eos/eos-vxlan-commands?tmpl=component | Indexed 4.37.0F; opened 4.37.1F; VTEP and address-table commands, VNI reference and interface display. Rolling manual, not exact image validation.
A7 | Arista EOS User Manual — Configuring EVPN | https://www.arista.com/en/um-eos/eos-configuring-evpn?searchword=eos+cvx+client+configuration | Indexed 4.37.0F; opened 4.37.1F; single-gateway centralized routing example includes asymmetric IRB with Ethernet segment; not proof of MLAG support.
R1 | RFC 7432 — BGP MPLS-Based Ethernet VPN | https://www.rfc-editor.org/rfc/rfc7432#section-7.2 | Sections 7.2 and 10; Type-2 encoding and optional IP. Check RFC Editor updates/errata.
R2 | RFC 8365 — A Network Virtualization Overlay Solution Using EVPN | https://www.rfc-editor.org/rfc/rfc8365 | VXLAN overlay context; referenced by RFC 9135 and RFC 9136; direct full-text retrieval was not established in this audit.
R3 | RFC 9135 — Integrated Routing and Bridging in EVPN | https://www.rfc-editor.org/rfc/rfc9135 | Sections 4–6, especially 5.1–5.2: model trade-offs and Type-2 IP-VRF import.
R4 | RFC 9136 — IP Prefix Advertisement in EVPN | https://www.rfc-editor.org/rfc/inline-errata/rfc9136.html | Sections 3 and 4; prefix-length range, overlay index, IP-VRF-to-IP-VRF model.

## Maintenance
Add a card using a stable EVPN-NNN heading, Category, Question, Core, Diagram, Evidence and section blocks. Add CLI or Config lines as command | purpose | source ID. Sources are linked from each card; register new sources once. Use the build script to regenerate HTML, then review diffs and test offline. New diagrams may require a renderer update. Evidence status changes only when source or local capture warrants it. No proprietary lab configurations, production identifiers, credentials or raw captures belong here.

Revision: v0.2 — five-card source audit, clarified model versus EOS behavior, interactive illustrations, source register and operational inspection. No local lab verification.

## Roadmap — Question-driven Fabric Mastery Map

This is a proposed curriculum, not an EOS support matrix or a record of completed experiments. Start from the learner's question. Associate it with EVPN Visual Lab illustrations, an EVPN LAN engineering experiment, and real lab observations when verified. The exact lab associations, software capabilities and captured results are pending. Multi-vendor comparisons are out of scope.

| Domain | Topics to turn into questions |
|---|---|
| Physical architecture | Clos, leaf/spine roles, pods, oversubscription |
| Underlay | Routing, loopbacks, ECMP, MTU, ASN design, unnumbered links |
| VXLAN data plane | VTEP, VNI, headers, L2/L3 VNIs, BUM and replication |
| EVPN control plane | MP-BGP, NLRI, route types, RD/RT, communities, service models, mobility |
| IRB | Symmetric/asymmetric, Type-2/Type-5 reachability, recursion, silent hosts |
| Client gateways | Distributed anycast, centralized/external, first-hop redundancy, DHCP/IPv6 |
| Multihoming | MLAG, ESI, DF, split horizon, aliasing, withdrawal |
| Multi-tenancy and leaking | MAC/IP-VRF, route-target policy, shared services, firewall paths |
| External connectivity | Border leaf, external BGP, DCI, service insertion |
| Convergence and resilience | BFD, failure propagation, withdrawal, maintenance, control/data-plane divergence |
| Security, QoS and multicast | Segmentation, ACLs, QoS, tenant multicast |
| Hardware and scalability | ASIC logical/physical distinctions, MAC/LPM/adjacency/ECMP scale |
| Operations and troubleshooting | CLI, RIB/FIB correlation, packet captures, telemetry, OAM |
| Automation and validation | Source of truth, AVD, ANTA, Python, eAPI/gNMI, CI/CD |

For every future question, preserve the original question as a memory anchor, the core mental model, source and release qualifications, operational inspection commands, a prediction and a proof plan. Keep learner mastery separate from documentation verification and lab validation. Publish only curated, synthetic educational examples and evidence safe for public disclosure; do not include production or private lab configurations, identifiers, credentials or raw captures.
