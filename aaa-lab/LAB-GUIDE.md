# Lab 3: 802.1X, MAC RADIUS and Access Control

## Topology

    radius ---ge-0/0/0 (VLAN infra, 100)
    srv-corp --ge-0/0/1 (VLAN corp, 10)
    srv-guest -ge-0/0/2 (VLAN guest, 20)       sw1
    h-dot1x --ge-0/0/3   (you configure)
    h-mac ----ge-0/0/4   (you configure)
    h-guest --ge-0/0/5   (you configure)

One switch. All clients use addresses in 10.0.0.0/24, so a client can reach whichever
server sits in the same VLAN as its port: srv-corp (10.0.0.100) is in VLAN corp,
srv-guest (10.0.0.200) is in VLAN guest. **Which server a client can ping tells you
which VLAN it landed in.**

| Node | Address | MAC | Role |
|---|---|---|---|
| radius | 10.0.100.10 (switch side: irb.100 = 10.0.100.1) | | FreeRADIUS, shared secret `labsecret` |
| srv-corp | 10.0.0.100 | | in VLAN corp |
| srv-guest | 10.0.0.200 | | in VLAN guest |
| h-dot1x | 10.0.0.3 | aa:c1:ab:00:00:03 | 802.1X supplicant |
| h-mac | 10.0.0.4 | aa:c1:ab:00:00:04 | no supplicant, MAC is in RADIUS |
| h-guest | 10.0.0.5 | aa:c1:ab:00:00:05 | no supplicant, MAC not in RADIUS |

RADIUS accounts: `alice` / `alicepass` (steered to corp), `carol` / `carolpass` (steered
to guest). h-mac's MAC entry steers it to corp.

## Already done for you

VLANs corp, guest and infra; the RADIUS-facing port and IRB; the two server ports.
The three client ports (ge-0/0/3, 4, 5) and everything about authentication are yours.

## Start

- Destroy your previous lab, then: `sudo containerlab deploy -t aaa3.clab.yml`
- The switch takes about 15 minutes. The Linux nodes install packages at deploy time,
  so the host needs internet access for `apk`.
- Check RADIUS is alive: `docker exec -it clab-aaa3-radius radtest alice alicepass 127.0.0.1 0 testing123`
  should return Access-Accept.
- Start a supplicant on h-dot1x (when the task says so):
  `docker exec -d clab-aaa3-h-dot1x wpa_supplicant -D wired -i eth1 -c /config/wpa-alice.conf`
  Swap the config name to change identity. Kill it with `docker exec clab-aaa3-h-dot1x pkill wpa_supplicant`.
- Stop and start the RADIUS server with `docker stop` and `docker start`
  on `clab-aaa3-radius`. After a restart, rerun the last three `exec` lines of its entry
  in the topology file by hand, since the packages and config are not persistent.

## Go / no-go check (do this first, 5 minutes)

I could not confirm that vJunos-switch supports 802.1X, and I cannot test it from here.
Before investing time, try to commit a minimal 802.1X configuration on one port.
If the platform rejects the statements, or ports never leave their initial state
even though RADIUS answers, stop and tell me. Do not burn an evening on it.

## Questions in this lab

Only three, all one-line answers. Everything else is hands-on.

- Q1 (before you build): name the three 802.1X roles and who plays each one here.
- Q2 (before you build): what are the username and password used for MAC RADIUS?
- Q3 (in Task 4): with RADIUS stopped, what happens to a new client by default? One word is fine.

## Task 1: Build 802.1X

- The switch uses RADIUS server 10.0.100.10 with the shared secret above.
- ge-0/0/3 requires 802.1X.
- alice, when authenticated, ends up in VLAN corp and can reach srv-corp but not srv-guest.
- carol is steered by RADIUS into VLAN guest and can reach srv-guest but not srv-corp.
- Do not hard-code the VLAN on ge-0/0/3. RADIUS decides it.

## Task 2: Fallbacks

Each is a separate requirement. Build all three.

- A. A supplicant that sends a **wrong password** ends up in VLAN guest.
- B. h-mac (no supplicant) on ge-0/0/4 authenticates by MAC address alone and lands in corp.
  It must not wait for EAP to time out first.
- C. h-guest (no supplicant, unknown MAC) on ge-0/0/5 ends up in VLAN guest.

## Task 3: Prove it

For each client, show from the switch:
- The port's authentication state, the method used, and the VLAN it was given.
- Which server it can and cannot ping, matching the table above.
- What the switch recorded for failed attempts.

## Task 4: Server failure

Stop the RADIUS server, then:

- Q3 (answer before you change anything): what happens to a new client by default?
- Build: new clients get VLAN guest while the server is down.
- Build: a client that was already authenticated keeps its access during the outage
  (during reauthentication).
- Bring RADIUS back and get a client authenticated again without rebooting anything.

## Finished when

- Every client lands in the VLAN its table row says, and you can show it from the switch.
- You can rebuild Task 1 and Task 2 from a clean lab without notes.
