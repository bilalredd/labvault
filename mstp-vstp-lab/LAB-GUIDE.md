# Spanning Tree Lab 2: MSTP, then VSTP

## Topology

    h10a --ge-0/0/2                       ge-0/0/2-- h10b
    h20a --ge-0/0/3  sw1 ==== sw2  ge-0/0/3-- h20b
                     link A: ge-0/0/0 <-> ge-0/0/0
                     link B: ge-0/0/1 <-> ge-0/0/1

| Host | Switch port | VLAN | Address |
|---|---|---|---|
| h10a | sw1 ge-0/0/2 | 10 | 10.0.10.1/24 |
| h10b | sw2 ge-0/0/2 | 10 | 10.0.10.2/24 |
| h20a | sw1 ge-0/0/3 | 20 | 10.0.20.1/24 |
| h20b | sw2 ge-0/0/3 | 20 | 10.0.20.2/24 |

Link A and link B are both trunks carrying VLANs 10, 20 and 30. VLAN 30 has no hosts.
Two parallel links between two switches is a loop, so spanning tree has to block something.

## Start the lab

- Deploy: `sudo containerlab deploy -t stp2.clab.yml` (destroy the MVRP lab first)
- Allow about 15 minutes for boot. Watch with `docker logs -f clab-stp2-sw1`
- Log in: `ssh admin@clab-stp2-sw1` (password `admin@123`)
- Switches start with only a hostname. Do not assume any spanning tree mode is configured
  or absent; find out what the default is.

## Warm-up (3 questions, answer from memory)

1. What problem does MSTP solve that RSTP alone does not?
2. What three things define an MSTP region, and what happens if two switches disagree?
3. How is VSTP different from MSTP in how it builds its instances?

## Task 1: Predict

Design the outcome before you configure anything:

- VLAN 10 should use link A. VLAN 20 should use link B.
- Neither link is blocked for both VLANs.
- Which switch should be root for VLAN 10's instance, and which for VLAN 20's?
- Where will the blocked port for each VLAN sit?
- Which instance will VLAN 30 belong to, and why?

## Task 2: Build MSTP

Requirements:

- Hosts in the same VLAN can reach each other.
- Both switches are in one MSTP region.
- VLAN 10 and VLAN 20 each live in their own user-defined instance. VLAN 30 is not mapped to one.
- The root and blocking placement match your Task 1 prediction.
- Normal operation sends VLAN 10 over link A and VLAN 20 over link B, with no manual per-VLAN pruning.
- The trunks must not carry hosts' access ports into spanning tree trouble. Decide what to do with the host-facing ports.

## Task 3: Prove it

Show evidence for each:

- Both switches agree they are in the same region.
- The root bridge for each instance, and the CIST root.
- The role and state of all four inter-switch ports, per instance.
- VLAN 30's instance.
- Traffic for each VLAN actually takes the path you predicted.

## Task 4: Break it

Treat each as a separate fault. Predict, apply, observe, then repair.

- A. On sw2 only, change one region parameter. What do the switches now believe about each other? Does traffic still flow? Why or why not?
- B. Shut link A. Which VLANs are affected, and how quickly does the network recover? Restore it.
- C. Make a host-facing port on sw1 receive BPDUs (think about what a rogue switch could do). What protection would you want, and what does it do when it triggers?

## Task 5: Rebuild as VSTP

Requirements:

- MSTP is gone. VSTP provides the same load sharing for VLANs 10 and 20.
- The same outcome as Task 1 for VLANs 10 and 20.
- Work out what happens to VLAN 30 and to the VLAN named default.

Then answer in your own words:

1. What did you have to configure per VLAN that MSTP let you do per instance?
2. At what scale would you choose MSTP over VSTP, and why?
3. What does VSTP interoperate with that MSTP does not, and why might that matter?

## Reflection

1. Why can MVRP not run with VSTP? (Hint: last lab.)
2. A new VLAN is added and traffic across the trunks breaks only for that VLAN. What do you check first in MSTP, and in VSTP?

## Finished when

- You can explain every port role and state in Task 3 without looking it up.
- You can rebuild Task 2 from a clean lab without notes.

## Optional extension

Add a third switch to make a triangle. Predict how the instance roots and blocked ports move.
