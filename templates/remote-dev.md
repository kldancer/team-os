# 本机远程开发机登记（骨架）

复制到 `~/.config/team-os/remote-dev.md` 并填写；该文件只存在本机，不提交到任何仓库，不写口令、令牌或私钥。分工策略见 Team OS `workflows/remote-dev-offload.md`，这里只记本机事实和与通用策略不同的约定。

## 机器

| 项 | 值 |
| --- | --- |
| ssh 别名 | `<alias>`（免密、ControlMaster） |
| 地址 / 系统 | `<ip>` / `<os>`，`<cpu>` 核 `<mem>`，磁盘 `<size>` |
| 工作目录 | 临时上传目录 `<root>/<仓库>`（按需上传、用完即弃）；临时 `<tmp>`、产物 `<out>` |
| 已装工具 | `<go/docker/buildx/compose/make…>` |
| 已通连接 | `<Registry、GitLab、Builder…>` 及使用的身份 |
| 未通 / 待办 | `<缺的授权或身份，由谁完成>` |
| 清理 | `<定时器名与时间>`；日志 `<查看命令>` |

## 用法

```bash
<上传并执行命令>
<清理本次上传命令>
<端口转发命令>
<远端 Docker 用法>
```

## 本机约定

- `<与通用策略不同的约定，没有则删除本节>`
