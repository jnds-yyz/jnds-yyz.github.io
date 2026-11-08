---
title: "Bash 脚本入门：从变量到定时任务"
date: 2026-10-08T20:10:00+08:00
draft: false
tags: ["Bash", "脚本", "cron"]
categories: ["Shell 编程"]
summary: "用一个「日志备份 + 过期清理」的脚本，把变量、判断、循环、函数、参数处理和 crontab 串起来。"
---

## 一、脚本的第一行

```bash
#!/usr/bin/env bash
set -euo pipefail
```

`set -euo pipefail` 是我现在每个脚本必写的三件套：

- `-e`：任何命令失败立即退出，避免「错着往下跑」；
- `-u`：引用未定义变量报错，避免 `rm -rf /$undefined` 这种灾难；
- `-o pipefail`：管道中任意一段失败都算失败（默认只看最后一段）。

## 二、变量与参数

```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_DIR="${1:-/var/log/myapp}"     # 第一个参数，缺省值
KEEP_DAYS="${2:-7}"
STAMP="$(date +%Y%m%d-%H%M%S)"
echo "备份目录: ${LOG_DIR}，保留 ${KEEP_DAYS} 天"
```

注意 `$(...)` 优于反引号，`"${VAR}"` 的引号不能省——路径里有空格时，不加引号是另一个经典事故。

## 三、条件与循环

```bash
if [[ ! -d "${LOG_DIR}" ]]; then
  echo "目录不存在: ${LOG_DIR}" >&2
  exit 1
fi

for f in "${LOG_DIR}"/*.log; do
  [[ -e "$f" ]] || continue          # 没有匹配文件时 for 会拿到字面量
  gzip -9 "$f"
done

count=0
while IFS= read -r line; do
  ((count++))
done < access.log
echo "共 ${count} 行"
```

`[[ ]]` 是 bash 内置的，比 `[ ]` 更安全（不会做单词分割和通配展开），字符串比较用 `==`，数值比较用 `-eq/-lt`。

## 四、函数与返回值

```bash
backup() {
  local src="$1" dst="$2"
  mkdir -p "${dst}"
  tar -czf "${dst}/app-${STAMP}.tar.gz" -C "${src}" .
  echo "已生成 ${dst}/app-${STAMP}.tar.gz"
}

backup "/opt/app" "/backup/app"
```

函数里的 `local` 很重要，否则变量会污染全局；函数「返回」的是退出码，要返回字符串就用 `echo` 配合 `$(...)`。

## 五、接上 crontab

```bash
chmod +x /usr/local/bin/backup.sh
crontab -e
# 每天凌晨 3 点执行，日志追加到 /var/log/backup.log
0 3 * * * /usr/local/bin/backup.sh /opt/app /backup/app >> /var/log/backup.log 2>&1
```

验证是否生效：

```bash
crontab -l
grep CRON /var/log/syslog | tail -5
```

## 六、一个完整的清理逻辑

```bash
find "/backup/app" -name "app-*.tar.gz" -mtime "+${KEEP_DAYS}" -print -delete
```

`-print -delete` 放在一起，删除前会先把文件名打出来，跑完能对着日志核对删了什么——比先 `-exec rm {}` 一条条执行安心。

> 心得：脚本写到最后，**防御性**比功能更重要。能用 `set -euo pipefail` 拦住的问题，就不要留到线上。
