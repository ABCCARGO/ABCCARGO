# Runbook: Wi-Fi client associates but has "No Internet"

Sanitized reference runbook. All addresses, VLAN IDs, SSIDs and hostnames below are
**generic examples** — substitute your own values. No production configuration is
included in this repository.

**Scope:** a client joins the wireless network successfully (password accepted, "Connected")
but the OS reports *No Internet* / *Connected, no internet* / *No network access*.

**Typical topology this covers**

```
Internet ── firewall/gateway (VLAN interfaces + DHCP + NAT policies)
                │  802.1Q trunk
            managed switch (access ports + AP trunk ports)
                │  802.1Q trunk
            access points (one SSID per VLAN, tagged)
```

Example VLAN plan used throughout:

| VLAN | Purpose | Gateway | DHCP pool |
|------|---------|---------|-----------|
| 1    | Native / management | 10.0.1.1/24 | external DHCP server |
| 10   | Staff Wi-Fi | 10.0.10.1/24 | 10.0.10.50–250 |
| 20   | Restricted Wi-Fi | 10.0.20.1/24 | 10.0.20.50–250 |
| 30   | Guest Wi-Fi | 10.0.30.1/24 | 10.0.30.50–250 |

---

## 1. Triage: read the client's IP address first

The client IP identifies the failing layer before you touch any device.
On Windows `ipconfig /all`; on macOS/iOS check Wi-Fi details; on Android check the network info.

