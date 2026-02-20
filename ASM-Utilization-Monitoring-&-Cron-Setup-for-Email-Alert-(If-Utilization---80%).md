# Introduction to ASM

Oracle Automatic Storage Management (ASM) is Oracle’s volume manager and file system designed specifically for Oracle Database files.

ASM manages:

* Datafiles
* Redo logs
* Control files
* Temp files
* Flash Recovery Area

ASM organizes storage into:

* Disk Groups
* Disks
* Failgroups

Monitoring ASM utilization is critical to prevent database outages due to diskgroup space exhaustion.

# Checking ASM Diskgroup Utilization

Connect to ASM instance:

<img width="1062" height="327" alt="image" src="https://github.com/user-attachments/assets/28c35ea2-83b7-40f5-8fa3-e4e2151cbe24" />

## Basic Diskgroup Usage Query

<img width="1352" height="157" alt="image" src="https://github.com/user-attachments/assets/4d47b406-18ec-4498-8195-ae6ecbe20c97" />

This shows:

* Total space
* Free space
* Used percentage

## Checking Individual Disk Usage

<img width="1041" height="223" alt="image" src="https://github.com/user-attachments/assets/0f77eef2-5f37-4d39-a269-b4334d62c884" />

## Checking from Database Instance

If connected to DB (not ASM instance):

<img width="1352" height="155" alt="image" src="https://github.com/user-attachments/assets/39a1d280-8321-44b5-8dea-4565f450f3ae" />

# Why ASM Utilization Monitoring is Important

If diskgroup reaches 100%:

* Database hangs
* Cannot extend datafiles
* Archiver process stops
* Database may crash

Industry best practice:

* Alert at 75%
* Critical at 80–85%

# Shell Script for ASM Monitoring

Create a shell script:

As we have already created directory of '/u03/crontab/scripts', in this directory creating new file

<img width="1022" height="72" alt="image" src="https://github.com/user-attachments/assets/cc11983d-a63c-47f9-905e-f61bed24e343" />

Script Content

<img width="956" height="818" alt="image" src="https://github.com/user-attachments/assets/b1d601d5-1a7d-41bc-8e01-68331eff1fdd" />

Make it executable:

<img width="1032" height="143" alt="image" src="https://github.com/user-attachments/assets/c9b4a160-541b-46e0-b942-b395ec229966" />

# Testing the Script

Run manually:

<img width="1053" height="73" alt="image" src="https://github.com/user-attachments/assets/0e2926ab-706d-4f88-9a57-20fd52fe59a5" />

If usage > 80%, mail will be triggered.

# Cron Setup for Automated Monitoring

Edit crontab for oracle user:

<img width="922" height="32" alt="image" src="https://github.com/user-attachments/assets/b15e80e0-4953-4b30-9336-e6bb0e13853b" />

## Run Every 30 Minutes

<img width="967" height="241" alt="image" src="https://github.com/user-attachments/assets/23f038d7-e6f0-4042-a1c1-68199babd47b" />

<img width="958" height="98" alt="image" src="https://github.com/user-attachments/assets/a4910aa8-4e7f-4563-986b-c23ee893507a" />

## Run every 1 Hour

<img width="955" height="192" alt="image" src="https://github.com/user-attachments/assets/ba1351fb-915d-44f6-bc0d-e4317eb82fb2" />

<img width="958" height="98" alt="image" src="https://github.com/user-attachments/assets/f761bff8-ab3c-413a-bb60-f14c52c47a3c" />
