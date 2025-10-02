# 话单数据Neo4j导入与社交网络轨迹分析完整方案

## 一、项目概述

### 1.1 目标
- 使用APOC将大量话单数据导入Neo4j
- 利用Python GDS包进行社交网络分析
- 通过图算法发现同轨迹的号码（共同出现在相同基站/位置）

### 1.2 技术栈
- Neo4j 4.4+ (推荐5.x)
- APOC插件
- Python 3.8+
- graphdatascience库
- neo4j-driver

### 1.3 数据模型设计思路
```
(Phone:电话号码) -[:CONNECTED_TO]-> (BaseStation:基站)
(Phone) -[:HAS_DEVICE]-> (Device:设备IMEI)
(Phone) -[:HAS_IMSI]-> (IMSI:IMSI)
(BaseStation) -[:LOCATED_AT]-> (Location:位置)
```

---

## 二、环境准备

### 2.1 安装依赖
```bash
# Python依赖
pip install neo4j graphdatascience pandas numpy

# Neo4j配置 (neo4j.conf)
# 取消以下配置的注释：
dbms.security.procedures.unrestricted=apoc.*,gds.*
dbms.security.procedures.allowlist=apoc.*,gds.*
```

### 2.2 数据准备
假设CSV格式（call_records.csv）：
```csv
phone_number,imei,imsi,base_station_id,latitude,longitude,timestamp
13800138000,123456789012345,460001234567890,BS001,39.9042,116.4074,2024-01-01 08:00:00
13800138001,123456789012346,460001234567891,BS001,39.9042,116.4074,2024-01-01 08:05:00
```

---

## 三、Neo4j数据导入 (APOC)

### 3.1 创建约束和索引
```cypher
// 创建唯一性约束
CREATE CONSTRAINT phone_unique IF NOT EXISTS
FOR (p:Phone) REQUIRE p.number IS UNIQUE;

CREATE CONSTRAINT imei_unique IF NOT EXISTS
FOR (d:Device) REQUIRE d.imei IS UNIQUE;

CREATE CONSTRAINT imsi_unique IF NOT EXISTS
FOR (i:IMSI) REQUIRE i.imsi IS UNIQUE;

CREATE CONSTRAINT base_station_unique IF NOT EXISTS
FOR (b:BaseStation) REQUIRE b.id IS UNIQUE;

// 创建索引加速查询
CREATE INDEX phone_number_idx IF NOT EXISTS
FOR (p:Phone) ON (p.number);

CREATE INDEX timestamp_idx IF NOT EXISTS
FOR ()-[r:VISITED]-() ON (r.timestamp);
```

### 3.2 APOC批量导入 (适用于大数据量)

#### 方案A：从文件系统导入（推荐大数据量）
```cypher
// 将CSV文件放在 Neo4j import目录下
// 使用APOC periodic iterate批量处理，避免内存溢出

CALL apoc.periodic.iterate(
  "CALL apoc.load.csv('file:///call_records.csv', {header:true}) YIELD map AS row RETURN row",
  "
  // 创建或合并电话号码节点
  MERGE (p:Phone {number: row.phone_number})
  
  // 创建或合并IMEI设备节点
  MERGE (d:Device {imei: row.imei})
  
  // 创建或合并IMSI节点
  MERGE (i:IMSI {imsi: row.imsi})
  
  // 创建或合并基站节点
  MERGE (b:BaseStation {id: row.base_station_id})
  SET b.latitude = toFloat(row.latitude),
      b.longitude = toFloat(row.longitude)
  
  // 创建关系
  MERGE (p)-[:HAS_DEVICE]->(d)
  MERGE (p)-[:HAS_IMSI]->(i)
  
  // 创建访问关系（带时间戳）
  CREATE (p)-[v:VISITED]->(b)
  SET v.timestamp = datetime(row.timestamp),
      v.latitude = toFloat(row.latitude),
      v.longitude = toFloat(row.longitude)
  ",
  {batchSize:10000, parallel:false}
);
```

