# 多号码相同轨迹检测方法详解

## 核心问题
**如何发现多个手机号码走了相同或相似的轨迹？**

---

## 三种检测方法对比

| 方法 | 严格程度 | 适用场景 | 时间复杂度 |
|------|---------|---------|-----------|
| **方法1: 精确轨迹匹配** | ⭐⭐⭐⭐⭐ | 发现完全同步移动的号码（如被控制的手机） | 中 |
| **方法2: 时间窗口匹配** | ⭐⭐⭐⭐ | 发现在相近时间走相同路线的号码（如同行人员）| 高 |
| **方法3: 相似轨迹聚类** | ⭐⭐⭐ | 发现轨迹高度重叠的号码群（如经常活动区域相同）| 低 |

---

## 方法1: 精确轨迹匹配 🎯

### 核心思路
找出访问**完全相同基站序列**的号码组（不考虑时间）

### 算法步骤
```
1. 为每个号码构建轨迹序列
   号码A: [基站1 → 基站2 → 基站3 → 基站4]
   号码B: [基站1 → 基站2 → 基站3 → 基站4]
   号码C: [基站1 → 基站5 → 基站3 → 基站4]

2. 生成轨迹指纹（字符串化）
   号码A: "BS001->BS002->BS003->BS004"
   号码B: "BS001->BS002->BS003->BS004"  ✅ 与A相同
   号码C: "BS001->BS005->BS003->BS004"  ❌ 与A不同

3. 按指纹分组
   组1: [号码A, 号码B]  ← 完全相同轨迹
   组2: [号码C]
```

### Cypher实现关键点
```cypher
// 步骤1: 按时间排序收集每个号码的基站访问序列
MATCH (p:Phone)-[v:VISITED]->(b:BaseStation)
WITH p.number AS phone, 
     collect(b.id) AS trajectory_sequence
ORDER BY v.timestamp

// 步骤2: 生成轨迹指纹
WITH phone, 
     apoc.text.join(trajectory_sequence, '->') AS trajectory_fingerprint

// 步骤3: 按指纹分组，找出≥3个号码的组
WITH trajectory_fingerprint, collect(phone) AS phones
WHERE size(phones) >= 3
RETURN trajectory_fingerprint, phones
```

### 示例输出
```
轨迹组1:
  指纹: "BS001->BS005->BS012->BS023"
  号码: [13800138000, 13800138001, 13800138002]
  号码数: 3
  基站数: 4

轨迹组2:
  指纹: "BS100->BS101->BS102"
  号码: [13900139000, 13900139001, 13900139002, 13900139003]
  号码数: 4
  基站数: 3
```

### 适用场景
- ✅ 发现使用自动化脚本控制的手机群
- ✅ 识别货运车辆上携带的多个手机
- ✅ 检测欺诈团伙使用的设备

---

## 方法2: 时间窗口轨迹匹配 ⏰

### 核心思路
找出在**相近时间**访问**相同基站序列**的号码组

### 算法步骤
```
1. 定义时间窗口（如2小时）

2. 在每个时间窗口内，找出访问相同基站的号码
   时间窗口: 2024-01-01 08:00-10:00
   基站001: [号码A(08:05), 号码B(08:07), 号码C(08:10)]
   基站002: [号码A(08:30), 号码B(08:32), 号码C(09:00)]

3. 构建每个号码在该时间窗口的轨迹
   号码A: [基站001(08:05) → 基站002(08:30)]
   号码B: [基站001(08:07) → 基站002(08:32)]
   号码C: [基站001(08:10) → 基站002(09:00)]

4. 对比轨迹序列，找出相同的
   发现：号码A、B、C在08:00-10:00走了相同路线
```

