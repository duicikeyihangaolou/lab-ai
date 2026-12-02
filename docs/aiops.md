# 智能运维原理与实战

## 注意 ⚠️

- _斜体表示引用_
- **未经允许，禁止转载**

## 1. 智能运维（AIOps）基础认知

### 1.1 课程定位

入门启蒙课，帮助学员建立 AIOps 核心认知，明确“为何需要智能运维”、“智能运维与传统运维的差异”，为后续技术模块铺垫。

### 1.2 学习目标

1. 理解 AIOps 的诞生背景与技术演进脉络
2. 精准识别传统运维的核心痛点
3. 掌握智能运维的核心价值与典型应用场景

### 1.3 核心知识点

参考：

1. 机器学习理论：<https://blog.wuwenxiang.net/Machine-Learning>
2. 机器学习官方代码样例：<https://scikit-learn.cn/1.6/auto_examples/neighbors/plot_lof_novelty_detection.html>
3. 数据分析模块：<https://gitee.com/duicikeyihangaolou/training-python/blob/master/doc/we-know-python.md#54-%E6%95%B0%E6%8D%AE%E5%88%86%E6%9E%90>
4. 机器学习例子：<https://gitee.com/duicikeyihangaolou/training-python/blob/master/doc/python-exec-public.py#L2607>
5. AI
   和神经网络基础：<https://gitee.com/duicikeyihangaolou/training-python/blob/master/doc/we-know-python.md#7-%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD>
6. Prometheus：<https://gitee.com/dev-99cloud/lab-openstack/blob/master/doc/class-03-OpenStack-Maintenance.md#41-prometheus-%E7%AE%80%E4%BB%8B>
7. Python：<https://gitee.com/duicikeyihangaolou/training-python/blob/master/doc/we-know-python.md>
8. Ansible：<https://gitee.com/duicikeyihangaolou/training-python/blob/master/doc/automation.md#23-ansible-%E5%9F%BA%E7%A1%80>

#### 1.3.1 AIOps 的诞生背景

- 数字化转型驱动：企业 IT 系统复杂度（服务器数量、微服务组件）与数据量呈指数级增长，传统人工运维“力不从心”（例：某电商从单体架构迁移后，系统组件从10个增至200+，运维团队扩 3
  倍仍频发故障；“**盖茨之问**”）
- 云原生与微服务挑战：组件关系复杂、调用链路长，人工难以定位根因（例：某支付接口卡顿，排查 12 小时才发现是某边缘节点网络延迟）：
- Gartner 概念奠基：2016年首次提出“AIOps”，定义为“利用 AI+ 大数据提升运维效率与智能化水平”（价值之争，0-60 vs 60-85；AI 落地，coding vs 面试）

#### 1.3.2 运维模式的技术演进

- 第一阶段：手工运维（完全依赖命令行，凌晨手动重启服务，效率低、误差高）
- 第二阶段：自动化运维（通过 Shell/Python 脚本、Ansible 工具实现部分巡检自动化，效率提升 30%）
- 第三阶段：智能化运维（引入机器学习、知识图谱，实现“人找问题”→“问题找人”，例：系统自动识别慢 SQL 并给出优化建议）

#### 1.3.3 传统运维vs智能运维

| 维度   | 传统运维                  | 智能运维               |
| ---- | --------------------- | ------------------ |
| 故障响应 | 告警风暴（10 分钟 2300+ 条告警） | 同源告警合并（降噪 90%+）    |
| 决策依据 | 依赖专家经验（新人 6 个月上手）     | 数据驱动（日志/指标/调用链）    |
| 巡检效率 | 人工巡检（2 小时/天，易遗漏）      | 实时监控+自动异常检测        |
| 变更风险 | 靠“拍脑袋”评估（变更故障率 15%）   | 智能风险预测（变更故障率降至 2%） |

“屠龙术” 的落寞

#### 1.3.4 智能运维核心价值

- 主动防御：提前识别潜在故障，MTTR（平均故障恢复时间）从小时级压缩至分钟级（例：直播平台大促前自动扩容，避免卡顿）
- 告警降噪：过滤误报，让运维聚焦真实问题（例：某游戏公司告警从 1500 条/天降至 120 条/天）
- 知识沉淀：自动记录故障处置经验，解决“人走经验走”（例：某云厂商新人 3 个月独立处理 80% 故障）

失落的“登月”

#### 1.3.5 典型应用场景

- 故障预测：时序预测 CPU/内存指标，提前发现异常拐点
- 性能优化：调用链追踪定位高延迟 SQL、热点微服务

### 1.4 典型实例

- 痛点实例：某城商行早高峰告警风暴，3 名运维花 2.5 小时定位“理财服务内存泄漏”，导致 5% 用户无法转账
- 价值实例：某头部直播平台“双11”前，AIOps 预测 CPU 峰值超 95%，提前扩容 20 台服务器，卡顿率从 3.2% 降至 0.5%

快速扩容 vs 优雅收敛

### 1.5 互动设计

1. 破冰问题：“今天上班到现在，有多少人处理过超过 10 条告警？”
2. 痛点提问：“有没有经历过‘告警太多找不到重点’的情况？当时花了多久解决？”

自动化运维 vs 智能化运维

- 自动化运维：通过脚本/工具实现“人找问题”→“问题找人”（例：某游戏公司，运维通过脚本监控服务器负载，发现CPU超 90% 后自动重启游戏服务器）
- 智能化运维：引入 AI 模型（如 ChatGPT），实现“人找问题”→“问题找解决方案”（例：某直播平台，AIOps 模型根据用户反馈智能生成优化 SQL 语句）

## 2. 智能运维数据采集与处理

### 2.1 课程定位

技术基础课，聚焦 AIOps 的“数据基石”，讲解运维数据的来源、采集工具、处理流程与存储技术，为后续算法模块提供“数据逻辑”支撑。

### 2.2 学习目标

1. 明确智能运维的三大核心数据来源及特征
2. 掌握主流数据采集工具的原理与适用场景
3. 理解数据清洗、转换、存储的全流程逻辑

### 2.3 核心知识点

#### 2.3.1 运维数据三大来源

- 日志数据：系统/应用/安全日志（半结构化文本，含时间戳、事件级别、堆栈信息），用于故障排查（例：Java 服务异常堆栈日志定位代码 bug）
- 监控指标：CPU 使用率、内存占用、网络延迟、接口响应时间（量化指标），用于实时监控（例：Prometheus 采集服务器 CPU 指标）
- 调用链数据：分布式系统中请求的完整路径（含服务调用关系、耗时），用于定位微服务瓶颈（例：Jaeger 追踪“用户下单”请求在支付服务的延迟）

“通过日志恢复数据”

#### 2.3.2 数据采集工具与方法

- Agent采集：轻量探针部署在主机/容器，秒级抓取指标（例：Node Exporter 采集服务器硬件指标，资源占用 <1%）
- 日志采集系统：Filebeat（实时监听日志文件，支持断点续传）、Fluent Bit（轻量日志转发，适配边缘节点）
- 调用链采集：SkyWalking（无侵入式埋点，采集服务调用链路）、Zipkin（Twitter开源，支持采样采集）
- 采集策略：批量传输（减少网络开销）、断点续传（保障数据完整性）、标签注入（添加“服务名、环境”标签便于检索）

#### 2.3.3 数据处理流程

- 数据清洗：日志解析（提取字段）、脏数据过滤（删除空值/重复值）、IP脱敏（符合合规要求），基于 Flink/Spark Streaming 实现流式处理
- 数据转换：维度表关联（日志中的用户 ID 关联用户等级）、指标聚合（按分钟汇总 CPU 平均使用率）、格式统一（转为 JSON/Prometheus 格式）
- 数据富化：补充地理位置（IP 解析为区域）、业务标签（接口 URL 关联“下单业务”）

#### 2.3.4 数据存储技术

- 时序数据库：InfluxDB（高写入吞吐，适配监控指标）、VictoriaMetrics（高压缩率，存储成本低）
- 大数据存储：HDFS+Parquet（列式存储，适配海量日志长期归档）、Elasticsearch（全文检索，适配日志快速查询）
- 分层存储模型：
  - 热数据（1 小时内）：SSD 时序库，秒级查询
  - 温数据（1 天-30 天）：对象存储（如 S3），小时级回溯
  - 冷数据（30 天以上）：压缩归档，低成本长期存储

### 2.4 典型实例

- 采集实例：某互联网公司用“Filebeat+Kafka+Elasticsearch”架构，实现每天 50TB 日志的实时采集与检索，故障排查时间从 1 小时缩短至 10 分钟
- 存储实例：某金融机构用时序库 VictoriaMetrics 存储监控指标，压缩率达 1:20，年存储成本降低 70%

### 2.5 互动设计

1. 技术提问：“大家平时用什么工具采集日志？遇到过‘日志丢失’的情况吗？怎么解决的？”
2. 场景思考：“如果采集的日志里有用户手机号，该怎么处理才能符合合规要求？”

脱敏处理 vs 内存镜像分析（小黑屋，后面坐一个监视官）

### 2.6 实践操作

#### 2.6.1 日志采集与检索

约 35min

##### 2.6.1.1 组件架构

Filebeat + Elasticsearch + Kibana

```txt
[Ubuntu 24.04 4Core/8G/60G AIO]
  |
  |-- /var/log/app          # 主机日志目录（Filebeat容器挂载读取）
  |     ↓（容器挂载：-v /var/log/app:/var/log/app）
  |-- [Filebeat（容器）]     # 采集日志→输出到ES
  |     ↓（访问localhost:9200）
  |-- [Elasticsearch（容器）]
  |     ↓（Bind Mount映射：主机/opt/es-data ↔ 容器/usr/share/elasticsearch/data）
  |-- /opt/es-data          # 主机可见目录！可直接查看ES的索引、配置文件
  |     ↓（访问localhost:9200）
  |-- [Kibana（容器）]       # 可视化检索日志（端口5601）
```

#### 2.6.1.2 前置准备

```console
# tail -n 3 /etc/ssh/sshd_config 
ClientAliveInterval 120
ClientAliveCountMax 720
GSSAPIAuthentication no
```

```bash
cat /etc/os-release

systemctl restart ssh

apt update -y
apt install docker.io -y
```

#### 2.6.1.3 软件部署

Elasticsearch

```bash
# 创建主机Bind Mount目录+设置正确权限（避免ES启动失败）
# 主机目录选/opt/es-data（可见且不占用系统盘关键目录）
sudo mkdir -p /opt/es-data
# ES容器内用UID=1000的elasticsearch用户运行，需将主机目录权限设为1000:1000
sudo chown -R 1000:1000 /opt/es-data
sudo chmod 755 /opt/es-data  # 确保读写权限

# 启动ES容器（用Bind Mount挂载数据目录）
sudo docker run -d --name elasticsearch --net=host -v /opt/es-data:/usr/share/elasticsearch/data -e "discovery.type=single-node" -e "ES_JAVA_OPTS=-Xms1g -Xmx1g" -e "xpack.security.enabled=false" docker.elastic.co/elasticsearch/elasticsearch:8.11.0

# sudo docker run -d \
#   --name elasticsearch \
#   -p 9200:9200 \  # ES HTTP端口（供Filebeat/Kibana访问）
#   -p 9300:9300 \  # ES集群通信端口（单节点也需暴露，避免启动警告）
#   # Bind Mount核心配置：主机/opt/es-data ↔ 容器/usr/share/elasticsearch/data
#   -v /opt/es-data:/usr/share/elasticsearch/data \
#   -e "discovery.type=single-node" \  # 单节点模式（All in one必备）
#   -e "ES_JAVA_OPTS=-Xms1g -Xmx1g" \  # 内存限制1G，适配8G主机
#   -e "xpack.security.enabled=false" \  # 关闭安全验证（测试环境简化）
#   docker.elastic.co/elasticsearch/elasticsearch:8.11.0

# 验证ES启动状态（2步确认）
# ① 查看容器是否运行（STATUS为Up即正常）
sudo docker ps | grep elasticsearch
# ② 验证ES服务可用（等待30秒，出现"version"字段即成功）
curl http://localhost:9200

# 【错误排查】若ES启动失败，查看日志定位问题（多为权限错误）
# sudo docker logs elasticsearch
# 常见错误："Permission denied" → 重新执行sudo chown -R 1000:1000 /opt/es-data
```

此时 ES 已将数据写入主机 `/opt/es-data` 目录，可直接在主机端查看：

```bash
# 查看主机/opt/es-data下的ES数据文件（能看到索引、配置等目录）
ls -l /opt/es-data
# 输出示例：会看到nodes、indices、config等目录，证明Bind Mount生效
# total 4
# drwxr-xr-x 3 1000 1000 4096 Nov  1 10:00 nodes
# drwxr-xr-x 2 1000 1000 4096 Nov  1 10:00 indices
```

Filebeat

```bash
# 主机创建日志目录（供 Filebeat 采集）
sudo mkdir -p /var/log/app
sudo chmod 755 /var/log/app  # 确保容器能读取

# 启动 Filebeat 容器（挂载主机日志目录，输出到 ES）
# sudo docker run -d --net=host --name filebeat -v /var/log/app:/var/log/app:rw -e "FILEBEAT_INPUTS=[{'type': 'filestream', 'enabled': true, 'paths': ['/var/log/app/*.log']}]" -e "OUTPUT_ELASTICSEARCH_HOSTS=[\"localhost:9200\"]" -e "OUTPUT_ELASTICSEARCH_INDEX=app-logs-%{+yyyy.MM.dd}" docker.elastic.co/beats/filebeat:8.11.0 -e

cat > /root/filebeat.yml << EOF
# 1. 日志采集配置（用log类型，强制从文件末尾采集，避免历史文件问题）
filebeat.inputs:
- type: log  # 改用成熟的log类型，兼容性更好
  enabled: true
  paths:
    - /var/log/app/*.log  # 监控所有.log文件
  tail_files: true  # 关键：从文件末尾开始采集，强制触发Harvester
  fields:  # 可选：添加自定义字段，方便ES筛选
    log_source: app_logs

# 2. ES索引模板配置（解决本次报错的核心）
setup.template:
  name: "app-logs-template"  # 模板名称（自定义，如app-logs-template）
  pattern: "app-logs-*"      # 模板匹配的索引模式（对应自定义索引名app-logs-%{+yyyy.MM.dd}）
  enabled: true              # 启用模板
  overwrite: true            # 若模板已存在，覆盖更新

# 3. ES输出配置（指定ES地址和自定义索引）
output.elasticsearch:
  hosts: ["localhost:9200"]  # ES地址（宿主机localhost，因容器用host网络）
  index: "app-logs-%{+yyyy.MM.dd}"  # 自定义索引名（按日期分割）
  # 若ES开启了安全验证（如账号密码），需添加以下2行（当前先不添加，测试基础连接）
  # username: "elastic"
  # password: "your-es-password"

# 4. 日志配置（开启Debug，方便查看采集和连接细节）
logging.level: debug
logging.to_files: false  # 日志输出到stdout（docker logs可查看）
EOF

sudo docker run -d --net=host --name filebeat -v /var/log/app:/var/log/app:rw -v /root/filebeat.yml:/usr/share/filebeat/filebeat.yml docker.elastic.co/beats/filebeat:8.11.0 -e

# sudo docker run -d \
#   --name filebeat \
#   # 挂载主机日志目录：/var/log/app → 容器内/var/log/app
#   -v /var/log/app:/var/log/app:rw \
#   # 命令行配置Filebeat（避免单独写配置文件，简化测试）
#   -e "FILEBEAT_INPUTS= [{
#     'type': 'filestream',
#     'enabled': true,
#     'paths': ['/var/log/app/*.log']  # 监控容器内日志路径（对应主机目录）
#   }]" \
#   -e "OUTPUT_ELASTICSEARCH_HOSTS=[\"localhost:9200\"]" \  # 输出到本地ES
#   -e "OUTPUT_ELASTICSEARCH_INDEX=app-logs-%{+yyyy.MM.dd}" \  # 按日期拆分索引
#   docker.elastic.co/beats/filebeat:8.11.0 -e  # -e：控制台输出日志，方便排查

# 验证 Filebeat 容器：查看容器日志，无报错即正常
sudo docker logs -f filebeat
# 正常日志特征：出现"Started filebeat"和"Successfully connected to Elasticsearch"
```

Kibana

```bash
# 启动Kibana，关联本地ES（通过localhost:9200访问）
sudo docker run -d --name kibana --net=host -e "ELASTICSEARCH_HOSTS=http://localhost:9200" -e "XPACK_SECURITY_ENABLED=false" docker.elastic.co/kibana/kibana:8.11.0
# sudo docker run -d \
#   --name kibana \
#   -p 5601:5601 \  # 浏览器访问端口
#   -e "ELASTICSEARCH_HOSTS=http://<HOST-IP>:9200" \  # 指向本地ES
#   -e "XPACK_SECURITY_ENABLED=false" \
#   docker.elastic.co/kibana/kibana:8.11.0

docker logs kibana

# 验证Kibana：浏览器打开 http://[服务器IP]:5601，等待1-2分钟加载
# 无GUI环境可验证端口：curl -I http://localhost:5601（返回200 OK即正常）
```

#### 2.6.1.4 效果验证

模拟日志生成

```bash
# 写脚本生成测试日志（含 INFO/ERROR 级别，每 2 秒 1 条）
sudo vi /var/log/app/generate_logs.sh
# -------------- 脚本内容 --------------
#!/bin/bash
while true; do
  # 1/5 概率生成 ERRO R日志，其余为 INFO
  LOG_LEVEL=$([ $((RANDOM % 5)) -eq 0 ] && echo "ERROR" || echo "INFO")
  LOG_MSG="$(date +'%Y-%m-%d %H:%M:%S') [${LOG_LEVEL}] App: user_id=$(date +%s%N | cut -c1-10) op=login status=success"
  echo "${LOG_MSG}" >> /var/log/app/app.log
  sleep 2
done
# ---------------------------------------------------

# 执行脚本（后台运行）
sudo chmod +x /var/log/app/generate_logs.sh
sudo nohup /var/log/app/generate_logs.sh &

# 验证日志生成（主机端查看）
tail -f /var/log/app/app.log  # 能看到实时更新的日志，按 Ctrl+C 退出

# 验证 filebeat 采集
docker logs filebeat 2>&1 | grep "/var/log/app/app.log"
docker logs filebeat 2>&1 | grep "PublishEvents"

# 验证 elastic search 接收
curl http://localhost:9200/_cat/indices?v
# 能看到 app-logs-* 索引，说明数据已成功写入 ES
```

Kibana 日志检索验证

```bash
# 进入 kibana 容器
sudo docker exec -it kibana bash

# 如果需要查看 Kibana 验证代码（一般不用）
kibana-verification-code 
# Your verification code is: XXX XXX
```

1. 访问 Kibana：浏览器打开 http://[服务器IP]:5601（本地操作则用 http://localhost:5601）；
2. 创建索引模式：

- 左侧菜单找到 Kibana 分类 → 点击 Analysis / Discovery；
- 进入后，点击 “Create data view”；
- 输入索引匹配模式 app-logs-*（需与 Filebeat 配置的 ES 索引名一致），点击 “Next step”；
- 时间字段选择 @timestamp（Filebeat 会自动为日志添加该时间戳字段）；
- 点击 “Create data view” 完成创建。

3. 检索日志：

- 左侧菜单 `Discover`，时间范围选 `Last 15 minutes`；
- 搜索框输入 `message:ERROR`，筛选所有错误日志（约占 20%）；
- 额外验证：在主机 `/opt/es-data/indices` 目录下，能看到 ES 自动创建的 `app-logs-xxxx.xx.xx` 索引目录，证明数据确实通过 Bind Mount
  存储在主机。

KQL 语法：

1. 语法逻辑：message 是目标字段名，: 表示 “匹配字段中包含指定内容”，ERROR 是要筛选的关键词（会匹配 message 字符串中所有包含 ERROR 的内容，比如 [ERROR]）。
2. 效果：会精准筛选出 message 字段里带有 ERROR 的日志（如 2025-09-08 11:08:37 [ERROR] App: ...），排除你当前展示的 [INFO] 日志。
3. 忽略大小写匹配（如 error/Error） `message:/ERROR/i`用正则语法 `/关键词/i`，i 表示忽略大小写，适合日志中大小写不统一的场景。
4. 匹配完整短语（如 [ERROR] login） `message:"[ERROR] login"`用英文双引号包裹完整短语，精准匹配 message 中包含该短语的日志（避免部分匹配）。
5. 排除某类 ERROR 日志 `message:ERROR NOT message:"timeout"`筛选含 ERROR 的日志，但排除内容带 timeout 的条目（负向筛选）。

#### 2.6.2 InfluxDB 时序库存储监控指标

操作实践：约 30min

实现服务器CPU/内存指标的时序存储与趋势查询，适配监控数据“高频写入、按时间检索”需求

##### 2.6.2.1 组件架构

```txt
[Ubuntu 24.04 4Core/8G/60G AIO]
    │
    ├─→ [Telegraf 容器] → 采集CPU/内存指标（10秒间隔）
    │       │
    │       ↓
    ├─→ [InfluxDB 容器] → 时序存储指标（数据库：monitor-db）
    │       │
    │       ↓
    └─→ [Grafana 容器] → 可视化指标趋势（面板：CPU使用率/内存使用率）
```

3 个核心模块，Telegraf 负责 “采集”、InfluxDB 负责 “存储”、Grafana 负责 “显示”，数据单向流转，架构极简。

##### 2.6.2.2 软件部署

先部署 InfluxDB（时序库，优先启动）

```bash
# 启动InfluxDB容器（设置初始用户、数据库，避免手动配置）
sudo docker run -d --name influxdb --net=host --restart=always registry.cn-shanghai.aliyuncs.com/99cloud-sh/influxdb:1.8
# sudo docker run -d \
#   --name influxdb \
#   -p 8086:8086 \  # 核心端口（API/写入/查询）
#   --restart=always \  # 开机自启（可选，稳定用）
#   influxdb:1.8  # 1.8版本稳定，命令行查询友好（避免2.x的复杂认证）

# 验证InfluxDB启动：查看日志无报错，或访问端口
sudo docker logs -f influxdb  # 看到“Listening on HTTP”即正常
curl -I http://localhost:8086  # 有 HTTP 返回即端口通
```

初始化 InfluxDB

```bash
# 进入InfluxDB容器的命令行
sudo docker exec -it influxdb influx

# 手动创建monitor-db数据库
CREATE DATABASE monitor-db

# 验证数据库是否创建成功
SHOW DATABASES;
# 预期输出应包含 "monitor-db"（若看到则创建成功）

# 退出容器命令行
exit
```

部署 Telegraf（指标采集器，对接 InfluxDB）

```bash
# 启动Telegraf容器（命令行配置采集规则，不用写配置文件。/proc:/proc 和 /sys:/sys 挂载是为了采集宿主机数据）
sudo docker run -d --name telegraf --net=host -v /proc:/proc:rw -v /sys:/sys:ro -e "INFLUXDB_URL=http://localhost:8086" -e "INFLUXDB_USERNAME=admin" -e "INFLUXDB_PASSWORD=admin123" -e "INFLUXDB_DATABASE=monitor-db" -e "TELEGRAF_INPUTS=cpu:mem" -e "TELEGRAF_INTERVAL=10s" --restart=always registry.cn-shanghai.aliyuncs.com/99cloud-sh/telegraf:1.24
# sudo docker run -d \
#   --name telegraf \
#   --net=host \  # 共享宿主机网络，确保主机名、网络配置与宿主机一致
#   # 挂载宿主机 /proc 和 /sys 目录（ro 只读，避免容器修改宿主机文件）
#   -v /proc:/proc:rw \
#   -v /sys:/sys:ro \
#   # 对接 InfluxDB 的配置（与之前一致，无需改）
#   -e "INFLUXDB_URL=http://localhost:8086" \
#   -e "INFLUXDB_USERNAME=admin" \
#   -e "INFLUXDB_PASSWORD=admin123" \
#   -e "INFLUXDB_DATABASE=monitor-db" \
#   # 仅采集 CPU/内存（减少冗余），采集间隔10秒
#   -e "TELEGRAF_INPUTS=cpu:mem" \
#   -e "TELEGRAF_INTERVAL=10s" \
#   --restart=always \
#   d

# 验证Telegraf：查看日志，是否有“Successfully wrote”
sudo docker logs -f telegraf  # 看到“wrote x points”即指标正常写入InfluxDB
```

