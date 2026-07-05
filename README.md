# 跨平台文件共享与自动化备份管理实验

## 1. 实验目标

本实验用于模拟公司内部服务器之间的文件共享、日志集中管理和自动化备份场景。

主要实现以下功能：

1. Linux 服务器之间通过 NFS 共享目录。
2. Windows 客户端通过 Samba 访问 Linux 共享目录。
3. node1、node2 的 `/var/log` 日志目录定时同步到 jumper。
4. node2 的 `/export/properties` 配置目录实时同步到 jumper。
5. node1、node2、jumper 之间配置 SSH 免密登录，方便自动化同步。

---

## 2. 实验环境规划

| 主机      | 角色                  | 示例 IP          | 说明                                           |
| ------- | ------------------- | -------------- | -------------------------------------------- |
| node1   | Linux 客户端 / 日志源服务器  | 192.168.83.137 | 挂载 node2 的共享目录，并同步自己的日志                      |
| node2   | NFS 服务端 / Samba 服务端 | 192.168.83.140 | 提供 `/export/software` 和 `/export/properties` |
| jumper  | 备份服务器               | 192.168.83.139 | 接收日志备份和配置文件同步                                |
| Windows | Samba 客户端           | 同网段            | 通过网络位置访问 Linux 共享目录                          |

> 实际 IP 以自己虚拟机中 `ip a` 查到的为准。

---

## 3. 实验整体架构

```text
node2:
  /export/software      提供安装包共享
  /export/properties    提供配置文件共享

node1:
  挂载 node2:/export/software
  挂载 node2:/export/properties
  定时同步 /var/log 到 jumper

jumper:
  /all_server_data_log/log/node1
  /all_server_data_log/log/node2
  /all_server_data_log/data

Windows:
  通过 Samba 访问 node2:/export/software
```

整体关系：

```text
node1  ----NFS---->  node2:/export/software
node1  ----NFS---->  node2:/export/properties

Windows ----Samba----> node2:/export/software

node1  ----rsync----> jumper:/all_server_data_log/log/node1
node2  ----rsync----> jumper:/all_server_data_log/log/node2
node2  ----inotify + rsync----> jumper:/all_server_data_log/data
```

---

## 4. 基础准备

### 4.1 检查网络连通性

三台服务器分别执行：

```bash
ip a
```

确认 IP 地址后互相测试：

```bash
ping 192.168.83.137
ping 192.168.83.140
ping 192.168.83.139
```

如果使用主机名，也可以配置 `/etc/hosts`：

```bash
sudo vim /etc/hosts
```

示例：

```text
192.168.83.137 node1
192.168.83.140 node2
192.168.83.139 jumper
```

---

## 5. 配置 SSH 免密登录

后续 rsync 自动同步需要免密登录。

### 5.1 node1 到 jumper 免密

在 node1 执行：

```bash
ssh-keygen
ssh-copy-id lyuqq@192.168.83.139
```

测试：

```bash
ssh lyuqq@192.168.83.139
```

退出 SSH：

```bash
exit
```

### 5.2 node2 到 jumper 免密

在 node2 执行：

```bash
ssh-keygen
ssh-copy-id lyuqq@192.168.83.139
```

测试：

```bash
ssh lyuqq@192.168.83.139
```

如果能够直接登录，不需要再次输入密码，说明免密成功。

---

# 第一部分：NFS 文件共享

## 6. node2 配置 NFS 服务端

### 6.1 安装 NFS 服务

在 node2 执行：

```bash
sudo apt update
sudo apt install -y nfs-kernel-server
```

### 6.2 创建共享目录

```bash
sudo mkdir -p /export/software
sudo mkdir -p /export/properties
```

实验环境中为了方便测试，可以先设置宽松权限：

```bash
sudo chmod 777 /export/software
sudo chmod 777 /export/properties
```

创建测试文件：

