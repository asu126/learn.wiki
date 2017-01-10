安装nfs-kernel-server
sudo apt-get update
sudo apt-get install nfs-kernel-server
 配置/etc/exports
sudo vi /etc/export
配置格式如下：
  /home/git/repositories  `api_ip`(rw,sync,no_subtree_check)
 导出目录
sudo exportfs –a
 启动NFS服务
sudo service nfs-kernel-server start