#### 方案B：从URL导入（适用于远程文件）
```cypher
CALL apoc.periodic.iterate(
  "CALL apoc.load.csv('https://your-server.com/call_records.csv', {header:true}) 
   YIELD map AS row RETURN row",
  "
  MERGE (p:Phone {number: row.phone_number})
  MERGE (d:Device {imei: row.imei})
  MERGE (i:IMSI {imsi: row.imsi})
  MERGE (b:BaseStation {id: row.base_station_id})
  SET b.latitude = toFloat(row.latitude),
      b.longitude = toFloat(row.longitude)
  
  MERGE (p)-[:HAS_DEVICE]->(d)
  MERGE (p)-[:HAS_IMSI]->(i)
  CREATE (p)-[v:VISITED]->(b)
  SET v.timestamp = datetime(row.timestamp)
  ",
  {batchSize:5000, parallel:false}
);
```

### 3.3 验证导入
```cypher
// 检查节点数量
MATCH (p:Phone) RETURN count(p) AS phone_count;
MATCH (b:BaseStation) RETURN count(b) AS base_station_count;
MATCH ()-[v:VISITED]->() RETURN count(v) AS visit_count;

// 检查数据样例
MATCH (p:Phone)-[v:VISITED]->(b:BaseStation)
RETURN p.number, b.id, v.timestamp
LIMIT 10;
```

---

## 四、Python GDS社交网络分析

### 4.1 完整Python代码

