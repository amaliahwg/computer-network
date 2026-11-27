---
marp: true
theme: hankyong
paginate: true
footer: '컴퓨터응용수학부 소프트웨어융합전공'
---

<!-- SLOT 1: Title -->
<!-- _class: title -->

# Module 10: WAN - PPP & NAT

<span class="subtitle">Intelligent Network Design (지능형네트워크설계)</span>

<div class="meta">
Amalia · 컴퓨터응용수학부 소프트웨어융합전공 · 한경국립대학교
</div>

---

<!-- SLOT 2: Where we are -->

# Where We Are

<div class="roadmap">
<div class="wk"><div class="n">Wk 1</div><div class="t">Orientation</div></div>
<div class="wk"><div class="n">Wk 2</div><div class="t">Network Review 1</div></div>
<div class="wk"><div class="n">Wk 3</div><div class="t">Basic Config</div></div>
<div class="wk"><div class="n">Wk 4</div><div class="t">IOS Management</div></div>
<div class="wk"><div class="n">Wk 5</div><div class="t">Static Routing</div></div>
<div class="wk"><div class="n">Wk 6</div><div class="t">Dynamic Routing</div></div>
<div class="wk"><div class="n">Wk 7</div><div class="t">ACLs</div></div>
<div class="wk review"><div class="n">Wk 8</div><div class="t">Midterm Exam</div></div>
<div class="wk"><div class="n">Wk 9</div><div class="t">VLANs</div></div>
<div class="wk now"><div class="n">Wk 10</div><div class="t">WAN: PPP &amp; NAT</div></div>
<div class="wk"><div class="n">Wk 11</div><div class="t">OSPF</div></div>
<div class="wk"><div class="n">Wk 12</div><div class="t">DHCP</div></div>
<div class="wk review"><div class="n">Wk 13</div><div class="t">Proposal Presentation</div></div>
<div class="wk review"><div class="n">Wk 14</div><div class="t">Results Presentation</div></div>
<div class="wk review"><div class="n">Wk 15</div><div class="t">Final Exam</div></div>
</div>

---

<!-- SLOT 3+4: Recap and the pain -->
<!-- _class: callout -->

# The Internet Ran Out of Addresses

<span class="thread">Last time: connecting to a remote site over a WAN - with authentication, and enough public IPs for everyone - is a different problem entirely.</span>

<div class="pain">

IPv4 has 4.3 billion addresses. In 2011, the last remaining blocks were
allocated to the world's registries. Today, a new public IPv4 address
costs real money or a long wait - impossible for every device in an office
to have its own.

</div>

---

<!-- SLOT 5: Cost of not knowing -->
<!-- _class: callout -->

# What This Actually Costs

- Without address sharing, an entire office cannot get online on a single internet connection
- WAN links without authentication let anyone who taps the line masquerade as the other site

<div class="why">
<strong>In industry:</strong> NAT (Network Address Translation)/PAT (Port Address Translation) runs on nearly every home router and enterprise edge device in the world - it is the single most-deployed IPv4 workaround in networking history.
</div>

---

<!-- SLOT 6: Driving question -->
<!-- _class: section -->

# This Module's Question

<div class="driving-q">"How can hundreds of devices share one public IP address, safely and authenticated?"</div>

---

<!-- SLOT 7: Learning outcomes -->

# By the End of This Module, You Can

1. Configure PPP (Point-to-Point Protocol) encapsulation and CHAP (Challenge Handshake Authentication Protocol) authentication on a serial WAN link
2. Configure static NAT (one-to-one) and PAT/NAT overload (many-to-one)
3. Verify NAT operation with `show ip nat translations`
4. Explain inside/outside, local/global NAT terminology

---

<!-- SLOT 8: Origin -->

# Where This Idea Came From

**PPP (RFC 1661, 1994)** replaced the earlier SLIP protocol, adding
authentication and error detection that raw serial links lacked. **NAT
(RFC 1631, 1994)** was proposed the same year as an explicit *stopgap*
while IPv6 was developed - thirty years later, it's still the primary
mechanism keeping IPv4 alive.

---

<!-- SLOT 9: Core concept -->

# CHAP Authentication: Definition

> **CHAP (Challenge Handshake Authentication Protocol)** authenticates a WAN link without ever sending the password
> across it: the authenticator sends a random challenge, the responder
> replies with an MD5 hash of (challenge + password), and the
> authenticator verifies the hash locally.

Same principle as `enable secret` (Module 3): never send or store
passwords in plaintext.

---
<!-- SLOT 9: Core concept -->

# CHAP Authentication: Definition

![h:340](./images/module10-chap-handshake.svg)

---

<!-- Act 3 / BUILD -->

# NAT Terminology

