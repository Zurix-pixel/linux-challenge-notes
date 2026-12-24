# Linux User Administration, Sudoers, ACL & Disk Quota Management

**Category:** Linux System Administration  
**Topics:** User Management, Group Management, Sudoers, File Ownership, Permissions, ACL, Resource Limits, Disk Quota  
**Environment:** RHEL / CentOS / Rocky Linux / AlmaLinux

---

---

<details>
<summary><b>Part 1: Linux Group & User Management</b></summary>

## 1. Create a New Group

**Command:**

```bash
groupadd admins
```

**Purpose:**

Create a new Linux group named `admins`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `groupadd` | Create a new Linux group |
| `admins` | Group name |

**Syntax:**

```bash
groupadd [OPTIONS] GROUP_NAME
```

**Verify:**

```bash
getent group admins
```

Displays information about the `admins` group.

---

## 2. Create a New User with a Specific Shell and Group

**Command:**

```bash
useradd -s /bin/zsh -G admins david
```

**Purpose:**

Create a new user named `david`, set Zsh as the login shell, and add the user to the supplementary group `admins`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `useradd` | Create a new Linux user |
| `-s` | Specify login shell |
| `/bin/zsh` | Zsh shell path |
| `-G` | Specify supplementary groups |
| `admins` | Target group |
| `david` | Username |

**Option Explanation:**

**`-s` = Shell**

Specifies which shell the user will use when logging in.

Example:

```bash
useradd -s /bin/bash david
```

Creates a user with Bash as the login shell.

**`-G` = Supplementary Groups**

Adds the user to one or more supplementary groups.

Example:

```bash
useradd -G admins,devs david
```

Adds `david` to both `admins` and `devs`.

**Important Note:**

Your original command used `admin` while the group created earlier was `admins`.

The group names must match.

Also, make sure Zsh is installed:

```bash
which zsh
```

If Zsh is not installed:

```bash
dnf install -y zsh
```

**Verify User:**

```bash
id david
```

Displays UID, GID, and group memberships.

```bash
getent passwd david
```

Displays the user account information, including login shell.

---

## 3. Switch to Another User

**Command:**

```bash
su - david
```

**Purpose:**

Switch to the `david` user and start a login shell.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `su` | Switch user |
| `-` | Start a login shell and load the target user's login environment |
| `david` | Target username |

**Difference:**

```bash
su david
```

Switches user without starting a full login environment.

```bash
su - david
```

Switches user with a login environment.

**Verify:**

```bash
whoami
```

Displays the current username.

**Return to Previous User:**

```bash
exit
```

---

</details>

---

<details>
<summary><b>Part 2: Password Management</b></summary>

## 4. Set User Password

**Command:**

```bash
passwd david
```

**Purpose:**

Set or change the password of the `david` account.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `passwd` | Password management command |
| `david` | Target username |

**Usage:**

```bash
passwd david
```

Enter the new password when prompted, then confirm it.

**Important Note:**

Linux usernames are case-sensitive in normal account operations.

Use `david`, not `David`, if the account was created as lowercase `david`.

---

## 5. Set Password Using chpasswd

**Original Note:**

```bash
echo P_W | --stdin User_name
```

This command is incomplete because `--stdin` is not a standalone command.

**Correct Command:**

```bash
echo 'david:P_W' | chpasswd
```

**Purpose:**

Set a user's password by passing username and password to `chpasswd` through standard input.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `echo` | Output text |
| `'david:P_W'` | Username and password separated by a colon |
| `|` | Pipe output to another command |
| `chpasswd` | Update user passwords from standard input |

**Syntax:**

```bash
echo 'USERNAME:PASSWORD' | chpasswd
```

**Important Security Note:**

Passing passwords directly in shell commands can expose them through shell history or process information.

For real servers, prefer:

```bash
passwd david
```

This prompts for the password without placing it directly in the command line.

Use `chpasswd` only when appropriate for controlled automation, with secure handling of credentials.

</details>

---

<details>
<summary><b>Part 3: Sudoers Configuration</b></summary>

## 6. Edit Sudoers Configuration

**Command:**

```bash
visudo
```

**Purpose:**

Edit the sudoers configuration file to control which users or groups can execute commands with elevated privileges.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `visudo` | Safely edit sudoers configuration |
| `sudoers` | Configuration controlling sudo permissions |

**Why use visudo?**

`visudo` checks the configuration syntax before saving.

This helps prevent mistakes that could break sudo access.

**Important Note:**

Do not edit `/etc/sudoers` directly with a normal text editor unless you have a specific reason and know how to validate it.

---

## 7. Give a Group Passwordless Sudo Access

