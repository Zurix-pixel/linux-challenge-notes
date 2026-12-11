# Linux Web Server Configuration – Nginx & Go Application

**Category:** Linux System Administration  
**Topics:** Nginx, DNS, Firewall, Go Application, Reverse Proxy, Systemd  
**Environment:** RHEL / CentOS / Rocky Linux / AlmaLinux

---

## Table of Contents

- Part 1: Install Nginx
- Part 2: DNS Configuration
- Part 3: Install & Configure Firewalld
- Part 4: Run Go Application
- Part 5: Nginx Configuration
- Part 6: Enable Nginx Service
- Part 7: Final Verification

---

<details>
<summary><b>Part 1: Install Nginx</b></summary>

### 1. Install Nginx Package

**Command:**

```bash
yum install -y nginx
```

**Purpose:**

Install Nginx Web Server on Linux.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `yum` | Package management tool |
| `install` | Install a package |
| `-y` | Automatically answer yes to confirmation |
| `nginx` | Nginx package name |

**What is Nginx?**

Nginx is a web server that can also work as a reverse proxy, load balancer, and HTTP cache.

**Verify Installation:**

```bash
nginx -v
```

Displays the installed Nginx version.

</details>

---

<details>
<summary><b>Part 2: DNS Configuration</b></summary>

### 2. Edit DNS Configuration

**Command:**

```bash
vi /etc/resolv.conf
```

**Purpose:**

Open the DNS resolver configuration file.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `vi` | Text editor |
| `/etc/resolv.conf` | DNS resolver configuration file |

**Add DNS Servers:**

```text
nameserver 8.8.4.4
nameserver 8.8.8.8
```

**DNS Server Explanation:**

| IP Address | Description |
|---|---|
| `8.8.4.4` | Google Public DNS |
| `8.8.8.8` | Google Public DNS |

**What is DNS?**

DNS (Domain Name System) translates domain names into IP addresses.

**Verify DNS Configuration:**

```bash
cat /etc/resolv.conf
```

**Important:**

On some Linux systems, `/etc/resolv.conf` is managed automatically by NetworkManager or another DNS service. Manual changes may be overwritten.

For permanent DNS configuration, configure the system's network management settings.

</details>

---

<details>
<summary><b>Part 3: Install & Configure Firewalld</b></summary>

### 3. Install Firewalld

**Command:**

```bash
yum install -y firewalld
```

**Purpose:**

Install Firewalld, a Linux firewall management service.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `yum` | Package manager |
| `install` | Install package |
| `-y` | Automatically confirm installation |
| `firewalld` | Firewall package |

### 4. Enable and Start Firewalld

**Command:**

```bash
systemctl enable --now firewalld
```

**Purpose:**

Enable Firewalld to start automatically at boot and start it immediately.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `systemctl` | Manage systemd services |
| `enable` | Enable service at system boot |
| `--now` | Start service immediately |
| `firewalld` | Target service |

**Difference:**

- `enable` = Start automatically after reboot.
- `start` = Start service now.
- `--now` = Enable and start together.

### 5. Allow HTTP Port 80

**Command:**

```bash
firewall-cmd --add-port=80/tcp --permanent
```

**Purpose:**

Permanently allow incoming TCP connections on port 80.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `firewall-cmd` | Firewalld command-line tool |
| `--add-port` | Add a firewall port rule |
| `80` | HTTP port |
| `/tcp` | TCP protocol |
| `--permanent` | Save rule permanently |

### 6. Allow Go Application Port 8081

**Command:**

```bash
firewall-cmd --add-port=8081/tcp --permanent
```

**Purpose:**

Allow TCP connections on port 8081.

**Explanation:**

Port 8081 is used by the Go application in this configuration.

**Note:** If Nginx is the only public entry point, port 8081 generally does not need to be exposed publicly. It can remain accessible only through localhost.

### 7. Allow SSH Port 22

**Command:**

```bash
firewall-cmd --add-port=22/tcp --permanent
```

**Purpose:**

Allow incoming SSH connections on TCP port 22.

**Explanation:**

SSH is used for remote Linux server administration.

**Important:** Check the existing SSH firewall rule before changing firewall settings. Avoid locking yourself out of the server.

