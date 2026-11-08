---
title: "Linux 常用命令与文件系统速查"
date: 2026-09-20T19:30:00+08:00
draft: false
tags: ["命令行", "文件系统", "权限"]
categories: ["Linux 基础"]
summary: "把课上零散的命令按「看、找、改、管」四类整理成一张表，配上几个真实用过的组合命令。"
---

## 一、先看清楚：查看类命令

刚接触 Linux 时最容易犯的错是「不知道自己在哪」就开始敲命令。所以前三条永远是 `pwd`、`ls -al` 和 `df -h`。

| 命令 | 作用 | 我常用的写法 |
| --- | --- | --- |
| `pwd` | 显示当前路径 | `pwd` |
| `ls` | 列出目录 | `ls -alh`（含隐藏文件、人类可读大小） |
| `cd` | 切换目录 | `cd -` 回到上一个目录 |
| `cat` | 查看小文件 | `cat -n /etc/hosts` |
| `less` | 分页查看大文件 | `less +F /var/log/syslog` |
| `df` | 磁盘使用 | `df -h` |
| `du` | 目录占用 | `du -sh *` |

`less +F` 其实就等于一个只读版的 `tail -f`，排查日志时比反复 `cat` 舒服得多。

## 二、找东西：find 与 grep 的分工

- `find` 按**文件属性**找：名字、大小、时间、权限；
- `grep` 按**文件内容**找。

```bash
# 找出 /var/log 下 7 天内修改过、大于 10M 的 .log 文件
find /var/log -name "*.log" -mtime -7 -size +10M -exec ls -lh {} \;

# 在源码里找所有调用了 malloc 的行，并显示行号
grep -rn "malloc" ./src --include="*.c"

# 统计访问日志里出现次数最多的 10 个 IP
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10
```

最后那条管道是我这学期用得最多的：`awk` 取列 → `sort` 排序 → `uniq -c` 计数 → `sort -rn` 按数值倒序 → `head` 取前十。**管道不是语法糖，而是把大问题拆成小问题的思维方式。**

## 三、改：重定向与权限

```bash
echo "127.0.0.1  myapp.local" | sudo tee -a /etc/hosts   # 追加需要 sudo 时用 tee
chmod 644 notes.md      # rw-r--r--
chmod 755 deploy.sh     # rwxr-xr-x
chown -R www-data:www-data /var/www/html
```

`>` 会清空目标文件，`>>` 才是追加；用 `sudo echo ... > file` 之所以失败，是因为重定向由**当前 shell**执行而不是 `sudo`——这也是我踩过的第一个坑。

## 四、文件系统层次

```
/       根
├── etc   配置文件
├── var   可变数据（日志、数据库）
├── home  普通用户家目录
├── usr   程序与库
├── tmp   临时文件
└── opt   第三方软件
```

硬盘、分区和挂载点可以用 `lsblk -f` 一眼看完，比 `fdisk -l` 直观：

```bash
lsblk -f
mount | column -t
```

## 五、软链接与硬链接

```bash
ln -s /opt/app/v1.2/bin/app /usr/local/bin/app   # 软链接，跨分区可用
ln data.txt data-hardlink                        # 硬链接，同一 inode
```

判断依据很简单：`ls -li` 看 inode 号，软链接的 inode 和源文件不同，硬链接相同；删掉源文件后软链接变红（断链），硬链接仍然可读。

> 小结：命令本身不难，难的是**知道在什么场景下把哪几条串起来**。这也是我这门课最大的收获。
