---
name: date-location-planner
description: 约会地点推荐对话助手。通过询问双方位置、偏向策略和约会偏好，用百度地图真实数据推荐最佳约会地点并规划路线。适用于用户需要帮自己或朋友推荐约会地点的场景。
usage: |
  当用户需要推荐约会地点时激活此 Skill。
  典型触发语：「推荐约会地点」「找个约会的地方」「约会去哪」「帮我安排约会路线」等。
  激活后按下面流程执行。
---

# 约会地点推荐 Skill

## 核心能力

通过百度地图服务（`baidu-ai-map` skill 提供的 API），基于双方真实地理位置推荐约会地点并规划路线。

**功能流程：**
1. 获取用户 A 和用户 B 的位置（地址或地标）
2. 确定约会地点偏向策略：折中 / 离 A 近 / 离 B 近
3. 选择约会类型偏好（可选多个）
4. 调用百度地图 **地理编码 API** 获取双方精确坐标
5. 调用百度地图 **Place API** 在目标区域搜索匹配地点
6. 综合评分和距离排序，返回 1-3 个推荐地点（含名称、地址、坐标、推荐理由）
7. 调用百度地图 **公交路线规划 API**，分别计算 A 和 B 到目的地的时间和路线

---

## API 凭证

从 `~/.openclaw/workspace/.env` 读取：
- `BAIDU_AK`：7edltr8Ks0Nqaw4RfK7avH4GF7aq6Kvm
- `BAIDU_MAP_AUTH_TOKEN`：sk-ap-6IQVOtfoddyMKySoxjLGYXyCasonRc3fIqebTUbeY0gQgl8hplJ9SB3ArefSZ4Aj

---

## 对话流程（必须按顺序执行）

### Step 1：收集信息

向用户依次询问以下信息，**每次只问一个**，等用户回复后再问下一个：

1. **A 的位置**：用户 A 在哪个城市/地点？（如"北京石景山古城"）
2. **B 的位置**：用户 B 在哪个城市/地点？（如"北京望京南"）
3. **偏向策略**：
   - 「折中位置」— 两人路程均衡
   - 「离 A 近一点」— A 少走路
   - 「离 B 近一点」— B 少走路
   （用户未选时默认「折中位置」）
4. **约会偏好**（可多选）：
   - 🌿 轻松日常款：商场逛街 / 奶茶咖啡店 / 小吃街 / 公园散步 / 酒吧谈心
   - 💕 甜蜜浪漫款：看电影 / 西餐厅 / 江边湖边看日落 / 夜景天台观景
   - 🎮 好玩互动款：密室逃脱 / 电玩城 / DIY手工 / 剧本杀 / 卡丁车 / 轮滑射箭 / 棋牌桌游

---

### Step 2：获取坐标

调用百度地图 Geocoding API 获取双方坐标：

**API 端点**：`GET https://api.map.baidu.com/geocoding/v3/`

**请求参数**：
```
address={地址}
ak={BAIDU_AK}
output=json
```

**Node.js 示例**：
```javascript
async function geocode(address) {
  const res = await fetch(
    `https://api.map.baidu.com/geocoding/v3/?address=${encodeURIComponent(address)}&ak=${BAIDU_AK}&output=json`
  );
  const data = await res.json();
  if (data.status === 0 && data.result) {
    return {
      lat: data.result.location.lat,
      lng: data.result.location.lng
    };
  }
  return null;
}
```

**注意**：必须先 geocode 获取坐标后才能搜索地点，**禁止用假数据或预设坐标代替**。

---

### Step 3：计算目标区域

根据偏向策略计算目标坐标：

| 策略 | 计算方式 |
|---|---|
| 折中位置 | `(latA + latB) / 2`, `(lngA + lngB) / 2` |
| 离 A 近 | `latA * 0.7 + latB * 0.3`, `lngA * 0.7 + lngB * 0.3` |
| 离 B 近 | `latA * 0.3 + latB * 0.7`, `lngA * 0.3 + lngB * 0.7` |

---

### Step 4：搜索地点

调用百度地图 Place API v2，在目标坐标 **8km 半径**内搜索每个偏好类型：

**API 端点**：`GET https://api.map.baidu.com/place/v2/search`

**请求参数**：
```
query={偏好关键词}
location={目标lat},{目标lng}
radius=8000
region={城市名，如"北京"}
output=json
ak={BAIDU_AK}
```

