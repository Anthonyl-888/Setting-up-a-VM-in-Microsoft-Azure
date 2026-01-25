## Project Overview

This repository documents the setup of a Windows Server 2022 virtual machine in Microsoft Azure.
The VM is designed as a lab environment and prepared for Active Directory, DNS, and DHCP services.

Step 1 – Create a Microsoft Azure Account

Create a free Azure account using the link below:

https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account/

✅ I would recommend selecting free account if you are a beginner!

Step 2 – Azure Portal Dashboard

Once logged in, you should see the Azure portal dashboard. This is your main control panel for all cloud resources.

![Azure dashboard](Screenshots/vm/01-vm.png)

Step 3 – Navigate to Virtual Machines

You can access VM creation in two ways:

Click the Virtual Machines icon on the dashboard

OR search "Virtual Machines" in the top search bar

⚠️ Do NOT use Virtual Machine Classic (deprecated and unsupported)

Step 4 – Create a New Virtual Machine

Click Create

Select Virtual Machine

![Vm](Screenshots/vm/02-vm.png)

Step 5 – Basic Configuration

Only fill in required (*) fields:

Project Details

Subscription: Your chosen payment/subscription

Resource Group: Create new

Example: rg-labtest-1

Instance Details

VM Name: lab-vm

Region: Choose what works for availability

Example: West US 3

Availability Zone: Select one

Recommended: Zone 3

![Azure dashboard](Screenshots/vm/03-vm.png)

Image (Operating System)

Select:

Windows Server 2022 Datacenter: Azure Edition - x64 Gen2 (Free services eligible)

Step 6 – VM Size, Architecture & Credentials
Architecture

Select x64

VM Size

Example used:

Standard_E2s_v3

2 vCPUs

16 GB RAM

💡 Pricing looks high, but Azure only bills for actual runtime usage, not idle time.

Administrator Account

Create:

Username

Password

![Azure dashboard](Screenshots/vm/04-vm.png)

Step 7 – Networking Security
Inbound Port Rules

Set:

Public inbound ports: None

🔐 This blocks all public internet traffic by default (best practice)

Then click:

Review + Create

![Azure dashboard](Screenshots/vm/05-vm.png)

Step 8 – Deployment

Azure will validate the configuration and show estimated cost.

Click:

Create

Deployment will begin (takes a few minutes).

![Azure dashboard](Screenshots/vm/06-vm.png)

Step 9 – Access the VM Resource

When deployment completes:

Click:

Go to resource

This opens the VM dashboard.

![Azure dashboard](Screenshots/vm/07-vm.png)

Step 10 – Connect to the VM (Secure Access)

Click Connect

Select Connect via Bastion

Bastion provides secure browser-based access without exposing RDP/SSH to the internet

![Azure dashboard](Screenshots/vm/08-vm.png)

Step 11 – Configure Static Private IP (Domain Controller Prep)

![Azure dashboard](Screenshots/vm/09-vm.png)

This is required for Active Directory / domain controller stability.

Navigation Path:

VM → Networking → Network settings → Click Network Interface

Then:

Click IP configurations

Select ipconfig1

Change Private IP allocation:

From: Dynamic

To: Static

Save

🧠 Domain controllers must use static IPs to avoid DNS and authentication failures

![Azure dashboard](Screenshots/vm/10-vm.png)

Step 12 – Connect to Windows Server

Return to VM page → Bastion login

Enter:

VM Username

VM Password

![Azure dashboard](Screenshots/vm/11-vm.png)

✅ And there you go, you should now have a fully functional windows server VM. 

NOTE: When you are done using your VM, please make sure to delete it and the resources! Having your VM stopped (dealocated) will still cost you a few dollars per day. The best way to save money is to delete the resource group itself. It can be slightly painful to always reenable it, but not everyone is a bank. 

To continue with installing roles through server manager, please click the link below
[Windows Server Role Installation](Windows%20Server%20(installing%20roles)/readme.md)
