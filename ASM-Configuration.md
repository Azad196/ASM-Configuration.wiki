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

<img width="1161" height="86" alt="image" src="https://github.com/user-attachments/assets/94eaa10c-bc56-4699-9487-bd3cbd218767" />

<img width="1062" height="32" alt="image" src="https://github.com/user-attachments/assets/677ecacb-7e31-4233-bcdd-a41b0c2d1373" />

<img width="1237" height="523" alt="image" src="https://github.com/user-attachments/assets/18cf9ce7-84a8-4298-9fe6-f1c34fe7dec0" />

### Save and close vi editor. Execute the bash profile and check the environment variables
<img width="1157" height="180" alt="image" src="https://github.com/user-attachments/assets/8620a099-01a7-4f61-9cea-fe8907888371" />

## From Root user,

<img width="1228" height="342" alt="image" src="https://github.com/user-attachments/assets/b680a825-9ef0-4c45-bee9-7c2d9e08d0ef" />

### Unzip 19c grid software under grid home 
<img width="1320" height="68" alt="image" src="https://github.com/user-attachments/assets/26f9ceba-2b93-4682-8244-1939a57a34f5" />

<img width="1122" height="36" alt="image" src="https://github.com/user-attachments/assets/25b26f31-e739-46e8-9735-8ec89f9e1839" />

## From Grid user,

### Start the gridSetup.sh which will install grid software
<img width="1137" height="111" alt="image" src="https://github.com/user-attachments/assets/1160202f-c10b-468c-bcf8-4df721387a72" />

<img width="1007" height="312" alt="image" src="https://github.com/user-attachments/assets/b8cfdcaa-4665-4745-ad71-036cf9b64e3e" />

<img width="1006" height="413" alt="image" src="https://github.com/user-attachments/assets/2673a5ec-55ad-4542-841b-ce8e4583f16c" />

<img width="1001" height="663" alt="image" src="https://github.com/user-attachments/assets/d5e47f22-9ade-46c6-b47b-5703d582ad89" />

<img width="1002" height="378" alt="image" src="https://github.com/user-attachments/assets/7dceaf4c-edb6-4210-baed-98075889614e" />

<img width="1006" height="265" alt="image" src="https://github.com/user-attachments/assets/e8512eb8-a747-47c4-9673-1970258732fa" />

<img width="1000" height="245" alt="image" src="https://github.com/user-attachments/assets/3d191457-003a-4026-bfa9-0c82a90c32d2" />

<img width="1005" height="272" alt="image" src="https://github.com/user-attachments/assets/d13d7449-f850-47d7-a12d-a09e7ac92efd" />

<img width="1001" height="316" alt="image" src="https://github.com/user-attachments/assets/2b5c91e4-f4be-4504-a4c6-9f13b00528ce" />

<img width="998" height="322" alt="image" src="https://github.com/user-attachments/assets/b49c69da-5ab8-446d-95fe-7b64f4a03121" />

<img width="1002" height="247" alt="image" src="https://github.com/user-attachments/assets/f865e3b3-2be3-4183-9089-3fe55bca9f76" />

<img width="997" height="243" alt="image" src="https://github.com/user-attachments/assets/6ec19429-ee3e-419e-b4f6-b5923e1641ce" />

<img width="998" height="477" alt="image" src="https://github.com/user-attachments/assets/57f37d6f-cabe-4fbe-ad90-7d60eee31eec" />

<img width="1276" height="88" alt="image" src="https://github.com/user-attachments/assets/f2ea831d-5498-4f54-a69d-8b39274de46d" />

<img width="992" height="306" alt="image" src="https://github.com/user-attachments/assets/6870eb39-9ea5-4340-8e88-46bf8d0d607d" />

<img width="1000" height="367" alt="image" src="https://github.com/user-attachments/assets/9c8b9dc0-1f96-4e1b-883d-8af1d22c5106" />

<img width="998" height="677" alt="image" src="https://github.com/user-attachments/assets/507284d2-50c2-40b2-b6e4-87de85b26263" />

<img width="1267" height="745" alt="image" src="https://github.com/user-attachments/assets/7d36b175-e6d9-4921-ac2e-3dd921abaf2b" />

<img width="1051" height="173" alt="image" src="https://github.com/user-attachments/assets/86486814-41be-447d-a676-ce71a6a41c71" />

<img width="1066" height="402" alt="image" src="https://github.com/user-attachments/assets/fb57fe94-45ad-4eea-879d-357baae8b936" />

<img width="1007" height="313" alt="image" src="https://github.com/user-attachments/assets/b94c5b89-589d-4f4d-b249-8ff1a961768c" />

### Configure ASM Diskgroups

### The grid installer allows you to only create one diskgroup (DATA). We need to start the asmca utility in order to create FRA diskgroup which are required for database installation.

<img width="1017" height="120" alt="image" src="https://github.com/user-attachments/assets/c54abadb-23e6-4840-962c-fd2304e4b200" />

