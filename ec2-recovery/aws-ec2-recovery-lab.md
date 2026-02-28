
# AWS EC2 Recovery Lab — EBS Volume Rescue Method

> **Scenario:** EC2 instance unreachable — recover by detaching root EBS volume, mounting on a rescue instance, fixing the issue, and reattaching.
> **Region:** `us-east-1` | **OS:** Amazon Linux 2 | **Date:** Feb 2026

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Prerequisites](#prerequisites)
3. [Phase 1 — Configure AWS CLI](#phase-1--configure-aws-cli)
4. [Phase 2 — Create VPC & Networking](#phase-2--create-vpc--networking)
5. [Phase 3 — Create Security Group](#phase-3--create-security-group)
6. [Phase 4 — Create SSH Key Pair](#phase-4--create-ssh-key-pair)
7. [Phase 5 — Get AMI ID](#phase-5--get-ami-id)
8. [Phase 6 — Launch Instance A (Broken)](#phase-6--launch-instance-a-broken)
9. [Phase 7 — Launch Instance B (Rescue)](#phase-7--launch-instance-b-rescue)
10. [Phase 8 — Break Instance A](#phase-8--break-instance-a)
11. [Phase 9 — Note Root EBS Volume ID](#phase-9--note-root-ebs-volume-id)
12. [Phase 10 — Stop Instance A & Detach Volume](#phase-10--stop-instance-a--detach-volume)
13. [Phase 11 — Attach Volume to Rescue Instance B](#phase-11--attach-volume-to-rescue-instance-b)
14. [Phase 12 — Mount & Diagnose on Instance B](#phase-12--mount--diagnose-on-instance-b)
15. [Phase 13 — Fix the Broken fstab](#phase-13--fix-the-broken-fstab)
16. [Phase 14 — Reattach Volume to Instance A](#phase-14--reattach-volume-to-instance-a)
17. [Phase 15 — Start Instance A & Verify Recovery](#phase-15--start-instance-a--verify-recovery)
18. [Phase 16 — Cleanup](#phase-16--cleanup)
19. [Gotchas & Lessons Learned](#gotchas--lessons-learned)
20. [Interview Answer Summary](#interview-answer-summary)

---

## Architecture Overview

```
us-east-1
└── VPC: 10.0.0.0/16 (lab-vpc)
    └── Public Subnet: 10.0.1.0/24 (us-east-1a)
        ├── Instance A → "Instance-A-Broken"
        └── Instance B → "Instance-B-Rescue"
```

> ⚠️ Both instances must be in the **same Availability Zone** — EBS volumes are AZ-scoped.

---

## Prerequisites

- AWS Account with Console + CLI access
- AWS CLI installed (`aws --version`)
- Terminal (Linux / macOS / WSL)
- SSH key pair (created in Phase 4)

---

## Phase 1 — Configure AWS CLI

```bash
aws configure
# AWS Access Key ID     : YOUR_ACCESS_KEY
# AWS Secret Access Key : YOUR_SECRET_KEY
# Default region name   : us-east-1
# Default output format : json

# Verify
aws sts get-caller-identity
```

---

## Phase 2 — Create VPC & Networking

```bash
VPC_ID=$(aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab-vpc}]' \
  --query 'Vpc.VpcId' --output text)

aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}'
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-support '{"Value":true}'

SUBNET_ID=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab-public-subnet}]' \
  --query 'Subnet.SubnetId' --output text)

aws ec2 modify-subnet-attribute --subnet-id $SUBNET_ID --map-public-ip-on-launch

IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=lab-igw}]' \
  --query 'InternetGateway.InternetGatewayId' --output text)

aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

RTB_ID=$(aws ec2 create-route-table \
  --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab-public-rtb}]' \
  --query 'RouteTable.RouteTableId' --output text)

aws ec2 create-route \
  --route-table-id $RTB_ID \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id $IGW_ID

aws ec2 associate-route-table \
  --route-table-id $RTB_ID \
  --subnet-id $SUBNET_ID
```

---

## Phase 3 — Create Security Group

```bash
SG_ID=$(aws ec2 create-security-group \
  --group-name lab-sg \
  --description "Lab Security Group - Allow SSH" \
  --vpc-id $VPC_ID \
  --query 'GroupId' --output text)

MY_IP=$(curl -s https://checkip.amazonaws.com)/32

aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID --protocol tcp --port 22 --cidr $MY_IP
```

---

## Phase 4 — Create SSH Key Pair

```bash
aws ec2 create-key-pair \
  --key-name lab-key \
  --query 'KeyMaterial' \
  --output text > ~/.ssh/lab-key.pem

chmod 400 ~/.ssh/lab-key.pem
```

---

## Phase 5 — Get AMI ID

```bash
AMI_ID=$(aws ec2 describe-images \
  --owners amazon \
  --filters \
    "Name=name,Values=amzn2-ami-hvm-*-x86_64-gp2" \
    "Name=state,Values=available" \
  --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
  --output text)

echo "AMI ID: $AMI_ID"
```

---

## Phase 6 — Launch Instance A (Broken)

```bash
INSTANCE_A=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t2.micro \
  --key-name lab-key \
  --subnet-id $SUBNET_ID \
  --security-group-ids $SG_ID \
  --placement AvailabilityZone=us-east-1a \
  --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeSize":8,"VolumeType":"gp2","DeleteOnTermination":false}}]' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Instance-A-Broken}]' \
  --query 'Instances[0].InstanceId' --output text)

aws ec2 wait instance-running --instance-ids $INSTANCE_A

IP_A=$(aws ec2 describe-instances \
  --instance-ids $INSTANCE_A \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

echo "Instance A: $INSTANCE_A | IP: $IP_A"
```

> ⚠️ `DeleteOnTermination=false` is critical — ensures volume survives stop/terminate.

---

## Phase 7 — Launch Instance B (Rescue)

```bash
INSTANCE_B=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t2.micro \
  --key-name lab-key \
  --subnet-id $SUBNET_ID \
  --security-group-ids $SG_ID \
  --placement AvailabilityZone=us-east-1a \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Instance-B-Rescue}]' \
  --query 'Instances[0].InstanceId' --output text)

aws ec2 wait instance-running --instance-ids $INSTANCE_B

IP_B=$(aws ec2 describe-instances \
  --instance-ids $INSTANCE_B \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

echo "Instance B: $INSTANCE_B | IP: $IP_B"
```

---

## Phase 8 — Break Instance A (Simulate Failure)

```bash
ssh -o PubkeyAcceptedAlgorithms=+ssh-rsa \
    -o HostKeyAlgorithms=+ssh-rsa \
    -i ~/.ssh/lab-key.pem ec2-user@$IP_A
```

Inside Instance A:

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo bash -c 'echo "UUID=aaaaaaaa-fake-uuid-break /mnt/data ext4 defaults 0 2" >> /etc/fstab'
cat /etc/fstab
sudo reboot
```

---

## Phase 9 — Note Root EBS Volume ID

```bash
VOL_ID=$(aws ec2 describe-instances \
  --instance-ids $INSTANCE_A \
  --query 'Reservations[0].Instances[0].BlockDeviceMappings[0].Ebs.VolumeId' \
  --output text)

echo "================================"
echo "INSTANCE_A = $INSTANCE_A"
echo "INSTANCE_B = $INSTANCE_B"
echo "VOL_ID     = $VOL_ID"
echo "IP_B       = $IP_B"
echo "VPC_ID     = $VPC_ID"
echo "SG_ID      = $SG_ID"
echo "RTB_ID     = $RTB_ID"
echo "IGW_ID     = $IGW_ID"
echo "SUBNET_ID  = $SUBNET_ID"
echo "================================"
```

> 💡 Save these values — shell variables are lost if the terminal resets!

---

## Phase 10 — Stop Instance A & Detach Volume

```bash
aws ec2 stop-instances --instance-ids $INSTANCE_A
aws ec2 wait instance-stopped --instance-ids $INSTANCE_A
echo "Instance A stopped ✅"

aws ec2 detach-volume --volume-id $VOL_ID
aws ec2 wait volume-available --volume-ids $VOL_ID
echo "Volume detached ✅"
```

### Recovering Lost Variables (if terminal resets)

```bash
INSTANCE_A=$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=Instance-A-Broken" \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

INSTANCE_B=$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=Instance-B-Rescue" \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

VOL_ID=$(aws ec2 describe-instances \
  --instance-ids $INSTANCE_A \
  --query 'Reservations[0].Instances[0].BlockDeviceMappings[0].Ebs.VolumeId' --output text)

IP_B=$(aws ec2 describe-instances \
  --instance-ids $INSTANCE_B \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
```

---

## Phase 11 — Attach Volume to Rescue Instance B

```bash
aws ec2 attach-volume \
  --volume-id $VOL_ID \
  --instance-id $INSTANCE_B \
  --device /dev/xvdf

aws ec2 wait volume-in-use --volume-ids $VOL_ID
echo "Volume attached to Instance B ✅"
```

---

## Phase 12 — Mount & Diagnose on Instance B

```bash
ssh -o PubkeyAcceptedAlgorithms=+ssh-rsa \
    -o HostKeyAlgorithms=+ssh-rsa \
    -i ~/.ssh/lab-key.pem ec2-user@$IP_B
```

Inside Instance B:

```bash
# Confirm broken volume visible
lsblk
# xvdf1 visible but no mountpoint = not mounted yet

# Check filesystem type
sudo file -s /dev/xvdf1
# SGI XFS filesystem data

# Check for duplicate UUID error
sudo dmesg | tail -20
# XFS: Filesystem has duplicate UUID - can't mount

# Create mount point and mount
sudo mkdir -p /mnt/broken-vol
sudo mount -t xfs -o nouuid /dev/xvdf1 /mnt/broken-vol

# Verify
df -h | grep broken-vol
ls /mnt/broken-vol
```

> ⚠️ Both instances from same AMI share identical XFS UUID.
> Always use `-o nouuid` when mounting a cloned XFS volume.

---

## Phase 13 — Fix the Broken fstab

```bash
# View broken fstab
cat /mnt/broken-vol/etc/fstab
# UUID=aaaaaaaa-fake-uuid-break /mnt/data ext4 defaults 0 2  <- CULPRIT ❌

# Remove the bad line
sudo sed -i '/fake-uuid-break/d' /mnt/broken-vol/etc/fstab

# Verify fix — only original healthy UUID line remains
cat /mnt/broken-vol/etc/fstab

# Unmount safely
sudo umount /mnt/broken-vol
exit
```

---

## Phase 14 — Reattach Volume to Instance A

```bash
aws ec2 detach-volume --volume-id $VOL_ID
aws ec2 wait volume-available --volume-ids $VOL_ID
echo "Volume detached from Instance B ✅"

aws ec2 attach-volume \
  --volume-id $VOL_ID \
  --instance-id $INSTANCE_A \
  --device /dev/xvda

aws ec2 wait volume-in-use --volume-ids $VOL_ID
echo "Fixed volume reattached to Instance A ✅"
```

---

## Phase 15 — Start Instance A & Verify Recovery

```bash
aws ec2 start-instances --instance-ids $INSTANCE_A
aws ec2 wait instance-running --instance-ids $INSTANCE_A

IP_A_NEW=$(aws ec2 describe-instances \
  --instance-ids $INSTANCE_A \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

echo "Instance A New IP: $IP_A_NEW"

sleep 30

ssh -o PubkeyAcceptedAlgorithms=+ssh-rsa \
    -o HostKeyAlgorithms=+ssh-rsa \
    -i ~/.ssh/lab-key.pem ec2-user@$IP_A_NEW
```

Inside Instance A — verify:

```bash
cat /etc/fstab   # No fake UUID line ✅
df -h            # Root mounted clean ✅
uptime           # System healthy ✅
exit
```

---

## Phase 16 — Cleanup

```bash
aws ec2 terminate-instances --instance-ids $INSTANCE_A $INSTANCE_B
aws ec2 wait instance-terminated --instance-ids $INSTANCE_A $INSTANCE_B

aws ec2 delete-volume --volume-id $VOL_ID 2>/dev/null || echo "Volume already gone"
aws ec2 delete-key-pair --key-name lab-key
rm -f ~/.ssh/lab-key.pem ~/.ssh/lab-key.pem.bak
aws ec2 delete-security-group --group-id $SG_ID

ASSOC_ID=$(aws ec2 describe-route-tables \
  --route-table-ids $RTB_ID \
  --query 'RouteTables[0].Associations[0].RouteTableAssociationId' --output text)
aws ec2 disassociate-route-table --association-id $ASSOC_ID
aws ec2 delete-route-table --route-table-id $RTB_ID

aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID
aws ec2 delete-subnet --subnet-id $SUBNET_ID
aws ec2 delete-vpc --vpc-id $VPC_ID

echo "All resources cleaned up ✅"
```

---

## Gotchas & Lessons Learned

| # | Issue | Root Cause | Fix |
|---|---|---|---|
| 1 | `No instances specified` on stop | Shell variables lost after terminal reset | Re-query instance IDs by Name tag |
| 2 | `IncorrectState` on DetachVolume | Instance still running | Must stop instance before detaching root EBS |
| 3 | `mount: wrong fs type` | Duplicate XFS UUID (same AMI) | Use `mount -t xfs -o nouuid` |
| 4 | `SSH: Permission denied (publickey)` | macOS OpenSSH 10.2 old RSA key format | Add `-o PubkeyAcceptedAlgorithms=+ssh-rsa` |
| 5 | Variables lost mid-session | Terminal session reset | Save all variable values immediately |

---

## Interview Answer Summary

> *"When an EC2 instance is unreachable, I stop it, detach its root EBS volume, and attach it as a secondary disk (`/dev/xvdf`) to a healthy rescue instance in the same Availability Zone. I SSH into the rescue instance, mount the volume using `mount -t xfs -o nouuid /dev/xvdf1 /mnt/broken-vol` (the `nouuid` flag handles duplicate XFS UUID from cloned AMI), then fix the issue — in this case a corrupted `/etc/fstab`. Once fixed, I unmount, detach, reattach back to the original instance as `/dev/xvda` (root device), and start it. SSH works again."*

---

## Quick Reference — Common Fixes via Rescue Mount

```bash
# Fix bad fstab entry
sudo sed -i '/bad-entry/d' /mnt/broken-vol/etc/fstab

# Fix SSH authorized keys
cat ~/.ssh/id_rsa.pub >> /mnt/broken-vol/home/ec2-user/.ssh/authorized_keys

# Fix corrupted sshd_config
sudo nano /mnt/broken-vol/etc/ssh/sshd_config

# Check boot logs
sudo cat /mnt/broken-vol/var/log/messages | tail -50

# Chroot into broken OS
sudo chroot /mnt/broken-vol /bin/bash
```

🗺️ Full Troubleshooting Decision Tree

```bash
Instance Unreachable?
│
├── Can you PING it?
│   ├── NO  → Check Security Group, NACL, Route Table, IGW (AWS level)
│   └── YES → OS is up but SSH failing
│
├── SSH Connection Refused (port 22)?
│   ├── Check Security Group → port 22 open?
│   └── Check sshd running → /etc/ssh/sshd_config corrupt?
│
├── SSH Permission Denied?
│   ├── Wrong key? → Check authorized_keys
│   ├── Wrong user? → ec2-user vs ubuntu vs admin
│   └── Wrong permissions? → chmod 600 authorized_keys
│
├── Instance Not Booting?
│   ├── Check console output → AWS Console → Get System Log
│   ├── fstab issue?  → EBS Rescue → fix /etc/fstab
│   ├── Kernel panic? → EBS Rescue → check /var/log/messages
│   └── Filesystem corrupt? → xfs_repair / e2fsck
│
└── All else fails?
    └── EBS Volume Rescue Method ← What we practised! ✅
