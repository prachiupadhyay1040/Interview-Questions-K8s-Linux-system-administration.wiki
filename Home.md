Welcome to the Interview-Questions-K8s-Linux-system-administration wiki!

🔹 Kubernetes Q&A 

Basic Questions
1. What is Kubernetes?
👉 It’s a container orchestration platform that automates deployment, scaling, and management of applications.

2. Pod vs Container?
👉 Pod = smallest deployable unit in Kubernetes. A pod can contain one or multiple containers that share network + storage.

3. ReplicaSet vs Deployment?
👉 ReplicaSet ensures a fixed number of pods are running. Deployment adds rolling updates, rollback, and versioning on top of ReplicaSet.

4. ConfigMap vs Secret?
👉 Both store configuration, but Secret is base64 encoded (used for sensitive info like passwords). ConfigMap is plain text (non-sensitive configs).

5. Service types in K8s?
ClusterIP → default, internal communication.


NodePort → exposes service on <NodeIP>:<Port>.


LoadBalancer → integrates with cloud LB.


ExternalName → maps service to external DNS.



Intermediate / Advanced
6. What is a StatefulSet?
👉 Used for stateful applications (DB, Kafka, Zookeeper). Provides sticky identity for pods, stable storage, and ordered deployment/termination.

7. How does Kubernetes handle Networking?
👉 Every Pod gets its own IP (flat network model). All pods can communicate with each other without NAT. CNI plugins (Calico, Flannel, Cilium) handle networking.

8. How to scale an application in K8s?
👉 kubectl scale deployment <name> --replicas=5
 OR
 👉 HPA (Horizontal Pod Autoscaler) → scales based on CPU/memory/custom metrics.

9. Difference between DaemonSet and Deployment?
👉 DaemonSet ensures one pod runs on every node (good for monitoring agents like Prometheus Node Exporter, Fluentd). Deployment ensures replicas, not node-specific.

10. What is etcd in Kubernetes?
👉 It’s a key-value store that stores all cluster data (desired + current state). If etcd fails, the cluster loses its state.

11. How does kube-proxy work?
👉 It runs on every node and manages iptables/ipvs rules to forward traffic to correct pod behind a service.

12. How does Kubernetes handle secrets securely?
👉 By default, stored in etcd (base64 encoded). For production → enable encryption at rest + RBAC + external secret managers (Vault, AWS Secrets Manager).

13. How does Kubernetes manage high availability of pods?
👉 Through ReplicaSets, Deployments, HPA, PodDisruptionBudgets, and auto-restarts by kubelet.

14. Explain control plane components.
API Server → exposes K8s API


etcd → key-value store


Controller Manager → ensures desired state


Scheduler → assigns pods to nodes


Cloud Controller Manager → integrates with cloud providers



Troubleshooting / Practical
15. A pod is in CrashLoopBackOff. How will you debug?
kubectl describe pod <pod-name> → check events.


kubectl logs <pod-name> → container logs.


kubectl exec -it <pod> -- /bin/sh → debug inside.


Check image, livenessProbe/readinessProbe failures.
 👉 Mostly wrong configs, missing env vars, bad image, or app error.



16. Pod stuck in Pending state?
👉 Reasons:
Not enough resources (CPU/mem).


NodeSelector/Taints not matched.


StorageClass/PVC unavailable.


Use: kubectl describe pod <pod>



17. Node is in NotReady state. What to check?
kubectl describe node <node>


Check kubelet status on node → systemctl status kubelet


Network issues (CNI not working).


Disk pressure, memory pressure.



18. Service not accessible. How to debug?
kubectl get svc → check type/port.


kubectl describe svc → endpoints?


kubectl get endpoints <svc> → are pods attached?


kubectl exec -it <pod> -- curl <svc>:<port> → internal test.


If NodePort/LoadBalancer → check firewall/security groups.



19. PVC/PV issue: Pod not mounting volume.
kubectl describe pvc <name> → Bound/Unbound?


Check StorageClass provisioner.


If using NFS/Gluster, check access permissions.



20. Deployment rollout failed. How to rollback?
👉 kubectl rollout undo deployment <name>
 👉 kubectl rollout status deployment <name>

21. How do you upgrade a Kubernetes cluster?
👉 Drain nodes (kubectl drain <node>), upgrade control plane first (kubeadm), then worker nodes. Test workloads → uncordon nodes.

22. How to secure the Kubernetes cluster?
RBAC + Service Accounts.


Network Policies (limit traffic between namespaces).


Pod Security Policies (or Pod Security Admission).


