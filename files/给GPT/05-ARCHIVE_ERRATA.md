# ARCHIVE_ERRATA · 阶段 A 证据归档勘误 · 2026-12-29

> 位置：归档外部（sibling of `phasea-evidence-stageb-phasea-20261228-2135.zip` 与 `phasea-delivery_record-stageb-phasea-20261228-2135.json`），**不修改原 ZIP / 原 MANIFEST / 原 delivery_record / 已发布 Release 资产**。
> 依据：GPT建议60（C-5：接受登记，不重打包；新增归档外部 ARCHIVE_ERRATA.md）。
> 执行主体：ZCode 主会话（本轮下载回读与复算由 ZCode 完成，**不是第三方独立审计**）。

## 一、勘误事项

- 封存 ZIP 内的 `reports/phasea_core.json` 是**旧构建元数据**：
  - 文件：`reports/phasea_core.json`（ZIP 内）
  - SHA-256：`92b61adae261202d58bc83982377bdc454870573303efc31129eac0233032bb0`（9,716 B）
  - 其 `archive/bytes=11,203,585`、`archive/sha256=7d9a153f065a4556e7e790f4897ba78cce6ef7d371bd632b564bf2b6134ad62b`（22:48 的旧归档，已被替换、现不存在）
  - 其 `delivery_record.created_at=2026-12-28T22:48:43+08:00`、`delivery_record.manifest_sha256=a80701bc15e3a1a9f79427190e6a29efa3a0b67c7934cdf3bc7e43372b53e77b`（旧 MANIFEST）、`delivery_record.manifest_companion_sha256=0aacfdba89ae0327b2c28e3f00cc4ca765a6a76b988433be3d8573120c0101fd`

## 二、当前最终交付记录（权威）

以**归档外部**的最终 `phasea-delivery_record-stageb-phasea-20261228-2135.json`（2026-12-28T22:51:00+08:00）为权威：

| 项 | 值 |
|---|---|
| 归档文件 | `phasea-evidence-stageb-phasea-20261228-2135.zip` |
| 归档字节数 | 6,937,543 |
| 归档 SHA-256 | `26cb9ee561ccd834aba758576e8b199bd8c019c59c0e3cd90894fc909be2316c` |
| MANIFEST SHA-256 | `7981fabc2aeeb6d0e3a7187ecac1a4340a1666ded6937454b7b1c67b1ab232fd` |
| MANIFEST companion SHA-256 | `25b0d623020887d06e11907a4ff540e5498cb072a85555c526b42f478e2484a3` |
| readback_verified | true |

- 磁盘/交付包内 `07-phasea_core.json`（`adf910c0b96646f516cb05aa5a017248c504c4eaf182eb229d264ec4aa59133b`，9,714 B）与上述最终交付记录一致（archive 6,937,543 / `26cb9ee5…`、MANIFEST `7981fabc…`）。

## 三、原因（时序）

- ZIP 生成时间：2026-12-28 22:51:00.317（本机文件 mtime）
- `step_report.py` 重写 `reports/phasea_core.json` 时间：2026-12-28 22:51:00.342（晚 25 ms）
- 即：ZIP 在 `phasea_core.json` 被更新为最终值之前完成打包，ZIP 内嵌的是上一版（22:48 构建）的汇总元数据。

## 四、影响范围

- **不改变** 73 个证据文件的封存完整性：ZIP 内 `MANIFEST.sha256` 列出的 73 个文件与 ZIP 内实际内容 **73/73 逐字节一致**（ZCode 12-29 复算；MANIFEST 自身 SHA-256 `7981fabc…` 与 companion 一致）。
- 漂移仅涉及 `reports/phasea_core.json` 这一个汇总元数据文件（其内容引用了旧归档/旧 MANIFEST/旧 delivery_record 元数据）。
- 交付包 `06-MANIFEST.sha256` 第 77 行仍列 `reports/phasea_core.json = 92b61ada…`（9,716 B，与 ZIP 内一致），而包内 `07-phasea_core.json = adf910c0…`（9,714 B，与磁盘/最终 delivery_record 一致）——同一根因。

## 五、处置

- **接受登记，不重打包**（GPT建议60 裁定）：保留原始 ZIP 与已发布 Release 资产不变；最终交付信息以归档外部 `delivery_record` 为权威。
- 不修改原 ZIP、原 MANIFEST、原 `delivery_record`、原 Release 资产、原证据文件。

---

*ZCode 主会话，2026-12-29。*
