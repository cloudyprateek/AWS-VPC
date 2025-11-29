# Virtual Private Cloud (VPC)

##  What is a VPC?

A **Virtual Private Cloud (VPC)** is your own private network inside AWS where you launch and manage resources in a fully isolated environment.

You control:

* Subnets
* IP address ranges
* Route tables
* Internet access
* NAT
* Firewall rules (SG & NACL)

In simple words → **It is your personal private network inside AWS.**

---

#  VPC Architecture (Explained Simply)

Inside a VPC, you create:

* Public Subnets
* Private Subnets
* Internet Gateway
* NAT Gateway
* Route Tables
* Security groups
* NACLs

These components together define how your instances talk to the internet, each other, and other networks.

---

#  Subnets

A **Subnet** is a small portion of your VPC used to organize and manage resources.

###  Types of Subnets

## 1️ Public Subnet

* Has a route to **Internet Gateway (IGW)**.
* Used for web servers or resources that need internet access.

## 2️ Private Subnet

* No direct path to internet.
* Uses **NAT Gateway** for outbound traffic.
* Used for DB servers, backend apps.

---

#  Internet Gateway (IGW)

The IGW allows instances in public subnets to communicate with the internet.

To make a subnet public → attach IGW + route table entry.

---

#  NAT Gateway

A NAT Gateway allows **private subnet instances** to reach the internet **outbound only**.

* Used for updates, patches, external API calls.
* Internet **cannot** reach private instances directly.

---

#  Route Tables

Route tables decide how traffic flows inside your VPC.

Examples:

* Public subnet → 0.0.0.0/0 → IGW
* Private subnet → 0.0.0.0/0 → NAT Gateway

AWS automatically gives every VPC one **Main Route Table**.

---

#  Security Group (SG)

Acts like a firewall for EC2 instances.

* Controls inbound and outbound rules.
* **Only allows traffic** (no deny)
* **Stateful** → If inbound allowed, outbound response auto‑allowed.

Examples:

* Allow SSH from my IP.
* Allow HTTP from anywhere.

---

#  Network ACL (NACL)

NACL works at the **subnet level**.

* Controls traffic for entire subnet.
* Supports **allow & deny** rules.
* **Stateless** → inbound and outbound rules must be configured separately.
* Rules are checked **in order** (lowest number first).

---

#  VPC Default Limits

Common limits include:

* 5 VPCs per region
* 200 subnets per VPC
* 5 IGWs per VPC
* 5 NAT Gateways per AZ
* 2500 security groups per VPC

(These can be increased by AWS support.)

---

#  Security Group vs NACL (Simple Comparison)

| Feature    | Security Group               | NACL                  |
| ---------- | ---------------------------- | --------------------- |
| Rules      | Only Allow                   | Allow + Deny          |
| Level      | Instance level               | Subnet level          |
| Stateful   | Yes                          | No                    |
| Rule order | Not ordered                  | Lowest number first   |
| Usage      | Specific instance protection | Subnet-wide filtering |

---

#  VPC Overview

```
VPC
 ├── Public Subnet
 │     ├── EC2 (Web Server)
 │     └── Route → IGW
 │
 ├── Private Subnet
 │     ├── EC2 (DB / Backend)
 │     └── Route → NAT Gateway
 │
 ├── Internet Gateway
 ├── NAT Gateway (in Public Subnet)
 └── Route Tables (Public + Private)
```

---

#  VPC Peering 

VPC Peering allows two VPCs to communicate privately using AWS’ internal network. Both VPCs can be in the same region or different regions.

###  When I use VPC Peering

* When two applications in different VPCs need to talk to each other
* When I'm connecting Dev VPC ↔ Prod VPC
* When I want private communication without using VPN or Internet

---

##  Step-by-Step: Create VPC Peering (GUI)

### **Step 1: Navigate to VPC Dashboard**

* Open AWS Console → **VPC**
* On left panel → **Peering Connections**
* Click **Create Peering Connection**

### **Step 2: Fill Basic Details**

* Enter a name → `my-peering`
* **Requester VPC**: Select your main VPC
* **Accepter VPC**: Choose another VPC (same or different region/account)

### **If Peering Between Different AWS Accounts**

* You will need the Account ID + VPC ID from the other account.

### **Step 3: Send Peering Request**

Click **Create Peering Connection** → Status becomes *Pending Acceptance*

### **Step 4: Accept Peering Request**

* Go to **Peering → Actions → Accept request**

### **Step 5: Update Route Tables in BOTH VPCs**

This is the most important step.

For each VPC:

1. Open **Route Tables**
2. Select the correct route table
3. Add route:

   * Destination: CIDR of the other VPC
   * Target: **Peering Connection ID**

### **Step 6: Update Security Groups (If Needed)**

* Allow inbound traffic from the other VPC’s CIDR if communication is blocked.

Both VPCs communicate privately.

---

#  Full VPC Creation Steps (GUI) — My Simple Method

Below is the easiest way I personally use to create a complete VPC setup.

##  Step 1: Create VPC

1. Go to **VPC Console**
2. Click **Create VPC**
3. Choose **VPC Only** or **VPC and Subnets**
4. Enter:

   * VPC Name: `my-vpc`
   * IPv4 CIDR: `10.0.0.0/16`
5. Create VPC

---

##  Step 2: Create Subnets

You need at least:

* 1 Public Subnet
* 1 Private Subnet

Example:

* Public Subnet → `10.0.1.0/24`
* Private Subnet → `10.0.2.0/24`

Steps:

1. Go to **Subnets → Create Subnet**
2. Choose the VPC
3. Give name + CIDR
4. Choose AZ (e.g., ap-south-1a)
5. Repeat for private subnet

---

##  Step 3: Create Internet Gateway

1. Go to **Internet Gateway**
2. Click **Create IGW** → Name it
3. Select **Attach to VPC** → choose your VPC

---

##  Step 4: Create NAT Gateway (For Private Subnet Internet Access)

1. Ensure your public subnet has an Elastic IP
2. Go to **NAT Gateways**
3. Click **Create NAT Gateway**
4. Select:

   * Subnet: Public Subnet
   * Elastic IP: Allocate new
5. Create NAT

---

##  Step 5: Configure Route Tables

### **Public Route Table**

1. Create route table → `public-rt`
2. Attach to VPC
3. Edit routes:

   * `0.0.0.0/0` → **Internet Gateway**
4. Associate → **Public Subnet**

### **Private Route Table**

1. Create route table → `private-rt`
2. Edit routes:

   * `0.0.0.0/0` → **NAT Gateway**
3. Associate → **Private Subnet**

---

##  Step 6: Security Groups Setup

1. Go to **Security Groups → Create SG**
2. Attach to your VPC
3. Add rules as needed:

   * SSH from your IP
   * HTTP/HTTPS from 0.0.0.0/0

---

##  Step 7: NACL Setup (Optional but Good Practice)

1. Create **Public NACL**

   * Allow inbound: 80/443/1024-65535
   * Allow outbound: All
2. Create **Private NACL**

   * Allow inbound/outbound only required ports (DB ports, internal traffic)
3. Associate NACLs with subnets

---



