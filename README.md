# 产品经理人格测评

[共同首页](https://personality.kiraown.com/) 提供两套测评。图鉴、海报和首页共用 `portraits-v1.js` 中的 16 张立绘。发布时请同时部署 `index.html`、`pm.html` 和该资源文件。

| 版本 | 题目 | 答卷统计 |
| --- | --- | --- |
| [全产品经理版](https://personality.kiraown.com/pm.html) | 28 道情境题，产品方向、工作侧重、协作风格独立计分 | [管理后台 · 职场 MBTI](https://admin.kiraown.com/#mbti)，需要登录 |
| [AI 产品版](https://personality.kiraown.com/#assessment) | 原 33 道题，岗位匹配和求职准备度 | [原 AI 测评后台](https://personalitystats.kiraown.com/) |

## 同分补答和历史报告

两套测评共用 16 种人格的称号和立绘。四组偏好中只有持平的维度会出现补答，每组最多一题。选择“两种都常用”或跳过会保留持平。只有一组仍然持平时可对照两种风格，多组持平时可查看各组偏好。补答不参与岗位、产品方向、工作侧重和准备度计分。

报告会根据原答卷中实际选择的题目给出推荐依据。旧报告无需重答，打开历史时不提交数据。相同原答卷的补答修改保存在本机，统计只记录首次成功提交的结果。首页的参与人数采用历史累计口径。

## 全产品经理版的统计和发布

全产品经理版使用独立的本机存储前缀 `pm_all.`。完成测评时只提交本版随机生成的浏览器标识、版本、站点编号、选项序列和可选的补答偏好。草稿恢复、查看历史、下载海报和切换计划均不会触发提交。

全产品经理版的服务端位于独立站管理后台的 `analytics/server.mjs`。新接口为 `POST /api/pm-assessment/complete` 和需要登录的 `GET /api/pm-assessment/summary`。可选字段 `preferences` 按 EI、NS、TF、JP 排列四位数字，0 保留原结果，1 或 2 只允许选择原本持平维度的第一端或第二端。服务端根据题目版本重新计分，将提交记录写入私有数据目录的 `product-manager-v1.jsonl`。同一浏览器、相同选项只记一次。并列方向单列，日期按北京时间统计。访问事件和完成答卷互不计入。

更新题库或计分时保留旧版计分与数据解析，先发布新版本后端再发布前端。AI 旧服务使用同一份汇总状态，仅更换 siteId 不能隔离数据。

## AI 产品版


### 页面

- 测评入口：`https://personality.kiraown.com/`
- 统计后台：`https://personalitystats.kiraown.com/`

`CNAME` 只保留 `personality.kiraown.com`，测评页继续走 GitHub Pages。`personalitystats.kiraown.com` 解析到阿里云服务器公网 IP，并由 Nginx 转发到 Node 统计服务。

### 统计方案

当前采用阿里云服务器部署：

- `index.html`：GitHub Pages 托管测评页。
- `stats.html`：由阿里云服务器上的 Node 服务展示统计后台。
- `server/server.js`：Node 后端，提供统计接口和本地持久化。
- `server/data/submissions.jsonl`：保存每次完成测评的完整答卷。
- `server/data/state.json`：保存完成总数、每题选项计数、结果分布和最近自由输入文本。

AI 产品版保留原 33 题和答卷签名。补答只反映在生成的人格结果中。测评页只在用户生成报告时上报一次，不统计打开页面数，也不统计点击开始数。同一浏览器同一组答案重复点击生成结果不会重复计数；修改答案后重新生成会视为一次新的完成记录。

### 接口

- `POST /api/complete`：保存一次完整测评结果。
- `GET /api/summary`：读取统计后台汇总数据。
- `GET /`：展示统计后台页面。
- `GET /health`：服务健康检查。

默认允许跨域来源：

- `https://personality.kiraown.com`
- `https://personalitystats.kiraown.com`

如需调整，可配置环境变量：

```text
ALLOWED_ORIGINS=https://personality.kiraown.com,https://personalitystats.kiraown.com
```

### 阿里云服务器部署

服务器建议目录：

```bash
/www/personality-stats
```

启动服务：

```bash
cd /www/personality-stats/server
pm2 start server.js --name personality-stats
pm2 save
```

Node 服务默认监听：

```text
127.0.0.1:8788
```

Nginx 反向代理：

```nginx
server {
    listen 80;
    server_name personalitystats.kiraown.com;

    location / {
        proxy_pass http://127.0.0.1:8788;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

上线 HTTPS 后，测评页会向：

```text
https://personalitystats.kiraown.com/api/complete
```

上报数据，统计后台会读取：

```text
https://personalitystats.kiraown.com/api/summary
```

### 测试

1. 打开 `https://personality.kiraown.com/`，完成一次测评并生成结果。
2. 打开 `https://personalitystats.kiraown.com/api/summary`，确认 `completions` 增加。
3. 打开 `https://personalitystats.kiraown.com/`，确认看板显示完成总数、每题选项、主推岗位、职场人格、AI 产品可行性分布。
4. 在同一浏览器不改答案重复点击生成结果，确认完成总数不增加。
5. 修改任意答案后重新生成，确认完成总数增加。
6. 用微信扫码打开测评页，完成测评后确认统计后台更新。