```bash
echo "hello from node2 software" | sudo tee /export/software/software.txt
echo "hello from node2 properties" | sudo tee /export/properties/app.properties
```

### 6.3 配置 NFS 共享规则

编辑 `/etc/exports`：

```bash
sudo vim /etc/exports
```

添加：

```text
/export/software 192.168.83.0/24(rw,sync,root_squash,no_subtree_check)
/export/properties 192.168.83.0/24(rw,sync,root_squash,no_subtree_check)
```

参数说明：

| 参数                   | 说明                  |
| -------------------- | ------------------- |
| `/export/software`   | 共享的安装包目录            |
| `/export/properties` | 共享的配置文件目录           |
| `192.168.83.0/24`    | 允许该网段内主机访问          |
| `rw`                 | 允许读写                |
| `sync`               | 同步写入磁盘              |
| `root_squash`        | 限制客户端 root 权限，提高安全性 |
| `no_subtree_check`   | 关闭子目录检查，减少挂载异常      |

### 6.4 重新加载 NFS 配置

```bash
sudo exportfs -ra
sudo exportfs -v
```

重启服务：

```bash
sudo systemctl restart nfs-kernel-server
sudo systemctl status nfs-kernel-server
```

---

## 7. node1 挂载 NFS 共享目录

### 7.1 安装 NFS 客户端

在 node1 执行：

```bash
sudo apt update
sudo apt install -y nfs-common
```

### 7.2 查看 node2 共享目录

```bash
showmount -e 192.168.83.140
```

正常应能看到：

```text
/export/software
/export/properties
```

### 7.3 创建本地挂载点

```bash
sudo mkdir -p /export/software
sudo mkdir -p /export/properties
```

### 7.4 正确挂载两个目录

```bash
sudo mount -t nfs 192.168.83.140:/export/software /export/software
sudo mount -t nfs 192.168.83.140:/export/properties /export/properties
```

检查：

```bash
df -h
mount | grep nfs
findmnt /export/software
findmnt /export/properties
```

正确结果应该类似：

```text
192.168.83.140:/export/software on /export/software type nfs4
192.168.83.140:/export/properties on /export/properties type nfs4
```

### 7.5 NFS 读写测试

在 node1 执行：

```bash
echo "hello from node1 software" | sudo tee /export/software/node1-software.txt
echo "hello from node1 properties" | sudo tee /export/properties/node1.properties
```

在 node2 查看：

```bash
ls -l /export/software
ls -l /export/properties
cat /export/software/node1-software.txt
cat /export/properties/node1.properties
```

如果 node2 能看到 node1 创建的文件，说明 NFS 跑通。

---

# 第二部分：Samba 跨平台共享

## 8. node2 安装 Samba

在 node2 执行：

```bash
sudo apt update
sudo apt install -y samba
```

查看版本：

```bash
smbd --version
```

---

## 9. 创建 Samba 用户

Samba 用户必须先是 Linux 本地用户。

```bash
sudo useradd -m user01
sudo passwd user01
```

添加 Samba 用户：

```bash
sudo smbpasswd -a user01
sudo smbpasswd -e user01
```

查看：

```bash
sudo pdbedit -L
```

---

## 10. 配置 Samba 共享 `/export/software`

由于题目要求 Windows 访问 `/export/software`，所以 Samba 直接共享 node2 的 `/export/software`。

设置权限：

```bash
sudo chown -R user01:user01 /export/software
sudo chmod -R 775 /export/software
```

备份配置文件：

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
```

编辑 Samba 配置：

```bash
sudo vim /etc/samba/smb.conf
```

在文件末尾添加：

```ini
[software]
    comment = Software Share
    path = /export/software
    browseable = yes
    read only = no
    writable = yes
    valid users = user01
    create mask = 0664
    directory mask = 0775
