# MVRP Lab 1: Let the network learn its VLANs

## Topology

    h10a --ge-0/0/1  sw1 ---------------- sw2  ge-0/0/1-- h10b
    h20a --ge-0/0/2      ge-0/0/0  ge-0/0/0

| Host | Switch port | VLAN | Address |
|---|---|---|---|
| h10a | sw1 ge-0/0/1 | 10 | 10.0.10.1/24 |
| h10b | sw2 ge-0/0/1 | 10 | 10.0.10.2/24 |
| h20a | sw1 ge-0/0/2 | 20 | 10.0.20.1/24 |

## Start the lab

- Deploy: `sudo containerlab deploy -t mvrp1.clab.yml`
- Wait about 15 minutes or more. Watch with `docker logs -f clab-mvrp1-sw1`
- Log in: `ssh admin@clab-mvrp1-sw1` (password `admin@123`)
- Test from a host: `docker exec -it clab-mvrp1-h10a ping 10.0.10.2`

The switches start with only a hostname added to the default config.

## Warm-up (answer before touching the CLI)

1. What problem does MVRP solve, and what does it not do?
2. What kind of port can participate in it?
3. VLAN 20 has a host on sw1 but none on sw2. What do you expect each switch to register on the link between them, and why?
4. What is the difference between declaring and registering a VLAN?

## Task 1: Predict

VLAN 10 has a host on both switches. VLAN 20 has a host only on sw1, and you will not define it on sw2.

Write down which VLANs you expect each end of the inter-switch link to register, and why.

## Task 2: Build

Requirements:

- Each host port is an untagged member of its VLAN.
- VLAN 20 is not manually defined on sw2.
- Neither inter-switch port has a manually listed VLAN membership.
- h10a reaches h10b.
- The design meets Juniper's prerequisites for running MVRP.

## Task 3: Prove it

Show evidence from the CLI for each of these:

- Which VLANs on sw2 were learned rather than configured.
- What each switch registered on the inter-switch port. Does it match your prediction?
- That MVRP messages are being sent and received without errors.

## Task 4: React to change

Predict first, then test and time what you see.

- Define VLAN 30 on sw1 without putting any port in it. Does sw2 learn it? Why?
- Now make sw1 ge-0/0/3 a member of VLAN 30 (nothing is attached). What happens, and why?
- Remove h20a's VLAN membership. What changes on sw2? Restore it afterward.

## Task 5: Tighten control

Treat each as a separate change. Predict, apply, verify, then roll back.

- A. sw2 must never create VLANs on its own, yet h10a must still reach h10b.
- B. sw1 must ignore registrations from sw2 for any VLAN not deliberately allowed on that port.
- C. The inter-switch link must stop taking part in MVRP. What breaks, and how would you restore traffic without turning it back on?

## Reflection

1. Why might an engineer choose not to run MVRP in production?
2. A host can't reach its peer across an MVRP network. What do you check, in what order?
3. How do dynamic VLANs appear in the saved configuration?

## Finished when

- You can explain every VLAN registration on both inter-switch ports.
- You can rebuild Task 2 from a clean lab without notes.
