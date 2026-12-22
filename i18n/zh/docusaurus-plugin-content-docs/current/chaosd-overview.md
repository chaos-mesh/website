---
title: Chaosd 组件简介
---

[Chaosd](https://github.com/chaos-mesh/chaosd) 通过命令行工具或 HTTP 服务向 Linux 主机注入故障。它使用 SQLite 保存实验和恢复数据，便于后续查询实验，以及恢复支持恢复的故障。

:::info

本文档以 **Chaosd v1.7.1** 为例介绍命令行和 HTTP 接口。使用 v1.5 或 v1.6 时，请查看各节的版本说明和[发布记录](https://github.com/chaos-mesh/chaosd/releases)。网站的版本选择器对应 Chaos Mesh 版本。通过控制器使用 Chaosd 时，升级前请检查 [PhysicalMachineChaos 的兼容性](simulate-physical-machine-chaos.md)。

:::

## 支持故障类型

命令行支持以下故障类型。运行 `chaosd attack <command> --help` 可查看可用的操作和参数。

| 命令           | 故障                                                                                |
| :------------- | :---------------------------------------------------------------------------------- |
| `process`      | 暂停或终止进程。                                                                    |
| `network`      | 延迟、丢包、损坏包、重复包、网络分区、DNS、带宽限制、端口占用、流量洪泛和网卡故障。 |
| `stress`       | CPU 和内存压力。                                                                    |
| `disk`         | 磁盘读负载、写负载和磁盘填充。                                                      |
| `host`         | 关机和重启。                                                                        |
| `jvm`          | 方法延迟、修改返回值、抛出异常、压力、垃圾回收和 Byteman 规则。                     |
| `clock`        | 目标进程的时间偏移。                                                                |
| `kafka`        | 磁盘填充、消息洪泛和 broker I/O 故障。                                              |
| `redis`        | Sentinel 故障和缓存故障。                                                           |
| `file`         | 创建、修改、删除、重命名、追加和替换文件内容。                                      |
| `http`         | 中断或延迟 HTTP 流量、设置代理和发送请求。                                          |
| `vm`           | 通过 libvirt 停止虚拟机。                                                           |
| `user-defined` | 执行自定义故障注入和恢复命令。                                                      |

在 Chaosd v1.5.0 中，主机和文件故障仅支持命令行模式。**Chaosd v1.6.0** 新增 `POST /api/attack/host` 和 `POST /api/attack/file` 接口。关机、重启示例及其恢复限制请参阅[模拟主机故障](simulate-host-console-in-physical-nodes.md)。

其他故障类型可通过 HTTP 服务的 `POST /api/attack/<kind>` 创建实验，自定义命令对应的路径使用 `user_defined`。HTTP 请求使用 JSON 配置字段，字段名称可能与命令行参数不同。

## 设置实验参数

- 从 v1.7 开始，省略 `--uid` 或 JSON 字段 `uid` 时，Chaosd 会自动生成 UUID。手动指定时，请使用未被活动实验占用的合法 UUID。空字符串和 JSON `null` 均无效。
- 使用默认值时请省略可选参数。显式传入 `0` 或 `false` 可能改变行为或导致校验失败。布尔参数应写成 `--fallocate=false`，用空格分隔时，命令行会将 `false` 视为额外的位置参数。
- 在 HTTP 请求中设置 `schedule` 时，请为每次执行指定正的 `duration`，例如 `1m30s`。例外是 `http` 的 `request` 操作，它发完 `count` 次 GET 请求后就结束。此时可选的 `duration` 必须为正值，用于指定调度器何时结束本次运行。
- 立即执行时，时长要求取决于故障类型。例如，`network down` 需要指定时长，而磁盘读写可以在处理完指定数据量后自行结束。

## 运行环境

Chaosd v1.5.0 及以上版本的预编译压缩包支持 Linux **amd64** 和 **arm64**，要求 **glibc 2.34 及以上版本**。旧压缩包保留原有要求。从源码构建时，运行要求取决于构建环境使用的库。

arm64 不支持时间偏移故障。其他运行工具取决于所选故障。例如，网络故障使用 `tc`、`ipset` 和 `iptables` 等工具，CPU 压力使用 `stress-ng`，内存压力使用 `memStress`。运行实验时需要具备目标操作所需的权限，通常为 root 或相应的 Linux capabilities。

## 下载和部署

:::info

`latest` 压缩包不再从 `main` 分支更新或发布。请使用带版本号的发布压缩包。

从 v1.6.0 升级到 v1.7 前，请先恢复正在运行的网络实验。多个实验同时生效时，Chaosd v1.7 需要额外的记录才能重新应用网络规则。

:::

1. 选择已发布的 Chaosd 版本和 Linux 主机的架构。x86-64 使用 `amd64`，AArch64 使用 `arm64`。以下示例使用 v1.7.1。

   ```bash
   export CHAOSD_VERSION=v1.7.1
   export CHAOSD_ARCH=amd64
   ```

   将 `CHAOSD_VERSION` 设置为 [Chaosd 发布说明](https://github.com/chaos-mesh/chaosd/releases)中列出的版本，并确保该版本满足所需功能的最低版本要求。

2. 下载压缩包：

   ```bash
   curl -fsSLO "https://mirrors.chaos-mesh.org/chaosd-${CHAOSD_VERSION}-linux-${CHAOSD_ARCH}.tar.gz"
   ```

3. 解压并将包含 `tools` 的整个目录移动到 `/usr/local`：

   ```bash
   tar -xzf "chaosd-${CHAOSD_VERSION}-linux-${CHAOSD_ARCH}.tar.gz"
   sudo mv "chaosd-${CHAOSD_VERSION}-linux-${CHAOSD_ARCH}" /usr/local/
   ```

4. 将目录加入 `PATH`，并检查安装的版本：

   ```bash
   export PATH="/usr/local/chaosd-${CHAOSD_VERSION}-linux-${CHAOSD_ARCH}:$PATH"
   chaosd version
   ```

请保留 `chaosd` 可执行文件旁的 `tools` 目录。Chaosd 会将这些工具加入搜索路径，并在未设置 `BYTEMAN_HOME` 时使用随包提供的 Byteman。

## 运行模式

- 命令行模式：运行 `chaosd attack <command>` 创建实验，运行 `chaosd recover <UID>` 恢复支持恢复的故障。
- 服务模式：在后台运行 Chaosd，通过 HTTP 请求创建或恢复实验。从 Chaos Mesh 连接时的 TLS 配置请参阅[运行 Chaosd Server](simulate-physical-machine-chaos.md#运行-chaosd-server)。

本地使用时，将服务绑定到回环地址：

```bash
chaosd server --host 127.0.0.1 --port 31767
```

默认绑定地址为 `0.0.0.0`。明文 HTTP 不提供身份验证。向 Chaos Mesh 暴露服务时，请使用 TLS 并校验客户端证书。

Chaosd 将 `chaosd.dat` 保存在可执行文件所在的目录中，运行有状态命令的账号需要对该目录具有写权限。恢复完成前，请保留数据库和故障创建的备份文件。移动可执行文件会改变数据库和辅助工具的位置。恢复限制和定时实验的注意事项请参阅[查找和恢复实验](chaosd-search-recover.md)。
