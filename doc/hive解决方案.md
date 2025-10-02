# 基于Hive的话单数据同轨迹号码发现方案

## 📋 项目概述

本方案旨在通过Hive处理大规模话单数据，发现具有相似移动轨迹的手机号码。方案利用分布式计算能力处理千万级甚至亿级记录，识别用户行为模式和群体特征。

---

## 🎯 业务目标

1. **同轨迹发现**：识别在相同时段出现在相同基站的号码
2. **群体行为分析**：发现具有相似移动模式的用户群体
3. **异常检测**：识别异常移动模式的可疑号码
4. **用户画像**：基于移动轨迹构建用户行为画像

---

## 🏗️ 系统架构

```mermaid
graph TB
    A[原始话单数据] --> B[Hive数据仓库]
    B --> C[数据预处理]
    C --> D[轨迹特征工程]
    D --> E[相似度计算]
    E --> F[群体发现]
    F --> G[结果输出]
    G --> H[应用系统]
```

---

## 📊 数据模型

### 原始数据表结构
```sql
-- 原始话单数据表
CREATE TABLE cdr_raw (
    call_id STRING COMMENT '通话ID',
    caller_number STRING COMMENT '主叫号码',
    callee_number STRING COMMENT '被叫号码',
    caller_imei STRING COMMENT '主叫设备标识',
    callee_imei STRING COMMENT '被叫设备标识', 
    caller_imsi STRING COMMENT '主叫用户标识',
    callee_imsi STRING COMMENT '被叫用户标识',
    base_station_id STRING COMMENT '基站ID',
    latitude DOUBLE COMMENT '纬度',
    longitude DOUBLE COMMENT '经度',
    geohash STRING COMMENT '地理哈希',
    call_timestamp STRING COMMENT '通话时间戳',
    duration INT COMMENT '通话时长',
    call_type STRING COMMENT '通话类型'
) PARTITIONED BY (dt STRING COMMENT '日期分区');
```

---

## 🔧 完整代码实现

### 1. 数据预处理和特征工程

```sql
-- 1. 创建轨迹点表
CREATE TABLE trajectory_points (
    phone_number STRING COMMENT '手机号码',
    imei STRING COMMENT '设备标识',
    imsi STRING COMMENT '用户标识',
    base_station_id STRING COMMENT '基站ID',
    geohash STRING COMMENT '地理哈希',
    geohash_prefix STRING COMMENT '地理哈希前缀',
    latitude DOUBLE COMMENT '纬度',
    longitude DOUBLE COMMENT '经度',
    timestamp BIGINT COMMENT '时间戳',
    hour_of_day INT COMMENT '小时',
    day_of_week INT COMMENT '星期几',
    is_weekend BOOLEAN COMMENT '是否周末'
) PARTITIONED BY (dt STRING);

-- 导入轨迹点数据
INSERT OVERWRITE TABLE trajectory_points PARTITION (dt='${target_date}')
SELECT 
    caller_number as phone_number,
    caller_imei as imei,
    caller_imsi as imsi,
    base_station_id,
    geohash,
    substr(geohash, 1, 6) as geohash_prefix, -- 6位geohash约0.6km精度
    latitude,
    longitude,
    unix_timestamp(call_timestamp) as timestamp,
    hour(call_timestamp) as hour_of_day,
    dayofweek(call_timestamp) as day_of_week,
    CASE WHEN dayofweek(call_timestamp) IN (1, 7) THEN true ELSE false END as is_weekend
FROM cdr_raw 
WHERE dt = '${target_date}'
    AND caller_number IS NOT NULL 
    AND base_station_id IS NOT NULL
    AND latitude IS NOT NULL 
    AND longitude IS NOT NULL

UNION ALL

SELECT 
    callee_number as phone_number,
    callee_imei as imei,
    callee_imsi as imsi,
    base_station_id,
    geohash,
    substr(geohash, 1, 6) as geohash_prefix,
    latitude,
    longitude,
    unix_timestamp(call_timestamp) as timestamp,
    hour(call_timestamp) as hour_of_day,
    dayofweek(call_timestamp) as day_of_week,
    CASE WHEN dayofweek(call_timestamp) IN (1, 7) THEN true ELSE false END as is_weekend
FROM cdr_raw 
WHERE dt = '${target_date}'
    AND callee_number IS NOT NULL 
    AND base_station_id IS NOT NULL
    AND latitude IS NOT NULL 
    AND longitude IS NOT NULL;
```

