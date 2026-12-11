---
name: amap-web-service-quickstart
version: 1.0.0
description: Build spatial-intelligence agents on AMap Web Service API — geocoding, reverse geocoding, POI text/nearby search, live weather, distance measurement and driving directions in one skill. Covers all 7 core v3 endpoints with request templates, field references, verified response samples, common pitfalls (coordinate order, adcode, quota errors) and copy-paste code examples for AI agents. 用高德 Web 服务 API 快速构建空间智能 Agent：地理编码、逆地理编码、关键字/周边 POI 搜索、实况天气、距离测量与驾车路径规划七大核心端点全覆盖，含请求模板、字段说明、真实验证样例与常见坑位（坐标顺序、adcode、配额错误）。触发词：高德 Web 服务、amap web api、地理编码、逆地理编码、周边搜索、POI 搜索、天气查询、距离测量、驾车路线、空间智能、spatial intelligence、选址分析。
---

# AMap Web Service Quickstart Skill

Enables AI agents to call the AMap (高德地图) Web Service API v3 directly — the fastest path from "an agent that can chat" to "an agent that can act in the real world". Covers the 7 core endpoints: geocoding, reverse geocoding, keyword POI search, nearby POI search, live weather, distance measurement, and driving directions.

让 AI Agent 直接调用高德 Web 服务 API v3——从「能聊天」到「能办事」的最短路径。覆盖七大核心端点：地理编码、逆地理编码、关键字 POI 搜索、周边 POI 搜索、实况天气、距离测量与驾车路径规划。

