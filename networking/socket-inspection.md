
# Linux Network Socket Inspection

## 1. Inspect Listening Sockets

```bash
ss -tuln
```

### Options

- `-t`: TCP sockets
- `-u`: UDP sockets
- `-l`: Listening sockets
- `-n`: Numeric addresses and ports

## 2. Check a Specific Application Port

Example: Tomcat default port 8080.

```bash
ss -tuln | grep ':8080'
```

This checks whether a matching listening socket is displayed.

## 3. Lab Observation

My Ubuntu lab displayed:

- DNS-related sockets on port 53.
- Chrony-related sockets on port 323.
- TCP sockets in LISTEN state.

No port 8080 was visible in the displayed output.

## 4. Middleware Troubleshooting

If a Tomcat application is expected to listen on port 8080:

1. Check the Tomcat process.
2. Check the Tomcat service.
3. Check whether port 8080 is listening.
4. Inspect the application logs.
5. Test HTTP connectivity.

Example:

```bash
curl -I http://localhost:8080
```

A failed connection requires further investigation; it does not alone identify the root cause.