**Node.js 示例**：
```javascript
async function searchPlaces(query, lat, lng, region) {
  const res = await fetch(
    `https://api.map.baidu.com/place/v2/search?query=${encodeURIComponent(query)}&location=${lat},${lng}&radius=8000&region=${encodeURIComponent(region)}&output=json&ak=${BAIDU_AK}`
  );
  const data = await res.json();
  if (data.status === 0 && data.results) {
    return data.results.map(r => ({
      name: r.name,
      address: r.address,
      province: r.province,
      city: r.city,
      area: r.area,
      location: r.location,
      uid: r.uid,
      overall_rating: r.overall_rating || null
    }));
  }
  return [];
}
```

**重要约束**：
- 每个偏好类型单独发起请求
- 用 `uid` 去重，禁止返回重复地点
- 结果必须来自真实 API 搜索，**禁止使用预设 mock 数据**
- 如果 API 返回空结果，明确告知用户"该偏好在本区域未找到结果，请尝试其他偏好"

---

### Step 5：排序与选择

对所有搜索结果按以下规则排序：

1. 计算每个地点到目标坐标的 **Haversine 距离**（单位：km）
2. 综合得分 = `评分（无则默认4.0）- 距离 * 2`
3. 按综合得分降序排列，返回 **Top 3** 推荐地点

**Haversine 距离公式**：
```javascript
function haversineDistance(lat1, lng1, lat2, lng2) {
  const R = 6371;
  const dLat = (lat2 - lat1) * Math.PI / 180;
  const dLng = (lng2 - lng1) * Math.PI / 180;
  const a = Math.sin(dLat/2)**2 + Math.cos(lat1*Math.PI/180)*Math.cos(lat2*Math.PI/180)*Math.sin(dLng/2)**2;
  return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
}
```

---

### Step 6：输出推荐结果

每个推荐地点必须包含以下信息，**逐条展示**：

```
📍 [地点名称]
⭐ 评分：[评分]（无评分时显示"暂无评分"）
🏙️ 地址：[省份]-[城市]-[区域]-[具体街道]
📌 坐标：[lat], [lng]（小数点后6位）
💡 推荐理由：[一句话说明，如：位于折中位置附近，评分高，氛围适合约会]
```

---

### Step 7：路线规划

对每个推荐地点，分别调用百度地图 **公交路线规划 API**，计算 A 和 B 到目的地的时间：

**API 端点**：`GET https://api.map.baidu.com/direction/v2/transit`

**请求参数**：
```
origin={latA},{lngA}
destination={destLat},{destLng}
ak={BAIDU_AK}
```

**Node.js 示例**：
```javascript
async function getTransitRoute(from, to) {
  const res = await fetch(
    `https://api.map.baidu.com/direction/v2/transit?origin=${from.lat},${from.lng}&destination=${to.lat},${to.lng}&ak=${BAIDU_AK}`
  );
  const data = await res.json();
  if (data.status === 0 && data.result && data.result.routes) {
    const route = data.result.routes[0];
    return {
      duration: Math.round(route.duration / 60), // 分钟
      distance: Math.round(route.distance / 1000), // 公里
      scheme: route.scheme?.[0]?.instruction?.replace(/<[^>]+>/g, '')?.slice(0, 40) || '公交/地铁换乘'
    };
  }
  return null;
}
```

**输出格式**：
```
🗺️ 双方到达路线：
👤 A（从[位置A]出发）：
   🚇 [路线描述] | 约[N]分钟 | [M]公里
👤 B（从[位置B]出发）：
   🚇 [路线描述] | 约[N]分钟 | [M]公里
```

如果路线 API 调用失败（返回 null），**明确告知用户**"路线规划服务暂不可用，建议使用百度地图 App 规划具体路线"，而不是返回假数据。

---

## 约会偏好 → 搜索关键词映射

| 偏好选项 | 搜索关键词 |
|---|---|
| 商场逛街 | 商场 购物中心 |
| 奶茶咖啡店 | 咖啡厅 奶茶店 |
| 小吃街 | 小吃街 美食街 |
| 公园散步 | 公园 城市公园 |
| 酒吧谈心 | 酒吧 清吧 |
| 看电影 | 电影院 |
| 西餐厅 | 西餐厅 牛排馆 |
| 江边湖边看日落 | 湖边 江边 河边 |
| 夜景天台观景 | 天台 观景台 夜景 |
| 密室逃脱 | 密室逃脱 |
| 电玩城 | 电玩城 游戏厅 |
| DIY手工 | DIY手工商店 陶艺 手工坊 |
| 剧本杀 | 剧本杀 推理馆 |
| 卡丁车 | 卡丁车馆 |
| 轮滑射箭 | 轮滑馆 射箭馆 |
| 棋牌桌游 | 棋牌室 桌游吧 |

---

## 输出规范

1. **所有数据必须来自真实 API 调用**，不允许编造地点名称、坐标、评分、地址
2. **地点地址格式**：`[省份]-[城市]-[区域]-[具体街道/门牌号]`
3. **坐标格式**：保留小数点后 6 位，如 `39.913414, 116.197076`
4. **推荐理由**：必须根据该地点的真实特点生成，一句话即可
5. **路线信息**：如 API 失败必须告知用户，不返回伪造路线

---

## 错误处理

| 情况 | 处理方式 |
|---|---|
| geocode 返回 null | 提示用户「无法找到该地址，请尝试更详细的地址或附近地标」 |
| 某偏好搜索无结果 | 跳过该偏好，明确告知用户「[偏好]在附近暂无结果，请尝试其他类型」 |
| 路线规划失败 | 告知用户「路线规划暂不可用，建议使用百度地图 App」 |
| 用户未选策略 | 默认使用「折中位置」 |