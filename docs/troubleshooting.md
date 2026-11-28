
# Troubleshooting

## Test 1: Nginx Service Failure

### Problem
The Nginx web server became unavailable.

### Simulation
The Docker container was intentionally stopped.

```bash
sudo docker compose stop nginx
```

### Detection
Uptime Kuma detected that the HTTP endpoint was unavailable.

### Investigation

```bash
sudo docker ps -a
sudo docker compose logs --tail=30 nginx
```

### Recovery

```bash
sudo docker compose start nginx
```

### Verification

```bash
curl -I http://192.168.56.101:8080
```

Expected result: HTTP 200 OK.

### Result
The Nginx service was successfully restored.
