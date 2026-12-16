# ⚡ Amazon Ops Agent — Amazon 运营官(SP-API 直连)

> **Adventure Retail Agent 平台系列** · 让 AI 运营官**直接操作**你的 Amazon 店铺

**一句话**:Amazon 渠道全运营,SP-API 直连——查价/改价/查库存/改库存/查订单/查 Listing **agent 直接调平台 API**(写操作过审批升级协议),配套 21 模块通用运营 SOP。

**系列仓库**:[amazon-ops-agent](https://github.com/Hdhaidong/amazon-ops-agent)(本仓) · [walmart-ops-agent](https://github.com/Hdhaidong/walmart-ops-agent) · [wayfair-ops-agent](https://github.com/Hdhaidong/wayfair-ops-agent) · [target-ops-agent](https://github.com/Hdhaidong/target-ops-agent) · [homedepot-ops-agent](https://github.com/Hdhaidong/homedepot-ops-agent)

---

## 平台画像

| 项 | 内容 |
|---|---|
| 模式 | 3P Marketplace + **FBA**(Fulfillment by Amazon) |
| 品牌 | **Brand Registry** → A+ Content / 品牌旗舰店 |
| 广告 | **SP**(Sponsored Products) / **SB**(Sponsored Brands) / **SD**(Sponsored Display) |
| 费用 | 佣金 8-15% 按类目 + FBA 费用 + 月租 $39.99(Professional) |
| 退货 | FBA 由 Amazon 处理,FBM 卖家自处理 |
| 知识源 | skills/amazon-ops(21 模块完整 SOP) |

---

## 这个 Agent 能做什么

### 直连操作(SP-API,配凭据后真实生效)

| 工具 | 操作 | 治理 |
|---|---|---|
| `amazon_get_price` | 按 ASIN 查价格 | 读,免审 |
| `amazon_set_price` | **改价格** | **审批升级协议**(首拒→原样重试→人工) |
| `amazon_get_inventory` | 查 FBA 库存(可售+预留) | 读,免审 |
| `amazon_set_inventory` | **改库存**(FBA/FBM) | **审批升级协议** |
| `amazon_get_orders` | 查未发货订单 | 读,免审 |
| `amazon_get_listings` | 查全部在售 Listing | 读,免审 |

### 运营任务(21 模块通用 SOP 的 Amazon 实例)

| 模块 | Amazon 落法 |
|---|---|
| B 上架内容 | 标题/五点/A+ Content/关键词(Search Terms) |
| C 履约 | FBA 补货计划 / IPI 分数维护 / 库存限制管理 |
| E 增长 | SP/SB/SD 投放策略与 ACOS 优化 / 大促提报 |
| D 日常 | Review 跟踪 / 差评应对 / 账号健康(ODR) |
| F 报表 | 销售/广告/库存/利润 周报 |

---

## 治理(取代运营但闸门仍在)

```
你说: "把 LED-FLOOD-50W 调到 $27.99"
  ↓ amazon_set_price
[第 1 次] 审批闸 → 拒绝 + 提示"原样重试可触发人工确认"
  ↓ 原样重试(同一工具+同一参数)
[第 2 次] → 人工确认框 → 你点头
  ↓ SP-API PATCH → Amazon 价格真改
  ↓ 审计留痕 + 决策审查捕获
```

- **新参数 = 新握手**:改价 $27.99 过审后,再改 $25.99 再次首拒
- **调价幅度 >±20%**:agent 先输出影响分析再执行
- **全量审计**:谁/何时/改了什么/谁批的,JSONL 可回放

---

## 快速开始

### 1. 部署内核([Adventure Retail Agent](https://github.com/Hdhaidong/adventureretail-agent))

### 2. 配置 SP-API 凭据(Amazon Developer Console,~30 分钟)

```bash
AR_SPAPI_REFRESH_TOKEN=Atzr|...
AR_SPAPI_CLIENT_ID=amzn1.application-oa2-client....
AR_SPAPI_CLIENT_SECRET=amzn1.oa2-cs.v1....
AR_SPAPI_SELLER_ID=A1XXXXXXX
# 可选:
AR_SPAPI_MARKETPLACE_ID=ATVPDKIKX0DER   # 缺省 US
AR_SPAPI_REGION=na                       # na/eu/fe
```

### 3. 挂载 agent 并验证

```ts
import { amazonOpsAgent } from './agent/amazon-ops.ts'
const kernel = await createNativeKernelApp({ agents: [amazonOpsAgent] })
```

验证:`GET /api/amazon-spapi` → `{"configured":true,"tools":[六件]}`
未配凭据时:`{"configured":false,"missing":[...四件套名]}` — 诚实降级,不伪装可用。

### 4. 对话即运营

```
你: 查一下 ASIN B0ABC12345 现在什么价格
AI: → amazon_get_price → $29.99

你: 竞品降到 $27 了,我们把价格也调到 $26.99
AI: → 影响分析(利润率变化) → amazon_set_price → 审批确认 → 真改
```

---

## 技术架构

```
agent(amazon-ops.ts)           业务仓 AgentDefinition
  → amazon-spapi-native        SP-API 连接器(LWA 认证+六操作+审批闸)
    → LWA token                api.amazon.com/auth/o2/token(1h 自动刷新+缓存)
    → SP-API                   sellingpartnerapi-na.amazon.com
```

- 连接器 transport 可注入(测试离线,18 项 mock 断言全绿)
- LWA 凭据零密文入日志

---

## License

MIT © 2026 Adventureretail
