# Canary_File_Monitoring_System

A lightweight cybersecurity tool designed to detect insider threats and unauthorized file access within an organization.
It uses a layered monitoring architecture across three Python scripts: `agent_monitor_backup.py`, `agent_monitor.py`, and `canary_file_monitoring.py`. The system creates and tracks decoy files (`file1.txt`, `file2.zip`, `file3.csv`) embedded with trap links to lure potential intruders. It monitors these files for access, modification, deletion/movement, and link clicks, sending real-time email alerts while logging all activity to a centralized web dashboard.
___________________________________________________________________

<img width="2496" height="1662" alt="Gemini_Generated_Image_70d0184f85041388" src="https://github.com/user-attachments/assets/be4387b4-8211-403b-9c2f-16bca21deb30" />

___________________________________________________________________

## Key Features
- **Layered Agent Integrity:** `agent_monitor_backup.py` monitors `agent_monitor.py`, and `agent_monitor.py` verifies both `canary_file_monitoring.py` and the decoy files.
- **Event Detection:** Tracks file access, modifications, deletions/moves, and HTTP requests from trap link clicks.
- **Real-Time Alerts:** Instant email notifications for suspicious file events or missing monitoring scripts.
- **Centralized Dashboard:** Aggregates logs from all three monitoring scripts for live visibility.

## Platform Compatibility
- **Windows 10:** 2025 version Supported
- **Linux:** 2025&26 Linux Versions Supported

## Work Flow
![flow_diagram](https://github.com/user-attachments/assets/d7101d54-9ade-4414-90ba-b9a3507954db)

## Dashboard
<img width="1898" height="761" alt="Screenshot 2025-08-31 214420" src="https://github.com/user-attachments/assets/cfaecf47-c318-4f0c-a0c5-3ce74bb7edda" />


## Email Alerts
<img width="879" height="610" alt="Screenshot 2025-08-31 215144" src="https://github.com/user-attachments/assets/343c9fa7-6a3f-4393-b919-82452f207b8c" />

## System Performance Note
- **High RAM Usage:** This tool runs multiple monitoring scripts concurrently (`canary_file_monitoring.py`, `agent_monitor.py`, and `agent_monitor_backup.py`) alongside continuous file-system tracking and log aggregation. As a result, it can consume a significant amount of RAM during active monitoring. It is recommended to run this on a system with sufficient memory overhead.

## Code Availability
- The core implementation files and decoy templates are intentionally not published in this repository to prevent misuse.
