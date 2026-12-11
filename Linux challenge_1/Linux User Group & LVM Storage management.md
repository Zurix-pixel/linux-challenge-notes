# Linux User Group Management & LVM Storage Configuration

**Category:** Linux System Administration  
**Topics:** User Management, Group Management, LVM, PV, VG, LV, XFS, Mounting, Permissions  
**Environment:** RHEL / CentOS / Rocky Linux / AlmaLinux

---

## Table of Contents

- Part 1: Linux Group Management
- Part 2: Install LVM Package
- Part 3: Physical Volume (PV)
- Part 4: Volume Group (VG)
- Part 5: Logical Volume (LV)
- Part 6: Filesystem Configuration
- Part 7: Mount Configuration
- Part 8: Group Ownership & Permissions
- Part 9: Final Verification
- Part 10: Important Command Options

---

<details>
<summary><b>Part 1: Linux Group Management</b></summary>

## 1. Create a New Group

**Command:**

```bash
groupadd dba_users
```

**Purpose:**

Create a new Linux group named `dba_users`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `groupadd` | Create a new Linux group |
| `dba_users` | Name of the group |

**Syntax:**

```bash
groupadd [OPTIONS] GROUP_NAME
```

**Example:**

```bash
groupadd developers
```

Creates a group named `developers`.

**Verify:**

```bash
getent group dba_users
```

**Expected Output Example:**

```text
dba_users:x:1002:
```

**Important Note:**

Group IDs (GID) are assigned automatically unless a specific GID is provided.

---

## 2. Add an Existing User to a Group

**Command:**

```bash
usermod -aG dba_users bob
```

**Purpose:**

Add the existing user `bob` to the supplementary group `dba_users`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `usermod` | Modify an existing user account |
| `-a` | Append additional group membership |
| `-G` | Specify supplementary groups |
| `dba_users` | Target group |
| `bob` | Username to modify |

**Option Explanation:**

**`-a` = Append**

Add the specified group without removing the user's existing supplementary group memberships.

**`-G` = Supplementary Groups**

Specify one or more supplementary groups for the user.

**Important Difference:**

```bash
usermod -G dba_users bob
```

Using `-G` without `-a` replaces the user's supplementary group list.

Therefore, when adding an additional group, use:

```bash
usermod -aG dba_users bob
```

**Example:**

```bash
usermod -aG developers bob
```

Adds `bob` to the `developers` group.

**Verify:**

```bash
id bob
```

**Important Note:**

The user may need to log out and log in again for the new group membership to appear in an existing login session.

---

## 3. Check User Information

**Command:**

```bash
id bob
```

**Purpose:**

Display user identity information, including UID, primary GID, and supplementary groups.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `id` | Display user and group identity |
| `bob` | Target username |

**Example Output:**

```text
uid=1001(bob) gid=1001(bob) groups=1001(bob),1002(dba_users)
```

**Output Explanation:**

| Field | Explanation |
|---|---|
| `uid` | User ID |
| `gid` | Primary Group ID |
| `groups` | User's group memberships |

**Useful Commands:**

```bash
whoami
```

Display the current username.

```bash
groups bob
```

Display groups belonging to user `bob`.

```bash
getent group dba_users
```

Display group information.

</details>

---

<details>
<summary><b>Part 2: Install LVM Package</b></summary>

## 4. Install LVM2

**Command:**

```bash
yum install -y lvm2
```

**Purpose:**

Install the LVM2 package to manage Linux storage using Logical Volume Manager.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `yum` | Package management tool |
| `install` | Install a package |
| `-y` | Automatically answer yes to confirmation |
| `lvm2` | Logical Volume Manager package |

**Option Explanation:**

**`-y` = Assume Yes**

Automatically confirms installation without asking the user for confirmation.

**Syntax:**

```bash
yum install [OPTIONS] PACKAGE_NAME
```

**Example:**

```bash
yum install -y httpd
```

Installs the Apache HTTP Server.

**Verify Installation:**