```

检查配置：

```bash
testparm
```

重启 Samba：

```bash
sudo systemctl restart smbd nmbd
sudo systemctl enable smbd nmbd
sudo systemctl status smbd
```

---

## 11. Linux 客户端测试 Samba

在 node1 安装客户端工具：

```bash
sudo apt install -y smbclient cifs-utils
```

查看共享：

```bash
smbclient -L //192.168.83.140 -U user01
```

进入共享目录：

```bash
smbclient //192.168.83.140/software -U user01
```

进入后可以执行：

```text
ls
put 文件名
get 文件名
exit
```

---

## 12. Windows 访问 Samba

在 Windows 文件资源管理器地址栏输入：

```text
\\192.168.83.140\software
```

输入 Samba 用户：

```text
用户名：user01
密码：设置的 Samba 密码
```

如果能打开目录，并且能新建或上传文件，说明 Samba 跨平台共享成功。

---

# 第三部分：rsync 日志定时备份

## 13. jumper 创建备份目录

在 jumper 执行：

```bash
sudo mkdir -p /all_server_data_log/log/node1
sudo mkdir -p /all_server_data_log/log/node2
sudo mkdir -p /all_server_data_log/data
```

授权给当前用户：

```bash
sudo chown -R lyuqq:lyuqq /all_server_data_log
```

查看：

```bash
ls -l /all_server_data_log
```

---

## 14. node1 同步 `/var/log` 到 jumper

在 node1 创建脚本目录：

```bash
mkdir -p ~/scripts
```

创建脚本：

```bash
vim ~/scripts/backup_log_to_jumper.sh
```

写入：

```bash
#!/bin/bash

rsync -avz --delete \
  --exclude='private/' \
  --exclude='btmp*' \
  --exclude='vmware-*.log' \
  --exclude='installer/' \
  /var/log/ lyuqq@192.168.83.139:/all_server_data_log/log/node1/
```

授权：

```bash
chmod +x ~/scripts/backup_log_to_jumper.sh
```

手动测试：

```bash
~/scripts/backup_log_to_jumper.sh
```

在 jumper 查看：

```bash
ls -l /all_server_data_log/log/node1
```

---

## 15. node2 同步 `/var/log` 到 jumper

在 node2 创建脚本：

```bash
mkdir -p ~/scripts
vim ~/scripts/backup_log_to_jumper.sh
```

写入：

```bash
#!/bin/bash

rsync -avz --delete \
  --exclude='private/' \
  --exclude='btmp*' \
  --exclude='vmware-*.log' \
  --exclude='installer/' \
  /var/log/ lyuqq@192.168.83.139:/all_server_data_log/log/node2/
```

授权并测试：

```bash
chmod +x ~/scripts/backup_log_to_jumper.sh
~/scripts/backup_log_to_jumper.sh
```

在 jumper 查看：

```bash
ls -l /all_server_data_log/log/node2
```

---

## 16. 配置每天凌晨 2 点定时同步

在 node1 和 node2 分别执行：

```bash
crontab -e
```

添加：

```text
0 2 * * * /home/lyuqq/scripts/backup_log_to_jumper.sh >> /home/lyuqq/scripts/backup_log_to_jumper.log 2>&1
```

查看定时任务：

```bash
crontab -l
```

说明：

```text
0 2 * * *
```

表示每天凌晨 2 点执行一次。

---

# 第四部分：inotify + rsync 实时同步配置文件

## 17. 实时同步目标

要求：

```text
实时同步 node2:/export/properties
到 jumper:/all_server_data_log/data
```

注意：

```text
实时同步脚本应该放在 node2 上运行。
因为 /export/properties 的真实目录在 node2。
jumper 只是备份服务器，只负责接收同步结果。
```

---

## 18. node2 安装 inotify 工具

在 node2 执行：

```bash
sudo apt update
sudo apt install -y inotify-tools rsync
```

确认命令可用：

```bash
inotifywait --help
```

---

## 19. node2 创建实时同步脚本

在 node2 执行：

```bash
mkdir -p ~/scripts
vim ~/scripts/sync_properties_realtime.sh
```

写入：

```bash
#!/bin/bash

