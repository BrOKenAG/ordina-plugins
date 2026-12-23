# Ordina 插件统一分发迁移计划

状态：2026-12-23，仓库已初始化为私有迁移暂存区。**未启用公共分发、未改动客户端或生产清单。**

## 边界与现状

- `ordina-source` 和 `ordina-dev` 是独立私有源码仓；`ordina-releases` 保持软件更新、旧插件注册表、兼容清单与发布工具通道。
- 已发布 ordina 1.11.0 (41) 的 PluginPolicy 固定要求 `BrOKenAG/ordina-plugin-<id>`、`/ordina-plugin-<id>/manifest-v2.json` 和 `/BrOKenAG/ordina-plugin-<id>/releases/download/`。不能将新仓 URL 写入旧 registry。
- 当前已签名线上 Registry 有 minutes、multicam、import-yueliu、sublite 四项。私有 outbox 不自动公开、不自动加入分发。
- 新仓为签名分发产物专用，不汇入客户端源码、插件私有源码、密钥、凭据、用户数据或未授权资产。公开分发前需确认可见性及资产许可范围。

## 新仓布局（拟定）

```
ordina-plugins/
  README.md
  docs/MIGRATION.md
  registry.json                     # 新客户端专用签名入口，待上线
  plugins/<id>/manifest-v2.json      # 新仓签名清单，待上线
  Releases: plugin-<id>-v<version>   # 插件独立 Tag、不可覆盖的资产
```

旧 registry、旧插件仓的 manifest-v2.json / manifest.json、兼容资产与旧版软件 appcast 均持续有效。现有版本、插件 ID、安装文件名、能力白名单、supportDirectoryName、已安装状态与用户数据不变。

## 分阶段实施

1. **P0 基线与隔离**：记录四个已上线插件的旧 URL、Tag、版本、签名、SHA-256、大小、逐文件清单与客户端版本兼容性；冻结旧入口。使用独立测试 repo、隔离 Bundle ID 与测试密钥演练，禁止生产写入。
2. **P1 双写发布器**：OrdinaDev 单一构建/验证产生不可变资产，从同一 transaction/journal 派生旧、新两套发布目标。两份资产字节、SHA-256、size 必须一致；由于 URL 不同，两套 manifest 分别签名，不复用旧签名。按 staging → 上传 → 远端回读/digest 校验 → 生成并验签清单 → 激活新仓入口的顺序执行。旧通道保持当前独立事务与校验流程；新仓失败不得破坏旧通道，记为待同步并幂等补齐，不自动删除或改写已发布资产。
3. **P2 双端协议适配**：ordina / OrdinaDev 在各自正式源码仓增加显式、受限的新 registry policy；仅允许指定 HTTPS host、准确仓名、插件 ID 对应的 manifest 路径和专用 Release Tag 路径。保留旧 policy；禁止通配任意仓库或通过重定向放宽签名/路径校验。新旧信任链分开，继续沿用公钥、签名和整体/逐文件 hash 检查。签名或协议错误必须拒绝，不能静默绕过安全验证。网络故障才按既有可信缓存规则处理。
4. **P3 影子验证**：私有 staging 用测试凭据完成真实双写；旧 1.9.x、1.10.x、1.11.0 及新版客户端分别覆盖首次安装、更新、卸载、缓存、断网、失败回滚与并发。对照同一版本的资产 digest、目录、state、支持数据。新仓仍不可作为用户端入口。
5. **P4 灰度上线**：确认仅含允许公开的分发数据，批准公共可见性及 Pages；复核新签名入口可匿名下载并验签。新版客户端显式启用新仓，旧客户端仍消费各自原有仓与原 registry。先镜像一项非关键插件，验收后逐项扩展。禁用或回滚新仓不影响旧链接。
6. **P5 稳态**：保持旧仓的兼容发布与镜像同步；只在有明确版本支持终止策略、旧客户端迁移证据和用户授权后考虑归档旧插件仓。绝不删除旧 Release、Tag、已发布资产或旧签名入口。

## 验收门禁

- 每个插件版本：旧、新资产的 SHA-256、size、逐文件清单一致，签名及限定 URL 分别有效。
- 双写重复执行不产生重复版本，不覆盖资产；任一远端失效可重试与回读，旧发布仍可用。
- 老客户端直接访问现有生产入口仍能显示、安装和更新旧插件；新版能发现新仓同版本，不重复安装。
- `ordina-releases/appcast.xml`、`registry.json`、`dev-tool/`、`ordina-dev/` 与既有 Release 不被迁移初始化变更。
- 实机、隔离验收和明确上线授权全部通过前，不开启正式双写或变更生产客户端。
