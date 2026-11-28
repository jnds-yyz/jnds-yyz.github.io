---
title: "用户、权限与进程管理笔记"
date: 2026-10-20T21:00:00+08:00
draft: false
tags: ["用户管理", "权限", "进程", "systemd"]
categories: ["系统管理"]
summary: "平时作业里用户管理和进程管理那几道题，我重新动手做了一遍：建组、设目录权限、限制 SSH 登录、用 systemd 托管服务，顺手记下三处踩过的坑。"
---

## 一、这次想弄明白的三个问题

1. 创建一个开发组 `devteam` 与两个用户，要求他们能共享 `/srv/dev` 目录但不能互相删除对方文件；
2. 新建一个普通用户 `ops`，只允许它通过 SSH 登录做运维；
3. 把一段 Python 程序做成 systemd 服务，实现开机自启与崩溃重启。

## 二、用户与用户组

```bash
sudo groupadd devteam
sudo useradd -m -s /bin/bash -G devteam alice
sudo useradd -m -s /bin/bash -G devteam bob
sudo passwd alice
id alice
```

`-m` 创建家目录，`-s` 指定 shell。**不加 `-m` 时用户能建出来但没有家目录**，登录后会停在 `/`，这是第一个坑。

共享目录用 **SGID + 粘滞位** 组合：

```bash
sudo mkdir -p /srv/dev
sudo chown root:devteam /srv/dev
sudo chmod 2775 /srv/dev     # 2 = SGID，新建文件自动继承 devteam 组
sudo chmod +t /srv/dev       # t = 粘滞位，只能删自己的文件
ls -ld /srv/dev              # drwxrwsr-t
```

## 三、权限的数字含义

| 数字 | 权限 | 对目录的含义 |
| --- | --- | --- |
| 4 | r | 可以列出内容（`ls`） |
| 2 | w | 可以新建/删除条目 |
| 1 | x | 可以进入（`cd`） |

最容易误解的是：**目录的 `w` 才是「删除文件」的权限**，文件自身的 `w` 只决定能否改内容。所以「只读目录里的文件删不掉」不是 bug。

## 四、SSH 限制登录

```bash
sudo useradd -m -s /bin/bash ops
sudo mkdir -p /home/ops/.ssh && sudo chmod 700 /home/ops/.ssh
# 客户端生成密钥后把公钥追加进去
sudo chmod 600 /home/ops/.ssh/authorized_keys
sudo chown -R ops:ops /home/ops/.ssh
```

然后编辑 `/etc/ssh/sshd_config`：

```
AllowUsers ops
PasswordAuthentication no
```

```bash
sudo sshd -t && sudo systemctl restart ssh
```

`sshd -t` 先校验语法再重启，能避免把自己锁在门外。**改 SSH 配置前务必保留一个已登录会话**，这是第二个坑。

## 五、systemd 托管服务

`/etc/systemd/system/demo.service`：

```ini
[Unit]
Description=Demo Python Service
After=network.target

[Service]
Type=simple
User=ops
WorkingDirectory=/opt/demo
ExecStart=/usr/bin/python3 /opt/demo/main.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now demo
systemctl status demo --no-pager
journalctl -u demo -f
```

`daemon-reload` 忘了执行是第三个坑：改了 unit 文件但 `status` 还是旧行为，一度以为配置写错了。

## 六、进程排查常用组合

```bash
ps aux --sort=-%cpu | head
top -o %MEM
pgrep -af python
ss -tlnp | grep 8000
kill -TERM <pid>    # 先礼后兵，-9 留给真的不响应时
```

## 七、小结

权限模型的核心是「**主体（用户/组）× 客体（文件/目录）× 操作（rwx）**」三者的组合；systemd 则把「进程怎么活」标准化成了 unit 文件。把这两件事想清楚，后面的服务部署就顺了。
