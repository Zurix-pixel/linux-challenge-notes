
# Linux User Group & LVM Storage Management

<details>
<summary><b>Part 1: Linux Group Management</b></summary>

### 1. Create Group

```bash
groupadd dba_users
```

**Purpose:** Create a new Linux group.

### 2. Add User to Group

```bash
usermod -aG dba_users bob
```

**Options:**
- `-a` = Append additional group.
- `-G` = Specify supplementary groups.

### 3. Check User Information

```bash
id bob
```

**Purpose:** Display UID, GID and group membership.

</details>

<details>
<summary><b>Part 2: Install LVM Package</b></summary>

### 4. Install LVM2

```bash
yum install -y lvm2
```

**Options:**
- `install` = Install package.
- `-y` = Automatically confirm installation.
- `lvm2` = Package name.

</details>

<details>
<summary><b>Part 3: LVM Storage Configuration</b></summary>

### 5. Create Physical Volumes

```bash
pvcreate /dev/vdd
pvcreate /dev/vde
```

**Purpose:** Initialize disks as Physical Volumes.

### 6. Create Volume Group

```bash
vgcreate dba_storage /dev/vdd /dev/vde
```

**Purpose:** Combine PVs into one Volume Group.

### 7. Check Volume Groups

```bash
vgs
vgdisplay
```

**Purpose:** Display VG information.

### 8. Create Logical Volume

```bash
lvcreate -n volume_1 -l 510 dba_storage
```

**Options:**
- `-n` = Logical Volume name.
- `-l` = Size in logical extents.
- `510` = Number of extents.

</details>

<details>
<summary><b>Part 4: Filesystem Configuration</b></summary>

### 9. Create XFS Filesystem

```bash
mkfs.xfs /dev/dba_storage/volume_1
```

**Purpose:** Format the Logical Volume with XFS.

</details>

<details>
<summary><b>Part 5: Mount Configuration</b></summary>

### 10. Create Mount Directory

```bash
mkdir -p /mnt/dba_storage
```

### 11. Edit fstab

```bash
vi /etc/fstab
```

Add:

```text
/dev/mapper/dba_storage-volume_1 /mnt/dba_storage xfs defaults 0 0
```

### 12. Mount All

```bash
mount -a
```

### 13. Verify Mount

```bash
mount | grep dba
```

</details>

<details>
<summary><b>Part 6: Group Ownership & Permissions</b></summary>

### 14. Change Group Ownership

```bash
chgrp dba_users /mnt/dba_storage/
```

### 15. Change Permissions

```bash
chmod 770 /mnt/dba_storage/
```

**Permission Breakdown:**

- `7` = Owner (rwx)
- `7` = Group (rwx)
- `0` = Others (---)

</details>

<details>
<summary><b>Part 7: Final Verification</b></summary>

```bash
id bob
pvs
vgs
lvs
blkid
df -hT
findmnt /mnt/dba_storage
ls -ld /mnt/dba_storage/
```

</details>
