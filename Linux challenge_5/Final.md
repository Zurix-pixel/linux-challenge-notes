# Linux Network Configuration, MariaDB, Docker & Cron Jobs

## 1. Configure IP Address

```bash
sudo ip addr add 10.0.0.50/24 dev eth1
```

**Command ရှင်းလင်းချက်**

- `sudo` — Root privileges နဲ့ command ကို run လုပ်တယ်။
- `ip` — Linux network configuration tool။
- `addr` — IP address configuration ကို စီမံတယ်။
- `add` — IP address အသစ်ထည့်တယ်။
- `10.0.0.50/24` — သတ်မှတ်မယ့် IP address နဲ့ subnet prefix။
- `/24` — Subnet mask `255.255.255.0` နဲ့ ညီမျှတယ်။
- `dev eth1` — `eth1` network interface မှာ IP ထည့်တယ်။

**Verify IP Address**

```bash
ip addr show eth1
```

သို့မဟုတ်

```bash
ip a
```

> သတိပြုရန် - ဒီ command နဲ့ ထည့်ထားတဲ့ IP ဟာ ပုံမှန်အားဖြင့် temporary ဖြစ်ပြီး reboot လုပ်ရင် ပျောက်နိုင်တယ်။ အမြဲတမ်းအသုံးပြုဖို့ NetworkManager သို့မဟုတ် distribution ရဲ့ network configuration ကို ပြင်ဆင်ရမယ်။

## 2. Configure `/etc/hosts`

```bash
sudo vi /etc/hosts
```

- `vi` — Text editor။
- `/etc/hosts` — Local hostname resolution အတွက် အသုံးပြုတဲ့ file။
- `sudo` — System file ဖြစ်လို့ root permission နဲ့ ဖွင့်တယ်။

အောက်ပါ line ကို ထည့်ပါ။

```text
10.0.0.50 mydb.kodekloud.com
```

**ရှင်းလင်းချက်**

- `10.0.0.50` — IP address။
- `mydb.kodekloud.com` — IP နဲ့ ချိတ်ဆက်ပေးမယ့် hostname။

ဒီလိုထည့်ထားရင် DNS server ကို မမေးဘဲ ဒီ Linux machine က hostname ကို သတ်မှတ်ထားတဲ့ IP နဲ့ resolve လုပ်နိုင်တယ်။

### Test Hostname Resolution

```bash
ping mydb.kodekloud.com
```

- `ping` — Network connectivity ကို စမ်းသပ်တယ်။
- `mydb.kodekloud.com` — စမ်းသပ်မယ့် hostname။

အောင်မြင်ရင် `10.0.0.50` ကို resolve လုပ်ပြီး ping packet ပို့တာကို တွေ့ရမယ်။

> မှတ်ချက် - Ping response မရတာဟာ hostname resolution မှားတယ်လို့ အမြဲမဆိုလိုပါဘူး။ Firewall က ICMP ကို ပိတ်ထားနိုင်တယ်။

## 3. Unlock Root Account

```bash
sudo usermod -U root
```

- `usermod` — User account properties ပြောင်းလဲတယ်။
- `-U` — User account ရဲ့ password lock ကို unlock လုပ်တယ်။
- `root` — ပြောင်းလဲမယ့် account။

**Verify Root Account**

```bash
sudo id root
```

- `id` — User ID (UID), Group ID (GID) နဲ့ group membership ကို ပြတယ်။
- `root` — စစ်ဆေးမယ့် user။

### Add User to Wheel Group

မူရင်း command မှာ root ကို wheel group ထဲ ထည့်ထားပါတယ်။

```bash
sudo usermod -aG wheel root
```

- `usermod` — User account ကို ပြင်တယ်။
- `-a` — Existing supplementary groups တွေကို မဖယ်ဘဲ ထပ်ပေါင်းတယ်။
- `-G` — Supplementary groups သတ်မှတ်တယ်။
- `wheel` — sudo access ရနိုင်တဲ့ administrator group အဖြစ် အသုံးများတယ်။
- `root` — ပြောင်းလဲမယ့် user။

**အရေးကြီးချက်**

`root` ဟာ ပုံမှန်အားဖြင့် system administrator account ဖြစ်ပြီး wheel group ထဲ ထည့်ဖို့ မလိုအပ်ပါဘူး။ တခြား user ကို sudo access ပေးချင်ရင် ဥပမာ -

```bash
sudo usermod -aG wheel bob
```

ဒီ command ကို သုံးနိုင်တယ်။ သို့သော် distribution ရဲ့ sudoers configuration မှာ `%wheel` ကို ခွင့်ပြုထားဖို့ လိုတယ်။

