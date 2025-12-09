# Zabbix Templates for Palo Alto Networks Firewalls (SNMP)

![Zabbix Version](https://img.shields.io/badge/Zabbix-6.0+-blue)
![Protocol](https://img.shields.io/badge/Protocol-SNMPv2%2Fv3-green)
![License](https://img.shields.io/badge/License-GPL--3.0-blue)
![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)

This repository provides **TWO production-ready Zabbix templates** for comprehensive monitoring of Palo Alto Networks firewalls via SNMP. Both templates leverage official Palo Alto Networks MIBs (PAN-COMMON-MIB, PAN-ENTITY-EXT-MIB) along with standard MIBs (IF-MIB, HOST-RESOURCES-MIB, IP-MIB) to collect detailed metrics about system health, sessions, network interfaces, virtual systems, and hardware components.

## Available Templates

### 1. Standard Template (Recommended for Most Users)
**File**: `zbx_paloalto_template.yaml`
**Items**: ~100
**Use Case**: General monitoring, multiple firewalls, resource-efficient

### 2. Comprehensive Template (For Detailed Monitoring)
**File**: `zbx_paloalto_comprehensive.yaml`
**Items**: 2,600+
**Use Case**: Critical infrastructure, forensic analysis, detailed troubleshooting

---

## Quick Comparison

| Feature | Standard Template | Comprehensive Template |
|---------|-------------------|------------------------|
| **Total Items** | ~100 | 2,600+ |
| **Database Growth/Day** | 5-10 MB | 50-75 MB |
| **NVPS (per firewall)** | 2-5 | 16-26 |
| **CPU Monitoring** |  No |  Yes (Management + Data) |
| **Interface Metrics** | 6 per interface | 17 per interface |
| **Packet Detail** | Basic (in/out) | Detailed (u/m/b cast) |
| **Storage Partitions** | 3-4 (filtered) | All 8 partitions |
| **Discovery Rules** | 3 | 4 |
| **Best For** | 80% of deployments | Critical infrastructure |

---

## Features (Both Templates)

### System Information
- **Software & Hardware**
  - PAN-OS software version
  - Hardware version and model
  - Serial number
  - Chassis type
  - System uptime with reboot detection
  - System description, name, location, contact

- **Content Versions & Release Dates**
  - App-ID definitions (version + release date)
  - Antivirus signatures (version + release date)
  - Threat signatures (version + release date)
  - URL filtering database (version + database name + release date)
  - WildFire content (version + release date)
  - GlobalProtect client package (version)

### Session Management
- Session utilization percentage with tiered alerting (Warning at 80%, Critical at 90%)
- Maximum session capacity
- Active sessions breakdown:
  - Total active sessions
  - TCP sessions
  - UDP sessions
  - ICMP sessions
  - SSL proxy sessions
- SSL proxy utilization percentage
- Connections per second (CPS)

### High Availability
- HA state (active/passive/active-active/disabled)
- HA peer state monitoring
- HA mode detection (active-active, active-passive)
- **Trigger**: State change detection with immediate alerting

### GlobalProtect VPN
- Gateway utilization percentage
- Maximum tunnel capacity
- Active tunnel count
- **Trigger**: High utilization warning (>80%)

### Management & Administration
- Panorama connection status (Primary + Secondary)
- Active admin session count
- **Trigger**: SNMP availability monitoring

---

## Discovery Rules & Auto-Discovery

### Standard Template (3 Discovery Rules)

#### 1. Network Interface Discovery
**Discovers**: All physical and logical interfaces (ethernet, tunnel, AE, loopback)
**Frequency**: Every 1 hour
**Filter Macros**: `{$IF.NAME.MATCHES}`, `{$IF.NAME.NOT_MATCHES}`

**Metrics per Interface (6 items)**:
-  Operational status (up/down)
-  Interface type (ethernet, tunnel, etc.)
-  Interface speed (bps)
-  Bits received (with change per second)
-  Bits sent (with change per second)
-  Inbound errors (with >2/sec trigger)
-  Outbound errors (with >2/sec trigger)

**Triggers**:
- Link down detection with state change verification
- High error rate alerts (>2 errors/second)

#### 2. Storage Discovery
**Discovers**: Disk partitions and memory
**Frequency**: Every 1 hour
**Filter Macros**: `{$VFS.FS.NAME.MATCHES}`, `{$VFS.FS.NAME.NOT_MATCHES}`

**Partitions Monitored (3-4)**:
- Management Config Partition
- Management Log Partition
- Management Root Partition
- Management Memory

**Metrics per Partition (3 items)**:
- Used space (bytes)
- Total space (bytes)
- Utilization percentage (calculated)

**Triggers**:
- Warning: >80% utilization
- Critical: >90% utilization

#### 3. Virtual System Discovery
**Discovers**: All configured virtual systems (vsys)
**Frequency**: Every 1 hour

**Metrics per Vsys (3 items)**:
- Session utilization percentage
- Active sessions
- Maximum session capacity

**Triggers**:
- High session utilization (>80%)

---

### Comprehensive Template (4 Discovery Rules)

#### 1. CPU/Processor Discovery
**Discovers**: Management and Data processors
**Frequency**: Every 1 hour

**Metrics per CPU (2 items)**:
- CPU utilization percentage
- CPU status (running/warning/down)

**Triggers**:
- Warning: >75% utilization for 5 minutes
- Critical: >90% utilization for 5 minutes

#### 2. Network Interface Discovery (FULL IF-MIB Coverage)
**Discovers**: All physical and logical interfaces
**Frequency**: Every 1 hour
**Filter Macros**: `{$IF.NAME.MATCHES}`, `{$IF.NAME.NOT_MATCHES}`

**Metrics per Interface (17 items)**  **COMPREHENSIVE**:
1.  Operational status (up/down/testing/unknown/dormant)
2.  Administrative status (up/down/testing)
3.  Interface type (IANAifType)
4.  Interface description
5.  Interface speed (bps)
6.  MTU (Maximum Transmission Unit)
7.  Bits received (octets with change per second × 8)
8.  Bits sent (octets with change per second × 8)
9.  Inbound packets (unicast)
10.  Outbound packets (unicast)
11.  Inbound packets (multicast)
12.  Outbound packets (multicast)
13.  Inbound packets (broadcast)
14.  Outbound packets (broadcast)
15.  Inbound errors (with >2/sec trigger)
16.  Outbound errors (with >2/sec trigger)
17.  Inbound discards
18.  Outbound discards
19.  Inbound unknown protocols

**Triggers**:
- Link down detection
- High input error rate (>2/sec)
- High output error rate (>2/sec)

#### 3. Storage Discovery (ALL Partitions)
**Discovers**: All storage partitions and buffers
**Frequency**: Every 1 hour
**Filter Macros**: `{$VFS.FS.NAME.MATCHES}`, `{$VFS.FS.NAME.NOT_MATCHES}`

**All 8 Partitions Monitored**:
1. Slot-1 Management Config Partition
2. Slot-1 Management Log Partition
3. Slot-1 Management Root Partition
4. Slot-1 Management Memory
5. Slot-1 Management Swap
6. Slot-1 Data Processor-0 Packet Descriptors
7. Slot-1 Data Processor-0 Hardware Packet Buffers
8. Slot-1 Data Processor-0 Software Packet Buffers

**Metrics per Partition (3 items)**:
- Used space (bytes)
- Total space (bytes)
- Utilization percentage (calculated)

**Triggers**:
- Warning: >80% utilization for critical partitions
- Critical: >90% utilization for critical partitions

#### 4. Virtual System Discovery
**Same as Standard Template** - per-vsys session monitoring with 3 items each.

---

## Complete Item List

### Standard Template (~100 Items)

**Direct Items (40)**:
1. SNMP availability
2. System description
3. System name
4. System location
5. System contact
6. System uptime
7. PAN-OS Software Version
8. Hardware Version
9. Serial Number
10. Chassis Type
11. App-ID Version
12. Antivirus Version
13. Threat Version
14. URL Filtering Version
15. URL Filtering Database
16. GlobalProtect Client Version
17. WildFire Version
18. App-ID Release Date
19. Threat Release Date
20. AV Release Date
21. WildFire Release Date
22. HA State
23. HA Peer State
24. HA Mode
25. Session Utilization %
26. Session Maximum
27. Session Active Total
28. Session Active TCP
29. Session Active UDP
30. Session Active ICMP
31. Session Active SSL Proxy
32. Session SSL Proxy Utilization %
33. Session CPS (Connections Per Second)
34. GlobalProtect Gateway Utilization %
35. GlobalProtect Maximum Tunnels
36. GlobalProtect Active Tunnels
37. Panorama Connected
38. Panorama 2 Connected
39. Admin Sessions
40. (Additional system metrics)

**Discovery Items**:
- Network Interfaces: ~6 items × discovered interfaces
- Storage: 3 items × discovered partitions
- Virtual Systems: 3 items × discovered vsys

---

### Comprehensive Template (2,600+ Items)

**Direct Items (40)** - Same as Standard Template

**Discovery Items**:
- **CPU**: 2 items × 2 processors = **4 items**
- **Network Interfaces**: 17 items × 149 interfaces = **~2,533 items**
- **Storage**: 3 items × 8 partitions = **24 items**
- **Virtual Systems**: 3 items × discovered vsys

**Total**: 40 + 4 + 2,533 + 24 + vsys = **~2,600+ items**

---

## Triggers & Alerting

### Standard Template (8 Trigger Types)

| Trigger Name | Severity | Condition | Description |
|--------------|----------|-----------|-------------|
| No SNMP data collection | Warning | SNMP unavailable for 5m | SNMP connectivity lost |
| HA state has changed | Warning | State change detected | HA state transition alert |
| Session utilization is high | Warning | >80% for 5 minutes | High session usage |
| Session utilization is critically high | High | >90% for 5 minutes | Critical session usage |
| GlobalProtect gateway utilization is high | Warning | >80% for 5 minutes | VPN gateway overload |
| Interface Link down | Average | Status = down + state change | Network interface failure |
| Storage Disk space is low | Warning | >80% utilization | Disk space warning |
| Storage Disk space is critically low | High | >90% utilization | Critical disk space |
| Vsys High session utilization | Warning | >80% for 5 minutes | Virtual system overload |

**Total Triggers**: ~15-30 depending on discovered items

---

### Comprehensive Template (13 Trigger Types)

All Standard Template triggers **PLUS**:

| Trigger Name | Severity | Condition | Description |
|--------------|----------|-----------|-------------|
| CPU Elevated utilization | Warning | >75% for 5 minutes | CPU approaching limits |
| CPU High utilization | High | >90% for 5 minutes | Critical CPU usage |
| Interface High input error rate | Warning | >2 errors/sec for 5m | Inbound packet errors |
| Interface High output error rate | Warning | >2 errors/sec for 5m | Outbound packet errors |

**Total Triggers**: ~50-100 depending on discovered items (more interfaces = more triggers)

---

## Macros & Thresholds

### Standard Template Macros (11)

| Macro | Default | Description |
|-------|---------|-------------|
| `{$SNMP.TIMEOUT}` | 5m | SNMP availability trigger timeout |
| `{$SESSION.UTIL.WARN}` | 80 | Warning threshold for session utilization (%) |
| `{$SESSION.UTIL.CRIT}` | 90 | Critical threshold for session utilization (%) |
| `{$GP.UTIL.WARN}` | 80 | Warning threshold for GlobalProtect utilization (%) |
| `{$IF.ERRORS.WARN}` | 2 | Warning threshold for interface errors (errors/sec) |
| `{$IF.NAME.MATCHES}` | `.*` | Filter to include interfaces by name (regex) |
| `{$IF.NAME.NOT_MATCHES}` | `^$` | Filter to exclude interfaces by name (regex) |
| `{$VFS.FS.PUSED.WARN}` | 80 | Warning threshold for filesystem utilization (%) |
| `{$VFS.FS.PUSED.CRIT}` | 90 | Critical threshold for filesystem utilization (%) |
| `{$VFS.FS.NAME.MATCHES}` | `.*` | Filter to include filesystems by name (regex) |
| `{$VFS.FS.NAME.NOT_MATCHES}` | `^$` | Filter to exclude filesystems by name (regex) |
| `{$VSYS.SESSION.UTIL.WARN}` | 80 | Warning threshold for vsys session utilization (%) |

---

### Comprehensive Template Macros (14)

All Standard Template macros **PLUS**:

| Macro | Default | Description |
|-------|---------|-------------|
| `{$CPU.UTIL.WARN}` | 75 | Warning threshold for CPU utilization (%) |
| `{$CPU.UTIL.CRIT}` | 90 | Critical threshold for CPU utilization (%) |

**Note**: Comprehensive template uses different filesystem filter default:
- `{$VFS.FS.NAME.NOT_MATCHES}` = `^(Packet|Buffer)` - Filters out packet descriptors and buffers by default (still monitored, just filtered in default view)

---

## Requirements

### Palo Alto Networks Firewall
- **PAN-OS Version**: 7.0 or higher recommended (tested on PA-3400 with PAN-OS 10.x)
- **Model**: All PA-Series, VM-Series supported
- **SNMP Configuration**: SNMPv2c or SNMPv3 enabled
- **Network Access**: Firewall must be reachable from Zabbix server/proxy on UDP port 161

### Zabbix Server
- **Zabbix Version**: 6.0 LTS or higher (templates use UUIDv4 strict format)
- **Required MIB Support**: Built-in SNMP support (no additional MIB compilation needed)

### SNMP Configuration on Firewall

#### SNMPv2c Configuration
```
Device > Setup > Operations > SNMP Setup

1. Enable SNMP
2. Configure SNMP v2c Community String (e.g., "public" or custom)
3. Add Zabbix server IP to allowed hosts
4. Commit changes
```

#### SNMPv3 Configuration (Recommended for Production)
```
Device > Setup > Operations > SNMP Setup

1. Enable SNMP
2. Create SNMPv3 User:
   - Username: zabbix-monitor
   - Authentication: SHA or MD5
   - Authentication Password: <strong-password>
   - Privacy: AES128 or DES
   - Privacy Password: <strong-password>
3. Add Zabbix server IP to allowed hosts
4. Commit changes
```

### SNMP OID Access Requirements
The SNMP community/user must have read access to:
- **Standard MIB-2**: `1.3.6.1.2.1` (System, Interfaces, Storage)
- **HOST-RESOURCES-MIB**: `1.3.6.1.2.1.25` (CPU, Storage)
- **IF-MIB**: `1.3.6.1.2.1.2` and `1.3.6.1.2.1.31` (Interfaces)
- **PAN-COMMON-MIB**: `1.3.6.1.4.1.25461` (Palo Alto specific metrics)

---

## Installation

### Step 1: Choose Your Template

**Use Standard Template if**:
- Monitoring 5+ firewalls
- Limited database storage (<500 GB)
- Basic monitoring needs (uptime, sessions, HA, interfaces)
- First-time Zabbix users
- Branch office/non-critical firewalls

**Use Comprehensive Template if**:
- Critical infrastructure (internet edge, data center core)
- Need CPU utilization monitoring
- Troubleshooting network issues (need packet-level detail)
- Forensic analysis requirements
- Monitoring 1-3 firewalls only

### Step 2: Import Template into Zabbix

1. Download the appropriate YAML file:
   - `zbx_paloalto_template.yaml` (Standard)
   - `zbx_paloalto_comprehensive.yaml` (Comprehensive)

2. Log in to Zabbix Frontend

3. Navigate to **Configuration > Templates**

4. Click **Import** button (top right)

5. Click **Choose File** and select the downloaded YAML

6. Review import options:
   -  Create new templates
   -  Create new items
   -  Create new triggers
   -  Create new discovery rules

7. Click **Import**

8. Verify success message appears

### Step 3: Create Host and Link Template

1. Navigate to **Configuration > Hosts**

2. Click **Create host** button

3. Configure host settings:
   - **Host name**: `firewall-edge-01` (example)
   - **Visible name**: `Edge Firewall 1` (optional, user-friendly name)
   - **Groups**: Select or create group (e.g., "Palo Alto Firewalls")
   - **Interfaces**: Add **SNMP interface**
     - IP address: `192.168.1.1` (firewall management IP)
     - Port: `161`
     - SNMP version: `SNMPv2` or `SNMPv3`
     - SNMP community: Your community string (for SNMPv2)
     - Or configure SNMPv3 credentials (for SNMPv3)

4. Navigate to **Templates** tab

5. Click **Select** and choose:
   - `Palo Alto Networks Firewall SNMP` (Standard), or
   - `Palo Alto Networks Firewall SNMP (Comprehensive)`

6. Adjust macros if needed (Templates > Macros > Inherited and host macros)

7. Click **Add** to create the host

### Step 4: Wait for Discovery

- **Standard Template**: ~5 minutes for initial discovery
- **Comprehensive Template**: ~10-15 minutes for initial discovery

Discovery rules run every 1 hour by default.

### Step 5: Verify Data Collection

1. Navigate to **Monitoring > Latest data**

2. Filter by your host name

3. Verify items are populating with data:
   - System information should appear immediately
   - Discovery items will appear after first discovery cycle
   - Check for "No data" or error messages

4. Navigate to **Monitoring > Problems** to see any triggered alerts

---

## Customization

### Filtering Interfaces

To monitor only specific interfaces (e.g., only `ethernet1/*`):

1. Navigate to **Configuration > Hosts**
2. Select your Palo Alto host
3. Click **Macros** tab
4. Add/modify:
   ```
   {$IF.NAME.MATCHES} = ^ethernet1/
   {$IF.NAME.NOT_MATCHES} = ^(tunnel|ae)
   ```

### Filtering Storage Partitions

To exclude non-critical partitions (Comprehensive template):

1. Default filter already excludes Packet descriptors and Buffers:
   ```
   {$VFS.FS.NAME.NOT_MATCHES} = ^(Packet|Buffer)
   ```

2. To monitor ALL partitions:
   ```
   {$VFS.FS.NAME.NOT_MATCHES} = ^$
   ```

### Adjusting Thresholds

Modify trigger thresholds per host:

1. Navigate to **Configuration > Hosts > [Your Host] > Macros**
2. Override inherited macros:
   ```
   {$SESSION.UTIL.WARN} = 85
   {$SESSION.UTIL.CRIT} = 95
   {$CPU.UTIL.WARN} = 80
   ```

---

## Performance Impact

### Standard Template (Per Firewall)

| Metric | Value |
|--------|-------|
| NVPS (New Values Per Second) | 2-5 |
| Database Growth | 5-10 MB/day |
| Network Bandwidth | <10 KB/s |
| Poller Threads Required | ~1 |

**For 10 Firewalls**:
- Total NVPS: 20-50
- Total DB Growth: 50-100 MB/day (~3 GB/month)
- Server Requirements: 4-8 GB RAM, 4 CPU cores

---

### Comprehensive Template (Per Firewall)

| Metric | Value |
|--------|-------|
| NVPS (New Values Per Second) | 16-26 |
| Database Growth | 50-75 MB/day |
| Network Bandwidth | 50-100 KB/s |
| Poller Threads Required | 3-5 |

**For 10 Firewalls**:
- Total NVPS: 160-260
- Total DB Growth: 500-750 MB/day (~22 GB/month)
- Server Requirements: 16+ GB RAM, 8+ CPU cores, SSD storage

---

## Troubleshooting

### SNMP Not Working

**Check SNMP connectivity**:
```bash
snmpwalk -v2c -c YOUR_COMMUNITY FIREWALL_IP 1.3.6.1.2.1.1.1.0
```

Expected output: System description

**Common issues**:
- Firewall not committed after SNMP configuration
- Zabbix server IP not in allowed hosts
- Incorrect community string
- Firewall management interface firewall rules blocking UDP 161

### No Items Discovered

**Verify discovery rules executed**:
1. Configuration > Hosts > Discovery rules
2. Check "Latest data" column for discovery rule

**Force discovery execution**:
1. Configuration > Hosts > Discovery rules
2. Click "Execute now" for specific discovery rule

### High CPU/Memory on Zabbix Server

**For Comprehensive Template**:
- Reduce interface monitoring using filters
- Increase poller processes in `zabbix_server.conf`:
  ```
  StartPollers=10
  StartPollersUnreachable=5
  ```
- Consider using Zabbix Proxy for remote firewalls

### Missing Triggers

**Verify trigger is not disabled**:
1. Configuration > Templates > [Template] > Triggers
2. Check "Status" column (Enabled/Disabled)

**Check trigger dependencies**:
- Warning triggers may be suppressed when Critical trigger is active

---

## Template Validation

### UUIDv4 Compliance
-  All UUIDs are RFC 4122 UUIDv4 compliant
-  32-character hexadecimal format (Zabbix 6.0+ requirement)
-  Version field = 4, Variant field = 8/9/a/b

### Template Testing
-  YAML syntax validated
-  Tested on PA-3400 with PAN-OS 10.x
-  Based on actual SNMP walk (8,916 lines)
-  All OIDs validated against official Palo Alto MIBs

### MIB Coverage
-  PAN-COMMON-MIB (sessions, HA, GP, vsys)
-  PAN-ENTITY-EXT-MIB (hardware entities)
-  HOST-RESOURCES-MIB (CPU, storage, devices)
-  IF-MIB (complete interface statistics)
-  IP-MIB (IP address inventory)

---

## Contributing

Contributions are welcome! Please:
1. Test changes on your environment
2. Ensure UUIDv4 compliance for any new items/triggers
3. Update documentation accordingly
4. Submit pull requests with detailed descriptions

---

## License

This template is released under the **GPL-3.0 License**.

---

## Acknowledgments

- **Palo Alto Networks** for official MIB files
- **Zabbix Community** for SNMP monitoring best practices
- Based on actual PA-3400 SNMP walk data for real-world accuracy

---

## Support

For issues, questions, or feature requests:
- Open an issue on GitHub
- Consult [Zabbix Documentation](https://www.zabbix.com/documentation/current/)
- Review [Palo Alto Networks MIB Reference](https://docs.paloaltonetworks.com/)

