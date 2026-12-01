# 移植说明（PORTING-NOTES）

**移植日期**：2026-12-01
**上游**：[ritik-prog/n8n-automation-templates-5000](https://github.com/ritik-prog/n8n-automation-templates-5000) @ `e173abad34bfc66303e7ca3fea23b24fa2e9d7e7`

## 改动清单

- **已替换** 2 处硬编码 Google API Key → `AIzaSyREDACTED_BY_PORT_REVIEW`。
- **已替换** 40 处 webhook.site / ngrok / pastebin / pipedream / requestbin / interact.sh 端点 → `https://example.invalid/...` 占位（含协议相对写法 `//host/...`）。
- **已替换** 5 个不受控域名（`s.covid-remote.work`、`*.guidejar.xyz`、`ai.gatuservices.info`、`freedium.cfd`、`www.opengraph.xyz`）→ `.invalid` 保留域。
- **已替换** 1 处上游私钥占位符（PEM 头 + `[INSERT YOUR KEY HERE]`）→ 中文明文占位文本，避免被误当作真实私钥或诱导用户直接粘贴生产私钥。
- 清洗后对全部 6260 个工作流 JSON 做了重新解析校验：**0 个损坏**（清洗过程本身不改动节点结构与连线）。
- 未改动任何工作流的节点逻辑与连线结构。
- 本仓库为 MIT 许可，可自由使用与二次分发。

## 与需求文档的对应关系

本仓库对应《GitHub 仓库工具说明文档》中的第 5 项。

## 使用前必读

- 导入任何工作流前，先打开 HTTP Request / Webhook / Code 节点检查目标域名，确认是你自己的服务再激活。
- 为 n8n 实例设置 n8n 的 basic-auth / 凭据保险箱，并按最小权限分配第三方账号。
- 含 Execute Command 节点的工作流建议放在容器内运行，限制挂载目录。
- 被替换的密钥若你确实需要，请到 Google Cloud Console 自行申请新 Key。

---

完整审查结论见 [`SECURITY-REVIEW.md`](SECURITY-REVIEW.md)。
