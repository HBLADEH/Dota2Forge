# Dota2UID a18 修复 GsCore 登录

Status: done

## 目标
修复 Dota2UID a17 随包导入影响 GsCore 登录的问题，提交源码并交付 Dota2UID a18。

## 非目标
GsCore 宿主源码、生产部署、AstrBot 发行和商店索引均由各自流程管理。

## 验收
- [x] Dota2UID 初始化后，宿主原有路径钩子与无关模块的导入和字节码行为保持一致。
- [x] 随包模块继续从校验过的代际源码加载，升级和回退均移除旧版 Dota2UID 路径钩子。
- [x] 统一离线检查、打包和隔离导入通过，预发行标签与附件通过校验。

## 影响模块与决策
[随包引导器](../../../scripts/gscore_bundled_runtime.py)、[加载契约](../../../docs/subsystems/gscore-bundled-runtime.md)、[加载隔离决策](../../notes/implemented/2026-11-30-dota2uid-gscore-import-fix.md)。

## 验证证据
线上 a17 的无名路径钩子使 beartype 0.23.1 注册失败，GsCore 登录公钥接口返回 HTTP 500。临时补齐钩子名称后重启，公钥接口恢复 HTTP 200。

独立 Python 3.12 ASGI 测试使用 GsCore `1d8802b` 的 HTTP tracing 与公钥处理代码、beartype 0.23.1／FastMCP 3.4.11／py-key-value-aio 0.4.6。公开 a17 ZIP 返回 HTTP 500 并复现原异常，a18 冷启动、a17→a18 切换、a18 引导器回退 a17 均返回 HTTP 200 且通过 X25519 公钥和指纹验证。清除宿主导入缓存后，延迟加载仍使用私有源码。

本地 Python 3.12 统一离线检查 2156 项通过，覆盖率门槛、五个 wheel 隔离安装及 Pillow 13.0 分发 smoke 均通过。

源码推送与 PR 共四项 Linux Python 3.12／3.13 CI 均通过。分发固定源码 `7a3ab03604df26a17a8b98fcea61b4557405bccb`，源码合并提交为 `54907952ff735e85c4c8316ee77b517e2d100ecf`。[源码 PR #28](https://github.com/HBLADEH/Dota2Forge/pull/28)

分发合并提交为 `70c8ad87311b1ce4a5ed24b6a52671529888b73c`。分发 Git tree、生成包和 ZIP 的 25 个文件逐字节吻合。Core a9、Renderer a9 和 Assets a2 的公开 wheel 与源码包复用前版字节。[分发 PR #9](https://github.com/HBLADEH/Dota2UID/pull/9)

a18 于 2026-11-30 14:59:29（北京时间）公开。标签指向分发提交，仓库归档及 11 个附件匿名下载后与本地逐字节吻合。ZIP 摘要为 `dcb20139b52169cfae2cfc2931bbc319d125e338dc5c0ced3830a0596e6b7be8`。[预发行 v0.1.0a18](https://github.com/HBLADEH/Dota2UID/releases/tag/v0.1.0a18)

## 阻塞与下一步
使用临时修补的现有服务器，其公钥接口复查为 HTTP 200。a18 的生产更新、真实账号登录和聊天业务联调待验收。