### 2. 轨迹特征提取

```sql
-- 2. 创建用户轨迹特征表
CREATE TABLE user_trajectory_features (
    phone_number STRING COMMENT '手机号码',
    imei STRING COMMENT '设备标识',
    imsi STRING COMMENT '用户标识',
    total_points INT COMMENT '总轨迹点数',
    unique_locations INT COMMENT '唯一位置数',
    activity_days INT COMMENT '活跃天数',
    avg_daily_locations INT COMMENT '日均位置数',
    most_visited_geohash STRING COMMENT '最常访问区域',
    most_visited_count INT COMMENT '最常访问次数',
    home_geohash STRING COMMENT '家庭区域',
    work_geohash STRING COMMENT '工作区域',
    night_activity_ratio DOUBLE COMMENT '夜间活动比例',
    weekend_activity_ratio DOUBLE COMMENT '周末活动比例',
    mobility_range_km DOUBLE COMMENT '移动范围公里数',
    location_entropy DOUBLE COMMENT '位置熵',
    trajectory_vector ARRAY<STRING> COMMENT '轨迹向量'
) PARTITIONED BY (dt STRING);

-- 计算用户轨迹特征
INSERT OVERWRITE TABLE user_trajectory_features PARTITION (dt='${target_date}')
WITH user_stats AS (
    SELECT 
        phone_number,
        imei,
        imsi,
        COUNT(*) as total_points,
        COUNT(DISTINCT geohash_prefix) as unique_locations,
        COUNT(DISTINCT from_unixtime(timestamp, 'yyyy-MM-dd')) as activity_days,
        COUNT(*) / COUNT(DISTINCT from_unixtime(timestamp, 'yyyy-MM-dd')) as avg_daily_locations
    FROM trajectory_points 
    WHERE dt = '${target_date}'
    GROUP BY phone_number, imei, imsi
),
location_freq AS (
    SELECT 
        phone_number,
        geohash_prefix,
        COUNT(*) as visit_count,
        ROW_NUMBER() OVER (PARTITION BY phone_number ORDER BY COUNT(*) DESC) as rank
    FROM trajectory_points 
    WHERE dt = '${target_date}'
    GROUP BY phone_number, geohash_prefix
),
most_visited AS (
    SELECT 
        phone_number,
        geohash_prefix as most_visited_geohash,
        visit_count as most_visited_count
    FROM location_freq 
    WHERE rank = 1
),
time_patterns AS (
    SELECT 
        phone_number,
        -- 夜间活动比例 (22:00-06:00)
        SUM(CASE WHEN hour_of_day >= 22 OR hour_of_day < 6 THEN 1 ELSE 0 END) * 1.0 / COUNT(*) as night_activity_ratio,
        -- 周末活动比例
        SUM(CASE WHEN is_weekend = true THEN 1 ELSE 0 END) * 1.0 / COUNT(*) as weekend_activity_ratio
    FROM trajectory_points 
    WHERE dt = '${target_date}'
    GROUP BY phone_number
),
mobility AS (
    SELECT 
        phone_number,
        -- 估算移动范围 (使用geohash前缀变化)
        COUNT(DISTINCT geohash_prefix) * 0.61 as mobility_range_km -- 6位geohash约0.61km
    FROM trajectory_points 
    WHERE dt = '${target_date}'
    GROUP BY phone_number
),
entropy_calc AS (
    SELECT 
        phone_number,
        -SUM((visit_count * 1.0 / total_count) * LOG(2, visit_count * 1.0 / total_count)) as location_entropy
    FROM (
        SELECT 
            phone_number,
            geohash_prefix,
            COUNT(*) as visit_count,
            SUM(COUNT(*)) OVER (PARTITION BY phone_number) as total_count
        FROM trajectory_points 
        WHERE dt = '${target_date}'
        GROUP BY phone_number, geohash_prefix
    ) t
    GROUP BY phone_number
),
trajectory_vectors AS (
    SELECT 
        phone_number,
        COLLECT_LIST(
            CONCAT(
                from_unixtime(timestamp, 'yyyy-MM-dd'), 
                '_', 
                geohash_prefix
            )
        ) as trajectory_vector
    FROM trajectory_points 
    WHERE dt = '${target_date}'
    GROUP BY phone_number
)
SELECT 
    us.phone_number,
    us.imei,
    us.imsi,
    us.total_points,
    us.unique_locations,
    us.activity_days,
    us.avg_daily_locations,
    mv.most_visited_geohash,
    mv.most_visited_count,
    NULL as home_geohash, -- 需要更复杂的算法确定
    NULL as work_geohash, -- 需要更复杂的算法确定
    tp.night_activity_ratio,
    tp.weekend_activity_ratio,
    m.mobility_range_km,
    ec.location_entropy,
    tv.trajectory_vector
FROM user_stats us
LEFT JOIN most_visited mv ON us.phone_number = mv.phone_number
LEFT JOIN time_patterns tp ON us.phone_number = tp.phone_number
LEFT JOIN mobility m ON us.phone_number = m.phone_number
LEFT JOIN entropy_calc ec ON us.phone_number = ec.phone_number
LEFT JOIN trajectory_vectors tv ON us.phone_number = tv.phone_number;
```

