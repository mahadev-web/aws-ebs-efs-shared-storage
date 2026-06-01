# Commands Used

## EBS

```bash
lsblk
sudo mkfs -t xfs /dev/nvme1n1
sudo mkdir /shared-ebs
sudo mount /dev/nvme1n1 /shared-ebs
```

## EFS

```bash
sudo dnf install amazon-efs-utils -y
sudo mkdir /efs
sudo mount -t efs fs-xxxxx:/ /efs
df -h
echo "hello from instance1" > /efs/test.txt
cat /efs/test.txt
```