```bash
lvm version
```

Displays the installed LVM version.

**Important Note:**

On newer RHEL-based distributions, `dnf` may be used instead of `yum`.

</details>

---

<details>
<summary><b>Part 3: Physical Volume (PV) Configuration</b></summary>

## 5. Create Physical Volume (PV)

**Command 1:**

```bash
pvcreate /dev/vdd
```

**Purpose:**

Initialize `/dev/vdd` as an LVM Physical Volume.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `pvcreate` | Initialize a device for LVM |
| `/dev/vdd` | Target disk device |

**Command 2:**

```bash
pvcreate /dev/vde
```

**Purpose:**

Initialize `/dev/vde` as another Physical Volume.

**LVM Concept:**

A Physical Volume (PV) is a disk or partition prepared for LVM storage management.

**Syntax:**

```bash
pvcreate DEVICE_NAME
```

**Example:**

```bash
pvcreate /dev/sdb
```

Initializes `/dev/sdb` as a Physical Volume.

**Useful Options:**

| Option | Explanation |
|---|---|
| `-f` | Force creation in certain existing metadata situations |
| `-y` | Automatically answer yes to prompts |

**Verify:**

```bash
pvs
```

Displays a summary of Physical Volumes.

```bash
pvdisplay
```

Displays detailed Physical Volume information.

**Important Note:**

Before running `pvcreate`, confirm the target disk is correct and does not contain data you need. It writes LVM metadata and can affect existing storage configurations.

---

## 6. Check Physical Volume Information

**Command:**

```bash
pvs
```

**Purpose:**

Display a summary of all available Physical Volumes.

**Important Output Fields:**

| Field | Explanation |
|---|---|
| PV | Physical Volume device |
| VG | Associated Volume Group |
| Fmt | LVM metadata format |
| Attr | Physical Volume attributes |
| PSize | Total Physical Volume size |
| PFree | Available free space |

**Detailed Information:**

```bash
pvdisplay
```

**Purpose:**

Display detailed information about Physical Volumes.

**Difference:**

- `pvs` = Short summary.
- `pvdisplay` = Detailed information.

</details>

---

<details>
<summary><b>Part 4: Volume Group (VG) Configuration</b></summary>

## 7. Create Volume Group

**Command:**

```bash
vgcreate dba_storage /dev/vdd /dev/vde
```

**Purpose:**

Create a Volume Group named `dba_storage` using two Physical Volumes.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `vgcreate` | Create a new Volume Group |
| `dba_storage` | Volume Group name |
| `/dev/vdd` | First Physical Volume |
| `/dev/vde` | Second Physical Volume |

**Syntax:**

```bash
vgcreate VG_NAME PV1 PV2
```

**Example:**

```bash
vgcreate data_storage /dev/sdb /dev/sdc
```

Combines two Physical Volumes into a Volume Group named `data_storage`.

**LVM Concept:**

A Volume Group (VG) is a storage pool that combines one or more Physical Volumes.

**Storage Structure:**

```text
/dev/vdd ──┐
           |
           ├── dba_storage (VG)
           |
/dev/vde ──┘
```

---

## 8. Check Volume Group Information

**Command 1:**

```bash
vgs
```

**Purpose:**

Display a summary of available Volume Groups.

**Important Output Fields:**

| Field | Explanation |
|---|---|
| VG | Volume Group name |
| #PV | Number of Physical Volumes |
| #LV | Number of Logical Volumes |
| VSize | Total Volume Group size |
| VFree | Available free space |

**Command 2:**

```bash
vgdisplay
```

**Purpose:**

Display detailed Volume Group information.

**Useful Information:**

- VG Name
- VG Size
- Physical Extent Size
- Total Physical Extents
- Free Physical Extents
- Allocated Physical Extents

**Difference:**

- `vgs` = Summary.
- `vgdisplay` = Detailed information.

---

## 9. Check Block Device Information

**Command:**

```bash
blkid
```

**Purpose:**

