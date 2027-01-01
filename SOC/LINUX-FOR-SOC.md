# Linux Commands for SOC Analysts

## Navigation and files

```bash
pwd
ls -lah
cd /var/log
find /var/log -type f
file suspicious-file
stat suspicious-file
```

## Read and search logs

```bash
less /var/log/auth.log
tail -n 100 /var/log/auth.log
tail -f /var/log/auth.log
grep -i "failed" /var/log/auth.log
journalctl -p warning --since "1 hour ago"
journalctl -u ssh --since today
```

Log paths vary by distribution. Some systems use `/var/log/secure` instead of `/var/log/auth.log`; systemd services may log to the journal.

## Users, permissions, and processes

```bash
who
w
id
last
lastb
ps aux
pgrep -a ssh
top
systemctl --type=service --state=running
sudo -l
ls -l /path/to/file
```

Use privilege-related commands only on systems you administer and do not change access controls without authorization.

## Network checks

```bash
ip addr
ip route
ss -tulpen
ss -ant
getent hosts example.com
resolvectl status
curl -I https://example.com
```

## Hashing and file integrity

```bash
sha256sum file
md5sum file
file file
```

Use SHA-256 for integrity comparison where supported. A hash by itself does not tell you whether a file is malicious; compare it with trusted context and reputable intelligence.

## Package and system information

```bash
cat /etc/os-release
uname -a
df -h
free -h
uptime
sudo apt update
sudo apt list --upgradable
```

## SOC practice questions

- Which log contains SSH authentication attempts on this distribution?
- What is the difference between `ss -tulpen` and `ss -ant`?
- How would you identify the process listening on a port?
- How would you establish whether a login succeeded?
- Why should you preserve timestamps and original log files?
- Why is a suspicious filename alone insufficient to classify malware?
