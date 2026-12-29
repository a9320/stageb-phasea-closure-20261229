# R-4 历史 ACL 缺失项 · 正式定性（NOT VERIFIED）· 2026-12-29

> 依据：GPT建议60（C-3 裁定：R-4 ACL 静态分析仍有必需项 NOT VERIFIED → 下一轮正式定性；不创建同名任务、不恢复已删除目录、不修改 ACL；对无法恢复的历史权限证据明确列出 NOT VERIFIED，并说明是否有可用的原始历史证据）。
> 性质：只读整理 + 只读当前状态探测（2026-12-29 13:19）；未创建/修改任何任务、目录、ACL、注册表。
> 注意：**当前状态 ≠ 2026-12-28 历史状态**；当前状态只作参考，不替代历史证据。

## 一、NOT VERIFIED 项清单（2026-12-28 历史状态不可得）

| # | 任务书 §五 检查项 | 2026-12-28 历史状态 | 12-29 只读当前状态（仅参考） | 是否有可用原始历史证据 |
|---|---|---|---|---|
| 1 | 任务文件 ACL：`C:\Windows\System32\Tasks\BenchPilot-PhaseA-Probe-stageb-phasea-20261228-2135` | **NOT VERIFIED**（12-28 R4 未采集；任务自注销后文件被删除） | exists=False（不存在） | 无（未留存；不重建同名任务） |
| 2 | 1a 任务文件 ACL：`C:\Windows\System32\Tasks\BenchPilot-1a-Guard-FaultTest-20261227` | **NOT VERIFIED**（12-28 未采集；1a 任务已自注销） | exists=False（不存在） | 无（不重建） |
| 3 | TaskCache 注册表权限（`HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache` 及 `\Tree\<task>`） | **NOT VERIFIED**（12-28 R4 未采集；任务注销后对应键已不存在） | 非管理员只读查询：`TaskCache`、`TaskCache\Tree` OpenSubKey 返回「不允许所请求的注册表访问权」；两个任务专属键 OpenSubKey 返回 null（不存在）→ 未以管理员身份采集；见 `c3b_registry_probe.json` | 无（不重建；不伪造历史证据） |
| 4 | Action 引用路径 ACL：`powershell.exe`（`C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`） | **NOT VERIFIED**（12-28 未采集） | exists=True；owner=`NT SERVICE\TrustedInstaller`；protected=True；6 ACE：SYSTEM / Administrators / Users = ReadAndExecute,Synchronize；TrustedInstaller = FullControl；ALL APPLICATION PACKAGES + 所有受限制的应用程序包 = ReadAndExecute,Synchronize（**2026-12-29 当前状态**，见 `c3b_current_state_acl_probe.json`） | 无 12-28 历史采集 |
| 5 | 嵌套组 SID 展开（Lenovo 所属组、SID 成员解析） | **NOT VERIFIED**（未执行） | 未执行 | 无 |
| 6 | 所有者隐含权限（如 protected 目录 owner=`LAPTOP-7UVF08QB\Lenovo` 的 WRITE_DAC/READ_CONTROL 等） | **NOT VERIFIED**（未逐项分析） | 未分析 | 无 |
| 7 | 相关系统特权（Se* privileges） | **NOT VERIFIED**（未检查） | 未检查 | 无 |
| 8 | DeleteChild / 上级目录替换等细粒度有效权限 | **NOT VERIFIED**（未完整分析） | 未分析 | 无 |
| 9 | 继承来源逐项记录 | **部分**（继承标志/传播已记录；来源未逐项记录） | — | 部分（r4_acl_raw.json 的 inherited/inherit_flags/propagation） |
| 10 | 任务对象安全描述符（SDDL） | **已检查**（非缺失项，列此对照） | — | `system_task_report.json` stage2 `task_sddl`（Lenovo FA；BA/SY FullControl） |

## 二、当前状态只读补采（2026-12-29，仅参考）

- `C:\Windows\System32\Tasks` 目录（当前状态）：exists=True，owner=`NT AUTHORITY\SYSTEM`，protected=True，8 ACE（CREATOR OWNER FullControl；Authenticated Users Write/ReadPermissions；SYSTEM FullControl 等；Administrators FullControl 等）。
- 任务文件：两个 BenchPilot 任务文件当前均不存在（exists=False）。
- `powershell.exe` ACL：见上表 #4（当前状态）。
- TaskCache：非管理员只读访问受限（见上表 #3）。
- 证据文件：`c3b_current_state_acl_probe.json`、`c3b_registry_probe.json`。

## 三、结论

- 上表 #1–#8（及 #9 的部分）在 2026-12-28 历史状态下**无原始证据留存**，且相关历史对象（任务文件、TaskCache 键）已随任务自注销删除；按 GPT建议60 要求：**不创建同名任务、不恢复已删除目录、不修改 ACL、不通过新建对象伪造历史证据**。
- 因此这些项在阶段 A 内**维持 NOT VERIFIED**；按 v1.3.4 §五/§八/§九，若其属于必需 P0，则 **R-4 保持 OPEN**，不能仅凭「已明确说明无法验证」转为 PASS。
- 是否需要正式修订阶段 A 验收范围或批准偏差 → **由用户明确决定**（见 `04-R1匹配键正式偏差申请-草案-20261229.md` 同类的制度性决定；不得由审查方自行降级标准）。
- 可补救路径（供 D1 设计参考）：把任务 XML、任务文件 ACL、TaskCache ACL、Action 路径 ACL、父目录 ACL、任务 SDDL 的采集时点写入 D1 任务书，在任务注销前完成采集并封存（见 `03-R4-D1运行时采集设计要求-20261229.md`）。

---

*ZCode 主会话，2026-12-29。*
