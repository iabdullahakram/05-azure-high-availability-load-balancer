# High Availability Web App with Azure Load Balancer

## Project Overview

This project demonstrates a high availability web application pattern in Microsoft Azure. Instead of hosting a website on one virtual machine, traffic is distributed across two Ubuntu virtual machines through an Azure Standard Load Balancer.

When one VM or Nginx service becomes unavailable, Azure detects the failure with a health probe and sends new requests to the healthy VM.

### What This Project Covers

- Azure Virtual Networks and subnets
- Network Security Groups
- Azure public IP addresses
- Azure Standard Load Balancer
- Backend pools and health probes
- Load-balancing rules
- Nginx web server installation
- High availability and failover testing
- Azure resource cleanup

---

## Architecture

```text
                         Internet
                            |
                            | HTTP - Port 80
                            v
        +-------------------------------------+
        | Azure Standard Load Balancer       |
        | Public IP: pip-lb-web              |
        | Frontend Port: 80                   |
        +----------------+--------------------+
                         |
           +-------------+-------------+
           |                           |
           v                           v
  +------------------+        +------------------+
  | vm-web-01        |        | vm-web-02        |
  | Ubuntu 22.04     |        | Ubuntu 22.04     |
  | Nginx            |        | Nginx            |
  | 10.0.1.x         |        | 10.0.1.x         |
  | Served by VM-01  |        | Served by VM-02  |
  +------------------+        +------------------+
           \                           /
            +---- vnet-project05 -----+
                     10.0.0.0/16
                    subnet 10.0.1.0/24
```

### Azure Resources

| Resource | Name | Configuration |
| --- | --- | --- |
| Resource group | `rg-project05-lb` | `Central India` |
| Virtual network | `vnet-project05` | `10.0.0.0/16` |
| Web subnet | `snet-web` | `10.0.1.0/24` |
| Network Security Group | `nsg-web` | Attached to `snet-web` |
| Web VM 1 | `vm-web-01` | Ubuntu 22.04 |
| Web VM 2 | `vm-web-02` | Ubuntu 22.04 |
| VM size | `Standard_B2ats_v2` | 2 vCPU, 1 GiB RAM |
| Standard public IP | `pip-lb-web` | Static IP assigned to the load balancer |
| Load balancer | `lb-web-01` | Standard, public |
| Backend pool | `bp-web-servers` | Contains both web VMs |
| Health probe | `hp-http-80` | HTTP `/` on port `80`, 5-second interval |
| Load-balancing rule | `rule-http-80` | Frontend port `80` to backend port `80` |

---

## Prerequisites

Before starting, make sure you have:

- An active Azure subscription
- Permission to create Azure resources
- Access to the Azure Portal
- SSH access from your computer
- A basic understanding of Linux and networking

---

## Part 1: Create the Resource Group

1. Open the Azure Portal.
2. Search for **Resource groups**.
3. Select **Create**.
4. Enter the following values:

| Setting | Value |
| --- | --- |
| Subscription | Your Azure subscription |
| Resource group | `rg-project05-lb` |
| Region | `Central India` |

5. Select **Review + create**.
6. Select **Create**.

---

## Part 2: Create the Virtual Network

1. In the Azure Portal, search for **Virtual networks**.
2. Select **Create**.
3. Use the following settings:

| Setting | Value |
| --- | --- |
| Resource group | `rg-project05-lb` |
| Name | `vnet-project05` |
| Region | `Central India` |
| Address space | `10.0.0.0/16` |
| Subnet name | `snet-web` |
| Subnet address range | `10.0.1.0/24` |

4. Select **Review + create**, then **Create**.

---

## Part 3: Create and Attach the Network Security Group

The Network Security Group allows SSH administration and public HTTP traffic while keeping the VMs accessible only through their private network addresses.

1. Search for **Network security groups**.
2. Select **Create**.
3. Enter:

| Setting | Value |
| --- | --- |
| Resource group | `rg-project05-lb` |
| Name | `nsg-web` |
| Region | `Central India` |

4. After deployment, open `nsg-web`.
5. Go to **Settings > Inbound security rules**.
6. Create these rules:

