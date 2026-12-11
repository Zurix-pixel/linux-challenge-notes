# Linux User Group Management & LVM Storage Configuration

**Category:** Linux System Administration  
**Topics:** User Management, Linux Groups, LVM, Filesystem, Mounting, Permissions  
**Environment:** RHEL / CentOS / Rocky Linux / AlmaLinux

---

# Part 1: Linux Group Management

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
| `groupadd` | Command used to create a new group |
| `dba_users` | Name of the group to create |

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

---

## 2. Add a User to a Group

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
| `-a` | Append the user to additional groups |
| `-G` | Specify supplementary groups |
| `dba_users` | Target group |
| `bob` | Username to modify |

**Important: `-aG` Explanation**

- `-a` = Append. Keep existing supplementary group memberships.
- `-G` = Specify supplementary groups.

**Why use `-aG` instead of `-G`?**

```bash
usermod -G dba_users bob
```

Using `-G` without `-a` replaces the user's existing supplementary group list with the specified list.

Therefore, `-aG` is generally safer when adding a user to an additional group.

**Verify:**

```bash
id bob
```

---

## 3. Check User Information

**Command:**

```bash
id bob
```

**Purpose:**

Display the UID, primary GID, and supplementary groups of user `bob`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `id` | Display user and group identity information |
| `bob` | Target username |

**Example Output:**

```text
uid=1001(bob) gid=1001(bob) groups=1001(bob),1002(dba_users)
```

**Important Fields:**

- `uid` = User ID
- `gid` = Primary Group ID
- `groups` = All group memberships

---

# Part 2: Install LVM Package

## 4. Install LVM2

**Command:**

```bash
yum install -y lvm2
```

**Purpose:**

Install the Logical Volume Manager (LVM2) package.

LVM allows Linux administrators to manage storage using Physical Volumes (PV), Volume Groups (VG), and Logical Volumes (LV).

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `yum` | Package management tool |
| `install` | Install a package |
| `-y` | Automatically answer yes to confirmation prompts |
| `lvm2` | Package name |

**Important: `-y` Explanation**

- `-y` = Assume yes for package installation confirmation.
- Without `-y`, the package manager may ask for confirmation.

**Example:**

```bash
yum install lvm2
```

---

# Part 3: LVM Storage Configuration

## LVM Architecture

LVM consists of three main components:

| Component | Full Name | Description |
|---|---|---|
| PV | Physical Volume | Physical disk or partition initialized for LVM |
| VG | Volume Group | Storage pool containing one or more PVs |
| LV | Logical Volume | Virtual storage volume allocated from a VG |

**Storage Flow:**

```text
/dev/vdd ──┐
           ├── Physical Volumes (PV)
 /dev/vde ─┘
                 |
                 v
          Volume Group (VG)
             dba_storage
                 |
                 v
          Logical Volume (LV)
             volume_1
                 |
                 v
           XFS Filesystem
                 |
                 v
          /mnt/dba_storage
```

---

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
| `pvcreate` | Initialize a disk or partition for LVM |
| `/dev/vdd` | Target block device |

**Command 2:**

```bash
pvcreate /dev/vde
```

**Purpose:**

Initialize `/dev/vde` as another LVM Physical Volume.

**Important:**

Before running `pvcreate`, verify the target disks carefully. Initializing a disk for LVM can overwrite existing storage metadata.

**Verify:**

```bash
pvs
```

Displays Physical Volume information.

---

## 6. Create Volume Group (VG)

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
| `dba_storage` | Name of the Volume Group |
| `/dev/vdd` | First Physical Volume |
| `/dev/vde` | Second Physical Volume |

**Syntax:**

```bash
vgcreate VG_NAME PV1 PV2
```

**Concept:**

The two Physical Volumes are combined into one logical storage pool.

**Verify:**

```bash
vgs
```

Displays a summary of Volume Groups.

---

## 7. Check Volume Groups

**Command:**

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
| VSize | Total VG size |
| VFree | Available free space |