> Root account ကို unlock လုပ်ခြင်းက root password login ကို ခွင့်ပြုနိုင်တဲ့ security risk ရှိပါတယ်။ မလိုအပ်ရင် root account ကို lock ထားတာ ပိုလုံခြုံပါတယ်။

## 4. Check Linux Distribution

```bash
cat /etc/os-release
```

- `cat` — File content ကို ပြတယ်။
- `/etc/os-release` — Linux distribution name, version နဲ့ ID ကို ဖော်ပြတဲ့ file။

ဥပမာ -

```text
NAME="Rocky Linux"
VERSION="9.x"
ID="rocky"
```

ဒီ output ကိုကြည့်ပြီး ဘယ် package manager သုံးရမလဲ ဆုံးဖြတ်နိုင်တယ်။

## 5. Install MariaDB Server

မူရင်း command -

```bash
sudo yum install -y MariaDB mariadb-server
```

ဒီ command မှာ package name တွေ မကိုက်ညီနိုင်ပါဘူး။ RHEL-based distributions တွေမှာ ပုံမှန်အားဖြင့် -

```bash
sudo yum install -y mariadb mariadb-server
```

သို့မဟုတ် DNF အသုံးပြုနိုင်တဲ့ system မှာ -

```bash
sudo dnf install -y mariadb mariadb-server
```

**Command ရှင်းလင်းချက်**

- `yum` / `dnf` — Package manager။
- `install` — Package install လုပ်တယ်။
- `-y` — Installation confirmation ကို အလိုအလျောက် Yes ဖြေတယ်။
- `mariadb` — MariaDB client package။
- `mariadb-server` — MariaDB database server package။

### Enable and Start MariaDB

```bash
sudo systemctl enable --now mariadb
```

- `systemctl` — Systemd services တွေကို စီမံတယ်။
- `enable` — Boot တက်တဲ့အခါ service ကို အလိုအလျောက် start လုပ်စေတယ်။
- `--now` — Enable လုပ်တာနဲ့ တစ်ပြိုင်နက် အခုချက်ချင်း start လုပ်တယ်။
- `mariadb` — MariaDB service name။

### Verify MariaDB Status

```bash
sudo systemctl status mariadb
```

MariaDB service အလုပ်လုပ်နေရင် `active (running)` ကို တွေ့ရမယ်။

## 6. Configure MariaDB Root Password

### Login to MariaDB

```bash
sudo mariadb
```

အချို့ installation တွေမှာ -

```bash
sudo mysql
```

အသုံးပြုနိုင်တယ်။

**သတိပြုရန်:** MariaDB နဲ့ MySQL client command တွေဟာ environment အလိုက် `mariadb` သို့မဟုတ် `mysql` ဖြစ်နိုင်တယ်။

### Change Root Password

မူရင်း SQL command မှာ syntax မှားနေပါတယ်။

မှန်ကန်တဲ့ MariaDB syntax ဥပမာ -

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'S3cure#321';
```

**ရှင်းလင်းချက်**

- `ALTER USER` — ရှိပြီးသား user account ကို ပြင်တယ်။
- `'root'` — ပြင်ဆင်မယ့် database user။
- `'localhost'` — Local machine ကနေ ချိတ်ဆက်တဲ့ account။
- `IDENTIFIED BY` — Password အသစ် သတ်မှတ်တယ်။
- `'S3cure#321'` — သတ်မှတ်မယ့် password။

> MariaDB version နဲ့ authentication configuration အပေါ်မူတည်ပြီး root account က `unix_socket` authentication သုံးနေနိုင်တယ်။ အဲဒီအခြေအနေမှာ password authentication ကို ပြောင်းဖို့ သီးခြားစီစဉ်ရနိုင်ပါတယ်။ မိမိ lab ရဲ့ version နဲ့ authentication method ကို အရင်စစ်ပါ။ Production မှာ ဒီဥပမာ password ကို မသုံးပါနဲ့။

### Exit Database

```sql
exit;
```

### Login with Password

```bash
mysql -u root -p
```

- `mysql` — MySQL-compatible client။
- `-u` — Username သတ်မှတ်တယ်။
- `root` — Login username။
- `-p` — Password ကို prompt မှာ မေးစေတယ်။

Password ကို ရိုက်ထည့်တဲ့အခါ terminal မှာ မပေါ်တာ ပုံမှန်ပါပဲ။

## 7. Docker Container Management

### Run Nginx Container

မူရင်း command မှာ `sudo run` လို့ ရေးထားတာကို `sudo docker run` လို့ ပြင်ရပါမယ်။

```bash
sudo docker run -itd --name myapp -p 80:80 nginx
```

**Command ရှင်းလင်းချက်**

- `docker` — Docker command-line tool။
- `run` — Container အသစ်တစ်ခု ဖန်တီးပြီး run လုပ်တယ်။
- `-i` — Interactive mode ကို ဖွင့်ထားတယ်။
- `-t` — Pseudo-terminal တစ်ခု ချိတ်ပေးတယ်။
- `-d` — Detached mode; background မှာ run လုပ်တယ်။
- `--name myapp` — Container ကို `myapp` လို့ နာမည်ပေးတယ်။
- `-p 80:80` — Host ရဲ့ port 80 ကို container ရဲ့ port 80 နဲ့ ချိတ်တယ်။
- `nginx` — အသုံးပြုမယ့် Docker image။

Port mapping ပုံစံ -

```text
HOST PORT : CONTAINER PORT
    80     :       80
