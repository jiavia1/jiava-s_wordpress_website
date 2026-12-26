Issue: Disk Full

1.Symptom
Server disk usage reached 100%.

2.Investigation

df -h — check which partition is full.

du -sh /var/log — check which directory is large.

find / -size +100M — find large files.

3.Root Cause
Log files were not rotated and filled up /var/log.

4.Resolution

truncate -s 0 /var/log/nginx/access.log — truncate the large log file.

df -h — confirm disk usage is reduced.

5.Lesson Learned
Use logrotate and disk monitoring to prevent disk full.