### 3. 时空共现分析

```sql
-- 3. 创建时空共现表
CREATE TABLE spatiotemporal_cooccurrence (
    phone1 STRING COMMENT '号码1',
    phone2 STRING COMMENT '号码2', 
    cooccurrence_count INT COMMENT '共现次数',
    time_window_cooccurrence INT COMMENT '时间窗口共现',
    geohash_cooccurrence INT COMMENT '地理共现',
    similarity_score DOUBLE COMMENT '相似度得分'
) PARTITIONED BY (dt STRING);

-- 计算时空共现
INSERT OVERWRITE TABLE spatiotemporal_cooccurrence PARTITION (dt='${target_date}')
WITH time_windows AS (
    SELECT 
        phone_number,
        geohash_prefix,
        from_unixtime(timestamp, 'yyyy-MM-dd HH') as time_window -- 按小时划分时间窗口
    FROM trajectory_points 
    WHERE dt = '${target_date}'
),
cooccurrence_raw AS (
    SELECT 
        tw1.phone_number as phone1,
        tw2.phone_number as phone2,
        COUNT(*) as cooccurrence_count
    FROM time_windows tw1
    INNER JOIN time_windows tw2 ON 
        tw1.time_window = tw2.time_window 
        AND tw1.geohash_prefix = tw2.geohash_prefix
        AND tw1.phone_number < tw2.phone_number  -- 避免重复和自连接
    GROUP BY tw1.phone_number, tw2.phone_number
    HAVING COUNT(*) >= 3  -- 至少共现3次
),
similarity_scores AS (
    SELECT 
        cr.phone1,
        cr.phone2,
        cr.cooccurrence_count,
        -- Jaccard相似度计算
        cr.cooccurrence_count * 1.0 / (
            u1.unique_locations + u2.unique_locations - cr.cooccurrence_count
        ) as similarity_score
    FROM cooccurrence_raw cr
    INNER JOIN user_trajectory_features u1 ON cr.phone1 = u1.phone_number AND u1.dt = '${target_date}'
    INNER JOIN user_trajectory_features u2 ON cr.phone2 = u2.phone_number AND u2.dt = '${target_date}'
    WHERE u1.unique_locations + u2.unique_locations - cr.cooccurrence_count > 0
)
SELECT 
    phone1,
    phone2,
    cooccurrence_count,
    cooccurrence_count as time_window_cooccurrence, -- 简化处理
    cooccurrence_count as geohash_cooccurrence,     -- 简化处理
    similarity_score
FROM similarity_scores
WHERE similarity_score >= 0.3;  -- 相似度阈值
```