WATCH_DIR="/export/properties"
DEST="lyuqq@192.168.83.139:/all_server_data_log/data/"

inotifywait -mrq -e modify,create,delete,move "$WATCH_DIR" | while read path action file
do
    echo "$(date '+%F %T') $action $path$file"
    rsync -avz --delete "$WATCH_DIR/" "$DEST"
done
```

授权：

```bash
chmod +x ~/scripts/sync_properties_realtime.sh
```

---

## 20. 手动测试实时同步

先手动测试 rsync：

```bash
rsync -avz --delete /export/properties/ lyuqq@192.168.83.139:/all_server_data_log/data/
```

在 jumper 查看：

```bash
ls -l /all_server_data_log/data
```

然后在 node2 运行实时监听脚本：

```bash
~/scripts/sync_properties_realtime.sh
```

该命令运行后不会立即退出，这是正常现象。它会一直监听 `/export/properties` 的变化。

另开一个 node2 终端，执行：

```bash
echo "test=$(date)" >> /export/properties/app.properties
```

回到 jumper 查看：

```bash
ls -l /all_server_data_log/data
cat /all_server_data_log/data/app.properties
```

如果 jumper 中出现最新内容，说明实时同步成功。

---

## 21. 后台运行实时同步脚本

如果不想让脚本一直占用当前终端，可以使用：

```bash
nohup ~/scripts/sync_properties_realtime.sh > ~/scripts/sync_properties_realtime.log 2>&1 &
```

查看进程：

```bash
ps aux | grep sync_properties_realtime
```

查看日志：

```bash
tail -f ~/scripts/sync_properties_realtime.log
```

停止脚本：

```bash
pkill -f sync_properties_realtime.sh
```

---

# 第五部分：实验验证

## 22. 验证 NFS

在 node1 执行：

```bash
echo "nfs test from node1" | sudo tee /export/software/nfs-test.txt
```

在 node2 查看：

```bash
cat /export/software/nfs-test.txt
```

如果 node2 能看到文件，说明 NFS 正常。

---

## 23. 验证 Samba

Windows 访问：

```text
\\192.168.83.140\software
```

上传一个测试文件。

在 node2 查看：

```bash
ls -l /export/software
```

如果 node2 能看到 Windows 上传的文件，说明 Samba 正常。

---

## 24. 验证日志备份

在 node1 执行：

```bash
~/scripts/backup_log_to_jumper.sh
```

在 jumper 查看：

```bash
ls -l /all_server_data_log/log/node1
```

在 node2 执行：

```bash
~/scripts/backup_log_to_jumper.sh
```

在 jumper 查看：

```bash
ls -l /all_server_data_log/log/node2
```

---

## 25. 验证实时同步

在 node2 执行：

```bash
echo "realtime test $(date)" >> /export/properties/app.properties
```

在 jumper 查看：

```bash
cat /all_server_data_log/data/app.properties
```

如果内容同步过来，说明 inotify + rsync 正常。

---

# 第六部分：本次实验遇到的问题与解决方法

## 26. NFS 挂载时报错 access denied

### 问题现象

node1 挂载 NFS 时出现：

```text
mount.nfs: access denied by server while mounting 192.168.83.139:/export/software
```

### 原因分析

服务端 `/etc/exports` 中允许访问的网段和客户端实际 IP 不匹配。

例如服务端写的是：

```text
192.168.88.0/24
```

但实际虚拟机 IP 是：

```text
192.168.83.x
```

所以服务端拒绝客户端挂载。

### 解决方法

在 NFS 服务端修改 `/etc/exports`：

```bash
sudo vim /etc/exports
```

改成实际网段：

```text
/export/software 192.168.83.0/24(rw,sync,root_squash,no_subtree_check)
```

重新加载：

```bash
sudo exportfs -ra
sudo exportfs -v
sudo systemctl restart nfs-kernel-server
```

---

## 27. DHCP 开启后两台虚拟机 IP 相同

### 问题现象

两台虚拟机都开启 DHCP，但获得了相同 IP，反复执行：

```bash
sudo netplan apply
```

也没有解决。

### 可能原因

1. 虚拟机是克隆出来的，`machine-id` 相同。
2. 两台虚拟机 MAC 地址相同。
3. DHCP 租约缓存没有刷新。
4. VMware 网络模式混乱。

### 排查命令

查看 machine-id：

```bash
cat /etc/machine-id
```

查看 MAC 地址：

```bash
ip link | grep ether
```

### 解决方法

如果 `machine-id` 相同，可以在其中一台执行：

```bash
sudo rm -f /etc/machine-id
sudo rm -f /var/lib/dbus/machine-id
sudo systemd-machine-id-setup
sudo reboot
```

如果 MAC 地址相同，需要在 VMware 中重新生成 MAC：

```text
虚拟机设置
→ 网络适配器
→ 高级
→ MAC 地址
→ 生成
```

做 NFS、Samba、rsync 这种实验时，更推荐使用静态 IP，避免 IP 变化导致配置失效。

---

## 28. ssh-copy-id 命令写反

### 问题现象

执行：

```bash
ssh-copy-id 192.168.83.139@jumper
```

报错：

```text
Could not resolve hostname jumper
```

### 原因分析

`ssh-copy-id` 的正确格式是：

```bash
ssh-copy-id 用户名@服务器IP
```

错误命令：

```bash
ssh-copy-id 192.168.83.139@jumper
```

会被系统理解为：

```text
用户名：192.168.83.139
主机名：jumper
```

所以会解析失败。

### 解决方法

正确执行：

```bash
ssh-copy-id lyuqq@192.168.83.139
```

测试：

```bash
ssh lyuqq@192.168.83.139
```

---

## 29. 不知道怎么退出 SSH

### 解决方法

在 SSH 会话中执行：

```bash
exit
```

或者按：

```text
Ctrl + D
```

可以通过命令行提示符判断当前在哪台机器：

```text
lyuqq@jumper:~$
```

表示在 jumper。

```text
lyuqq@node1:~$
```

表示已经回到 node1。

---

## 30. NFS 目录挂错

### 问题现象

执行：

```bash
mount | grep nfs
```

发现结果类似：

```text
192.168.83.140:/export/software on /export/properties type nfs4
```

### 原因分析

把服务端的 `/export/software` 错误挂载到了本地 `/export/properties`。

错误挂载类似：

```bash
sudo mount -t nfs 192.168.83.140:/export/software /export/properties
```

### 解决方法

先卸载错误挂载：

```bash
sudo umount /export/properties
```

如果提示 busy，先退出目录：

```bash
cd ~
sudo umount /export/properties
```

重新正确挂载：

```bash
sudo mount -t nfs 192.168.83.140:/export/properties /export/properties
```

正确结果应为：

```text
192.168.83.140:/export/software on /export/software type nfs4
192.168.83.140:/export/properties on /export/properties type nfs4
```

---

## 31. rsync 同步 `/var/log` 出现 code 23

### 问题现象

执行 rsync 后出现：

```text
rsync error: some files/attrs were not transferred (see previous errors) (code 23)
```

并且前面有大量：

```text
Permission denied (13)
```

例如：

```text
/var/log/private
/var/log/btmp
/var/log/vmware-network-1.log
/var/log/installer/...
```

### 原因分析

当前普通用户 `lyuqq` 没有权限读取 `/var/log` 中的部分系统日志文件。

所以 rsync 不是完全失败，而是：

```text
能读的文件同步成功了
不能读的文件跳过了
最终返回 code 23
```

### 解决方法

实验环境下可以先排除这些无权限文件：

```bash
rsync -avz --delete \
  --exclude='private/' \
  --exclude='btmp*' \
  --exclude='vmware-*.log' \
  --exclude='installer/' \
  /var/log/ lyuqq@192.168.83.139:/all_server_data_log/log/node1/