```python
import pandas as pd
import numpy as np
from neo4j import GraphDatabase
from graphdatascience import GraphDataScience
from datetime import datetime, timedelta
from collections import defaultdict

class TelecomTrajectoryAnalyzer:
    """话单数据轨迹分析器"""
    
    def __init__(self, uri, username, password):
        """初始化连接"""
        self.driver = GraphDatabase.driver(uri, auth=(username, password))
        self.gds = GraphDataScience(uri, auth=(username, password))
        
    def close(self):
        """关闭连接"""
        self.driver.close()
        
    # ========== 1. 图投影创建 ==========
    
    def create_trajectory_graph(self, time_window_hours=24):
        """
        创建轨迹分析图投影
        基于共同访问基站的关系构建电话号码之间的网络
        
        参数:
            time_window_hours: 时间窗口（小时），用于判断是否为同时段访问
        """
        print("正在创建图投影...")
        
        # 删除已存在的图
        try:
            self.gds.graph.drop("trajectory_graph")
        except:
            pass
        
        # 投影查询：找出在相近时间访问相同基站的电话号码对
        cypher_query = f"""
        MATCH (p1:Phone)-[v1:VISITED]->(b:BaseStation)<-[v2:VISITED]-(p2:Phone)
        WHERE p1.number < p2.number  // 避免重复
          AND duration.between(v1.timestamp, v2.timestamp).hours <= {time_window_hours}
        WITH p1, p2, b, 
             count(*) AS co_visits,
             collect({{station: b.id, time1: v1.timestamp, time2: v2.timestamp}}) AS details
        RETURN p1.number AS source, 
               p2.number AS target, 
               co_visits AS weight,
               details
        """
        
        # 创建图投影（使用Cypher投影）
        G, result = self.gds.graph.cypher.project(
            "trajectory_graph",
            cypher_query,
            relationshipType="CO_LOCATION"
        )
        
        print(f"图投影创建完成:")
        print(f"  - 节点数: {result['nodeCount']}")
        print(f"  - 关系数: {result['relationshipCount']}")
        
        return G
    
    # ========== 2. 社区发现算法 ==========
    
    def detect_communities_louvain(self):
        """使用Louvain算法发现社区（轨迹相似的号码群）"""
        print("\n运行Louvain社区发现算法...")
        
        result = self.gds.louvain.stream(
            "trajectory_graph",
            relationshipWeightProperty="weight"
        )
        
        df = pd.DataFrame(result)
        
        # 统计每个社区的规模
        community_stats = df.groupby('communityId').size().sort_values(ascending=False)
        
        print(f"\n发现 {len(community_stats)} 个社区:")
        print(community_stats.head(10))
        
        return df
    
    def detect_communities_label_propagation(self):
        """使用标签传播算法发现社区"""
        print("\n运行标签传播算法...")
        
        result = self.gds.labelPropagation.stream(
            "trajectory_graph",
            relationshipWeightProperty="weight"
        )
        
        return pd.DataFrame(result)
    
    # ========== 3. 相似度分析 ==========
    
    def find_similar_trajectories(self, min_similarity=0.3):
        """
        使用Node Similarity算法找出轨迹相似的号码对
        
        参数:
            min_similarity: 最小相似度阈值 (0-1)
        """
        print(f"\n查找相似轨迹 (相似度 >= {min_similarity})...")
        
        result = self.gds.nodeSimilarity.stream(
            "trajectory_graph",
            similarityCutoff=min_similarity,
            relationshipWeightProperty="weight"
        )
        
        df = pd.DataFrame(result)
        df = df.sort_values('similarity', ascending=False)
        
        print(f"\n找到 {len(df)} 对相似轨迹:")
        print(df.head(10))
        
        return df
    
    # ========== 4. 中心性分析 ==========
    
    def calculate_centrality(self):
        """计算各种中心性指标，找出关键节点"""
        print("\n计算中心性指标...")
        
        # PageRank - 识别影响力大的号码
        pagerank = self.gds.pageRank.stream(
            "trajectory_graph",
            relationshipWeightProperty="weight"
        )
        df_pr = pd.DataFrame(pagerank).sort_values('score', ascending=False)
        
        # Degree Centrality - 识别连接最多的号码
        degree = self.gds.degree.stream(
            "trajectory_graph",
            relationshipWeightProperty="weight"
        )
        df_degree = pd.DataFrame(degree).sort_values('score', ascending=False)
        
        print("\nPageRank Top 10:")
        print(df_pr.head(10))
        
        print("\nDegree Centrality Top 10:")
        print(df_degree.head(10))
        
        return df_pr, df_degree
    
    # ========== 5. 轨迹模式挖掘 ==========
    
    def find_frequent_trajectory_patterns(self, min_phones=3):
        """
        发现频繁轨迹模式（多个号码经常一起出现的基站序列）
        
        参数:
            min_phones: 最少手机数量
        """
        print(f"\n查找频繁轨迹模式 (至少{min_phones}个号码)...")
        
        with self.driver.session() as session:
            query = f"""
            MATCH (p:Phone)-[v:VISITED]->(b:BaseStation)
            WITH b, 
                 collect(DISTINCT p.number) AS phones,
                 collect(v.timestamp) AS timestamps
            WHERE size(phones) >= {min_phones}
            RETURN b.id AS base_station,
                   b.latitude AS lat,
                   b.longitude AS lon,
                   size(phones) AS phone_count,
                   phones[0..10] AS sample_phones
            ORDER BY phone_count DESC
            LIMIT 20
            """
            
            result = session.run(query)
            df = pd.DataFrame([dict(record) for record in result])
            
        print("\n热点基站 (多号码同时访问):")
        print(df)
        
        return df
    
    def find_co_movement_groups(self, time_window_minutes=30, min_co_visits=5):
        """
        发现同行群组（在多个基站上都共同出现的号码组）
        
        参数:
            time_window_minutes: 时间窗口（分钟）
            min_co_visits: 最小共同访问次数
        """
        print(f"\n查找同行群组 (时间窗口={time_window_minutes}分钟, 最小共访={min_co_visits}次)...")
        
        with self.driver.session() as session:
            query = f"""
            MATCH (p1:Phone)-[v1:VISITED]->(b:BaseStation)<-[v2:VISITED]-(p2:Phone)
            WHERE p1.number < p2.number
              AND duration.between(v1.timestamp, v2.timestamp).minutes <= {time_window_minutes}
            WITH p1.number AS phone1, 
                 p2.number AS phone2, 
                 count(DISTINCT b) AS co_visit_count,
                 collect(DISTINCT b.id) AS stations
            WHERE co_visit_count >= {min_co_visits}
            RETURN phone1, phone2, co_visit_count, stations
            ORDER BY co_visit_count DESC
            LIMIT 50
            """
            
            result = session.run(query)
            df = pd.DataFrame([dict(record) for record in result])
            
        print(f"\n发现 {len(df)} 个同行号码对:")
        print(df.head(10))
        
        return df
    
    # ========== 6. 可疑模式检测 ==========
    
    def detect_suspicious_patterns(self):
        """检测可疑行为模式"""
        print("\n检测可疑模式...")
        
        suspicious_results = {}
        
        with self.driver.session() as session:
            # 1. 一个IMEI对应多个号码（设备共享）
            query1 = """
            MATCH (p:Phone)-[:HAS_DEVICE]->(d:Device)
            WITH d.imei AS imei, collect(DISTINCT p.number) AS phones
            WHERE size(phones) > 1
            RETURN imei, phones, size(phones) AS phone_count
            ORDER BY phone_count DESC
            LIMIT 20
            """
            result1 = session.run(query1)
            suspicious_results['shared_devices'] = pd.DataFrame([dict(r) for r in result1])
            
            # 2. 号码在短时间内访问过多基站（异常移动）
            query2 = """
            MATCH (p:Phone)-[v:VISITED]->(b:BaseStation)
            WITH p.number AS phone, 
                 min(v.timestamp) AS start_time,
                 max(v.timestamp) AS end_time,
                 count(DISTINCT b) AS station_count
            WHERE station_count > 10
              AND duration.between(start_time, end_time).hours <= 24
            RETURN phone, station_count, start_time, end_time
            ORDER BY station_count DESC
            LIMIT 20
            """
            result2 = session.run(query2)
            suspicious_results['high_mobility'] = pd.DataFrame([dict(r) for r in result2])
            
        print("\n共享设备检测:")
        print(suspicious_results['shared_devices'])
        
        print("\n异常移动检测:")
        print(suspicious_results['high_mobility'])
        
        return suspicious_results
    
    # ========== 7. 结果导出 ==========
    
    def export_results_to_neo4j(self, community_df):
        """将社区检测结果写回Neo4j"""
        print("\n将分析结果写回Neo4j...")
        
        with self.driver.session() as session:
            for _, row in community_df.iterrows():
                query = """
                MATCH (p:Phone {number: $phone})
                SET p.community = $community,
                    p.analysis_date = datetime()
                """
                session.run(query, phone=row['nodeId'], community=int(row['communityId']))
        
        print("结果已写回Neo4j")
    
    def export_to_csv(self, dataframes, output_dir='output'):
        """导出分析结果为CSV文件"""
        import os
        os.makedirs(output_dir, exist_ok=True)
        
        for name, df in dataframes.items():
            filepath = f"{output_dir}/{name}.csv"
            df.to_csv(filepath, index=False, encoding='utf-8-sig')
            print(f"已导出: {filepath}")


# ========== 主程序 ==========

def main():
    """主分析流程"""
    
    # 连接配置
    NEO4J_URI = "bolt://localhost:7687"
    NEO4J_USER = "neo4j"
    NEO4J_PASSWORD = "your_password"
    
    # 创建分析器
    analyzer = TelecomTrajectoryAnalyzer(NEO4J_URI, NEO4J_USER, NEO4J_PASSWORD)
    
    try:
        # 步骤1: 创建图投影
        analyzer.create_trajectory_graph(time_window_hours=2)
        
        # 步骤2: 社区发现
        communities_louvain = analyzer.detect_communities_louvain()
        communities_lpa = analyzer.detect_communities_label_propagation()
        
        # 步骤3: 相似度分析
        similar_trajectories = analyzer.find_similar_trajectories(min_similarity=0.5)
        
        # 步骤4: 中心性分析
        pagerank_df, degree_df = analyzer.calculate_centrality()
        
        # 步骤5: 轨迹模式挖掘
        hotspot_patterns = analyzer.find_frequent_trajectory_patterns(min_phones=5)
        co_movement = analyzer.find_co_movement_groups(time_window_minutes=30, min_co_visits=3)
        
        # 步骤6: 可疑模式检测
        suspicious = analyzer.detect_suspicious_patterns()
        
        # 步骤7: 导出结果
        analyzer.export_results_to_neo4j(communities_louvain)
        
        results = {
            'communities_louvain': communities_louvain,
            'communities_lpa': communities_lpa,
            'similar_trajectories': similar_trajectories,
            'pagerank': pagerank_df,
            'degree_centrality': degree_df,
            'hotspot_patterns': hotspot_patterns,
            'co_movement_groups': co_movement,
            'shared_devices': suspicious['shared_devices'],
            'high_mobility': suspicious['high_mobility']
        }
        
        analyzer.export_to_csv(results)
        
        print("\n✅ 分析完成！所有结果已导出到 output/ 目录")
        
    finally:
        analyzer.close()


if __name__ == "__main__":
    main()
```