### 时间窗口的作用
```
不考虑时间:
  号码A: 2024-01-01访问[BS1→BS2→BS3]
  号码B: 2024-01-05访问[BS1→BS2→BS3]
  → 不算同轨迹（时间差太大）

考虑时间窗口(2小时):
  号码A: 08:00-10:00访问[BS1→BS2→BS3]
  号码B: 08:10-10:05访问[BS1→BS2→BS3]
  → 算同轨迹 ✅
```

### Cypher实现关键点
```cypher
// 为每条访问记录分配时间窗口
WITH p.number AS phone,
     b.id AS station,
     datetime.truncate('hour', v.timestamp, {hour: 2}) AS time_window

// 在同一时间窗口内聚合轨迹
WITH time_window, phone, collect(station) AS trajectory
WHERE size(trajectory) >= 3

// 生成轨迹模式并分组
WITH time_window, 
     apoc.text.join(trajectory, '->') AS trajectory_pattern,
     collect(phone) AS phones
WHERE size(phones) >= 3
RETURN time_window, trajectory_pattern, phones
```

### 示例输出
```
时间窗口: 2024-01-01 08:00-10:00
轨迹模式: "BS001->BS005->BS012"
号码组: [13800138000, 13800138001, 13800138002]
详细信息:
  - 号码13800138000: 08:05开始, 09:30结束
  - 号码13800138001: 08:12开始, 09:35结束
  - 号码13800138002: 08:20开始, 09:42结束
```

### 适用场景
- ✅ 发现同行人员（朋友、同事、家人）
- ✅ 追踪目标的跟踪者
- ✅ 识别团队活动（如快递员、销售团队）

---

## 方法3: 相似轨迹聚类 📊

### 核心思路
计算号码之间的**轨迹相似度**，使用聚类算法分组

### 算法步骤
```
1. 计算号码对之间的Jaccard相似度
   
   号码A访问基站: {BS1, BS2, BS3, BS4, BS5}
   号码B访问基站: {BS1, BS2, BS3, BS6, BS7}
   
   交集: {BS1, BS2, BS3} = 3个
   并集: {BS1, BS2, BS3, BS4, BS5, BS6, BS7} = 7个
   
   相似度 = 3/7 = 0.43

2. 筛选高相似度的号码对（如≥0.7）
   
   号码A ↔ 号码B: 0.43 ❌
   号码A ↔ 号码C: 0.85 ✅
   号码A ↔ 号码D: 0.92 ✅
   号码C ↔ 号码D: 0.78 ✅

3. 构建相似度网络图
   
        A ---0.85--- C
        |           /
      0.92       0.78
        |       /
        D -----

4. 使用社区检测算法聚类
   
   簇1: {A, C, D}  ← 高度相似轨迹群
   簇2: {E, F, G}
```

### Jaccard相似度公式
```
Jaccard(A, B) = |A ∩ B| / |A ∪ B|

举例:
  A访问: [BS1, BS2, BS3, BS4]
  B访问: [BS2, BS3, BS4, BS5]
  
  交集: {BS2, BS3, BS4} = 3
  并集: {BS1, BS2, BS3, BS4, BS5} = 5
  相似度: 3/5 = 0.6
```

### Cypher实现关键点
```cypher
// 步骤1: 找出号码对的共同访问基站
MATCH (p1:Phone)-[:VISITED]->(b:BaseStation)<-[:VISITED]-(p2:Phone)
WHERE p1.number < p2.number
WITH p1, p2, collect(DISTINCT b.id) AS common_stations

// 步骤2: 获取每个号码的所有访问基站
MATCH (p1)-[:VISITED]->(b1:BaseStation)
WITH p1, p2, common_stations, collect(DISTINCT b1.id) AS p1_stations

MATCH (p2)-[:VISITED]->(b2:BaseStation)
WITH p1.number AS phone1,
     p2.number AS phone2,
     common_stations,
     p1_stations,
     collect(DISTINCT b2.id) AS p2_stations

// 步骤3: 计算Jaccard相似度
WITH phone1, phone2,
     size(common_stations) AS intersection,
     size(p1_stations + [x IN p2_stations WHERE NOT x IN p1_stations]) AS union
WITH phone1, phone2,
     toFloat(intersection) / union AS similarity
WHERE similarity >= 0.7
RETURN phone1, phone2, similarity
```