```

脚本中也使用该写法，避免 code 23 影响实验主流程。

---

## 32. 实时同步脚本运行后没有返回结果

### 问题现象

执行：

```bash
~/scripts/sync_properties_realtime.sh
```

后终端一直没有返回，也没有输出。

### 原因分析

这是正常现象。

脚本中使用的是：

```bash
inotifywait -mrq
```

它会一直监听 `/export/properties`。只有目录中发生文件创建、修改、删除、移动时，才会输出信息并触发 rsync。

### 测试方法

保持脚本运行，另开一个 node2 终端执行：

```bash
echo "test=$(date)" >> /export/properties/app.properties
```

如果脚本窗口出现输出，并且 jumper 中文件更新，说明实时同步成功。

---

## 33. 把 `cat /all_server_data_log/data/app.properties` 理解成安装命令

### 问题现象

以为 jumper 没有安装：

```bash
cat /all_server_data_log/data/app.properties
```

### 原因分析

`cat` 是 Linux 中查看文件内容的命令，不是软件包名称。

这条命令的意思是：

```text
用 cat 查看 /all_server_data_log/data/app.properties 这个文件的内容
```

如果报错，通常不是没有安装 cat，而是：

1. 文件不存在。
2. 目录不存在。
3. 实时同步还没有成功。
4. rsync 目标路径写错。

### 排查方法

在 jumper 上执行：

```bash
which cat
ls -ld /all_server_data_log
ls -ld /all_server_data_log/data
ls -l /all_server_data_log/data
```

如果目录不存在，创建：

```bash
sudo mkdir -p /all_server_data_log/data
sudo chown -R lyuqq:lyuqq /all_server_data_log
```

---

## 34. 实时同步脚本到底应该放在哪里

### 问题

不确定以下脚本应该放在 node1、node2 还是 jumper：

```bash
#!/bin/bash