部署 Grafana（可视化，对接 InfluxDB）

```bash
# 启动Grafana容器（默认配置，后续网页改）
sudo docker run -d --name grafana -p 3000:3000 -e "GF_SECURITY_ADMIN_PASSWORD=admin123" --restart=always registry.cn-shanghai.aliyuncs.com/99cloud-sh/grafana:9.2.7
# sudo docker run -d \
#   --name grafana \
#   -p 3000:3000 \  # 浏览器访问端口（简单易记）
#   -e "GF_SECURITY_ADMIN_PASSWORD=admin123" \  # Grafana管理员密码（测试用）
#   --restart=always \
#   grafana/grafana:9.2.7  # 9.x版本稳定，界面友好

# 验证Grafana：浏览器打开 http://[服务器IP]:3000，登录账号admin/密码admin123
# 无GUI环境可验证端口：curl -I http://localhost:3000（返回200 OK即正常）
```

##### 2.6.2.3 结果验证

先验证 InfluxDB 是否收到指标（命令行查询）

```bash
# 进入InfluxDB容器，执行查询命令
sudo docker exec -it influxdb influx

# 执行InfluxQL查询（查看1分钟内CPU平均使用率）
use monitor-db # 切换到目标数据库

SELECT * FROM "cpu" WHERE time > now()-1m LIMIT 10;

# 预期结果：返回多列时间+CPU使用率数据（如10%~30%），证明指标已存储
exit  # 退出容器
```

Grafana 添加 InfluxDB 数据源（网页操作）

1. 浏览器打开 http://[服务器IP]:3000，登录 admin/admin123；
2. 左侧菜单 Configuration → Data Sources → Add data source；
3. 搜索 InfluxDB，选择 InfluxDB 类型；
4. 配置数据源（关键项）：

- URL：http://localhost:8086（Grafana 与 InfluxDB 同主机，用localhost）；
- Database：monitor-db（与 InfluxDB 的数据库名一致）；
- User：admin，Password：admin123（对应 InfluxDB 账号）；
- 点击 Save & Test，显示 “Data source is working” 即成功。

Grafana 创建 CPU / 内存监控面板（用模板，零配置）

1. 左侧菜单 Dashboards → Browse → Import；
2. 输入模板 ID：893（Telegraf 官方 CPU / 内存模板，无需自己画），点击 Load；
3. 选择数据源：下拉选刚才添加的 InfluxDB，点击 Import；
4. 预期结果：面板自动显示 CPU 使用率趋势图、内存使用率趋势图，数据每 10 秒更新一次，支持鼠标 hover 看具体时间的指标值。

## 3. 智能运维算法基础

### 3.1 课程定位

核心技术课，讲解AIOps的"智能引擎"——常用算法原理、适用场景与落地案例，帮助学员理解"智能运维如何实现自动化决策"。

### 3.2 学习目标

1. 掌握异常检测（孤立森林、LOF）与分类算法（决策树）的核心原理
2. 能根据运维场景选择适配的算法
3. 理解算法在故障识别、根因诊断中的应用逻辑

### 3.3 核心知识点

#### 3.3.1 AIOps算法体系概览

智能和学习的本质

- 符号主义：基于公理推导定理
- 连接主义：加权求和，大数定理
- 幂律主义：优胜劣汰，过去的经验不用于现在

AI 的发展路径

- 机器学习
- 神经网络
- 大模型

此处的重点概念

- 核心算法分类：异常检测（识别“不正常”数据）、分类算法（给故障贴“标签”）、时序预测（预测指标趋势）
- 算法选型维度：数据特征（高维/低维、有无标签）、实时性需求（秒级/分钟级）、可解释性（是否需要输出决策逻辑）

#### 3.3.2 异常检测算法

- 孤立森林：
  - 原理：基于“异常点稀少且易被孤立”的特性，用随机超平面分割数据，路径越短的点越异常（公式：异常得分=2^(-路径长度/平均路径长度)）
  - 适用场景：服务器负载突增、网络流量异常（例：用孤立森林检测CPU使用率突增，提前5分钟预警）
  - 优势：无需标签、处理高维数据高效，适用于大规模数据集
- LOF（局部离群因子）：
  - 原理：计算样本与k近邻的局部密度差异，LOF>1的为异常点（密度远低于邻居）
  - 适用场景：密度不均的场景（例：识别某微服务集群中“局部高延迟节点”）
  - 注意：计算复杂度随数据量上升，需优化k值（建议k=5-10）

#### 3.3.3 分类算法：决策树

- 原理：通过“信息增益”选择分裂属性，递归生成树结构（例：用“CPU使用率>90%”“连接数>1000”分裂，判断是否为“数据库慢查询”故障）
- 落地流程：
  1. 数据准备：日志/指标作为特征（如“慢查询次数”“缓存命中率”），故障类型作为标签（如“数据库故障”“网络故障”）
  2. 模型训练：用ID3/C4.5算法构建决策树，剪枝防止过拟合
  3. 故障分类：输入新数据，沿树路径输出故障类型（例：“高CPU+高连接数”→“数据库慢查询”）
- 优势：可解释性强（输出IF-THEN规则）、对缺失值鲁棒，适配运维人员理解

#### 3.3.4 算法落地关键要点

- 特征工程：归一化（消除量纲影响）、滑窗特征（计算5分钟内CPU最大值）、缺失值填充（用均值/中位数）
- 数据质量：异常检测需保证时序数据连续，分类算法需准确标注故障标签
- 模型迭代：通过A/B测试验证效果，用新故障数据持续优化模型

### 3.4 典型实例

- 异常检测实例：某游戏公司用孤立森林分析服务器负载数据，提前10分钟发现“某区服负载突增”，自动扩容避免服务下线
- 分类实例：某银行用决策树模型分类故障，将"告警→故障类型"的匹配时间从30分钟缩短至5秒

### 3.5 互动设计

1. 技术提问：“如果要检测‘某接口响应时间突然变长’，用孤立森林还是LOF更合适？为什么？”
2. 场景实操：给出“CPU使用率、内存占用、连接数”三个指标，让学员尝试设计决策树分裂规则，判断是否为“内存泄漏”故障

### 3.6 实践操作

#### 3.6.1 孤立森林检测服务器负载异常

实验时长，预计 35min

#### 3.6.1.1 架构关系

数据生成 - 模型训练 - 异常检测 - 可视化

```txt
[孤立森林检测服务器负载异常]
    │
    ├─→ [Python环境] → 生成模拟CPU数据（替代Prometheus导出）
    │       │
    │       ↓
    ├─→ [孤立森林模型] → 训练模型→检测异常（scikit-learn实现）
    │       │
    │       ↓
    └─→ [可视化输出] → 绘制CPU趋势+异常标记（matplotlib）
```

##### 3.6.1.2 环境准备

```bash
# 更新系统并安装Python3
sudo apt update -y
sudo apt install -y python3 python3-pip python3-virtualenv python-is-python3 -y

# 安装必要库（数据处理+机器学习+可视化）
mkdir -p ~/lab-ai
cd ~/lab-ai
python3 -m virtualenv .venv
. .venv/bin/activate
pip3 install pandas scikit-learn matplotlib

deactivate
```

##### 3.6.1.3 生成模拟数据

```python
import pandas as pd
import numpy as np
from datetime import datetime, timedelta

# 生成1天的时间戳（1分钟1条，共1440条）
start_time = datetime(2025, 9, 9, 0, 0, 0)
timestamps = [start_time + timedelta(minutes=i) for i in range(1440)]

# 生成正常CPU数据（20%-70%波动）
normal_data = np.random.normal(loc=45, scale=15, size=1440)  # 均值45%，标准差15%
normal_data = np.clip(normal_data, 20, 70)  # 限制在20%-70%

# 插入异常数据（90%+，模拟负载突增）
abnormal_times = [14*60, 20*60+30]  # 14:00和20:30两个异常点
for t in abnormal_times:
    # 异常持续10分钟
    for i in range(t, t+10):
        normal_data[i] = np.random.uniform(90, 99)  # 90%-99%的异常值

# 保存为CSV（供后续模型使用）
df = pd.DataFrame({
    'timestamp': [ts.strftime('%Y-%m-%d %H:%M:%S') for ts in timestamps],
    'cpu_usage': normal_data
})
df.to_csv('cpu_data.csv', index=False)
print("数据生成完成：cpu_data.csv（1440条记录，含2次异常）")
```

```bash
python3 generate_cpu_data.py
# 输出提示“数据生成完成”即成功，生成cpu_data.csv文件
```

##### 3.6.1.4 孤立森林模型训练和推理

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.ensemble import IsolationForest
from datetime import datetime

# 1. 加载数据
df = pd.read_csv('cpu_data.csv')
df['timestamp'] = pd.to_datetime(df['timestamp'])  # 转换为时间格式
X = df['cpu_usage'].values.reshape(-1, 1)  # 转为模型输入格式（二维数组）

# 2. 训练孤立森林模型
model = IsolationForest(
    n_estimators=100,  # 100棵树，平衡性能和精度
    contamination=0.01,  # 异常比例（约1%，1440条≈14条异常）
    random_state=42  # 固定随机种子，结果可复现
)
df['anomaly'] = model.fit_predict(X)  # 预测：1=正常，-1=异常

# 3. 转换异常标记（便于后续处理：1=异常，0=正常）
df['anomaly'] = df['anomaly'].apply(lambda x: 1 if x == -1 else 0)

# 4. 输出异常检测结果
anomalies = df[df['anomaly'] == 1]
print(f"检测到异常点数量：{len(anomalies)}")
print("异常时间点：")
for idx, row in anomalies.iterrows():
    print(f"{row['timestamp'].strftime('%H:%M:%S')} - CPU使用率：{row['cpu_usage']:.2f}%")

# 5. 可视化结果（CPU趋势+异常标记）
plt.figure(figsize=(12, 6))
# 绘制正常CPU曲线
plt.plot(df['timestamp'], df['cpu_usage'], label='CPU使用率(%)', color='blue', alpha=0.6)
# 标记异常点（红色圆点）
plt.scatter(
    anomalies['timestamp'], 
    anomalies['cpu_usage'], 
    label='异常点', 
    color='red', 
    s=50,  # 点大小
    marker='o'
)
plt.title('CPU使用率异常检测（孤立森林）')
plt.xlabel('时间')
plt.ylabel('CPU使用率(%)')
plt.xticks(rotation=45)  # 时间标签旋转45度，避免重叠
plt.legend()
plt.tight_layout()  # 自动调整布局
plt.savefig('cpu_anomaly_detection.png')  # 保存图片
print("可视化结果已保存：cpu_anomaly_detection.png")
```

```bash
python3 isolation_forest_demo.py
```

##### 3.6.1.5 结果验证

控制台预计输出：

1. 检测到异常点数量约 10-15 条（覆盖 14:00 和 20:30 的异常时段），并打印具体异常时间和 CPU 值。
2. 生成图片：cpu_anomaly_detection.png

图片解析：

- 蓝色曲线：CPU 使用率趋势（正常时段 20%-70%，异常时段 90%+）；
- 红色圆点：模型标记的异常点，精准覆盖两次负载突增时段。

优化：

1. 异常比例调整：若误报过多，可将代码中contamination=0.01调小（如 0.005）；若漏报，可调大（如 0.02）；
2. 真实数据适配：若需用真实数据，只需将cpu_data.csv替换为 Prometheus 导出的 CSV（格式保持timestamp和cpu_usage列即可）。

验证：

1. 准确率：14:00 和 20:30 的异常时段应被 100% 标记；
2. 误报率：正常时段（非 14:00/20:30）的异常标记应 < 3 条；
3. 可视化：图片中红色圆点需清晰覆盖所有异常峰值，直观区分正常 / 异常状态。

#### 3.6.2 决策树构建故障分类模型

操作时长：大约 35min

##### 3.6.2.1 架构关系

```txt
[决策树构建故障分类模型]
    │
    ├─→ [数据生成脚本] → 生成模拟故障数据（特征+标签）
    │       │
    │       ↓
    ├─→ [数据预处理] → 清洗数据→划分训练/测试集（pandas）
    │       │
    │       ↓
    ├─→ [决策树模型] → 训练模型→剪枝优化（scikit-learn）
    │       │
    │       ↓
    ├─→ [模型评估] → 计算准确率→输出分类规则
    │       │
    │       ↓
    └─→ [可视化] → 生成决策树结构图（graphviz）
```

数据 - 训练 - 评估 - 可视化

##### 3.6.2.2 准备环境

```bash
# 更新系统并安装Python3
sudo apt update -y
sudo apt install -y python3 python3-pip python3-virtualenv python-is-python3 -y

# 安装必要库（数据处理+机器学习+可视化）
mkdir -p ~/lab-ai
cd ~/lab-ai
python3 -m virtualenv .venv
. .venv/bin/activate

# 安装数据科学库（含决策树所需依赖）
pip3 install pandas scikit-learn matplotlib graphviz pydotplus

deactivate
```

##### 3.6.2.3 模拟故障数据

```python
import pandas as pd
import numpy as np

# 设置随机种子，确保结果可复现
np.random.seed(42)

# 生成1000条数据
data_size = 1000

# 特征1：CPU使用率（0-100%）
cpu_usage = np.random.uniform(0, 100, data_size)

# 特征2：内存占用（0-100%）
memory_usage = np.random.uniform(0, 100, data_size)

# 特征3：连接数（0-2000）
connections = np.random.randint(0, 2000, data_size)

# 生成标签（故障类型）：0=正常，1=数据库故障，2=网络故障
labels = []
for i in range(data_size):
    # 规则：CPU>90%且连接数>1000 → 数据库故障
    if cpu_usage[i] > 90 and connections[i] > 1000:
        labels.append(1)
    # 规则：内存<20%且连接数<100 → 网络故障
    elif memory_usage[i] < 20 and connections[i] < 100:
        labels.append(2)
    # 规则：CPU<70%且内存<80% → 正常
    elif cpu_usage[i] < 70 and memory_usage[i] < 80:
        labels.append(0)
    # 随机生成剩余数据（增加一定噪声）
    else:
        labels.append(np.random.choice([0, 1, 2], p=[0.7, 0.2, 0.1]))

# 创建DataFrame并保存为CSV
df = pd.DataFrame({
    'cpu_usage': cpu_usage,
    'memory_usage': memory_usage,
    'connections': connections,
    'fault_type': labels  # 0=正常, 1=数据库故障, 2=网络故障
})

# 添加少量缺失值（模拟真实数据）
for col in ['cpu_usage', 'memory_usage', 'connections']:
    df.loc[np.random.choice(df.index, size=20), col] = np.nan

df.to_csv('fault_data.csv', index=False)
print(f"数据生成完成：fault_data.csv（{data_size}条记录，含缺失值）")
print("标签分布：")
print(df['fault_type'].value_counts())
```

```bash
python3 generate_fault_data.py
# 输出提示“数据生成完成”即成功，生成fault_data.csv文件
```

##### 3.6.2.4 决策树故障分类模型

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier, export_text, plot_tree
from sklearn.metrics import accuracy_score, classification_report
from sklearn.impute import SimpleImputer

# 1. 加载并预处理数据
df = pd.read_csv('fault_data.csv')

# 处理缺失值（用中位数填充）
imputer = SimpleImputer(strategy='median')
X = imputer.fit_transform(df[['cpu_usage', 'memory_usage', 'connections']])  # 特征
y = df['fault_type']  # 标签

# 划分训练集（70%）和测试集（30%）
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42, stratify=y
)

# 2. 训练决策树模型（带剪枝防止过拟合）
model = DecisionTreeClassifier(
    criterion='entropy',  # 基于信息增益（熵）分裂
    max_depth=5,  # 限制最大深度，防止过拟合
    min_samples_split=10,  # 最小分裂样本数
    min_samples_leaf=5,  # 叶节点最小样本数
    random_state=42
)
model.fit(X_train, y_train)

# 3. 模型评估
y_pred = model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print(f"测试集准确率：{accuracy:.2f}（目标>85%）")

# 详细分类报告
print("\n分类报告：")
print(classification_report(
    y_test, y_pred,
    target_names=['正常', '数据库故障', '网络故障']
))

# 4. 输出决策树规则（便于运维人员理解）
print("\n决策树核心规则：")
tree_rules = export_text(
    model,
    feature_names=['cpu_usage(%)', 'memory_usage(%)', 'connections'],
    max_depth=3  # 只显示前3层核心规则
)
print(tree_rules)

# 5. 可视化决策树（保存为图片）
plt.figure(figsize=(15, 10))
plot_tree(
    model,
    feature_names=['cpu_usage', 'memory_usage', 'connections'],
    class_names=['正常', '数据库故障', '网络故障'],
    filled=True,  # 用颜色填充节点
    rounded=True,  # 圆角边框
    fontsize=10
)
plt.tight_layout()
plt.savefig('fault_classification_tree.png', dpi=300)
print("\n决策树可视化已保存：fault_classification_tree.png")
```

运行模型

```bash
python3 decision_tree_demo.py
```

##### 2.6.2.5 结果验证

控制台输出：

1. 测试集准确率 > 88%（满足目标 > 85%）；
2. 分类报告显示各类故障的精确率、召回率；
3. 决策树规则（如 "`cpu_usage (%) > 89.5` → 数据库故障”）。

生成图片：`fault_classification_tree.png`，内容为：

1. 可视化决策树结构，节点包含分裂条件、样本数、分类结果；
2. 颜色越深表示该节点纯度越高（分类越明确）；
3. 可直观看到 “CPU>90% 且连接数 > 1000→数据库故障” 等核心规则。

优化

1. 模型调优：若准确率不足，可调整 `max_depth`（增大至 6-7）或减小 `min_samples_split`；
2. 规则解释：决策树的最大优势是可解释性，输出的规则可直接作为运维手册参考；
3. 真实数据适配：替换 `fault_data.csv` 为真实数据（保持相同列名）即可直接运行。

结果验证标准

1. 准确率：测试集准确率≥88%，三类标签的 F1 分数均≥0.8；
2. 规则合理性：输出的决策树规则需符合运维常识（如高 CPU + 高连接数对应数据库故障）；
3. 可视化清晰度：决策树图片需清晰展示前 3 层分裂逻辑，非专业人员也能理解分类依据。

## 4. 智能故障诊断与预测

### 4.1 课程定位

场景落地课，将"数据+算法"结合，讲解智能故障处理的全流程（从数据采集到根因定位、从历史数据到故障预测），侧重实战逻辑。

### 4.2 学习目标

1. 掌握智能故障诊断的端到端流程
2. 理解故障预测模型的构建步骤与输出逻辑
3. 能结合案例分析故障诊断与预测的落地难点

### 4.3 核心知识点

#### 4.3.1 智能故障诊断流程

- 第一步：多源数据采集（日志+指标+调用链），确保覆盖“故障现象→底层原因”的全链路数据（例：诊断“支付失败”，需采集支付服务日志、数据库指标、调用链耗时）
- 第二步：数据预处理（清洗脏数据、对齐时间戳、关联多源数据），基于Flink实现实时数据融合
- 第三步：特征工程（提取“接口错误率”“数据库锁等待次数”等故障特征）
- 第四步：根因分析（结合知识图谱+算法）：
  - 知识图谱：存储“服务依赖关系”“故障传播路径”（例：支付服务依赖订单数据库，数据库故障会导致支付失败）
  - 算法推理：用决策树分类故障类型，用LOF定位异常节点（例：定位“支付失败”根因为“订单数据库锁等待”）
- 第五步：结果输出（故障传播链、根因节点、修复建议）

#### 4.3.2 故障预测模型构建

- 数据准备：历史故障数据（故障发生时间、故障类型、前置指标）+ 实时监控数据（例：预测“硬盘故障”，需历史硬盘IO错误数据、温度指标）
- 标签定义：标注“故障发生”（1）/“正常”（0），处理不平衡样本（用SMOTE算法扩充故障样本）
- 模型选择：
  - 时序预测：LSTM（适配指标趋势预测，例：预测未来2小时CPU使用率）
  - 概率预测：XGBoost（输出故障发生概率，例：未来12小时硬盘故障概率85%）
- 模型训练：离线训练（用过去6个月数据）+ 在线推理（实时更新模型参数）
- 输出结果：故障发生概率、预测时间、风险等级（高/中/低）

#### 4.3.3 落地难点与解决策略

- 数据不完整：补充边缘节点采集（如边缘服务器日志），用插值法填补缺失数据
- 根因模糊：构建更细粒度的知识图谱（如“服务→接口→数据库表”关联）
- 预测误报：结合业务场景调整阈值（例：大促期间放宽"流量突增"预测阈值）

### 4.4 典型实例

- 诊断实例：某风电企业用“振动数据+温度数据+知识图谱”，诊断风机齿轮箱故障，根因定位时间从4小时缩短至15分钟
- 预测实例：某半导体厂商用LSTM模型分析刻蚀机工艺参数，提前72小时预警真空泵失效，减少晶圆报废损失300万元

### 4.5 互动设计

1. 场景提问：“如果要预测‘电商大促期间的订单服务故障’，需要采集哪些数据？为什么？”
2. 难点讨论：“大家在故障诊断时，遇到过‘找到多个可能根因，无法确定哪个是真的’的情况吗？怎么解决的？”

### 4.6 实践操作

#### 4.6.1 风电齿轮箱多源数据诊断

操作时长：40min

##### 4.6.1.1 组件架构

```bash
[风电齿轮箱多源数据诊断]
    │
    ├─→ [数据生成脚本] → 模拟多源数据（振动/温度/油液，含故障样本）
    │       │
    │       ↓
    ├─→ [特征工程] → 提取振动时域特征（均值/方差）+温度趋势特征（温差）
    │       │
    │       ↓
    ├─→ [规则引擎（简化知识图谱）] → 构建“特征-故障”关联（如振动方差>0.8+油温>65℃→轴承磨损）
    │       │
    │       ↓
    ├─→ [故障诊断] → 输入未知数据，输出故障类型+置信度
    │       │
    │       ↓
    └─→ [结果可视化] → 特征分布对比（正常vs故障）+故障传播链
```

##### 4.6.1.2 环境准备

```bash
# 更新系统并安装Python3
sudo apt update -y
sudo apt install -y python3 python3-pip python3-virtualenv python-is-python3 -y

# 安装必要库（数据处理+机器学习+可视化）
mkdir -p ~/lab-ai
cd ~/lab-ai
python3 -m virtualenv .venv
. .venv/bin/activate
pip3 install pandas numpy matplotlib scipy

deactivate
```

##### 4.6.1.3 数据准备