### Python聚类代码
```python
import networkx as nx
from networkx.algorithms import community

# 构建相似度网络
G = nx.Graph()
for _, row in similarity_df.iterrows():
    G.add_edge(row['phone1'], row['phone2'], weight=row['similarity'])

# 贪心模块化社区检测
communities = community.greedy_modularity_communities(G, weight='weight')

# 输出结果
for i, comm in enumerate(communities):
    if len(comm) >= 3:  # 至少3个号码
        print(f"簇{i}: {list(comm)}")
```

### 示例输出
```
相似度网络 (前10对):
  13800138000 ↔ 13800138001: 0.92
  13800138000 ↔ 13800138002: 0.87
  13800138001 ↔ 13800138002: 0.91
  13800138003 ↔ 13800138004: 0.85
  ...

检测到的轨迹簇:
  簇1: [13800138000, 13800138001, 13800138002]
       - 平均相似度: 0.90
       - 共同访问: 15个基站
       
  簇2: [13800138003, 13800138004, 13800138005, 13800138006]
       - 平均相似度: 0.82
       - 共同访问: 12个基站
```

### 适用场景
- ✅ 发现活动范围相似的人群（如同一小区居民）
- ✅ 识别工作区域重叠的用户（如同一商圈的商户）
- ✅ 分析客户群体的活动模式

---

## 三种方法的实际应用对比

### 案例：5个手机号码的轨迹

```
号码A: [BS1→BS2→BS3→BS4→BS5] (08:00-10:00)
号码B: [BS1→BS2→BS3→BS4→BS5] (08:05-10:05)
号码C: [BS1→BS2→BS3→BS4→BS5] (14:00-16:00)
号码D: [BS1→BS2→BS3→BS6→BS7] (08:10-10:10)
号码E: [BS1→BS2→BS8→BS9→BS10] (08:00-10:00)
```

### 方法1结果：精确匹配
```
✅ 组1: [A, B, C]
   - 轨迹: BS1→BS2→BS3→BS4→BS5
   - 分析: 完全相同的轨迹序列
```

### 方法2结果：时间窗口匹配 (窗口=2小时)
```
✅ 组1: [A, B]
   - 时间窗口: 08:00-10:00
   - 轨迹: BS1→BS2→BS3→BS4→BS5
   - 分析: 同时走了相同路线

❌ 号码C不在此组
   - 原因: 虽然轨迹相同，但时间窗口不同(14:00-16:00)
```

### 方法3结果：相似度聚类 (阈值=0.6)
```
✅ 簇1: [A, B, C, D]
   - A-B相似度: 1.0 (完全相同)
   - A-C相似度: 1.0 (完全相同)
   - A-D相似度: 0.6 (5个基站中3个相同)
   - 分析: 轨迹高度重叠

✅ 簇2: [A, B, E]
   - A-E相似度: 0.4 (5个基站中2个相同)
   - 如果阈值降到0.4，E也会被包含
```

---

## 参数调优建议

### 方法1: 精确匹配
| 参数 | 推荐值 | 说明 |
|------|--------|------|
| `min_phones` | 3-5 | 最少号码数，太小会有噪音 |
| `min_stations` | 3-5 | 最少基站数，太小意义不大 |

**调优策略:**
- 如果结果太少 → 降低 `min_phones` 或 `min_stations`
- 如果结果太多 → 提高阈值，过滤短轨迹

### 方法2: 时间窗口匹配
| 参数 | 推荐值 | 说明 |
|------|--------|------|
| `time_window_hours` | 1-4 | 时间窗口大小 |
| `min_phones` | 3-5 | 最少号码数 |
| `min_stations` | 3-5 | 最少基站数 |