### 8. Reload Firewall Rules

**Command:**

```bash
firewall-cmd --reload
```

**Purpose:**

Apply permanently configured firewall rules to the active firewall configuration.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `firewall-cmd` | Firewall management tool |
| `--reload` | Reload firewall configuration |

### 9. Check Firewall Configuration

**Command:**

```bash
firewall-cmd --list-all
```

**Purpose:**

Display the active firewall zone configuration, including allowed services, ports and other settings.

**Useful Options:**

| Option | Explanation |
|---|---|
| `--list-all` | Display complete zone configuration |
| `--list-ports` | Display allowed ports |
| `--list-services` | Display allowed services |
| `--get-active-zones` | Display active firewall zones |

</details>

---

<details>
<summary><b>Part 4: Run Go Application</b></summary>

### 10. Navigate to Go Application Directory

**Command:**

```bash
cd go-app/
```

**Purpose:**

Change the current working directory to `go-app`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `cd` | Change directory |
| `go-app/` | Target directory |

### 11. Run Go Application in Background

**Command:**

```bash
nohup go run main.go &
```

**Purpose:**

Run the Go application in the background and keep it running after the terminal session closes.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `nohup` | Ignore the hangup signal |
| `go` | Go programming language command |
| `run` | Compile and execute Go source code |
| `main.go` | Go application entry-point file |
| `&` | Run the process in the background |

**Important Options:**

- `nohup` = Keep the process running after terminal logout.
- `&` = Execute command in the background.

**Default Output:**

`nohup` normally writes output to `nohup.out` if output is not redirected.

**Alternative:**

```bash
nohup go run main.go > app.log 2>&1 &
```

Explanation:

| Component | Explanation |
|---|---|
| `>` | Redirect standard output |
| `app.log` | Output log file |
| `2>&1` | Redirect standard error to standard output |
| `&` | Run in background |

### 12. Check Background Jobs

**Command:**

```bash
jobs
```

**Purpose:**

Display background and suspended jobs in the current shell.

**Important:**

`jobs` only shows jobs belonging to the current shell. It is not a general system-wide process monitoring command.

**Other Useful Commands:**

```bash
ps aux | grep main.go
```

Search for the Go application process.

```bash
ss -lntp
```

Display listening TCP ports and associated processes.

**Production Note:**

For a production server, running Go applications through a dedicated systemd service is generally more reliable than using `nohup`.

</details>

---

<details>
<summary><b>Part 5: Nginx Configuration</b></summary>

### 13. Check Nginx Service File

**Original Command:**

```bash
cat /usr/lib/system/system/nginx.service
```

**Correction:**

The usual systemd service path is:

```bash
cat /usr/lib/systemd/system/nginx.service
```

Alternatively:

```bash
systemctl cat nginx
```

**Purpose:**

Display the Nginx systemd service configuration.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `cat` | Display file contents |
| `/usr/lib/systemd/system/` | Common systemd unit file directory |
| `nginx.service` | Nginx service unit |

### 14. Test Nginx Configuration

**Command:**

```bash
nginx -t
```

**Purpose:**

Test Nginx configuration files for syntax errors.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `nginx` | Nginx command |
| `-t` | Test configuration |

**Expected Output:**

```text
syntax is ok
test is successful
```

**Important:**

Always test the Nginx configuration before reloading or restarting the service.

### 15. Edit Nginx Configuration

**Command:**

```bash
vi /etc/nginx/nginx.conf
```

**Purpose:**

Open the main Nginx configuration file.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `vi` | Text editor |
| `/etc/nginx/nginx.conf` | Main Nginx configuration file |

### 16. Configure Reverse Proxy

Inside the appropriate `server` block, configure:

```nginx
location / {
    proxy_pass http://localhost:8081;
}
```

**Purpose:**

Forward incoming HTTP requests from Nginx to the Go application running on port 8081.

**Command / Directive Breakdown:**

| Directive | Explanation |
|---|---|
| `location /` | Match requests under the root URL path |
| `proxy_pass` | Forward requests to another server |
| `http://` | HTTP protocol |
| `localhost` | Local machine |
| `8081` | Go application port |
| `{ }` | Configuration block |