### 4. 轨迹相似度计算

```sql
-- 4. 创建轨迹相似度表
CREATE TABLE trajectory_similarity (
    phone1 STRING COMMENT '号码1',
    phone2 STRING COMMENT '号码2',
    similarity_type STRING COMMENT '相似度类型',
    similarity_score DOUBLE COMMENT '相似度得分',
    common_locations INT COMMENT '共同位置数',
    total_locations INT COMMENT '总位置数'
) PARTITIONED BY (dt STRING);

-- 计算多种轨迹相似度
INSERT OVERWRITE TABLE trajectory_similarity PARTITION (dt='${target_date}')
-- Jaccard相似度 (基于位置集合)
WITH jaccard_similarity AS (
    SELECT 
        p1.phone_number as phone1,
        p2.phone_number as phone2,
        'jaccard' as similarity_type,
        COUNT(DISTINCT p1.geohash_prefix) as locations1,
        COUNT(DISTINCT p2.geohash_prefix) as locations2,
        COUNT(DISTINCT CASE WHEN p1.geohash_prefix = p2.geohash_prefix THEN p1.geohash_prefix END) as common_locations,
        CASE 
            WHEN COUNT(DISTINCT p1.geohash_prefix) + COUNT(DISTINCT p2.geohash_prefix) - COUNT(DISTINCT CASE WHEN p1.geohash_prefix = p2.geohash_prefix THEN p1.geohash_prefix END) > 0
            THEN COUNT(DISTINCT CASE WHEN p1.geohash_prefix = p2.geohash_prefix THEN p1.geohash_prefix END) * 1.0 / 
                 (COUNT(DISTINCT p1.geohash_prefix) + COUNT(DISTINCT p2.geohash_prefix) - COUNT(DISTINCT CASE WHEN p1.geohash_prefix = p2.geohash_prefix THEN p1.geohash_prefix END))
            ELSE 0
        END as similarity_score
    FROM trajectory_points p1
    INNER JOIN trajectory_points p2 ON p1.dt = '${target_date}' AND p2.dt = '${target_date}'
    WHERE p1.phone_number < p2.phone_number
    GROUP BY p1.phone_number, p2.phone_number
    HAVING COUNT(DISTINCT CASE WHEN p1.geohash_prefix = p2.geohash_prefix THEN p1.geohash_prefix END) >= 3
),
-- 时间模式相似度
time_pattern_similarity AS (
    SELECT 
        u1.phone_number as phone1,
        u2.phone_number as phone2,
        'time_pattern' as similarity_type,
        -- 基于活动时间模式的相似度
        1 - (ABS(u1.night_activity_ratio - u2.night_activity_ratio) + 
             ABS(u1.weekend_activity_ratio - u2.weekend_activity_ratio)) / 2 as similarity_score,
        0 as common_locations, -- 不适用
        0 as total_locations   -- 不适用
    FROM user_trajectory_features u1
    INNER JOIN user_trajectory_features u2 ON u1.dt = '${target_date}' AND u2.dt = '${target_date}'
    WHERE u1.phone_number < u2.phone_number
),
-- 序列相似度 (基于共同访问序列)
sequence_similarity AS (
    SELECT 
        phone1,
        phone2,
        'sequence' as similarity_type,
        common_sequences * 1.0 / total_sequences as similarity_score,
        common_sequences as common_locations,
        total_sequences as total_locations
    FROM (
        SELECT 
            p1.phone_number as phone1,
            p2.phone_number as phone2,
            COUNT(*) as total_sequences,
            SUM(CASE WHEN p1.geohash_prefix = p2.geohash_prefix THEN 1 ELSE 0 END) as common_sequences
        FROM (
            SELECT 
                phone_number,
                geohash_prefix,
                from_unixtime(timestamp, 'yyyy-MM-dd') as visit_date,
                ROW_NUMBER() OVER (PARTITION BY phone_number, from_unixtime(timestamp, 'yyyy-MM-dd') ORDER BY timestamp) as seq_num
            FROM trajectory_points 
            WHERE dt = '${target_date}'
        ) p1
        INNER JOIN (
            SELECT 
                phone_number,
                geohash_prefix,
                from_unixtime(timestamp, 'yyyy-MM-dd') as visit_date,
                ROW_NUMBER() OVER (PARTITION BY phone_number, from_unixtime(timestamp, 'yyyy-MM-dd') ORDER BY timestamp) as seq_num
            FROM trajectory_points 
            WHERE dt = '${target_date}'
        ) p2 ON p1.visit_date = p2.visit_date AND p1.seq_num = p2.seq_num
        WHERE p1.phone_number < p2.phone_number
        GROUP BY p1.phone_number, p2.phone_number
    ) seq
    WHERE total_sequences >= 5  -- 至少有5个序列点
)
-- 合并所有相似度计算结果
SELECT phone1, phone2, similarity_type, similarity_score, common_locations, total_locations
FROM jaccard_similarity
WHERE similarity_score >= 0.3

UNION ALL

SELECT phone1, phone2, similarity_type, similarity_score, common_locations, total_locations  
FROM time_pattern_similarity
WHERE similarity_score >= 0.6

UNION ALL

SELECT phone1, phone2, similarity_type, similarity_score, common_locations, total_locations
FROM sequence_similarity
WHERE similarity_score >= 0.4;
```

