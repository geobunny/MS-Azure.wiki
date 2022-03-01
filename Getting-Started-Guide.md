# Getting Connected to Azure
##  Finding your IP range
For external partners, please contact your department’s firewall manager for the best result. You are looking for the **Public IP Address** you use to get on the internet. If you are member of one of the departments under the science portfolio, you can start a ticket with the **ECD Group ITS00341** which covers HC, NRC, NRCan, CNSC, CSA, DFO, CFIA, and AAFC - the manager is Stephen Mellish (Stephen.Mellish@ssc-spc.gc.ca).

For any issues with firewalls in ECCC, contact Dany Bordeleau (dany.bordeleau@ssc-spc.gc.ca).

## Connecting with SAS URL for External Partners

To begin, start by downloading Microsoft Storage Explorer -- if you're unsure of how to do this you can follow the tutorial and links lower on this page.

Open Storage Explorer (No VPN Connection Needed) and Click on this icon on the left-hand side <img width="38" alt="fileshareconnect" src="https://user-images.githubusercontent.com/98894994/156172083-f445f038-856b-4577-b79a-dd776e1cfd27.png">

This should open a dialog box with a few connection options, Click **Blob Container**.

![Screenshot (69)](https://user-images.githubusercontent.com/98894994/156172830-854f6740-07aa-42b7-926e-af1a33aba7e3.png)

Select **Shared Access Signature URL (SAS)** and Click Next.

![Screenshot (70)](https://user-images.githubusercontent.com/98894994/156172902-dbbcd1b4-8e7a-410f-b99a-a0ef2eba6bb0.png)

Click Next.

Paste the SAS URL provided into the **Blob Container URL** field and Click Next. (The display name should appear automatically once the URL has been pasted)

![Screenshot (71)](https://user-images.githubusercontent.com/98894994/156173049-a255af9e-fb44-4990-a55f-2f8160e65a6d.png)


# NRC New Azure B2B Guest Account Request
Submit the **NRC New Azure B2B Guest Account Request form** to your sponsor to sign, and have them submit the form to the NRC-KITS team for authorization.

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
Navigate with your browser to https://azure.microsoft.com/en-us/features/storage-explorer/ (Make sure the operating system drop-down menu is set to your Windows operating system)

![pic-2](https://user-images.githubusercontent.com/98894994/154735974-efa5c49a-fdda-494b-bad0-70183f122a2f.png)

This will download:
Run the file.

![pic-3](https://user-images.githubusercontent.com/98894994/154735844-8496c843-93bd-4c78-bca8-4c313362f156.png)

Accept the terms and click Install.

![pic-4](https://user-images.githubusercontent.com/98894994/154735856-a18917c6-079b-4a2a-82f1-42941d06f973.png)

Click next.

![Screenshot (32)](https://user-images.githubusercontent.com/98894994/154737543-dde800d4-9296-4404-b189-9f3bf345e200.png)

Click next.

![Screenshot (33)](https://user-images.githubusercontent.com/98894994/154737553-e3feb233-6d69-44a4-9107-d3a6caf13ddd.png)

Click next to launch the explorer.

![Screenshot (34)](https://user-images.githubusercontent.com/98894994/154737568-92bd7404-d2e9-4a79-8156-c078c7fff911.png)

Select subscription.

![Screenshot (35)](https://user-images.githubusercontent.com/98894994/154737580-c3e2a10b-49e1-426b-aea4-3004dcd67da4.png)

This will open below. Select Azure and then click next.

![Screenshot (36)](https://user-images.githubusercontent.com/98894994/154737594-63d6c422-d5bd-422f-a874-386bc8aa14b0.png)

Use your MS Teams username, password, and log-in.

![Screenshot (37)](https://user-images.githubusercontent.com/98894994/154737628-78963015-e9e0-4737-b575-e8e7da2daeba.png)

Open explorer

![Screenshot (38)](https://user-images.githubusercontent.com/98894994/154737788-7354056a-4256-48f1-8195-948adefb1a8a.png)

Expand the storage accounts list, now you can use the existing folders or create your own folder.

![Screenshot (39)](https://user-images.githubusercontent.com/98894994/154737814-2b20f9c0-3787-4479-87b7-0a99ba07cf6e.png)

## Linux Edition - Created by Zeyad Abu-Snineh
Start by visiting Microsoft Azure Storage Explorer page, once you select Linux you will be redirected to Snap Store. Storage Explorer is available in the Snap Store for most common distributions of Linux. We recommend Snap Store for this installation. The Storage Explorer snap installs all of its dependencies and updates when new versions are published to the Snap Store.
Navigate with your browser to https://azure.microsoft.com/en-us/features/storage-explorer/

![Screenshot (40)](https://user-images.githubusercontent.com/98894994/154737957-a40fd6d9-ffba-4980-9627-a738834511b5.png)

Once you click download now you will be redirected to Snap Store. 

![Screenshot (41)](https://user-images.githubusercontent.com/98894994/154737967-6624ac9b-5997-44da-8f51-631dae5b6440.png)

Scroll down in the Snap Store page and choose your Linux distribution to get detailed installation instructions.

![Screenshot (42)](https://user-images.githubusercontent.com/98894994/154737981-c085f34c-6c4f-4253-a81d-e9cb5e6606a7.png)

Once selected your distribution you will get a page with detailed instructions and command to install Azure Storage Explorer.

![Screenshot (43)](https://user-images.githubusercontent.com/98894994/154737999-5a8d323b-616f-495d-8de7-d02e08e9207a.png)

Open a Terminal.

![Screenshot (44)](https://user-images.githubusercontent.com/98894994/154738014-a687ce7c-1870-46c1-9134-fa1a88bd5cd9.png)

Type the recommended command: 

_sudo snap install storage-explorer_

![Screenshot (45)](https://user-images.githubusercontent.com/98894994/154738059-d2ef8373-bcf2-4ffc-ae89-bf5ebccf0f4b.png)

Once it’s installed you will get the following screen.

![Screenshot (46)](https://user-images.githubusercontent.com/98894994/154738082-4655f048-e015-47e6-a105-aadd73f0c394.png)

![Screenshot (47)](https://user-images.githubusercontent.com/98894994/154738090-a63b28ca-870c-4ba3-9ffc-e28658018815.png)

Azure Storage Explorer will show in your apps. 

![Screenshot (48)](https://user-images.githubusercontent.com/98894994/154738108-323b6420-4bc6-480c-8b7c-36f408d57eca.png)

Next step Microsoft Azure Storage must be connected to the system’s password manager, please use the following command: 

_snap connect storage-explorer:password-manager-service_

![Screenshot (49)](https://user-images.githubusercontent.com/98894994/154738240-8cb4dbc0-1662-497b-be47-99790924f025.png)

You can start Azure Storage Explorer now, accept the EUA and continue.

![Screenshot (50)](https://user-images.githubusercontent.com/98894994/154739888-14c4d4be-0af1-4f78-bb62-d2e1711b8d76.png)

The Connect to Azure Storage dialog opens. In the Select Resource panel, select Subscription. 

![Screenshot (51)](https://user-images.githubusercontent.com/98894994/154739906-5a4c9153-872a-48b8-a0cd-ad9f6fd64855.png)

In the Select Azure Environment panel, select an Azure environment to sign in to. Then select Next.

![Screenshot (52)](https://user-images.githubusercontent.com/98894994/154739955-d10b3e14-de82-48a9-a4ae-a3f55feb0c41.png)

Sign in and continue.

![Screenshot (53)](https://user-images.githubusercontent.com/98894994/154740038-62c0194a-0be8-488f-853f-2f806871e265.png)

![Screenshot (54)](https://user-images.githubusercontent.com/98894994/154740047-f1df412a-20df-4559-b715-bc5c29f4758e.png)

After you successfully sign in with an Azure account, the account and the Azure subscriptions associated with that account appear under ACCOUNT MANAGEMENT. Select the Azure subscriptions that you want to work with, and then select Apply.

![Screenshot (55)](https://user-images.githubusercontent.com/98894994/154740096-1c15e568-67ee-49b0-b7d0-1d2ad48e38f4.png)

EXPLORER displays the storage accounts associated with the selected Azure subscriptions

![Screenshot (56)](https://user-images.githubusercontent.com/98894994/154740114-7da044f0-ff38-4564-adb8-c6db834291e9.png)

# Storage Explorer: Basic Navigation
## How to navigate to shared storage
Open the storage explorer.
Make sure that the EXPLORER icon is highlighted on the left-hand side.

![Screenshot (57)](https://user-images.githubusercontent.com/98894994/154740166-b8c73c11-8845-45df-978f-11bac9118be6.png)

Click the NRC-KITS-CLOUD-SERVICES drop-down tab. (HINT: The second key icon)

![Screenshot (58)](https://user-images.githubusercontent.com/98894994/154740182-b5d2ae4d-d67e-4529-abe0-b7e970781d58.png)

Click the Storage Accounts drop-down tab.

![Screenshot (59)](https://user-images.githubusercontent.com/98894994/154740192-badd1bb8-4023-4af5-a7a6-a2567796e58e.png)

Click the dtpilotteam drop-down tab.

![Screenshot (60)](https://user-images.githubusercontent.com/98894994/154740197-d046d20b-ee61-4dc8-aa41-c30e6e9e0198.png)

Click the Blob Containers drop-down tab.

![Screenshot (61)](https://user-images.githubusercontent.com/98894994/154740201-83fec6ca-160e-4632-afe3-2f471626926b.png)

From there, select the blob container that you will be using to share your data. (This might have been created for you so consult a supervisor or project manager)
## How to create a blob container
After you have navigated to the blob containers drop-down tab, right-click it.

![Screenshot (62)](https://user-images.githubusercontent.com/98894994/154740223-dd34db75-2ef3-4354-b7e9-6f5ea00078b8.png)

You will then be prompted to give the container a name. NOTE: you must use only lowercase letters and numbers, no spaces are allowed.

![Screenshot (63)](https://user-images.githubusercontent.com/98894994/154740246-acc127c6-8c4e-4ba2-9204-c52e2e9b4ba7.png)

## How to upload/download blobs
Start by selecting the blob container you want to upload/download on.
You can upload or download by using the buttons on the toolbar above.

![Screenshot (64)](https://user-images.githubusercontent.com/98894994/154740259-575a4037-80da-40dc-a645-dabfe519ef6c.png)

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
For further Azure questions, email [olivia.gerryrice@ec.gc.ca](olivia.gerryrice@ec.gc.ca) or message her on Microsoft Teams.

For further Guideline and Policy questions, email [carlo.cormier@ec.gc.ca](carlo.cormier@ec.gc.ca) or message him on Microsoft Teams.

Firewall Manager (SSC) - Dany Bordeleau [dany.bordeleau@ssc-spc.gc.ca](dany.bordeleau@ssc-spc.gc.ca)

WAN Manager (SSC) - Susan Paterson [Susan.Paterson@ssc-spc.gc.ca](Susan.Paterson@ssc-spc.gc.ca)