**调优策略:**
- **追踪场景**: `time_window_hours=1-2` (严格)
- **团队活动**: `time_window_hours=4-8` (宽松)
- **日常通勤**: `time_window_hours=24` (按天分析)

### 方法3: 相似度聚类
| 参数 | 推荐值 | 说明 |
|------|--------|------|
| `similarity_threshold` | 0.5-0.8 | Jaccard相似度阈值 |
| `min_cluster_size` | 3-5 | 最小簇大小 |

**调优策略:**
- **高精度**: `threshold=0.8+` (只找高度相似)
- **探索性分析**: `threshold=0.5-0.6` (发现潜在关联)
- **大范围筛查**: `threshold=0.3-0.4` (包含弱关联)

---

## 性能优化技巧

### 1. 索引优化
```cypher
// 必须创建的索引
CREATE INDEX phone_visited_idx FOR ()-[r:VISITED]-() ON (r.timestamp);
CREATE INDEX base_station_id_idx FOR (b:BaseStation) ON (b.id);
```

### 2. 批处理大数据
```python
# 分时间段处理
time_ranges = [
    ('2024-01-01', '2024-01-07'),
    ('2024-01-08', '2024-01-14'),
    # ...
]

for start, end in time_ranges:
    results = analyzer.find_time_based_trajectory_groups(
        time_window_hours=2,
        time_range=(start, end)
    )
```

### 3. 采样策略
```cypher
// 先对热门基站进行分析（数据量小）
MATCH (b:BaseStation)<-[v:VISITED]-(p:Phone)
WITH b, count(v) AS visit_count
WHERE visit_count >= 100  // 只分析热门基站
ORDER BY visit_count DESC
LIMIT 50
```

---

## 完整使用示例

```python
from telecom_analyzer import TelecomTrajectoryAnalyzer

# 初始化
analyzer = TelecomTrajectoryAnalyzer(
    uri="bolt://localhost:7687",
    username="neo4j",
    password="password"
)

# ========== 场景1: 发现欺诈团伙 ==========
# 使用精确匹配，找出完全同步的手机
fraud_groups = analyzer.find_multi_phone_same_trajectory(
    min_phones=3,
    min_stations=5  # 较高阈值，避免误报
)

print("可疑团伙:", fraud_groups)

# ========== 场景2: 追踪目标的跟踪者 ==========
# 使用时间窗口匹配
stalkers = analyzer.find_time_based_trajectory_groups(
    time_window_hours=1,  # 严格的1小时窗口
    min_phones=2,         # 2个号码即可
    min_stations=4        # 至少4个共同基站
)

print("潜在跟踪:", stalkers)

# ========== 场景3: 客户群体分析 ==========
# 使用相似度聚类
_, customer_clusters = analyzer.find_similar_trajectory_clusters(
    similarity_threshold=0.6,
    min_cluster_size=10
)

print("客户群体:", customer_clusters)

analyzer.close()
```

---

## 总结对比表

| 维度 | 方法1: 精确匹配 | 方法2: 时间窗口 | 方法3: 相似度聚类 |
|------|----------------|----------------|------------------|
| **检测目标** | 完全相同轨迹 | 同时同地轨迹 | 高度重叠轨迹 |
| **时间考虑** | ❌ 不考虑 | ✅ 严格考虑 | ❌ 不考虑 |
| **计算复杂度** | 低 | 高 | 中 |
| **误报率** | 低 | 中 | 高 |
| **适用数据量** | 大 | 中 | 小-中 |
| **典型应用** | 欺诈检测 | 跟踪分析 | 群体画像 |

---

## 推荐使用策略

```
1. 初步筛查 → 方法3 (快速发现大量关联)
2. 精确追踪 → 方法2 (时间+空间双重验证)
3. 证据确认 → 方法1 (最严格的匹配)
```

综合使用三种方法，可以实现从**粗筛到细查**的完整分析流程！