### 5. 群体发现和结果汇总

```sql
-- 5. 创建同轨迹群体表
CREATE TABLE trajectory_groups (
    group_id STRING COMMENT '群体ID',
    phone_number STRING COMMENT '手机号码',
    group_size INT COMMENT '群体大小',
    avg_similarity DOUBLE COMMENT '平均相似度',
    group_type STRING COMMENT '群体类型'
) PARTITIONED BY (dt STRING);

-- 发现同轨迹群体
INSERT OVERWRITE TABLE trajectory_groups PARTITION (dt='${target_date}')
WITH similarity_graph AS (
    SELECT 
        phone1,
        phone2,
        similarity_score
    FROM trajectory_similarity 
    WHERE dt = '${target_date}' 
        AND similarity_type = 'jaccard' 
        AND similarity_score >= 0.5
),
-- 使用连通组件算法发现群体
connected_components AS (
    SELECT 
        phone1 as node,
        MIN(LEAST(phone1, phone2)) as component_id
    FROM similarity_graph
    GROUP BY phone1
    
    UNION
    
    SELECT 
        phone2 as node,
        MIN(LEAST(phone1, phone2)) as component_id  
    FROM similarity_graph
    GROUP BY phone2
),
component_sizes AS (
    SELECT 
        component_id,
        COUNT(*) as group_size,
        AVG(similarity_score) as avg_similarity
    FROM connected_components cc
    LEFT JOIN similarity_graph sg ON cc.node = sg.phone1 OR cc.node = sg.phone2
    GROUP BY component_id
    HAVING COUNT(*) >= 2  -- 至少2个成员
)
SELECT 
    cs.component_id as group_id,
    cc.node as phone_number, 
    cs.group_size,
    cs.avg_similarity,
    CASE 
        WHEN cs.group_size = 2 THEN 'pair'
        WHEN cs.group_size BETWEEN 3 AND 10 THEN 'small_group' 
        WHEN cs.group_size > 10 THEN 'large_group'
        ELSE 'other'
    END as group_type
FROM connected_components cc
INNER JOIN component_sizes cs ON cc.component_id = cs.component_id;
```

### 6. 结果分析和报告

