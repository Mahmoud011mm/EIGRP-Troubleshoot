# EIGRP-Troubleshoot


📋 Overview

This networking lab focuses on diagnosing and resolving Enhanced Interior Gateway Routing Protocol (EIGRP) neighbor adjacency and route propagation issues across a multi-router topology.

🚨 Problem Statement

Routers in the network are currently not becoming EIGRP neighbors.

Routers are not receiving the proper routes.

R5 should receive a 10.0.0.0/8 summary route advertised from R3.

There is exactly one misconfiguration per router in the topology.

🎯 Objectives

Inspect the EIGRP and interface configurations on each router.

Identify the single misconfiguration on every router preventing neighbor adjacencies or proper route advertisement.

Apply the necessary fixes so all routers form EIGRP neighbor relationships.

Verify that R5 receives the 10.0.0.0/8 summary route from R3 and end-to-end reachability is restored.

🔍 Troubleshooting Checklist

When inspecting each router, consider common EIGRP misconfigurations:

Autonomous System (AS) Number Mismatch: Ensure all routers are configured under the same EIGRP AS number.

K-Values Mismatch: Verify metric weights (metric weights) match across all neighbors.

Passive Interfaces: Check if passive-interface is accidentally enabled on links connecting EIGRP routers.

Network Statements / Wildcard Masks: Confirm network commands accurately cover the active interfaces.

Authentication: Check for mismatched key chains, key IDs, or authentication modes.

Subnet / IP Address Mismatches: Verify connected interfaces share the same subnet.

Manual Summarization: Check ip summary-address eigrp configuration on R3's interface facing R5.

✅ Verification Commands

Use the following Cisco IOS commands to verify your fixes:

show ip eigrp neighbors
show ip route eigrp
show ip protocols
show running-config | section router eigrp


Expected Result on R5

On R5, the routing table (show ip route eigrp) should display the summary route learned from R3:

D        10.0.0.0/8 [90/...] via <R3-Interface-IP>, <Exit-Interface>
