# Types of Partition  
1.Boot (/boot)  
2.Root (/) or (/root)  
3.Swap (/swap) -> for virtual memory  
  
  
cd, ls, mkdir,... etc all lies on /bin  
  
  
mkdir day{1..30}  
mkdir name{a..z}  
  
  
ls -l  or   ll   (show all date, read, write permission)  
  
  
mkdir -p abc/def/efg    p->parent  
creates full path of directory i.e. abc, def(sub-directory), efg(sub-sub directory)  
  
  
# Create file only  
touch abc.txt  
touch abc.txt def.txt  
touch day{1..40}.txt  
  
  
# cat -> create / edit file  
cat abc.txt     display content  
cat > abc.txt   create a file    
                // Write  
                ctrl + D to save  
                ## overrides data if file is already created  
cat >> abc.txt  (append data)  
cat abc.txt def.txt > hello.txt     concatenate files  
  
  
# rm -rvf abc*  
r -> recursively  
v -> vervose i.e. shows what is deleted in terminal  
f -> forcefully   
  
  
# cp -rvf source destination  
![alt text](image-1.png)  
![alt text](image.png)  
  
# mv -vf  source destination (r not available)  
  
  
  
# vim works in 3 mode  
1. command mode     -> yy(copy line), yw(copy word), nyy(copy no of lines)  
                    -> dd(delete line), ndd(delete no of lines)  
                    -> G(go to buttom), gg(go to top), ngg(nth line from top)  
                    -> p(paste), u(undo), ctrl+r(redo)  
  
2. insert  mode     ->command mode to insert mode(a,i,o)  
                    ->insert mode to command mode(esc)  
  
3. extend  mode     ->command mode to extended mode (shift + :)  
                    ->extent mode to command mode:  
                        -> w  
                        -> q  
                        -> wq  
                        -> wq!  (forceful)  
                        -> se nu  (serial number)  
                        -> se nohu (hide serial number)  
  
  
  
# /bin/bash     login shell  
  
# /etc/passwd   user account property  
  
# /etc/shadow   user password property  
  
#Every user has unique User ID  
 0 to 999  ->  for system user ID  
 1000 to above -> normal user ID  
  
  
# Change password  
passwd userName  
  
# Switch user  
su userName  
  
# Add User  
useradd userName  
  
  
# Delete user  
userdel -r userName  
but first you need to kill all running process of this user  
and you must be login with another user   
-> ps -u userName   -> list process status (ps)  
-> kill -9 **<**processID**>**  
-> pkill -u **<**userName**>**  -> kill all process  
  
  
  
# Linux User Modification  
->Modify user login name  
usermod -l newName oldName  
  
->change userId  
usermod -u newID userName  
  
->comment for user  
usermod -c "Hacker" userName  
  
->change home directory for user  
usermod -d /newDirectory userName    -> it only updates /etc/passws to say the user's new home is /newDirectory  
                                     -> ❌ create the folder    ❌ move any data    ❌ copy anything  
->usermod -d /newDirectory -m user   -> -m means move       it does all    
  
Block user (no permission to login)  
usermod -s /sbin/nologin userName  
  
Unblock user  
usermod -s /bin/bash userName  
  
Lock user Password (add ! in beginning of encrypted password)  
usermod -L userName  
  
Unlock user Password  
usermod -U userName  
  
  
  
# Linux Group Account  
Types of Account :  
1) Primary Group (Automatically assigned when the user is created.)  
2) Secondary Group (Additional groups the user is a member of. Gives extra permissions to access shared resources or directories)  
a user is in 1 Primary group and can be in many secondary group  
  
  
  
# Group Account Database  
group account properties   
/etc/group  
group admin account properties  
/etc/gshadow  
  
  
    
change groupID of a user or add user into another group  
groupmod -g groupID userName  
  
new group account  
groupadd groupName  
  
delete group account  
groupdel groupName  
  
add single user in a group  
gpasswd -a userName groupName  
  
remove user from group  
gpassswd -d userName groupName  
  
add/remove multiple user from group  
gpasswd -M name1, name2, name3,  groupName       ->to remove name3   
                                                 ->gpasswd -M name1, name2  
  
  
make a user group admin or add into admin list  
gpasswd -A userName groupName  
  
  
  
# Linux Basic Permissions :  
File/Folder Permission types:    
i. Basic Permission (rwx)  
ii. ACL Permission (Access Control List)  
    a.SUID (set userID) ->  executable runs with file owner's permissions  
    b.SGID (set groupID) -> executable or folder runs with group permissions  
    c.sticky bit (not allow other to delete/rename even they have write permission) -> Only owner can delete  
