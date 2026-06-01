# AWS EBS Multi-Attach and EFS Shared Storage

## Objective

This project demonstrates:
- AWS EBS Multi-Attach
- AWS EFS shared storage
- Linux mounting and permissions
- Shared storage concepts in AWS

## Architecture

Two EC2 instances were used to test:
- EBS Multi-Attach block storage
- EFS shared filesystem storage


## EBS Multi-Attach

An io2 EBS volume was created with Multi-Attach enabled and attached to two EC2 instances.


### EBS Volume Created

![EBS Volume](screenshots/ebs-multiattach-volume.png)

### EBS Attached To Both Instances

![EBS Attached](screenshots/ebs-attached.png)
### Observation

Although the same EBS volume can attach to multiple instances, standard Linux filesystems such as XFS/ext4 are not cluster-aware. Shared file visibility issues can occur without clustered filesystem coordination.



![EBS Volume](screenshots/ebs-multiattach-volume.png)



## EFS Shared Storage

Amazon EFS was mounted successfully on both EC2 instances using NFS.

A file created from instance1 was immediately visible from instance2.
### EFS Mounted on Instance 1

![EFS Mounted 1](screenshots/efs-mounted-instance2.png)

### EFS Mounted on Instance 2

![EFS Mounted 2](screenshots/efs-mounted-instance2.png)

### Shared File Verified

![Read Test](screenshots/efs-test.png)



## EBS vs EFS

| Feature | EBS | EFS |
|---|---|---|
| Storage Type | Block Storage | File Storage |
| Multi-instance Access | Limited | Native |
| Protocol | Block Device | NFS |
| Shared Filesystem | No | Yes |
| Best Use Case | Databases | Shared Linux Storage |



## Commands Used

Commands used during setup are available in:

`commands/commands-used.md`

## Lessons Learned

- EBS Multi-Attach shares block storage, not coordinated filesystem state.
- EFS is better suited for shared file access between EC2 instances.
- Linux ownership and permissions affect EFS write access.
