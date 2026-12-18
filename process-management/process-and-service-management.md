
# Process and Service Management

## 1. Process Inspection

### Command: ps -ef

Displays detailed information about running processes.

```bash
ps -ef
```

### Command: top

Displays live process and system resource information.

```bash
top
```

Press `q` to exit.

### Important observations from my Ubuntu lab

- Total tasks: 25
- Running tasks: 1
- CPU idle: 100%
- Total memory: approximately 3565.7 MiB
- Used memory: approximately 433.6 MiB
- Swap used: 0 MiB

These values are observations from one lab session, not fixed system values.

## 2. Process Identification

A PID is a Process Identifier.

Example:

```bash
ps -ef | head -15
```

This displays the first 15 lines of the process list.

## 3. Service Management

### Check service status

```bash
systemctl status cron --no-pager
```

### My lab observation

- Service: cron
- Loaded: loaded
- Enabled: enabled
- Active: active (running)
- Main PID: 114

### Difference between enabled and active

- Enabled: configured to start automatically at boot.
- Active: currently running.

## 4. Important Commands

| Command | Purpose |
|---|---|
| `ps -ef` | Display processes |
| `top` | Monitor processes and resources |
| `pgrep -a cron` | Find matching processes |
| `kill PID` | Request process termination |
| `systemctl status cron` | Inspect service status |
| `systemctl restart cron` | Restart a service |

## 5. Middleware Interview Connection

When a Tomcat application is not responding:

1. Check whether its process exists.
2. Inspect CPU and memory usage.
3. Check the service status.
4. Inspect application logs.
5. Check whether the application port is listening.
