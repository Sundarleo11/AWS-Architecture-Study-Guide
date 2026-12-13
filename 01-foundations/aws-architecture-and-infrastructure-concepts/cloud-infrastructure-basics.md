# Cloud Infrastructure Basics (AWS)

This document explains how cloud infrastructure is physically and logically organized, from the data center down to a virtual machine, and how AWS Regions and Availability Zones (AZs) map onto that structure.

---

## 1. Data Center, Racks, and Physical Servers

A **data center** is a facility that houses many physical servers, along with power, cooling, networking, and security. Inside it, servers are mounted in **racks**, which are tall metal cabinets.

```text
+-------------------------------------------------------------+
|                        Data center                          |
|                                                             |
|  +----------------+  +----------------+  +----------------+ |
|  |    Rack-1      |  |    Rack-2      |  |    Rack-3      | |
|  |                |  |                |  |                | |
|  | [ Physical     |  | [ Physical     |  | [ Physical     | |
|  |   server ]     |  |   server ]     |  |   server ]     | |
|  |                |  |                |  |                | |
|  | [ Physical     |  | [ Physical     |  | [ Physical     | |
|  |   server ]     |  |   server ]     |  |   server ]     | |
|  +----------------+  +----------------+  +----------------+ |
+-------------------------------------------------------------+
```

| Component | Description |
|---|---|
| Data center | Building with power, cooling, networking, and physical security |
| Rack | Cabinet holding multiple servers |
| Physical server | A single machine with CPU, memory, storage, and network cards |

Spreading servers across several racks means a failure in one rack (for example, a power or network problem) does not take down everything.

---

## 2. Hypervisor and Virtual Machines

Each physical server runs a **hypervisor**, software that splits the server's hardware into multiple isolated **virtual machines (VMs)**. Each VM behaves like its own computer with its own operating system.

```text
+---------------------------------------------------+
|                 Physical server                   |
|                                                   |
|  +---------------------------------------------+  |
|  |                 Hypervisor                  |  |
|  |                                             |  |
|  |   [ web ]        [ App ]                    |  |
|  |                                             |  |
|  |            [ DB ]                           |  |
|  +---------------------------------------------+  |
+---------------------------------------------------+
```

In this example, one physical server runs three VMs:

- **web**: serves the front end to users
- **App**: runs the application logic
- **DB**: stores and serves data

On AWS, these VMs are the **EC2 instances** you launch. AWS manages the physical server and hypervisor; you manage what runs inside each VM.

---

## 3. AWS Regions and Availability Zones

AWS groups its infrastructure into **Regions**. A Region is a geographic area, such as Asia Pacific (Mumbai), which is `ap-south-1`.

Each Region contains multiple **Availability Zones (AZs)**. An AZ is one or more data centers with independent power, cooling, and networking, connected to the other AZs in the same Region by low-latency links.

```text
+----------------------------------------------------------------------+
|                         Region: ap-south-1                           |
|                                                                      |
|  +----------------+    +----------------+    +----------------+      |
|  | AZ: ap-south-1a|    | AZ: ap-south-1b|    | AZ: ap-south-1c|      |
|  |  (Data center) |    |  (Data center) |    |  (Data center) |      |
|  |                |    |                |    |                |      |
|  |  [ 10.1.1.100 ]|    |  [ 10.1.1.200 ]|    |  [ 10.1.1.300 ]|      |
|  +-------+--------+    +-------+--------+    +-------+--------+      |
|          |                     |                     |               |
|          +---------------------+---------------------+               |
|                    Low-latency private network                       |
+----------------------------------------------------------------------+
```

Key points from this layout:

- Each AZ is a separate data center, so an outage in one AZ should not affect the others.
- Each box shows an example private IP address (`10.1.1.100`, `10.1.1.200`, `10.1.1.300`) for a resource placed in that AZ.
- Deploying resources across multiple AZs is the main way to build high availability on AWS.

---

## 4. How the Pieces Fit Together

| Level | Contains | Example |
|---|---|---|
| Region | Multiple AZs | `ap-south-1` (Mumbai) |
| Availability Zone | One or more data centers | `ap-south-1a` |
| Data center | Racks | Rack-1, Rack-2, Rack-3 |
| Rack | Physical servers | Server in Rack-1 |
| Physical server | Hypervisor and VMs | Hypervisor running web, App, DB |
| Virtual machine | Operating system and apps | EC2 instance running Nginx |

---

## 5. Relation to Cloud Service Models

| Model | What you manage on this stack | What AWS manages |
|---|---|---|
| IaaS | VMs (EC2), OS, apps, data | Regions, AZs, data centers, racks, hardware |
| PaaS | Application code and data | Everything below the runtime, including VMs |
| SaaS | Users and data entered | The entire stack |

---

## Summary

- A **data center** holds **racks**, and racks hold **physical servers**.
- A **hypervisor** on each server runs several **virtual machines**.
- AWS groups data centers into **Availability Zones**, and AZs form a **Region**.
- Spreading workloads across AZs keeps applications available if one data center fails.
