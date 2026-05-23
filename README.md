# 💕 约会地点推荐

基于百度地图真实 API 数据，为两人推荐最佳约会地点并规划公交路线的 Skill。

## 📦 内容

```
date-location-planner/
├── SKILL.md          # OpenClaw Skill 配置（对话流程 + API 调用规范）
├── date-planner.html # 可直接在浏览器打开的 H5 页面版本
├── vercel.json       # Vercel 静态部署配置
└── README.md         # 本文件
```

## 🔧 Skill 配置（OpenClaw）

### 安装

将 `SKILL.md` 复制到 OpenClaw 的 skills 目录：

```bash
# OpenClaw 默认 skills 目录
cp SKILL.md ~/.agents/skills/date-location-planner/SKILL.md
```

### 依赖

需要在 `~/.openclaw/workspace/.env` 中配置百度地图 API 凭证：

```env
BAIDU_AK=你的服务端AK
BAIDU_MAP_AUTH_TOKEN=你的AgentPlan Token
```

### 对话流程

1. 输入用户 A 的位置（地址或地标）
2. 输入用户 B 的位置
3. 选择偏向策略：折中位置 / 离 A 近 / 离 B 近
4. 选择约会偏好类型（可多选）
5. 自动调用百度地图 API 获取真实数据，推荐最佳地点
6. 分别规划 A 和 B 的公交路线

---

## 🌐 H5 独立使用版

✅ **H5 页面已可直接使用**。

`date-planner.html` 可以直接在浏览器打开，无需 OpenClaw。当前版本已修复百度地图 JS API 在部分浏览器环境中的跨域（CORS）和加载问题，改为使用百度地图 Web Service + JSONP 完成地理编码、地点搜索和路线规划。

线上地址：https://date-location-planner.vercel.app

### 本次 H5 更新

- 地点搜索和路线规划恢复可用。
- 「离 A 近一点 / 离 B 近一点」会优先在对应用户附近搜索。
- 对候选地点按真实路线时间二次排序，避免出现“离 A 近”但 A 过去很久的推荐。
- 推荐卡片展示 A/B 的距离或路线时间。
- API 异常时会显示明确提示，并提供降级结果。
- 增加 Vercel 根路径部署配置，线上打开站点即可进入 H5 页面。

---

## 🔑 API 申请

### 百度地图服务端 AK（必需）

1. 前往 [百度地图开放平台](https://lbsyun.baidu.com)
2. 注册账号 → 创建应用 → 类型选择「服务端」
3. 获取 AK，用于地理编码、地点搜索、公交路线规划

### 百度地图 Agent Plan Token（可选，用于语义化搜索）

1. 前往 [百度地图 Agent Plan](https://lbs.baidu.com/apiconsole/agentplan)
2. 申请开通后获取 SK Token

---

## 📊 对比：Skill vs 普通 AI

| 维度 | Skill（百度地图） | 普通 AI |
|---|---|---|
| 地点真实性 | ✅ 真实 API 返回 | ❌ 可能编造 |
| 路线可执行性 | ✅ 实时公交数据 | ❌ 可能幻想 |
| 坐标精度 | ✅ 小数点后6位 | ❌ 模糊描述 |
| 理解灵活性 | ❌ 机械匹配 | ✅ 自然语义 |
| 多轮推理 | ❌ 流程固定 | ✅ 上下文连贯 |

---

## 💡 使用示例

**对话版（OpenClaw）：**
> 用户：推荐约会地点
> 助手：A 在哪里？
> 用户：北京石景山金安桥
> 助手：B 在哪里？
> 用户：北京望京
> 助手：选择折中位置还是离你近？
> 用户：折中位置
> 助手：喜欢什么类型？
> 用户：商场逛街
> 助手：推荐北京华宇时尚购物中心（折中位置），路线规划中...

**H5 版（浏览器）：**
直接在浏览器打开 `date-planner.html` 即可使用完整的 5 步流程界面。

---

## 📄 License

MIT