**Configuration:**

```text
%group_name ALL=(ALL) NOPASSWD: ALL
```

**Purpose:**

Allow all members of the specified group to execute any command through sudo without entering a password.

**Example:**

```text
%admins ALL=(ALL) NOPASSWD: ALL
```

**Syntax Breakdown:**

| Component | Explanation |
|---|---|
| `%` | Indicates a Linux group |
| `admins` | Group name |
| `ALL` | Applies to all hosts |
| `(ALL)` | May run commands as any target user |
| `NOPASSWD:` | Do not request a password |
| `ALL` | Allows all commands |

**Important Security Note:**

This grants very powerful privileges. Members can effectively obtain root access.

Only grant this permission to trusted administrators.

---

## 8. Find DNF Command Path

**Command:**

```bash
which dnf
```

**Purpose:**

Find the executable path of the `dnf` command.

**Expected Output Example:**

```text
/usr/bin/dnf
```

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `which` | Find executable path |
| `dnf` | Target command |

**Alternative:**

```bash
command -v dnf
```

Also displays the command's location when available.

---

## 9. Allow a Group to Execute Only DNF Using Sudo

**Command:**

```bash
visudo
```

Add this configuration:

```text
%devs ALL=(ALL) NOPASSWD: /usr/bin/dnf
```

**Purpose:**

Allow members of the `devs` group to execute the specified DNF command through sudo without a password.

**Breakdown:**

| Component | Explanation |
|---|---|
| `%devs` | Target Linux group |
| `ALL` | All hosts |
| `(ALL)` | Run as any target user |
| `NOPASSWD:` | No password required |
| `/usr/bin/dnf` | Allowed executable |

**Important Difference:**

```text
%admins ALL=(ALL) NOPASSWD: ALL
```

Allows all commands.

```text
%devs ALL=(ALL) NOPASSWD: /usr/bin/dnf
```

Allows the specified DNF executable.

**Security Note:**

Giving unrestricted access to package managers can still allow privilege escalation. DNF can install packages or execute package-related scripts with elevated privileges.

Therefore, this should not be considered a completely restricted or safe permission.

---

</details>

---

<details>
<summary><b>Part 4: File Ownership & Permissions</b></summary>

## 10. Change File or Directory Ownership

**Command:**

```bash
chown -R bob:devs /data/
```

**Purpose:**

Change the owner and group ownership of `/data/` and its contents.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `chown` | Change ownership |
| `-R` | Apply recursively |
| `bob` | New owner |
| `:` | Separator between owner and group |
| `devs` | New group |
| `/data/` | Target directory |

**Option Explanation:**

`-R` = Recursive.

Applies ownership changes to the directory and all files and subdirectories inside it.

**Syntax:**

```bash
chown [OPTIONS] USER:GROUP PATH
```

**Example:**

```bash
chown -R david:admins /var/www/
```

Changes the owner to `david` and group to `admins`.

**Important Note:**

Recursive ownership changes can affect many files. Verify the target path before using `-R`.

---

## 11. Check Directory Ownership and Permissions

**Command:**

```bash
ls -ld /data/
```

**Purpose:**

Display detailed information about the `/data/` directory itself.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `ls` | List directory information |
| `-l` | Long listing format |
| `-d` | Display the directory itself instead of its contents |
| `/data/` | Target directory |

**Expected Output Example:**

```text
drwxr-xr-x root root /data/
```

**Important Fields:**

| Field | Explanation |
|---|---|
| `d` | Directory |
| `rwx` | Owner permissions |
| `r-x` | Group permissions |
| `r-x` | Others permissions |
| `root` | Owner |
| `root` | Group |

---

## 12. Change Directory Permissions

**Command:**

```bash
chmod 770 /data/
```

**Purpose:**

Give the directory owner and group full permissions while denying access to others.

**Permission Breakdown:**

| Number | Permission | Meaning |
|---|---|---|
| 7 | rwx | Read, Write, Execute |
| 7 | rwx | Read, Write, Execute |
| 0 | --- | No permissions |

**Calculation:**

```text
7 = 4 + 2 + 1 = rwx
7 = 4 + 2 + 1 = rwx
0 = 0 + 0 + 0 = ---
```

**Final Permission:**

```text
drwxrwx---
```

**Verify:**

```bash
ls -ld /data/
```

**Important:**

For directories:

- `r` = List directory contents.
- `w` = Create or delete directory entries.
- `x` = Enter or traverse the directory.

</details>

---

<details>
<summary><b>Part 5: Access Control List (ACL)</b></summary>

## 13. Check ACL Permissions

**Command:**

