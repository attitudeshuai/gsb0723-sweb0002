# 分布式物联网设备管理与数据采集平台 (IoT Device Management & Telemetry Platform)

> 基于 Java Spring Boot + MySQL + Vue 3 的企业级物联网设备全生命周期管理与实时数据采集分析平台。支持百万级设备接入、多协议适配（MQTT/CoAP/HTTP/Modbus）、时序数据存储与分析、智能告警引擎、设备影子同步、固件 OTA 升级、边缘计算协同。

---

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 技术栈](#2-技术栈)
- [3. 系统架构](#3-系统架构)
- [4. 数据库设计](#4-数据库设计)
- [5. 核心功能模块](#5-核心功能模块)
- [6. API 接口规范](#6-api-接口规范)
- [7. 前端架构](#7-前端架构)
- [8. 协议适配与数据流](#8-协议适配与数据流)
- [9. 安全设计](#9-安全设计)
- [10. 部署架构](#10-部署架构)
- [11. 开发路线图](#11-开发路线图)

---

## 1. 项目概述

### 1.1 项目背景

随着 IoT 设备数量爆炸式增长（预计 2025 年全球 IoT 设备超 300 亿台），企业面临设备接入协议多样、数据异构化严重、运维成本高、安全风险大等挑战。本平台定位为**通用的、可水平扩展的**物联网设备管理与数据平台，屏蔽底层协议差异，提供统一的设备管理、数据采集、指令下发、告警联动能力。

### 1.2 核心能力

- **设备全生命周期管理**：注册 → 激活 → 在线 → 离线 → 故障 → 报废
- **多协议适配**：MQTT 3.1.1/5.0、CoAP、HTTP(S)、Modbus TCP/RTU、OPC-UA、BLE
- **实时数据采集**：支持百万级 QPS 的时序数据写入
- **规则引擎**：类 SQL 的流式数据处理规则，支持 50+ 内置聚合函数
- **智能告警**：多级告警（提示/一般/严重/紧急）、告警收敛、告警升级
- **设备影子**：设备离线时缓存期望状态，上线后自动同步
- **固件 OTA**：差分升级、灰度发布、回滚、断点续传
- **边缘计算协同**：与边缘网关（KubeEdge/EdgeX）的数据协同
- **数字孪生**：3D 可视化设备模型与实时状态映射

### 1.3 系统角色

| 角色 | 职责 |
|------|------|
| 超级管理员 | 平台全局配置、租户管理、系统监控 |
| 租户管理员 | 本租户内设备管理、规则配置、告警策略 |
| 设备运维工程师 | 设备注册、固件升级、故障排查 |
| 数据分析师 | 配置数据看板、编写分析规则、导出报表 |
| 应用开发者 | 通过 API/SDK 接入平台数据 |
| 只读用户 | 查看设备状态与数据看板 |

---

## 2. 技术栈

### 2.1 后端

| 技术 | 版本 | 用途 |
|------|------|------|
| Java | 17 LTS | 开发语言 |
| Spring Boot | 3.2.x | 应用框架 |
| Spring Cloud Gateway | 4.x | API 网关 |
| Spring Security + OAuth2 | 6.x | 认证授权 |
| Spring WebFlux | 3.2.x | 高并发非阻塞 HTTP |
| MyBatis Plus | 3.5.x | ORM（设备/租户/用户管理） |
| MySQL | 8.0 | 关系型数据（设备元数据、租户、用户） |
| TDengine | 3.x | 时序数据库（设备遥测数据） |
| Redis | 7.x | 缓存、设备影子暂存、分布式锁 |
| Kafka | 3.6.x | 数据总线（设备数据上行/指令下行） |
| EMQX | 5.x | MQTT Broker（百万级连接） |
| Netty | 4.1.x | 自定义 TCP/UDP 协议适配 |
| Quartz | 2.4.x | 定时任务 |
| MinIO | latest | 文件存储（固件包、日志归档） |
| Nacos | 2.3.x | 服务注册发现、配置中心 |
| Sentinel | 1.8.x | 流量控制、熔断降级 |
| SkyWalking | 9.x | 分布式链路追踪 |
| Prometheus + Grafana | - | 系统监控 |
| Drools | 8.x | 规则引擎 |
| MapStruct | 1.5.x | 对象映射 |
| EasyExcel | 3.3.x | Excel 导入导出 |
| Netty | 4.1.x | 自定义协议适配服务 |

### 2.2 前端

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 3.4.x | 前端框架 |
| TypeScript | 5.x | 类型安全 |
| Vite | 5.x | 构建工具 |
| Pinia | 2.x | 状态管理 |
| Vue Router | 4.x | 路由管理 |
| Element Plus | 2.6.x | UI 组件库 |
| ECharts | 5.x | 数据可视化 |
| Three.js | r168 | 3D 数字孪生可视 |
| Axios | 1.6.x | HTTP 客户端 |
| MQTT.js | 5.x | 前端 MQTT 直连 |
| Data-UI | 3.x | 时序数据图表组件 |
| Monaco Editor | - | 规则 SQL 编辑器 |
| dayjs | 1.11.x | 日期处理 |
| crypto-js | 4.x | 前端加密 |

---

## 3. 系统架构

### 3.1 整体架构

```
                        ┌────────────────────────┐
                        │    Nginx (HTTPS/WAF)    │
                        └───────────┬────────────┘
                                    │
                        ┌───────────▼────────────┐
                        │   Spring Cloud Gateway  │
                        │  (路由/限流/鉴权/日志)   │
                        └───┬──────┬──────┬──────┘
                            │      │      │
        ┌───────────────────┼──────┼──────┼───────────────────┐
        │                   │      │      │                   │
   ┌────▼─────┐      ┌──────▼──┐ ┌─▼──────▼─┐      ┌─────────▼──┐
   │  Auth    │      │ Device  │ │Telemetry │      │ Rule       │
   │ Service  │      │ Service │ │ Service  │      │ Engine     │
   │ 认证授权 │      │ 设备管理│ │ 遥测数据 │      │ 规则引擎   │
   └──────────┘      └────┬────┘ └────┬─────┘      └─────┬──────┘
                          │           │                   │
   ┌──────────┐      ┌────▼────┐ ┌───▼──────┐      ┌─────▼──────┐
   │Notify    │      │ Firmware│ │Protocol  │      │ Shadow     │
   │Service   │      │ Service │ │Adapter   │      │ Service    │
   │消息通知  │      │ 固件OTA │ │协议适配  │      │ 设备影子   │
   └──────────┘      └─────────┘ └────┬─────┘      └────────────┘
                                      │
                          ┌───────────▼─────────────────────┐
                          │        Message Bus (Kafka)       │
                          └────┬──────────────┬─────────────┘
                               │              │
                    ┌──────────▼──┐    ┌──────▼──────────┐
                    │   EMQX      │    │  Netty Server   │
                    │ MQTT Broker │    │ TCP/UDP/Modbus  │
                    └──────┬──────┘    └──────┬──────────┘
                           │                  │
              ┌────────────▼───┐    ┌─────────▼────────┐
              │   IoT Devices  │    │  Legacy Devices  │
              │ (MQTT Sensors) │    │ (PLC/RTU/Modbus) │
              └────────────────┘    └──────────────────┘

数据存储层:
┌──────────┬──────────┬──────────┬──────────┬──────────┐
│ MySQL 8  │ TDengine │  Redis   │  Kafka   │  MinIO   │
│ 元数据   │ 时序数据 │ 缓存/影子│ 消息总线 │ 文件存储 │
└──────────┴──────────┴──────────┴──────────┴──────────┘
```

### 3.2 微服务拆分

| 服务 | 端口 | 职责 | 数据库 |
|------|------|------|--------|
| gateway-service | 8080 | API 网关 | - |
| auth-service | 8081 | 认证授权 | MySQL: auth_db |
| device-service | 8082 | 设备注册/生命周期/分组/标签 | MySQL: device_db |
| telemetry-service | 8083 | 时序数据读写/聚合查询 | TDengine |
| rule-engine-service | 8084 | 规则解析执行/告警生成 | MySQL: rule_db |
| firmware-service | 8085 | 固件包管理/OTA 升级任务 | MySQL: firmware_db, MinIO |
| shadow-service | 8086 | 设备影子同步/期望状态管理 | Redis + MySQL: shadow_db |
| protocol-adapter | 8087 | 协议转换（MQTT↔Kafka, Modbus↔Kafka） | - |
| cmd-service | 8088 | 设备指令下发/异步回调 | MySQL: cmd_db |
| edge-connector | 8089 | 边缘网关连接管理 | MySQL: edge_db |
| notify-service | 8090 | 消息推送（邮件/短信/WebSocket/钉钉/企微） | MySQL: notify_db |

### 3.3 项目目录结构

```
iot-platform/
├── gateway-service/
├── auth-service/
│   └── src/main/java/com/iot/auth/
│       ├── config/
│       ├── controller/
│       ├── service/impl/
│       ├── repository/
│       ├── model/
│       │   ├── entity/          # JPA 实体
│       │   ├── dto/
│       │   ├── vo/
│       │   └── enums/
│       ├── security/            # JWT / OAuth2 / RBAC
│       ├── oauth2/              # 第三方登录（微信/钉钉/SSO）
│       ├── util/
│       └── exception/
├── device-service/
│   └── src/main/java/com/iot/device/
│       ├── controller/          # REST API
│       ├── service/impl/        # 业务逻辑
│       ├── repository/
│       ├── mqtt/                # MQTT 客户端（EMQX 对接）
│       ├── model/entity/dto/vo/
│       ├── event/               # 设备事件发布
│       └── util/
├── telemetry-service/
│   └── src/main/java/com/iot/telemetry/
│       ├── controller/
│       ├── consumer/            # Kafka Consumer（接收设备数据）
│       ├── service/impl/
│       ├── repository/          # TDengine 原生 JDBC
│       ├── aggregation/         # 聚合查询引擎
│       └── model/
├── rule-engine-service/
│   └── src/main/java/com/iot/rule/
│       ├── controller/
│       ├── engine/              # Drools 规则引擎封装
│       ├── parser/              # SQL-like 规则解析器
│       ├── executor/            # 规则执行器
│       ├── alert/               # 告警生成与收敛
│       └── model/
├── firmware-service/
├── shadow-service/
├── protocol-adapter/
│   └── src/main/java/com/iot/adapter/
│       ├── mqtt/                # MQTT 适配
│       ├── coap/                # CoAP 适配
│       ├── modbus/              # Modbus TCP/RTU 适配
│       ├── opcua/               # OPC-UA 适配
│       ├── http/                # HTTP(S) 上报适配
│       └── codec/               # 自定义编解码器
├── cmd-service/
├── edge-connector/
├── notify-service/
├── common/
│   ├── common-core/
│   ├── common-security/
│   ├── common-redis/
│   ├── common-kafka/
│   └── common-mqtt/
├── frontend/                    # Vue 3 前端
│   ├── src/
│   │   ├── api/modules/         # 按服务模块拆分 API
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── common/          # 通用组件
│   │   │   ├── device/          # 设备卡片/设备树/拓扑图
│   │   │   ├── telemetry/       # 时序图表/实时数据流
│   │   │   ├── rule/            # 规则编辑器
│   │   │   ├── alert/           # 告警列表/告警详情
│   │   │   ├── map/             # 设备地图（高德/百度/GIS）
│   │   │   ├── twin/            # 3D 数字孪生
│   │   │   └── layout/
│   │   ├── composables/         # 组合式函数
│   │   ├── directives/
│   │   ├── enums/
│   │   ├── hooks/               # WebSocket/MQTT 连接 hooks
│   │   ├── router/
│   │   ├── store/
│   │   ├── styles/
│   │   ├── types/
│   │   ├── utils/
│   │   └── views/
│   │       ├── auth/
│   │       ├── dashboard/       # 平台总览
│   │       ├── device/          # 设备管理/设备详情/拓扑
│   │       ├── telemetry/       # 数据查询/实时监控
│   │       ├── rule/            # 规则管理
│   │       ├── alert/           # 告警中心
│   │       ├── firmware/        # OTA 管理
│   │       ├── system/          # 系统管理
│   │       └── twin/            # 数字孪生
│   ├── package.json
│   ├── vite.config.ts
│   └── tsconfig.json
├── sql/                         # 初始化 SQL 脚本
│   ├── V1__auth_schema.sql
│   ├── V2__device_schema.sql
│   ├── V3__telemetry_tdengine.sql
│   ├── V4__rule_schema.sql
│   └── ...
├── docker-compose.yml
├── docker-compose.prod.yml
├── deploy/k8s/                  # Kubernetes 部署配置
└── README.md
```

---

## 4. 数据库设计

### 4.1 设备元数据库 (device_db)

#### device_product（产品/物模型表）
```sql
CREATE TABLE device_product (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    product_key VARCHAR(64) NOT NULL UNIQUE COMMENT '产品 Key（全局唯一标识,如"SMART_LIGHT_V2"）',
    product_name VARCHAR(200) NOT NULL COMMENT '产品名称',
    product_category VARCHAR(100) COMMENT '产品品类（传感器/网关/控制器/执行器）',
    manufacturer VARCHAR(200) COMMENT '厂商名称',
    model_number VARCHAR(100) COMMENT '型号',
    protocol_type ENUM('MQTT','CoAP','HTTP','Modbus_TCP','Modbus_RTU','OPC_UA','BLE','LoRaWAN','ZigBee','CUSTOM') NOT NULL,
    data_format ENUM('JSON','BINARY','PROTOBUF','CUSTOM') DEFAULT 'JSON',
    thing_model JSON COMMENT '物模型定义（属性/事件/服务）',
    thing_model_version VARCHAR(20) COMMENT '物模型版本号',
    auth_type ENUM('SECRET','CERTIFICATE','TOKEN','CUSTOM') DEFAULT 'SECRET',
    net_type ENUM('WiFi','Cellular','Ethernet','NB_IoT','LoRa','BLE_Mesh') COMMENT '联网方式',
    node_type ENUM('DEVICE','GATEWAY','SUBSET') DEFAULT 'DEVICE',
    description TEXT,
    status ENUM('DEVELOPING','PUBLISHED','DEPRECATED') DEFAULT 'DEVELOPING',
    created_by BIGINT,
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_time DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_product_key (product_key),
    INDEX idx_category (product_category)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='产品/物模型定义表';
```

#### device_info（设备实例表）
```sql
CREATE TABLE device_info (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    device_id VARCHAR(64) NOT NULL UNIQUE COMMENT '设备唯一标识（全局）',
    device_name VARCHAR(200) NOT NULL COMMENT '设备名称',
    device_secret VARCHAR(128) NOT NULL COMMENT '设备密钥（一机一密）',
    product_key VARCHAR(64) NOT NULL COMMENT '所属产品 Key',
    product_id BIGINT NOT NULL COMMENT '所属产品 ID',
    parent_device_id VARCHAR(64) COMMENT '父设备 ID（网关子设备场景）',
    firmware_version VARCHAR(50) COMMENT '当前固件版本',
    ip_address VARCHAR(50) COMMENT '设备 IP',
    mac_address VARCHAR(20) COMMENT 'MAC 地址',
    location_info JSON COMMENT '位置信息 {"lat":39.9,"lng":116.4,"alt":100,"address":"XX大厦3层"}',
    sim_iccid VARCHAR(30) COMMENT 'SIM 卡 ICCID（蜂窝设备）',
    tenant_id BIGINT NOT NULL COMMENT '所属租户 ID',
    group_id BIGINT COMMENT '设备分组 ID',
    tags JSON COMMENT '设备标签 ["室内","楼层3","办公室A"]',
    device_status ENUM('UNREGISTERED','INACTIVE','ONLINE','OFFLINE','MAINTENANCE','FAULT','DISABLED','RETIRED') DEFAULT 'INACTIVE',
    last_online_time DATETIME COMMENT '最后上线时间',
    last_offline_time DATETIME COMMENT '最后离线时间',
    register_time DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '注册时间',
    activate_time DATETIME COMMENT '首次激活时间',
    heartbeat_interval INT DEFAULT 60 COMMENT '心跳间隔（秒）',
    heartbeat_timeout INT DEFAULT 300 COMMENT '心跳超时判定离线（秒）',
    created_by BIGINT,
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_time DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY uk_device_id (device_id),
    INDEX idx_product_key (product_key),
    INDEX idx_tenant_id (tenant_id),
    INDEX idx_group_id (group_id),
    INDEX idx_status (device_status),
    INDEX idx_parent (parent_device_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='设备实例表';
```

#### device_group（设备分组表）
```sql
CREATE TABLE device_group (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    group_name VARCHAR(200) NOT NULL COMMENT '分组名称',
    parent_id BIGINT DEFAULT 0 COMMENT '父分组 ID（树形结构）',
    group_path VARCHAR(500) COMMENT '分组路径（如 /园区A/楼栋1/楼层3）',
    group_type ENUM('STATIC','DYNAMIC') DEFAULT 'STATIC' COMMENT '静态分组/动态分组（基于标签规则）',
    dynamic_rule TEXT COMMENT '动态分组规则（JSON）',
    tenant_id BIGINT NOT NULL,
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_tenant_id (tenant_id),
    INDEX idx_parent_id (parent_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='设备分组表';
```

### 4.2 时序数据库表 (TDengine)

```sql
-- 设备遥测数据超级表
CREATE STABLE device_telemetry (
    ts TIMESTAMP,
    device_id NCHAR(64),
    property_key NCHAR(100),
    property_value DOUBLE,
    quality INT,
    data_unit NCHAR(20)
) TAGS (
    product_key NCHAR(64),
    tenant_id BIGINT,
    data_type NCHAR(20)
);

-- 设备事件表
CREATE STABLE device_event (
    ts TIMESTAMP,
    device_id NCHAR(64),
    event_type NCHAR(50),
    event_data NCHAR(5000),
    event_level INT
) TAGS (
    product_key NCHAR(64),
    tenant_id BIGINT
);
```

### 4.3 规则引擎库 (rule_db)

#### rule_definition（规则定义表）
```sql
CREATE TABLE rule_definition (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    rule_code VARCHAR(100) NOT NULL UNIQUE COMMENT '规则编码',
    rule_name VARCHAR(200) NOT NULL COMMENT '规则名称',
    rule_type ENUM('DATA_FILTER','DATA_TRANSFORM','ALERT_TRIGGER','DEVICE_ACTION','SCENE_LINKAGE','SCHEDULED') NOT NULL,
    rule_level ENUM('DEVICE','PRODUCT','TENANT','GLOBAL') DEFAULT 'DEVICE',
    product_key VARCHAR(64) COMMENT '适用产品 Key',
    tenant_id BIGINT COMMENT '适用租户 ID',
    rule_sql TEXT NOT NULL COMMENT '规则 SQL 语句',
    rule_config JSON COMMENT '规则配置（触发条件/执行动作）',
    priority INT DEFAULT 5 COMMENT '优先级（1-10，数字越大优先级越高）',
    cooldown_seconds INT DEFAULT 60 COMMENT '冷却时间（秒，防止重复触发）',
    status ENUM('DRAFT','ENABLED','DISABLED','ERROR') DEFAULT 'DRAFT',
    error_message TEXT COMMENT '规则错误信息',
    last_trigger_time DATETIME COMMENT '最后触发时间',
    trigger_count BIGINT DEFAULT 0 COMMENT '触发次数',
    created_by BIGINT,
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_time DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_rule_code (rule_code),
    INDEX idx_product_key (product_key),
    INDEX idx_tenant_id (tenant_id),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='规则定义表';
```

#### alert_record（告警记录表）
```sql
CREATE TABLE alert_record (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    alert_id VARCHAR(64) NOT NULL UNIQUE COMMENT '告警唯一 ID',
    rule_id BIGINT NOT NULL COMMENT '触发规则 ID',
    device_id VARCHAR(64) COMMENT '触发设备 ID',
    product_key VARCHAR(64) COMMENT '触发产品 Key',
    tenant_id BIGINT NOT NULL,
    alert_level ENUM('INFO','WARNING','CRITICAL','EMERGENCY') NOT NULL,
    alert_title VARCHAR(300) NOT NULL,
    alert_content TEXT COMMENT '告警详情',
    trigger_value TEXT COMMENT '触发时的数据值',
    trigger_time DATETIME NOT NULL,
    resolve_time DATETIME COMMENT '恢复时间',
    resolve_type ENUM('AUTO','MANUAL','TIMEOUT') COMMENT '恢复方式',
    resolve_remark VARCHAR(500),
    handler_id BIGINT COMMENT '处理人 ID',
    handle_time DATETIME COMMENT '处理时间',
    handle_remark VARCHAR(500),
    status ENUM('TRIGGERED','ACKNOWLEDGED','HANDLING','RESOLVED','IGNORED') DEFAULT 'TRIGGERED',
    converged_from VARCHAR(64) COMMENT '被收敛的告警 ID（告警收敛场景）',
    escalate_level INT DEFAULT 0 COMMENT '告警升级级别',
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_device_id (device_id),
    INDEX idx_tenant_id (tenant_id),
    INDEX idx_level_status (alert_level, status),
    INDEX idx_trigger_time (trigger_time),
    INDEX idx_rule_id (rule_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='告警记录表';
```

### 4.4 固件库 (firmware_db)

#### firmware_package（固件包表）
```sql
CREATE TABLE firmware_package (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    product_key VARCHAR(64) NOT NULL COMMENT '适用产品 Key',
    firmware_version VARCHAR(50) NOT NULL COMMENT '固件版本号（语义化版本）',
    firmware_name VARCHAR(200) COMMENT '固件名称',
    firmware_url VARCHAR(500) NOT NULL COMMENT '固件文件 URL（MinIO）',
    file_size BIGINT COMMENT '文件大小（字节）',
    file_md5 VARCHAR(32) COMMENT 'MD5 校验值',
    file_sha256 VARCHAR(64) COMMENT 'SHA256 校验值',
    upgrade_mode ENUM('FULL','DIFFERENTIAL') NOT NULL COMMENT '全量/差分升级',
    base_version VARCHAR(50) COMMENT '差分升级的基准版本',
    upgrade_strategy ENUM('IMMEDIATE','SCHEDULED','GRAY_RELEASE') DEFAULT 'SCHEDULED',
    min_hardware_version VARCHAR(50) COMMENT '最低硬件版本要求',
    changelog TEXT COMMENT '更新日志',
    sign_algorithm VARCHAR(20) DEFAULT 'RSA-SHA256' COMMENT '签名算法',
    digital_signature VARCHAR(500) COMMENT '固件数字签名',
    status ENUM('DRAFT','TESTING','PUBLISHED','RECALLED') DEFAULT 'DRAFT',
    created_by BIGINT,
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uk_product_version (product_key, firmware_version),
    INDEX idx_product_key (product_key)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='固件包表';
```

#### ota_task（OTA 升级任务表）
```sql
CREATE TABLE ota_task (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    task_name VARCHAR(200) NOT NULL,
    firmware_id BIGINT NOT NULL COMMENT '目标固件 ID',
    product_key VARCHAR(64) NOT NULL,
    target_type ENUM('ALL','GROUP','TAG','SPECIFIC') NOT NULL COMMENT '推送范围',
    target_config JSON COMMENT '目标配置（分组ID/标签/设备ID列表）',
    strategy ENUM('IMMEDIATE','SCHEDULED','GRAY_RELEASE') DEFAULT 'SCHEDULED',
    scheduled_time DATETIME COMMENT '计划升级时间',
    gray_percent INT DEFAULT 10 COMMENT '灰度比例',
    retry_count INT DEFAULT 3 COMMENT '重试次数',
    retry_interval INT DEFAULT 300 COMMENT '重试间隔（秒）',
    timeout_seconds INT DEFAULT 3600 COMMENT '升级超时（秒）',
    total_count INT DEFAULT 0 COMMENT '总设备数',
    success_count INT DEFAULT 0,
    fail_count INT DEFAULT 0,
    progress_percent DECIMAL(5,2) DEFAULT 0 COMMENT '升级进度百分比',
    status ENUM('PENDING','RUNNING','PAUSED','COMPLETED','CANCELLED','FAILED') DEFAULT 'PENDING',
    created_by BIGINT,
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_product_key (product_key),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='OTA升级任务表';
```

---

## 5. 核心功能模块

### 5.1 设备管理

**5.1.1 产品（物模型）管理**
- 创建产品定义（Product Key、协议类型、认证方式）
- 物模型编辑器（可视化拖拽定义属性/事件/服务）
- 物模型版本管理（支持多版本并存、设备分批迁移）
- 物模型导入导出（JSON Schema 格式）
- 产品数据解析脚本配置（JS/Groovy 脚本自定义解析）

**5.1.2 设备生命周期**
- 设备注册（单设备/批量导入/动态注册）
- 设备激活（首次连接自动激活 + 手动激活）
- 设备认证（一机一密/一型一密/X.509 证书）
- 设备分组（静态分组/基于标签的动态分组）
- 设备标签管理
- 设备拓扑关系（网关→子设备→传感器 树形展示）
- 设备在线状态监控（心跳检测）
- 设备禁用/恢复/报废

**5.1.3 设备影子**
- 期望状态（Desired）vs 上报状态（Reported）
- 差异计算与同步策略
- 设备离线指令缓存
- 设备上线自动同步
- 影子版本冲突检测

### 5.2 数据采集与存储

**5.2.1 数据上行**
- MQTT Topic 规范：`/sys/{productKey}/{deviceId}/thing/event/property/post`
- 数据校检（格式、类型、范围、必填字段）
- 数据去重（基于消息 ID 幂等）
- 数据转换（物模型映射：原始数据 → 标准属性）
- 异步写入 TDengine（批量写入优化）

**5.2.2 数据查询**
- 实时数据查询（最新一条）
- 历史数据查询（时间范围、设备、属性维度）
- 聚合查询（AVG/SUM/MAX/MIN/COUNT/STDDEV + 窗口函数）
- 数据导出（CSV/Excel，最大 100 万行）
- 数据对比（多设备同属性对比曲线）

### 5.3 规则引擎

**5.3.1 规则类型**
- **数据过滤规则**：筛选符合条件的数据转发到 Kafka 其他 Topic
- **数据转换规则**：对原始数据进行计算/转换后存储
- **告警触发规则**：条件满足时生成告警
- **设备联动规则**：A 设备满足条件 → 自动下发指令给 B 设备
- **场景联动规则**：多条件组合触发的自动化场景

**5.3.2 规则语法（类 SQL）**
```sql
SELECT device_id, temperature, humidity
FROM device_telemetry
WHERE product_key = 'TEMP_SENSOR_V1'
  AND temperature > 40
  AND device_id IN (SELECT device_id FROM device_info WHERE group_id = 5)
WINDOW TUMBLING(5 MINUTES)
HAVING AVG(temperature) > 38
ACTION CREATE_ALERT(
    level = 'WARNING',
    title = '温度过高',
    content = '设备 ${device_id} 平均温度 ${AVG(temperature)}°C 超过阈值'
);
```

### 5.4 告警管理

**5.4.1 告警全生命周期**
- 告警生成（规则触发 → 创建告警）
- 告警通知（站内信/邮件/短信/钉钉/企微/电话）
- 告警确认/处理/恢复/忽略
- 告警收敛（同设备同类型告警 N 分钟内合并为一条）
- 告警升级（N 分钟未处理自动升级告警级别）

**5.4.2 通知渠道配置**
- 通知模板管理（支持变量替换 `${deviceId}`, `${value}`）
- 通知时间窗口（工作时间/非工作时间不同策略）
- 通知频率限制（防止告警风暴）
- 值班表管理（按值班人员轮转通知）

### 5.5 固件 OTA 升级

- 固件包上传与管理
- 固件包签名与校验
- 差分升级包生成（bsdiff / courgette 算法）
- OTA 任务创建（全量/分组/标签/指定设备）
- 灰度发布（10% → 30% → 60% → 100%）
- 升级进度实时监控
- 失败自动回滚
- 断点续传

### 5.6 数字孪生

- 3D 场景编辑器（Three.js 渲染）
- 设备模型绑定（设备数据 → 3D 模型状态）
- 实时数据映射（温度 → 颜色变化、振动 → 动画）
- 漫游与聚焦（楼层切换、设备搜索定位）
- 告警联动（告警设备高亮闪烁）

---

## 11. 开发路线图

### Phase 1: 基础框架（第 1 周）
- 多模块 Maven 项目初始化
- 搭建 auth-service + RBAC 权限体系
- 搭建 device-service + 基础 CRUD
- 前端项目骨架 + 登录/设备列表页
- Docker Compose 开发环境（MySQL/EMQX/TDengine/Redis/Kafka）

### Phase 2: 设备接入（第 2-3 周）
- EMQX 集成 + MQTT 设备认证
- 物模型引擎
- 设备数据上行链路（MQTT → Kafka → TDengine）
- protocol-adapter 适配 MQTT 和 HTTP
- 设备影子服务

### Phase 3: 数据与规则（第 3-4 周）
- 时序数据查询与聚合 API
- 规则引擎（Drools + 自定义 SQL 解析）
- 告警全生命周期
- 前端数据可视化看板

### Phase 4: 高级功能（第 5-6 周）
- 固件 OTA 升级
- Modbus/OPC-UA 协议适配
- 边缘网关连接器
- 数字孪生 3D 可视化
- 性能压测与优化（目标: 百万设备在线）

---

所有模块需提供完整单元测试（JUnit 5 + Mockito）、集成测试、API 文档自动生成（Knife4j）。