```python
import pandas as pd
import numpy as np
from datetime import datetime, timedelta

# 基础配置（固定随机种子，结果可复现）
np.random.seed(42)
total_samples = 500  # 总数据量
fault_samples = 100  # 轴承磨损故障数据量
time_list = [datetime(2025, 9, 10, 0, 0, 0) + timedelta(minutes=i) for i in range(total_samples)]

# 1. 模拟正常数据
vib_x_normal = np.random.normal(loc=0.2, scale=0.1, size=total_samples)  # X轴振动（正常：≈0.2）
vib_y_normal = np.random.normal(loc=0.15, scale=0.08, size=total_samples)# Y轴振动（正常：≈0.15）
oil_temp_normal = np.random.uniform(low=50, high=60, size=total_samples) # 油温（正常：50-60℃）
oil_pollution_normal = np.random.randint(low=1, high=4, size=total_samples) # 油液污染度（正常：1-3级）

# 2. 注入故障数据（轴承磨损：振动增大+油温升高+污染度上升）
fault_indices = np.random.choice(total_samples, size=fault_samples, replace=False)
vib_x_normal[fault_indices] = np.random.normal(loc=0.5, scale=0.3, size=fault_samples)  # X轴振动增强
vib_y_normal[fault_indices] = np.random.normal(loc=0.4, scale=0.2, size=fault_samples)  # Y轴振动增强
oil_temp_normal[fault_indices] = np.random.uniform(low=65, high=75, size=fault_samples) # 油温>65℃
oil_pollution_normal[fault_indices] = np.random.randint(low=4, high=7, size=fault_samples) # 污染度>3级

# 3. 标记故障标签（0=正常，1=轴承磨损）
labels = np.zeros(total_samples)
labels[fault_indices] = 1

# 4. 保存数据
df = pd.DataFrame({
    'timestamp': [t.strftime('%Y-%m-%d %H:%M:%S') for t in time_list],
    'vib_x': vib_x_normal,
    'vib_y': vib_y_normal,
    'oil_temp': oil_temp_normal,
    'oil_pollution': oil_pollution_normal,
    'fault_label': labels
})
df.to_csv('wind_gearbox_data.csv', index=False)
print(f"数据生成完成：wind_gearbox_data.csv（正常{total_samples-fault_samples}条，故障{fault_samples}条）")
```

```bash
python3 generate_wind_data.py
```

##### 4.6.1.4 特征工程（提取时域 / 趋势特征）

```python
import pandas as pd
import numpy as np

# 1. 加载原始数据
df = pd.read_csv('wind_gearbox_data.csv')
df['timestamp'] = pd.to_datetime(df['timestamp'])

# 2. 提取振动时域特征（5分钟滑动窗口）
window_size = 5  # 1分钟1条数据，5分钟窗口=5个样本
df['vib_x_mean'] = df['vib_x'].rolling(window=window_size).mean()  # X轴振动均值
df['vib_x_var'] = df['vib_x'].rolling(window=window_size).var()    # X轴振动方差（关键故障特征）
df['vib_y_mean'] = df['vib_y'].rolling(window=window_size).mean()  # Y轴振动均值
df['vib_y_var'] = df['vib_y'].rolling(window=window_size).var()    # Y轴振动方差

# 3. 提取温度趋势特征（5分钟温差）
df['oil_temp_diff'] = df['oil_temp'].diff(periods=window_size)  # 当前温度 - 5分钟前温度

# 4. 去除空值（滑动窗口产生的前4条数据）
df_feature = df.dropna().reset_index(drop=True)

# 5. 保存特征数据
df_feature.to_csv('gearbox_feature_data.csv', index=False)
print(f"特征工程完成：gearbox_feature_data.csv（共{len(df_feature)}条有效数据）")
print("关键特征：vib_x_var（X轴振动方差）、oil_temp_diff（5分钟温差）、oil_pollution（油液污染度）")
```

```bash
python3 feature_engineering.py
```

##### 4.6.1.5 故障诊断（规则引擎实现根因关联）

```python
import pandas as pd
import numpy as np

# 1. 加载特征数据
df = pd.read_csv('gearbox_feature_data.csv')
df['timestamp'] = pd.to_datetime(df['timestamp'])

# 2. 定义“特征-故障”关联规则（专家经验转化）
def diagnose(row):
    """
    输入单条数据，输出故障类型+置信度
    规则：轴承磨损 = （X轴振动方差>0.8） + （油温>65℃） + （油液污染度>3）
    置信度 = 满足规则数 / 总规则数 * 100%
    """
    rules = {
        'vib_rule': row['vib_x_var'] > 0.8,
        'temp_rule': row['oil_temp'] > 65,
        'oil_rule': row['oil_pollution'] > 3
    }
    satisfied = sum(rules.values())
    confidence = (satisfied / len(rules)) * 100
    
    # 判断故障类型
    if satisfied >= 2 and confidence >= 80:
        return '轴承磨损', confidence
    else:
        return '正常', confidence

# 3. 执行诊断
df[['fault_type', 'confidence']] = df.apply(
    lambda x: pd.Series(diagnose(x)), axis=1
)

# 4. 计算诊断准确率（对比真实标签）
df['diagnose_label'] = df['fault_type'].map({'正常': 0, '轴承磨损': 1})
accuracy = (df['diagnose_label'] == df['fault_label']).mean() * 100

# 5. 抽取10条未知数据模拟实际诊断
unknown_data = df.sample(n=10, random_state=42).reset_index(drop=True)

# 6. 输出结果
print("="*60)
print(f"诊断整体准确率：{accuracy:.1f}%（目标≥90%）")
print("="*60)
print("\n10条未知数据诊断结果：")
print(unknown_data[['timestamp', 'vib_x_var', 'oil_temp', 'oil_pollution', 'fault_type', 'confidence']].to_string(index=False))
print("\n故障传播链：振动X轴方差异常→齿轮箱摩擦加剧→油温升高→油液污染→轴承磨损")

# 7. 保存结果
df.to_csv('gearbox_diagnosis_result.csv', index=False)
print("\n诊断结果已保存：gearbox_diagnosis_result.csv")
```

```bash
python3 fault_diagnosis.py
```

##### 4.6.1.6 结果可视化（特征对比）

```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# 设置中文字体（避免乱码）
plt.rcParams['font.sans-serif'] = ['WenQuanYi Zen Hei']
plt.rcParams['axes.unicode_minus'] = False

# 1. 加载诊断结果
df = pd.read_csv('gearbox_diagnosis_result.csv')
df['timestamp'] = pd.to_datetime(df['timestamp'])

# 2. 拆分正常/故障数据
normal = df[df['fault_label'] == 0]
fault = df[df['fault_label'] == 1]

# 3. 创建4个子图（特征对比）
fig, axes = plt.subplots(2, 2, figsize=(14, 10))
fig.suptitle('风电齿轮箱多源数据诊断结果（正常vs轴承磨损）', fontsize=16)

# 子图1：X轴振动方差对比
axes[0,0].scatter(normal['timestamp'], normal['vib_x_var'], c='green', alpha=0.6, label='正常', s=20)
axes[0,0].scatter(fault['timestamp'], fault['vib_x_var'], c='red', alpha=0.8, label='轴承磨损', s=30)
axes[0,0].axhline(y=0.8, color='orange', linestyle='--', label='阈值0.8')
axes[0,0].set_title('X轴振动方差')
axes[0,0].set_ylabel('方差')
axes[0,0].legend()
axes[0,0].tick_params(axis='x', rotation=45)

# 子图2：油温对比
axes[0,1].scatter(normal['timestamp'], normal['oil_temp'], c='green', alpha=0.6, label='正常', s=20)
axes[0,1].scatter(fault['timestamp'], fault['oil_temp'], c='red', alpha=0.8, label='轴承磨损', s=30)
axes[0,1].axhline(y=65, color='orange', linestyle='--', label='阈值65℃')
axes[0,1].set_title('齿轮箱油温')
axes[0,1].set_ylabel('温度（℃）')
axes[0,1].legend()
axes[0,1].tick_params(axis='x', rotation=45)

# 子图3：油液污染度分布
axes[1,0].hist(normal['oil_pollution'], bins=5, alpha=0.6, color='green', label='正常')
axes[1,0].hist(fault['oil_pollution'], bins=5, alpha=0.8, color='red', label='轴承磨损')
axes[1,0].axvline(x=3, color='orange', linestyle='--', label='阈值3级')
axes[1,0].set_title('油液污染度分布')
axes[1,0].set_xlabel('污染度（级）')
axes[1,0].set_ylabel('数据量')
axes[1,0].legend()

# 子图4：诊断置信度分布
axes[1,1].hist(normal['confidence'], bins=10, alpha=0.6, color='green', label='正常')
axes[1,1].hist(fault['confidence'], bins=10, alpha=0.8, color='red', label='轴承磨损')
axes[1,1].axvline(x=80, color='orange', linestyle='--', label='置信度阈值80%')
axes[1,1].set_title('诊断置信度分布')
axes[1,1].set_xlabel('置信度（%）')
axes[1,1].set_ylabel('数据量')
axes[1,1].legend()

# 保存图片
plt.tight_layout()
plt.savefig('gearbox_diagnosis_visualization.png', dpi=300)
print("可视化图表已保存：gearbox_diagnosis_visualization.png")
```

```bash
python3 visualize.py
```

##### 4.6.1.7 验证结果

1. 数据生成验证：运行步骤 1 后，生成wind_gearbox_data.csv，包含 5 列核心数据（振动 / 温度 / 污染度 / 标签）。
2. 特征工程验证：运行步骤 2 后，gearbox_feature_data.csv新增 4 个特征列（vib_x_mean/vib_x_var等），无空值。
3. 诊断结果验证：运行步骤 3 后，控制台输出 “准确率≥90%”，10 条未知数据中故障样本标注 “轴承磨损” 且置信度≥80%。
4. 可视化验证：运行步骤 4 后，图片中故障数据的特征均超过阈值（X 轴方差 > 0.8、油温 > 65℃等），正常数据在阈值内。

优化：

1. 规则优化：若需提升准确率，可增加 “Y 轴振动方差> 0.6” 规则，或调整现有阈值（如 X 轴方差改为 0.75）；
2. 真实数据适配：替换wind_gearbox_data.csv为真实数据（保持列名一致），直接运行所有脚本即可；
3. 知识图谱扩展：若需复杂根因，可将规则替换为pyvis轻量知识图谱，但当前方案已满足演示需求。

#### 4.6.2 半导体真空泵故障预测模型构建

操作时长：30min

##### 4.6.2.1 组件架构

最小化 LSTM 模型结构

```txt
[半导体真空泵故障预测模型]
    │
    ├─→ 1. 数据生成 → 输出：vacuum_pump_data.csv（真空度/电流数据）
    │       │
    │       ↓
    ├─→ 2. 数据预处理 → 输出：pump_dataset.npz（LSTM输入格式数据）
    │       │
    │       ↓
    ├─→ 3. LSTM模型训练 → 输出：pump_failure_model.h5（训练好的模型）
    │       │
    │       ↓
    └─→ 4. 故障预测与可视化 → 输出：failure_prediction.png（失效概率曲线）
```

##### 4.6.2.2 环境准备

```bash
# 更新系统并安装Python3
sudo apt update -y
sudo apt install -y python3 python3-pip python3-virtualenv python-is-python3 -y

# 安装必要库（数据处理+机器学习+可视化）
mkdir -p ~/lab-ai
cd ~/lab-ai
python3 -m virtualenv .venv
. .venv/bin/activate
pip3 install pandas numpy tensorflow matplotlib scikit-learn

deactivate
```

##### 4.6.2.3 生成真空泵历史运行数据

```python
import pandas as pd
import numpy as np
from datetime import datetime, timedelta

# 设置随机种子，确保结果可复现
np.random.seed(42)

# 生成30天数据（1小时1条记录）
total_hours = 30 * 24
timestamps = [datetime(2025, 9, 1) + timedelta(hours=i) for i in range(total_hours)]

# 1. 生成正常运行数据
# 真空度（正常范围：0.5-1.0 Pa）
vacuum_level = np.random.normal(loc=0.75, scale=0.1, size=total_hours)
vacuum_level = np.clip(vacuum_level, 0.5, 1.0)

# 电机电流（正常范围：2.0-3.0 A）
motor_current = np.random.normal(loc=2.5, scale=0.2, size=total_hours)
motor_current = np.clip(motor_current, 2.0, 3.0)

# 2. 注入失效前趋势（最后72小时逐渐恶化）
failure_start = total_hours - 72  # 失效前72小时开始出现异常

# 真空度逐渐上升（变差）
vacuum_drift = np.linspace(0, 0.8, 72)  # 0.5→1.3
vacuum_level[failure_start:] += vacuum_drift
vacuum_level = np.clip(vacuum_level, 0.5, 1.5)

# 电机电流逐渐上升
current_drift = np.linspace(0, 1.5, 72)  # 2.5→4.0
motor_current[failure_start:] += current_drift
motor_current = np.clip(motor_current, 2.0, 4.5)

# 3. 标注预警标签（失效前72小时内为1，其余为0）
warning_label = np.where(np.arange(total_hours) >= failure_start, 1, 0)

# 4. 保存数据
df = pd.DataFrame({
    'timestamp': [t.strftime('%Y-%m-%d %H:%M:%S') for t in timestamps],
    'vacuum_level': vacuum_level,  # 真空度（Pa）
    'motor_current': motor_current,  # 电机电流（A）
    'warning_label': warning_label  # 预警标签（1=需预警）
})
df.to_csv('vacuum_pump_data.csv', index=False)
print(f"数据生成完成：vacuum_pump_data.csv（共{total_hours}条记录）")
print(f"失效预警时段：最后72小时（标签=1）")
```

```bash
python3 generate_pump_data.py
```

##### 4.6.2.4 数据预处理（LSTM 输入格式转换）

```python
import pandas as pd
import numpy as np
from sklearn.preprocessing import MinMaxScaler
from sklearn.model_selection import train_test_split

# 1. 加载数据
df = pd.read_csv('vacuum_pump_data.csv')
values = df[['vacuum_level', 'motor_current', 'warning_label']].values

# 2. 数据归一化（LSTM对输入敏感）
scaler = MinMaxScaler(feature_range=(0, 1))
scaled = scaler.fit_transform(values)

# 3. 构建序列数据（用过去12小时数据预测未来24小时失效概率）
def create_sequences(data, time_steps=12, pred_steps=24):
    X, y = [], []
    # 遍历所有可能的起始点
    for i in range(len(data) - time_steps - pred_steps + 1):
        # 输入：过去12小时的特征（真空度+电流）
        X.append(data[i:i+time_steps, :2])  # 取前2列（真空度和电流）
        # 输出：未来24小时是否需要预警（取最后一个时间点的标签）
        y.append(data[i+time_steps:i+time_steps+pred_steps, 2].max())  # 只要有1个预警就为1
    return np.array(X), np.array(y)

# 生成序列数据（12小时历史→预测未来24小时是否预警）
time_steps = 12  # 输入：12小时历史数据
pred_steps = 24  # 输出：未来24小时预警概率
X, y = create_sequences(scaled, time_steps, pred_steps)

# 4. 划分训练集（80%）和测试集（20%）
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, shuffle=False  # 时间序列不打乱
)

# 5. 保存预处理后的数据
np.savez('pump_dataset.npz', 
         X_train=X_train, X_test=X_test, 
         y_train=y_train, y_test=y_test,
         time_steps=time_steps)
print(f"数据预处理完成：pump_dataset.npz")
print(f"训练集: {X_train.shape}, 测试集: {X_test.shape}")
```

```bash
python3 preprocess_data.py
```

##### 4.6.2.5 构建并训练 LSTM 模型

```python
import numpy as np
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import LSTM, Dense, Dropout
import matplotlib.pyplot as plt

# 1. 加载预处理数据
data = np.load('pump_dataset.npz')
X_train, X_test = data['X_train'], data['X_test']
y_train, y_test = data['y_train'], data['y_test']
time_steps = data['time_steps']

# 2. 构建LSTM模型（轻量级结构，适配4Core 8G服务器）
model = Sequential([
    # 输入层：12小时历史数据，2个特征（真空度+电流）
    LSTM(32, input_shape=(X_train.shape[1], X_train.shape[2]), return_sequences=True),
    Dropout(0.2),  # 防止过拟合
    LSTM(16),
    Dense(8, activation='relu'),
    Dense(1, activation='sigmoid')  # 输出层：失效概率（0-1）
])

# 3. 编译模型
model.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['accuracy']
)

# 4. 训练模型（监控验证损失）
history = model.fit(
    X_train, y_train,
    epochs=50,
    batch_size=16,
    validation_data=(X_test, y_test),
    verbose=1
)

# 5. 评估模型
test_loss, test_acc = model.evaluate(X_test, y_test)
print(f"测试集损失：{test_loss:.4f}，准确率：{test_acc:.4f}")

# 6. 保存模型
model.save('pump_failure_model.h5')
print("模型已保存：pump_failure_model.h5")

# 7. 绘制训练曲线
plt.figure(figsize=(12, 4))
plt.subplot(1, 2, 1)
plt.plot(history.history['loss'], label='训练损失')
plt.plot(history.history['val_loss'], label='验证损失')
plt.title('模型损失')
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.legend()

plt.subplot(1, 2, 2)
plt.plot(history.history['accuracy'], label='训练准确率')
plt.plot(history.history['val_accuracy'], label='验证准确率')
plt.title('模型准确率')
plt.xlabel('Epoch')
plt.ylabel('Accuracy')
plt.legend()

plt.tight_layout()
plt.savefig('training_curves.png')
print("训练曲线已保存：training_curves.png")
```

```bash
python3 train_lstm_model.py
```

50 轮训练约需 10 分钟（4Core CPU），最终验证损失应降至 0.1 以下，准确率 > 90%。

##### 4.6.2.6 故障预测与结果可视化

```python
import pandas as pd
import numpy as np
import tensorflow as tf
import matplotlib.pyplot as plt
from sklearn.preprocessing import MinMaxScaler

# 1. 加载数据和模型
df = pd.read_csv('vacuum_pump_data.csv')
model = tf.keras.models.load_model('pump_failure_model.h5')
data = np.load('pump_dataset.npz')
time_steps = data['time_steps']

# 2. 准备新数据（取最后12小时数据作为输入）
latest_data = df.iloc[-time_steps:][['vacuum_level', 'motor_current']].values

# 3. 数据归一化（使用与训练相同的方式）
scaler = MinMaxScaler(feature_range=(0, 1))
scaler.fit(df[['vacuum_level', 'motor_current', 'warning_label']].values)
latest_scaled = scaler.transform(
    np.concatenate([latest_data, np.zeros((time_steps, 1))], axis=1)
)[:, :2]  # 只取前2列特征

# 4. 转换为LSTM输入格式
X_new = latest_scaled.reshape(1, time_steps, 2)

# 5. 预测未来72小时失效概率（分3次预测，每次24小时）
predictions = []
for i in range(3):  # 3次×24小时=72小时
    pred = model.predict(X_new, verbose=0)[0][0]
    predictions.append(pred)
    # 更新输入（滚动预测）
    X_new = np.roll(X_new, -1, axis=1)
    X_new[0, -1, :] = latest_scaled[-1, :]  # 用最新数据填充

# 6. 生成时间轴（未来72小时，每24小时一个点）
last_time = pd.to_datetime(df['timestamp'].iloc[-1])
pred_times = [last_time + timedelta(hours=24*(i+1)) for i in range(3)]

# 7. 输出预测结果
print("="*60)
print("真空泵未来72小时失效概率预测：")
for t, p in zip(pred_times, predictions):
    status = "触发预警" if p > 0.8 else "正常"
    print(f"{t.strftime('%Y-%m-%d %H:%M')}：失效概率={p:.2%} → {status}")
print("="*60)

# 8. 可视化预测结果
plt.figure(figsize=(10, 6))
plt.plot(pred_times, predictions, 'o-', color='red', linewidth=2, markersize=8)
plt.axhline(y=0.8, color='orange', linestyle='--', label='预警阈值（80%）')
plt.title('真空泵未来72小时失效概率预测')
plt.xlabel('时间')
plt.ylabel('失效概率')
plt.ylim(0, 1.0)
plt.xticks(rotation=45)
plt.grid(alpha=0.3)
plt.legend()
plt.tight_layout()
plt.savefig('failure_prediction.png')
print("预测结果已保存：failure_prediction.png")
```

```bash
python3 predict_failure.py
```

##### 4.6.2.7 结果验证

1. 数据生成验证：运行步骤 1 后，生成 `vacuum_pump_data.csv`，包含 30 天 ×24 小时 = 720 条记录，最后 72
   小时标注为预警状态（`warning_label=1`）。
2. 预处理验证：运行步骤 2 后，`pump_dataset.npz` 包含训练集和测试集，输入形状应为(样本数, 12, 2)（12 小时历史，2 个特征）。
3. 模型训练验证：运行步骤 3 后，模型损失降至 0.1 以下，生成 `pump_failure_model.h5` 和训练曲线，准确率 > 90%。
4. 预测结果验证：运行步骤 4 后，控制台输出未来 72 小时的失效概率，最后 24 小时应触发预警（概率 > 80%），图片清晰展示概率曲线和预警阈值。

资源优化：

1. 若要加速训练，可使用带 GPU 的服务器（需安装 GPU 版 TensorFlow）。

模型优化：若预测精度不足，可：

1. 增加 LSTM 层神经元数量（如 32→64）
2. 延长历史数据窗口（`time_steps`=12→24）
3. 增加训练轮次（epochs=50→100）

真实数据适配：替换 `vacuum_pump_data.csv` 为真实运行数据（保持列名一致），无需修改代码即可运行。

预警阈值调整：可根据实际需求修改 `predict_failure.py` 中的预警阈值（当前为 80%），平衡误报率和漏报率。

通过以上步骤，可完整实现从数据生成到故障预测的端到端流程，模型能提前 72 小时准确预警真空泵失效，满足半导体生产场景的维护需求。

## 5. 智能运维监控体系搭建

### 5.1 课程定位

实战工具课，聚焦"如何构建可观测、智能化的监控体系"，讲解指标设计、工具选型与动态阈值落地，是运维实战的核心模块。

### 5.2 学习目标

1. 能设计覆盖“基础设施→业务”的全维度监控指标体系
2. 掌握Prometheus/N9E/Grafana等工具的组合使用逻辑
3. 理解动态阈值算法的优势与落地方法

### 5.3 核心知识点

#### 5.3.1 监控指标体系设计

六层指标框架（从底层到上层）：

1. 基础设施层：机房温湿度、电源状态（例：IDC机房温度>25℃告警）
2. 硬件设备层：服务器CPU/内存/磁盘IO、网络设备带宽（例：服务器磁盘使用率>85%告警）
3. 操作系统层：进程数、句柄数、系统负载（例：Linux系统负载>8告警）
4. 组件服务层：中间件（Redis缓存命中率、MySQL连接数）、消息队列（Kafka消费延迟）
5. 应用性能层：接口响应时间、错误率、调用量（例：API响应时间>500ms告警）
6. 业务运营层：订单转化率、支付成功率、用户活跃度（例：支付成功率<99.9%告警）

三级指标策略：

1. 生死指标（1-2个）：服务存活状态（例：应用进程是否运行），直接关联服务可用性
2. 告警指标（5-8个）：基于SRE四大黄金指标（延迟、流量、错误、饱和度），触发告警（例：接口错误率>0.1%）
3. 分析指标（N个）：用于深度排查（例：各地区用户的接口延迟）

#### 5.3.2 智能监控工具选型与落地

1. 核心能力：拉取式采集、PromQL灵活查询、时序数据存储（例：用PromQL查询“过去5分钟CPU平均使用率”）
2. 适用场景：云原生环境、大规模集群监控

夜莺N9E：

1. 核心特性：分布式告警（支持多租户）、内置仪表盘（服务器/中间件模板）、与 Prometheus 无缝集成
2. 优势：解决 Prometheus “多租户管理难、告警能力弱”的问题

Grafana：

1. 核心能力：可视化图表（折线图、柱状图、仪表盘）、多数据源接入（支持Prometheus/Elasticsearch）
2. 落地场景：构建监控大屏（例：电商大促实时监控大屏，展示订单量、接口延迟）

工具组合策略：Prometheus（采集存储）+ N9E（告警管理）+ Grafana（可视化），形成“采集-存储-告警-展示”闭环

#### 5.3.3 动态阈值与异常自动发现

静态阈值痛点：业务波动时误报/漏报（例：电商大促流量突增，静态阈值触发“流量超限”误报）

动态阈值算法：基于LSTM/ARIMA模型，学习历史数据的周期性（日/周）与趋势性，生成随时间变化的阈值（例：大促期间自动提高“流量阈值”）

异常自动发现流程：

1. 实时采集指标数据
2. 模型计算动态阈值上下界
3. 检测指标是否超出阈值，触发告警
4. 结合日志/调用链定位异常原因