```bash
getfacl /data/
```

**Purpose:**

Display Access Control List permissions for `/data/`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `getfacl` | Get File Access Control List |
| `/data/` | Target directory |

**Example Output:**

```text
# file: data/
# owner: bob
# group: devs
user::rwx
group::rwx
other::---
```

**Explanation:**

| ACL Entry | Meaning |
|---|---|
| `user::` | Owner permissions |
| `group::` | Owning group permissions |
| `other::` | Permissions for others |

**Purpose of ACL:**

Traditional Linux permissions mainly define access for:

- Owner
- Group
- Others

ACL allows additional named users and groups to receive specific permissions.

---

## 14. Set Default ACL for a Group

**Command:**

```bash
setfacl -m d:g:admins:rwx /data/
```

**Purpose:**

Set a default ACL that grants the `admins` group read, write, and execute permissions on newly created children inside `/data/`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `setfacl` | Set Access Control List |
| `-m` | Modify ACL entries |
| `d:` | Default ACL |
| `g:` | Group entry |
| `admins` | Target group |
| `rwx` | Read, Write, Execute |
| `/data/` | Target directory |

**Understanding the Syntax:**

```text
d:g:admins:rwx
```

| Part | Meaning |
|---|---|
| `d` | Default ACL |
| `g` | Group |
| `admins` | Group name |
| `rwx` | Permissions |

**Important Difference:**

Access ACL:

```bash
setfacl -m g:admins:rwx /data/
```

Applies permissions to the existing directory.

Default ACL:

```bash
setfacl -m d:g:admins:rwx /data/
```

Defines inherited default permissions for newly created children.

**Verify:**

```bash
getfacl /data/
```

Look for:

```text
default:group:admins:rwx
```

**Important Note:**

Default ACLs are inherited by newly created files and directories, subject to the permissions requested by the creating application and its creation mode.

They do not automatically change existing files.

---

## 15. Useful ACL Commands

**Remove ACL from a file or directory:**

```bash
setfacl -b /data/
```

Removes extended access ACL entries.

**Remove default ACL:**

```bash
setfacl -k /data/
```

Removes default ACL entries.

**Check ACL recursively:**

```bash
getfacl -R /data/
```

Displays ACL information for the directory and its contents.

</details>

---

<details>
<summary><b>Part 6: User Resource Limits</b></summary>

## 16. Edit Resource Limit Configuration

**Original Command:**

```bash
vi /etc/security/limits.comf
```

**Correction:**

The correct filename is:

```bash
vi /etc/security/limits.conf
```

**Purpose:**

Configure resource limits for users and groups.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `vi` | Text editor |
| `/etc/security/limits.conf` | User resource limits configuration |

**What is limits.conf?**

This file controls resource limits applied through PAM limits, such as:

- Maximum number of processes
- Maximum open files
- Maximum memory locking
- Maximum login sessions

---

## 17. Set Maximum Process Limit for a Group

**Original Note:**

```text
@devs - nproc 30
```

**Purpose:**

Set the soft and hard limit for the maximum number of processes available to members of the `devs` group to 30.

**Configuration Breakdown:**

| Component | Explanation |
|---|---|
| `@devs` | Target group |
| `-` | Apply both soft and hard limits |
| `nproc` | Maximum number of processes |
| `30` | Limit value |

**limits.conf Syntax:**

```text
<domain> <type> <item> <value>
```

**Field Explanation:**

| Field | Meaning |
|---|---|
| domain | User, group, or wildcard |
| type | Soft, hard, or both |
| item | Resource being limited |
| value | Limit value |

**Alternative Configuration:**

```text
@devs soft nproc 30
@devs hard nproc 30
```

**Difference:**

| Type | Explanation |
|---|---|
| `soft` | Current enforceable soft limit |
| `hard` | Maximum limit that an unprivileged user can raise the soft limit to |
| `-` | Set both soft and hard limits |

**Important Note:**

PAM limits are generally applied when a new login session is created. Existing sessions may not receive the updated settings.

Ensure the relevant PAM configuration includes `pam_limits.so`.

---

## 18. Check User Process Limit

**Command:**

```bash
ulimit -u
```

**Purpose:**

Display the maximum number of processes available to the current shell's user context.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `ulimit` | Display or modify shell resource limits |
| `-u` | Maximum number of user processes |

**Example Output:**

```text
30
```

This indicates a process limit of 30 for the current shell's user context.

**Useful Commands:**

```bash
ulimit -a
```

Display all current shell resource limits.

```bash
ulimit -n
```

Display the maximum number of open file descriptors.

```bash
ulimit -Hn
```

Display the hard limit for open file descriptors.

