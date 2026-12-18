
# Linux Log Monitoring

## 1. Explore the Log Directory

```bash
ls -lah /var/log
```

The `/var/log` directory contains system and application-related logs.

### Important log files observed

| File or directory | Purpose |
|---|---|
| auth.log | Authentication events |
| kern.log | Kernel messages |
| dmesg | Kernel and hardware messages |
| dpkg.log | Package management activity |
| journal/ | Systemd journal storage |

## 2. Inspect Recent Journal Entries

```bash
journalctl -n 20 --no-pager
```

Displays the latest 20 journal entries.

## 3. Monitor Journal Entries Live

```bash
sudo journalctl -f
```

Displays new journal messages as they arrive.

Press `Ctrl + C` to stop.

## 4. Troubleshoot a Service

```bash
systemctl status cron --no-pager
```

Inspect recent service logs:

```bash
journalctl -u cron -n 20 --no-pager
```

## 5. Lab Observations

During my practical exercise:

- Cron service startup messages were visible.
- WSL Pro service warnings appeared.
- A failed sudo authentication attempt was recorded.
- A subsequent successful sudo session was also recorded.

The WSL Pro warning referred to a missing Windows Agent address file. It did not mean that the Cron service had failed.

## 6. Production Support Connection

When an application fails:

1. Locate its log file.
2. Inspect the latest log messages.
3. Search for ERROR and WARN.
4. Correlate the error with service and system logs.
5. Document findings for troubleshooting and RCA.
