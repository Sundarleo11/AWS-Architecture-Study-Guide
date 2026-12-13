# IP Addresses, Classes, VPCs, and Subnets

## 1. What is an IP address?

An IP address is a unique number that identifies a device on a network. IPv4 addresses are 32 bits long, written as four decimal numbers (octets) separated by dots:

```text
192.168.1.10
```

Each octet is 8 bits, so there are 2^32 (about 4.3 billion) possible IPv4 addresses.

An IP address has two parts:

- **Network part:** identifies the network.
- **Host part:** identifies the device within that network.

A **subnet mask** or **CIDR prefix**, such as `/24`, defines the split.

---

## 2. IP address classes

The original classful system divided IPv4 address space according to the first octet.

| Class | First octet range | Leading bits | Default mask | Default prefix | Networks | Hosts per network | Use |
|---|---|---|---|---|---|---|---|
| A | 1-126 | `0` | 255.0.0.0 | /8 | 126 | About 16.7 million | Very large networks |
| B | 128-191 | `10` | 255.255.0.0 | /16 | About 16,384 | About 65,534 | Medium networks |
| C | 192-223 | `110` | 255.255.255.0 | /24 | About 2 million | 254 | Small networks |
| D | 224-239 | `1110` | N/A | N/A | N/A | N/A | Multicast |
| E | 240-255 | `1111` | N/A | N/A | N/A | N/A | Reserved or experimental |

### Special cases

- `127.0.0.0/8` is the loopback range.
- `0.0.0.0` means any address, unknown routing, or the default route.
- `255.255.255.255` is the limited broadcast address.

Classful addressing is obsolete. **CIDR** now allows prefix lengths from `/0` to `/32`.

### Private IP ranges

| Range | CIDR | Size | Former class |
|---|---|---|---|
| 10.0.0.0-10.255.255.255 | 10.0.0.0/8 | 16.7 million addresses | A |
| 172.16.0.0-172.31.255.255 | 172.16.0.0/12 | 1 million addresses | B |
| 192.168.0.0-192.168.255.255 | 192.168.0.0/16 | 65,536 addresses | C |

These ranges are not routed on the public internet and are commonly used in homes, offices, and cloud networks.

---

## 3. CIDR and address calculations

The number after the slash is the prefix length: the number of network bits.

```text
Total addresses = 2^(32 - prefix)
```

| CIDR | Subnet mask | Total addresses |
|---|---|---|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /20 | 255.255.240.0 | 4,096 |
| /24 | 255.255.255.0 | 256 |
| /26 | 255.255.255.192 | 64 |
| /28 | 255.255.255.240 | 16 |

For example, `192.168.1.0/24` covers `192.168.1.0` through `192.168.1.255`.

---

## 4. What is a VPC?

A **VPC (Virtual Private Cloud)** is an isolated private network in a cloud provider. A VPC owner chooses the IP range, creates subnets, and controls traffic routing.

Key VPC components include:

- **CIDR block:** the overall IP range, for example `10.0.0.0/16`.
- **Subnets:** smaller slices of the VPC range, placed in availability zones.
- **Route tables:** rules that determine where traffic goes.
- **Internet gateway:** provides internet connectivity for public subnets.
- **NAT gateway:** allows private subnets outbound internet access.
- **Security groups and network ACLs:** control allowed traffic.

Public subnets route `0.0.0.0/0` to an internet gateway. Private subnets have no direct route to an internet gateway.

---

## 5. How subnets divide IP addresses

A subnet is a smaller block carved from the VPC CIDR block. Subnets must not overlap.

### Example

VPC CIDR: `10.0.0.0/16`

Split into `/24` subnets:

| Subnet | Address range | Usable hosts in AWS |
|---|---|---|
| 10.0.1.0/24 | 10.0.1.0-10.0.1.255 | 251 |
| 10.0.2.0/24 | 10.0.2.0-10.0.2.255 | 251 |
| 10.0.3.0/24 | 10.0.3.0-10.0.3.255 | 251 |

Split into `/18` subnets:

| Subnet | Address range |
|---|---|
| 10.0.0.0/18 | 10.0.0.0-10.0.63.255 |
| 10.0.64.0/18 | 10.0.64.0-10.0.127.255 |
| 10.0.128.0/18 | 10.0.128.0-10.0.191.255 |
| 10.0.192.0/18 | 10.0.192.0-10.0.255.255 |

### Reserved addresses in AWS

AWS reserves five addresses in every subnet. For `10.0.1.0/24`:

| Address | Reserved for |
|---|---|
| 10.0.1.0 | Network address |
| 10.0.1.1 | VPC router |
| 10.0.1.2 | Amazon-provided DNS |
| 10.0.1.3 | Reserved by AWS for future use |
| 10.0.1.255 | Reserved broadcast address |

Therefore, an AWS `/24` subnet provides `256 - 5 = 251` usable addresses.

```text
AWS usable hosts = 2^(32 - prefix) - 5
```

---

## 6. Planning tips

1. Choose a VPC CIDR large enough for growth, using an RFC 1918 private range.
2. Avoid overlapping ranges between connected VPCs and on-premises networks.
3. Spread subnets across multiple availability zones.
4. Plan carefully because an existing subnet cannot be resized.
5. Use a `/28` as the smallest practical subnet in AWS, which provides 11 usable addresses.

---

## Quick reference

- IPv4 = 32 bits and 4 octets
- Class A = /8; Class B = /16; Class C = /24
- Private ranges = 10/8, 172.16/12, 192.168/16
- Addresses in a block = 2^(32 - prefix)
- AWS usable addresses per subnet = 2^(32 - prefix) - 5
