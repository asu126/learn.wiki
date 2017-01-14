```
# 参考链接
http://www.cnblogs.com/wangqiguo/archive/2013/01/10/mono.html
http://bruce007.blog.51cto.com/7748327/1322236
```
1. # df -h   -- 查看
2. # fdisk -l  --查看
3. # fdisk /dev/xvdb -- 分区
   # sudo mkfs -t ext4 /dev/xvdb1 (0格式化）
4. # mount -t ext4 /dev/sdb /devdata  挂载分区
5. # ls -l /dev/disk/by-uuid/     -- 设置开机自动挂载
   # UUID=0f648388-edae-4d54-b5ac-7afe9ce16b72 /host      ext4  defaults    0     3