Display block device attributes, including filesystem UUID and filesystem type.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `blkid` | Display block device attributes |

**Example:**

```bash
blkid /dev/dba_storage/volume_1
```

Displays information about a specific Logical Volume.

**Example Output:**

```text
/dev/mapper/dba_storage-volume_1:
UUID="xxxx-xxxx"
TYPE="xfs"
```

**Important Note:**

Before formatting or mounting a device, check its filesystem information to avoid working on the wrong device.

</details>

---

<details>
<summary><b>Part 5: Logical Volume (LV) Configuration</b></summary>

## 10. Create Logical Volume

**Command:**

```bash
lvcreate -n volume_1 -l 510 dba_storage
```

**Purpose:**

Create a Logical Volume named `volume_1` inside the Volume Group `dba_storage`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `lvcreate` | Create a Logical Volume |
| `-n` | Specify Logical Volume name |
| `volume_1` | Logical Volume name |
| `-l` | Specify size in logical extents |
| `510` | Number of logical extents |
| `dba_storage` | Target Volume Group |

**Important Option Explanation:**

**`-n` = Name**

Used to specify the Logical Volume name.

**`-l` = Logical Extents**

Specifies the size using a number of logical extents.

**`-L` = Size**

Specifies the size using a human-readable size unit.

**Difference Between `-l` and `-L`:**

```bash
# Size using logical extents
lvcreate -n volume_1 -l 510 dba_storage

# Size using 10 GB
lvcreate -n volume_1 -L 10G dba_storage
```

| Option | Meaning |
|---|---|
| `-l 510` | Allocate 510 logical extents |
| `-L 10G` | Allocate 10 GB |

**Important:**

The actual size of 510 extents depends on the Physical Extent size of the Volume Group.

Check with:

```bash
vgdisplay dba_storage
```

Look for:

```text
PE Size
```

**Verify:**

```bash
lvs
```

Displays a summary of Logical Volumes.

```bash
lvdisplay
```

Displays detailed Logical Volume information.

**LVM Storage Structure:**

```text
Physical Volume (PV)
        |
        v
Volume Group (VG)
        |
        v
Logical Volume (LV)
        |
        v
Filesystem
```

</details>

---

<details>
<summary><b>Part 6: Filesystem Configuration</b></summary>

## 11. Create XFS Filesystem

**Command:**

```bash
mkfs.xfs /dev/dba_storage/volume_1
```

**Purpose:**

Create an XFS filesystem on the Logical Volume.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `mkfs` | Make filesystem |
| `.xfs` | Specify XFS filesystem type |
| `/dev/dba_storage/volume_1` | Target Logical Volume |

**What is XFS?**

XFS is a high-performance journaling filesystem commonly used in RHEL-based Linux distributions.

**Syntax:**

```bash
mkfs.xfs DEVICE_NAME
```

**Example:**

```bash
mkfs.xfs /dev/sdb1
```

Creates an XFS filesystem on `/dev/sdb1`.

**Verify:**

```bash
blkid /dev/dba_storage/volume_1
```

**Expected Information:**

```text
TYPE="xfs"
```

**Important Warning:**

Formatting creates a new filesystem and destroys existing filesystem data on the target device. Always verify the device before executing `mkfs.xfs`.

</details>

---

<details>
<summary><b>Part 7: Mount Configuration</b></summary>

## 12. Create Mount Point Directory

**Command:**

```bash
mkdir -p /mnt/dba_storage
```

**Purpose:**

Create the directory that will be used as the mount point.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `mkdir` | Create a directory |
| `-p` | Create parent directories if needed and do not fail if the directory already exists |
| `/mnt/dba_storage` | Target directory |

**Option Explanation:**

`-p` = Parents.

**Example:**

```bash
mkdir -p /mnt/database/storage
```

Creates the directory structure if it does not already exist.

---

## 13. Edit /etc/fstab

**Command:**

```bash
vi /etc/fstab
```

**Purpose:**