iii. Special Permission (extra bit added for special behaviour)  
  
  
        drwxr-xr-x  
          
starting d->directory, l-> shortcut, - -> file
then 3 consecutive is for owner/user i.e. rwx it has r(read), write(w), and execute(x) permission  
then 3 consecutive is for group owner i.e. r-x  it has read and execute but no write permission  
then remaining 3 is for other permission(everyone else) i.e. r-x  it has read and execute but no write permission  
  
  
  
## Change file/directory permission  
u  ->  user(starting 3 permissions),    g  ->  group(middle 3),   o  ->  others(ending consecutive 3 permission)  
chomd o/u/g +wr file/directory      add w,r permission  
chomd o/u/g -wr file/directory      remove w,r permission  
  
  
  
# Network Configuration  
#view ip address  
ip addr or ifconfig    
  
#show connection list  
nmcli connection show (nmcli -> network manager coommand line)  
  
#Static IP vs Dynamic IP(automatically assigns ip also called DHCP (Dynamic Host Configuration Protocol))  
  
#Network Connection Manually or Static IP  
nmcli connection add con-name *"ConncetionName"* ifname *"interfaceName"* type *"type_like_ethernet_or_what"* ipv4.address *"ipAddress"* gw4 *"defaultGateway"* ipv4.dns *"DNS"* connection.autoconnect **yes** ipv4.method **manual**  
  
#Network Connect automatically or Automatic IP or DHCP  
nmcli connection add conn-name *"ConnectionName"* ifname *"interfaceName"* type *"type_like_ethernet_or_what"* connection.autoconnect **yes** ipv4.method **auto**  
  
nmcli connection up/down *"connectionName"*  
  
#List NIC  
nmcli device status  
  
#Modify Connection  
nmcli connection modify *"ConnectionName"* ipv4.address/ipv4.dns/gw4  
what you want to modify? only write it. Then it asks you for input  
  
#Connection Profile is stored in   
/etc/NetworkManager/system_connections  
  
#Delete connection  
nmcli connection delete *"ConnectionName"*  
  
#Check hostname  
hostname  
  
#Get GUI for network managing  
nmtui  
nmtui->network manager Text-based User Interface  
  
  
  
# Disk Management  
Types of disk:  
1) SATA  
2) PATA  
3) Virtual Disk  
  
  
## SATA Disk  
/dev/sda ->disk 1  
/dev/sdb ->disk 2    
  
/dev/sdb1 -> disk 2 first partition  
/dev/sdb2 -> disk 2 second partition  
/dev/sdb3 -> disk 2 third partition  
  
  
## PATA Disk (40 pins)  
/dev/hda -> disk 1  
/dev/hdb -> disk 2  
  
/dev/hda1 -> disk 1 first partition  
/dev/hda2 -> disk 1 second partition  
  
  
## Virtual DISK  
  
  
  
  
  
  
#Partition Type:  
1) Primary Partition (in max a disk can have 4 partitions)  
2) Extended Partition (if you more then 4 partitions made then 3 will be primary others will be packed into one i.e. extended partition. Eg. if you want 10 partitions 3(or less) can be primary and remaining 7(or left one) are logical partition what are packed together in extended partition)  
3) Logical Partition (always starts from /dev/sda5)  
  
  
l -> show list type of disk  
n -> create new partition on disk  
d-> delete partition from disk  
q -> quit  
p -> print partition  
t -> type change of partition  
  
#Show hardware list  
lsblk or fdisk -l  
(lsblk -> ls(list)+blk(block storage device) and fdisk -l -> (l)list disk partition using fdisk(fixed disk editor))  
  
#Create new partition  
fdisk /dev/sdb  
//asks for an option (l, n, d, q, t, p, ....)  
  
  
mounting -> attaching  a partition to a directory (mount point)  
unmounting -> safely deatching storage device from file system  
  
#Show all mount moints  
df -h  
(disk filesystem  human-readable)  
  
  
# Linux Virtual Machines  
windows file system: fat, fat32, exfat, ntfs  
linux file system : ext, ext2, ext3, ext4, xfs  
  
#Create Partition  
fdisk /dev/sdb (in disk-2)  
//asks for input  
  
#Create file system on created partition  
mkfs.xfs /dev/sdb1  
mkfs.ext4 /dev/sdb1  
mkfs -> make file system  
  
