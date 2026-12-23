# 本地插件工程归类（P0）

2026-12-23 · 已确认目标目录，尚未执行移动，等待正式工程目录写入权限。

## 目标布局

```
~/Documents/Developer/
  ordina/
  ordina-dev/
  Ordina Plugins/                 # 普通目录，不初始化父级 Git
    SubLite/                       # 私有源码仓 BrOKenAG/SubLite
    Outbox/                        # 私有源码仓 BrOKenAG/ordina-plugin-outbox
    Minutes Roughcut/              # 待独立源码归属核实
    Multicam Tools/                # 待独立源码归属核实
    Import YueLiu/                 # 待独立源码归属核实
    ordina-plugins/                # 独立分发仓的本地工作副本
```

## 已核实基线

- SubLite: develop/v3，5d9b61b，9 项未提交/未跟踪状态。
- Outbox: main，97b3300，10 项未提交/未跟踪状态。
- ordina: codex/client-split，49 项未提交/未跟踪状态；OrdinaDev main 工作区干净。
- SubLite 和 Outbox 均只有一个 Git worktree。目录搬迁保留完整 .git、分支、Tag、Stash、未跟踪源码和当前工作区；禁止重新 clone 覆盖。
- 两个源码仓 AGENTS.md 均写死旧工程入口。SubLite tests/lua_worker.lua 默认 lib 路径写死旧入口；ordina/design/PLATFORM-MAPPING.md 含 SubLite 旧路径。历史报告保留当时真实路径，不回写历史。
- ordina 的 Xcode 工程、scripts/build_app.py、scripts/publish_plugin.py、scripts/plugin_transaction_plan.py、Tests/verify_app.py、协议测试和其他测试依赖 Integrations/OptionalPlugins 内的文件。不要直接移走或复制后形成两个可编辑事实来源。

## 顺序与验收

1. 取得 ~/Documents/Developer 写入权限，检查是否有正在运行的构建/编辑任务。扫描项目内外的绝对/相对路径和符号链接，再次记录各工作树、暂存区、未跟踪文件、HEAD、worktree、远程与文件哈希；未提交内容保持原样。
2. 创建非 Git 父目录 Ordina Plugins；确认目标不冲突。优先迁移 SubLite、Outbox 的完整工程目录；保留旧路径临时兼容符号链接（如确认需要），明确 canonical path 为新目录。不将任何 Git 仓库合并为单仓库。
3. 更新两个项目的 AGENTS.md 正式入口与必要路径逻辑；Lua 测试默认路径改为相对工程根或显式环境变量。更新 ordina 当前架构文档中的路径，但保留历史报告。只修改迁移所需内容，避免混入用户未提交更改。
4. 克隆统一分发 repo 到 Ordina Plugins/ordina-plugins，仅存公开分发候选与迁移文档，不将私有插件源码混入。
5. 核实 Minutes Roughcut、Multicam Tools、Import YueLiu 的独立源码归属后，分别建立独立项目，或先建立清晰的索引。在完成构建依赖改造、资源字节一致性和测试前，ordina/Integrations/OptionalPlugins 保持不动，不创建冲突的第二源码源。
6. 验收：对比每个 Git 仓库 HEAD、refs、stash、git status、原有改动及文件 SHA-256；核对实际构建脚本、WebUIKit lock、插件打包和 Resolve 隔离测试。任何异常先回滚目录迁移，不改正式 App、签名、生产 Registry、发布资产或真实 Resolve 工程。

P0 仅本地工程组织和迁移基线，不改变 GitHub Release / Pages / Registry，也不启用正式双写。
