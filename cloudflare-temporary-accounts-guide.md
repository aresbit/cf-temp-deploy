# Cloudflare Temporary Accounts — 上手指南

> 让 AI agent（或你自己）**无需注册、无需登录**就能把 Worker 部署到公网，账户 60 分钟后自动过期，除非被认领。
> 来源：https://blog.cloudflare.com/temporary-accounts/

## 这是什么

`wrangler deploy --temporary` 会即时申请一个**临时 Cloudflare 账户**，把你的 Worker 部署上去并给一个公网 URL。

- 产品：Cloudflare Workers（开发者平台）
- 生命周期：60 分钟，到期自动清理（含绑定的资源，如 D1 数据库）
- 认领：拿到 **Claim URL**，在浏览器登录后即可把临时账户转为永久账户
- 适用场景：agent 自动部署、临时 demo、CI 试跑——不想先走完整的 OAuth 登录流程

## 前置条件

- 已装 `wrangler`（实测 `4.103.0` 已支持该 flag，尽管 `wrangler deploy --help` 里暂未列出）
- 无需 `wrangler login`，无需 API token

```bash
bunx wrangler --version   # 或 npx wrangler --version
```

## 30 秒跑通 demo

```bash
mkdir temp-acct-demo && cd temp-acct-demo

cat > worker.js <<'EOF'
export default {
  fetch() {
    return new Response("Hello from a Cloudflare temporary account!\n");
  },
};
EOF

cat > wrangler.toml <<'EOF'
name = "temp-acct-demo"
main = "worker.js"
compatibility_date = "2025-06-01"
EOF

bunx wrangler deploy --temporary
```

## 实测输出

```
 ⛅️ wrangler 4.103.0
────────────────────
Solving proof-of-work challenge…
Temporary account ready:
	Account: Thrilling Diplodocus (created)
	Claim within: 60 minutes
	Claim URL: https://dash.cloudflare.com/claim-preview?claimToken=...
Total Upload: 0.20 KiB / gzip: 0.17 KiB
Uploaded temp-acct-demo (2.29 sec)
Deployed temp-acct-demo triggers (1.93 sec)
  https://temp-acct-demo.<account-slug>.workers.dev
Current Version ID: f890c53b-...
```

验证：

```bash
curl https://temp-acct-demo.<account-slug>.workers.dev
# -> Hello from a Cloudflare temporary account!   (HTTP 200)
```

## 工作流（agent 视角）

1. agent 直接 `wrangler deploy`（未认证）
2. wrangler 提示使用 `--temporary`
3. 加 flag 重跑 → 触发 **proof-of-work 挑战** → 自动申请临时账户并生成 API token
4. 拿到 **Claim URL** + 公网 URL，部署完成
5. 60 分钟内可反复 `deploy --temporary`（账户会显示 `reused`，不会重复创建）
6. 用户点 Claim URL 登录即可永久保留

## 踩坑记录（实测）

| 现象 | 原因 / 处理 |
|------|------------|
| `--temporary` 不在 `deploy --help` 里 | flag 已生效，只是文档/help 暂未更新，直接用即可 |
| `Can't set compatibility date in the future [code: 10021]` | `compatibility_date` 不能晚于今天，改成一个过去/今天的日期 |
| 同一目录二次部署显示 `(reused)` | 60 分钟窗口内复用同一临时账户，符合预期 |

## 注意事项

- **临时账户 = 临时数据**：60 分钟后 Worker 和绑定资源一并销毁，别放任何要留存的东西，除非已 Claim。
- Claim URL 即认领凭证，等同账户控制权，**别外泄**。
- 适合一次性 demo / agent 自动化；长期项目走正常 `wrangler login`。
