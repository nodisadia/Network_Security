# SegmentLab – Network Segmentation Validation Platform

**A Python-based platform for automated network segmentation and firewall policy validation.**

SegmentLab is a laboratory-scale network security project that combines VLAN-based network segmentation, pfSense firewall enforcement, OpenVPN remote access, automated network testing, SQLite result storage, and a Flask dashboard.

The platform validates whether network traffic behaves according to predefined security policies. It executes connectivity tests from different network zones, compares observed behavior with expected outcomes, stores the results, and provides visual reports.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Objectives](#2-objectives)
3. [System Architecture](#3-system-architecture)
4. [Network Topology](#4-network-topology)
5. [IP Addressing Plan](#5-ip-addressing-plan)
6. [Technologies Used](#6-technologies-used)
7. [Project Structure](#7-project-structure)
8. [Prerequisites](#8-prerequisites)
9. [Building the Virtual Lab](#9-building-the-virtual-lab)
10. [Installing the Python Environment](#10-installing-the-python-environment)
11. [Configuration](#11-configuration)
12. [Running SegmentLab](#12-running-segmentlab)
13. [Dashboard Features](#13-dashboard-features)
14. [Understanding Test Results](#14-understanding-test-results)
15. [Latest Recorded Results](#15-latest-recorded-results)
16. [Troubleshooting](#16-troubleshooting)
17. [Security Considerations](#17-security-considerations)
18. [Limitations and Future Improvements](#18-limitations-and-future-improvements)

---

## 1. Project Overview

Network segmentation divides a network into smaller security zones and controls communication between them.

However, configuring firewall rules alone is not enough. Administrators must also verify that the rules actually behave as expected.

SegmentLab addresses this problem through automated network policy validation.

The platform:

- Separates a virtual enterprise network into multiple security zones.
- Uses VLANs and pfSense to control communication between zones.
- Applies a default-deny firewall policy with specific exceptions.
- Uses OpenVPN for restricted remote administrative access.
- Executes automated connectivity tests using Python.
- Compares actual network behavior with expected policy behavior.
- Stores test history and individual results in SQLite.
- Displays results through a Flask-based web dashboard.
- Supports historical reports and CSV export.

## 2. Objectives

The main objectives are:

- Design a virtual enterprise network with Student, Server, Management, DMZ, Outside, and VPN zones.
- Implement VLAN-based network separation.
- Route inter-zone communication through pfSense.
- Apply least-privilege firewall rules using a default-deny approach.
- Configure restricted remote access through OpenVPN.
- Automate firewall policy validation.
- Classify test results as PASS, FAIL, or SKIP.
- Store test execution history using SQLite.
- Provide a web dashboard for monitoring, analysis, and reporting.

## 3. System Architecture

SegmentLab consists of two major parts.

### A. Network Infrastructure

The virtual network provides the environment in which segmentation policies are enforced.

Components:

- **pfSense:** Firewall and router responsible for enforcing network access policies.
- **Debian VLAN Switch:** Linux bridge configured with VLAN filtering to provide VLAN-aware switching.
- **VLAN 10 – Student:** Student-zone client network.
- **VLAN 30 – Server:** Internal server network.
- **VLAN 99 – Management:** Administrative network containing Kali Linux.
- **DMZ:** Separate network hosting an Nginx web server.
- **Outside Network:** Simulated external network.
- **OpenVPN:** Remote-access tunnel with restricted Management network access.

### B. Automated Validation Platform

The Python application validates the configured network policies.

Its workflow is:

1. Load configured policy test cases.
2. Identify the source zone and destination.
3. Execute the appropriate network probe.
4. Observe the connection result.
5. Compare the observation with the expected behavior.
6. Assign PASS, FAIL, or SKIP.
7. Store the results in SQLite.
8. Display the information through the Flask dashboard.

## 4. Network Topology

The project uses Oracle VirtualBox to create an isolated virtual enterprise network.

The topology includes:

| Virtual Machine / Component | Responsibility |
|---|---|
| Kali Linux | Management host and test controller |
| Seed Observer | Student-zone client |
| Metasploitable2 | Internal server with testable services |
| dmz-web | Debian server running Nginx |
| Seed Target | Outside host and OpenVPN client |
| pfSense | Firewall, router, DMZ gateway, and VPN server |
| Debian Switch | VLAN-aware Linux bridge |

### VLAN Switching

The Debian switch uses a Linux bridge with VLAN filtering enabled.

| VirtualBox Adapter | Linux Interface | Purpose |
|---|---|---|
| Adapter 1 | enp0s3 | Trunk to pfSense |
| Adapter 2 | enp0s8 | Student access port |
| Adapter 3 | enp0s9 | Server access port |
| Adapter 4 | enp0s10 | Management access port |

The trunk carries VLANs 10, 30, and 99 using IEEE 802.1Q tagging.

The access ports connect individual virtual machines to their assigned VLANs.

### pfSense Interfaces

| Interface | Network | Address |
|---|---|---|
| WAN | wan-sim | DHCP |
| STUDENT | VLAN 10 | 10.10.10.1/24 |
| SERVER | VLAN 30 | 10.10.30.1/24 |
| MGMT | VLAN 99 | 10.10.99.1/24 |
| DMZ | Dedicated interface | 172.16.50.1/24 |

## 5. IP Addressing Plan

The following addressing plan is based on the documented lab configuration.

| Zone | VLAN | Subnet | Gateway | Example Host |
|---|---:|---|---|---|
| Student | 10 | 10.10.10.0/24 | 10.10.10.1 | 10.10.10.10 |
| Server | 30 | 10.10.30.0/24 | 10.10.30.1 | 10.10.30.10 |
| Management | 99 | 10.10.99.0/24 | 10.10.99.1 | 10.10.99.10 |
| DMZ | — | 172.16.50.0/24 | 172.16.50.1 | 172.16.50.10 |
| Outside | — | 192.168.100.0/24 | WAN gateway | 192.168.100.7 |
| VPN | — | 10.8.0.0/24 | VPN endpoint | 10.8.0.2 |

**Important:** These are the documented lab addresses. If you rebuild the virtual environment, verify the actual interface addresses and update the application configuration accordingly.

## 6. Technologies Used

| Technology | Purpose |
|---|---|
| Oracle VirtualBox | Virtual laboratory environment |
| pfSense | Firewall and routing |
| IEEE 802.1Q | VLAN tagging |
| Debian Linux Bridge | VLAN-aware switching |
| OpenVPN | Remote administrative access |
| Python 3 | Automated validation engine |
| Flask | Web dashboard |
| SQLite | Test result storage |
| Matplotlib | Dashboard charts |
| Netcat | Connectivity probing |

## 7. Project Structure

The main application files are organized as follows:

```text
segmentlab-engine/
│
├── dashboard.py
├── fullrun.py
├── engine.py
├── policy.py
├── policy.csv
├── db.py
├── probe.py
├── probe_nc.py
├── probe_batch.py
├── runner.py
├── targets.py
├── vpn_guard.py
│
├── probes/
│
├── static/
│   └── charts/
│
└── results/
```

### Main Files

| File | Responsibility |
|---|---|
| dashboard.py | Flask dashboard, charts, reports, and export |
| fullrun.py | Full validation execution entry point |
| engine.py | Core validation engine |
| policy.py | Policy processing |
| policy.csv | Test cases and expected policy behavior |
| db.py | SQLite database operations |
| probe.py | Network probing |
| probe_nc.py | Netcat-based probing |
| probe_batch.py | Batch probe support |
| runner.py | Test execution support |
| targets.py | Target configuration |
| vpn_guard.py | VPN-related validation support |
| probes/ | Probe-related modules |
| static/ | Dashboard static resources |
| results/ | Project result artifacts |

The SQLite database maintains execution history and individual test results.

## 8. Prerequisites

Before building the project, prepare:

### Hardware

- A computer capable of running multiple virtual machines.
- Sufficient RAM and storage for the virtual lab.
- VirtualBox-compatible virtualization support.

### Software

- Oracle VirtualBox.
- Kali Linux.
- pfSense.
- Debian Linux for the VLAN switch and DMZ server.
- Seed Observer and Seed Target virtual machines.
- Metasploitable2.
- Python 3.
- OpenVPN client.
- Netcat.

**Safety requirement:** Keep intentionally vulnerable machines such as Metasploitable2 inside isolated VirtualBox networks. Do not connect them directly to a public or untrusted network.

## 9. Building the Virtual Lab

The following is the recommended build sequence.

### Step 1: Create the Virtual Machines

Create the virtual machines listed in the topology section.

Assign the required network adapters to each machine.

### Step 2: Configure VirtualBox Networks

Create the required virtual networks:

- `wan-sim` – Simulated Outside/WAN network.
- `trunk` – VLAN trunk between the Debian switch and pfSense.
- `vlan10` – Student access network.
- `vlan30` – Server access network.
- `vlan99` – Management access network.
- `dmz` – Dedicated DMZ network.

Use the same network names consistently across the virtual machines.

### Step 3: Configure the Debian VLAN Switch

Configure a Linux bridge with VLAN filtering enabled.

Assign the trunk and access ports according to the VLAN switching table.

Ensure that VLANs 10, 30, and 99 are carried through the trunk.

Configure the switch initialization to persist after reboot.

### Step 4: Configure pfSense

Install pfSense and configure:

- WAN interface.
- VLAN 10 – STUDENT.
- VLAN 30 – SERVER.
- VLAN 99 – MGMT.
- Dedicated DMZ interface.
- Default-deny firewall policy.
- Explicit allow rules for approved communication.

Rules must be configured on the correct incoming interface. Place specific allow rules before the final logged block rule.

### Step 5: Configure the DMZ

Install Debian on the DMZ virtual machine.

Install and start Nginx.

Assign the documented DMZ address:

```text
172.16.50.10/24
```

Verify the web server locally before testing firewall access.

### Step 6: Configure OpenVPN

Configure OpenVPN remote access through pfSense.

The documented VPN configuration uses:

```text
Transport: UDP
Port: 1194
Tunnel Network: 10.8.0.0/24
Permitted Internal Network: 10.10.99.0/24
```

Configure the VPN firewall rules to restrict remote access to the Management network.

Use your own certificates and client configuration when rebuilding the lab. Never publish private keys or VPN client profiles.

### Step 7: Verify Network Connectivity

Before running automated tests:

- Confirm that all required VMs are running.
- Verify that each machine has the correct network address.
- Confirm that the VLAN switch is forwarding the required VLANs.
- Verify pfSense interface status and firewall rules.
- Confirm that the DMZ web service is running.
- Verify the VPN tunnel when VPN testing is required.

## 10. Installing the Python Environment

Clone or copy the project repository to your Kali Linux machine.

Open a terminal inside the project directory:

```bash
cd segmentlab-engine
```

Create a Python virtual environment:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Install the documented application libraries:

```bash
python -m pip install Flask matplotlib
```

The project also uses Python standard-library components such as SQLite, CSV processing, and subprocess execution.

Netcat must be available on the system for the Netcat-based probe:

```bash
sudo apt install netcat-openbsd
```

**Note:** Confirm the imports and external commands used by your checked-out source code before treating this as a complete dependency list. A pinned `requirements.txt` should be generated after the project's dependencies have been verified.

## 11. Configuration

Before executing tests, review the following files:

### policy.csv

Contains the configured validation test cases and their expected network behavior.

Each test should describe the relevant source zone, destination, protocol, port, and expected result.

### targets.py

Contains target-related configuration used by the validation workflow.

Update the target addresses to match the virtual machines in your own environment.

### vpn_guard.py

Contains VPN-related validation support.

VPN tests should only be interpreted as valid when the required VPN connection and routes are available.

**Important:** Do not assume that editing `policy.csv` automatically changes pfSense firewall rules. The CSV defines the expected test policy; pfSense remains responsible for enforcing network traffic rules.

## 12. Running SegmentLab

Start the virtual machines in the following order:

1. Debian VLAN Switch.
2. pfSense.
3. Required endpoint and server virtual machines.
4. Seed Target and VPN client when needed.

### A. Run the Full Validation Workflow

From the project directory:

```bash
python3 fullrun.py
```

This starts the full configured test workflow.

Depending on the environment and probe permissions, some operations may require elevated privileges. Review the source code and configuration before changing execution permissions.

### B. Start the Dashboard

In a separate terminal:

```bash
python3 -m py_compile dashboard.py
```

If compilation completes without an error, start the dashboard:

```bash
python3 dashboard.py
```

Open the following address in the Kali browser:

```text
http://127.0.0.1:5000
```

The dashboard uses the local Flask application and its configured database.

Press `CTRL + C` in the terminal to stop the dashboard.

## 13. Dashboard Features

The Flask dashboard provides a centralized view of validation activity.

### Main Dashboard

Displays:

- Total number of tests.
- PASS count.
- FAIL count.
- Compliance percentage.
- Distribution of tests by source zone.
- Distribution of test verdicts.
- Recent execution history.

### Run History

The history page displays previously recorded executions.

Users can review earlier runs without executing the tests again.

### Detailed Run Report

The individual run page displays test-level information, including:

- Test ID.
- Source zone.
- Destination.
- Protocol.
- Port.
- Expected behavior.
- Observed behavior.
- Verdict.
- Additional notes.

### CSV Export

The export feature allows users to download a selected execution report as a CSV file.

### Run All Tests

The dashboard provides a control for starting the full validation workflow and a status endpoint for monitoring execution.

## 14. Understanding Test Results

SegmentLab classifies test outcomes into three categories.

| Verdict | Meaning |
|---|---|
| PASS | Observed network behavior matches the expected policy |
| FAIL | Observed behavior conflicts with the expected policy |
| SKIP | The test could not be completed or evaluated reliably |

### Example

Suppose the policy says:

```text
Source: Student
Destination: Management
Protocol: TCP
Port: 22
Expected: DENY
```

If the connection is successfully blocked, the test should receive:

```text
Verdict: PASS
```

This is because the observed behavior matches the expected security policy.

A PASS does not necessarily mean that a connection was successfully established. It means that the observed behavior matched the expected result.

**Important:** A timeout alone does not prove that a firewall blocked traffic. The destination host might be offline, the service might be stopped, or a route might be missing. Verify the target and service state before interpreting a result.

## 15. Latest Recorded Results

According to the final project report, the latest recorded execution was Run #7.

| Metric | Result |
|---|---:|
| Run ID | 7 |
| Total Tests | 35 |
| PASS | 35 |
| FAIL | 0 |
| SKIP | 0 |
| Compliance | 100.0% |

### Test Distribution by Source Zone

| Source Zone | Tests |
|---|---:|
| Student | 12 |
| Outside | 6 |
| DMZ | 5 |
| VPN | 5 |
| Management | 4 |
| Server | 3 |
| **Total** | **35** |

### Compliance Calculation

The dashboard uses:

```text
Compliance (%) = PASS / (PASS + FAIL) × 100
```

SKIP results are excluded from the calculation.

The recorded 100% compliance means that all 35 tests in Run #7 matched their expected outcomes. It does not prove that every possible network path is secure.

## 16. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| pfSense web interface unavailable | Incorrect interface or VM network | Check pfSense interfaces and network adapters |
| VLAN traffic not reaching pfSense | Switch VM or trunk configuration issue | Check bridge VLAN membership |
| Allowed connection times out | Firewall rule order or stopped service | Check firewall logs and target service |
| DMZ HTTP test fails | Nginx not running | Verify Nginx on the DMZ host |
| DNS test fails | Missing UDP rule | Check TCP and UDP DNS policy |
| VPN connection fails | Certificate, time, or client compatibility issue | Verify certificates and OpenVPN configuration |
| Dashboard does not start | Missing Python dependency or configuration issue | Check the Python error output |
| Database history unavailable | Database path or initialization issue | Check db.py and the database file |

## 17. Security Considerations

- Keep vulnerable test machines isolated from public networks.
- Use private virtual networks for internal lab communication.
- Apply default-deny firewall rules.
- Allow only required communication between zones.
- Protect administrative credentials.
- Never commit passwords, private keys, certificates, VPN profiles, or sensitive configuration backups.
- Take VM snapshots before major firewall, VLAN, or VPN changes.
- Do not expose the Flask development server to untrusted networks.
- Verify that all test targets are part of your authorized lab.

## 18. Limitations and Future Improvements

### Current Limitations

- The platform validates configured test cases rather than every possible network path.
- Probe results can be affected by host availability, routing, and service state.
- The latest 100% compliance result applies only to Run #7.
- The Flask development server is intended for laboratory demonstration, not production deployment.
- A complete independent security assessment has not been performed.
- Completion of the full fault-injection experiment campaign is not claimed.

### Future Improvements

- Add more configurable network probes.
- Expand automated policy test coverage.
- Add more detailed error diagnostics.
- Improve database schema documentation and ER diagrams.
- Add additional historical comparison features.
- Complete controlled fault-injection experiments.
- Complete remaining network hardening tasks.
- Add a verified dependency lock or requirements file.
- Improve installation automation.

---

## Project Status

SegmentLab demonstrates an integrated virtual network segmentation and policy validation environment.

The documented implementation includes:

- VLAN-based network segmentation.
- pfSense firewall enforcement.
- Dedicated DMZ web service.
- Restricted OpenVPN remote access.
- Python-based automated validation.
- SQLite execution history.
- Flask dashboard and reporting.
- CSV export.

The latest documented run contains 35 PASS, 0 FAIL, and 0 SKIP results.

---

## References

- [Oracle VirtualBox Documentation](https://www.virtualbox.org/manual/)
- [pfSense Documentation](https://docs.netgate.com/pfsense/en/latest/)
- [Python Documentation](https://docs.python.org/3/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [OpenVPN Documentation](https://openvpn.net/community-resources/)

---

**Project:** SegmentLab – Network Segmentation Validation Platform  
**Course:** Network and Internet Security  
**Project Type:** Virtual Network Security and Automated Validation  