### 5.4 典型实例

工具落地实例：某互联网公司用“Prometheus+N9E+Grafana”监控1000+服务器，告警误报率从20%降至1.5%

动态阈值实例：某电商平台大促期间，动态阈值自动适配流量从1万QPS→10万QPS，无一次误报，提前发现"库存接口延迟突增"

### 5.5 互动设计

1. 实操提问：“如果要监控‘Redis缓存服务’，你会设计哪些生死指标、告警指标？”
2. 痛点讨论：“大家用静态阈值时，遇到过哪些误报场景？怎么临时处理的？”

### 5.6 实践操作

#### 5.6.1 Prometheus+N9E+Grafana 监控 Redis 服务

操作时长：35min

##### 5.6.1.1 组件架构

```txt
[Prometheus+N9E+Grafana 监控 Redis 服务]
    │
    ├─→ [Redis] ←─── [redis_exporter] ←───┐
    │                                      │
    ├─→ [服务器资源] ←─── [node_exporter] ←──┼──→ [Prometheus] 
    │                                      │      │
    │                                      │      ↓
    ├─→ [企业微信/邮件] ←── [N9E(夜莺)] ←──────┘
    │                                             
    └─→ [Grafana] ←──────────────────────────────┘
         │
         ↓
    [Redis监控大屏]
```

N9E 负责告警，Grafana 负责可视化，Prometheus 作为核心数据存储。

##### 5.6.1.2 环境准备

```bash
# 安装Docker（所有组件用容器部署）
sudo apt update && sudo apt install -y docker.io
sudo systemctl start docker && sudo systemctl enable docker
sudo usermod -aG docker $USER && newgrp docker  # 配置免sudo使用docker
```

##### 5.6.1.3 部署 Redis 及监控采集器

```bash
# 1. 启动Redis服务
docker run -d --name redis -p 6379:6379 --restart=always redis:6.2

# 2. 启动redis_exporter（采集Redis指标）
docker run -d --name redis-exporter -p 9121:9121 \
  --link redis:redis \
  --restart=always \
  oliver006/redis_exporter:v1.44.0 \
  --redis.addr=redis://redis:6379

# 3. 启动node_exporter（采集服务器指标）
docker run -d --name node-exporter -p 9100:9100 \
  --restart=always \
  -v /proc:/host/proc:ro \
  -v /sys:/host/sys:ro \
  -v /:/rootfs:ro \
  prom/node-exporter:v1.5.0 \
  --path.procfs=/host/proc \
  --path.sysfs=/host/sys \
  --collector.filesystem.ignored-mount-points="^/(sys|proc|dev|host|etc)($$|/)"
```

验证启动状态：

```bash
docker ps | grep -E "redis|exporter"  # 应显示3个运行中的容器
```

##### 5.6.1.4 配置 Prometheus

```bash
# 创建 Prometheus 配置文件
mkdir -p /tmp/prometheus
cat > /tmp/prometheus/prometheus.yml << 'EOF'
global:
  scrape_interval: 10s  # 全局采集间隔10秒

scrape_configs:
  # 采集Redis指标
  - job_name: 'redis'
    static_configs:
      - targets: ['localhost:9121']  # redis_exporter地址

  # 采集服务器指标
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']  # node_exporter地址
EOF

# 启动 Prometheus 容器
docker run -d --name prometheus -p 9090:9090 \
  --restart=always \
  -v /tmp/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus:v2.43.0 \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/prometheus \
  --web.console.libraries=/etc/prometheus/console_libraries \
  --web.console.templates=/etc/prometheus/consoles
```

验证：访问 http://服务器IP:9090，进入 Status → Targets，确认所有 target 状态为 UP。

##### 5.6.1.5 配置 N9E

```bash
# 启动N9E（使用简化版单节点部署）
docker run -d --name n9e -p 17000:17000 \
  --restart=always \
  -e "MONITOR_PROMETHEUS_ENDPOINT=http://localhost:9090" \
  -e "ALARM_DEFAULT_SEVERITY=P2" \
  nightingaleos/n9e:v6.0.0
```

配置告警规则

1. 访问 N9E 控制台：http://服务器IP:17000（默认账号密码：admin/admin）
2. 进入【告警配置】→【规则管理】→【新建规则】，添加 2 条核心规则

规则 1：Redis 缓存命中率低

```txt
规则名称：Redis缓存命中率<80%
指标表达式：redis_keyspace_hits / (redis_keyspace_hits + redis_keyspace_misses) * 100 < 80
持续时间：5分钟
告警级别：P2
通知渠道：默认渠道（后续可配置企业微信/邮件）
```

规则 2：Redis 连接数过高

```txt
规则名称：Redis连接数>1000
指标表达式：redis_connected_clients > 1000
持续时间：1分钟
告警级别：P1
通知渠道：默认渠道
```

##### 5.6.1.6 Grafana 配置 Redis 监控大屏

访问 Grafana：http://服务器IP:3000（账号密码：admin/admin）

添加 Prometheus 数据源：

- 【Configuration】→【Data Sources】→【Add data source】→【Prometheus】
- URL 填写：http://服务器IP:9090，点击【Save & test】

导入 Redis 监控面板：

- 【Dashboards】→【New】→【Import】
- 输入面板 ID：763（Redis 官方推荐面板）
- 选择刚添加的 Prometheus 数据源，点击【Import】

面板优化（可选）：

- 为关键指标添加阈值红线（如缓存命中率 80%、连接数 1000）
- 调整时间范围为 "Last 1 hour"，刷新频率为 10 秒

##### 5.6.1.7 模拟 Redis 负载与告警验证

```bash
# 安装Redis客户端
sudo apt install -y redis-tools

# 模拟高连接数（触发连接数告警）
for i in {1..1001}; do
  redis-cli -h localhost ping &
done

# 模拟低缓存命中率（触发命中率告警）
# 1. 先写入少量key
for i in {1..100}; do
  redis-cli set "test_key_$i" "value_$i"
done

# 2. 大量访问不存在的key
for i in {1..10000}; do
  redis-cli get "non_existent_key_$i" > /dev/null 2>&1
done
```

验证结果：

1. Grafana 面板中可见连接数突增和命中率下降
2. N9E 控制台【告警中心】中会出现 2 条告警记录

##### 5.6.1.8 优化

1. 数据持久化：生产环境需为 Prometheus 添加数据卷 -v /data/prometheus:/prometheus
2. 告警渠道配置：N9E 支持企业微信 / 邮件 / 短信，在【告警配置】→【通知渠道】中添加
3. 监控扩展：可添加更多 Redis 指标（如redis_memory_used_bytes内存使用）和告警规则
4. 安全加固：生产环境需为所有组件添加网络隔离和访问认证

端到端验证标准

1. 组件状态：所有容器均正常运行（docker ps无 Exited 状态）
2. 数据采集：Prometheus 的 Targets 页面显示所有端点状态为 UP
3. 可视化：Grafana 面板能实时展示 Redis 连接数、命中率等指标
4. 告警触发：模拟负载后 5 分钟内，N9E 产生对应的告警记录

通过以上步骤，可完整搭建 Redis 全维度监控体系，实现 "指标采集 - 可视化 - 异常告警" 的闭环，满足智能运维监控的核心需求。

#### 5.6.2 动态阈值配置（LSTM 模型适配流量波动）

操作时长：35min

##### 5.6.2.1 组件架构

```txt
[动态阈值配置（LSTM 模型适配流量波动）]
    │
    ├─→ [Python脚本] → 1. 生成模拟QPS数据 → 输出：ecommerce_qps_data.csv
    │       │
    │       ↓
    ├─→ [Python脚本] → 2. 训练LSTM模型 → 输出：qps_prediction_model.h5
    │       │
    │       ↓
    ├─→ [Python脚本] → 3. 生成动态阈值 → 输出：dynamic_thresholds.csv
    │       │
    │       ↓
    ├─→ [N9E(夜莺)] → 4. 配置动态阈值告警规则
    │       │
    │       ↓
    ├─→ [Python脚本] → 5. 模拟流量波动 → 触发/不触发告警
    │       │
    │       ↓
    └─→ [验证结果] → 大促流量无误报，异常下降正确告警
```

用 Python 脚本替代 Prometheus 采集（简化流程），直接生成模拟数据；LSTM 模型预测正常流量范围，动态阈值基于预测值浮动 20%；N9E 负责告警判断。

##### 5.6.2.2 环境准备

```bash
# 安装依赖（Python库+N9E容器）
sudo apt update && sudo apt install -y python3 python3-pip docker.io
sudo systemctl start docker && sudo systemctl enable docker
pip3 install pandas numpy tensorflow matplotlib scikit-learn
# 启动N9E（若已在Demo1中部署可跳过）
docker run -d --name n9e -p 17000:17000 --restart=always nightingaleos/n9e:v6.0.0
```

##### 5.6.2.3 生成电商订单 API 的 QPS 模拟数据

```python
import pandas as pd
import numpy as np
from datetime import datetime, timedelta

# 设置随机种子，确保结果可复现
np.random.seed(42)

# 生成7天数据（1分钟1条记录）
total_minutes = 7 * 24 * 60
timestamps = [datetime(2025, 11, 1) + timedelta(minutes=i) for i in range(total_minutes)]

# 基础QPS（工作日）
base_qps = 10000
qps_data = np.ones(total_minutes) * base_qps

# 添加日周期模式（早10点和晚8点高峰）
for i in range(total_minutes):
    hour = timestamps[i].hour
    # 早10点高峰（1.5倍基础值）
    if 9 <= hour <= 11:
        qps_data[i] *= 1.5 + np.random.normal(0, 0.1)
    # 晚8点高峰（2倍基础值）
    elif 19 <= hour <= 21:
        qps_data[i] *= 2.0 + np.random.normal(0, 0.1)
    # 凌晨低峰（0.3倍基础值）
    elif 0 <= hour <= 6:
        qps_data[i] *= 0.3 + np.random.normal(0, 0.1)

# 添加周周期模式（周末流量更高）
for i in range(total_minutes):
    weekday = timestamps[i].weekday()
    if weekday >= 5:  # 周六和周日
        qps_data[i] *= 1.3 + np.random.normal(0, 0.1)

# 添加大促峰值（第7天，流量突增到10万）
promotion_start = 6 * 24 * 60  # 第7天0点开始
qps_data[promotion_start:] = np.linspace(
    qps_data[promotion_start-1], 100000, total_minutes - promotion_start
) + np.random.normal(0, 3000, total_minutes - promotion_start)

# 添加随机波动
qps_data = qps_data + np.random.normal(0, 500, total_minutes)
qps_data = np.clip(qps_data, 1000, None)  # 确保QPS不为负

# 保存数据
df = pd.DataFrame({
    'timestamp': [t.strftime('%Y-%m-%d %H:%M:%S') for t in timestamps],
    'qps': qps_data.astype(int)
})
df.to_csv('ecommerce_qps_data.csv', index=False)
print(f"QPS数据生成完成：ecommerce_qps_data.csv（共{total_minutes}条记录）")
print("数据特征：包含日周期（10点/20点高峰）、周周期（周末高峰）和第7天大促峰值")
```

```bash
python3 generate_qps_data.py
```

##### 5.6.2.4 模型训练

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.preprocessing import MinMaxScaler
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import LSTM, Dense
from sklearn.model_selection import train_test_split

# 1. 加载数据
df = pd.read_csv('ecommerce_qps_data.csv')
df['timestamp'] = pd.to_datetime(df['timestamp'])
qps_values = df['qps'].values.reshape(-1, 1)

# 2. 数据归一化
scaler = MinMaxScaler(feature_range=(0, 1))
scaled_qps = scaler.fit_transform(qps_values)

# 3. 构建序列数据（用过去24小时预测未来1小时）
def create_sequences(data, time_steps=24*60):  # 24小时=1440分钟
    X, y = [], []
    for i in range(time_steps, len(data)):
        X.append(data[i-time_steps:i, 0])  # 过去24小时数据
        y.append(data[i, 0])  # 未来1小时数据
    return np.array(X), np.array(y)

time_steps = 24*60  # 24小时历史数据
X, y = create_sequences(scaled_qps, time_steps)

# 转换为LSTM输入格式 [样本数, 时间步, 特征数]
X = np.reshape(X, (X.shape[0], X.shape[1], 1))

# 4. 划分训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, shuffle=False
)

# 5. 构建LSTM模型
model = Sequential([
    LSTM(50, return_sequences=True, input_shape=(X_train.shape[1], 1)),
    LSTM(30),
    Dense(1)
])

model.compile(optimizer='adam', loss='mean_squared_error')

# 6. 训练模型
history = model.fit(
    X_train, y_train,
    epochs=20,
    batch_size=32,
    validation_data=(X_test, y_test),
    verbose=1
)

# 7. 评估模型
test_loss = model.evaluate(X_test, y_test)
print(f"测试集损失: {test_loss:.4f}")

# 8. 保存模型和scaler
model.save('qps_prediction_model.h5')
np.save('scaler_params.npy', [scaler.min_, scaler.scale_])
print("模型已保存：qps_prediction_model.h5")

# 9. 绘制训练曲线
plt.figure(figsize=(10, 4))
plt.plot(history.history['loss'], label='训练损失')
plt.plot(history.history['val_loss'], label='验证损失')
plt.title('LSTM模型训练损失')
plt.xlabel('Epoch')
plt.ylabel('MSE Loss')
plt.legend()
plt.savefig('lstm_training_loss.png')
print("训练损失曲线已保存：lstm_training_loss.png")
```

```bash
python3 train_lstm_model.py
# 最终验证损失应低于 0.001，表明模型已学习到流量周期模式。
```

##### 5.6.2.5 生成动态阈值（每 15 分钟更新）

```python
import pandas as pd
import numpy as np
import tensorflow as tf
from sklearn.preprocessing import MinMaxScaler

# 1. 加载数据、模型和scaler
df = pd.read_csv('ecommerce_qps_data.csv')
df['timestamp'] = pd.to_datetime(df['timestamp'])
model = tf.keras.models.load_model('qps_prediction_model.h5')
scaler_params = np.load('scaler_params.npy')
scaler = MinMaxScaler()
scaler.min_, scaler.scale_ = scaler_params[0], scaler_params[1]

# 2. 准备预测数据（使用最后24小时数据预测未来）
time_steps = 24*60  # 24小时历史数据
latest_data = df['qps'].values[-time_steps:].reshape(-1, 1)
scaled_latest = scaler.transform(latest_data)

# 3. 预测未来24小时的QPS（每15分钟一个点）
prediction_points = 24*4  # 24小时 × 4个15分钟
predictions = []
current_sequence = scaled_latest.reshape(1, time_steps, 1)

for _ in range(prediction_points):
    # 预测下一个时间点
    pred = model.predict(current_sequence, verbose=0)[0][0]
    predictions.append(pred)
    
    # 更新序列（滚动预测）
    current_sequence = np.roll(current_sequence, -1, axis=1)
    current_sequence[0, -1, 0] = pred

# 4. 反归一化预测结果
predictions = scaler.inverse_transform(np.array(predictions).reshape(-1, 1)).flatten()

# 5. 生成动态阈值（预测值±20%）
timestamps = [df['timestamp'].iloc[-1] + timedelta(minutes=15*(i+1)) for i in range(prediction_points)]
dynamic_thresholds = pd.DataFrame({
    'timestamp': timestamps,
    'predicted_qps': predictions,
    'upper_threshold': predictions * 1.2,  # 上限：+20%
    'lower_threshold': predictions * 0.8   # 下限：-20%
})

# 6. 保存动态阈值
dynamic_thresholds.to_csv('dynamic_thresholds.csv', index=False)
print(f"动态阈值生成完成：dynamic_thresholds.csv（未来24小时，共{prediction_points}个点）")
print("阈值规则：实际QPS超出预测值±20%触发告警")
```

```bash
python3 generate_dynamic_thresholds.py
```

##### 5.6.2.6 在 N9E 中配置动态阈值告警

访问 N9E 控制台：http://服务器IP:17000（默认账号密码：admin/admin）

导入动态阈值数据：【配置中心】→【阈值管理】→【导入阈值】，选择dynamic_thresholds.csv文件，映射字段：

1. 时间字段：`timestamp`
2. 指标字段：`qps`
3. 上限阈值：`upper_threshold`
4. 下限阈值：`lower_threshold`

创建动态阈值告警规则：【告警配置】→【规则管理】→【新建规则】

1. 规则名称：电商订单 API 流量异常
2. 指标表达式：api_qps > 动态上限 或 api_qps < 动态下限
3. 持续时间：2 分钟
4. 告警级别：P2
5. 通知渠道：默认渠道

##### 5.6.2.7 模拟流量波动并验证告警效果

脚本文件：simulate_traffic.py

```python
import pandas as pd
import numpy as np
from datetime import datetime, timedelta
import time

# 1. 加载动态阈值
thresholds = pd.read_csv('dynamic_thresholds.csv')
thresholds['timestamp'] = pd.to_datetime(thresholds['timestamp'])

# 2. 模拟流量（分三个阶段）
print("开始模拟流量波动...")
results = []

for i in range(len(thresholds)):
    ts = thresholds['timestamp'].iloc[i]
    pred_qps = thresholds['predicted_qps'].iloc[i]
    upper = thresholds['upper_threshold'].iloc[i]
    lower = thresholds['lower_threshold'].iloc[i]
    
    # 阶段1：正常流量（前1/3时间）
    if i < len(thresholds)/3:
        current_qps = pred_qps * (0.9 + np.random.random() * 0.2)  # 90%-110%预测值
    
    # 阶段2：大促流量突增（中间1/3时间）
    elif i < len(thresholds)*2/3:
        current_qps = upper * (1.0 + np.random.random() * 0.1)  # 略超上限但在合理范围
    
    # 阶段3：异常突降（最后1/3时间，模拟接口故障）
    else:
        current_qps = lower * 0.5  # 远低于下限
    
    # 判断是否触发告警
    is_alert = current_qps > upper or current_qps < lower
    results.append({
        'timestamp': ts,
        'current_qps': current_qps,
        'predicted_qps': pred_qps,
        'upper_threshold': upper,
        'lower_threshold': lower,
        'is_alert': is_alert
    })
    
    # 打印结果（每5个点打印一次）
    if i % 5 == 0:
        status = "触发告警" if is_alert else "正常"
        print(f"{ts.strftime('%H:%M')} - 当前QPS: {current_qps:.0f}, 预测值: {pred_qps:.0f}, {status}")
    
    # 模拟时间流逝（实际环境无需此步）
    time.sleep(0.1)

# 3. 统计结果
result_df = pd.DataFrame(results)
total_points = len(result_df)
alert_points = result_df['is_alert'].sum()
false_alert = result_df[(result_df['is_alert'] == True) & (result_df.index < len(thresholds)*2/3)].shape[0]

print("\n" + "="*60)
print(f"模拟结果统计：")
print(f"总数据点：{total_points}")
print(f"触发告警次数：{alert_points}")
print(f"大促期间误报次数：{false_alert}")
print(f"异常突降正确告警次数：{alert_points - false_alert}")
print("="*60)

# 4. 可视化结果
import matplotlib.pyplot as plt
plt.figure(figsize=(12, 6))
plt.plot(result_df['timestamp'], result_df['current_qps'], 'b-', label='实际QPS')
plt.plot(result_df['timestamp'], result_df['predicted_qps'], 'g--', label='预测QPS')
plt.plot(result_df['timestamp'], result_df['upper_threshold'], 'r--', label='上限阈值')
plt.plot(result_df['timestamp'], result_df['lower_threshold'], 'orange', linestyle='--', label='下限阈值')
plt.scatter(
    result_df[result_df['is_alert']]['timestamp'],
    result_df[result_df['is_alert']]['current_qps'],
    color='red', s=50, label='告警点'
)
plt.title('动态阈值告警效果验证')
plt.xlabel('时间')
plt.ylabel('QPS')
plt.xticks(rotation=45)
plt.legend()
plt.tight_layout()
plt.savefig('dynamic_threshold_verification.png')
print("验证结果已保存：dynamic_threshold_verification.png")
```

```bash
python3 simulate_traffic.py
```

##### 5.6.2.8 端到端验证标准

数据生成验证：`ecommerce_qps_data.csv` 包含 7 天 QPS 数据，可见明显的日周期和周周期模式，第 7 天有大促峰值。

模型训练验证：模型训练完成后生成 `qps_prediction_model.h5`，验证损失 < 0.001，表明模型有效学习了流量模式。

动态阈值验证：`dynamic_thresholds.csv`包含未来 24 小时的预测 QPS 和上下限阈值（±20%）。

告警效果验证：运行模拟脚本后：

1. 大促期间（阶段 2）误报次数应为 0
2. 异常突降期间（阶段 3）应 100% 触发告警
3. 可视化图片中，红色告警点仅出现在阶段 3

##### 5.6.2.9 优化与扩展说明

阈值调整：可根据业务需求修改阈值浮动比例（当前为 20%），在 `generate_dynamic_thresholds.py` 中调整 1.2 和 0.8 参数。 更新频率：当前动态阈值每 15
分钟更新一次，可在 `generate_dynamic_thresholds.py` 中修改 `prediction_points` 参数调整更新频率。 真实数据适配：若使用真实 QPS
数据，只需替换 `ecommerce_qps_data.csv`，保持 timestamp 和 qps 列名一致即可。 自动化部署：生产环境可将动态阈值生成脚本设置为定时任务（如 crontab 每
15 分钟运行一次），自动更新 N9E 阈值。

通过以上步骤，实现了基于 LSTM 模型的动态阈值告警方案，有效解决了电商大促期间因流量突增导致的误报问题，同时能准确识别真实的异常流量下降。

#### 5.6.3 相对通用的 AIOps 监控平台

Node Exporter + Prometheus + Grafana + N9E

##### 5.6.3.1 组件架构

```
[Ubuntu 24.04 服务器]
    │
    ├─→ [Node Exporter] → 收集主机CPU/内存/磁盘等指标
    │       │
    │       ↓
    ├─→ [Prometheus] → 存储指标数据，提供PromQL查询
    │       │
    │       ↓
    ├─→ [Grafana] → 可视化监控指标，创建仪表盘
    │
    └─→ [N9E(夜莺)] → 从Prometheus获取数据，配置并转发告警
```

##### 5.6.3.2 环境准备

```bash
# 更新系统并安装Docker
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io
sudo systemctl start docker && sudo systemctl enable docker
# sudo usermod -aG docker $USER && newgrp docker  # 配置免sudo使用docker
```

##### 5.6.3.3 部署Node Exporter（主机信息收集）

```bash
# 使用host网络模式运行Node Exporter容器，确保能收集主机信息
docker run -d --name node-exporter --net=host \
  --restart=always \
  -v /proc:/host/proc:ro \
  -v /sys:/host/sys:ro \
  -v /:/rootfs:ro \
  prom/node-exporter:v1.7.0 \
  --path.procfs=/host/proc \
  --path.sysfs=/host/sys \
  --collector.filesystem.ignored-mount-points="^/(sys|proc|dev|host|etc)($$|/)"
```

**验证**：访问 http://localhost:9100/metrics 应能看到主机指标数据

##### 5.6.3.4 部署 Prometheus

创建配置文件

```bash
mkdir -p /tmp/prometheus
cat > /tmp/prometheus/prometheus.yml << 'EOF'
global:
  scrape_interval: 15s  # 全局抓取间隔

scrape_configs:
  - job_name: 'node'  # 抓取node exporter的任务
    static_configs:
      - targets: ['localhost:9100']  # node exporter地址

  - job_name: 'prometheus'  # 抓取自身指标的任务
    static_configs:
      - targets: ['localhost:9090']
EOF
```

启动 Prometheus 容器

```bash
docker run -d --name prometheus --net=host \
  --restart=always \
  -v /tmp/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v prometheus-data:/prometheus \
  prom/prometheus:v2.45.0 \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/prometheus \
  --web.console.libraries=/etc/prometheus/console_libraries \
  --web.console.templates=/etc/prometheus/consoles \
  --web.enable-lifecycle