### mount point on an directory  
#Temporary mounting(removes after system restart)  
mkdir /dir1  
mount /dev/sdb1 /dir1   
  
#Permanent mounting  
mkdir /dir1  
vim /etc/fstab  
(go into insert mode and add this line below)  
/dev/sdb1 /dir1 xfs default 0 0   
first 0 -> no dump backup  
second 0 -> linux never checks this /dir even in boot also or even in error  
fstab -> filesystem table  
  
  
  
## LVM(Logical Volume Manager)  
  
![alt text](lvm-1.png)  
  
#first create partition on disk and change type we will add this partition to group  
fdisk /dev/sdb  
// enter all things asked  
// also choose t(type change) to linux VM i.e. 8e  
  
Similarly do all for all disk you want to group  
  
#Create physical volume  
pvcreate /dev/sdb1 /dev/sda1 /dev/sdc1  
  
  
#Create volume group  
vgcreate "volume_group_1" /dev/sda1 /dev/sdb1 /dev/sdc1  
  
#List physical volume  
pvs  
#List volume group  
vgs  
#List LVM  
lvs  
  
#Create LVM   
lvcreate -L +"*80GB*" -n "*Logical_Volume_1*" "volume_group_1"  
lvcreate -L +"*80GB*" -n "*Logical_Volume_2*" "volume_group_1"  
  
#After this give file system and mount it  
mkfs.xfs  /dev/ "volume_group_1" / "*Logical_Volume_1*"  
mkfs.xfs  /dev/ "volume_group_1" / "*Logical_Volume_2*"  
vim /etc/fstab  
(go into insert mode and add this line below)  
mkdir /dir1   
/dev/ "volume_group_1" / "*Logical_Volume_1*"   /dir1  xfs  default  0 0     
/dev/ "volume_group_1" / "*Logical_Volume_2*"   /dir1  xfs  default  0 0    
  
  
  
# Linux SSH(Secure Shell) Commands  
ssh vs telnet       -> both to access remote system over a network  
ssh:  
 secure  
 data is encrypted   
 port no 22  
  
Telnet:   
 not secure  
 data is sent in plain text  
 port no 23  
 older  
  
  
## SSH  
Uses public and private key to establish a connection between a source and destination computer.  
  
#Enable SSH  
vim /etc/ssh/sshd_config  
// go to line 40 and remove '#' and make PermitRootLogin = yes  
// go to line 65 and remove '#' and make PasswordAuthentication = yes  
sshd_config = Secure Shell Daemon Configuration file  
sshd is the server-side program that listens for incoming SSH connections on port 22  
  
then you need to restart ssh service by  
systemctl restart sshd  
  
#### sshd:  
It waits for someone to connect to your computer using SSH.  
It listens on port 22 (default SSH port).  
When someone runs:  
    ssh username@ip_address  
Their request first reaches sshd, not you.  
Then sshd:  
a. asks for a password or key  
b. verifies the user  
c. opens a secure encrypted remote terminal session  
  
  
### Connect remote server/computer from windows:  
ping ipAddress  
//checks if remote system is reachable over network  
//ping sends ICMP(internet control message protocol) "Echo Request" packet to target ipAddress and  
//if remote system is reachable, it responds with ICMP "Echo Reply" packet  
then  
Open putty and enter Ip and port=22 and start  
//login as : "*Here enter name(host) and password*"  
//now you can use CLI  
  
  
### Connect remote server/computer from Linux:  
ssh username@ipAddress  
or  
ssh hostname@ipAddress  
//enter password you will get CLI  
  
  
  
#In remote system if you don't want to give access by some user i.e. restrict a user for ssh service :   
vim /etc/ssh/sshd_config  
//Make PermitRootLogin = no     (this will restrict all user)  
//If you want only few to restrict  
vim /etc/ssh/sshd_config  
//Search for DenyUsers  
// and add the name of username you want to restrict   
  
Then restart ssh service:  
systemctl restart sshd  
  
  
#Firewall -> inbound policy(restriction and filtration) and outbound policy(no restriction)  
  
#In linux  
firewalld = firewall daemon(runs in background)  
#Check firewall status:  
systemctl status firewalld  
  
#Start Firewall temporarily:   
systemctl start firewalld  
  
#Stop Firewall temporarily:  
systemctl stop firewalld  
  
#Permanently enable/disable firewall:  
systemctl enable/disable firewalld   