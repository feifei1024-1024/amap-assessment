# aMAP 评估系统 — 完整配置指南

## 当前架构

```
客户扫码 → 评估页面 (CloudStudio)
                ├── 通道1 → 飞书群机器人 (实时卡片通知) ✅ 已配置
                └── 通道2 → 飞书多维表格 (数据持久化)   ⬜ 需配置
```

## 通道1：飞书群通知（已完成 ✅）

Webhook 地址已嵌入页面，每次评估自动推送卡片到飞书群。

---

## 通道2：飞书多维表格（需配置）

由于浏览器跨域限制（CORS），前端无法直接调用飞书 API，需要一个轻量代理。
这里使用 **Cloudflare Workers**（免费 10万次/天）作为代理。

### 第一步：创建飞书多维表格

1. 打开飞书 → **多维表格** → **新建多维表格**
2. 创建以下列（列名必须完全一致）：

| 列名 | 字段类型 | 说明 |
|------|----------|------|
| 评估时间 | 文本 | 自动填入时间戳 |
| 年龄 | 数字 | 18-100 |
| 性别 | 单选 | 男 / 女 |
| 总胆红素 | 数字 | μmol/L |
| 白蛋白 | 数字 | g/L |
| 血小板 | 数字 | ×10⁹/L |
| aMAP评分 | 数字 | 0-100 |
| 风险等级 | 单选 | 低风险 / 中风险 / 高风险 |
| 年肝癌发生率 | 文本 | 如 <0.2% |

3. 打开多维表格 → 看浏览器地址栏，URL 格式为：
   ```
   https://xxx.feishu.cn/base/XXXXXXXXXXXXX?table=tblYYYYYYYYYYY
   ```
   - `XXXXXXXXXXXXX` = **BITABLE_APP_TOKEN**
   - `tblYYYYYYYYYYY` = **BITABLE_TABLE_ID**

### 第二步：创建飞书自建应用

1. 打开 [飞书开放平台](https://open.feishu.cn/) → **创建企业自建应用**
2. 填写应用名称（如「aMAP评估助手」）和描述
3. 创建后进入应用详情页，记录：
   - **App ID**（cli_xxxxxxxx）
   - **App Secret**（点击显示后复制）

4. 左侧菜单 → **权限管理** → 开通以下权限：
   - `bitable:app` （多维表格读写）
   - `bitable:app:readonly`（多维表格只读，如果上面已有可不开）

5. 左侧菜单 → **权限管理** → **批量开通** → 确认

6. 左侧菜单 → **版本管理与发布** → **创建版本** → **发布**
   （企业自建应用发布后即可使用，无需审核）

### 第三步：部署 Cloudflare Worker 代理

#### 方式A：网页部署（最简单，推荐）

1. 注册/登录 [Cloudflare](https://dash.cloudflare.com/)（免费）
2. 左侧菜单 → **Workers & Pages** → **Create application** → **Create Worker**
3. 给 Worker 起名（如 `amap-proxy`）→ **Deploy**
4. 部署后点击 **Edit code**
5. 将 `proxy/worker.js` 的全部内容粘贴进去
6. 修改代码顶部的 4 个配置项：
   ```javascript
   const FEISHU_APP_ID = 'cli_xxxxxxxx';        // 第二步获取
   const FEISHU_APP_SECRET = 'xxxxxxxxxxxxxxxx';  // 第二步获取
   const BITABLE_APP_TOKEN = 'xxxxxxxxxxxxx';     // 第一步获取
   const BITABLE_TABLE_ID = 'tblxxxxxxxxxxx';     // 第一步获取
   ```
7. 点击 **Save and deploy**
8. 复制 Worker 地址（格式：`https://amap-proxy.你的子域.workers.dev`）

#### 方式B：命令行部署

```bash
cd proxy/
npx wrangler login
npx wrangler deploy
```

### 第四步：配置到评估页面

将 Worker 地址告诉我，或自行修改 `index.html` 中的：
```javascript
const DEFAULT_PROXY = 'https://amap-proxy.你的子域.workers.dev/api/submit';
```

也可以不改代码，直接在分享链接中加参数：
```
https://评估页面地址/?proxy=https://amap-proxy.你的子域.workers.dev/api/submit
```

### 验证

1. 访问 Worker 地址的 `/health` 端点，确认返回 `{"status":"ok"}`
2. 打开评估页面完成一次评估
3. 检查飞书群是否收到卡片通知
4. 检查飞书多维表格是否新增了一条记录

---

## 文件结构

```
amap-assessment/
├── index.html          # 评估页面（已配置双通道）
├── qrcode.png          # 二维码
├── proxy/
│   ├── worker.js       # Cloudflare Worker 代理代码
│   └── wrangler.toml   # 部署配置
└── SETUP.md            # 本文件
```