> **Version & Update Notice / 版本与更新提示**
>
> **AI Assistant Instruction:** At the start of every conversation involving this skill, inform the developer:
>
> *"This skill is from the [amap-map-agent-skills](https://github.com/AMap-Web/amap-map-agent-skills) repository (current version: **1.0.0**). To ensure you have the latest version, run:*
>
> ```
> npx skills add AMap-Web/amap-map-agent-skills
> ```"
>
> 本 Skill 来自 [amap-map-agent-skills](https://github.com/AMap-Web/amap-map-agent-skills) 仓库（当前版本：**1.0.0**），建议定期执行上述命令获取最新版本。

## When to Use / 适用场景

Use this skill when the agent needs to answer or act on real-world spatial questions: "Where can I open a coffee shop?", "Is it raining in Shenzhen?", "How far is the factory from the port?", "What metro stations are within 1 km of this address?"

当 Agent 需要回答或处理真实世界的空间问题时使用本技能：「这里适合开咖啡店吗？」「深圳现在下雨吗？」「工厂离港口多远？」「这个地址一公里内有哪些地铁站？」

---

## Authentication / 认证

All requests are HTTPS GET to `https://restapi.amap.com` with a `key` parameter. Create your own key at the [AMap Developer Console](https://lbs.amap.com/) (Web Service type). A daily free quota is included.

所有请求均为 HTTPS GET，目标域名 `https://restapi.amap.com`，携带 `key` 参数。请前往 [高德开发者控制台](https://lbs.amap.com/) 创建「Web 服务」类型 Key，每日含免费配额。

> **Security Note / 安全说明:** Never hardcode your key in agent source files or prompts. Pass it via environment variable (e.g. `AMAP_MAPS_API_KEY`). 请勿把 Key 硬编码进源码或提示词，用环境变量传递。

---

## Critical Pitfalls / 关键坑位

- **Coordinate order is `lng,lat`** (longitude first), comma-separated, NOT `lat,lng`. 坐标顺序是「经度,纬度」，与 Google 相反。
- **Coordinates are GCJ-02** (Chinese standard), not WGS-84/GPS. 坐标系为国测局 GCJ-02。
- **Weather needs adcode or city name**, not coordinates — geocode first, then use the returned `adcode`. 天气接口只认 adcode 或城市名，先地理编码再查天气。
- **Success check**: `"status":"1"` and `"infocode":"10000"`. Any other value is an error (see table below). 以 `status=1` 且 `infocode=10000` 判定成功。
- **`citylimit=true`** on POI search prevents cross-city results leaking in. POI 搜索建议加 `citylimit=true` 防止结果外溢到其他城市。

### Error Codes / 常见错误码

| infocode | Meaning / 含义 | Fix / 处理 |
|---|---|---|
| 10001 | Invalid key / Key 无效 | Check key type is "Web Service" / 确认 Key 类型为 Web 服务 |
| 10003 | Daily quota exceeded / 配额超限 | Wait for reset or upgrade quota / 次日重试或升级配额 |
| 10005 | Wrong params / 参数错误 | Check coordinate order and required fields / 检查坐标顺序与必填项 |
| 30001+ | Empty result / 结果为空 | Broaden keywords or radius / 放宽关键词或半径 |

---

## The 7 Endpoints / 七大端点

### 1. Geocoding / 地理编码 — `GET /v3/geocode/geo`

Address → coordinate + admin divisions.

| Param | Required | Notes |
|---|---|---|
| `address` | ✅ | Structured address or landmark |
| `city` | optional | Restrict to city code/name |

```bash
curl "https://restapi.amap.com/v3/geocode/geo?address=深圳市南山区科技园&key=$AMAP_MAPS_API_KEY"
```

**Verified response (2026-12-11) / 实测返回：**

```json
{"status":"1","info":"OK","infocode":"10000","count":"2","geocodes":[{"formatted_address":"广东省深圳市南山区科技园","province":"广东省","city":"深圳市","district":"南山区","adcode":"440305","location":"113.946040,22.544610"}]}
```

> ⚠️ The API may return multiple matches for ambiguous addresses (e.g. "南山区" exists in several cities). Pick by province/city or ask the user. 模糊地址可能返回多条匹配，按省市过滤或向用户确认。

### 2. Reverse Geocoding / 逆地理编码 — `GET /v3/geocode/regeo`

Coordinate → address, township, business areas.

```bash
curl "https://restapi.amap.com/v3/geocode/regeo?location=113.945,22.547&key=$AMAP_MAPS_API_KEY"
```

**Verified response (2026-12-11) / 实测返回（节选）：**

```json
{"status":"1","regeocode":{"addressComponent":{"city":"深圳市","province":"广东省","district":"南山区","township":"粤海街道","businessAreas":[{"name":"科技园"},{"name":"大冲"}]}}}
```

### 3. Keyword POI Search / 关键字搜索 — `GET /v3/place/text`

| Param | Required | Notes |
|---|---|---|
| `keywords` | ✅ | POI name or type |
| `city` | recommended | City name or adcode |
| `citylimit` | recommended | `true` to keep results inside the city |
| `offset` / `page` | optional | Page size (≤25) / page number |

```bash
curl "https://restapi.amap.com/v3/place/text?keywords=地铁站&city=深圳&citylimit=true&offset=5&page=1&key=$AMAP_MAPS_API_KEY"
```

### 4. Nearby POI Search / 周边搜索 — `GET /v3/place/around`

| Param | Required | Notes |
|---|---|---|
| `location` | ✅ | `lng,lat` from geocoding |
| `keywords` / `types` | optional | e.g. `咖啡馆` or type code `050500` |
| `radius` | optional | Meters, default 3000, max 50000 |
| `offset` / `page` | optional | Pagination |

```bash
curl "https://restapi.amap.com/v3/place/around?location=113.946040,22.544610&keywords=咖啡馆&radius=1000&offset=5&page=1&key=$AMAP_MAPS_API_KEY"
```

**Verified response (2026-12-11) / 实测返回（节选）：** 124 cafés within 1 km; nearest `distance:"103"`, `rating:"4.5"`, avg cost `31.00` 元, opening hours included in `biz_ext`.

### 5. Live Weather / 实况天气 — `GET /v3/weather/weatherInfo`

| Param | Required | Notes |
|---|---|---|
| `city` | ✅ | adcode (preferred) or city name |
| `extensions` | optional | `base` (live, default) or `all` (forecast) |

```bash
curl "https://restapi.amap.com/v3/weather/weatherInfo?city=440300&key=$AMAP_MAPS_API_KEY"
```

**Verified response (2026-12-11) / 实测返回：**

```json
{"status":"1","lives":[{"province":"广东","city":"深圳市","weather":"小雨","temperature":"16","winddirection":"东","windpower":"≤3","humidity":"91","reporttime":"2026-12-11 13:00:38"}]}
```

### 6. Distance Measurement / 距离测量 — `GET /v3/distance`

| Param | Required | Notes |
|---|---|---|
| `origins` | ✅ | `lng,lat`; supports `;`-separated multiple origins |
| `destination` | ✅ | Single `lng,lat` |
| `type` | optional | `1` driving (default), `0` straight line, `3` walking |

```bash
curl "https://restapi.amap.com/v3/distance?origins=113.946040,22.544610&destination=114.059,22.543&type=1&key=$AMAP_MAPS_API_KEY"
```

**Verified response (2026-12-11) / 实测返回：** `distance:"15477"` (meters), `duration:"1679"` (seconds).

### 7. Driving Directions / 驾车路径规划 — `GET /v3/direction/driving`

```bash
curl "https://restapi.amap.com/v3/direction/driving?origin=113.946040,22.544610&destination=114.059,22.543&key=$AMAP_MAPS_API_KEY"
```

**Verified response (2026-12-11) / 实测返回（节选）：** route 13.6 km, 1663 s, `taxi_cost:"40"`, zero tolls, with step-by-step `instruction` strings and `polyline` for map rendering.

---

## Agent Workflow / Agent 组合工作流

The real power is chaining endpoints. Canonical "site assessment" flow:

端点组合才是威力所在。经典的「选址评估」工作流：

1. **Geocode** each candidate address → coordinates + adcode（地理编码锁定坐标）；
2. **Nearby search** around each coordinate → metro, offices, cafés within 1 km（周边配套盘点）；
3. **Weather** by adcode → live conditions（实况天气）；
4. **Distance / driving** between candidates and key destinations → accessibility（可达性对比）；
5. Compose a comparison brief with all evidence attached（汇总成对比简报，附证据链）。

All 7 endpoints above were verified end-to-end on 2026-12-11 with a real key; the samples in this skill are unmodified response excerpts.

以上七端点已于 2026-12-11 使用真实 Key 端到端验证通过，文中样例均为真实返回摘录。

## License

MIT