```sql
-- 6. 创建分析报告表
CREATE TABLE trajectory_analysis_report (
    metric_name STRING COMMENT '指标名称',
    metric_value DOUBLE COMMENT '指标值',
    report_type STRING COMMENT '报告类型'
) PARTITIONED BY (dt STRING);

-- 生成分析报告
INSERT OVERWRITE TABLE trajectory_analysis_report PARTITION (dt='${target_date}')
-- 基础统计
SELECT 'total_users' as metric_name, COUNT(DISTINCT phone_number) as metric_value, 'basic_stats' as report_type
FROM user_trajectory_features 
WHERE dt = '${target_date}'

UNION ALL

SELECT 'total_trajectory_points' as metric_name, SUM(total_points) as metric_value, 'basic_stats' as report_type  
FROM user_trajectory_features 
WHERE dt = '${target_date}'

UNION ALL

SELECT 'avg_locations_per_user' as metric_name, AVG(unique_locations) as metric_value, 'basic_stats' as report_type
FROM user_trajectory_features 
WHERE dt = '${target_date}'

-- 群体统计
UNION ALL

SELECT 'total_groups' as metric_name, COUNT(DISTINCT group_id) as metric_value, 'group_stats' as report_type
FROM trajectory_groups 
WHERE dt = '${target_date}'

UNION ALL

SELECT 'avg_group_size' as metric_name, AVG(group_size) as metric_value, 'group_stats' as report_type
FROM trajectory_groups 
WHERE dt = '${target_date}'

UNION ALL

SELECT 'max_group_size' as metric_name, MAX(group_size) as metric_value, 'group_stats' as report_type
FROM trajectory_groups 
WHERE dt = '${target_date}'

-- 相似度统计
UNION ALL

SELECT 'avg_similarity_score' as metric_name, AVG(similarity_score) as metric_value, 'similarity_stats' as report_type
FROM trajectory_similarity 
WHERE dt = '${target_date}'

UNION ALL

SELECT 'high_similarity_pairs' as metric_name, COUNT(*) as metric_value, 'similarity_stats' as report_type
FROM trajectory_similarity 
WHERE dt = '${target_date}' AND similarity_score >= 0.7;
```

---

## 🚀 执行脚本

### 主执行脚本 `run_trajectory_analysis.sh`

```bash
#!/bin/bash

# 轨迹分析主执行脚本
# 用法: ./run_trajectory_analysis.sh 2024-01-01

TARGET_DATE=$1
if [ -z "$TARGET_DATE" ]; then
    echo "Usage: $0 <target_date>"
    echo "Example: $0 2024-01-01"
    exit 1
fi

echo "开始执行轨迹分析，目标日期: $TARGET_DATE"

# 设置Hive变量
export HIVE_OPTS="--hivevar target_date=$TARGET_DATE"

# 执行步骤记录
LOG_FILE="/data/logs/trajectory_analysis_${TARGET_DATE}.log"

{
echo "=== 轨迹分析开始 ==="
date

# 1. 数据预处理
echo "步骤1: 数据预处理..."
hive -e "SOURCE preprocess_trajectory_points.hql;" >> $LOG_FILE 2>&1

# 2. 特征工程
echo "步骤2: 特征工程..."
hive -e "SOURCE extract_trajectory_features.hql;" >> $LOG_FILE 2>&1

# 3. 共现分析
echo "步骤3: 时空共现分析..."
hive -e "SOURCE calculate_cooccurrence.hql;" >> $LOG_FILE 2>&1

# 4. 相似度计算
echo "步骤4: 轨迹相似度计算..."
hive -e "SOURCE calculate_similarity.hql;" >> $LOG_FILE 2>&1

# 5. 群体发现
echo "步骤5: 群体发现..."
hive -e "SOURCE discover_groups.hql;" >> $LOG_FILE 2>&1

# 6. 生成报告
echo "步骤6: 生成分析报告..."
hive -e "SOURCE generate_report.hql;" >> $LOG_FILE 2>&1

echo "=== 轨迹分析完成 ==="
date

} | tee -a $LOG_FILE

# 检查执行结果
if [ $? -eq 0 ]; then
    echo "轨迹分析执行成功"
    
    # 输出结果统计
    echo "=== 分析结果统计 ==="
    hive -e "SELECT report_type, metric_name, metric_value FROM trajectory_analysis_report WHERE dt='$TARGET_DATE' ORDER BY report_type, metric_name;"
else
    echo "轨迹分析执行失败，请检查日志: $LOG_FILE"
    exit 1
fi
```

---

## 📈 性能优化策略