WATCH_DIR="/export/properties"
DEST="lyuqq@192.168.83.139:/all_server_data_log/data/"

inotifywait -mrq -e modify,create,delete,move "$WATCH_DIR" | while read path action file
do
    echo "$(date '+%F %T') $action $path$file"
    rsync -avz --delete "$WATCH_DIR/" "$DEST"
done
```

### 结论

该脚本应该放在 node2 上运行。

原因：

```text
/export/properties 的真实目录在 node2
node1 只是通过 NFS 挂载使用它
jumper 只是备份服务器，负责接收数据
```

所以：

| 主机     | 是否放实时同步脚本 | 原因                            |
| ------ | --------- | ----------------------------- |
| node1  | 不放        | 它只是客户端                        |
| node2  | 放         | 它是 `/export/properties` 的真实源头 |
| jumper | 不放        | 它只是备份接收端                      |

---

# 第七部分：实验总结

本实验完成了一个较完整的 Linux 运维综合练习。

实现内容包括：

1. 使用 NFS 完成 Linux 服务器之间的目录共享。
2. 使用 Samba 完成 Windows 与 Linux 的跨平台文件共享。
3. 使用 SSH 免密登录为自动化同步打基础。
4. 使用 rsync 将 node1、node2 的日志备份到 jumper。
5. 使用 crontab 实现每日凌晨 2 点定时备份。
6. 使用 inotify + rsync 实现配置目录实时同步。
7. 排查了 NFS 权限、挂载路径、SSH 命令格式、rsync 权限、inotify 监听机制等常见问题。

这个实验本质上模拟的是企业中常见的：

```text
文件共享
跨平台访问
日志集中管理
自动化备份
实时同步
基础故障排查
```
