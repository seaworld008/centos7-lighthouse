---
date: 2026-12-03
cloud: huawei
profile: "Windows 跳板机 + Electron 构建 + 数据库客户端"
source_version: Windows Server 2012 R2 Standard
target_version: Windows Server 2022 Standard
result: partial
duration_hours: unknown
skill_version: unknown
operator: agent+human
---

# 华为云 Windows Server 2012 R2 跳板机平行迁移

业务迁移和旧实例退订已完成。HSS 漏洞清零和完整扫描覆盖仍待验收。复用步骤见 [Windows Server 迁移附录](../appendices/windows-server-migration.md)。

## 1. 机器画像

- 单机兼任远程管理跳板机、Electron 构建机、数据库备份入口和监控采集端。系统盘与数据盘独立。
- 原业务使用公网 EIP 和私网固定地址。旧机存在系统版本过期、SMBv1 启用、RDP 未启用 NLA、共享安全组过宽和后台脚本依赖交互式会话等问题。

## 2. 与业务方确认的决定

- 平行新建 Windows Server 2022 Standard。先备份整机与两块磁盘，并对关键文件、客户端配置、任务 XML 和注册表做独立备份。
- 先迁公网 EIP，再在批准的窗口迁私网 IP。验证后退订旧机及其数据盘，保留整机 CBR 回滚点。
- 构建保留 Node.js 16.20.2 和 Yarn 1.22.22。数据库备份的每日触发停用。HSS 保留基础版。

## 3. 执行顺序

| 阶段 | 证据 |
|---|---|
| 备份及恢复 | CBR 整机和两个磁盘副本均可用。关键文件及应用迁移副本有 SHA-256 对比记录。 |
| 新机演练 | Windows Update 复扫无待安装更新。两个 Python 服务由 WinSW 分开托管，经无人登录的重启验收。 |
| 公网切换 | 按原 EIP 出网后 GitLab TCP 443 恢复。旧构建凭据返回 401。改用项目级只读凭据，真实 Electron 构建和对象存储上传完成。 |
| 私网切换 | 新机取得原私网地址并保留公网 EIP。RDP、构建健康接口和两个内网 Nacos 入口复测通过。 |
| 清理 | 核对旧实例、临时 EIP 和两组迁移安全组已离开资源列表。业务方确认了独立旧数据盘退订。 |

## 4. 遇到的问题

### 4.1 安全组成员关系影响同网段访问

- **现象**。新机安全组出方向已放行，目标内网服务一个端口返回 200，另一个端口仅旧机可达。另有两个旧书签在两台机器都超时。
- **原因与处理**。目标入站规则依赖旧机的共享安全组成员关系。按业务方确认恢复两组原绑定，撤除迁移期间的专用组后，两个内网入口均返回 200。两个原有超时照实保留。
- **状态**。promoted → [附录第 4 节](../appendices/windows-server-migration.md#4-核对双向访问再切换-ip)。

### 4.2 应用程序、快捷方式和连接配置各有依赖

- SecureCRT 的快捷方式最初指向缺失的程序。迁来的 21 个会话文件可盘点，桌面启动由业务方随后手动修复。公开步骤采用经签名校验的厂商安装包。
- DBeaver Community 继承了 7 条连接，卸载 Ultimate 后工作区连接文件哈希一致。Navicat 的连接分布在多个引擎注册表分支，补迁 18 条后业务方确认连接正常。
- **状态**。promoted → [附录第 3 节](../appendices/windows-server-migration.md#3-恢复客户端和无人值守服务)。

### 4.3 两个 Python 程序需要独立恢复

- 原重启脚本按进程名结束 Python，可能波及另一个程序。拆成两个 WinSW 服务后按服务名重启构建服务。构建接口恢复 200 时，另一个服务 PID 保持一致。
- **状态**。promoted → [附录第 3 节](../appendices/windows-server-migration.md#3-恢复客户端和无人值守服务)。

## 5. 结果对比

| 检查项 | 迁移前 | 迁移后 |
|---|---|---|
| Windows 系统与远程管理 | 2012 R2，SMBv1 开启、RDP NLA 关闭 | 2022 Standard，SMBv1 禁用、RDP NLA 启用，原公网和私网 RDP 端口可达 |
| 无人值守运行 | 核心脚本缺少开机启动 | 重启后 6 项核心服务运行，构建健康接口 200，备份 API 正常监听 |
| 构建实测 | 新机临时出口访问源码超时 | 原公网出口可用，实际构建和产物上传通过 |
| 客户端资产 | 原用户配置 | 11 项 Chrome 书签文件哈希一致，SSH 会话与数据库连接按应用核查 |

## 6. 工具与验证范围

- 本案通过 Windows 与云控制台的原生操作完成。附录中的命令为脱敏只读示例。

## 7. 遗留事项

- 最终 HSS 基础版面板记录 9 项漏洞。应用漏洞与基线的完整扫描未覆盖。
- Chrome 保存密码的实际恢复、Navicat 无人值守手动备份和旧运行时更新需要单独验收。每日定时备份按业务方决定保持停用。
