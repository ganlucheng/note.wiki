1 Linux 挂载磁盘分区
fdisk -l  查看是否有增加空间
2、用Fdisk /dev/sdb来进行分区操作 
n --新建分区
p --分区 
4 分区编号
输入分区簇 起始跟终止
w --写入 
3 reboot 
4 -- 格式化
5 vi /etc/fstab
/dev/sda4               /opt/ora                ext4     defaults 0 0
把新分区加到 /opt/ora
6 挂载新分区
mount /dev/sda4