Edit the filesystem table used to configure automatic filesystem mounting.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `vi` | Text editor |
| `/etc/fstab` | Filesystem table configuration file |

**Add the Following Entry:**

```text
/dev/mapper/dba_storage-volume_1 /mnt/dba_storage xfs defaults 0 0
```

**fstab Field Explanation:**

| Field | Value | Explanation |
|---|---|---|
| 1 | `/dev/mapper/dba_storage-volume_1` | Device path |
| 2 | `/mnt/dba_storage` | Mount point |
| 3 | `xfs` | Filesystem type |
| 4 | `defaults` | Default mount options |
| 5 | `0` | Dump backup flag |
| 6 | `0` | fsck pass number |

**Understanding `defaults`:**

The `defaults` mount option generally enables standard options such as read-write access, automatic mounting, and execution permissions.

**Important Note:**

Using UUID instead of a device path can make the configuration more robust.

Find UUID:

```bash
blkid /dev/dba_storage/volume_1
```

Example fstab entry:

```text
UUID=YOUR-UUID /mnt/dba_storage xfs defaults 0 0
```

Replace `YOUR-UUID` with the actual UUID returned by `blkid`.

---

## 14. Mount All Filesystems

**Command:**

```bash
mount -a
```

**Purpose:**

Mount all applicable filesystems configured in `/etc/fstab` that are not already mounted.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `mount` | Mount a filesystem |
| `-a` | Mount all applicable fstab entries |

**Important:**

Run this command after editing `/etc/fstab` to test and apply the mount configuration.

If an error appears, fix it before rebooting.

---

## 15. Check Mount Information

**Command:**

```bash
mount | grep dba
```

**Purpose:**

Display mounted filesystem entries containing the keyword `dba`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `mount` | Display mounted filesystems |
| `|` | Pipe output to another command |
| `grep` | Search matching text |
| `dba` | Search keyword |

**Example Output:**

```text
/dev/mapper/dba_storage-volume_1 on /mnt/dba_storage type xfs
```

**Alternative:**

```bash
findmnt /mnt/dba_storage
```

Displays mount information for the specified mount point.

</details>

---

<details>
<summary><b>Part 8: Group Ownership & Permissions</b></summary>

## 16. Change Group Ownership

**Command:**

```bash
chgrp dba_users /mnt/dba_storage/
```

**Purpose:**

Change the group ownership of `/mnt/dba_storage/` to `dba_users`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `chgrp` | Change group ownership |
| `dba_users` | Target group |
| `/mnt/dba_storage/` | Target directory |

**Syntax:**

```bash
chgrp GROUP_NAME FILE_OR_DIRECTORY
```

**Example:**

```bash
chgrp developers /var/www
```

Changes the group ownership of `/var/www` to `developers`.

**Verify:**

```bash
ls -ld /mnt/dba_storage/
```

---

## 17. Change Directory Permissions

**Command:**

```bash
chmod 770 /mnt/dba_storage/
```

**Purpose:**

Set directory permissions to allow full access to the owner and group while denying access to others.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `chmod` | Change file or directory permissions |
| `770` | Permission mode |
| `/mnt/dba_storage/` | Target directory |

**Understanding Linux Permission Numbers:**

| Permission | Value |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

**Understanding 770:**

| Number | Permission | Meaning |
|---|---|---|
| 7 | rwx | Owner: Read, Write, Execute |
| 7 | rwx | Group: Read, Write, Execute |
| 0 | --- | Others: No permissions |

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

**Directory Permission Explanation:**

- `r` = List directory contents.
- `w` = Create, delete, or rename directory entries, subject to other restrictions.
- `x` = Enter or traverse the directory.

**Verify:**

```bash
ls -ld /mnt/dba_storage/
```

**Important Note:**

With `chmod 770`, users who belong to the `dba_users` group can access the directory according to the group's permissions.

</details>

---

<details>
<summary><b>Part 9: Final Verification</b></summary>

Run the following commands to verify the complete configuration.

### 1. Check User Information

```bash
id bob
```

