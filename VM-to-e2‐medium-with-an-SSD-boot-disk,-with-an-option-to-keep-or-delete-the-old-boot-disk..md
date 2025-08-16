#!/bin/bash

# 1️⃣ Stop the VM

echo "Stopping VM..."

gcloud compute instances stop win-vm-internal --zone=us-east4-b

# 2️⃣ Create a new SSD boot disk from existing boot disk

echo "Creating SSD boot disk..."

gcloud compute disks create win-vm-ssd-disk \
    --source-disk=win-vm-internal \
    --type=pd-ssd \
    --zone=us-east4-b

# 3️⃣ Detach old boot disk

echo "Detaching old boot disk..."

gcloud compute instances detach-disk win-vm-internal \
    --disk=win-vm-internal \
    --zone=us-east4-b

# 4️⃣ Attach new SSD disk as boot disk

echo "Attaching new SSD boot disk..."

gcloud compute instances attach-disk win-vm-internal \
    --disk=win-vm-ssd-disk \
    --boot \
    --zone=us-east4-b

# 5️⃣ Change machine type to e2-medium

echo "Upgrading machine type to e2-medium..."

gcloud compute instances set-machine-type win-vm-internal \
    --machine-type=e2-medium \
    --zone=us-east4-b

# 6️⃣ Start the VM

echo "Starting VM..."
gcloud compute instances start win-vm-internal --zone=us-east4-b

# 7️⃣ Optional: Keep old boot disk

echo "Old boot disk retained for backup."

echo "✅ VM upgrade complete! Your VM now runs e2-medium with SSD boot disk."
