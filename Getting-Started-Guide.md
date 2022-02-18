# Finding your IP range
For external partners, please contact your department’s firewall manager.
ECCC’s departmental IP Range is ------. For any issues with firewalls in ECCC contact Dany Bordeleau.

# NRC New Azure B2B Guest Account Request
Submit the form to your sponsor to sign and have them submit the form to the NRC-KITS team for authorization.

# Accepting Azure Invite and Multi-factor Authentication (MFA)
After the guest form has been processed, you will be sent an invitation from this account:

![pic-1](https://user-images.githubusercontent.com/98894994/154735004-7cb79a69-d7b3-4192-b267-11d2ff14cb06.png)

Once you have accepted the invitation, you will be taken to your default browser and be prompted to set up Multi-factor Authentication (MFA). This can be done a few ways:
1. Microsoft Authenticator App
2. Mobile Phone (Text)
3. Mobile Phone (Voice Call)
One you set up your MFA you will be asked to authenticate via the method you have just set up. You will then be asked to sign-in to your ECCC Microsoft account (what you would have entered on the guest form). 
The next step will be to download Storage Explorer onto your desktop.
# Storage Explorer desktop application
## Windows Edition - Created by Zeyad Abu-Snineh
Navigate with your browser to https://azure.microsoft.com/en-us/features/storage-explorer/

This will download:

Run the file.

Accept the terms and click Install.

Click next.

Click next.

Click next to launch the explorer.

Select subscription.

This will open below. Select Azure and then click next.

Use your MS Teams username and password and log in.
Open explorer

Expand storage accounts list, Now you can use the existing folders or create your own folder.

## Linux Edition - Created by Zeyad Abu-Snineh
Start by visiting Microsoft Azure Storage Explorer page, once you select Linux you will be redirected to Snap Store, Storage Explorer is available in the Snap Store for most common distributions of Linux. We recommend Snap Store for this installation. The Storage Explorer snap installs all of its dependencies and updates when new versions are published to the Snap Store.
Navigate with your browser to https://azure.microsoft.com/en-us/features/storage-explorer/

Once you click download now you will be redirected to Snap Store. 

Scroll down in the Snap Store page and choose your Linux distribution to get detailed installation instructions.

Once selected your distribution you will get a page with detailed instructions and command to install Azure Storage Explorer.

Open a Terminal.


Type the recommended command: 
_sudo snap install storage-explorer_

Once it’s installed you will get the following screen.

Azure Storage Explorer will show in your apps. 

Next step Microsoft Azure Storage must be connected to the system’s password manager, please use the following command: 
snap connect storage-explorer:password-manager-service

You can start Azure Storage Explorer now, accept the EUA and continue.

The Connect to Azure Storage dialog opens. In the Select Resource panel, select Subscription. 
In the Select Azure Environment panel, select an Azure environment to sign in to. Then select Next.

Sign in and continue.
After you successfully sign in with an Azure account, the account and the Azure subscriptions associated with that account appear under ACCOUNT MANAGEMENT. Select the Azure subscriptions that you want to work with, and then select Apply.

EXPLORER displays the storage accounts associated with the selected Azure subscriptions

# Storage Explorer: Basic Navigation
## How to navigate to shared storage
Open the storage explorer.
Make sure that the EXPLORER icon is highlighted on the left-hand side.

Click the NRC-KITS-CLOUD-SERVICES drop-down tab. (HINT: The second key icon)

Click the Storage Accounts drop-down tab.

Click the dtpilotteam drop-down tab.

Click the Blob Containers drop-down tab.

From there, select the blob container that you will be using to share your data. (This might have been created for you so consult a supervisor or project manager)
## How to create a blob container
After you have navigated to the blob containers drop-down tab, right-click it.

You will then be prompted to give the container a name. NOTE: you must use only lowercase letters and numbers, no spaces are allowed.

## How to upload/download blobs
Start by selecting the blob container you want to upload/download on.
You can upload or download by using the buttons on the toolbar above.

# What is Blob Storage?
Azure Blob (Binary Large Object) Storage is Microsoft's cloud object storage solution. A blob is an unstructured data object, for example: images, text files, audio files, file backups, logs, etc. Azure Blob Storage is optimized for storing very large volumes of data that aren’t constrained to a specific model or schema (unstructured). Blob Storage is highly convenient and customizable to your needs. Users have many options to store and retrieve data from an instance of Azure Blob Storage.

Microsoft maintains client libraries for .Net, Java, Node.js, Python, Go, PHP, and Ruby. Additionally, you can also access objects using HTTP/HTTPS. Another selling point is that you also have security built-in through Microsoft's platform, as well as the additional benefit of high availability and disaster recovery.
Find out more here.

# Structure of Blob Storage
Blob Storage is relatively intuitive and similar to a traditional file structure: **directory>subdirectory>file** schema. Each Azure Blob Storage account (the key icons) can contain an unlimited number of containers (subdirectories), and each container can contain an unlimited number of blobs (files). People often think of the container as the directory in the above example, and try to create folders within the containers to replicate a traditional structure, producing a virtual file structure. However, it is better to think of the container as the subdirectory from above and the account itself as the top directory. 
Find out more [here](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction#blob-storage-resources).
# Types of Blobs
## Block Blobs
Optimized for large 'blocks' of data and identified by a single block ID, a block blob can hold 50,000 blocks.
## Page Blobs
Collections of 512-byte pages optimized for read/write operations.
## Append Blobs
Composed of block blobs optimized for append operations, new blocks are added to the end of the blob. Updating/deleting are not supported.
Find out more [here](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction#blobs).
# IT Contacts
For further Azure questions email [olivia.gerryrice@ec.gc.ca](olivia.gerryrice@ec.gc.ca) or message her on teams.

For further Guidline and Policy questions email [carlo.cormier@ec.gc.ca](carlo.cormier@ec.gc.ca) or message him on teams.

Firewall Manager (SSC) - Dany Bordeleau

WAN Manager (SSC) - Susan Paterson
