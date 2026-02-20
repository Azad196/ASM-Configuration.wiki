# Introduction to ASM Disk Management

ASM manages storage using:

* Disk Groups
* ASM Disks
* Failgroups

ASM distributes data automatically across disks using striping and mirroring. Disk redundancy ensures data protection against disk failure.

# Disk Redundancy in ASM

Disk redundancy defines how data is mirrored inside a disk group.

When creating a disk group, redundancy level must be specified.

# Types of Redundancy

## External Redundancy

* No mirroring at ASM level
* Protection handled by storage (SAN/RAID)
* Requires minimum 1 disk

Create diskgroup:

<img width="907" height="341" alt="image" src="https://github.com/user-attachments/assets/b37cf3a4-a8ee-43d0-8987-3290d46d54a4" />

## Normal Redundancy

* Two-way mirroring
* Requires minimum 2 failure groups
* Data stored in two copies

Create diskgroup:

<img width="995" height="108" alt="image" src="https://github.com/user-attachments/assets/e535456c-bb77-45ee-be38-121887781e3c" />

## High Redundancy

* Three-way mirroring
* Requires minimum 3 failure groups
* Data stored in three copies

Create diskgroup:

<img width="962" height="117" alt="image" src="https://github.com/user-attachments/assets/f3d64071-ad71-45b7-a651-b5557f7de7a6" />

# Checking Diskgroup Redundancy

