# 产品经理人格测评

[共同首页](https://personality.kiraown.com/) 提供两套测评。图鉴、海报和首页共用 `portraits-v1.js` 中的 16 张立绘。发布时请同时部署 `index.html`、`pm.html` 和该资源文件。

| 版本 | 题目 | 答卷统计 |
| --- | --- | --- |
| [全产品经理版](https://personality.kiraown.com/pm.html) | 36 道题，产品方向、工作侧重、协作风格和业务决策复盘 | [管理后台 · 产品经理人格测评](https://admin.kiraown.com/#mbti)，需要登录 |
| [AI 产品版](https://personality.kiraown.com/#assessment) | 原 33 道题，岗位匹配和求职准备度 | [原 AI 测评后台](https://personalitystats.kiraown.com/) |

## 同分补答和历史报告

两套测评共用 16 种人格的称号和立绘。四组偏好中只有持平的维度会出现补答，每组最多一题。选择“两种都常用”或跳过会保留持平。只有一组仍然持平时可对照两种风格，多组持平时可查看各组偏好。补答不参与岗位、产品方向、工作侧重和准备度计分。

报告会根据原答卷中实际选择的题目给出推荐依据。旧报告无需重答，打开历史时不重新提交答卷。相同原答卷的补答修改保存在本机，统计只记录首次成功提交的结果。首页的参与人数采用历史累计口径。

## 题库与报告

全产品经理版第 1–14 题探索 8 个产品方向，第 15–24 题衡量 4 类工作侧重。第 19、20 题各占 2 票，单题最高占比为 2/12。第 25–32 题用于协作风格，第 33–36 题复盘资源不足、商业目标冲突、优先级调整和方向选择，不参与偏好计分。

原 28 题报告保留原题序和计分。用户可沿用旧答卷并补答第 21–24、33–36 题，生成一份独立报告。每版在本机最多保留 10 份不同报告，两个全产品经理版题库共享这 10 个名额。旧版草稿按题目内容迁移。

AI 产品版的通用求职准备度继续采用原来的算法。6 个岗位各有 3 项可选作品自查与模拟面试追问。两版的 10 项能力准备清单和 AI 岗位自查均保存在本机，随对应报告删除，不参与推荐或计分。

## 对比与转化

好友邀请把发起人主动选择分享的风格和可选方向放在链接片段中。接收者选择对比后在本机看到双方的分工建议。对方的结果需要主动发回。链接可以转发，发送后无法撤回。邀请不含完整答卷、访客标识、分数或报告编号。海报二维码带通用来源标记 `?p`。

[管理后台](https://admin.kiraown.com/#mbti) 登录后可按 7 天、30 天或全部时间查看来源、开始、完成、阅读、计划、海报、分享和回访。增长事件通过 `POST /api/quiz-growth` 按固定字段上报，汇总接口为 `GET /api/quiz-growth/summary`。使用统计、一般访问和答卷使用各自的标识。页面底部可关闭使用统计，仍可测评。独立站入口带 `?src=portfolio`，可选渠道还有 `wechat`、`xhs`、`douyin`。

分享操作统计复制或系统分享成功，无法推断实际送达。有效阅读要求在前台累计停留至少 15 秒并看到推荐依据。7 日回访只统计已经完整观察 D+1 到 D+7 的浏览器。首页继续使用历史累计参与人数。

## 全产品经理版的统计和发布

全产品经理版使用独立的本机存储前缀 `pm_all.`。完成测评时只提交本版随机生成的浏览器标识、版本、站点编号、选项序列和可选的补答偏好。草稿恢复、查看历史、下载海报和切换计划均不会重复提交答卷。

全产品经理版的服务端位于独立站管理后台的 `analytics/server.mjs`。新接口为 `POST /api/pm-assessment/complete` 和需要登录的 `GET /api/pm-assessment/summary`。可选字段 `preferences` 按 EI、NS、TF、JP 排列四位数字，0 保留原结果，1 或 2 只允许选择原本持平维度的第一端或第二端。服务端根据题目版本重新计分，旧版记录保存在私有目录的 `product-manager-v1.jsonl`，新版保存到 `product-manager-v2.jsonl`。管理端带 `?version=2` 查看 36 题版，`?version=1` 或省略参数时返回原 28 题版。同一浏览器、相同选项只记一次。并列方向单列，日期按北京时间统计。访问事件和完成答卷互不计入。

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

AI 产品版保留原 33 题和答卷签名。补答只反映在生成的人格结果中。独立答卷服务只在用户生成报告时记录答卷。打开和开始事件由独立站管理后台单独统计。同一浏览器同一组答案重复点击生成结果不会重复计数；修改答案后重新生成会视为一次新的完成记录。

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

在临时数据目录启动本地服务，拦截站点和统计请求后测试生成报告、草稿、历史、重复答卷、海报与分享。正式站通过静态文件哈希、健康检查、未登录汇总请求和 CORS 预检确认版本，避免把测试答卷写入线上记录。