---

## 五、分析结果解读

### 5.1 社区发现结果
- **Louvain算法**: 将具有相似轨迹的号码分组到同一社区
- **应用场景**: 发现经常一起活动的人群、团伙识别

### 5.2 相似轨迹识别
- **Node Similarity**: 计算号码之间的轨迹重叠度
- **应用场景**: 找出跟踪目标、同行人员识别

### 5.3 中心性分析
- **PageRank**: 识别网络中的关键节点
- **Degree Centrality**: 找出连接最多的号码
- **应用场景**: 发现组织核心人物

### 5.4 可疑模式
- **设备共享**: 一个IMEI对应多个号码
- **异常移动**: 短时间访问大量基站
- **应用场景**: 欺诈检测、异常行为识别

---

## 六、性能优化建议

### 6.1 数据导入优化
```cypher
// 使用APOC批处理，调整批次大小
{batchSize:10000, parallel:false}  // 根据内存调整

// 对于超大数据集（百万级），分批导入
CALL apoc.periodic.iterate(
  "LOAD CSV...",
  "CREATE ...",
  {batchSize:5000, iterateList:true}
)
```

### 6.2 查询优化
- 确保所有常用字段建立索引
- 使用 `PROFILE` 分析慢查询
- 限制返回结果数量 (`LIMIT`)

