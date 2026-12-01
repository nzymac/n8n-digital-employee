# 安全审查报告（SECURITY-REVIEW）

**审查对象**：`n8n-digital-employee` ← [ritik-prog/n8n-automation-templates-5000](https://github.com/ritik-prog/n8n-automation-templates-5000) @ `e173abad34bfc66303e7ca3fea23b24fa2e9d7e7`
**审查日期**：2026-12-01
**审查结论**：🟠 可用但必须清洗后使用

## 审查范围

6260 个 n8n 工作流 JSON（约 40MB），含 Code 节点、HTTP 节点、Execute Command 节点。

## 扫描方式

1. 全量文本模式匹配：硬编码密钥（AWS/GitHub/Slack/Google/Stripe/Telegram/OpenAI/私钥块/URL 内嵌凭据等 11 类规则）
2. 危险行为模式：`curl|bash`、`wget|sh`、`base64 -d|sh`、`eval/exec`、`os.system`、`shell=True`、`pyautogui`、证书校验关闭、反弹 shell、crontab/systemd 持久化、启动文件篡改
3. 外联域名提取与分类（数据外传端点、追踪广告、可疑 TLD、挖矿、CDN 分发）
4. 安装钩子核查：npm `pre/postinstall`、`setup.py` 自定义命令、Dockerfile 远程脚本、GitHub Actions 权限与 secrets 使用
5. 依赖清单核查：`requirements.txt` / `package.json` / `setup.py`
6. 人工复核命中的每个高危项（区分真实风险与模式误报）

## 发现

- **发现 2 处硬编码的 Google API Key**（`AIzaSy…`，位于 `0156_HTTP_Awsrekognition_Automation_Webhook.json` 与 `0742_Telegram_Splitout_Create_Webhook.json`）—— 上游作者误提交的真实密钥，存在被他人盗用风险。
- **发现 40 处第三方外传/中转端点**：webhook.site（37 处）、pastebin.com、your.ngrok.io —— 这些是典型的数据外收集点，工作流激活后会把内容 POST 到第三方服务器。
- 另有 6 处引用不受控域名（`s.covid-remote.work`、`*.guidejar.xyz`、`ai.gatuservices.info`、`freedium.cfd`），属来源不明的第三方服务。
- Execute Command 类节点经抽查为受限实现（`ls`/`mkdir`/`cat`/`find`，限定在 `/home/node`），未发现任意命令执行；`curl | bash` 命中均出现在 Sticky Note 文档文本中，不在执行路径上。
- 0924 工作流中的私钥块为占位符（`[INSERT YOUR KEY HERE]` / `…redacted…`），非真实私钥。
- 全库无 install hook、无 preinstall、无打包脚本。

## 移植时已执行的动作

- **已替换** 2 处硬编码 Google API Key → `AIzaSyREDACTED_BY_PORT_REVIEW`。
- **已替换** 40 处 webhook.site / ngrok / pastebin / pipedream / requestbin / interact.sh 端点 → `https://example.invalid/...` 占位（含协议相对写法 `//host/...`）。
- **已替换** 5 个不受控域名（`s.covid-remote.work`、`*.guidejar.xyz`、`ai.gatuservices.info`、`freedium.cfd`、`www.opengraph.xyz`）→ `.invalid` 保留域。
- **已替换** 1 处上游私钥占位符（PEM 头 + `[INSERT YOUR KEY HERE]`）→ 中文明文占位文本，避免被误当作真实私钥或诱导用户直接粘贴生产私钥。
- 清洗后对全部 6260 个工作流 JSON 做了重新解析校验：**0 个损坏**（清洗过程本身不改动节点结构与连线）。
- 未改动任何工作流的节点逻辑与连线结构。
- 本仓库为 MIT 许可，可自由使用与二次分发。

## 使用建议与残留风险

- 导入任何工作流前，先打开 HTTP Request / Webhook / Code 节点检查目标域名，确认是你自己的服务再激活。
- 为 n8n 实例设置 n8n 的 basic-auth / 凭据保险箱，并按最小权限分配第三方账号。
- 含 Execute Command 节点的工作流建议放在容器内运行，限制挂载目录。
- 被替换的密钥若你确实需要，请到 Google Cloud Console 自行申请新 Key。

---
*本报告由自动化扫描 + 人工复核生成；扫描脚本与原始结果留存于本地迁移工作目录。*
