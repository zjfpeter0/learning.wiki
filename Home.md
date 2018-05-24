Welcome to the learning wiki!
# ubuntu 的备份
tar -cvpzf /os_backup/ubuntu14_ver0.1.tar.gz --exclude=os_backup --exclude=proc --exclude=tmp --exclude=mnt --exclude=sys  --exclude=lost+found / > /dev/null

# 恢复指令
## 恢复主机上
备份fstab文件
tar -cvpzf fstab.tar.gz /etc/fstab 
备份 /boot/grub
tar -cvpzf grub.tar.gz /boot/grub
替换
tar -xvpzf /os_backup/ubuntu14_ver0.1.tar.gz  -C /
恢复 fstab
tar -xvpzf fstab.tar.gz etc/ /etc/fstab
恢复grub
tar -xvpzf grub.tar.gz boot/grub /boot