```

Nginx ကို browser မှာ စမ်းသပ်ဖို့ -

```text
http://localhost
```

### List Running Containers

```bash
sudo docker ps
```

- `docker ps` — လက်ရှိ running ဖြစ်နေတဲ့ containers တွေကို ပြတယ်။

Container အားလုံးကြည့်ရန် -

```bash
sudo docker ps -a
```

- `-a` — Stopped ဖြစ်နေတဲ့ containers တွေပါ ပြတယ်။

## 8. Create Container Start Script

```bash
vi /home/bob/container-start.sh
```

အောက်ပါ script ကို ထည့်ပါ။

```bash
#!/bin/bash

sudo docker start myapp

echo "myapp container started!"
```

**ရှင်းလင်းချက်**

- `#!/bin/bash` — Bash interpreter ကို သတ်မှတ်တယ်။
- `sudo docker start myapp` — `myapp` container ကို ပြန်စတင်တယ်။
- `echo` — စာသားကို terminal မှာ ပြတယ်။

> Container မရှိသေးရင် `docker start` က အလုပ်မလုပ်ပါဘူး။ အရင်ဆုံး `docker run` နဲ့ ဖန်တီးထားဖို့ လိုတယ်။

## 9. Create Container Stop Script

မူရင်း command မှာ `container-stort.sh` နဲ့ `container-stop.sh` ဆိုပြီး filename မတူတာရှိပါတယ်။ တစ်မျိုးတည်း သုံးပါမယ်။

```bash
vi /home/bob/container-stop.sh
```

Script content -

```bash
#!/bin/bash

sudo docker stop myapp

echo "myapp container stopped!"
```

**ရှင်းလင်းချက်**

- `docker stop myapp` — `myapp` container ကို ရပ်တန့်တယ်။
- `echo` — Success message ကို terminal မှာ ပြတယ်။

## 10. Make Scripts Executable

```bash
ls -l
```

Files တွေရဲ့ permissions ကို ကြည့်တယ်။

```bash
chmod +x container-*.sh
```

- `chmod` — Permission ပြောင်းတယ်။
- `+x` — Execute permission ထည့်တယ်။
- `container-*.sh` — `container-` နဲ့ စပြီး `.sh` နဲ့ဆုံးတဲ့ files အားလုံးကို ရွေးတယ်။
- `*` — Wildcard; filename အမျိုးမျိုးကို ကိုက်ညီစေတယ်။

```bash
ls -l
```

Script files တွေမှာ execute permission ပါလာတာကို စစ်တယ်။

## 11. Test Stop and Start Scripts

### Stop Container

```bash
./container-stop.sh
```

- `./` — လက်ရှိ directory ထဲက script ကို run လုပ်တယ်။

```bash
sudo docker ps
```

Running containers စာရင်းထဲမှာ `myapp` မရှိတော့တာကို စစ်တယ်။

### Start Container

```bash
./container-start.sh
```

Container ကို ပြန်စတင်တယ်။

```bash
sudo docker ps
```

`myapp` ပြန် run ဖြစ်လာတာကို စစ်တယ်။

## 12. Schedule Cron Jobs for Root

```bash
sudo crontab -u root -e
```

**Command ရှင်းလင်းချက်**

- `crontab` — Scheduled jobs တွေကို စီမံတယ်။
- `-u root` — Root user ရဲ့ cron table ကို ရွေးတယ်။
- `-e` — Cron jobs တွေကို edit လုပ်တယ်။
- `sudo` — Root privileges နဲ့ လုပ်ဆောင်တယ်။

အောက်ပါ entries တွေကို ထည့်ပါ။

