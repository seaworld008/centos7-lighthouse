# 附录 · 旧版 Windows Server 跳板机迁移

本附录沿用本仓库的升级方法。先采集基线并验证备份和恢复入口，变更后按真实业务回归，验收通过后下线旧机。Windows 案例采用平行迁移。实测环境及遗留项见[脱敏实战报告](../field-reports/2026-12-03-huawei-windows-jumphost.md)。

## 1. 选定目标和停机边界

- 核对 Windows Server 生命周期、镜像目录、标准版授权及云区域库存。样本从 Windows Server 2012 R2 迁至 Windows Server 2022 Standard。2025 Standard 可作为新项目的候选，需要确认镜像、驱动、授权和业务兼容性。若考虑原地升级，按微软支持矩阵检查源版本、目标版本和云厂商限制。[Microsoft 升级路径](https://learn.microsoft.com/en-us/windows-server/get-started/install-upgrade-migrate) · [Windows Server 2022 生命周期](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2022)
- 先建新机，用临时地址验证 Windows Update、业务和远程管理。记录原规格、系统盘和数据盘类型、带宽、计费方式、两台网卡和安全组的绑定。把退订和切换列为独立验收点。
- 提前验证云控制台的恢复入口和操作者的 MFA。私网 IP 切换涉及生产中断，先确认窗口，并记录公网和私网地址的切换顺序。

## 2. 建立基线与可恢复备份

| 项目 | 至少留存的证据 |
|---|---|
| 整机和云盘 | 核对整机备份包含系统盘与每块数据盘、各副本状态可用。按条件在隔离实例试恢复。验证退订源实例或云盘后备份仍可读取。 |
| 文件和应用 | 逐项记录业务目录、脚本、证书及私钥、桌面、数据库客户端、监控配置、任务 XML、服务参数、环境变量名及 Python 依赖清单。比较文件数量和关键文件 SHA-256。 |
| 用户配置 | 在实际使用账户下盘点浏览器各 Profile、SSH 客户端会话及已信任主机密钥、数据库工作区、按数据库驱动分开的注册表分支。记录数量和恢复依赖。 |
| 业务和网络 | 从真实调用方测试 RDP、构建 Webhook、源码读取、打包、产物上传、备份、监控及常用书签。记录 DNS、目标端口、源地址、TCP、HTTP 及实际业务结果。 |

将原始凭据、私钥、注册表导出、浏览器数据和内部地址留在授权的备份位置。公共报告仅记录脱敏结论与验证数量。

## 3. 恢复客户端和无人值守服务

- **浏览器与 SSH 客户端**。书签文件、会话和快捷方式分别验证。浏览器保存的密码可能受用户、机器或应用加密约束，走受支持的同步或导入，再由用户验收。使用厂商可信安装包，校验签名和哈希。快捷方式应指向已存在的可执行文件，SSH 应核对已信任的主机密钥。
- **数据库客户端**。DBeaver 换版本或版本类型前备份工作区及加密凭据存储，验证连接数量、所需驱动和一次真实连接。Navicat 优先使用厂商支持的连接导出。若旧机仅有注册表，需按数据库引擎盘点并分别迁移连接分支，按新版本验证条目和实际登录。任务的执行程序、配置目录和备份文件路径另外核对。[Navicat 连接迁移说明](https://help.navicat.com/hc/en-us/articles/218281627-How-to-get-the-connection-information-when-migrating-Navicat-to-new-computer)
- **构建与备份服务**。每个工作负载用独立的 Windows 服务或开机计划任务。设置服务账户、工作目录、绝对路径、日志轮转、失败恢复和启动条件。仅按服务名重启所需服务。开机计划任务用实际运行身份验证共享目录和凭据访问能力。日程按业务决定启停。
- **运行时兼容**。固定刚通过实际构建的 Node.js、Yarn 和 Python 依赖。用服务账户读取真实源码，执行完整构建并校验对象存储的产物。保留旧运行时有兼容成本，单独记录升级和复测计划。构建凭据按项目和所需权限发放，放入受保护的凭据存储。
- **系统加固**。应用可用更新并复扫。按业务核对 SMBv1、RDP NLA、监听服务和 Windows 防火墙。确认管理端口的真实来源及远程恢复路径。

## 4. 核对双向访问再切换 IP

1. 在旧机和新机用相同目标执行 DNS、TCP、应用层检查。按内网源地址、公网出口、目标服务入站白名单、Windows 防火墙以及云安全组的方向定位差异。
2. 检查目标安全组是否依赖来源属于同一安全组，或仅信任旧机私网地址。新机出方向允许访问时，目标服务器仍可能因入方向规则拒绝连接。复用旧安全组前，核查规则范围和其他关联实例，经业务方确认后调整。保留必要的主机防火墙限制。[华为云安全组概述](https://support.huaweicloud.com/usermanual-ecs/zh-cn_topic_0140323157.html)
3. 单独测试公网出口白名单和私网地址依赖。公网 EIP 已切换时，私网源地址可能仍是临时地址。检查主网卡的 DHCP、IPv6、虚拟 IP、DNAT 和负载均衡后端等约束。按约定停止旧机并腾出原私网 IP，停止新机后把该地址迁到新网卡，再启动并核实 EIP 绑定和实际地址。保留能够回切的地址与控制台入口。[华为云修改私网 IP](https://support.huaweicloud.com/intl/en-us/usermanual-ecs/ecs_03_0505.html)
4. 按旧机基线回归。记录每个入口是迁移后新增故障还是新旧机均可复现，凭对照结果调整规则和排障优先级。

## 5. 重启验收、退订和回滚

- 在无人登录 RDP 的情况下重启。通过受控远程管理检查最近启动时间、服务账户的服务状态和端口监听，从调用方测公网和私网管理入口、健康接口，跑一次实际构建和产物校验。每个需要无人值守的任务分别确认账户、触发器和运行记录。
- 在防护平台分别记录 Agent 状态、漏洞数量、扫描时间及具体覆盖项。基础版面板、Windows Update 待安装项目、应用漏洞和配置基线应分别记录。未覆盖的项目和遗留漏洞列入验收记录。
- 验收后，按资源 ID 核对旧 ECS、数据盘、临时 EIP 和迁移专用安全组的退订或释放状态。保护生产资源和用于回滚的备份。根据计费方式区分按需释放和包年包月退订，并回查资源列表与订单状态。
- **回滚**。旧机仍在时，先冻结写入并保存切换后增量，再恢复旧机网络和服务。旧机已退订时，从保留的备份在隔离地址恢复系统盘和数据盘，验证应用、账户和加密数据，按批准窗口回补增量与切换地址。

### 只读验收命令示例

以下占位值需替换为现场的服务名和测试地址。连通性还需从获准的真实调用方复测。

~~~powershell
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime
Get-Service -Name 'BuildService', 'BackupApi', 'TermService'
Get-NetTCPConnection -State Listen -LocalPort 3389, 8089, 8091 |
    Select-Object LocalAddress, LocalPort, OwningProcess
Get-ScheduledTask -TaskName 'DatabaseBackup' | Select-Object TaskName, State
Get-ScheduledTaskInfo -TaskName 'DatabaseBackup'
Test-NetConnection -ComputerName 'git.example.com' -Port 443
(Invoke-WebRequest -UseBasicParsing -Uri 'http://127.0.0.1:8091/health').StatusCode
~~~
