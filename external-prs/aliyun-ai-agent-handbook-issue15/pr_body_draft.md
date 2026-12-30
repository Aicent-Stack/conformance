## 关联

- 关联 Issue：https://github.com/aliyun/ai-agent-handbook/issues/15
- 官方回应（comment `8171763834`）：https://github.com/aliyun/ai-agent-handbook/issues/15#issuecomment-8171763834 —— 建议作为 13.4.2 的延伸，围绕 5 个方面展开，并保持技术中立；章节正文已按此原则撰写，技术发现按可复算工件与公开记录呈现，不引入个人署名或阵营归属。

## 改动范围

在 `04-governance/第 13 章　Agent 的可观测性.md` 的 `### 13.4.2 审计事实与可复核证据链` 之后新增一节，建议标题为 `### 13.4.3 面向第三方独立验证的证据封存与离线复核`；合并时需将现有 `13.4.3`–`13.4.5` 顺延为 `13.4.4`–`13.4.6`（本次草稿仅提供新增节正文，不改动既有段落）。如编者认为更适合放入第 14 章 14.5.4 或工程难题库，可按编者体例调整归属。

## 对应官方建议的五个方面

1. **场景**：跨组织退款审批，外部合规方在不访问内部日志系统的前提下复核授权范围、治理决策与实际调用的一致性。
2. **生成、保存、导出与独立验证**：规范主体标识派生定长路由值、定长证据帧全帧认证、追加写入原始事实、导出最小公开材料，外部方离线复核且不回调签发方；区分实时有效性轴与归档证据轴。
3. **适用条件、信任假设与能力边界**：表格对比内部追加日志、WORM/透明日志、定长证据帧 + 离线认证三种方式；明确认证字节不等于业务事实或执行副作用，缺失字段一律拒绝。
4. **历史授权、治理决策与执行结果的关联**：作用域声明按 draft-04 §8.2.1 / §8.2.2 明确组织角色、主体类别或地址前缀绑定、有效性窗口与绑定根纪元的序列号；由同一规范主体标识重算路由值，核对其与决策帧 `intent_shard` 及作用域覆盖是否一致，并须与 13.4.2 的运行时事实互证。
5. **参考实现与标准化进展**：`iqa-mcp`（Apache-2.0，PyPI `1.0.4`，四工具签名不变、依赖底限 `iqa-org>=1.4.0`，npm/crates.io 同版启动器与无状态托管端点）作为开源参考实现之一；底层 `rttp` / `iqa-org` `1.4.0`；`draft-li-rttp-iqa-addressing-04` 为 IETF ISE 审核中的 Informational / Independent Submission，`rttp`/`iqa` 为 *IANA Provisional CRI 27/28*，拒绝原因注册表仅为草案请求项；不构成标准化、采纳或认证主张。

## 可复现性核对（本地环境，非性能声明）

无网络、Windows 11 Home China、Python 3.14.2、mcp 2.3.0、Node 环境下实跑（2026-12-29；Node 版本未随日志留档）：

- `python -m iqa.selftest` → `all 111 checks passed`（含可选 Ed25519 后端）
- `python -m rttp.selftest` → `all 83 checks passed`
- `npx --yes @aicent/iqa@1.4.0` → `all 32 checks passed`
- `npx --yes @aicent/rttp@1.4.0` → `all 35 checks passed`
- `iqa-mcp 1.0.4` 源码目录 `python test_mcp.py` → `ALL 7/7 PASS`（含篡改帧拒绝负例）；16 项输入域探针（12 REJECT + 4 项对照）；GitHub Actions [`self-test.yml`](https://github.com/Aicent-Stack/iqa-mcp/actions/workflows/self-test.yml) Python 3.11–3.14 四档（[run `52551511676`](https://github.com/Aicent-Stack/iqa-mcp/actions/runs/52551511676)，2026-12-29）均通过

上述命令仅验证公开包的离线自检、输入域 fail-closed 与篡改拒绝行为；若需纳入工程难题库，可另行整理为可复现实验案例。

## 版本对齐状态（已完成）

- `iqa-mcp 1.0.4` 已对齐 `draft-li-rttp-iqa-addressing-04` 与 `iqa-org 1.4.0`：源码在 `Aicent-Stack/iqa-mcp` main（`865a472`），发布至 PyPI / npm / crates.io 三注册源，GitHub Release `v1.0.4`（wheel + sdist），封印归档见 https://iqa.org/downloads/#packages ，文档见 https://iqa.org/MCP/ ，无状态托管端点为 https://mcp.iqa.org/mcp 。章节草稿与本文第 5 点的版本号、依赖底限、工具描述与自检数字均已按 1.0.4 实况复核。

## 授权与范围

提交内容为原创新增章节，不涉及企业数据、客户信息或内部系统细节；对外链接均为公开规范、公开仓库与公开项目页面/端点。
