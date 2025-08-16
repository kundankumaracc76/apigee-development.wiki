creds : 
user : rashmitulika
pass : 4QlLxO%?j3Cmx<|

==================== create VM ====================================

gcloud beta compute instances create win-vm-internal \
    --zone=us-east4-b \
    --machine-type=e2-micro \
    --image-family=windows-2022 \
    --image-project=windows-cloud \
    --subnet=default \
    --private-network-ip=10.150.0.10 \
    --no-address \
    --tags=internal-rdp \
    --boot-disk-size=50GB \
    --boot-disk-type=pd-standard \
    --boot-disk-device-name=win-vm-internal


Created [https://www.googleapis.com/compute/beta/projects/daring-codex-469200-p3/zones/us-east4-b/instances/win-vm-internal].
NAME: win-vm-internal
ZONE: us-east4-b
MACHINE_TYPE: e2-micro
PREEMPTIBLE: 
INTERNAL_IP: 10.150.0.10
EXTERNAL_IP: 
STATUS: RUNNING

============ add ephermal IP on VM ============

gcloud compute instances add-access-config win-vm-internal \
    --zone=us-east4-b \
    --access-config-name="External NAT"

gcloud compute instances delete-access-config win-vm-internal \
    --zone=us-east4-b \
    --access-config-name="External NAT"


========= set password =============

gcloud compute reset-windows-password win-vm-internal --zone=us-east4-b

========== configure firewall for RDP access =========

gcloud compute firewall-rules create allow-internal-rdp \
    --network=default \
    --allow=tcp:3389 \
    --source-ranges=10.150.0.0/20 \
    --target-tags=internal-rdp

Creating firewall...working..Created [https://www.googleapis.com/compute/v1/projects/daring-codex-469200-p3/global/firewalls/allow-internal-rdp].                                                                                              
Creating firewall...done.                                                                                                                                                                                                                      
NAME: allow-internal-rdp
NETWORK: default
DIRECTION: INGRESS
PRIORITY: 1000
ALLOW: tcp:3389
DENY: 
DISABLED: False

=========== clean VM ===========

gcloud compute instances delete win-vm-small --zone=us-east4-b --quiet


gcloud compute addresses delete <<win-vm-small-ip>> --region=us-east4 --quiet

Replace win-vm-small-ip with the actual internal IP resource name you created.


gcloud compute firewall-rules delete allow-internal-rdp --quiet

============= subnet range check in gccloud ===========

gcloud compute networks subnets list --filter="name=default AND region:(us-east4)"

NAME: default
REGION: us-east4
NETWORK: default
RANGE: 10.150.0.0/20
STACK_TYPE: IPV4_ONLY
IPV6_ACCESS_TYPE: 
INTERNAL_IPV6_PREFIX: 
EXTERNAL_IPV6_PREFIX: 

===== check existing ip in subnet ==================

gcloud compute instances list --filter="networkInterfaces.subnetwork:default"

NAME: win-vm-internal
ZONE: us-east4-b
MACHINE_TYPE: e2-micro
PREEMPTIBLE: 
INTERNAL_IP: 10.150.0.10
EXTERNAL_IP: 
STATUS: RUNNING

============================================