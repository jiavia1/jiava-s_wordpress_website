Linux Disk Space Troubleshooting

1. Problem Description

Describe the disk space issue.

2. Environment

* OS: Rocky Linux 9
* Filesystem: XFS
* Disk: /dev/sda

3. Symptoms

* Disk usage reaches 100%.
* Applications may fail to write files.
* Services may become unavailable.

4. Troubleshooting Procedure

Step 1: Check Disk Usage

df -h

Purpose: Check filesystem utilization.

Step 2: Identify Large Directories

du -sh /*

Purpose: Identify directories consuming significant disk space.

Step 3: Check Large Files

find /var -type f -size +100M

Purpose: Locate large files under /var.

5. Root Cause

To be determined based on troubleshooting results.

6. Solution

Document the corrective actions.

7. Verification

Verify that disk utilization has returned to a reasonable level.

8. Prevention

* Configure log rotation.
* Monitor disk utilization.
* Establish disk space alerts.