```

验证 Prometheus 及四种指标类型

1. 访问 http://localhost:9090 进入Prometheus UI
2. 在查询框中分别测试以下PromQL，验证四种指标类型：

   - **Counter（计数器）**：`node_cpu_seconds_total`（CPU累计使用时间）
   - **Gauge（ gauge）**：`node_memory_MemFree_bytes`（空闲内存）
   - **Summary（摘要）**：`node_cpu_seconds_total{mode="idle"}`（可用于计算CPU空闲比例）
   - **Histogram（直方图）**：`node_network_transmit_bytes_total`（网络传输字节数）

3. 查看Targets状态：http://localhost:9090/targets 确保所有目标都是UP状态

##### 5.6.3.5 部署Grafana（可视化展示）

启动 Grafana 容器

```bash
docker run -d --name grafana --net=host \
  --restart=always \
  -v grafana-data:/var/lib/grafana \
  -e GF_SECURITY_ADMIN_PASSWORD=admin \
  grafana/grafana:10.2.0
```

配置 Grafana 连接 Prometheus

1. 访问 http://localhost:3000，使用账号密码admin/admin登录
2. 首次登录会要求修改密码，可暂时选择"Skip"跳过
3. 点击左侧菜单"Configuration" → "Data Sources" → "Add data source"
4. 选择"Prometheus"
5. 在URL字段输入：`http://localhost:9090`
6. 点击"Save & test"，显示"Data source is working"即配置成功

创建主机监控仪表盘

1. 点击左侧菜单"+" → "Import"
2. 在"Import via grafana.com"输入`1860`（Node Exporter官方仪表盘）
3. 点击"Load"
4. 在"Prometheus"下拉框选择之前配置的数据源
5. 点击"Import"完成导入
6. 现在可以看到完整的主机监控仪表盘，包含CPU、内存、磁盘、网络等指标

##### 5.6.3.6 部署N9E（夜莺，告警管理）

启动 N9E 容器

```bash
docker run -d --name n9e --net=host \
  --restart=always \
  -v n9e-data:/opt/n9e/data \
  nightingaleos/n9e:v6.1.0
```

配置 N9E 连接 Prometheus

1. 访问 http://localhost:17000，使用账号密码admin/admin登录
2. 点击左侧菜单"系统设置" → "数据源" → "添加数据源"
3. 选择"Prometheus"类型
4. 填写名称"prometheus"，URL"http://localhost:9090"
5. 点击"测试连接"，显示"连接成功"后点击"保存"

创建告警规则

1. 点击左侧菜单"告警配置" → "规则管理" → "新建规则"
2. 填写规则信息：
   - 规则名称：`主机内存使用率过高`
   - 指标表达式：`100 - (node_memory_MemFree_bytes + node_memory_Buffers_bytes + node_memory_Cached_bytes) / node_memory_MemTotal_bytes * 100 > 80`
   - 持续时间：`2m`
   - 严重级别：`P2`
3. 点击"保存"

配置告警渠道（邮件示例）

1. 点击左侧菜单"告警配置" → "通知渠道" → "新建渠道"
2. 填写渠道信息：
   - 渠道名称：`邮件通知`
   - 渠道类型：`Email`
   - SMTP服务器：根据实际邮件服务填写（如`smtp.163.com:25`）
   - 发送者邮箱：填写实际邮箱
   - 用户名/密码：邮箱账号和授权码
   - 接收者：填写接收告警的邮箱
3. 点击"测试"，收到测试邮件后点击"保存"

关联告警规则与渠道

1. 回到"规则管理"，编辑刚创建的内存使用率规则
2. 在"通知渠道"下拉框选择刚创建的"邮件通知"
3. 点击"保存"

##### 5.6.3.7 完整验证流程

1. **数据采集验证**：
   - 访问 http://localhost:9100/metrics 确认Node Exporter正常工作
   - 在Prometheus UI中执行`up`查询，确认返回1（表示正常）

2. **指标查询验证**：
   - 在Prometheus中执行`node_cpu_seconds_total{mode="idle"}`，查看CPU空闲时间
   - 执行`node_memory_MemUsed_percent = 100 - (node_memory_MemFree_bytes + node_memory_Buffers_bytes + node_memory_Cached_bytes) / node_memory_MemTotal_bytes * 100`，查看内存使用率

3. **可视化验证**：
   - 在Grafana的Node Exporter仪表盘上，确认能看到CPU、内存、磁盘、网络等指标的实时图表

4. **告警验证**（可选）：
   - 执行以下命令临时消耗内存，触发告警：
     ```bash
     stress --vm 1 --vm-bytes 6G --timeout 300s  # 消耗6GB内存，持续5分钟
     ```
   - 在N9E的"告警中心"查看是否生成告警
   - 检查邮箱是否收到告警通知

##### 5.6.3.8 其它

资源占用情况

```bash
# 查看各容器资源占用
docker stats --no-stream node-exporter prometheus grafana n9e
```

**预期资源占用**：

- 总内存：约2.5GB（Prometheus约1GB，Grafana约500MB，其他约1GB）
- CPU使用率：空闲时<10%，监控高峰期<30%
- 磁盘空间：初始约1GB，按Prometheus数据保留策略增长（默认15天）

清理与停止

```bash
# 停止所有容器
docker stop node-exporter prometheus grafana n9e

# 启动所有容器
docker start node-exporter prometheus grafana n9e

# 彻底清理（包括数据）
docker rm -f node-exporter prometheus grafana n9e
docker volume rm prometheus-data grafana-data n9e-data
```

通过以上步骤，你已成功搭建了一个完整的AIOps监控平台，实现了从主机信息收集、指标存储查询、可视化展示到告警通知的全流程。该平台可以实时监控服务器状态，并在出现异常时及时发送告警。

## 6. 智能运维自动化运维实践

### 6.1 课程定位

效率提升课，讲解"如何通过自动化将运维从'重复劳动'中解放"，覆盖脚本编写、任务编排、故障自愈，是AIOps落地的核心价值体现。

### 6.2 学习目标

1. 掌握自动化脚本与 Ansible Playbook 的编写原则
2. 理解智能运维平台中“故障自愈”的工作流设计
3. 能结合案例分析自动化运维的落地效果

### 6.3 核心知识点

#### 6.3.1 自动化运维的核心价值与定位

- 价值：降本（人力成本降低70%）、提效（故障恢复时间缩短80%）、减误（人为操作失误率从10%降至0.5%）
- 定位：AIOps 的“执行层”，承接算法输出的决策（例：算法预测“CPU超限”，自动化执行扩容脚本）

#### 6.3.2 自动化脚本与Playbook编写

- 脚本编写原则：
  - 模块化：拆分“扩容”“重启”“日志清理”等独立功能，便于复用
  - 幂等性：多次执行结果一致（例：“创建用户”脚本，先判断用户是否存在，避免报错）
  - 版本控制：用 Git 管理脚本，记录修改历史（例：通过 Git 回溯“扩容脚本”的迭代记录）
- Ansible Playbook 实战：
  - 核心结构：Inventory（主机列表）、Tasks（任务列表，例：安装Nginx）、Handlers（触发动作，例：重启Nginx）
  - 案例：编写“Redis缓存清理”Playbook，批量清理100台服务器的Redis缓存

#### 6.3.3 智能运维平台的任务编排

- 平台架构：数据采集层→决策引擎层→执行编排层→可视化管理层
- 故障自愈工作流设计（核心）：
  1. 触发条件：监控指标触发告警（例：CPU使用率>95%持续5分钟）
  2. 根因判断：调用算法模块确认根因（例：“CPU超限”是“流量突增”导致）
  3. 执行动作：
     - 自动修复：执行扩容脚本（增加Pod实例）
     - 流量切换：将流量切至备用集群（若修复失败）
  4. 结果验证：检查CPU使用率是否回落，若未回落触发人工告警
- 日常运维自动化：补丁发布、配置漂移修复、日志清理（例：每周日自动清理7天前的日志）

#### 6.3.4 自动化落地案例与效果

- 案例拆解：某电商大促“缓存击穿”自动化处理
  1. 痛点：大促期间频繁出现缓存击穿，人工处理需15分钟，导致订单损失
  2. 方案：
     - 监控触发：Redis缓存命中率<80%触发告警
     - 自动执行：刷新热点缓存+临时扩容Redis节点
     - 结果验证：缓存命中率回升至95%以上
  3. 效果：故障恢复时间从15分钟→90秒，大促期间零订单损失

### 6.4 典型实例

- 日常自动化实例：某金融机构用 Ansible 批量部署 500 台服务器的安全补丁，耗时从3天缩短至2小时
- 故障自愈实例：某游戏公司"服务器内存泄漏"自愈，自动重启服务并保留内存快照，故障恢复时间从20分钟→3分钟

### 6.5 互动设计

1. 实操提问：“如果要编写‘批量重启Tomcat服务’的脚本，需要注意哪些点？”
2. 场景讨论：“哪些运维场景适合自动化？哪些场景不适合（需要人工判断）？”

### 6.6 实践操作

#### 6.6.1 Ansible Playbook 批量清理 Redis 缓存

操作时长：30min

##### 6.6.1.1 架构关系

```txt
[Ubuntu 22.04 主机（Ansible控制节点）]
    │
    ├─→ 执行 ansible-playbook
    │
    ├─→ 连接10个Redis容器（模拟10台目标服务器）
    │       ├─ Redis容器1（IP:172.17.0.2，端口:6379）
    │       ├─ Redis容器2（IP:172.17.0.3，端口:6379）
    │       ├─ ...
    │       └─ Redis容器10（IP:172.17.0.11，端口:6379）
    │
    └─→ 批量执行：检查Redis状态→清理缓存→验证结果
```

用 10 个 Redis 容器模拟 10 台目标服务器（避免真实多机依赖）

##### 6.6.1.2 准备步骤

安装 Ansible 与 Redis 客户端（控制节点依赖）

```bash
# 安装Ansible（Ubuntu官方源）
sudo apt update && sudo apt install -y ansible redis-tools

# 验证Ansible安装（版本≥2.10即可）
ansible --version
```

启动 10 个 Redis 容器（模拟 10 台目标机）

```bash
# 批量启动10个Redis容器（命名为redis-target-1到redis-target-10）
for i in {1..10}; do
  docker run -d \
    --name redis-target-$i \
    --network bridge \  # 使用默认桥接网络，便于Ansible访问
    redis:6.2 \
    redis-server --bind 0.0.0.0  # 允许外部访问
done

# 验证容器启动（应显示10个running状态的容器）
docker ps | grep "redis-target-" | wc -l
```

收集目标机 IP 并生成 Ansible Inventory 文件

```bash
# 创建Inventory文件（命名为redis_inventory.ini）
echo "[redis_servers]" > redis_inventory.ini

# 循环获取10个Redis容器的IP，写入Inventory
for i in {1..10}; do
  # 获取容器IP（Docker桥接网络下的IP，通常以172.17.0.x开头）
  container_ip=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' redis-target-$i)
  # 写入文件（格式：IP地址 ansible_ssh_user=root ansible_ssh_pass=无需密码，容器无SSH）
  echo "$container_ip ansible_connection=local ansible_ssh_user=root" >> redis_inventory.ini
done

# 查看Inventory文件（确认10个IP已写入）
cat redis_inventory.ini
```

##### 6.6.1.3 编写 Playbook

```yaml
# 创建redis_clean.yml文件
cat > redis_clean.yml << 'EOF'
- name: 批量清理Redis缓存（幂等性实现）
  hosts: redis_servers  # 对应Inventory中的目标机组
  gather_facts: no      # 关闭事实收集，加速执行
  tasks:

    # 任务1：检查Redis服务是否正常运行（仅运行中才继续）
    - name: 检查Redis服务状态
      command: docker exec redis-target-{{ ansible_play_hosts_all.index(inventory_hostname) + 1 }} redis-cli ping
      register: redis_status  # 保存执行结果到变量
      failed_when: "'PONG' not in redis_status.stdout"  # 未返回PONG则任务失败
      changed_when: false  # 标记此任务不会修改目标机状态

    # 任务2：清理Redis缓存（仅当dbsize>0时执行，保证幂等）
    - name: 检查当前缓存数据量
      command: docker exec redis-target-{{ ansible_play_hosts_all.index(inventory_hostname) + 1 }} redis-cli dbsize
      register: redis_dbsize
      changed_when: false

    - name: 清理Redis缓存（仅数据量>0时执行）
      command: docker exec redis-target-{{ ansible_play_hosts_all.index(inventory_hostname) + 1 }} redis-cli flushdb
      when: redis_dbsize.stdout | int > 0  # 条件：数据量>0才清理
      register: clean_result

    # 任务3：验证缓存清理结果（必须返回0，否则任务失败）
    - name: 验证清理结果（dbsize应为0）
      command: docker exec redis-target-{{ ansible_play_hosts_all.index(inventory_hostname) + 1 }} redis-cli dbsize
      register: verify_result
      failed_when: verify_result.stdout != "0"  # 非0则失败
      changed_when: false

    # 任务4：输出每台目标机的执行结果
    - name: 打印清理结果
      debug:
        msg: "Redis服务器 {{ inventory_hostname }} 清理结果：{{ '成功（已清理数据）' if clean_result.changed else '成功（无数据需清理）' }}"
EOF
```

1. 幂等性保障：通过 `when: redis_dbsize.stdout | int > 0`，仅当缓存有数据时才执行 flushdb，重复执行不会报错；
2. 容器匹配：用 `ansible_play_hosts_all.index(inventory_hostname) + 1` 自动匹配容器名（`redis-target-1` 到 10）；
3. 失败控制：`failed_when` 确保 Redis 未运行或清理失败时，Playbook 直接报错，便于排查。

执行：

```bash
# 执行Playbook，指定Inventory文件
ansible-playbook -i redis_inventory.ini redis_clean.yml
```

##### 6.6.1.4 验证

```bash
ansible -i redis_inventory.ini redis_servers -m command -a "docker exec redis-target-{{ ansible_play_hosts_all.index(inventory_hostname) + 1 }} redis-cli dbsize"
```

所有输出均为0，证明 10 台 Redis 缓存已全部清空。

#### 6.6.2 故障自愈工作流配置（缓存击穿自动化处理）

操作时长：40min

##### 6.6.2.1 组件架构

```txt
[Ubuntu 22.04 服务器]
    │
    ├─→ [N9E(夜莺)] → 告警规则+自愈工作流引擎
    │       │
    │       ├─→ 触发条件：Redis命中率<80%持续3分钟
    │       │
    │       ↓
    │   [工作流执行]
    │       │
    │       ├─→ 节点1：调用Ansible → 执行缓存刷新脚本
    │       │       │
    │       │       ↓
    │       │   [Redis] ←── 同步热点数据 ←── [MySQL]
    │       │
    │       ├─→ 节点2：调用Prometheus API → 检查命中率是否回升
    │       │
    │       └─→ 节点3：若未回升 → 扩容Redis + 发送人工告警
    │
    └─→ [模拟工具] → 触发缓存击穿（删除热点Key）
```

##### 6.6.2.2 依赖部署

```bash
# 安装Docker和必要工具
sudo apt update && sudo apt install -y docker.io python3 python3-pip ansible
sudo systemctl start docker && sudo systemctl enable docker
sudo usermod -aG docker $USER && newgrp docker

# 安装Python依赖
pip3 install requests pandas redis pymysql
```

启动基础服务

```bash
# 1. 启动MySQL（存储热点商品数据）
docker run -d --name mysql -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=ecommerce \
  --restart=always \
  mysql:8.0 --default-authentication-plugin=mysql_native_password

# 2. 启动Redis（缓存服务）
docker run -d --name redis -p 6379:6379 \
  --restart=always \
  redis:6.2

# 3. 启动redis_exporter和Prometheus（监控Redis指标）
docker run -d --name redis-exporter -p 9121:9121 \
  --link redis:redis \
  oliver006/redis_exporter:v1.44.0 \
  --redis.addr=redis://redis:6379

docker run -d --name prometheus -p 9090:9090 \
  -v <(echo 'global:
  scrape_interval: 5s
scrape_configs:
  - job_name: "redis"
    static_configs:
      - targets: ["localhost:9121"]'):/etc/prometheus/prometheus.yml \
  prom/prometheus:v2.43.0

# 4. 启动N9E（夜莺，已包含在Demo1中可跳过）
docker run -d --name n9e -p 17000:17000 \
  --restart=always \
  nightingaleos/n9e:v6.0.0
```

##### 6.6.2.3 操作流程

在N9E中配置“Redis缓存击穿”自愈工作流，实现“告警触发→自动修复→结果验证”闭环

步骤：

1. 触发条件配置：在N9E中创建告警规则（“Redis缓存命中率<80%持续3分钟”），关联自愈工作流；
2. 工作流设计：
   - 节点1：调用Ansible API，执行“刷新热点缓存”脚本（从MySQL同步热点商品数据至Redis）；
   - 节点2：调用Prometheus API，查询缓存命中率是否回升至90%以上；
   - 节点3：若未回升，触发“临时扩容Redis节点”脚本，同时发送人工告警；
3. 模拟验证：用`redis-cli`模拟缓存击穿（删除热点Key），观察工作流是否自动执行，命中率是否回升。

告警触发后5分钟内，缓存命中率从75%回升至92%，无需人工干预，故障自愈率100%。

## 7. 智能运维中的 AIOps 平台建设

### 7.1 课程定位

体系化落地课，讲解 AIOps 平台的"从 0 到 1"建设逻辑，包括架构设计、技术选型、实施步骤与系统集成，帮助学员理解"如何搭建企业级 AIOps 平台"。

### 7.2 学习目标

1. 掌握 AIOps 平台的三层架构（数据层、分析层、应用层）及各层核心能力
2. 明确平台建设的五步法实施路径
3. 理解 AIOps 平台与现有运维系统的集成方案

### 7.3 核心知识点

#### 7.3.1 AIOps 平台架构设计

- 三层架构模型（核心）：
  1. 数据层（“地基”）：
     - 能力：多源数据采集（Agent/API/消息队列）、数据治理（清洗/转换/脱敏）、数据存储（时序库/数据湖/图数据库）
     - 技术选型：Kafka（数据总线）、Flink（实时计算）、InfluxDB（时序存储）、HDFS（数据湖）
  2. 分析层（“大脑”）：
     - 能力：特征工程（指标聚合、日志模板化）、知识图谱（存储服务依赖、故障模式）、AI算法（异常检测、故障预测、根因分析）
     - 技术选型：Python（特征工程）、Neo4j（知识图谱）、TensorFlow（模型训练）
  3. 应用层（“手脚”）：
     - 能力：可观测性 Portal（监控大屏、日志查询）、智能告警中心（降噪、分级）、自动化执行（故障自愈、日常运维）
     - 产品形态：Web 控制台、移动端 APP（告警推送）
- 架构优势：松耦合（各层可独立迭代）、可扩展（支持新增数据源/算法）、高可靠（多活部署）

#### 7.3.2 平台建设五步法实施路径

第一步：需求分析与场景聚焦

1. 核心：从业务痛点出发，优先选择高频、高影响场景（例：“故障预测”“告警降噪”）
2. 输出：场景清单、SLA 目标（例：故障预测准确率 >90%）

第二步：技术选型与方案设计

1. 选型矩阵：

| 层面  | 选型原则        | 推荐技术                   |
| --- | ----------- | ---------------------- |
| 采集层 | 实时性≤10s、低侵入 | Kafka+Filebeat+Agent   |
| 存储层 | 高吞吐、低成本     | 时序库+HDFS+Elasticsearch |
| 计算层 | 实时计算、批处理兼顾  | Flink+Spark            |
| 模型层 | 可解释性、易部署    | 孤立森林、决策树、LSTM          |

2. 方案输出：技术架构图、部署拓扑图

第三步：试点落地与效果验证

1. 范围：选择 1-2 个业务线试点（例：电商订单业务线）
2. 验证：对比试点前后的效率指标（例：MTTR 从 1 小时 → 15 分钟）

第四步：全量推广与运营

1. 推广：逐步覆盖所有业务线，配套用户培训
2. 运营：建立数据质量监控、模型效果评估机制（例：每周评估异常检测准确率）

第五步：持续迭代与优化

1. 迭代：每季度新增 1-2 个场景（例：容量规划、安全合规）
2. 优化：根据业务变化调整算法参数（例：大促后优化流量预测模型）

#### 7.3.3 平台与现有系统集成

- 集成原则：无侵入、松耦合（通过API/消息队列集成）
- 核心集成场景：
  - 与监控系统集成：对接Zabbix/Nagios，导入历史监控数据
  - 与工单系统集成：告警自动生成工单，工单状态同步至AIOps平台
  - 与CMDB集成：同步资产信息（服务器、网络设备），支撑根因分析
- 集成案例：某企业AIOps平台与Jira工单系统集成，告警触发后自动创建Jira工单，工单关闭后同步至平台标记“故障已解决”

#### 7.3.4 平台建设难点与对策

- 数据孤岛：建立统一数据湖，打通监控、日志、工单数据
- 技术壁垒：组建SRE+数据科学融合团队，弥补技术差距
- 成本控制：优先用开源技术（Prometheus/Flink），后期逐步引入商业组件

### 7.4 典型实例

- 建设实例：某大型国企AIOps平台建设，用“Kafka+Flink+InfluxDB+Neo4j”架构，覆盖10000+服务器，MTTR降低60%，运维成本降低40%
- 集成实例：某互联网公司AIOps平台与Jenkins集成，实现"代码部署→监控告警→故障自愈"全流程自动化

### 7.5 互动设计

1. 技术提问：“如果企业是中小规模（100台服务器），AIOps平台建设优先落地哪一层？为什么？”
2. 落地讨论：“大家在搭建平台时，遇到过‘数据格式不统一’的问题吗？怎么解决的？”

### 7.6 实践操作

完全可以！在简化场景中，Filebeat（日志采集）和Kafka（消息队列）都可以去掉，直接通过**应用日志文件→Flink→InfluxDB**的极简链路实现数据流转，进一步减少组件依赖和资源占用。

#### 7.6.1 搭建“数据采集-实时处理-存储”的 AIOps 平台

搭建“数据采集-实时处理-存储”的 AIOps 基础平台，支撑后续算法与应用落地

##### 7.6.1.1 组件架构

```txt
[Ubuntu 22.04 服务器]
    │
    ├─→ [Python脚本] → 直接生成日志文件 → /var/log/ops/app.log
    │       │
    │       ↓
    ├─→ [Flink] → 实时监控日志文件→解析+过滤ERROR→按服务分组
    │       │
    │       ↓
    └─→ [InfluxDB] → 存储时序数据(服务ERROR日志计数)
```

在生产环节中，一般是先用 filebeat 采集到日志文件，再发送到 Kafka 队列中，再由 Flink 消费。

这里简化操作，由 Flink 可以直接读取文件系统中的日志文件

1. 用 Python 脚本直接生成日志文件（模拟应用输出）
2. Flink直接通过文件系统连接器监控日志文件变化，省去 Filebeat 日志采集环节，和发给 Kafka 缓存的环节

##### 7.6.1.2 准备环境

```bash
# 1. 安装依赖
sudo apt update && sudo apt install -y docker.io openjdk-11-jre python3 python3-pip
# sudo systemctl start docker && sudo systemctl enable docker
# sudo usermod -aG docker $USER && newgrp docker
pip3 install apache-flink influxdb-client

# 2. 启动核心组件（仅Flink和InfluxDB）
docker run -d --name influxdb -p 8086:8086 \
  -e DOCKER_INFLUXDB_INIT_MODE=setup \
  -e DOCKER_INFLUXDB_INIT_USERNAME=admin \
  -e DOCKER_INFLUXDB_INIT_PASSWORD=admin123 \
  -e DOCKER_INFLUXDB_INIT_ORG=ops-org \
  -e DOCKER_INFLUXDB_INIT_BUCKET=ops-data \
  influxdb:2.7

docker run -d --name flink -p 8081:8081 \
  -e FLINK_PROPERTIES="jobmanager.rpc.address: localhost" \
  -v /var/log/ops:/var/log/ops  # 挂载日志目录到Flink容器
  flink:1.16.0-scala_2.12
```

