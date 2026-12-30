## 关联

- 关联 Issue：https://github.com/aliyun/ai-agent-handbook/issues/15
- 官方回应（comment `8171763834`）：https://github.com/aliyun/ai-agent-handbook/issues/15#issuecomment-8171763834 ——「如果有可复现的实践案例，也欢迎同步贡献到工程难题库」。
- 与章节草稿 PR #47 相互独立：#47 仅新增第 13.4.3 节通用思路，本 PR 仅补充可复现实践案例，两者互不为前提。

## 改动范围

在 `problems/cases/` 下新增两份原创公开材料（不改动 `problems/catalog.json`、`problems/catalog-en.json`、任何既有页面或代码）：

- `verifiable-carbon-footprint-sealed-receipt.md`：主案例为碳足迹双版本演示与方法声明的可验证封存（游客版 / 注册版 / `tanzuji.org` 方法声明），按官方五点模板撰写；另简述 GTIOT 机器人身份声明、ZCMK 横向清算事件证据层两个同类案例。
- `verifiable-carbon-footprint-evidence.txt`：未截断的离线验签输出、canonical 记录原文与 19 条公开 URL HTTP 200 / 5 件工件 sha256 复核。

## 可复现性

从 `https://iqa.org/downloads/files/scenario-tanzuji-credential-v3-20261224.tar.gz`（sha256 `a5628753783e6e3ae28dcf4d57ddc80be636b57adbac5caf53170c424129694c`）取回公开工件包，在 Python 3 标准库下离线运行：

```text
python verify/verify_meter_offline.py --demo                 # 10 PASS, RESULT: VERIFIED
python verify/verify_meter_offline.py sample-receipt.json    # 11 PASS, RESULT: VERIFIED
```

验算器零网络调用；不依赖任何在线服务或账号。上述命令仅验证公开包离线自检、授权凭据绑定与篡改/越权拒绝行为，不含性能声明。

## 能力边界与技术中立

本案例只讨论在核算结果之上叠加可离线复算的证明层：不改动任何核算方法或因子库，不判断方法是否正确，不消灭签发前的源头录入造假，也不宣称标准化、采纳、认证或联合所有权。`iqa-mcp` 等仅作为开源参考实现之一；`rttp://` 与 `iqa://` 为 *IANA Provisional CRI 27/28*，`draft-li-rttp-iqa-addressing-04` 属 IETF ISE 的 *Independent Submission, in review*（Informational），两线分列。所有链接均为公开 URL，不含企业数据、客户信息、内部系统或私有密钥。
