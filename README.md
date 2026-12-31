# Day 5 – Network Testing Practical

## Objective
To understand network connectivity testing, troubleshoot internet connectivity, and compare network routes using Windows command-line tools.

## Tasks Completed

### Task 1 – Ping Ladder
Used the `ping` command to test:
- Loopback address (`127.0.0.1`)
- Laptop IP address (`192.168.1.5`)
- Default gateway (`192.168.1.1`)
- Internet connectivity (`example.com`)
- Reserved documentation IP (`192.0.2.1`)

**File:** `pharmacy_ping_ladder.txt`

### Task 2 – Hotspot Fault Log
Connected the laptop to an iPhone hotspot and tested gateway connectivity, internet access, and DNS resolution with mobile data OFF and ON.

The internet remained partially reachable with mobile data OFF. After mobile data was turned ON, all four ping packets succeeded.

**File:** `pharmacy_fault_log.txt`

### Task 3 – Network Path Comparison
Used `tracert -4 -d example.com` to compare the network routes.

- Home Wi-Fi gateway: `192.168.1.1`
- iPhone hotspot gateway: `172.20.10.1`

Both routes successfully reached the destination.

**File:** `pharmacy_path_compare.txt`

## Files Included
1. `pharmacy_ping_ladder.txt`
2. `pharmacy_fault_log.txt`
3. `pharmacy_path_compare.txt`

## Learning Outcome
Learned how to use `ping`, `nslookup`, and `tracert` to test connectivity, examine DNS resolution, troubleshoot network issues, and compare network paths.