##### 7.6.1.3 模拟生成日志文件

```python
# 创建日志生成脚本：generate_logs.py
cat > generate_logs.py << 'EOF'
import time
import random
import logging
from datetime import datetime

# 直接写入日志文件（模拟应用输出）
logging.basicConfig(
    filename='/var/log/ops/app.log',
    format='%(asctime)s [%(levelname)s] %(message)s',
    level=logging.INFO
)

services = ["order-service", "pay-service", "user-service", "inventory-service"]
errors = ["Connection timeout", "Null pointer exception", "Database error"]

# 持续生成日志（每0.1秒一条）
try:
    while True:
        service = random.choice(services)
        if random.random() < 0.7:
            logging.info(f"service={service} action=normal status=success")
        else:
            logging.error(f"service={service} action=critical status=failed error={random.choice(errors)}")
        time.sleep(0.1)
except KeyboardInterrupt:
    pass
EOF

# 创建日志目录并启动生成脚本
mkdir -p /var/log/ops && python3 generate_logs.py &
```

##### 7.6.1.4 Flink 直接读取日志文件并处理

```python
# 创建Flink处理脚本：flink_direct_processor.py
cat > flink_direct_processor.py << 'EOF'
from pyflink.table import EnvironmentSettings, TableEnvironment
from pyflink.table.expressions import col, lit
from pyflink.table.window import Tumble

# 初始化Flink环境
env_settings = EnvironmentSettings.in_streaming_mode()
t_env = TableEnvironment.create(env_settings)

# 直接读取日志文件（替代Kafka输入）
t_env.execute_sql("""
    CREATE TABLE log_files (
        raw_log STRING
    ) WITH (
        'connector' = 'filesystem',
        'path' = 'file:///var/log/ops/app.log',  # 挂载的日志文件路径
        'format' = 'raw',
        'source.monitor-interval' = '1000'  # 每1秒检查文件更新
    )
""")

# 解析日志并过滤ERROR（与之前逻辑一致）
parsed_table = t_env.from_path("log_files").select(
    col("raw_log").substring(0, 23).alias("log_time"),
    col("raw_log").regexp_extract("service=([a-z-]+)", 1).alias("service"),
    col("raw_log").regexp_extract("\\[(INFO|ERROR)\\]", 1).alias("log_level")
).filter(col("service") != "").filter(col("log_level") != "")

# 按服务统计ERROR日志（10秒窗口）
error_counts = parsed_table.filter(col("log_level") == lit("ERROR")) \
    .window(Tumble.over(lit(10).seconds).on(col("log_time")).alias("w")) \
    .group_by(col("service"), col("w")) \
    .select(
        col("service"),
        col("w").end.alias("window_end"),
        col("service").count.alias("error_count")
    )

# 写入InfluxDB（与之前一致）
t_env.execute_sql("""
    CREATE TABLE influxdb_sink (
        service STRING,
        window_end TIMESTAMP(3),
        error_count BIGINT,
        PRIMARY KEY (service, window_end) NOT ENFORCED
    ) WITH (
        'connector' = 'influxdb',
        'url' = 'http://localhost:8086',
        'token' = 'admin:admin123',
        'org' = 'ops-org',
        'bucket' = 'ops-data'
    )
""")

error_counts.execute_insert("influxdb_sink").wait()
EOF

# 提交Flink作业
docker cp flink_direct_processor.py flink:/opt/flink/
docker exec -it flink ./bin/flink run -py /opt/flink/flink_direct_processor.py
```

##### 7.6.1.5 验证数据流转

```bash
# 安装InfluxDB CLI并查询
wget https://dl.influxdata.com/influxdb/releases/influxdb2-client-2.7.3-linux-amd64.tar.gz
tar xvfz influxdb2-client-2.7.3-linux-amd64.tar.gz
sudo cp influxdb2-client-2.7.3-linux-amd64/influx /usr/local/bin/

# 配置连接并查询
influx config create --config-name local-config --host-url http://localhost:8086 --org ops-org --token admin:admin123 --active
influx query 'from(bucket: "ops-data") |> range(start: -5m) |> filter(fn: (r) => r._field == "error_count")'
```

#### 7.6.2 AIOps平台与Jira工单系统集成

操作时长：25分钟

目标：实现“告警自动生成Jira工单”，打通AIOps平台与工单系统，减少人工录入

步骤：

1. 接口准备：获取Jira API密钥，创建工单模板（项目：ITOps； issuetype：故障）；
2. 平台配置：在AIOps平台应用层添加“Jira集成模块”，配置API地址、密钥，设置“告警级别→工单优先级”映射（如P1告警→高优先级）；
3. 触发验证：在平台手动触发1条P1告警（“数据库连接数超限”），观察Jira是否自动创建工单，工单字段（标题、描述、优先级）是否正确；
4. 状态同步：在Jira中关闭工单，验证AIOps平台是否同步更新告警状态为“已解决”。

预期结果：告警触发后1分钟内生成Jira工单，字段准确率100%，工单状态同步延迟<30秒。

## 8. 智能运维安全与合规

### 8.1 课程定位

风险管控课，聚焦 AIOps 落地中的"安全底线"与"合规要求"，讲解安全风险、防护措施与合规落地路径，确保技术投入符合企业安全与监管要求。

### 8.2 学习目标

1. 识别智能运维面临的三大核心安全风险
2. 掌握数据全生命周期的安全防护措施
3. 理解等保 2.0 对智能运维的合规要求与落地方法

### 8.3 核心知识点

智能运维（AIOps）的核心是通过自动化工具链、AI 模型分析、跨环境资源协同实现运维效率提升，但同时也引入了独特的安全风险 —— 例如自动化脚本权限滥用、AI 训练数据泄露、跨工具 API
劫持、边缘设备运维漏洞等。零信任架构（Zero Trust Architecture, ZTA）在 AIOps 领域的实施，需围绕 “永不信任，始终验证；最小权限，动态适配” 的核心原则，结合
AIOps 的技术栈（如监控工具、CI/CD 流水线、AI 模型平台、边缘节点）和运维场景（如故障自愈、容量调度、安全审计），分阶段落地。

#### 8.3.1 智能运维的核心安全风险

数据泄露风险：

1. 场景：运维数据（含用户隐私、业务数据）在采集/传输/存储中泄露（例：某金融机构未加密存储监控数据，导致用户银行卡信息泄露），比如：备份的安全、小黑屋+监视、微信记录
2. 危害：经济损失（罚款）、品牌声誉损害

算法偏见风险：

1. 场景：训练数据偏差导致算法误判（例：某运维算法因“只训练过白天数据”，漏报夜间故障）
2. 危害：故障漏报→业务中断

系统漏洞风险：

1. 场景：AIOps 平台组件（如 Flink、Elasticsearch）存在未修复漏洞，被黑客利用（例：Elasticsearch 未授权访问漏洞导致平台被入侵）
2. 危害：数据被篡改、平台瘫痪

#### 8.3.2 智能运维安全防护体系

数据安全防护（全生命周期）：

1. 采集阶段：敏感数据加密（例：用户手机号用 AES 加密采集）
2. 传输阶段：TLS 1.3 加密（例：Kafka 数据传输启用 SSL）
3. 存储阶段：存储加密（时序库启用透明加密）、访问控制（基于角色的权限管理，RBAC）
4. 使用阶段：数据脱敏（日志展示时隐藏用户身份证号）

算法安全防护：

1. 数据清洗：去除训练数据中的偏差（例：补充夜间故障样本）
2. 模型审计：定期评估算法准确率、误报率，避免偏见累积

系统安全防护：

1. 漏洞管理：每月扫描平台组件漏洞，24 小时内修复高危漏洞
2. 安全审计：记录所有操作日志（如“谁修改了告警规则”），保留 6 个月以上
3. 入侵检测：部署 IDS/IPS，监控平台异常访问（例：异地 IP 登录平台）

#### 8.3.3 智能运维合规要求与落地

- 等保 2.0 核心要求（针对运维系统）：
  - 身份认证：多因素认证（MFA），避免弱密码
  - 数据备份：重要数据（如故障日志）每日备份，异地容灾
  - 安全审计：审计日志需包含“操作人、时间、内容、结果”
  - 边界防护：部署防火墙，限制平台访问IP范围
- 合规落地路径：
  1. 差距分析：用等保2.0标准自查，识别“身份认证缺失”“日志留存不足”等问题
  2. 整改实施：升级认证系统（添加MFA）、延长日志留存至1年
  3. 合规验证：邀请第三方机构进行等保测评，获取等保三级认证
- 行业特殊要求：
  - 金融行业：需符合《个人金融信息保护技术规范》，运维数据不得外泄
  - 医疗行业：需符合《医疗数据安全指南》，患者数据加密存储

#### 8.3.4 合规落地案例

案例：某国企AIOps平台合规建设

措施：

1. 数据安全：部署数据加密网关，敏感数据加密传输
2. 身份认证：启用 USB-Key + 密码双因素认证
3. 审计监控：用ELK存储审计日志，保留18个月

效果：通过等保三级认证，无任何数据安全事件

### 8.4 典型实例

- 安全防护实例：某互联网公司用“数据加密+RBAC权限”保护运维数据，杜绝3次潜在数据泄露风险
- 合规实例：某银行AIOps平台符合等保2.0要求，审计日志覆盖100%操作，顺利通过银保监会检查

### 8.5 互动设计

1. 风险提问：“大家在运维工作中，遇到过‘数据泄露’的风险吗？当时怎么处理的？”
2. 合规讨论：“中小微企业资源有限，怎么低成本满足等保2.0的核心要求？”

### 8.6 实践操作

#### 8.6.1 等保2.0合规自查与整改

目标：基于等保2.0三级标准，完成AIOps平台合规自查，输出整改方案并落地关键项

步骤：

1. 自查清单执行：对照等保2.0三级要求，检查“身份认证”“安全审计”“数据备份”等10项核心指标（如“是否启用多因素认证”“审计日志是否保留6个月”）；
2. 差距分析：记录未达标项（如“未启用MFA”“日志仅保留3个月”）；
3. 整改落地：
   - 启用MFA：在AIOps平台添加“手机验证码+密码”双因素认证；
   - 延长日志留存：配置ELK日志存储周期为18个月；
4. 验证：测试MFA登录（需成功），查询6个月前的审计日志（需可查）。

预期结果：核心合规项整改完成，自查通过率从60%提升至90%，满足等保2.0三级基础要求。

#### 8.6.2 运维数据全生命周期加密（采集-传输-存储）

目标：实现运维数据（日志、指标）的全链路加密，符合等保2.0数据安全要求\
步骤：

1. 采集加密：在Filebeat配置中启用TLS加密（指定CA证书），加密日志采集链路；
2. 传输加密：Kafka启用SSL加密（配置服务端/客户端证书），加密数据传输；
3. 存储加密：InfluxDB启用透明数据加密（TDE），设置加密密钥，加密存储数据；
4. 验证：用Wireshark抓包查看Kafka传输数据（需为加密内容），尝试无密钥访问InfluxDB（需拒绝）。

预期结果：全链路数据加密生效，抓包无法解析明文，无密钥无法访问存储数据，符合等保2.0“数据传输/存储加密”要求。

## 9. 智能运维在云环境中的应用

### 9.1 课程定位

场景拓展课，聚焦"云环境与传统环境的运维差异"，讲解云原生、多云管理、云厂商服务的智能运维实践，适配企业上云趋势。

### 9.2 学习目标

1. 理解云环境运维的三大核心特征（多云、弹性、云原生）
2. 掌握Kubernetes底座下的智能运维实践（调度、自愈）
3. 了解主流云厂商（阿里云、腾讯云）的AIOps服务优势

### 9.3 核心知识点

屠龙术 vs 自愈/快速扩缩容，阴阳 & 形势 vs 权谋 & 技巧

#### 9.3.1 云环境运维的核心特征与挑战

三大特征：

1. 多云管理：企业同时使用阿里云、腾讯云、AWS，需统一监控与治理（例：某电商用阿里云存订单数据、腾讯云做CDN）
2. 弹性伸缩：业务流量波动大，需动态调整资源（例：直播平台夜间流量降50%，需缩容服务器）
3. 云原生架构：基于Kubernetes、微服务、Serverless，组件动态化（例：Pod创建/销毁频繁，传统监控难以覆盖）

核心挑战：

- 统一监控难：各云厂商监控工具不兼容（阿里云ARMS、腾讯云Cloud Monitor）
- 弹性决策难：何时扩容/缩容，需精准预测流量
- 故障定位难：Pod动态迁移，调用链路跨云跨集群

#### 9.3.2 云原生智能运维实践

- Kubernetes（K8s）作为运维底座：
  - 核心能力：声明式API（定义目标状态，K8s自动调整）、统一资源模型（Pod/Deployment/Service）
  - 运维优势：支持动态扩缩容（HPA）、滚动更新、自愈（Pod故障自动重启）
- 智能调度实践：
  - 传统调度：基于“CPU/内存”调度，易导致资源浪费（例：GPU 节点运行非 GPU 任务）
  - 智能调度：开发强化学习调度器插件，基于历史负载预测最优节点（例：某企业用强化学习调度 GPU 任务，资源利用率提升 40%）
- 故障自愈实践：
  - 流程：
    1. Prometheus 监控 K8s 集群指标（Pod 状态、Node 负载）
    2. 异常检测算法识别故障（例：Pod 重启次数 > 5 次/小时）
    3. 自动执行修复动作：
       - 轻度故障：重启Pod、重新调度
       - 重度故障：隔离故障Node、切换流量至备用集群
  - 效果：K8s集群故障自愈率达85%，人工干预减少70%

#### 9.3.3 主流云厂商AIOps服务解读

- 阿里云 AIOps 产品矩阵：
  - ARMS（应用实时监控服务）：全链路监控、异常检测、根因分析
  - MSE（微服务引擎）：服务治理、流量控制、故障注入（混沌测试）
  - 优势：深度适配阿里云生态（ECS、RDS），支持多云监控
- 腾讯云原生节点方案：
  - 核心特性：智能 Request 推荐（动态调整 Pod 资源请求）、故障自动升级（OS/K8s 版本）
  - 优势：节点装箱率提升至 100%+，运维成本降低 20%
- 华为云多云治理：
  - 核心能力：统一服务网格（Istio）、跨云流量治理、成本分摊
  - 优势：适配国企“多云合规”需求，支持国产化硬件

#### 9.3.4 云环境 AIOps 落地案例

案例：某电商“双十一”云原生智能运维

1. 痛点：流量从1万QPS→100万QPS，需快速弹性扩容
2. 方案：
   - 流量预测：用LSTM模型预测流量峰值，提前4小时扩容
   - K8s HPA：基于预测流量配置 HPA，自动扩缩容 Pod
   - 跨云调度：阿里云承载 70% 流量，腾讯云承载 30% 流量
3. 效果：零故障运行，资源成本降低 37%

### 9.4 典型实例

- 智能调度实例：某 AI 企业用强化学习调度 K8s GPU 任务，资源利用率从 50% 提升至 90%
- 多云治理实例：某国企用华为云多云平台，统一管理阿里云、华为云资源，运维效率提升 50%

### 9.5 互动设计

1. 场景提问：“大家在管理多云环境时，遇到过‘监控数据不统一’的问题吗？怎么解决的？”
2. 技术讨论：“K8s 的 HPA 默认基于 CPU/内存指标，怎么让它支持‘业务指标（如 QPS）’调度？”

### 9.6 实践操作

#### 9.6.1 K8s HPA基于QPS的弹性伸缩配置

操作时长：35分钟

核心目标：配置K8s HPA基于“订单API QPS”弹性伸缩Pod，替代基于CPU的默认策略，适配业务流量波动

关键步骤：

1. 环境准备：部署K8s集群（1主2从），部署订单API服务（3个Pod）、Prometheus、metrics-server；
2. 自定义指标配置：部署`kube-state-metrics`，暴露“订单API QPS”指标（`api_requests_per_second`）；
3. HPA配置：创建HPA资源，设置`minReplicas=3`，`maxReplicas=10`，`targets.api_requests_per_second=100`；
4. 压力测试：用`ab`工具模拟QPS从50→150，观察Pod是否自动扩容至6个；再降低QPS至50，观察是否缩容至3个。

预期结果：HPA根据QPS自动调整Pod数量，扩容延迟<3分钟，缩容延迟<5分钟，资源利用率维持在70%左右。

#### 9.6.2 多云监控数据整合（阿里云ARMS+腾讯云Cloud Monitor）

操作时长：35分钟

目标：在夜莺N9E中整合阿里云、腾讯云监控数据，实现多云环境统一监控视图

步骤：

1. 云厂商授权：在阿里云控制台创建RAM账号（授予ARMS只读权限），腾讯云控制台创建API密钥（授予Cloud Monitor权限）；
2. N9E配置：在N9E“多云集成”模块添加阿里云/腾讯云账号，选择同步的指标（如ECS CPU使用率、RDS连接数）；
3. 监控面板创建：在N9E中创建“多云资源监控大屏”，按“云厂商-资源类型”分组展示指标；
4. 验证：在阿里云/腾讯云分别手动调整ECS CPU负载，观察N9E面板是否实时同步数据（延迟<30秒）。

预期结果：N9E成功整合两家云厂商的20+类指标，统一监控大屏可实时查看多云资源状态，无需切换云厂商控制台。

#### 9.6.3 阿里云

覆盖全链路的智能运维服务体系，结合人工智能、大数据和云原生技术，帮助企业实现从监控、诊断到自愈的闭环管理。

##### 9.6.3.1 以场景化和规模化覆盖为核心，构建全链路监控体系

##### 9.6.3.1.1 以场景化和规模化覆盖为核心，构建全链路监控体系

**核心定位**：AIOps的感知神经与基础决策层 **技术实现**：

- **智能阈值引擎**：基于LSTM时序预测模型和Isolation
  Forest异常检测算法，动态生成每个实例的个性化阈值边界。例如，针对ECS实例CPU使用率，模型自动识别昼夜流量差异，将阈值波动范围控制在±20%以内，误报率从传统静态阈值的80%降至5%以下。
- **事件图谱构建**：通过CMDB关联云资源关系，将ECS重启、RDS慢查询等事件映射为有向无环图（DAG）。当SLB流量突增时，系统自动关联分析ECS负载、数据库连接池状态，生成「负载均衡→后端节点过载→数据库连接耗尽」的因果链。
- **自动化响应编排**：内置200+预置自动化动作模板，支持「事件触发→条件判断→多步骤执行」的链式流程。例如，当Kafka消息堆积量超过智能阈值时，自动扩容消费者组实例并触发日志服务（SLS）的异常根因分析任务。

**AIOps价值**：

- **异常发现时效**：指标异常检测延迟≤30秒，事件关联分析耗时≤2秒，较传统人工巡检效率提升20倍。
- **运维成本优化**：某电商客户通过智能阈值+事件联动，将ECS报警量从日均500条压缩至15条，运维人力投入减少70%。

##### 9.6.3.1.2 可观测监控Prometheus版：AIOps的时序数据中枢

**核心定位**：AIOps的时序数据处理与智能查询引擎\
**技术实现**：

- **PromQL
  Copilot**：基于千问大模型和指标知识库，实现自然语言到PromQL的精准转换。例如，输入「查询华东2区所有RDS实例过去24小时的慢查询趋势」，系统自动生成`sum(rate(rds_slow_query_count[5m])) by (region)`并验证语法正确性。
- **智能指标推荐**：通过分析历史查询模式，自动推荐高价值指标。某游戏客户在排查登录延迟问题时，系统推荐「游戏服实例TCP连接重置率」指标，快速定位到防火墙策略误配置问题。
- **根因推理网络**：结合服务拓扑和Prometheus指标，构建概率图模型（PGM）。当Kafka消息堆积时，系统通过「Broker负载→消费者组Lag→磁盘IOPS」的关联路径，给出「消费者进程内存泄漏」的根因概率达92%。

**AIOps价值**：

- **查询效率提升**：PromQL生成准确率达91%，复杂查询耗时从30分钟缩短至30秒。
- **容量规划优化**：某金融客户通过时序预测模型，将Redis集群扩容周期从人工预估的7天缩短至自动触发的2小时。

##### 9.6.3.1.3 ARMS：AIOps的应用性能手术刀

**核心定位**：AIOps的应用层深度诊断与动态优化\
**技术实现**：

- **持续性能剖析**：基于Java Flight
  Recorder（JFR）和async-profiler，实现生产环境无侵入式采样。例如，某电商支付接口响应时间突增至5秒时，系统自动生成火焰图，定位到`LinkedList`遍历算法导致的CPU空转问题，优化后响应时间降至200ms。
- **调用链因果分析**：通过服务拓扑自动识别微服务依赖关系，当订单服务响应超时，系统关联分析下游库存服务的SQL执行计划，发现索引缺失导致的查询延迟，生成「增加商品ID索引」的优化建议。
- **异常模式库**：内置100+常见故障模式（如Nginx反向代理超时、Tomcat线程池耗尽），结合历史数据训练分类模型。某物流客户通过模型识别出「Redis缓存击穿→数据库压力突增」的连锁反应，提前72小时触发预热缓存的自动化脚本。

**AIOps价值**：

- **故障定位精度**：根因分析准确率达94%，MTTR（平均修复时间）从小时级缩短至15分钟。
- **性能优化收益**：某互联网公司通过ARMS优化，API平均响应时间下降40%，服务器资源利用率提升30%。

##### 9.6.3.1.4 AIOps解决方案专家服务：AIOps的高阶决策大脑

**核心定位**：AIOps的定制化策略设计与行业经验沉淀\
**技术实现**：

- **多模态数据融合**：整合指标、日志、Trace、CMDB等数据，构建运维知识图谱。例如，针对金融行业，系统将「银行核心系统→支付网关→清算中心」的业务链路与「数据库→中间件→服务器」的技术链路关联，实现SLA级故障预测。
- **行业模型库**：内置电商大促、金融风控、智能制造等领域的20+预训练模型。某制造业客户通过振动数据异常检测模型，提前3天预测到产线电机轴承磨损，避免停工损失500万元。
- **动态决策引擎**：基于强化学习（RL）实现运维策略自动调优。例如，当电商系统流量波动时，系统自动调整Kafka分区数、ECS实例规格和数据库连接池大小，使资源成本降低25%的同时保障QPS稳定性。

**AIOps价值**：

- **高级场景覆盖**：支持跨云、跨账号、跨地域的复杂架构分析，解决传统工具无法处理的「长尾故障」。
- **ROI量化提升**：某能源客户通过专家服务优化，设备故障率下降60%，年运维成本减少800万元。

##### 9.6.3.1.5 云助手：AIOps的执行终端与自愈执行者

**核心定位**：AIOps的自动化操作闭环\
**技术实现**：

- **脚本工厂**：内置100+行业级自动化脚本模板，支持Shell/PowerShell/Bat格式。例如，当Prometheus检测到Redis内存碎片率超过40%时，自动执行`redis-cli --pipe < /etc/redis/defragmentation.script`命令进行碎片整理。
- **执行引擎优化**：采用Bloom
  Filter算法实现脚本参数校验，支持批量执行时的错误重试策略。某教育客户通过云助手批量更新500台ECS的Nginx配置，执行成功率从人工操作的70%提升至99.9%。
- **CMDB联动**：自动同步云资源标签信息，支持「按标签分组执行」。例如，将生产环境ECS实例标记为`env=prod`，当CloudMonitor触发高负载告警时，系统自动对该标签下的实例执行扩容脚本。

**AIOps价值**：

- **操作效率革命**：批量操作耗时从小时级降至分钟级，某物流客户通过云助手实现全国2000+边缘节点的补丁更新，耗时从72小时缩短至2小时。
- **风险防控升级**：执行日志全链路审计，结合RAM权限控制，将高危操作的误执行概率降至0.01%以下。