**Additional Command:**

```bash
vgdisplay
```

**Purpose:**

Display detailed information about Volume Groups.

**Difference:**

- `vgs` = Short summary.
- `vgdisplay` = Detailed information.

---

## 8. Check Block Device Information

**Command:**

```bash
blkid
```

**Purpose:**

Display block device attributes, including filesystem UUIDs and filesystem types.

**Example Output:**

```text
/dev/mapper/dba_storage-volume_1:
UUID="xxxx-xxxx"
TYPE="xfs"
```

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `blkid` | Display block device attributes |
| No additional option | Lists detected block devices |

**Useful Option:**

```bash
blkid /dev/dba_storage/volume_1
```

Displays information about a specific logical volume.

---

## 9. Create Logical Volume (LV)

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
| `-n` | Specify the Logical Volume name |
| `volume_1` | Name of the new LV |
| `-l` | Specify size using logical extents |
| `510` | Number of extents to allocate |
| `dba_storage` | Target Volume Group |

**Important: `-n` vs `-l`**

- `-n` = Name.
- `-l` = Size in logical extents.
- `-L` (uppercase) = Size in bytes, usually specified using units such as `G` or `M`.

**Example using extents:**

```bash
lvcreate -n volume_1 -l 510 dba_storage
```

**Example using gigabytes:**

```bash
lvcreate -n volume_1 -L 10G dba_storage
```

**Important:**

The actual size of 510 extents depends on the VG's extent size. Check it with:

```bash
vgdisplay dba_storage
```

Look for `PE Size`.

**Verify:**

```bash
lvs
```

Displays Logical Volume information.

---

# Part 4: Filesystem Configuration

## 10. Create XFS Filesystem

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
| `.xfs` | Specify XFS filesystem |
| `/dev/dba_storage/volume_1` | Target Logical Volume |

**What is XFS?**

XFS is a high-performance journaling filesystem commonly used in RHEL-based Linux distributions.

**Verify:**

```bash
blkid /dev/dba_storage/volume_1
```

Expected filesystem type:

```text
TYPE="xfs"
```

**Warning:**

Formatting creates a new filesystem and destroys existing filesystem data on the target volume.

---

# Part 5: Mount Configuration

## 11. Edit /etc/fstab

**Command:**

```bash
vi /etc/fstab
```

**Purpose:**

Edit the filesystem table used to configure automatic filesystem mounting.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `vi` | Open the Vi text editor |
| `/etc/fstab` | Filesystem mount configuration file |

**Add this entry:**

```text
/dev/mapper/dba_storage-volume_1 /mnt/dba_storage xfs defaults 0 0
```

**fstab Field Explanation:**

| Field | Value | Explanation |
|---|---|---|
| 1 | `/dev/mapper/dba_storage-volume_1` | Device or filesystem source |
| 2 | `/mnt/dba_storage` | Mount point |
| 3 | `xfs` | Filesystem type |
| 4 | `defaults` | Default mount options |
| 5 | `0` | Dump backup flag |
| 6 | `0` | Disable fsck pass for this filesystem |

**Important:**

The mount-point directory must exist before mounting.

Create it first:

```bash
mkdir -p /mnt/dba_storage
```

**Why `-p`?**

- `-p` = Create parent directories if needed.
- Does not report an error if the directory already exists.

---

## 12. Mount All Filesystems

**Command:**

```bash
mount -a
```

**Purpose:**

Mount all filesystems configured in `/etc/fstab` that are not already mounted, subject to their mount options.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `mount` | Mount a filesystem |
| `-a` | Mount all applicable entries in `/etc/fstab` |

**Important:**

If there is an error in `/etc/fstab`, the mount operation may fail. Check the error message before rebooting.

**Verify:**

```bash
findmnt /mnt/dba_storage
```

---

## 13. Check Mount Information

**Command:**

```bash
mount | grep dba
```

**Purpose:**

