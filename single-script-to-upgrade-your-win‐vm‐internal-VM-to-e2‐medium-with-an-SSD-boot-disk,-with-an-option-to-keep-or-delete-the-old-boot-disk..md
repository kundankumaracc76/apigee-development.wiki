#!/bin/bash

# Variables
VM_NAME="win-vm-internal"
ZONE="us-east4-b"
NEW_DISK_NAME="win-vm-ssd-disk"
KEEP_OLD_DISK=true  # Set to false if you want to delete the old boot disk

# 1️⃣ Stop the VM
echo "Stopping VM..."
gcloud compute instances stop $VM_NAME --zone=$ZONE

# 2️⃣ Create a new SSD boot disk from existing boot disk
echo "Creating SSD boot disk..."
gcloud compute disks create $NEW_DISK_NAME \
    --source-disk=$VM_NAME \
    --type=pd-ssd \
    --zone=$ZONE

# 3️⃣ Detach old boot disk
echo "Detaching old boot disk..."
gcloud compute instances detach-disk $VM_NAME \
    --disk=$VM_NAME \
    --zone=$ZONE

# 4️⃣ Attach new SSD disk as boot disk
echo "Attaching new SSD boot disk..."
gcloud compute instances attach-disk $VM_NAME \
    --disk=$NEW_DISK_NAME \
    --boot \
    --zone=$ZONE

# 5️⃣ Change machine type to e2-medium
echo "Upgrading machine type to e2-medium..."
gcloud compute instances set-machine-type $VM_NAME \
    --machine-type=e2-medium \
    --zone=$ZONE

# 6️⃣ Start the VM
echo "Starting VM..."
gcloud compute instances start $VM_NAME --zone=$ZONE

# 7️⃣ Optional: Delete old boot disk
if [ "$KEEP_OLD_DISK" = false ]; then
    echo "Deleting old boot disk..."
    gcloud compute disks delete $VM_NAME --zone=$ZONE --quiet
else
    echo "Old boot disk retained for backup."
fi

echo "✅ VM upgrade complete! Your VM now runs e2-medium with SSD boot disk."