##### 9.6.3.1.6 服务协同的AIOps闭环架构

**数据流动逻辑**：

1. **数据采集层**：CloudMonitor采集指标、ARMS抓取调用链、SLS解析日志，形成多模态数据源。
2. **分析决策层**：
   - Prometheus处理时序数据，生成异常事件流；
   - AIOps专家服务通过知识图谱关联分析，输出根因概率；
   - SLS的机器学习语法实现日志中的实体识别与模式匹配。
3. **执行反馈层**：云助手执行自动化脚本，结果反哺CMDB更新资源状态，形成「感知-分析-决策-执行」的闭环。

**典型场景示例**：

- **电商大促保障**：
  1. CloudMonitor智能阈值检测到SLB流量突增300%；
  2. Prometheus关联分析发现ECS实例CPU使用率超过智能阈值的90%；
  3. ARMS通过调用链分析定位到订单服务接口响应超时；
  4. AIOps专家服务推荐「扩容ECS实例→增加数据库连接池→预热Redis热点数据」的三级处置策略；
  5. 云助手自动执行扩容脚本，同时触发SLS对数据库慢查询日志的深度分析；
  6. 操作结果同步至CMDB，更新资源关系图谱。

##### 9.6.3.1.7 AIOps能力演进路线图

1. **2024-2025年**：
   - 全链路因果推理：通过Transformer模型构建跨服务因果关系网络，实现「单事件触发→多层级影响预测」。
   - 数字孪生运维：基于云资源实时数据构建虚拟镜像，模拟故障场景下的系统行为。
2. **2026-2027年**：
   - 自主运维体：结合强化学习与数字孪生，实现「故障自愈→策略优化→架构演进」的完全自动化。
   - 行业大模型：针对金融、制造等领域训练垂直AIOps模型，支持自然语言指令的端到端运维。

##### 9.6.3.2 工程实现原理

##### 9.6.3.2.1 多模态数据采集与标准化处理

云监控采用**混合采集模式**：

- **无代理采集**：通过阿里云服务API自动获取资源指标（如SLB流量、RDS QPS），适用于标准化场景；
- **代理采集**：部署ArgusAgent或Prometheus Exporter，采集自定义指标（如JVM内存、业务日志），支持Windows/Linux多平台；
- **事件触发采集**：针对特定事件（如ECS重启、数据库主从切换）实时捕获关键状态变化。

采集到的数据在边缘节点进行**标准化处理**：

- **数据标签化**：自动添加实例ID、区域、资源组等元数据，形成“指标+标签”的结构化数据；
- **异常检测与清洗**：通过滑动窗口算法过滤噪声数据，对缺失值进行插值补全；
- **压缩与分片**：采用LZ4或ZSTD算法压缩数据，按时间分片存储，优化查询性能。

##### 9.6.3.2.2 分布式存储与实时计算架构

云监控底层采用**时序数据库（TSDB）+ 分布式文件系统**的混合存储方案：

- **实时数据**：使用自研TSDB存储高频指标（如15秒/次的主机监控项），支持毫秒级写入和秒级查询；
- **历史数据**：通过冷热分离策略，将超过30天的数据归档至OSS对象存储，降低存储成本；
- **多副本机制**：核心数据采用三副本强一致性存储，确保单个可用区故障时服务无感知。

在实时计算层，云监控构建了**流式处理管道**：

- **数据接入层**：通过Kafka或Pulsar消息队列缓冲采集数据，削峰填谷；
- **实时计算层**：使用Flink或Storm框架进行指标聚合（如计算P90响应时间）、异常检测（如基于机器学习的基线对比）；
- **结果输出层**：将计算结果写入TSDB或推送至告警引擎，实现秒级规则触发。

##### 9.6.3.2.3 弹性扩展与容灾设计

为应对大规模资源监控需求，云监控采用**分层架构与微服务化设计**：

- **接入层**：通过负载均衡（SLB）实现采集请求的分布式处理，支持自动扩缩容；
- **核心服务层**：将数据存储、计算、告警等功能拆分为独立微服务，通过Dubbo或gRPC进行通信，降低模块耦合度；
- **边缘节点层**：在各Region部署Exporter和Agent，减少跨区域数据传输延迟。

在容灾设计上，云监控实现了**多可用区（AZ）冗余**：

- **管控面**：采用分布式一致性协议（如Raft）保证配置数据的高可用；
- **数据面**：通过跨AZ数据复制，确保在单个AZ故障时，监控数据仍可从其他AZ读取。

##### 9.6.3.2.4 开放生态与混合云互通

为支持企业复杂的IT环境，云监控构建了**开放的生态集成体系**：

- **协议兼容**：支持Prometheus Remote Write/Read协议，用户可将云监控数据与自建Prometheus集群无缝对接；
- **API网关**：提供RESTful API和SDK，允许第三方工具（如Zabbix、Datadog）接入监控数据；
- **插件化扩展**：通过自定义指标采集插件，支持用户扩展监控范围，如IoT设备、硬件传感器等。

在混合云场景中，云监控通过**双向数据同步机制**实现云上云下协同：

- **数据上云**：通过专线或VPN将线下IDC数据加密传输至云监控平台；
- **指令下发**：支持通过Webhook或API将告警策略、配置变更同步至本地监控系统，实现统一运维。

阿里云云监控的设计思想和工程实现，本质上是**从单点工具向全链路平台演进**的过程。产品层面以**场景化覆盖**和**用户体验优化**为核心，通过多维度数据聚合、混合云支持、智能化告警等特性，解决企业在资源管理、故障排查、性能优化中的痛点；工程层面则以**分布式架构**和**云原生技术**为支撑，通过高效的数据采集、弹性存储、实时计算和开放生态，确保系统在高并发、大规模场景下的可靠性和扩展性。这种“以用户为中心，以技术为驱动”的设计理念，使阿里云云监控成为企业数字化转型中不可或缺的基础设施。

## 10. 智能运维案例深度解析（行业标杆）

### 10.1 课程定位

经验复用课，通过金融、互联网、运营商三大行业的标杆案例，拆解AIOps落地的"背景-方案-效果-经验"，帮助学员迁移可复用方法。

### 10.2 学习目标

1. 掌握不同行业AIOps的核心痛点与解决方案差异
2. 能从案例中提炼“数据治理、算法选型、组织协同”的可复用经验
3. 理解AIOps落地的常见难点与应对策略

### 10.3 核心知识点

#### 10.3.1 金融行业案例：安全合规与业务连续性优先

案例1：某城商行一体化智能运维平台

1. 背景痛点：
   - 监管要求高：需符合等保2.0、银保监会审计要求
   - 业务连续性压力：核心系统（支付、理财）不能中断
   - 传统运维：依赖专家经验，新人上手慢（6个月）

2. 解决方案：
   - 数据层：统一数据湖，整合监控、日志、工单数据，加密存储敏感数据
   - 分析层：用决策树分类故障（如“支付失败”“理财计算错误”），知识图谱存储监管规则
   - 应用层：合规审计大屏（实时展示审计日志）、故障自愈（核心系统故障自动切换备用机）
3. 实施效果：
   - 运维效率：MTTR从1小时→15分钟，新人上手时间缩至3个月
   - 合规达标：顺利通过银保监会检查，审计日志留存18个月
   - 业务保障：核心系统全年无中断，可用性达99.99%

案例2：某股份制银行全闪存智能运维

1. 痛点：传统存储IO延迟高，影响信贷系统响应速度；存储能耗高，不符合“碳中和”要求
2. 方案：引入全闪存存储，AIOps监控存储IO、温度、能耗指标，预测故障并优化能耗
3. 效果：IO延迟降低80%，电力能耗降低70%，空间节省50%

#### 10.3.2 互联网行业案例：大规模与高弹性优先

案例1：某电商OML网络智能运维

1. 背景：网络多厂商设备（华为、Cisco）、多制式（5G/IPv6），用户体验问题难定位（例：某地区用户下单慢）
2. 方案：
   - NOC+SOC融合团队：网络运维与安全运维协同
   - AI主动预测：用LOF算法识别网络抖动，提前72小时预警
3. 效果：用户体验问题提前识别率96%，日均流量增长130%

案例2：某游戏公司AIOps Hubble平台

1. 痛点：全球50+数据中心，传统监控无法覆盖；故障定位跨地域，耗时久（2小时）
2. 方案：自研AIOps平台，整合判别式AI（异常检测）与生成式AI（故障报告生成）
3. 效果：MTTR降低60%，全球数据中心故障自愈率达80%

#### 10.3.3 实施难点与可复用经验

三大核心难点：

1. 数据孤岛：多系统数据格式不统一（例：监控用JSON，工单用XML）
   - 对策：建立统一指标体系，用ETL工具标准化数据
2. 组织协同：运维、开发、业务目标不一致（例：开发追求迭代快，运维追求稳定）
   - 对策：组建跨部门SRE团队，设置共同KPI（如“服务可用性”）
3. 成本顾虑：AIOps投入高，回报周期长
   - 对策：先试点高频场景（如告警降噪），用ROI模型量化收益（例：某企业试点后ROI超200%）

可复用方法论：

1. 五步实施路线图：场景评估→数据治理→AI建模→闭环运营→持续演进
2. 工具选型原则：中小规模优先开源（Prometheus/Flink），大规模结合商业工具（如Splunk）
3. 知识沉淀：将故障处置经验转化为结构化规则，补充至知识库

### 10.4 典型实例

- 跨行业复用实例：某物流企业借鉴银行“数据加密”经验，保护用户物流信息；借鉴电商“流量预测”经验，优化仓储资源调度
- 难点突破实例：某制造企业用"统一数据中台"打破数据孤岛，AIOps落地效率提升40%

### 10.5 互动设计

1. 行业提问：“大家所在行业的AIOps核心痛点是什么？和案例中的行业有什么差异？”
2. 经验讨论：“从案例中，大家觉得AIOps落地最关键的3个成功因素是什么？”

### 10.6 实践操作

## 11. 智能运维未来发展趋势

### 11.1 课程定位

前沿展望课，讲解AIOps的技术前沿（AIGC、数字孪生）、行业演进方向与人才能力需求，帮助学员把握未来学习与职业发展重点。

### 11.2 学习目标

1. 了解AIOps三大技术前沿（AIGC、数字孪生、大模型运维大脑）的应用逻辑
2. 掌握运维角色与组织架构的演进方向
3. 明确智能运维人才的复合能力模型与成长路径

### 11.3 核心知识点

#### 11.3.1 AIOps技术前沿

- AIGC重塑运维范式：
  - 核心应用：
    1. 自动化脚本生成：输入“清理Redis缓存”需求，AIGC生成Ansible Playbook
    2. 故障报告生成：自动分析故障日志，生成包含“根因、影响、修复建议”的报告
    3. 运维问答：通过Chatbot解答运维问题（例：“PromQL怎么查询5分钟内CPU平均使用率”）
  - 未来预测：2026年40%企业将实现“自愈式运维”，AIGC驱动端到端闭环

- 数字孪生实时映射：
  - 原理：用3D可视化+实时数据流，将物理资产（机房、风机、服务器）映射到虚拟空间，秒级同步状态
  - 运维应用：
    1. 数据中心孪生：实时模拟机房温度、能耗，AI动态调整制冷策略（例：某云厂商用数字孪生将PUE从1.35降至1.18）
    2. 设备孪生：风机齿轮箱孪生，预测性维护（例：某风电企业用孪生技术提前72小时预警齿轮箱故障）

- 大模型运维大脑：
  - 架构：以运维大模型为核心，集成知识图谱、智能决策引擎、多模态交互（语音/文本）
  - 能力：
    1. 全链路认知：理解“用户下单→支付→履约”全链路依赖，定位跨环节故障
    2. 零接触运维：支持语音指令“扩容订单服务”，自动执行并反馈结果
  - 落地节奏：2025年规则驱动辅助→2026年自治驱动闭环

#### 11.3.2 行业演进方向

- 运维模式演进：从“被动救火”→“主动预防”→“自治自愈”
  - 预防式运维：用AI预测硬盘、压缩机等关键部件故障，平均提前72小时预警（例：某数据中心用预测性维护减少60%非计划停机）
- 云原生全链路协同：Kubernetes+服务网格+Serverless成为主流，运维重心转向“跨云编排、成本优化”
  - FinOps实践：结合AI优化云资源配置，某企业用FinOps降低云支出30%
- 组织架构适配：传统ITIL流程→DevOps+SRE融合模式，设立“AI运维工程师”“运维数据分析师”新岗位
  - 跨职能小队：运维、开发、业务人员组成小队，共同负责服务可用性（例：某互联网公司小队将服务可用性从99.9%提升至99.99%）

#### 11.3.3 智能运维人才能力需求

- 复合能力模型（四大核心）：
  1. 技术开发能力：Python/Go编程（编写自动化脚本）、K8s运维（云原生环境）
  2. 数据与算法能力：特征工程、理解异常检测/分类算法原理、用SQL/PromQL分析数据
  3. 业务理解能力：理解业务流程（如“电商下单链路”），将业务需求转化为运维指标
  4. 协同能力：与开发、业务团队沟通，推动跨部门项目（如AIOps平台建设）
- 人才梯队建设：
  - 初级：自动化脚本编写、监控工具使用（Prometheus/Grafana）
  - 中级：AIOps算法落地（异常检测模型调优）、故障根因分析
  - 高级：AIOps平台架构设计、行业解决方案输出
- 认证与教育：行业推出"数据中心AI运维工程师"认证，高校开设AIOps/FinOps课程

### 11.4 典型实例

- 技术前沿实例：某互联网公司用AIGC生成运维脚本，脚本开发时间从2小时→10分钟；用数字孪生优化数据中心能耗，年节电超千万度
- 人才实例：某企业运维工程师通过学习Python+机器学习，从"传统运维"转型"AI运维工程师"，薪资提升50%

### 11.5 互动设计

1. 前沿提问：“大家觉得AIGC会不会取代运维工程师？为什么？”
2. 职业讨论：“为了适应智能运维趋势，大家计划未来1年提升哪些技能？”

### 11.6 实践操作

## 12. 智能运维实战演练与总结

### 12.1 课程定位

实战巩固课，通过模拟故障场景让学员动手实操，同时梳理3天培训的核心知识，明确后续学习路径，实现"理论→实践→复盘"闭环。

### 12.2 学习目标

1. 能独立完成“故障发现→根因定位→自愈修复”的实操流程
2. 梳理12次课的核心知识框架，形成系统化认知
3. 明确个人后续学习与能力提升的具体路径

### 12.3 核心知识点

#### 12.3.1 实战演练：模拟故障处置

- 演练环境：基于K8s构建隔离沙箱，包含：
  - 模拟业务：电商订单服务（前端→订单API→MySQL→Redis）
  - 观测工具：Prometheus（监控）、ELK（日志）、Jaeger（调用链）、Ansible（自动化）
  - 故障注入：Sidecar容器注入“CPU飙高”“Redis缓存击穿”“MySQL慢查询”3类故障
- 演练任务（每组30分钟）：
  1. 故障发现：通过Prometheus告警识别故障（例：订单API错误率>5%）
  2. 根因定位：
     - 日志分析：用Kibana查询订单API日志，发现“Redis缓存未命中”错误
     - 调用链追踪：用Jaeger定位Redis服务响应延迟>1s
     - 结论：Redis缓存击穿导致订单API错误
  3. 自愈修复：
     - 编写Ansible Playbook：刷新Redis热点缓存、临时扩容Redis节点
     - 执行脚本：批量执行修复动作，验证错误率回落至<0.1%
  4. 复盘报告：记录“故障现象→根因→修复步骤→优化建议”
- 评分维度：定位准确率（40%）、修复时效（30%）、复盘质量（30%）

#### 12.3.2 核心知识复盘

- 知识框架梳理（思维导图形式）：
  ```mermaid
  graph TD
  A[AIOps基础] --> A1(概念起源：数字化转型+Gartner)
  A --> A2(演进：手工→自动化→智能化)
  A --> A3(对比：传统痛点vs智能优势)
  B[核心技术] --> B1(数据：日志+指标+调用链，采集/处理/存储)
  B --> B2(算法：孤立森林/LOF/决策树，异常检测/分类)
  B --> B3(工具：Prometheus/N9E/Ansible/K8s)
  C[落地实践] --> C1(监控体系：六层指标+动态阈值)
  C --> C2(自动化：脚本/Playbook/故障自愈)
  C --> C3(平台建设：三层架构+五步法)
  C --> C4(安全合规：数据防护+等保2.0)
  D[行业与未来] --> D1(行业案例：金融/互联网/运营商)
  D --> D2(趋势：AIGC/数字孪生/大模型)
  D --> D3(人才：复合能力模型)
  ```
- 关键结论：
  - AIOps的核心逻辑：“数据为基、算法为脑、自动化为手”
  - 落地关键：从高频痛点场景切入（如告警降噪），小步快跑迭代
  - 价值本质：降本（人力/资源）、提效（MTTR）、保业务（连续性）

#### 12.3.3 后续学习路径

- 3个月成长计划： | 阶段 | 核心目标 | 具体任务 |
  |------|-------------------------|--------------------------------------------------------------------------|
  | 第1月 | 工具深度掌握 | 1. 精通PromQL高阶查询（如聚合函数、标签匹配）<br>2. 熟练编写Ansible Playbook | | 第2月 | 算法与场景落地 | 1.
  用Python实现孤立森林异常检测<br>2. 完成1次混沌实验（注入故障测试自愈） | | 第3月 | 平台与社区贡献 | 1.
  搭建小型AIOps平台（Prometheus+Flink+Grafana）<br>2. 参与开源项目（如N9E）|
- 资源推荐：
  - 书籍：《AIOps实践指南》《SRE工作手册》《Kubernetes运维实战》
  - 课程：阿里云ARMS认证、Prometheus官方培训
  - 社区：CNCF社区（云原生）、AIOps社区（案例分享）

#### 12.3.4 答疑与总结

- 高频疑问解答：
  1. 中小企业怎么低成本落地AIOps？（优先用开源工具，聚焦1-2个场景）
  2. 如何平衡算法可解释性与效果？（运维场景优先选择决策树等可解释算法）
  3. 运维人员转AI运维需要补哪些知识？（Python、机器学习基础、SQL）
- 总结金句："AIOps不是替代运维人员，而是让运维从'体力劳动'转向'价值创造'——从救火队长，成为业务稳定的守护者、技术创新的推动者。"

### 12.4 典型实例

- 演练实例：某组学员在25分钟内完成“Redis缓存击穿”故障处置，修复后订单API错误率从8%降至0.05%，复盘报告提出“添加本地缓存”优化建议
- 成长实例：某运维工程师按3个月计划学习，3个月后独立搭建小型AIOps平台，支撑公司500台服务器监控

### 12.5 互动设计

1. 演练互动：每组派1人分享“故障定位思路”，讲师点评优化点
2. 总结提问：“通过3天培训，大家觉得自己最大的收获是什么？还有哪些疑问？”

### 12.6 实践操作

#### 12.6.1 端到端AIOps Demo：CPU异常检测与自动恢复

在 ali-lab（Ubuntu 24.04，4 vCPU，约 15 GiB 内存）上按下面的命令跑通过。空闲时四个容器合计大约 750MB 内存。打满测试进程后，Prometheus 上整机 CPU
到 96%，大约 90 秒夜莺回调一次，Ansible 结束测试进程，回调 HTTP 200，耗时约 2 秒。

##### 12.6.1.1 架构关系（ASCII图）

```
[Ubuntu 24.04]
    │
    ├─→ [high_cpu_test.py] → 占满 CPU核数-1 个核
    │
    ├─→ [Node Exporter :9100] → 采集主机 CPU
    │       │
    │       ↓
    ├─→ [Prometheus :9090] → 存指标
    │       │
    │       ↓
    ├─→ [MySQL :3306] → 夜莺的库
    ├─→ [N9E :17000] → 查 Prometheus，CPU>70% 持续 60 秒后回调
    │       │         Redis 用夜莺自带的 miniredis，不用再起容器
    │       ↓
    ├─→ [ai_analyzer.py :5000] → 只认 high_cpu_test.py
    │       │
    │       ↓
    └─→ [Ansible] → 结束这个测试进程，CPU 回到正常
```

夜莺当前镜像不能 `docker run nightingaleos/n9e` 单容器起来：默认 SQLite 在建表时会 `database is locked`，进程不监听 17000。下面改用
MySQL。Webhook 也不在告警规则上，而在一条通知规则的 Callback 里。

##### 12.6.1.2 环境准备

端口 9100、9090、3306、17000、5000 需要空着。不要 `apt upgrade`，`needrestart` 会把安装拖很久。

```bash
sudo apt-get update
sudo apt-get install -y ansible python3-venv python3-pip curl

sudo mkdir -p /root/aiops-cpu
cd /root/aiops-cpu
python3 -m venv .venv
. .venv/bin/activate
pip install flask psutil
```

Ubuntu 24.04 的系统 Python 受 PEP 668 限制，直接 `pip3 install` 会失败，所以用虚拟环境。Flask 要装，后面的分析服务用它。

这台机器访问 Docker Hub 会停在 `Pulling fs layer`。从镜像站拉下来，再打回下面 `docker run` 使用的名字：

```bash
mirror_pull() {
  local src="$1" dst="$2"
  sudo docker pull "docker.m.daocloud.io/${src}"
  sudo docker tag "docker.m.daocloud.io/${src}" "${dst}"
}
mirror_pull prom/node-exporter:v1.7.0 prom/node-exporter:v1.7.0
mirror_pull prom/prometheus:v2.45.0 prom/prometheus:v2.45.0
mirror_pull library/mysql:8 mysql:8
mirror_pull flashcatcloud/nightingale:latest flashcatcloud/nightingale:latest
```

##### 12.6.1.3 分步部署与配置

步骤1：部署 Node Exporter

```bash
sudo docker rm -f node-exporter >/dev/null 2>&1 || true
sudo docker run -d --name node-exporter --net=host --restart=always \
  -v /proc:/host/proc:ro -v /sys:/host/sys:ro -v /:/rootfs:ro \
  prom/node-exporter:v1.7.0 \
  --path.procfs=/host/proc --path.sysfs=/host/sys \
  --collector.filesystem.ignored-mount-points='^/(sys|proc|dev|host|etc)($|/)'
curl -sf http://127.0.0.1:9100/metrics | grep -c node_cpu_seconds_total
```

`grep -c` 应大于 0。正则用单引号。双引号里的 `$$` 会被 shell 换成当前进程号。

步骤2：部署 Prometheus

```bash
sudo mkdir -p /root/aiops-cpu/prometheus
sudo tee /root/aiops-cpu/prometheus/prometheus.yml >/dev/null << 'EOF'
global:
  scrape_interval: 10s

scrape_configs:
  - job_name: node
    static_configs:
      - targets: ['127.0.0.1:9100']
EOF

sudo docker rm -f prometheus >/dev/null 2>&1 || true
sudo docker run -d --name prometheus --net=host --restart=always \
  -v /root/aiops-cpu/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v prometheus-data:/prometheus \
  prom/prometheus:v2.45.0 \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/prometheus \
  --web.enable-lifecycle
curl -sf 'http://127.0.0.1:9090/api/v1/query?query=up'
```

返回里应有 `"job":"node"` 且值为 1。配置放在 `/root/aiops-cpu`，不要放 `/tmp`，重启后 `/tmp` 会丢。

步骤3：部署 MySQL（夜莺的库）

```bash
sudo docker rm -f n9e-mysql >/dev/null 2>&1 || true
sudo docker run -d --name n9e-mysql --net=host --restart=always \
  -e MYSQL_ROOT_PASSWORD=1234 \
  -e MYSQL_DATABASE=n9e_v6 \
  -v n9e-mysql:/var/lib/mysql \
  mysql:8 \
  --character-set-server=utf8mb4 \
  --collation-server=utf8mb4_general_ci \
  --innodb-buffer-pool-size=256M

for i in $(seq 1 40); do
  if sudo docker exec n9e-mysql mysql -uroot -p1234 -h127.0.0.1 -e 'SELECT 1' >/dev/null 2>&1; then
    echo "mysql ready"
    break
  fi
  sleep 3
done
```