**How Reverse Proxy Works:**

```text
Client / Browser
       |
       v
   Port 80
       |
       v
     Nginx
       |
       v
   Port 8081
       |
       v
  Go Application
    main.go
```

**Example:**

When a user accesses:

```text
http://SERVER_IP/
```

Nginx receives the request on port 80 and forwards it to:

```text
http://localhost:8081
```

**Important:**

The `location` block must be placed inside the appropriate `server { }` block. Do not paste it outside the server configuration.

</details>

---

<details>
<summary><b>Part 6: Enable Nginx Service</b></summary>

### 17. Enable and Start Nginx

**Command:**

```bash
systemctl enable --now nginx
```

**Purpose:**

Enable Nginx to start automatically at boot and start the service immediately.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `systemctl` | Manage systemd services |
| `enable` | Enable automatic startup |
| `--now` | Start immediately |
| `nginx` | Target service |

### 18. Check Nginx Status

**Command:**

```bash
systemctl status nginx
```

**Purpose:**

Check whether Nginx is running correctly.

**Expected Status:**

```text
Active: active (running)
```

### 19. Reload Nginx After Configuration Changes

**Commands:**

```bash
nginx -t

systemctl reload nginx
```

**Purpose:**

First validate the configuration, then reload Nginx to apply changes without a full service restart.

</details>

---

<details>
<summary><b>Part 7: Final Verification</b></summary>

### 20. Verify DNS

```bash
cat /etc/resolv.conf
```

### 21. Verify Firewall

```bash
firewall-cmd --list-all
```

### 22. Verify Nginx

```bash
systemctl status nginx
```

### 23. Verify Go Application Port

```bash
ss -lntp | grep 8081
```

### 24. Verify Nginx Port

```bash
ss -lntp | grep ':80'
```

### 25. Test Web Server Locally

```bash
curl http://localhost/
```

### 26. Test Go Application Directly

```bash
curl http://localhost:8081/
```

**Purpose:**

Check whether the Go application responds directly and whether Nginx successfully forwards requests to it.

</details>

---

## Part 8: Complete Command Summary

| Command | Purpose |
|---|---|
| `yum install -y nginx` | Install Nginx |
| `vi /etc/resolv.conf` | Edit DNS settings |
| `yum install -y firewalld` | Install Firewall |
| `systemctl enable --now firewalld` | Enable and start Firewall |
| `firewall-cmd --add-port` | Add firewall port |
| `firewall-cmd --reload` | Apply permanent firewall rules |
| `firewall-cmd --list-all` | Display firewall settings |
| `cd go-app/` | Change directory |
| `nohup go run main.go &` | Run Go application in background |
| `jobs` | Check shell background jobs |
| `nginx -t` | Test Nginx configuration |
| `vi /etc/nginx/nginx.conf` | Edit Nginx configuration |
| `systemctl enable --now nginx` | Enable and start Nginx |
| `systemctl status nginx` | Check service status |
| `curl` | Test HTTP response |
| `ss -lntp` | Check listening TCP ports |

---

## Part 9: Important Option Cheat Sheet

| Option | Meaning |
|---|---|
| `-y` | Automatically answer yes |
| `--now` | Start immediately when enabling |
| `--permanent` | Save firewall rule permanently |
| `--add-port` | Add a firewall port |
| `--reload` | Reload firewall configuration |
| `-t` | Test Nginx configuration |
| `-v` | Display version (in `nginx -v`) |
| `&` | Run command in background |
| `>` | Redirect standard output |
| `2>&1` | Redirect standard error to standard output |

---

## Part 10: Lessons Learned

1. Install and configure Nginx Web Server.
2. Understand DNS resolver configuration.
3. Configure Firewalld and allow required ports.
4. Run Go applications in the background.
5. Understand Linux process management.
6. Configure Nginx as a Reverse Proxy.
7. Understand the relationship between frontend requests and backend applications.
8. Manage Nginx using systemctl.
9. Verify services using curl, ss, and systemctl.

**Learning Objective:**

Understand how to deploy a Go web application on Linux, configure Nginx as a reverse proxy, manage firewall rules, and operate Linux services.

---

**Note:** All configurations and commands should be tested in an authorized lab or server environment.