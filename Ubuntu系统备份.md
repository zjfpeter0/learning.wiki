Welcome to the learning wiki!
# ubuntu 的备份
tar -cvpzf /os_backup/ubuntu14_ver0.1.tar.gz --exclude=os_backup --exclude=proc --exclude=tmp --exclude=mnt --exclude=sys  --exclude=lost+found / > /dev/null

# 恢复指令
## 恢复主机上
### 备份fstab文件
tar -cvpzf fstab.tar.gz /etc/fstab 
### 备份 /boot/grub
tar -cvpzf grub.tar.gz /boot/grub
### 替换
tar -xvpzf /os_backup/ubuntu14_ver0.1.tar.gz  -C /
### 恢复 fstab
tar -xvpzf fstab.tar.gz etc/ /etc/fstab
### 恢复grub
tar -xvpzf grub.tar.gz boot/grub /boot
# 遇到的问题
## 没有备份fstab文件
使用blkid获取sda的uuid，修改fstab
使fstab能够修改
mount -n -o remount,rw /
## 没有备份 /boot/grub
Problem：Ubuntu Give up waiting for root device
启动时选择ubuntu， 按e，进入grub menu list修改，修改root uuid
顺利启动后，要在系统中修改/boot/grub/grub.cfb,否则依旧会出现Problem：Ubuntu Give up waiting for root device

# 待解决问题 
备份后依旧出现的问题，启动后出现gnome-software问题，显示ubuntu内部错误