| Term | Meaning | Perspective | Example |
|------|---------|---------|---------|
| Inside local | The actual private IP assigned to a device inside your local network | Seen from inside your LAN | 192.168.1.10 |
| Inside global | The public IP that represents your internal device to the outside world after NAT translates it | Seen from outside (the internet) | 203.0.113.5 |
| Outside global | The actual public IP assigned to a destination server or host on the external network | Seen from outside (the internet) | 8.8.8.8 or 192.168.2.10 (the target server's real external IP) |
| Outside local | The IP address of an external host as it appears to your internal network (usually identical to Outside Global, unless you use Destination NAT to mask the external server's IP) | Seen from inside your LAN | 8.8.8.8 (usually same as Outside Global) |

| | Static NAT | PAT (Overload) |
|---|---|---|
| Mapping | 1-to-1: One specific private IP maps permanently to one specific public IP | Many-to-1: Multiple private IPs share a single public IP simultaneously using unique port numbers |
| Use case | Hosting public-facing servers (Web, Mail, FTP) inside a private network | Connecting an entire home, office, or campus LAN to the internet using just one ISP public IP. |

---

# NAT Terminology

| | Static NAT | PAT (Overload) |
|---|---|---|
| Mapping | 1-to-1: One specific private IP maps permanently to one specific public IP | Many-to-1: Multiple private IPs share a single public IP simultaneously using unique port numbers |
| Traffic Direction | Inbound & Outbound (primarily used so outside users can reach an internal device) | Outbound-initiated (internal users reach the internet; replies are tracked back via port numbers) |
| Translation Table | Permanent: Always stays in the NAT table even without active traffic | Dynamic: Created only during active sessions and expires shortly after traffic stops |
| Use case | Hosting public-facing servers (Web, Mail, FTP) inside a private network | Connecting an entire home, office, or campus LAN to the internet using just one ISP public IP |

---

# NAT/PAT in Action

The router rewrites the source IP and port as a packet leaves the inside
network - the translation table is what lets the reply find its way back.

![h:340](./images/module10-nat-translation.svg)

---

# Worked Example: Two Hosts, One Public IP

Both `192.168.1.10` and `192.168.1.11` share R0's single outside address,
`10.0.0.1`, via PAT (Port Address Translation).

| Inside Local | Inside Global |
|---|---|
| 192.168.1.10:1055 | 10.0.0.1:1055 |
| 192.168.1.11:1062 | 10.0.0.1:1062 |

Both hosts appear to the outside as `10.0.0.1`, but each keeps its own
source port. When a reply arrives addressed to `10.0.0.1:1062`, R0 looks
up that exact port in the table and knows to deliver it to
`192.168.1.11`, never to `.10` - the port number, not the IP, is what
distinguishes the two conversations.

---

<!-- SLOT N-2: Worked example -->

# Guided Lab at a Glance

**Part A** - PPP & CHAP: configure encapsulation and matching credentials; break the password deliberately, observe, then recover

**Part B** - static NAT: map an inside server to a public IP

**Part C** - PAT (overload): an entire LAN shares one public IP, verified with port-multiplexed translation entries

---

<!-- SLOT N-1: Common mistakes -->

# Common Mistakes

- **CHAP username mismatch:** the username configured on each router must
  match the **hostname of the other router**, not its own - a common
  reversal
- **Forgetting `ip nat inside`/`outside`:** NAT rules exist but do nothing
  until both the inside and outside interfaces are explicitly marked

---

<!-- SLOT N: Check yourself -->

# Check Yourself

1. What does PPP provide that raw serial encapsulation does not?
2. How does PAT allow multiple inside hosts to share one outside IP address?

---

# Answers

1. Authentication (CHAP/PAP), error detection, and negotiated Layer 3 protocol support via NCP
2. Each connection is distinguished by a unique source port number, multiplexed onto the single shared outside IP

---

<!-- SLOT N+1+N+2: Limits and bridge -->
<!-- _class: callout -->

# What PPP & NAT Cannot Do

<div class="limits">
PAT now lets a whole office share one public IP outward. But a large
multi-building campus still needs routing that converges faster and
scales further than RIP or EIGRP - the WAN link works, the campus core
still doesn't scale.
</div>

<span class="thread">Next: Module 11 addresses large-scale routing convergence - OSPF.</span>

---

<!-- SLOT N+3: Summary -->

# Summary

- PPP/CHAP secures the link; NAT/PAT solves address scarcity
- Static NAT is one-to-one; PAT is many-to-one via port multiplexing
- **Deliverables & assessment:** PPP/CHAP failure-and-recovery, static NAT
  and PAT translation tables - see the book for the full rubric

---

<!-- SLOT N+4: Thank You -->
<!-- _class: end -->

# Thank You

<div class="meta">
Full step-by-step lab instructions:<br>
<a href="../book/module-10.html">Open Module 10 in the Book</a>
</div>
