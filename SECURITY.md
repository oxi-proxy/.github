# Security Policy

This policy covers all repositories in the oxi-proxy organization.

## Reporting a vulnerability

**Please do not open a public issue, pull request or discussion for a security problem.**

Report it privately on GitHub: open the **Security** tab of the affected repository and choose **Report a vulnerability**. For the proxy core, use [this link](https://github.com/oxi-proxy/clash-rs/security/advisories/new). Only the maintainers can see the report.

Please include:

- the version or commit, and your operating system
- the relevant part of your configuration, with servers, passwords, keys and subscription links removed
- steps to reproduce, and what an attacker could gain

We will discuss the fix with you in the report, and credit you in the advisory unless you prefer to stay anonymous.

## Supported versions

Security fixes go into the latest release and the `master` branch. Older releases are not patched, so please check that the problem still exists in the latest release.

## What counts

Examples of what we want to hear about:

- traffic or DNS queries that bypass the proxy when the configuration says they should not
- access to the controller API, dashboard or MCP endpoint without authorization
- memory safety problems, crashes or code execution triggered by remote input or a malicious subscription
- privilege escalation through the TUN device or the desktop client's background service
- a plugin escaping its sandbox

Problems in a third-party dependency are best reported to that project first. Let us know if it affects ours.

## 中文说明

发现安全问题，请**不要**公开提 issue。请在对应仓库的 **Security** 页面点击 **Report a vulnerability** 私密提交，clash-rs 可以直接用[这个链接](https://github.com/oxi-proxy/clash-rs/security/advisories/new)。提交前请删掉配置里的服务器地址、密码、密钥和订阅链接。安全修复只进入最新版本和 `master` 分支。