### 6.3 GDS优化
```python
# 使用并行计算
self.gds.louvain.stream(
    "trajectory_graph",
    concurrency=4  # 根据CPU核心数调整
)

# 对大图使用采样
self.gds.graph.project(
    "sampled_graph",
    "Phone",
    "CO_LOCATION",
    relationshipProperties=["weight"],
    nodeProperties=["sample_flag"]  # 先抽样一部分节点
)
```

---

## 七、可视化建议

### 7.1 Neo4j Browser可视化
```cypher
// 可视化某个社区
MATCH (p:Phone {community: 1})-[r:CO_LOCATION]-(p2:Phone {community: 1})
RETURN p, r, p2
LIMIT 50
```

### 7.2 Python可视化（使用NetworkX）
```python
import networkx as nx
import matplotlib.pyplot as plt

def visualize_community(analyzer, community_id):
    """可视化特定社区"""
    with analyzer.driver.session() as session:
        query = f"""
        MATCH (p1:Phone {{community: {community_id}}})-[r:CO_LOCATION]-(p2:Phone {{community: {community_id}}})
        RETURN p1.number AS source, p2.number AS target, r.weight AS weight
        """
        result = session.run(query)
        
        G = nx.Graph()
        for record in result:
            G.add_edge(record['source'], record['target'], weight=record['weight'])
        
        plt.figure(figsize=(12, 8))
        pos = nx.spring_layout(G)
        nx.draw(G, pos, with_labels=True, node_color='lightblue', 
                node_size=500, font_size=8)
        plt.title(f"Community {community_id} Network")
        plt.savefig(f'community_{community_id}.png')
        plt.show()
```

---

## 八、常见问题解答

**Q1: 数据量太大，导入失败怎么办？**
- 增大Neo4j堆内存配置 (`dbms.memory.heap.max_size`)
- 减小批次大小 (`batchSize`)
- 分批导入，每次处理一部分数据

**Q2: GDS算法运行很慢？**
- 增加并发数 (`concurrency`)
- 使用图投影时过滤不必要的节点/关系
- 考虑使用更轻量的算法（如LPA代替Louvain）

**Q3: 如何处理时间序列分析？**
- 使用时间窗口过滤 (`duration.between()`)
- 创建基于时间段的子图投影
- 使用APOC的时间函数进行聚合

**Q4: 如何扩展到实时分析？**
- 使用Kafka + Neo4j Streams插件实时导入
- 采用增量更新图投影
- 使用缓存机制存储频繁查询结果

---

## 九、下一步扩展

1. **机器学习集成**: 使用GDS的嵌入算法（Node2Vec, GraphSAGE）生成特征
2. **时空分析**: 结合地理位置进行热力图分析
3. **异常检测**: 训练基于图的异常检测模型
4. **实时预警**: 建立实时监控系统

---

**文档版本**: v1.0  
**更新日期**: 2024年
