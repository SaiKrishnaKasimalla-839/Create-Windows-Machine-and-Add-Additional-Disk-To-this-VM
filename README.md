🚀 Azure Task Revision Notes
Create Windows VM & Add Additional Disk
📌 Objective

Learn how to:

✅ Create a Windows Virtual Machine
✅ Connect using RDP
✅ Add Additional Managed Disk
✅ Initialize & Format Disk
✅ Verify New Storage Drive

🧠 Core Concept
What is a Disk?

A disk is a storage device used to store:

Operating System
Applications
Files
Databases
Backups
☁️ Azure VM Disk Architecture
Azure Virtual Machine
│
├── OS Disk (C:)
│     └── Windows Operating System
│
├── Temporary Disk (D:)
│     └── Temporary Azure Storage
│
└── Data Disk (F:)
      └── Extra Storage
🔥 Types of Disks
Disk Type	Purpose
OS Disk	Stores Windows OS
Temporary Disk	Temporary Azure Storage
Data Disk	Extra User Storage
🏗️ Step 1: Create Windows VM
Navigate
Azure Portal
   ↓
Virtual Machines
   ↓
Create
⚙️ VM Configuration
Setting	Value
VM Name	ForExtraDisk
Image	Windows Server 2022
Size	Standard_B1s
Username	azureuser
Password	Strong Password
Inbound Port	RDP (3389)
🌐 Internal Working
Azure Resources Allocated
        ↓
Virtual Network Created
        ↓
Public IP Assigned
        ↓
OS Disk Attached
        ↓
Windows Server Installed
        ↓
VM Ready
✅ Final Step
Review + Create
        ↓
Create
🔗 Step 2: Connect to VM Using RDP
Navigate
VM
 ↓
Connect
 ↓
RDP
Steps
1. Download RDP File
Click Download RDP File
2. Open RDP File
Double click downloaded file
3. Enter Credentials
Field	Value
Username	azureuser
Password	VM Password
4. Login to Windows VM
Remote Desktop Session Opens
🧠 Internal Working of RDP
Your Computer
      ↓
Internet
      ↓
Azure Public IP
      ↓
Port 3389
      ↓
Windows VM
💾 Step 3: Add Additional Disk
Navigate
VM
 ↓
Disks
 ↓
Create and Attach New Disk
⚙️ Disk Configuration
Setting	Value
Disk Name	ExtraDisk
Size	4 GB
Storage Type	Standard SSD
Click
Apply
🧠 Internal Working
Azure Managed Disk Created
          ↓
Disk Attached to VM
          ↓
Windows Detects New Hardware
🖥️ Step 4: Open Disk Management

Inside Windows VM:

Press
Windows + R
Type
diskmgmt.msc
Click
OK
🧠 What is Disk Management?

Disk Management is a Windows tool used to:

✅ Create partitions
✅ Format disks
✅ Assign drive letters
✅ Manage storage devices

🔄 Step 5: Rescan Disks
Navigate
Disk Management
    ↓
Action
    ↓
Rescan Disks
📦 New Disk Appears
Disk 2 → Unallocated
Meaning
Status	Meaning
Online	Disk Connected
Unallocated	Not formatted yet
🛠️ Step 6: Create New Volume
Right Click
Unallocated Space
Select
New Simple Volume
⚙️ Volume Wizard Configuration
Setting	Value
Volume Size	Default
Drive Letter	F:
File System	NTFS
Volume Label	ExtraDisk
Click
Finish
🧠 Internal Working of Formatting
Raw Disk
   ↓
Partition Created
   ↓
Formatted Using NTFS
   ↓
Drive Letter Assigned
   ↓
Usable Storage Ready
🎉 Final Result
Open
This PC
You Will See
Drive	Purpose
C:	OS Disk
D:	Temporary Storage
F:	Additional Data Disk
🌟 Final Architecture
Windows VM
│
├── C: Drive
│     └── Windows OS
│
├── D: Drive
│     └── Temporary Azure Storage
│
└── F: Drive
      └── Additional User Storage
🏢 Real-Time Use Cases
Use Case	Reason
Database Storage	Better performance
Logs	Separate storage
Backups	Data safety
Applications	More space
File Storage	Store large files
🎯 Important Commands
Command	Purpose
diskmgmt.msc	Open Disk Management
RDP	Connect to VM remotely
Rescan Disks	Detect attached disk
🔥 Important Azure Concepts
Managed Disk

Azure-managed storage attached to VM.

OS Disk

Mandatory disk containing:

✅ Windows OS
✅ Boot Files
✅ System Files

Data Disk

Optional extra storage for:

✅ Applications
✅ Databases
✅ Logs
✅ Backups

Temporary Disk

Azure-provided temporary storage.

⚠️ Data may be lost after VM restart.