Display mounted filesystems and filter results containing the word `dba`.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `mount` | Display mounted filesystems |
| `|` | Pipe output to another command |
| `grep` | Search for matching text |
| `dba` | Search keyword |

**Example:**

```bash
mount | grep dba
```

**Expected Result:**

A mounted filesystem entry containing:

```text
/dev/mapper/dba_storage-volume_1 on /mnt/dba_storage type xfs
```

---

# Part 6: Group Ownership & Permissions

## 14. Change Group Ownership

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

**Verify:**

```bash
ls -ld /mnt/dba_storage/
```

---

## 15. Change Directory Permissions

**Command:**

```bash
chmod 770 /mnt/dba_storage/
```

**Purpose:**

Set directory permissions to allow full access for the owner and group while denying access to others.

**Command Breakdown:**

| Component | Explanation |
|---|---|
| `chmod` | Change file or directory permissions |
| `770` | Permission mode |
| `/mnt/dba_storage/` | Target directory |

**Understanding 770:**

| Number | Permission | Meaning |
|---|---|---|
| 7 | rwx | Owner: Read, Write, Execute |
| 7 | rwx | Group: Read, Write, Execute |
| 0 | --- | Others: No permissions |

**Permission Calculation:**

| Permission | Value |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

Therefore:

```text
7 = 4 + 2 + 1 = rwx
7 = 4 + 2 + 1 = rwx
0 = 0 + 0 + 0 = ---
```

**Result:**

```text
drwxrwx---
```

**Important:**

For directories:
- `r` = List directory contents.
- `w` = Create, delete, and rename entries (subject to other restrictions).
- `x` = Enter/traverse the directory.

---

# Part 7: Final Verification

Run these commands to verify the complete configuration.

```bash
# Check user group membership
id bob

# Check physical volumes
pvs

# Check volume groups
vgs

# Check logical volumes
lvs

# Check block device information
blkid

# Check filesystem
df -hT

# Check mount point
findmnt /mnt/dba_storage

# Check directory ownership and permissions
ls -ld /mnt/dba_storage/
```

---

# Part 8: Complete Command Summary

| Command | Purpose |
|---|---|
| `groupadd` | Create a group |
| `usermod -aG` | Add user to supplementary group |
| `id` | Check user and group information |
| `yum install -y` | Install package |
| `pvcreate` | Create Physical Volume |
| `vgcreate` | Create Volume Group |
| `pvs` | Display Physical Volumes |
| `vgs` | Display Volume Groups |
| `blkid` | Display block device information |
| `vgdisplay` | Display detailed VG information |
| `lvcreate` | Create Logical Volume |
| `lvs` | Display Logical Volumes |
| `mkfs.xfs` | Create XFS filesystem |
| `vi` | Edit configuration files |
| `mkdir -p` | Create directories |
| `mount -a` | Mount applicable fstab entries |
| `mount` | Display mounted filesystems |
| `grep` | Search matching text |
| `chgrp` | Change group ownership |
| `chmod` | Change permissions |
| `df -hT` | Display disk usage and filesystem type |
| `findmnt` | Display filesystem mount information |

---

# Part 9: Important Notes & Lessons Learned

1. Create the Linux group before assigning users to it.
2. Use `usermod -aG` to preserve existing supplementary group memberships.
3. Initialize disks as PVs before creating a VG.
4. Create a VG before creating an LV.
5. Format the LV with a filesystem before mounting it.
6. Create the mount-point directory before mounting.
7. Configure `/etc/fstab` for persistent mounting.
8. Use `chgrp` and `chmod` to configure directory access.

**LVM Workflow:**

```text
Physical Disk
     |
     v
Physical Volume (PV)
     |
     v
Volume Group (VG)
     |
     v
Logical Volume (LV)
     |
     v
Filesystem (XFS)
     |
     v
Mount Point
     |
     v
Permissions & Group Ownership
```

**Learning Objective:**

Understand Linux user/group management, LVM storage provisioning, XFS filesystem creation, persistent mounting, and directory permission management.