| Client IP | Failing layer | Go to |
|-----------|---------------|-------|
| `169.254.x.x` or no address | L2 — DHCP never arrived | [Section 2](#2-no-dhcp-169254xx) |
| Correct subnet, gateway pings, names do not resolve | DNS | [Section 3](#3-dns-blocked-or-misadvertised) |
| Correct subnet, gateway pings, DNS resolves, no traffic | L3/policy | [Section 4](#4-no-firewall-policy--no-nat) |
| Wrong subnet (e.g. native VLAN instead of the SSID's VLAN) | AP VLAN tagging | [Section 5](#5-ap-vlan-tagging-mismatch) |

Record which SSID the client used. Different SSIDs map to different VLANs and fail
for different reasons — never generalize from one SSID to all of them.

---

## 2. No DHCP (`169.254.x.x`)

The client reached the AP but its DHCP DISCOVER never reached the DHCP server, or the
reply never came back. Almost always 802.1Q filtering on the switch.

### 2.1 Check the AP's switch port

The port an AP connects to must be a **trunk** that permits **every VLAN the AP tags**,
plus the native VLAN the AP uses for its own management address.

A frequent misconfiguration is a port set to *Trunk* whose permitted VLAN list contains
only the native VLAN:

```
Port 19   Trunk   Native VLAN 1   Permit VLAN 1              <-- broken: drops all tagged SSIDs
Port 24   Trunk   Native VLAN 1   Permit VLAN 1,10,20,30     <-- correct
```

A *Trunk* port that permits only VLAN 1 silently discards all tagged frames. The AP
still works, clients still associate, and DHCP still fails — which is why this one is
easy to miss.

Equally common: an AP moved or replaced onto an **access** port. An access port delivers
one untagged VLAN only, so every tagged SSID on that AP goes dark.

**Fix (web UI, Reyee/Ruijie-style):** VLAN Settings → select the port → VLAN Type
**Trunk** → Native VLAN = management VLAN → Permit VLAN = full list → Save.

**Fix (Cisco-style CLI):**

```
interface GigabitEthernet0/19
 switchport mode trunk
 switchport trunk native vlan 1
 switchport trunk allowed vlan 1,10,20,30
```

Verify the VLANs actually exist in the switch's VLAN database before trusting an
allowed-VLAN list — a permitted VLAN that was never created still drops.

### 2.2 Check the trunk to the firewall

The same rule applies to the uplink between switch and firewall, and to any
switch-to-switch link in the path. One under-permitted trunk anywhere breaks
every VLAN missing from its list.

### 2.3 Confirm DHCP is actually enabled for that VLAN

Two traps worth checking explicitly:

- The scope exists but is **administratively disabled**.
- The VLAN is served by an **external** DHCP server (e.g. a Windows DHCP role), not the
  firewall. If so, the firewall interface needs a DHCP relay, and the scope must exist
  on that server. A VLAN whose clients "used to work" often relies on a server nobody
  documented.

### 2.4 Prove it on the wire

On a FortiGate:

```
diagnose sniffer packet <lan-interface> 'udp port 67 or udp port 68' 4
execute dhcp lease-list <vlan-interface>
```

If DISCOVER packets never appear, the problem is upstream of the firewall — go back to
the switch ports. If they appear and an OFFER goes out but the client never gets it, look
for a second rogue DHCP server, or an AP dropping broadcast/multicast downstream.

---

## 3. DNS blocked or misadvertised

The classic **DNS deadlock**: a policy blocks clients from reaching public resolvers
directly (a reasonable hardening step, often paired with a captive portal or DNS
filtering), while DHCP still hands out those same public resolvers.

Symptom set, which is diagnostic on its own:

- Client has a correct address and can ping its gateway.
- `ping 1.1.1.1` (or any IP literal) succeeds.
- `nslookup example.com` times out; browsers show DNS errors.
- OS connectivity check fails, so the tray icon shows *No Internet*.

**Check for the contradiction**

1. What resolvers does DHCP advertise for this VLAN?
2. Is there an enabled **deny** policy for DNS (UDP/TCP 53) or DNS-over-TLS (TCP 853)
   from that VLAN toward the internet?
3. Does that deny policy sit **above** the allow policy in evaluation order?

Firewalls evaluate policies top-down and stop at the first match, so a deny above the
allow wins regardless of what the allow permits.

**Fix: advertise the resolver clients are actually allowed to use.** If the gateway runs
a DNS resolver on the VLAN interface, hand that out. On a FortiGate:

```
config system dhcp server
    edit <scope-id>
        set dns-service local
    next
end
```

`dns-service local` advertises the interface's own address as the resolver. Confirm the
gateway is genuinely resolving on that interface (`config system dns-server` must list
it) — otherwise you have moved the outage, not fixed it.

**Or, if clients should resolve publicly,** disable the block policy instead:

```
config firewall policy
    edit <deny-policy-id>
        set status disable
    next
end
```

Pick one model per VLAN and apply it consistently. Existing clients keep the old DNS
servers until their lease renews — reconnect the Wi-Fi or run `ipconfig /renew` to test.

**Latent-risk check:** audit *every* VLAN for the same pairing, including VLANs where the
block policy is currently disabled. A disabled deny policy plus DHCP advertising public
resolvers is a booby trap — the outage arrives whenever someone enables the policy,
months later, with no obvious connection to the change.

---

## 4. No firewall policy / no NAT

The client is correctly addressed and DNS works, but nothing traverses the firewall.

Check, for the VLAN's interface:

- An **accept** policy exists with that interface as source and the WAN as destination.
- **NAT is enabled** on it (a policy without NAT sends unNATted private source addresses
  to the ISP; replies never return).
- The schedule is `always` and the policy is enabled.
- A default route toward the WAN is present **and active**.

Orphaned interfaces are a recurring cause. An SSID/VLAN interface that has an IP address
and a working DHCP scope but no policy referencing it will hand out leases forever and
never pass a packet. This happens to networks left behind by a migration — the AP
platform changed, the old SSIDs and their interfaces were never removed. Clients that
still remember the old SSID connect and get "no internet".

**Audit for orphans:** list every LAN/WLAN interface, then confirm each appears as
`srcintf` in at least one enabled policy. Anything unreferenced should be either given a
policy or deleted, not left in place.

**Routing traps to rule out**

- A **static default route with a better (lower) distance** than the dynamically learned
  one on a DHCP/PPPoE WAN. The static route wins and blackholes traffic if its next hop
  is not the real gateway. Verify the active route, don't assume:
  `get router info routing-table all`
- Traffic shapers on the wireless policies only. If LAN works and Wi-Fi does not,
  compare the policies — a misconfigured shaper throttles Wi-Fi to unusability while the
  unshaped LAN policy looks fine.
- WAN link genuinely down, or a policy pointing at the wrong WAN in a dual-WAN setup.

---

## 5. AP VLAN tagging mismatch

The client lands in the wrong subnet — usually the native/management VLAN instead of the
SSID's intended VLAN.

On each AP verify:

- Every SSID carries the correct **VLAN ID**.
- The AP's own management address lives in whatever VLAN the switch port leaves untagged.
- After a factory reset, an AP loses its SSID VLAN mapping *and* expects DHCP on the
  untagged VLAN. If the untagged VLAN has no DHCP service, the AP itself never comes
  back online — check for a missing scope on the management VLAN before assuming
  hardware failure.
- Config is consistent across **all** APs. One AP with stale settings produces the
  reports that look random: users fail only in one part of the building, or only after
  roaming.

Cross-check the AP's SSID→VLAN map against the switch's permitted VLAN list and the
firewall's VLAN interfaces. All three must agree. Most "random Wi-Fi problems" are one
of the three disagreeing.

---

## 6. Verification before closing

1. Client obtains an address in the intended VLAN's pool.
2. Client pings its gateway.
3. Client resolves an external name using the DNS server DHCP advertised.
4. Client loads an external HTTPS site; OS reports internet connectivity.
5. Repeat on **each** SSID, on **each** AP — including a roam between two APs.
6. Confirm inter-VLAN restrictions still hold: guest clients must still be blocked from
   internal subnets. Verify the isolation you rely on is still enforced after the change,
   rather than assuming it survived.
7. Note what changed, on which device, and the rollback step, before you sign off.

---

## 7. Preventive notes

- Document the VLAN plan and the SSID→VLAN→subnet mapping; keep it with the switch port
  map. Most incidents in this class are a mismatch between three places nobody
  documented together.
- When adding a VLAN, update the **whole path** in one change window: firewall interface,
  DHCP scope + advertised DNS, firewall policy with NAT, every trunk in the path, and the
  AP profile.
- Standardize AP switch ports as identical trunks so replacing an AP never requires a
  port-specific change.
- Keep DHCP-advertised DNS servers and DNS egress policy consistent per VLAN — the
  deadlock in Section 3 is the single most common self-inflicted cause of this symptom.
- Track firmware support status on firewalls and APs; plan replacement before
  end-of-support, not during an incident.