### 1. 分区和分桶优化
```sql
-- 使用日期分区和手机号分桶
CREATE TABLE trajectory_points_bucketed (
    -- 字段定义同上
) PARTITIONED BY (dt STRING)
CLUSTERED BY (phone_number) INTO 50 BUCKETS
STORED AS ORC;
```

### 2. 索引优化
```sql
-- 为常用查询字段创建索引
CREATE INDEX trajectory_geohash_idx ON TABLE trajectory_points (geohash_prefix) 
AS 'COMPACT' WITH DEFERRED REBUILD;

CREATE INDEX trajectory_time_idx ON TABLE trajectory_points (hour_of_day, day_of_week) 
AS 'COMPACT' WITH DEFERRED REBUILD;
```

### 3. 数据压缩和存储格式
```sql
-- 使用ORC格式和压缩
SET hive.exec.orc.default.compress=ZLIB;
SET hive.exec.orc.default.compress.size=262144;
```

---

## 🔍 分析思路详解

### 1. **数据特征分析思路**
- **时空密度分析**：识别高密度区域和时间段
- **移动模式分类**：将用户分为固定型、规律型、随机型
- **活动热点发现**：识别常驻区域和工作生活圈

### 2. **相似度计算思路**
- **集合相似度**：Jaccard系数、重叠系数
- **序列相似度**：编辑距离、最长公共子序列
- **行为模式相似度**：时间分布、空间分布相似性

### 3. **群体发现思路**
- **连通组件**：基于相似度图的群体划分
- **层次聚类**：多粒度群体发现
- **社区检测**：基于模块度优化的社区划分

### 4. **异常检测思路**
- **轨迹异常**：与常规模式显著偏离
- **群体异常**：在群体中表现异常
- **时空异常**：异常时间和地点的活动

---

## 📊 结果解读指南

### 1. **相似度得分解读**
- `0.8-1.0`: 高度相似，很可能同行
- `0.6-0.8`: 显著相似，可能有关联
- `0.4-0.6`: 中等相似，需要进一步分析
- `0.0-0.4`: 相似度较低

### 2. **群体类型解读**
- **Pair(2人)**: 密切同行关系
- **Small Group(3-10人)**: 小团体活动
- **Large Group(10+人)**: 大型聚集活动

### 3. **行为模式分类**
- **居家型**: 活动范围小，夜间活动多
- **通勤型**: 早晚高峰规律移动
- **商务型**: 多地点活动，工作日活跃
- **随机型**: 无规律移动模式

---

## 🛠️ 运维监控

### 1. 作业监控脚本
```bash
#!/bin/bash
# monitor_trajectory_jobs.sh

# 监控作业状态
hive -e "SHOW PARTITIONS trajectory_analysis_report;" | grep "$(date +%Y-%m-%d)"

# 检查数据质量
hive -e "
SELECT 
    COUNT(*) as total_records,
    COUNT(DISTINCT phone_number) as unique_users,
    AVG(total_points) as avg_points_per_user
FROM user_trajectory_features 
WHERE dt = '$(date +%Y-%m-%d)';
"
```

### 2. 告警配置
```bash
# 数据完整性检查
if [ $(hive -e "SELECT COUNT(*) FROM trajectory_points WHERE dt='$TARGET_DATE';") -lt 1000 ]; then
    echo "警告: 数据量异常少" | mail -s "轨迹分析数据告警" admin@company.com
fi
```

---

## 📋 部署清单

### 环境要求
- ✅ Hadoop 3.x +
- ✅ Hive 3.x +
- ✅ 足够存储空间 (建议1TB+)
- ✅ 充足计算资源 (建议32GB+ RAM)

### 数据准备
- ✅ 话单数据导入HDFS
- ✅ 数据质量检查
- ✅ 分区策略制定

### 监控配置
- ✅ 作业调度配置
- ✅ 告警规则设置
- ✅ 日志监控配置

---

这个完整的Hive解决方案能够高效处理大规模话单数据，通过分布式计算发现同轨迹号码，为业务分析提供有力支持。方案具有良好的可扩展性和可维护性，适合生产环境部署。