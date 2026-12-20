# Targets

A scan runs against targets you have already added. The **Targets** page is your inventory: hosts, the networks they belong to, and groups you make yourself.

## Adding targets

Click **Add Targets** and enter one or more entries, one per line or separated by commas:

| Entry | Example |
|---|---|
| IPv4 or IPv6 address | `10.0.0.12`, `2001:db8::10` |
| Host name | `www.example.com` |
| Network (CIDR) | `192.168.0.0/24` |
| Range | `10.0.1.1-10.0.1.50`, or the short form `10.0.1.1-50` |

- As you type, the dialog previews each entry as a host, as a network with its number of addresses, or as an error.
- One entry can cover at most 65,536 addresses.
- An entry that ends in a number but is not an address, such as `10.0.0` or `10`, is refused.
- An IP address is one target however you write it: `2001:DB8:0:0::1` is stored as `2001:db8::1`, and `::ffff:10.0.0.1` as `10.0.0.1`.
- An IPv4 network wider than /31 leaves out its network and broadcast addresses.
- **URLs and `host:port` are not accepted.** Enter the host name or the address; the scan finds the web servers on it, including those on non-standard ports.
- For a single host you can also fill in **Hostname**, **OS** and **Open ports**.
- **Group** puts the hosts you add into a group. **New group…** next to it creates one without leaving the dialog; what you typed stays.

## Networks

Each network you add becomes **its own group**. Scan it as a whole, and the hosts that answer turn up inside it. A network's view filters its addresses by **Live**, **No response**, **Not scanned** or **All addresses**.

Deleting a network also deletes its findings.

## Groups

The **TARGET GROUPS** tree on the left lists **All**, your own groups and your networks.

- Create a group with **New group** next to **TARGET GROUPS**, or with **New group…** in **Add Targets**, **Import CSV** and **Move to group**.
- Select hosts, then use **Move to group**.
- A group's view has **Edit group** (its name and description) and **Delete group**. A network is named by its addresses and keeps that name.
- **All** and search results show each host's **Group**.
- A host is in one group at a time. Adding or importing an address that is already a target outside any group moves it into the group you choose (counted as *moved into the group*). An address another group holds is not added again: it is reported as **Already in the list**, and **Move to group** moves it.
- Deleting a group keeps its hosts, outside any group; the groups and networks under it move to the top level.

## Importing from CSV

**Import CSV** reads a file with the columns `ip,hostname,os`. The header row is optional, and you can assign everything to a group. Each row may be a host, a network or a range. Networks and ranges are added one by one as networks, the way **Add Targets** adds them; the hosts are imported together, fewer than 100,000 of them into each group. A group given more gets none of them, rather than the first part, and the dialog says to split the file.

If the file has a header row with a `group` column, each host goes into the group its row names when a group of that name exists; the other rows go into the group chosen in the dialog.

```csv
ip,hostname,os
10.0.0.5,web01,Linux
10.0.1.0/24,,
192.168.5.10-40,,
```

## A host's open ports

The **Ports** column lists a host's first four open ports with what the scans found on them, such as *22 (ssh), 443 (https)*, and how many more there are; its tooltip lists all of them. A name that ends in a question mark, such as *7777 (cbt?)*, is only the service the port's number usually carries: the port gave no answer, or no scan has looked at it yet, as with ports typed into **Open ports**. In a narrower window the column is hidden, and the port numbers show under the host's name with their names in the tooltip.

## A host's operating system

The **OS** column shows what you typed in **Add Targets** or imported from CSV, and a scan does not change it. A host without one gets it from its scans, the surest reading first:

1. the release its SSH login read, when the scan had a login for it, such as *Ubuntu 22.04.4 LTS* or *Windows Server 2022 Datacenter 21H2*;
2. what its services point to: a banner, such as *Ubuntu 22.04* (from the package revision in an OpenSSH banner) or *Debian Linux*, or the Windows build that SMB, RDP or WinRM names before any login, such as *Windows 11 24H2 / Server 2025 (build 26100)*. An appliance's own system counts too, such as *FortiOS* of a FortiGate or *Junos OS* of a Juniper;
3. where nothing names the system, the family its TCP/IP stack suggests, such as *Linux* (see [below](#the-tcpip-stack)).

A reading replaces one of its own level or a lower one, never a surer one: a login's replaces a banner's, and a banner's replaces the stack's. A banner that names only the family, such as *Windows*, leaves a build another check read as it is. In a narrower window the column is hidden, and the OS shows under the host's name.

### The TCP/IP stack

At the end of a scan that runs the **OS fingerprint (banner-based)** plugin, as **Complete Scan**, **Full Scan**, **Quick Scan** and **Stealth Recon** do, the scanner compares how the hosts' TCP/IP stacks answered the port scan's connections: the window each one offered and the TCP options it chose. It keeps no table of systems. It learns each family's answer from the scan's own hosts whose system a login or a banner named. A host that nothing named, and that answered on two ports or more as one family's hosts did and as no other family's, is named that family, such as *Linux*, *Windows* or *FreeBSD*, with an informational finding: **Operating system inferred: Linux (TCP/IP stack)**.

The answer may come from something in front of the host: Docker Desktop, a VPN client, a load balancer or a firewall that proxies connections answers for the hosts behind it. So the scan names no host unless hosts of different systems answered differently, and a host of another system in the same network answered as its own on the same ports. A scan of one host, or of hosts of one system, names none this way.

When the answers may name a host, the scan sends each host it read one ICMP echo request (IPv4 only). A host whose reply arrives with another starting TTL than its family's hosts' replies is not named. The request needs no admin rights. On Linux it uses the system's unprivileged ping, which `net.ipv4.ping_group_range` must allow (systemd's default does); where it does not, the TTL is not checked. A passive scan, such as **Stealth Recon**, and a scan with **Ping hosts first** off send no echo request, and the stack's answers decide alone.

The family is a hint, not an identification. A login or a banner that names the system replaces it, and a later scan in which the host answers as another family's hosts do takes it back.

## Scanning from here

Select hosts and click **Scan (N)**, or use **Scan group** or **Scan network** in a group's or network's view. Each opens the [New Scan](Scanning) wizard with those targets ticked.

## Host names during a scan

A host name is resolved once when the scan starts, and that address is used for the whole scan. A name that does not resolve is tried three times before the host is left out of the scan, as the **Live logs** then say. The name is still sent in TLS (SNI) and in the HTTP `Host` header, so name-based virtual hosts are tested as themselves.

## Saved views

The **Views** menu saves the page's current filters under a name and applies them again later. The same menu is on **Vulnerabilities** and **Audit Catalog**.
