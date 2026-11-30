# 隔离 Dota2UID 随包导入

Category: bug-fix
Related task: [a18 修复与发行](../../tasks/active/2026-11-30-dota2uid-gscore-import-fix.md)
Related code: [随包引导器](../../../scripts/gscore_bundled_runtime.py)
Related docs: [加载契约](../../../docs/subsystems/gscore-bundled-runtime.md)

## Problem
Dota2UID a17 启用私有代际时把无名称的可调用实例注册到 `sys.path_hooks`。GsCore 处理登录公钥请求时，经 HTTP tracing 延迟加载 FastMCP。其依赖注册 beartype 0.23.1 的导入检查时遍历路径钩子，遇到该实例就抛错，导致请求返回 HTTP 500。

## Decision
用元路径查找器限制解析范围，只为四个随包模块及其子模块提供私有代际的源码加载器。保留代际路径和包元数据查询，宿主和其他插件沿用宿主的路径钩子。旧代际交接时移除其 Dota2UID 钩子；候选初始化失败时，为旧代际恢复新版查找器。

## Alternatives considered
为旧路径钩子加名称能恢复 beartype 注册，已用于服务器应急。将查找范围缩到随包模块名能避免宿主扫描路径钩子时接触 Dota2UID 的加载代码，也能覆盖宿主清理导入缓存后的延迟导入。

## Consequences
热切换继续沿用已有 owner、排空与存储校验。私有模块继续忽略 pyc，其他模块继续由宿主查找和写入字节码。由新版管理器向旧代际自动回退时使用同一加载规则。

## Verification
离线回归覆盖冷启动、重复激活、缓存失效后的延迟导入和旧代际回退。真实依赖的隔离验证与发行结果见任务记录。
