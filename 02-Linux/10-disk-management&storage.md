Here is the breakdown of Linux storage management. In the cloud era, you might rely on EBS or managed disks, but understanding what happens *inside* the OS is critical when you need to resize a database volume without downtime or recover a corrupted boot sector.

-----

### **Disk Identification**

Before you touch anything, you need to identify what you are working with. Using the wrong identifier can lead to formatting the wrong drive, which is a resume-generating event.

  * **`lsblk` (List Block Devices)**: This is your first stop. It provides a beautiful tree view of your storage devices, showing disks, partitions, and where they are mounted.
      * *Example:* `lsblk` quickly shows you that your new 100GB disk shows up as `sdb` but has no partitions yet.
  * **`fdisk -l`**: This gives you the nitty-gritty details: sector sizes, disk identifiers, and partition table types (DOS vs. GPT).
  * **`blkid`**: This prints the Universally Unique Identifier (UUID) for your block devices.
      * *Pro Tip:* **Never** mount disks by their name (like `/dev/sdb1`) in configuration files. If you plug in a USB drive or change the slot order, `sdb` might become `sdc`. UUIDs never change. Always use UUIDs for persistent configuration.

### **Creating Partitions**

Raw disks generally need to be partitioned before use.

  * **`fdisk`**: The classic, interactive, menu-driven tool. It’s great for quick tasks on standard disks (under 2TB).
      * *Workflow:* You run `fdisk /dev/sdb`, then type `n` (new partition), `p` (primary), accept defaults for size, and `w` (write changes).
  * **`parted`**: The modern, scriptable alternative. It handles GPT partition tables (required for disks larger than 2TB) much better than `fdisk`.
      * *Example:* `parted -s /dev/sdb mklabel gpt mkpart primary ext4 0% 100%`. This single command formats the whole disk non-interactively, which is perfect for automation scripts.

### **Filesystem Creation (`mkfs`)**

A partition is just a container; it needs a filesystem structure (like the shelves in a warehouse) to actually hold files.

  * **`mkfs` (Make Filesystem)**: This is actually a wrapper for filesystem-specific commands like `mkfs.ext4`, `mkfs.xfs`, or `mkfs.btrfs`.
      * *Example:* `mkfs.ext4 /dev/sdb1`. This initializes the partition with the standard Linux ext4 filesystem.

### **Mounting and Persistence**

Linux does not automatically assign drive letters like "D:". You must "mount" the storage to a specific folder in your directory tree.

  * **`mount`**: Attaches the device to a directory.
      * *Example:* `mount /dev/sdb1 /mnt/data`. Now, anything you write to `/mnt/data` is actually physically stored on that second disk.
  * **`umount`**: Detaches it. You **cannot** unmount a disk if any user or process is currently inside that directory. If you get a "device is busy" error, use `lsof` to find the culprit.

**The Critical "Gotcha": Persistence**
The `mount` command is temporary. If you reboot the server, the mount disappears. To make it permanent, you must edit **`/etc/fstab`**.

  * *Example entry in /etc/fstab:*
    ```text
    UUID=a1b2c3d4-1234...  /mnt/data  ext4  defaults  0  0
    ```
    (Note the use of UUID here\!)

### **LVM (Logical Volume Manager)**

In enterprise environments, we rarely partition disks directly anymore. We use LVM. It adds an abstraction layer that allows you to resize storage on the fly.

Think of LVM in three layers:

1.  **Physical Volume (PV)**: The raw physical disk or partition.
      * *Command:* `pvcreate /dev/sdb` (Initializes the disk for LVM).
2.  **Volume Group (VG)**: A pool of storage created by combining one or more PVs. It’s like a big bucket of storage space.
      * *Command:* `vgcreate app_data_vg /dev/sdb`.
3.  **Logical Volume (LV)**: The virtual partition you carve out of the Volume Group. This is what you actually format and mount.
      * *Command:* `lvcreate -n logs_lv -L 10G app_data_vg`.

**Why use LVM?**
Imagine your `/var/log` partition is full.

  * **Without LVM:** You have to buy a bigger disk, copy all data, and downtime the server.
  * **With LVM:** You plug in a new disk, add it to the Volume Group (`vgextend`), and then extend the Logical Volume (`lvextend`) and the filesystem (`resize2fs`) while the server is **still running**.

