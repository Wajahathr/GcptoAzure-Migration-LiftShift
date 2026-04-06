
-----

# GCP to Azure VM Migration Guide

This guide outlines the step-by-step process for migrating a Virtual Machine (VM) from Google Cloud Platform (GCP) to Microsoft Azure using the VHD Export and Import method.

## Table of Contents

1.  [Prerequisites & IAM Permissions](https://www.google.com/search?q=%23prerequisites--iam-permissions)
2.  [Phase 1: Environment Setup](https://www.google.com/search?q=%23phase-1-environment-setup)
3.  [Phase 2: Prepare and Export from GCP](https://www.google.com/search?q=%23phase-2-prepare-and-export-from-gcp)
4.  [Phase 3: Transfer to Azure](https://www.google.com/search?q=%23phase-3-transfer-to-azure)
5.  [Phase 4: Disk Format Conversion](https://www.google.com/search?q=%23phase-4-disk-format-conversion)
6.  [Phase 5: Provision Final Azure VM](https://www.google.com/search?q=%23phase-5-provision-final-azure-vm)
7.  [Phase 6: Cleanup](https://www.google.com/search?q=%23phase-6-cleanup)

-----

## Prerequisites & IAM Permissions

Before starting the migration, ensure that the **GCP CLI (gcloud)** and **Azure CLI (az)** are installed and configured. Additionally, the following Google Cloud Platform (GCP) IAM roles must be assigned to the respective users and service accounts in your project.

### 1\. Admin/Executor Account (`wajahatrasool2003@gmail.com`)

This is the primary user account running the migration commands. It requires extensive access to manage storage, compute, and permissions.

  * **Storage Object Admin**
  * **Compute Admin**
  * **Service Account User**
  * **Storage Admin**
  * **Cloud Build Editor**
  * **Project IAM Admin**

### 2\. Cloud Build Service Account (`[PROJECT_NUMBER]@cloudbuild.gserviceaccount.com`)

Required if you are using Cloud Build pipelines to automate any part of the image creation or export process.

  * **Compute Admin**
  * **Service Account User**
  * **Service Account Token Creator**

### 3\. Compute Engine Service Account (`[PROJECT_NUMBER]-compute@developer.gserviceaccount.com`)

This default service account needs permissions to handle storage objects (like your VHD files) during the VM export operations.

  * **Compute Storage Admin**
  * **Storage Object Admin**

> **Note:** To assign these roles, go to **IAM & Admin \> IAM** in the GCP Console, search for the principal (Email or Service Account), and click **Grant Access** (or Edit) to add the required roles.

-----

## Phase 1: Environment Setup

### 1\. Create Azure Storage Resources

First, set up the destination storage in Azure.

1.  Create an Azure Resource Group.
2.  Create an Azure Storage Account (`[STORAGE-ACCT-NAME]`).
3.  Inside the Storage Account, navigate to Data Storage and create a Container (`[CONTAINER-NAME]`).

-----

## Phase 2: Prepare and Export from GCP

### 2\. Install Azure VM Agent on GCP VM

SSH into your GCP instance to install the required Azure Linux agent (`walinuxagent`). This ensures the VM will boot correctly in Azure.

```bash
sudo apt update && sudo apt install waagent -y
sudo systemctl enable walinuxagent
sudo systemctl start walinuxagent 
```

### 3\. Stop the GCP VM

Stop the target VM in the GCP console to ensure data consistency before capturing the image.

### 4\. Create a GCP Image

Create an image from the source disk.

```bash
gcloud compute images create [IMAGE-NAME] \
  --source-disk=[VM-NAME] \
  --source-disk-zone=us-central1-a
```

### 5\. Create a GCP Storage Bucket

Create a bucket to temporarily hold the exported image.

```bash
gcloud storage buckets create gs://[BUCKET-NAME] --location=[REGION]
```

### 6\. Export Image to VHD Format

Export the created image to the bucket in VPC (VHD) format.

```bash
gcloud compute images export \
  --destination-uri=gs://[BUCKET-NAME]/[VM-NAME].vhd \
  --image=[IMAGE-NAME] \
  --export-format=vpc
```

-----

## Phase 3: Transfer to Azure

### 7\. Make the GCP VHD Temporarily Public

To allow Azure to pull the file, grant temporary read access to the VHD file.

```bash
gsutil acl ch -u AllUsers:R gs://[BUCKET-NAME]/[VM-NAME].vhd
```

### 8\. Copy VHD to Azure Storage

From the Azure CLI, initiate the copy process from the public GCP bucket to your Azure container.

```bash
az storage blob copy start \
  --account-name [STORAGE-ACCT-NAME] \
  --destination-container [CONTAINER-NAME] \
  --destination-blob [VM-NAME].vhd \
  --source-uri "https://storage.googleapis.com/[BUCKET-NAME]/[VM-NAME].vhd" \
  --auth-mode login
```

### 9\. Monitor Transfer Status

Check the status of the copy operation until it shows as `success`.

```bash
az storage blob show \
  --account-name [STORAGE-ACCT-NAME] \
  --container-name [CONTAINER-NAME] \
  --name [VM-NAME].vhd \
  --query "properties.copy.status" \
  --auth-mode login \
  --output tsv 
```

-----

## Phase 4: Disk Format Conversion

Azure requires disks to be exact sizes and uploaded as Page Blobs. We will use a temporary VM to format the disk correctly.

### 10\. Create a Temporary Converter VM

```bash
az vm create \
  --resource-group asani \
  --name converter-vm \
  --image Ubuntu2204 \
  --size Standard_D4s_v3 \
  --os-disk-size-gb 1024 \
  --admin-username wajahat \
  --generate-ssh-keys \
  --location uaenorth
```

### 11\. Generate a SAS Token

Generate a Shared Access Signature (SAS) token to securely download and upload the disk from the converter VM.

```bash
ACC="[STORAGE-ACCT-NAME]"
RG="[RESOURCE-GROUP]"
CONT="[CONTAINER-NAME]"
KEY=$(az storage account keys list -g $RG -n $ACC --query '[0].value' -o tsv)
EXP=$(date -u -d "1 day" '+%Y-%m-%dT%H:%MZ')
SAS=$(az storage container generate-sas --account-name $ACC --account-key $KEY --name $CONT --permissions acdrw --expiry $EXP -o tsv)
echo "?$SAS"
```

### 12\. Connect to Converter VM & Install Tools

Get the public IP of the converter VM, SSH into it, and install `qemu-utils` and `azcopy`.

```bash
# Get IP Address
az vm show -d -g asani -n converter-vm --query publicIps -o tsv

# SSH into the VM
ssh wajahat@[CONVERTER_VM_IP]

# Install tools
sudo apt update && sudo apt install qemu-utils -y
wget https://aka.ms/downloadazcopy-v10-linux
tar -xvf downloadazcopy-v10-linux
sudo cp ./azcopy_linux_amd64_*/azcopy /usr/bin/
```

### 13\. Convert and Upload Disk

Run these commands inside the Converter VM to resize and format the disk for Azure compatibility.

```bash
# A. Download the VHD file to the VM (Append your SAS token to the URL)
azcopy copy "https://[STORAGE-ACCT-NAME].blob.core.windows.net/[CONTAINER-NAME]/[VM-NAME].vhd?[SAS_TOKEN]" ./[VM-NAME].vhd

# B. Convert the VHD to RAW format
qemu-img convert -f vpc -O raw ./[VM-NAME].vhd ./[VM-NAME].raw
pgrep qemu-img
sudo cat /proc/1149/io | grep wchar
watch -n 5 "sudo cat /proc/1149/io | grep wchar"
# C. Resize the raw image to an exact megabyte value (e.g., 250 GB = 256000M)
qemu-img resize -f raw ./[VM-NAME].raw 256000M

# D. Convert back to VHD using required fixed-size flags for Azure compatibility
qemu-img convert -f raw -O vpc -o subformat=fixed,force_size=on ./[VM-NAME].raw ./[VM-NAME]-final.vhd

# E. Upload the formatted VHD back to Azure Storage specifically as a Page Blob
azcopy copy "./[VM-NAME]-final.vhd" "https://[STORAGE-ACCT-NAME].blob.core.windows.net/[CONTAINER-NAME]/[VM-NAME]-final.vhd?[SAS_TOKEN]" --blob-type PageBlob
```

*After this step is complete, you may exit the SSH session.*

-----

## Phase 5: Provision Final Azure VM

### 14\. Create Azure Managed Disk

Create a Managed Disk from the finalized Page Blob VHD.

```bash
az disk create \
  --resource-group [RESOURCE-NAME] \
  --name [DISK-NAME] \
  --source "https://[STORAGE-ACCT-NAME].blob.core.windows.net/[CONTAINER-NAME]/[VM-NAME]-final.vhd" \
  --location [REGION] \
  --os-type linux
```

### 15\. Create the Final VM

Create the new VM by attaching the newly created Managed Disk.

```bash
az vm create \
  --resource-group [RESOURCE-NAME] \
  --name [FINAL-VM-NAME] \
  --attach-os-disk [DISK-NAME] \
  --os-type linux \
  --location uaenorth \
  --size Standard_D4s_v3
```

### 16\. Network Configuration & Verification

Open required ports for the new VM and retrieve its public IP.

```bash
# Open Ports
az vm open-port --resource-group asani --name [FINAL-VM-NAME] --port 22 --priority 100
az vm open-port --resource-group asani --name [FINAL-VM-NAME] --port 80 --priority 110
az vm open-port --resource-group asani --name [FINAL-VM-NAME] --port 443 --priority 120

# Get Public IP
az vm show -d -g asani -n [FINAL-VM-NAME] --query publicIps -o tsv
```

-----

## Phase 6: Cleanup

Once the Azure VM is running successfully, perform the following cleanup tasks to secure environments and reduce costs.

### Azure Cleanup

Deallocate and delete the temporary converter VM.

```bash
az vm deallocate --resource-group asani --name converter-vm
# Note: You can now safely delete the converter-vm and its associated resources.
```

### GCP Cleanup (Steps 17 - 21)

Remove public access, delete leftover files, and remove the source infrastructure.

```bash
# 17. Revoke public access to the GCP VHD
gsutil acl ch -d AllUsers gs://[BUCKET-NAME]/[VM-NAME].vhd

# 18. Delete VHD files from the GCP Bucket
gsutil rm gs://[BUCKET-NAME]/[VM-NAME].vhd

# 19. Delete the GCP Bucket
gcloud storage buckets delete gs://[BUCKET-NAME]

# 20. Delete the GCP Image
gcloud compute images delete [IMAGE-NAME] --quiet

# 21. Ensure the source GCP VM remains stopped or delete it if no longer needed.
```