**Important Note:**

`ulimit` displays the current shell's limits, not necessarily every limit configured on the system.

</details>

---

<details>
<summary><b>Part 7: Disk Information & Manual Pages</b></summary>

## 19. Check Disk Usage

**Command:**

```bash
df -h
```

**Purpose:**

Display filesystem disk space usage in human-readable units.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `df` | Report filesystem disk space |
| `-h` | Human-readable format |

**Example Output:**

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        50G   20G   30G  40% /
```

**Useful Options:**

| Option | Explanation |
|---|---|
| `-h` | Human-readable sizes |
| `-T` | Display filesystem type |
| `-i` | Display inode usage |

**Example:**

```bash
df -hT
```

Displays filesystem types and disk usage.

---

## 20. Check Block Device Filesystem Information

**Original Command:**

```bash
blkid file_system_name
```

**Explanation:**

`blkid` is used to display block device attributes, not a filesystem name placeholder.

**Correct Syntax:**

```bash
blkid DEVICE_NAME
```

**Example:**

```bash
blkid /dev/sda1
```

**Purpose:**

Display UUID, filesystem type, and other block device attributes.

**Example Output:**

```text
/dev/sda1: UUID="xxxx-xxxx" TYPE="xfs"
```

**Useful Command:**

```bash
blkid
```

Displays information about all recognized block devices.

---

## 21. Access Linux Manual Pages

**Command:**

```bash
man
```

**Purpose:**

Open the Linux manual system to read command documentation.

**Syntax:**

```bash
man COMMAND_NAME
```

**Examples:**

```bash
man useradd
man usermod
man sudoers
man chmod
man setfacl
man xfs_quota
```

**Useful Navigation Keys:**

| Key | Function |
|---|---|
| `Space` | Next page |
| `b` | Previous page |
| `/keyword` | Search keyword |
| `n` | Next search result |
| `q` | Quit manual |

**Important Note:**

Manual pages are useful for understanding command options, syntax, and configuration details.

</details>

---

<details>
<summary><b>Part 8: XFS Disk Quota Management</b></summary>

## 22. Understand XFS Quota

**What is Disk Quota?**

Disk quota is a mechanism used to limit the amount of disk space or number of inodes that users and groups can consume.

**XFS Quota Types:**

| Type | Explanation |
|---|---|
| User Quota | Limit disk usage per user |
| Group Quota | Limit disk usage per group |
| Project Quota | Limit disk usage by project directory |

**Important:**

XFS quota must be enabled when mounting the XFS filesystem.

For group quota, the filesystem needs a mount option such as:

```text
gquota
```

For example, an `/etc/fstab` entry may contain:

```text
UUID=YOUR-UUID /data xfs defaults,gquota 0 0
```

Use the actual filesystem UUID.

Do not change an existing production mount configuration without checking its current settings and planning a safe remount.

---

## 23. Set Group Disk Quota

**Original Command:**

```bash
xfs_quota -x -c 'limit bsoft=100m bhard=500m -g devs' /data/
```

**Purpose:**

Set a soft block limit of 100 MB and a hard block limit of 500 MB for the `devs` group on the XFS filesystem mounted at `/data/`.

**Recommended Syntax:**

```bash
xfs_quota -x -c 'limit -g bsoft=100m bhard=500m devs' /data/
```

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `xfs_quota` | XFS quota management utility |
| `-x` | Enable expert mode |
| `-c` | Execute a quota command |
| `limit` | Set quota limits |
| `-g` | Target group quota |
| `bsoft=100m` | Soft block limit of 100 MB |
| `bhard=500m` | Hard block limit of 500 MB |
| `devs` | Target group |
| `/data/` | XFS mount point |

**Soft Limit:**

`bsoft=100m`

The group can temporarily exceed the soft limit, subject to the grace period.

**Hard Limit:**

`bhard=500m`

The group cannot exceed this block usage limit.

**Important Difference:**

| Limit | Meaning |
|---|---|
| Soft | Can be exceeded temporarily during the grace period |
| Hard | Absolute usage ceiling |

**Important Note:**

This configuration controls group block usage. It does not set an inode limit.

---

## 24. Check XFS Quota Report

**Command:**

```bash
xfs_quota -x -c 'report' /data/
```

**Purpose:**

Display quota usage and configured limits for the XFS filesystem.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `xfs_quota` | XFS quota tool |
| `-x` | Expert mode |
| `-c` | Execute command |
| `report` | Display quota report |
| `/data/` | Target mount point |

**Display Group Quota Report:**

```bash
xfs_quota -x -c 'report -g' /data/
```

**Useful Commands:**

```bash
xfs_quota -x -c 'state' /data/
```

Display quota accounting and enforcement status.

```bash
xfs_quota -x -c 'report -h -g' /data/
```

Display a human-readable group quota report.

**Example Report:**

```text
User quota on /data
Group quota on /data
Project quota on /data
```

The actual report depends on the enabled quota types and existing usage.

</details>

---

<details>
<summary><b>Part 9: Final Verification</b></summary>

Run these commands to verify the configuration.

### 1. Check Group

```bash
getent group admins
getent group devs
```

### 2. Check User

```bash
id david
getent passwd david
```

### 3. Check Password Configuration

```bash
passwd -S david
```

Displays password status information.

### 4. Check Sudo Permission

```bash
sudo -l -U david
```

Displays sudo privileges for `david`.

### 5. Check Ownership

```bash
ls -ld /data/
```

### 6. Check File Permissions

```bash
stat /data/
```

### 7. Check ACL

```bash
getfacl /data/
```

### 8. Check Resource Limits

```bash
ulimit -a
ulimit -u
```

### 9. Check Disk Usage

```bash
df -hT
```

### 10. Check Filesystem UUID

```bash
blkid
```

### 11. Check XFS Quota Status

```bash
xfs_quota -x -c 'state' /data/
```

### 12. Check Group Quota

```bash
xfs_quota -x -c 'report -h -g' /data/
```

</details>

---

<details>
<summary><b>Part 10: Important Command Options Cheat Sheet</b></summary>

## User & Group Management

| Option | Command | Explanation |
|---|---|---|
| `-s` | useradd | Specify login shell |
| `-G` | useradd | Specify supplementary groups |
| `-` | su | Start login shell |
| `-a` | usermod | Append group membership |

## Password Management

| Command | Explanation |
|---|---|
| `passwd` | Change user password |
| `chpasswd` | Update passwords from standard input |

## Sudoers

| Symbol / Option | Explanation |
|---|---|
| `%` | Specify a group |
| `ALL` | All hosts or all commands, depending on position |
| `(ALL)` | Run as any target user |
| `NOPASSWD:` | Do not request password |

## Ownership & Permissions

| Option | Command | Explanation |
|---|---|---|
| `-R` | chown | Recursive ownership changes |
| `-R` | chmod | Recursive permission changes |
| `-l` | ls | Long listing |
| `-d` | ls | Display directory itself |
| `-m` | setfacl | Modify ACL |

## Resource Limits

| Option | Command | Explanation |
|---|---|---|
| `-u` | ulimit | Maximum user processes |
| `-a` | ulimit | Display all limits |
| `-n` | ulimit | Maximum open file descriptors |

## Disk & XFS Quota

| Option | Command | Explanation |
|---|---|---|
| `-h` | df | Human-readable disk usage |
| `-T` | df | Display filesystem type |
| `-x` | xfs_quota | Expert mode |
| `-c` | xfs_quota | Execute quota command |
| `-g` | xfs_quota | Group quota |
| `-h` | xfs_quota | Human-readable quota report |

</details>

---

## Part 11: Linux Administration Architecture

```text
       Linux Administration
                |
       +--------+--------+
       |                 |
       v                 v
  User & Group       Permissions
  Management             |
       |            +----+-----+
       v            |          |
   useradd        chmod      ACL
   groupadd       chown    setfacl
   usermod        chgrp    getfacl
       |
       v
   Sudoers
       |
       v
    visudo
       |
       v
  Resource Limits
       |
       v
  limits.conf
       |
       v
    ulimit
       |
       v
   Disk Quota
       |
       v
   XFS Quota
       |
       v
   xfs_quota
```

---

## Part 12: Lessons Learned

1. Create and manage Linux users and groups.
2. Configure login shells using `useradd -s`.
3. Add supplementary groups using `useradd -G`.
4. Manage user passwords using `passwd` and `chpasswd`.
5. Configure sudo privileges using `visudo`.
6. Give groups specific sudo permissions.
7. Manage ownership using `chown` and `chgrp`.
8. Configure directory permissions using `chmod`.
9. Manage extended permissions using ACL.
10. Set default ACL for newly created files and directories.
11. Configure process limits using `/etc/security/limits.conf`.
12. Check resource limits using `ulimit`.
13. Inspect disk usage using `df` and `blkid`.
14. Read Linux command documentation using `man`.
15. Configure group disk quotas using XFS Quota.

**Learning Objective:**

Understand Linux account administration, privilege management, file security, ACL inheritance, system resource restrictions, and XFS group disk quotas.

**Environment:** Authorized Linux lab and training environment.