<img width="1180" height="318" alt="image" src="https://github.com/user-attachments/assets/78d0415d-6656-40af-ac88-53102c55bfc5" />

<img width="1185" height="622" alt="image" src="https://github.com/user-attachments/assets/f45f7b7c-7ed9-45df-9366-0fd419d089ab" />

<img width="1186" height="587" alt="image" src="https://github.com/user-attachments/assets/15b39acb-55f1-47e9-b420-39b9953733cf" />

<img width="1186" height="277" alt="image" src="https://github.com/user-attachments/assets/c6e31e62-b805-4f95-9a79-6f0afa2dc7e9" />

# 5. Install Oracle Software

### Edit Oracle user bash profile and put below

## From Oracle user,

<img width="1067" height="92" alt="image" src="https://github.com/user-attachments/assets/a1bb28ed-d6d9-4e7e-8c3a-c2f8426737b6" />

<img width="1228" height="820" alt="image" src="https://github.com/user-attachments/assets/f1744bcb-b6d2-4e6c-8bf1-dea365a95bd4" />

### Execute the Bash_Profile
<img width="1050" height="232" alt="image" src="https://github.com/user-attachments/assets/78f4efd2-094b-4c60-a027-fd09939e4a75" />

## From Root user,

### Unzip the Oracle software
<img width="1157" height="382" alt="image" src="https://github.com/user-attachments/assets/2a83e1da-d5a9-4c7a-9f19-ddd9f372939c" />

<img width="1102" height="31" alt="image" src="https://github.com/user-attachments/assets/638e5b1b-e2be-469a-b558-577b4aa77834" />

## From Oracle user,
<img width="1038" height="76" alt="image" src="https://github.com/user-attachments/assets/238526ae-1875-4256-840f-01b6d12984ab" />

<img width="1000" height="322" alt="image" src="https://github.com/user-attachments/assets/634d57c6-6950-4b53-ba71-476f72dd501c" />

<img width="997" height="288" alt="image" src="https://github.com/user-attachments/assets/b88c46f4-aefc-4040-bfa0-2a2564f12a2d" />

<img width="998" height="302" alt="image" src="https://github.com/user-attachments/assets/86064a6e-1639-4006-a8b3-b51e837fbd75" />

<img width="997" height="272" alt="image" src="https://github.com/user-attachments/assets/a85cb896-06c9-4006-afcc-ae5fb85eee07" />

<img width="1002" height="281" alt="image" src="https://github.com/user-attachments/assets/1f037e63-1e1d-45af-b00c-ce8e72386a8f" />

<img width="1002" height="345" alt="image" src="https://github.com/user-attachments/assets/26d66b92-777e-4e4b-9c52-7e92f574cbf4" />

<img width="1002" height="376" alt="image" src="https://github.com/user-attachments/assets/b364cb51-e80b-408c-b3d4-4d70474f8776" />

<img width="1002" height="292" alt="image" src="https://github.com/user-attachments/assets/7ce5f53e-1127-4cab-a991-e3876905e0af" />

<img width="1002" height="312" alt="image" src="https://github.com/user-attachments/assets/98a2a244-e106-4265-a4fe-2ffe464e7c52" />

<img width="1000" height="316" alt="image" src="https://github.com/user-attachments/assets/45d76d0a-9173-4019-81f8-efed9d457b07" />

<img width="998" height="316" alt="image" src="https://github.com/user-attachments/assets/6223de8f-5690-46ff-b8a4-42d4e50cb941" />

<img width="1002" height="261" alt="image" src="https://github.com/user-attachments/assets/2d823238-b9fb-47ce-8884-50f1286169a6" />

<img width="997" height="392" alt="image" src="https://github.com/user-attachments/assets/c61a40be-272f-43d5-ad5e-60c53f812c5d" />

<img width="1001" height="328" alt="image" src="https://github.com/user-attachments/assets/aab37544-94fc-4b1e-858a-ae5734599dbd" />

<img width="997" height="323" alt="image" src="https://github.com/user-attachments/assets/5e80354d-20d7-4f84-9a4c-736d154361b0" />

<img width="998" height="267" alt="image" src="https://github.com/user-attachments/assets/eca5d0c8-f885-4f4a-b13d-6096e1f26f44" />

<img width="997" height="682" alt="image" src="https://github.com/user-attachments/assets/5bb94212-550c-4d07-81f5-a50eb344cefa" />

<img width="997" height="376" alt="image" src="https://github.com/user-attachments/assets/1aba2d44-90bd-411f-86d4-b21aa5cf01ff" />

<img width="1232" height="462" alt="image" src="https://github.com/user-attachments/assets/931c6601-6e27-4e52-ab88-dede14fdb67b" />

<img width="1363" height="598" alt="image" src="https://github.com/user-attachments/assets/bcbade1b-ef8b-4973-8e5c-03913a7fde5c" />

<img width="998" height="358" alt="image" src="https://github.com/user-attachments/assets/22258449-ad9e-4a3c-a63d-5a38527ab9c6" />
