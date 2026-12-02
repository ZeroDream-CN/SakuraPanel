# 安全政策

## 报告安全问题

如果您发现了 SakuraPanel 的安全漏洞，**请不要直接提交公开 Issue**，请通过以下任一私密渠道联系我们：

1. GitHub 的 [私密漏洞报告](https://github.com/ZeroDream-CN/SakuraPanel/security/advisories/new)（推荐，可直接开启一个 Security Advisory）
2. 邮件：akkariins@gmail.com

报告中请尽量包含：

- 受影响的版本或提交
- 漏洞类型（可参考 [CWE](https://cwe.mitre.org/) 分类）
- 复现步骤或 PoC
- 您希望被致谢的方式（姓名 / ID / 链接）

## 处理流程

| 阶段 | 说明 |
| --- | --- |
| 确认 | 收到报告后 7 天内确认并评估影响 |
| 修复 | 在私密渠道内与报告人协作验证修复方案 |
| 发布 | 发布修复版本并在 GitHub Security Advisory 中公开细节 |
| 致谢 | 在 Advisory 与 Release Notes 中致谢报告人（如报告人同意） |

默认披露期限为报告之日起 90 天。如果修复已在期限内发布，我们会提前公开 Advisory。

## 支持版本

| 版本 | 状态 |
| --- | --- |
| 1.0.3 及以后 | 接收安全更新 |
| <= 1.0.2 | 不再维护，建议升级 |

## 部署方注意事项

SakuraPanel 是自托管面板，升级后请留意：

- 及时更新 `configuration.php` 中的 `site_url`，它用于生成邮件内的链接
- 定期轮换 `api/index.php` 中的 `API_TOKEN`
- 不要将 `import.sql`、`daemon.php`、`gencode.php` 暴露在公网可访问的目录