Check UID, GID, and supplementary group membership.

### 2. Check Physical Volumes

```bash
pvs
```

Verify Physical Volume configuration.

### 3. Check Volume Groups

```bash
vgs
```

Verify Volume Group configuration.

### 4. Check Logical Volumes

```bash
lvs
```

Verify Logical Volume configuration.

### 5. Check Block Devices

```bash
blkid
```

Display filesystem types and UUIDs.

### 6. Check Disk Usage

```bash
df -hT
```

**Options:**

| Option | Explanation |
|---|---|
| `-h` | Human-readable size (KB, MB, GB) |
| `-T` | Display filesystem type |

### 7. Check Mount Point

```bash
findmnt /mnt/dba_storage
```

Verify that the Logical Volume is mounted.

### 8. Check Directory Permissions

```bash
ls -ld /mnt/dba_storage/
```

Verify owner, group, and permissions.

**Expected Permission Example:**

```text
drwxrwx--- root dba_users /mnt/dba_storage/
```

### 9. Test Group Access

```bash
sudo -u bob touch /mnt/dba_storage/test.txt
```

**Purpose:**

Test whether user `bob` can create a file in the directory.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `sudo` | Execute a command with another user's privileges |
| `-u` | Specify the target user |
| `bob` | Target username |
| `touch` | Create an empty file |
| `test.txt` | Test filename |

**Important:**

This test assumes `bob` has the correct group membership, the group is active in the command's user context, and the directory ownership and permissions are configured correctly.

</details>

---

<details>
<summary><b>Part 10: Important Command Options Cheat Sheet</b></summary>

## User Management

| Option | Command | Explanation |
|---|---|---|
| `-a` | usermod | Append group membership |
| `-G` | usermod | Specify supplementary groups |

## Package Management

| Option | Command | Explanation |
|---|---|---|
| `-y` | yum | Automatically answer yes |
| `install` | yum | Install package |

## LVM

| Option | Command | Explanation |
|---|---|---|
| `-n` | lvcreate | Specify LV name |
| `-l` | lvcreate | Specify size in logical extents |
| `-L` | lvcreate | Specify size in bytes or units |

## Filesystem & Mounting

| Option | Command | Explanation |
|---|---|---|
| `-p` | mkdir | Create parent directories |
| `-a` | mount | Mount applicable fstab entries |

## Permissions

| Option | Command | Explanation |
|---|---|---|
| `-ld` | ls | List directory information without listing its contents |
| `-R` | chmod/chgrp | Apply changes recursively |

## Disk Information

| Option | Command | Explanation |
|---|---|---|
| `-h` | df | Human-readable sizes |
| `-T` | df | Display filesystem type |

</details>

---

## Part 11: Complete LVM Architecture

```text
       Physical Disks
       /dev/vdd
       /dev/vde
           |
           v
    Physical Volumes
          (PV)
           |
           v
     Volume Group
      dba_storage
          (VG)
           |
           v
     Logical Volume
       volume_1
          (LV)
           |
           v
     XFS Filesystem
           |
           v
   /mnt/dba_storage
           |
           v
    Group Ownership
       dba_users
           |
           v
     Permissions
          770
```

---

## Part 12: Lessons Learned

1. Create Linux groups using `groupadd`.
2. Add users to supplementary groups using `usermod -aG`.
3. Install LVM2 using the package manager.
4. Initialize disks as Physical Volumes.
5. Combine PVs into a Volume Group.
6. Allocate storage using Logical Volumes.
7. Format Logical Volumes with XFS.
8. Configure persistent mounting using `/etc/fstab`.
9. Verify mount points using `findmnt`.
10. Configure group ownership using `chgrp`.
11. Configure directory permissions using `chmod`.
12. Verify storage and access using LVM and Linux commands.

**Learning Objective:**

Understand Linux user and group administration, Logical Volume Manager architecture, filesystem creation, persistent mounting, and Linux directory permission management.

**Environment:** Authorized Linux lab and training environment.