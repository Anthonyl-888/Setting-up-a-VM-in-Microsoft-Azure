Windows Server Role Installation (Server Manager)

This document covers installing core Windows Server roles using Server Manager. These roles form the foundation for an enterprise Active Directory lab environment.

Step 1 – Opening Server Manager

Once the Windows Server VM has booted, this is the default desktop view you should see.

If Server Manager does not open automatically, you can launch it by searching for “Server Manager” in the Windows search bar.

💡 At first glance, Windows Server may look very similar to a standard Windows desktop OS.
If you’ve used Windows before, navigating the interface should feel familiar.

![Server_Manager](../Screenshots/Server_Manager/01-Server_Manager.png)

Step 2 – Disable Server Manager Auto-Launch (Optional)

By default, Server Manager opens every time you log in. This is optional, but for this lab, we will disable it.

⚠️ This is personal preference — you may leave it enabled if you prefer.

In Server Manager, click Manage (top right)

Select Server Manager Properties

![Server_Manager](../Screenshots/Server_Manager/02-Server_Manager.png)

Check “Do not start Server Manager automatically at logon”

Click OK

![Server_Manager](../Screenshots/Server_Manager/03-Server_Manager.png)

Server Manager will no longer open automatically when you log in.

Step 3 – Add Roles and Features

Now we’ll install the required server roles.

Open Server Manager

Click Manage

Select Add Roles and Features

![Server_Manager](../Screenshots/Server_Manager/04-Server_Manager.png)

This launches the Add Roles and Features Wizard.

Step 4 – Installation Type & Server Selection

![Server_Manager](../Screenshots/Server_Manager/05-Server_Manager.png)

Click Next on the Before You Begin screen

Select Role-based or feature-based installation

Click Next

On the Server Selection page, select the local server (only one option)

Click Next

Step 5 – Select Server Roles

On the Server Roles screen, select the following roles:

Active Directory Domain Services (AD DS)

DNS Server

DHCP Server

Print and Document Services

Web Server (IIS)

When prompted:

Accept all required features

Accept all warnings and dependencies

Once selected, click Next.

![Server_Manager](../Screenshots/Server_Manager/06-Server_Manager.png)

Step 6 – Select Features

On the Features screen:

Ensure Group Policy Management is checked

![Server_Manager](../Screenshots/Server_Manager/07-Server_Manager.png)

Click Next until you reach the Confirmation page.

Step 7 – Install Roles

On the final screen:

Review the selections

Click Install

![Server_Manager](../Screenshots/Server_Manager/08-Server_Manager.png)

The installation process will take a few minutes.

Step 8 – Restart and Verify Installation

Once installation completes:

Restart the server

![Server_Manager](../Screenshots/Server_Manager/09-Server_Manager.png)

Wait 1–2 minutes

Reconnect via Azure Bastion

Open Server Manager

All installed roles should now be visible on the Server Manager dashboard.

To verify functionality, open a few role management consoles (DNS, DHCP, AD tools).

![Server_Manager](../Screenshots/Server_Manager/10-Server_Manager.png)

and perfect, it looks like everything works! I will go in more detail like configuration in other files within this folder!