| Priority | Name | Source | Port | Protocol | Action |
| --- | --- | --- | --- | --- | --- |
| 100 | `Allow-SSH` | Your public IP | `22` | TCP | Allow |
| 110 | `Allow-HTTP-80` | `Any` | `80` | TCP | Allow |

7. Open **Settings > Subnets**.
8. Select **Associate**.
9. Choose `vnet-project05` and `snet-web`.

> **Important:** Azure Load Balancer health probes originate from `168.63.129.16`. Do not block this platform IP in your VM firewall or NSG rules.

---

## Part 4: Create the Two Web Server VMs

Create the VMs inside `rg-project05-lb`, `vnet-project05`, and `snet-web`.

| Setting | VM 1 | VM 2 |
| --- | --- | --- |
| VM name | `vm-web-01` | `vm-web-02` |
| Image | Ubuntu Server 22.04 LTS | Ubuntu Server 22.04 LTS |
| Size | `Standard_B2ats_v2` | `Standard_B2ats_v2` |
| Authentication | SSH public key | SSH public key |
| Public IP | Public IP for SSH, or use Azure Bastion | Public IP for SSH, or use Azure Bastion |
| Network interface NSG | `nsg-web` | `nsg-web` |
| Virtual network | `vnet-project05` | `vnet-project05` |
| Subnet | `snet-web` | `snet-web` |

For a cost-saving lab, public IPs may be used only for initial VM administration. The load balancer remains the public entry point for website traffic.

---

## Part 5: Install Nginx and Create a Unique Page

Connect to `vm-web-01` using SSH.

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
sudo sh -c 'echo "<h1>Served by VM-01</h1>" > /var/www/html/index.nginx-debian.html'
```

Connect to `vm-web-02` and run:

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
sudo sh -c 'echo "<h1>Served by VM-02</h1>" > /var/www/html/index.nginx-debian.html'
```

### Optional: Verify Nginx on Each VM

From each VM:

```bash
curl -I http://localhost
curl http://localhost
sudo systemctl status nginx
```

The response should contain the VM-specific heading.

---

## Part 6: Create the Load Balancer

### 6.1 Create a Standard Public IP

1. Search for **Public IP addresses**.
2. Select **Create**.
3. Use these settings:

| Setting | Value |
| --- | --- |
| Name | `pip-lb-web` |
| SKU | `Standard` |
| Tier | `Regional` |
| Assignment | `Static` |
| Resource group | `rg-project05-lb` |

4. Select **Create**.

### 6.2 Create the Standard Load Balancer

1. Search for **Load balancers**.
2. Select **Create**.
3. Use these settings:

| Setting | Value |
| --- | --- |
| Resource group | `rg-project05-lb` |
| Name | `lb-web-01` |
| Region | `Central India` |
| SKU | `Standard` |
| Type | `Public` |
| Frontend IP | `pip-lb-web` |

4. Select **Create**.

---

## Part 7: Configure the Backend Pool

1. Open `lb-web-01`.
2. Go to **Settings > Backend pools**.
3. Select **Add**.
4. Enter the backend pool name: `bp-web-servers`.
5. Set the virtual network to `vnet-project05`.
6. Select **Add** and add both:
   - `vm-web-01`
   - `vm-web-02`

Each VM should be added by selecting its network interface configuration.

---

## Part 8: Configure the Health Probe

1. Open `lb-web-01`.
2. Go to **Settings > Health probes**.
3. Select **Add**.
4. Use the following settings:

| Setting | Value |
| --- | --- |
| Name | `hp-http-80` |
| Protocol | `HTTP` |
| Port | `80` |
| Path | `/` |
| Interval | `5 seconds` |
| Unhealthy threshold | `2` consecutive failures |

Azure sends HTTP requests to `/` on port `80`. A healthy response must return an HTTP success status code.

---

## Part 9: Create the Load-Balancing Rule

1. Open `lb-web-01`.
2. Go to **Settings > Load-balancing rules**.
3. Select **Add**.
4. Use the following settings:

| Setting | Value |
| --- | --- |
| Name | `rule-http-80` |
| Frontend IP | `pip-lb-web` |
| Protocol | `TCP` |
| Frontend port | `80` |
| Backend pool | `bp-web-servers` |
| Backend port | `80` |
| Health probe | `hp-http-80` |
| Session persistence | `None` |

This rule forwards public HTTP traffic to healthy VMs in the backend pool.

---

## Part 10: Test the Website

1. Open `lb-web-01`.
2. Copy the frontend public IP address from **Frontend IP configuration**.
3. Open `http://<LB_PUBLIC_IP>` in a browser.
4. Confirm that the page shows either:
   - `Served by VM-01`
   - `Served by VM-02`
5. Refresh the browser several times.

Azure may keep sending you to the same VM because it uses a Layer 4 5-tuple hash. Session persistence is disabled, but the same source IP and port combination can remain assigned to the same backend during an active flow.

To see both servers more clearly, open the page from multiple devices or networks, or use different source ports.

---

## Part 11: Test Automatic Failover

### 1. Confirm Both Backends Are Healthy

In `lb-web-01`, open **Monitoring > Insights** or check backend health in the load balancer configuration. Both VMs should be reported as healthy.

### 2. Stop Nginx on One VM

Use SSH to connect to `vm-web-01`:

```bash
sudo systemctl stop nginx
```

### 3. Observe the Failover

1. Wait approximately 10 to 15 seconds for health detection.
2. Refresh `http://<LB_PUBLIC_IP>`.
3. `vm-web-01` should no longer receive traffic.
4. The page should remain available and should show `Served by VM-02`.

The Azure load balancer continues routing traffic to the remaining healthy backend server.

### 4. Restore the First VM

```bash
sudo systemctl start nginx
```

After the health probe succeeds again, Azure may add `vm-web-01` back into the backend pool. The current browser session may continue to use the existing VM assignment until its traffic flow changes.

---

## How the Components Work Together

| Component | Purpose |
| --- | --- |
| Frontend IP configuration | Provides the public IP and port for incoming traffic |
| Backend pool | Defines the VMs that receive forwarded traffic |
| Health probe | Checks whether each backend is healthy |
| Load-balancing rule | Connects the frontend IP, backend pool, and health probe |
| NSG | Controls which network traffic may enter the subnet or VM interfaces |

Azure Load Balancer works at **Layer 4** of the OSI model. It distributes TCP traffic without inspecting page content or application URLs.

---

## Troubleshooting

| Problem | Possible Cause | Solution |
| --- | --- | --- |
| Both backends are unhealthy | NSG blocks probe or port 80 traffic | Allow TCP port 80 and ensure Azure probe traffic is not blocked |
| Browser cannot reach the public IP | Load-balancing rule or frontend IP is incorrect | Verify frontend port `80`, backend port `80`, and public IP assignment |
| Website is not loading on a VM | Nginx is stopped or the page is missing | Run `sudo systemctl status nginx` and check the default HTML file |
| SSH cannot connect | Source IP restrictions or networking issue | Restrict SSH to your current public IP and verify the VM network settings |
| Traffic does not change between VMs | Azure 5-tuple flow distribution | Use a new browser, source IP, or source port; test failover by stopping Nginx |

Useful VM checks:

```bash
sudo systemctl status nginx
sudo systemctl restart nginx
curl -I http://localhost
sudo ss -tlnp | grep :80
sudo ufw status
```

---

## Skills Demonstrated

- Designing a redundant two-server architecture
- Configuring Azure virtual networks and subnets
- Securing traffic with Network Security Groups
- Installing and managing Nginx
- Configuring Azure public load balancing
- Using HTTP health probes
- Testing real-time automatic failover
- Cleaning up cloud resources

---

## Cleanup

Deleting the resource group removes the VMs, load balancer, public IP, virtual network, NSG, and related project resources.

1. Open **Resource groups**.
2. Select `rg-project05-lb`.
3. Select **Delete resource group**.
4. Enter `rg-project05-lb` to confirm.
5. Select **Delete**.

Check the Azure cost section periodically to confirm that no project resources remain.