```cron
0 0 * * * /home/bob/container-stop.sh
0 8 * * * /home/bob/container-start.sh
```

### Cron Syntax

```text
MINUTE HOUR DAY MONTH WEEKDAY COMMAND
```

| Field | Meaning | Example |
|---|---|---|
| Minute | မိနစ် | `0` |
| Hour | နာရီ | `0`, `8` |
| Day | လ | `*` |
| Month | လအလိုက် | `*` |
| Weekday | ရက်သတ္တပတ် | `*` |

### First Cron Job

```cron
0 0 * * * /home/bob/container-stop.sh
```

- `0` — မိနစ် 0။
- `0` — ည 12 နာရီ။
- `*` — နေ့တိုင်း။
- `*` — လတိုင်း။
- `*` — ရက်သတ္တပတ်နေ့တိုင်း။
- Command — Container ကို ရပ်တန့်တယ်။

အဓိပ္ပာယ် - နေ့တိုင်း ည 12:00 မှာ container ကို stop လုပ်တယ်။

### Second Cron Job

```cron
0 8 * * * /home/bob/container-start.sh
```

အဓိပ္ပာယ် - နေ့တိုင်း မနက် 8:00 မှာ container ကို start လုပ်တယ်။

> Cron job တွေမှာ အသုံးပြုတဲ့အချိန်ဟာ system ရဲ့ timezone ဖြစ်တယ်။ လိုအပ်ရင် `timedatectl` နဲ့ timezone ကို စစ်ပါ။

## 13. Verify Root Cron Jobs

```bash
sudo crontab -l -u root
```

- `-l` — Cron entries တွေကို list လုပ်တယ်။
- `-u root` — Root user ရဲ့ cron table ကို ပြတယ်။

### Important: Script Permissions

Cron job က root အနေနဲ့ run လုပ်ပေမယ့် script files တွေကို root က ဖတ်နိုင်ရမယ်။ `/home/bob` directory ကိုလည်း root က access လုပ်နိုင်ဖို့ လိုတယ်။

စစ်ဆေးရန် -

```bash
ls -ld /home/bob
ls -l /home/bob/container-*.sh
```

Cron logs ကို system အလိုက် စစ်ဆေးနိုင်တယ် -

```bash
sudo journalctl -u crond
```

RHEL-based systems တွေမှာ cron service အမည်က `crond` ဖြစ်တတ်တယ်။

## 14. Complete Workflow

```bash
# Configure IP address
sudo ip addr add 10.0.0.50/24 dev eth1

# Configure local hostname
sudo vi /etc/hosts
ping mydb.kodekloud.com

# Root account and group information
sudo usermod -U root
sudo id root
sudo usermod -aG wheel root

# Check Linux version
cat /etc/os-release

# Install MariaDB
sudo dnf install -y mariadb mariadb-server
sudo systemctl enable --now mariadb
sudo systemctl status mariadb

# Login to MariaDB
sudo mariadb

# Create Docker container
sudo docker run -itd --name myapp -p 80:80 nginx
sudo docker ps

# Create scripts
vi /home/bob/container-start.sh
vi /home/bob/container-stop.sh

# Make scripts executable
chmod +x /home/bob/container-*.sh

# Test scripts
/home/bob/container-stop.sh
sudo docker ps

/home/bob/container-start.sh
sudo docker ps

# Configure cron
sudo crontab -u root -e

# Verify cron
sudo crontab -l -u root
```

## 15. Important Concepts to Remember

| Command | Purpose |
|---|---|
| `ip addr add` | IP address ထည့်ခြင်း |
| `/etc/hosts` | Local hostname mapping |
| `ping` | Network connectivity စမ်းသပ်ခြင်း |
| `usermod -U` | User account unlock |
| `usermod -aG` | Supplementary group ထည့်ခြင်း |
| `cat /etc/os-release` | Linux version စစ်ခြင်း |
| `dnf install` | Package install လုပ်ခြင်း |
| `systemctl enable --now` | Service enable နှင့် start |
| `ALTER USER` | Database user ပြင်ခြင်း |
| `docker run` | Container အသစ်ဖန်တီးပြီး run |
| `docker ps` | Running containers ကြည့်ခြင်း |
| `docker start` | Container စတင်ခြင်း |
| `docker stop` | Container ရပ်ခြင်း |
| `chmod +x` | Execute permission ထည့်ခြင်း |
| `crontab -e` | Scheduled jobs ပြင်ခြင်း |
| `crontab -l` | Scheduled jobs ကြည့်ခြင်း |

**File name suggestion:** `08-linux-network-mariadb-docker-cron.md`