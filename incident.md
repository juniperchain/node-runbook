# Missed blocks triage

1. Process alive? `systemctl status node`
2. Disk full? `df -h`
3. Clock drift? `timedatectl`
4. Zero peers? check sentries first
5. Panic? roll back the binary

Post the timeline to the channel within the hour.
