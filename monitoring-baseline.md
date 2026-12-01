# dsh-rea 上游监控基线报告

**生成时间**: 2026-12-01
**监控员**: 上游监控 Bot

---

## 当前锁定版本

| 依赖 | 当前版本 | npm latest | npm next/alpha | 状态 |
|------|----------|------------|----------------|------|
| `rea-agents` | 7.0.0 | 7.0.0 | — | ✅ 同步 |
| `@deepseek-ai/dsh-mcp-client` | (由 DSH 管理) | 0.0.1-rc.1 | 0.2.2-rc.5 / 0.2.2-alpha.3 | ⚠️ 关注 |

---

## rea-agents 版本历史 (最近 10 版本)

| 版本 | 发布日期 | 备注 |
|------|----------|------|
| 7.0.0 | 2026-12-01 | Major：工具数 263 → 274，catalog 343.9 → 403.0 KiB |
| 6.10.1 | 2026-11-21 | — |
| 6.9.0 | 2026-11-19 | 工具数 229 → 255 |
| 6.8.0 | 2026-10-27 | Node 引擎要求 22.23.4+/24.22.1+/26.12.1+ |
| 6.7.0 | 2026-10-18 | Client 配置编辑修复；6.6.0 未发布到 npm |
| 6.5.0 | 2026-10-14 | — |
| 6.4.0 | 2026-10-11 | — |
| 6.3.0 | 2026-10-10 | — |
| 6.2.0 | 2026-10-09 | — |
| 6.1.0 | 2026-10-09 | — |

**观察**: 6.x 线 10 天发 8 个版本；7.0.0 为 Major 跳变，工具数与 catalog 均显著增长。

---

## 7.0.0 关键变更 (2026-12-01)

- 工具数：263 → **274**（+11）
- Catalog 大小：343.9 KiB → **403.0 KiB**（+17%）
- Node.js 引擎要求：22.23+/24.22+/26+（排除 23/25）—— 与 6.10.1 一致
- Bundle 体积：约 49 MB（与 6.10.1 相近）

---

## dsh-mcp-client 版本情况

| Tag | 版本 | 日期 | 备注 |
|-----|------|------|------|
| latest | 0.0.1-rc.1 | 2026-08-10 | 很旧 |
| alpha | 0.2.2-alpha.3 | 2026-11 | 最新 alpha |
| next | 0.2.2-rc.5 | 2026-11 | 最新 rc |

**风险**: `latest` 标签指向 2 月前版本，实际活跃开发在 `next`/`alpha`。dsh-rea 作为 bundle 由 DSH 运行时注入 client，需确认 DSH 使用哪个版本。

---

## cordis.patch.yml 关键配置

```yaml
- insert:
    - id: rea-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: rea
        transport: stdio
        command: npx
        args: ['-y', 'rea-agents@7.0.0', 'mcp']
        env:
          NPM_CONFIG_CACHE: <动态计算>
          REA_MCP_INPUT_SCHEMA_PROFILE: 'compact'
          REA_MCP_OUTPUT_SCHEMA_PROFILE: 'off'
        toolCallTimeoutMs: 600000  # 10 分钟
        failOnStartupError: false
```

**关注点**:
- `rea-agents@7.0.0` 硬编码在 args 中
- 超时 10 分钟，首次启动可能下载包
- 启动错误不失败插件行

---

## preflight.mjs 基线

- `REA_VERSION = "7.0.0"` 硬编码
- Node 支持: 22.23.4+, 24.22.1+, 26.12.1+（Node 23/25 不支持）
- MCP 握手: initialize → tools/list
- 输出: 工具数量、catalog 大小、最大 schema top 3

### 当前 baseline

| 指标 | 值 |
|------|-----|
| 工具数 | **274** |
| Catalog 大小 | **403.0 KiB** |
| REA 版本 | **7.0.0** |

同步该 baseline 的脚本：
- `scripts/monitor-upstream.mjs` ✅
- `scripts/cron-monitor.mjs` ✅
- `scripts/check-monitoring-report.mjs` ✅
- `scripts/run-preflight-scheduled.mjs` ✅

---

## 待评估事项

1. **dsh-mcp-client 版本对齐**: 确认 DSH 运行时实际使用的版本，如有接口变化需评估 cordis.patch.yml 是否需调整
2. **7.0.0 新工具/Schema 变化**: 11 个新工具的名称与 schema 需纳入模型可见契约复核
3. **catalog 增长**: 403.0 KiB ≈ 100k tokens（compact 输入），不用逆向时建议停用 bundle

---

## 建议行动

1. **持续**: 每日 02:00/02:30 自动对比 baseline（274 / 403.0 / 7.0.0）
2. **近期**: 确认 DSH 使用的 dsh-mcp-client 版本
3. **有变化**: 产出评估报告 → 提 PR → Chief 审批（不自动合并）