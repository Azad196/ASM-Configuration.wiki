# Oracle 19c Installation on Linux with ASM in Standalone database

## Installation oracle Linux 7.9 (OLE7.9.iso)

## Steps

`1. Prerequisites`
`2. Configure Oracle ASM`
`3. Install Grid Software`
`4. Configure ASM Diskgroups`
`5. Install Oracle Software`
`6. DBCA Create Database on ASM`

# 1. Prerequisites

## From Root user,

### Install the below packages,
<img width="958" height="27" alt="image" src="https://github.com/user-attachments/assets/f9f9b92f-4f70-4686-9985-4df53560937b" />

<img width="925" height="27" alt="image" src="https://github.com/user-attachments/assets/c878d742-414c-4b50-a79b-1c51ba2f4be6" />

<img width="1005" height="30" alt="image" src="https://github.com/user-attachments/assets/ea5ee971-d807-4909-b1fa-b272a0da203e" />

### Add below OS groups,
<img width="1001" height="68" alt="image" src="https://github.com/user-attachments/assets/8576d261-7280-4f75-8603-f3338ad5d6f6" />

### Add asmdba as secondary group to Oracle user,
<img width="906" height="22" alt="image" src="https://github.com/user-attachments/assets/5adc6393-67e8-436e-b707-bc4d74b79b94" />

### Create Grid User
<img width="1132" height="32" alt="image" src="https://github.com/user-attachments/assets/86c6c9aa-9a3f-4cd3-9cac-091f1f2fd620" />

### Change the password for Oracle and Grid user
<img width="1015" height="290" alt="image" src="https://github.com/user-attachments/assets/caf50dbc-5f46-477b-b99f-d5230d2e0817" />

### Create the Directories for Oracle Database installation
<img width="1118" height="75" alt="image" src="https://github.com/user-attachments/assets/6f0b3ea5-3656-4905-8ef0-ff0f129b7fdc" />

### Create the Directories for Oracle Grid installation
<img width="1060" height="98" alt="image" src="https://github.com/user-attachments/assets/dd84c8b4-fc06-4ab7-a5b4-fe985bbec42c" />

# 2. Configure Oracle ASM

### Let us configure Oracle ASM
<img width="1088" height="385" alt="image" src="https://github.com/user-attachments/assets/1e7ea639-8d21-4896-9457-c0253640fc24" />

### Load / initiate Oracle ASM
<img width="1007" height="162" alt="image" src="https://github.com/user-attachments/assets/c04dbf2b-b894-4931-9123-9d0c3f31fd91" />

### Add 30GB  Harddisk
<img width="1035" height="36" alt="image" src="https://github.com/user-attachments/assets/e7821707-c0ed-47f0-9db0-b3ff60ba5032" />

<img width="1566" height="760" alt="image" src="https://github.com/user-attachments/assets/058b8108-7048-426b-9d55-c0d5d62cd80e" />

<img width="1365" height="591" alt="image" src="https://github.com/user-attachments/assets/718c7dd0-6ea7-4c38-82ac-dca982d72ba0" />

<img width="1278" height="495" alt="image" src="https://github.com/user-attachments/assets/478ae6e4-deb6-4864-a54e-6d0d6326c26d" />

<img width="950" height="357" alt="image" src="https://github.com/user-attachments/assets/9b0d866a-96e6-4c5e-9538-a2945ef28a95" />

<img width="973" height="462" alt="image" src="https://github.com/user-attachments/assets/a78484cb-472a-423d-a350-7d6946178208" />

<img width="1052" height="222" alt="image" src="https://github.com/user-attachments/assets/62e4da22-a2db-40f9-8593-9596e70d6535" />

### Start virtual machine and login as root user to format the newly added disk
<img width="1268" height="765" alt="image" src="https://github.com/user-attachments/assets/e19982d0-4a75-4966-a044-4ed48c776f6f" />

### In the above output the/dev/sdb is not yet formatted. Let's create 2 partitions on sdb
<img width="1133" height="262" alt="image" src="https://github.com/user-attachments/assets/58247e6f-ffda-4d7f-8e3a-62248f0305fd" />

<img width="1243" height="768" alt="image" src="https://github.com/user-attachments/assets/7812b1ad-3d88-443b-8e32-57bae5704a15" />

# 3. Create separate ASM Disk for each partition

<img width="1010" height="286" alt="image" src="https://github.com/user-attachments/assets/40752c77-3aaa-4b5c-a919-fc53d2c9611f" />

To check asm disks
<img width="1158" height="202" alt="image" src="https://github.com/user-attachments/assets/c72f0f0a-572f-4586-b64a-1b05b05eca70" />

# 4. Install Grid Software

### Edit Grid user Bash_Profile but take .bash_profile backup before editing it

## From Grid user,

<img width="1035" height="31" alt="image" src="https://github.com/user-attachments/assets/e49af7cc-0274-4892-aeb1-bd5f14ae75cd" />