Secrets encryption at rest.


Limit container privileges (no root, read-only FS).



🔥 Pro-Tip for SRE role:
 When asked troubleshooting, always answer in Step-wise Debugging style:
 👉 “First, I will check pod events → then logs → then resource allocation → then networking.”
































🔹 Linux System Administration Questions & Answers
(100+ questions, structured from basic → advanced → RHCSA → troubleshooting)

A. Linux Basics
Q1. What is the Linux kernel?
Core of the operating system.


Handles process management, memory, device drivers, system calls.
Q2. Difference between Linux and Unix?
Unix: Proprietary OS (Solaris, AIX, HP-UX).


Linux: Open-source, Unix-like, multiple distros (RHEL, Ubuntu, CentOS).
Q3. How to check Linux OS version?
cat /etc/redhat-release
cat /etc/os-release
uname -r
Q4. What is the difference between absolute and relative path?
Absolute path: Full path from root / (e.g., /home/prachi/file.txt).


Relative path: Relative to current working dir (../file.txt).
Q5. How do you check system hostname?
hostname
hostnamectl

B. File Management
Q6. How do you search for a string in files?
grep "error" /var/log/messages
grep -r "prachi" /etc
Q7. Difference between > and >>?
> → overwrite file.


>> → append to file.
Q8. What is a sticky bit?
Special permission on directories.


Prevents users from deleting others’ files.


Example: /tmp has a sticky bit (drwxrwxrwt).
Q9. How do you compress files?
tar -cvf file.tar dir/
gzip file.tar
bzip2 file.tar
xz file.tar
Q10. How do you find the top 10 biggest files?
du -ah / | sort -rh | head -n 10
C. User & Group Management
Q11. How do you create a group and add a user?
groupadd developers
useradd -G developers john



Q12. How to lock/unlock a user account?
passwd -l john   # lock
passwd -u john   # unlock

Q13. What is /etc/passwd and /etc/shadow?
/etc/passwd: User info (UID, GID, home, shell).


/etc/shadow: Encrypted password + expiry details.


Q14. Difference between UID 0 and other UIDs?
UID 0 = root user (superuser).


Other UIDs = normal users.


Q15. How to switch to another user without password?
su - john

D. Process & System Monitoring
Q16. How do you check all running processes?
ps -ef
Top
htop

Q17. How to kill a process?
kill -9 <PID>
pkill httpd

Q18. How do you check system uptime?
uptime

Q19. What is load average in Linux?
Average number of processes in ready/running state.


Example: load average: 1.5, 2.0, 2.2 (1, 5, 15 mins).


Q20. How to check which process consumes most memory?
top
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem | head

E. Networking
Q21. How do you check IP address?
ip addr show
ifconfig
Q22. How do you add a static route?
ip route add 192.168.2.0/24 via 192.168.1.1
Q23. How do you check open ports?
ss -tulnp
netstat -tulnp
Q24. Difference between TCP and UDP?
TCP: Reliable, connection-oriented, slower. (SSH, HTTP, FTP).


UDP: Fast, connectionless, no reliability. (DNS, NTP, VoIP).


Q25. How do you capture network packets?
tcpdump -i eth0 port 80
F. Disk Management
Q26. How to check disk partitions?
lsblk
fdisk -l

Q27. How to mount a filesystem?
mount /dev/sdb1 /mnt

Q28. How to make permanent mount?
Add to /etc/fstab:
/dev/sdb1 /mnt ext4 defaults 0 0

Q29. How to extend an LVM volume?
lvextend -L +5G /dev/vg1/lv1
resize2fs /dev/vg1/lv1
Q30. How to check disk health?
smartctl -a /dev/sda

Boot & GRUB
Q31. Explain Linux boot process.
BIOS/UEFI


Boot loader (GRUB)


Kernel load


Init/systemd


Runlevel/target


Q32. How do you change default target in systemd?
systemctl get-default
systemctl set-default multi-user.target

Q33. How to regenerate initramfs?
dracut -f
Q34. How to reinstall GRUB?
grub2-install /dev/sda
grub2-mkconfig -o /boot/grub2/grub.cfg


Q35. What is rescue.target?
Minimal mode for troubleshooting.


Similar to single-user mode.



H. Security & SELinux
Q36. How do you check SELinux status?
getenforce
sestatus

Q37. How do you change SELinux mode temporarily?
setenforce 0   # permissive
setenforce 1   # enforcing

Q38. How do you open a port in firewall?
firewall-cmd --add-port=8080/tcp --permanent
firewall-cmd --reload