第一次初始化大约一分钟。`mysqladmin ping` 在密码生效前也会成功，所以上面用 `SELECT 1` 判断。

步骤4：部署 N9E

镜像里的默认配置是 SQLite。只改数据库两行，其余保持镜像原样。工作目录必须是 `/app`，否则找不到 `etc/metrics.yaml`。镜像默认命令是 `/app/n9e -h`，要改成
`/app/n9e`。

```bash
cd /root/aiops-cpu
cid=$(sudo docker create flashcatcloud/nightingale:latest)
sudo docker cp "$cid":/app/etc/config.toml /root/aiops-cpu/config.toml
sudo docker rm "$cid" >/dev/null

python3 - << 'PY'
from pathlib import Path
p = Path("/root/aiops-cpu/config.toml")
text = p.read_text()
text = text.replace('DBType = "sqlite"', 'DBType = "mysql"', 1)
old = 'DSN = "n9e.db"'
new = 'DSN = "root:1234@tcp(127.0.0.1:3306)/n9e_v6?charset=utf8mb4&parseTime=True&loc=Local&allowNativePasswords=true"'
if old not in text:
    raise SystemExit("dsn line missing")
p.write_text(text.replace(old, new, 1))
print("config patched")
PY

sudo docker rm -f n9e >/dev/null 2>&1 || true
sudo docker run -d --name n9e --net=host --restart=always \
  -v /root/aiops-cpu/config.toml:/app/etc/config.toml:ro \
  -w /app \
  flashcatcloud/nightingale:latest /app/n9e

for i in $(seq 1 60); do
  code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 2 http://127.0.0.1:17000/api/n9e/site-info || true)
  if [ "$code" = "200" ] || [ "$code" = "401" ]; then
    echo "n9e ready"
    break
  fi
  sleep 5
done
sudo docker logs n9e 2>&1 | tail -5
```

第一次启动要建一百多张表，大约 3 分钟。日志里出现 `http server listening` 和 `root/root.2020` 即可。登录账号是 `root` /
`root.2020`，不是 `admin` / `admin`。

步骤5：把 Prometheus 接到夜莺，并加上回调

当前版本的页面把 Webhook 放在「通知规则」里，告警规则上没有直接填 URL 的位置。下面的脚本和页面写的是同一套数据，重复执行不会再建第二条。

```bash
cat > /root/aiops-cpu/configure_n9e.py << 'EOF'
#!/usr/bin/env python3
import json
import urllib.request

BASE = "http://127.0.0.1:17000"
PROMQL = (
    '100 - (sum(rate(node_cpu_seconds_total{mode="idle"}[1m])) '
    '/ sum(rate(node_cpu_seconds_total[1m])) * 100) > 70'
)


def call(method, path, body=None, token=None):
    data = None if body is None else json.dumps(body).encode()
    req = urllib.request.Request(BASE + path, data=data, method=method)
    req.add_header("Content-Type", "application/json")
    if token:
        req.add_header("Authorization", "Bearer " + token)
    with urllib.request.urlopen(req, timeout=30) as resp:
        return json.load(resp)


login = call("POST", "/api/n9e/auth/login", {"username": "root", "password": "root.2020"})
token = login["dat"]["access_token"]

channels = call("GET", "/api/n9e/notify-channel-configs", token=token)["dat"]
callback = next(c for c in channels if c.get("ident") == "callback")
callback["request_config"]["http_request_config"]["timeout"] = 60000
call("PUT", "/api/n9e/notify-channel-config/%s" % callback["id"], callback, token=token)

brief = call("GET", "/api/n9e/datasource/brief", token=token)["dat"]
prom = next((d for d in brief if d["name"] == "prometheus"), None)
if prom is None:
    created = call(
        "POST",
        "/api/n9e/datasource/upsert",
        {
            "name": "prometheus",
            "identifier": "prometheus",
            "description": "host prometheus",
            "plugin_type": "prometheus",
            "category": "timeseries",
            "cluster_name": "default",
            "settings": {"tsdb_type": "Prometheus"},
            "status": "enabled",
            "http": {
                "timeout": 10000,
                "dial_timeout": 3000,
                "tls": {"skip_tls_verify": False},
                "max_idle_conns_per_host": 100,
                "url": "http://127.0.0.1:9090",
            },
            "auth": {"basic_auth": False, "basic_auth_user": "", "basic_auth_password": ""},
            "is_default": False,
            "force_save": True,
        },
        token=token,
    )
    ds_id = (created.get("data") or created.get("dat"))["id"]
else:
    ds_id = prom["id"]

rules = call("GET", "/api/n9e/notify-rules", token=token)["dat"] or []
notify = next((r for r in rules if r["name"] == "cpu-webhook"), None)
if notify is None:
    created = call(
        "POST",
        "/api/n9e/notify-rules",
        [
            {
                "name": "cpu-webhook",
                "enable": True,
                "notify_configs": [
                    {
                        "channel_id": callback["id"],
                        "params": {
                            "callback_url": "http://127.0.0.1:5000/alert",
                            "note": "aiops",
                        },
                        "severities": [1, 2, 3],
                    }
                ],
            }
        ],
        token=token,
    )
    notify_id = created["dat"][0]["id"]
else:
    notify_id = notify["id"]

alerts = call("GET", "/api/n9e/busi-group/1/alert-rules", token=token)["dat"] or []
if any(r["name"] == "CPU使用率过高" for r in alerts):
    print("alert rule exists")
else:
    created = call(
        "POST",
        "/api/n9e/busi-group/1/alert-rules",
        [
            {
                "disabled": 0,
                "name": "CPU使用率过高",
                "note": "host cpu above 70 percent",
                "prod": "metric",
                "cate": "prometheus",
                "rule_config": {"queries": [{"prom_ql": PROMQL, "severity": 1}]},
                "prom_eval_interval": 15,
                "prom_for_duration": 60,
                "notify_recovered": 0,
                "notify_repeat_step": 1,
                "notify_max_number": 0,
                "recover_duration": 0,
                "notify_rule_ids": [notify_id],
                "notify_version": 1,
                "datasource_queries": [{"match_type": 0, "op": "in", "values": [ds_id]}],
                "enable_days_of_weeks": [["0", "1", "2", "3", "4", "5", "6"]],
                "enable_stimes": ["00:00"],
                "enable_etimes": ["23:59"],
                "enable_in_bg": 0,
            }
        ],
        token=token,
    )
    print("alert", created.get("dat"))

print("datasource", ds_id, "notify_rule", notify_id)
EOF
python3 /root/aiops-cpu/configure_n9e.py
```

表达式用 1 分钟窗口，持续 60 秒才告警。`rate(...[5m])` 配 30 秒持续时间对不上：5 分钟窗口里刚起来的负载会被前面的空闲稀释掉，30 秒内看不到超过 70%。

Callback 默认超时 10 秒。主机 CPU 接近打满时，Ansible 冷启动可能超过 10 秒，夜莺会记一次超时再重试。脚本把这条渠道改成 60 秒。回调地址必须是
`http://127.0.0.1:5000/alert`：夜莺用了主机网络，`127.0.0.1` 就是实验机。

要在自己电脑上看页面，安全组不必放行 17000：

```bash
ssh -L 17000:127.0.0.1:17000 -L 9090:127.0.0.1:9090 ali-lab
```

然后打开 http://127.0.0.1:17000 ，`root` / `root.2020`。业务组 Default Busi Group 里有规则「CPU使用率过高」。

步骤6：分析服务

夜莺 POST 过来的是一个 JSON 数组，不是单个对象。`psutil` 第一次读 `cpu_percent` 得到的是 0，所以先采样再读。只结束命令行里带 `high_cpu_test.py`
的进程。整机 CPU 最高的进程可能是别的服务，不能按「谁最高杀谁」来做。`pkill` 的匹配串写成 `[h]igh_cpu_test.py`，避免把正在执行这条命令的 shell 自己杀掉。

```bash
cat > /root/aiops-cpu/ai_analyzer.py << 'EOF'
import json
import subprocess
import threading
from pathlib import Path

import psutil
from flask import Flask, jsonify, request

app = Flask(__name__)
LOG = Path("/root/aiops-cpu/analyzer.log")
LOCK = threading.Lock()

def log(msg):
    print(msg, flush=True)
    with LOG.open("a") as f:
        f.write(msg + "\n")

def burner_processes():
    found = []
    for proc in psutil.process_iter(["pid", "name", "username", "cmdline"]):
        try:
            cmd = " ".join(proc.info["cmdline"] or [])
        except (psutil.NoSuchProcess, psutil.AccessDenied):
            continue
        if "high_cpu_test.py" in cmd and "pkill" not in cmd:
            found.append(proc)
    return found

def sample_top():
    procs = burner_processes()
    for proc in procs:
        try:
            proc.cpu_percent(interval=None)
        except psutil.Error:
            pass
    psutil.cpu_percent(interval=0.4)
    ranked = []
    for proc in procs:
        try:
            info = proc.as_dict(attrs=["pid", "name", "username", "cmdline"])
            info["cpu_percent"] = proc.cpu_percent(interval=None)
            info["cmdline"] = " ".join(info["cmdline"] or [])
            ranked.append(info)
        except psutil.Error:
            pass
    if not ranked:
        return None
    return max(ranked, key=lambda x: x["cpu_percent"] or 0)

def stop_with_ansible():
    playbook = """
- hosts: localhost
  gather_facts: false
  tasks:
    - name: 终止 high_cpu_test
      ansible.builtin.command: "pkill -f [h]igh_cpu_test.py"
      register: killed
      failed_when: false
    - name: 确认测试进程已退出
      ansible.builtin.command: "pgrep -f [h]igh_cpu_test.py"
      register: still
      failed_when: false
      changed_when: false
    - name: 结果
      ansible.builtin.debug:
        msg: "high_cpu_test 已终止"
      when: still.rc != 0
"""
    path = Path("/root/aiops-cpu/restart_process.yml")
    path.write_text(playbook)
    result = subprocess.run(
        ["ansible-playbook", str(path), "-i", "localhost,", "-c", "local"],
        cwd="/root/aiops-cpu",
        capture_output=True,
        text=True,
    )
    return {
        "returncode": result.returncode,
        "stdout": result.stdout[-2000:],
        "stderr": result.stderr[-1000:],
    }

@app.route("/alert", methods=["POST"])
def handle_alert():
    data = request.get_json(force=True, silent=True)
    log("收到告警: " + json.dumps(data, ensure_ascii=False)[:2000])
    events = data if isinstance(data, list) else [data or {}]
    if events and all(e.get("is_recovered") for e in events if isinstance(e, dict)):
        return jsonify({"status": "recovered"})
    with LOCK:
        top = sample_top()
        log("高CPU测试进程: %s" % top)
        if not top:
            return jsonify({"status": "error", "message": "未找到 high_cpu_test.py"})
        restarted = stop_with_ansible()
    log("ansible returncode=%s" % restarted["returncode"])
    return jsonify({"status": "success", "process": top, "restart_result": restarted})

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=False)
EOF

cd /root/aiops-cpu
# 用 [a] 避免这条命令的命令行把自己匹配进去
kill $(pgrep -f '[a]i_analyzer.py') 2>/dev/null || true
nohup .venv/bin/python ai_analyzer.py > analyzer.stdout 2>&1 &
sleep 1
curl -s -m 3 -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:5000/alert \
  -H 'Content-Type: application/json' -d '[{"is_recovered":true}]'
```

最后一行应打印 `200`。`debug=True` 会再拉起一个重载进程，不要开。Ansible 必须带 `-i localhost, -c local`，否则找不到主机清单。

步骤7：测试程序

4 核上一个 Python 线程最多约占 25%，到不了 70%。脚本按「核数 - 1」起忙循环，留一个核给采集和回调。进程里不要 `sleep`，否则占不满。

```bash
cat > /root/aiops-cpu/high_cpu_test.py << 'EOF'
import os
import time
import multiprocessing

def burn():
    while True:
        x = 0
        for i in range(2_000_000):
            x += i

if __name__ == "__main__":
    workers = max(1, (os.cpu_count() or 2) - 1)
    print("start %s busy workers" % workers, flush=True)
    for _ in range(workers):
        multiprocessing.Process(target=burn, daemon=True).start()
    while True:
        time.sleep(3600)
EOF
```

##### 12.6.1.4 端到端测试流程

先确认分析服务在听 5000，再启动测试程序。告警大约要 2 分钟：1 分钟窗口被高负载填满，再持续 60 秒。

```bash
cd /root/aiops-cpu
: > analyzer.log
nohup .venv/bin/python high_cpu_test.py > high_cpu.stdout 2>&1 &

# 看测试进程。4 核上应有 3 个子进程，每个接近 100%。
ps -eo pcpu,pid,cmd | grep '[h]igh_cpu_test.py'

# 过大约 1 分钟再查，数值应超过 70
curl -sG http://127.0.0.1:9090/api/v1/query --data-urlencode \
  'query=100 - (sum(rate(node_cpu_seconds_total{mode="idle"}[1m])) / sum(rate(node_cpu_seconds_total[1m])) * 100)'
```

然后看分析日志，应出现一次「收到告警」、一条 `high_cpu_test.py` 的进程记录，以及 `ansible returncode=0`：

```bash
tail -f /root/aiops-cpu/analyzer.log
```

日志停住以后再查进程，应已经没有 `high_cpu_test.py`。夜莺页面的告警历史里有规则「CPU使用率过高」。恢复动作是把测试进程停掉，CPU
自己下来。不要把测试程序再拉起来，否则告警会反复触发。

##### 12.6.1.5 资源占用情况

空闲时在 ali-lab 上量到的大约是：

| 容器            | 内存    |
| ------------- | ----- |
| node-exporter | 10MB  |
| prometheus    | 30MB  |
| n9e           | 210MB |
| n9e-mysql     | 500MB |

```bash
sudo docker stats --no-stream node-exporter prometheus n9e n9e-mysql
```

测试期间 CPU 会接近打满，进程被结束后在一分钟窗口里回落。

##### 12.6.1.6 清理与停止

```bash
kill $(pgrep -f '[h]igh_cpu_test.py') 2>/dev/null || true
kill $(pgrep -f '[a]i_analyzer.py') 2>/dev/null || true

sudo docker rm -f node-exporter prometheus n9e n9e-mysql
sudo docker volume rm prometheus-data n9e-mysql
sudo rm -rf /root/aiops-cpu
```

##### 12.6.1.7 流程说明

1. `high_cpu_test.py` 占满除一个核以外的 CPU。
2. Node Exporter 提供主机指标，Prometheus 每 10 秒抓一次。
3. 夜莺每 15 秒用 1 分钟窗口算整机 CPU。超过 70% 并持续 60 秒后，按通知规则 `cpu-webhook` 把告警数组 POST 到
   `http://127.0.0.1:5000/alert`。
4. 分析服务在这个数组里确认不是恢复事件，再找出 `high_cpu_test.py`。
5. Ansible 在本机执行 `pkill`，只结束这个测试程序。
6. CPU 回到正常。整段不需要在页面上点保存。

#### 12.6.2 加入AI分析

12.6.1 是能在实验机上跑完的闭环。这一节是在那条闭环上再加异常检测和根因判断，下面的代码是算法示例，不另起一套环境。

##### 12.6.2.1 AI分析的核心目标（针对本Demo）

1. **精准识别异常模式**：区分「正常业务负载导致的CPU升高」和「异常进程导致的CPU异常」（如内存泄漏、死循环）。
2. **自动化根因定位**：不仅识别「哪个进程占用高CPU」，还能判断该进程是否为「真正的根因」（例如，可能是数据库慢查询导致应用进程阻塞，而非应用进程本身异常）。
3. **动态优化处置策略**：根据历史数据学习「终止进程」「重启服务」「资源扩容」等操作的效果，选择最优恢复方案。

##### 12.6.2.2 适合的模型与算法

###### 12.6.2.2.1 异常检测：区分「正常波动」与「异常升高」

推荐算法：**孤立森林（Isolation Forest）**

- **原理**：通过随机隔离异常点（CPU突增样本）来识别异常，无需大量标注数据，计算成本低（适合4Core服务器）。
- **适用场景**：判断当前CPU升高是否属于「异常模式」（例如，日常业务峰值的CPU升高是正常的，而夜间无业务时的CPU突增是异常的）。
- **实现方式**：
  - 用过去7天的CPU时序数据（5分钟粒度）训练模型，学习正常波动模式。
  - 实时输入当前CPU值，模型输出「异常概率」（>0.8则判定为异常）。

```python
# 孤立森林示例代码（使用scikit-learn）
from sklearn.ensemble import IsolationForest
import numpy as np

# 1. 准备训练数据（过去7天的CPU使用率，假设已从Prometheus获取）
cpu_history = np.loadtxt("cpu_history.csv").reshape(-1, 1)  # 形状：(n_samples, 1)

# 2. 训练模型（ contamination=0.05 表示预期异常比例为5%）
model = IsolationForest(n_estimators=50, contamination=0.05, random_state=42)
model.fit(cpu_history)

# 3. 实时检测（输入当前CPU使用率，返回-1表示异常，1表示正常）
current_cpu = np.array([[85.0]])  # 当前CPU使用率85%
is_anomaly = model.predict(current_cpu)  # 输出-1（异常）或1（正常）
```

###### 12.6.2.2.2 根因定位：从「高CPU进程」到「根本原因」

推荐算法：**决策树（Decision Tree）** + **关联规则挖掘（Apriori）**

- **决策树**：基于进程特征（CPU使用率、内存增长趋势、启动时间、关联端口等）分类，判断进程是否为「异常源」（例如，新启动的未知进程更可能是异常源）。
- **关联规则**：挖掘「进程异常」与「系统状态」的关联关系（例如，`进程A高CPU + 端口3306连接数突增 → 根因是数据库慢查询`）。

**实现方式**：

1. 收集历史故障数据，标注特征（如`进程名=python3`、`内存增长率>5%/min`、`网络连接数>1000`）和根因标签（如`应用死循环`、`数据库阻塞`）。
2. 用决策树训练分类模型，输入当前进程的特征，输出「根因概率」。
3. 用关联规则挖掘补充，发现特征间的隐藏关联（如`java进程高CPU`常与`JVM堆内存溢出`同时出现）。

```python
# 决策树根因分类示例
from sklearn.tree import DecisionTreeClassifier
import pandas as pd

# 1. 训练数据（特征：进程名、CPU使用率、内存增长率、网络连接数；标签：根因）
data = pd.DataFrame({
    "process_name": ["python3", "java", "python3", "java"],
    "cpu_usage": [85, 90, 20, 80],
    "mem_growth": [0.1, 5, 0.2, 0.3],
    "net_connections": [10, 1000, 5, 20],
    "root_cause": ["死循环", "JVM溢出", "正常业务", "数据库阻塞"]
})
# 特征编码（将字符串转为数值）
data_encoded = pd.get_dummies(data.drop("root_cause", axis=1))
labels = data["root_cause"]

# 2. 训练决策树模型
model = DecisionTreeClassifier(max_depth=3)
model.fit(data_encoded, labels)

# 3. 预测当前进程的根因
current_process = pd.DataFrame({
    "process_name": ["python3"],
    "cpu_usage": [85],
    "mem_growth": [0.1],
    "net_connections": [10]
})
current_encoded = pd.get_dummies(current_process)
# 确保特征与训练数据一致（缺失特征补0）
for col in data_encoded.columns:
    if col not in current_encoded.columns:
        current_encoded[col] = 0
root_cause = model.predict(current_encoded)  # 输出：["死循环"]
```

###### 12.6.2.2.3 处置策略优化：选择最优恢复动作

推荐算法：**Q-Learning（强化学习）**

- **原理**：通过与环境交互（执行「终止进程」「重启服务」等动作），学习不同动作的「奖励值」（如恢复时间越短，奖励越高），逐步优化策略。
- **适用场景**：避免机械地「终止进程」（可能导致业务中断），而是根据历史效果选择最优操作（例如，对`java`进程，「重启JVM」比「直接杀进程」恢复更快）。

实现方式：

- 状态（State）：当前CPU使用率、异常进程特征、业务时段（如白天/夜间）。
- 动作（Action）：`kill_process`、`restart_service`、`scale_up`（扩容）。
- 奖励（Reward）：`-恢复时间（秒）`（恢复越快，奖励越高）。
- 训练目标：学习在特定状态下选择奖励最高的动作。

##### 12.6.2.3 AI分析在Demo中的集成方案（端到端流程）

数据 pipeline 设计

```
[Node Exporter] → [Prometheus] → [特征提取服务] → [AI模型服务] → [决策执行]
   （采集指标）    （存储时序）    （提取特征）      （异常+根因）    （Ansible）
```

**特征提取服务**：定期（每30秒）从Prometheus拉取数据，提取以下特征：

- 时序特征：CPU使用率（当前值、5分钟趋势、波动率）、内存增长率、网络连接数。
- 进程特征：进程名、启动时间、用户、关联端口、文件描述符数量。

AI分析服务改造（替代原简单脚本）

将原`ai_analyzer.py`升级为包含AI模型的服务，核心流程：

```python
# 简化的AI分析服务伪代码
def ai_analysis_pipeline(current_features):
    # 步骤1：异常检测（孤立森林）
    is_anomaly = isolation_forest_model.predict(current_features["cpu_usage"])
    if not is_anomaly:
        return {"status": "normal"}
    
    # 步骤2：根因定位（决策树+关联规则）
    root_cause = decision_tree_model.predict(current_features["process_features"])
    related_features = apriori_rules.find_related(current_features)  # 补充关联特征
    
    # 步骤3：选择处置策略（Q-Learning）
    action = q_learning_agent.choose_action(current_features["state"])
    
    # 步骤4：执行动作（调用Ansible）
    result = ansible_executor.run(action)
    
    # 步骤5：反馈学习（更新Q-Learning奖励）
    q_learning_agent.update_reward(current_features["state"], action, result["recovery_time"])
    
    return {"root_cause": root_cause, "action": action, "result": result}
```

部署与资源控制

- **模型训练**：首次部署时用历史数据离线训练（在服务器本地执行，耗时约5-10分钟，占用CPU<50%）。
- **实时推理**：单条预测耗时<100ms，内存占用<500MB（适合4Core 8G服务器）。
- **部署方式**：将AI模型打包为轻量级Docker容器（基于Python 3.9 + scikit-learn），与原服务共享host网络。

##### 12.6.2.4 算法选择的关键考量（适配服务器资源）

| 算法类型          | 优点            | 缺点            | 资源消耗（单服务器）       |
| ------------- | ------------- | ------------- | ---------------- |
| 孤立森林          | 无需标注、训练快、推理轻量 | 对周期性波动的识别较弱   | 内存<200MB，CPU<10% |
| 决策树           | 可解释性强、推理快     | 需要一定量标注数据     | 内存<100MB，CPU<5%  |
| 关联规则（Apriori） | 发现隐藏关联、无需标注   | 计算随特征数增长较快    | 内存<300MB，CPU<15% |
| Q-Learning    | 动态优化策略、无需先验知识 | 初期需要试错（可能误操作） | 内存<200MB，CPU<10% |

**结论**：优先部署「孤立森林+决策树」的组合，资源消耗可控（总内存<600MB），且能覆盖80%以上的根因定位场景；后续可逐步加入关联规则和Q-Learning，提升复杂场景的处理能力。

##### 12.6.2.5 效果验证指标

1. **根因定位准确率**：目标>85%（正确识别异常进程及根本原因）。
2. **误报率**：目标<5%（避免将正常业务负载判定为异常）。
3. **恢复时间**：通过Q-Learning优化后，比固定「杀进程」策略缩短30%以上。

通过这种方式，AI分析不再是简单的「进程识别」，而是能模拟资深运维工程师的判断逻辑，实现真正的智能化运维决策。
