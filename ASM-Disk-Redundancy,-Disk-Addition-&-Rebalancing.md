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

<img width="935" height="223" alt="image" src="https://github.com/user-attachments/assets/0f4c1ecd-61b7-4752-bbb6-3f002b98a270" />

TYPE column shows:

* EXTERN
* NORMAL
* HIGH

# Disk Addition in ASM

Disks can be added online without downtime.

## Add Disk to Diskgroup

<img width="1045" height="58" alt="image" src="https://github.com/user-attachments/assets/70f620d5-9de8-4624-a8bd-75b70c20a425" />

## Add Multiple Disks

<img width="1011" height="82" alt="image" src="https://github.com/user-attachments/assets/4907fb36-2695-41d9-a042-218a9f99baa1" />

## Add Disk with Name

<img width="1027" height="77" alt="image" src="https://github.com/user-attachments/assets/5adabfb9-31ca-4395-b83e-818d799aa6a6" />

# Rebalancing in ASM

When disks are:

* Added
* Dropped
* Resized

ASM automatically redistributes data across disks. This process is called Rebalancing.

Rebalancing ensures:

* Even data distribution
* Improved performance
* Maintained redundancy

# Monitoring Rebalancing

## Check Rebalance Operation

<img width="966" height="168" alt="image" src="https://github.com/user-attachments/assets/b466197e-1f0e-49ee-bd93-5e08db97aed4" />

## Check Diskgroup Usage

<img width="951" height="222" alt="image" src="https://github.com/user-attachments/assets/4527c05b-1ffc-48f2-87c4-5012875f815e" />

# Rebalance Power

Rebalance power controls speed of rebalancing.

Range: 0–1024

Higher power → Faster rebalance → More CPU usage

## Set Rebalance Power During Disk Add

<img width="967" height="77" alt="image" src="https://github.com/user-attachments/assets/7f73810e-00f0-4620-ae6a-fd589c120344" />

## Modify Rebalance Power

<img width="962" height="62" alt="image" src="https://github.com/user-attachments/assets/e4cea2d8-4ecf-4edc-ab4d-21a5a02b34a2" />

# Dropping Disk from Diskgroup

## Drop Disk

<img width="916" height="56" alt="image" src="https://github.com/user-attachments/assets/0cd61269-138a-4c05-8fe0-05ec8f442c41" />

Rebalancing starts automatically.

## Drop Disk Force (If Disk Failed)

<img width="933" height="65" alt="image" src="https://github.com/user-attachments/assets/eea8f7ba-a814-4780-8ecb-f2e4f4c109c8" />

# Checking ASM Disks

<img width="1122" height="231" alt="image" src="https://github.com/user-attachments/assets/f383ec9b-2ecf-4ec1-8907-0c64065b32d5" />

State values:

* NORMAL
* OFFLINE
* FAILED