Q39. How do you generate SSH keys?
ssh-keygen -t rsa -b 4096
ssh-copy-id user@server

Q40. How to check failed login attempts?

lastb
grep "Failed password" /var/log/secure

I. RHCSA-Specific
Q41. How do you set a default target in systemd?
systemctl set-default graphical.target

Q42. How do you configure a local user quota?
edquota -u prachi

Q43. How do you create and mount a swap partition?
mkswap /dev/sdb2
swapon /dev/sdb2

Q44. How do you schedule jobs with cron?
crontab -e
* * * * * /[script.sh](http://script.sh/)

Q45. How do you configure autofs?
Install autofs.


Edit /etc/auto.master.


Example: /mnt /etc/auto.misc.


Restart autofs.



J. Troubleshooting / Scenarios
Q46. A user cannot write to a file but has write permission. Why?
Check parent directory permissions.


Q47. System shows "Read-only filesystem". What do you do?

mount -o remount,rw /
dmesg | tail

Q48. How do you recover deleted files?
If process still holds → lsof | grep deleted.


Else → backup or forensic tools (extundelete).


Q49. What if /etc/passwd is deleted?
Boot with live CD.


Recreate /etc/passwd manually.


Restore from backup.


Q50. Network is down after reboot. How to check?
nmcli con show


Check /etc/sysconfig/network-scripts/ifcfg-eth0


🔹 Linux System Administration Questions (Part 2)

K. Storage & Filesystem Advanced
Q51. How do you check inode usage?
df -i

Q52. What happens if inodes are full but disk space is available?
No new files can be created.


Delete unused small files or add more storage.


Q53. How do you create an encrypted filesystem?
cryptsetup luksFormat /dev/sdb1
cryptsetup luksOpen /dev/sdb1 secure
mkfs.ext4 /dev/mapper/secure

Q54. Difference between ext4 journaling modes?
Ordered (default): metadata journaled, data written before metadata.


Writeback: only metadata journaled, less safe.


Journal: both metadata & data journaled, safest but slower.


Q55. How to resize an ext4 filesystem?
resize2fs /dev/vg1/lv1


L. Package Management
Q56. How do you find which package installed a file?
rpm -qf /etc/passwd

Q57. How do you list all installed packages?
rpm -qa
dnf list installed

Q58. Difference between rpm and yum/dnf?
rpm: low-level package manager.


yum/dnf: high-level, resolves dependencies.


Q59. How do you exclude a package from being updated?
echo "exclude=kernel*" >> /etc/yum.conf

Q60. How do you check if a package is signed?
rpm -K package.rpm


M. Logs & System Audit
Q61. Where are system logs stored?
/var/log/messages


/var/log/secure


/var/log/dmesg


/var/log/httpd/


Q62. How do you check kernel logs?
dmesg
journalctl -k

Q63. How to monitor logs in real time?
tail -f /var/log/messages

Q64. What is auditd?
Linux auditing daemon.


Monitors system calls, file changes, access.


Q65. How do you create an audit rule?
auditctl -w /etc/passwd -p wa -k passwd_change
ausearch -k passwd_change


N. Advanced Networking
Q66. How do you change hostname in RHEL?
hostnamectl set-hostname server1.example.com

Q67. How do you check DNS resolution?
dig google.com
nslookup google.com

Q68. How do you set static IP using nmcli?
nmcli con mod eth0 ipv4.addresses 192.168.1.100/24
nmcli con mod eth0 ipv4.gateway 192.168.1.1
nmcli con mod eth0 ipv4.method manual
nmcli con up eth0

Q69. What is bonding in Linux?
Network interface bonding = NIC teaming.


Provides redundancy & load balancing.


Q70. How do you check network connections?
ss -ant


O. Services & Systemd
Q71. How do you check service logs in systemd?
journalctl -u httpd

Q72. How to stop a service from starting at boot?
systemctl disable httpd

Q73. How to mask a service?
systemctl mask httpd

(Prevents even manual start.)
Q74. How to create a custom systemd service?
Create /etc/systemd/system/myapp.service


[Unit]
Description=My App

[Service]
ExecStart=/usr/bin/python3 /opt/app.py

[Install]
WantedBy=multi-user.target

Enable: systemctl enable --now myapp


Q75. How to check last system reboot time?
who -b


P. Backup & Recovery
Q76. How to take a backup using rsync?
rsync -av /home/ /backup/

Q77. How to create incremental backups with tar?
tar --listed-incremental=snapshot.file -cvf backup.tar /home

Q78. How do you clone a partition?
dd if=/dev/sda of=/dev/sdb bs=64K conv=noerror,sync

Q79. How do you backup and restore MBR?
dd if=/dev/sda of=mbr.img bs=512 count=1
dd if=mbr.img of=/dev/sda

Q80. How do you backup and restore LVM snapshots?
lvcreate -L 1G -s -n snap /dev/vg1/lv1
lvconvert --merge /dev/vg1/snap


Q. Kernel & Performance
Q81. How do you check kernel version?
uname -r

Q82. How do you load/unload kernel modules?
lsmod
modprobe <module>
rmmod <module>

Q83. How to check hardware info?
lscpu
lsblk
lspci
lsusb

Q84. How do you change kernel parameters?
sysctl -w net.ipv4.ip_forward=1

(Permanent: /etc/sysctl.conf)
Q85. How do you analyze performance issues?
CPU → top, sar -u.


Memory → free -m.


Disk → iostat -x.


Network → iftop.



R. Virtualization & Containers
Q86. What is KVM?
Kernel-based Virtual Machine.


Provides full virtualization using hardware extensions.


Q87. How do you list VMs in KVM?
virsh list --all

Q88. Difference between Docker and KVM?
Docker: Containerization, lightweight, shares kernel.


KVM: Full virtualization, separate OS.


Q89. How do you check cgroups in Linux?
lssubsys -am

Q90. How do you limit CPU usage of a process?
cpulimit -p <PID> -l 50


S. NFS & Samba
Q91. How do you configure NFS server?
Install: yum install nfs-utils.


Edit /etc/exports:

 /data *(rw,sync,no_root_squash)


Start: systemctl enable --now nfs-server.


Q92. How do you mount NFS client?
mount -t nfs server:/data /mnt

Q93. How do you configure Samba?
Edit /etc/samba/smb.conf


Add:


[share]
   path = /data
   browsable = yes
   writable = yes

Restart smb.


Q94. How do you mount CIFS share?
mount -t cifs -o username=user,password=pass //server/share /mnt

Q95. Difference between NFS and Samba?
NFS: Unix/Linux systems.


Samba: Interoperability with Windows.



T. RHCSA Practical Tasks
Q96. How do you configure a local YUM repository using DVD?
mount /dev/cdrom /mnt

Edit /etc/yum.repos.d/local.repo:
[local]
name=Local Repo
baseurl=file:///mnt
enabled=1
gpgcheck=0

Q97. How do you configure autofs to mount NFS?
/etc/auto.master:

 /mnt /etc/auto.nfs


/etc/auto.nfs:

 share -rw server:/data


Q98. How do you create an LVM snapshot and restore it?
lvcreate -L 1G -s -n snap /dev/vg1/lv1
lvconvert --merge /dev/vg1/snap

Q99. How do you reset the root password in RHEL 8/9?
Boot to GRUB.


Add rd.break.


Mount root RW: mount -o remount,rw /sysroot.


chroot /sysroot.


passwd root.


touch /.autorelabel.


Reboot.


Q100. How do you configure a firewall for HTTP service?
firewall-cmd --add-service=http --permanent
firewall-cmd --reload


U. Troubleshooting Advanced
Q101. Server boots to emergency mode. What do you check?
/etc/fstab errors.


Disk corruption.


Kernel panic.


Q102. A file system is corrupted. How do you fix it?
fsck /dev/sda1

Q103. A user complains they can’t connect via SSH. Steps?
Check sshd running.


Check firewall.


Verify PermitRootLogin in /etc/ssh/sshd_config.


Check logs: /var/log/secure.


Q104. Server is running out of memory. How do you troubleshoot?
Check memory: free -m.


See processes: top.


Check swap: swapon -s.


Add swap if needed.


Q105. Disk space 100% full. How do you find culprit?
du -ahx / | sort -rh | head -20

Q106. Kernel panic occurred. What do you do?
Boot to rescue mode.


Check logs in /var/log/dmesg.


Check hardware failures.


Reinstall kernel if corrupted.


Q107. Web server running but not accessible. Troubleshoot?
Check firewall: firewall-cmd --list-all.


Verify ss -tulnp | grep 80.


Ensure app logs have no errors.


Q108. How do you check why a system rebooted?
last -x | grep reboot
journalctl -b -1

Q109. How do you find top I/O consuming processes?
iotop
pidstat -d 1

Q110. How do you identify zombie processes?
ps aux | grep Z

Zombie = completed process, still in process table.
