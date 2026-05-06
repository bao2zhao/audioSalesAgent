# 实时语音销售Agent系统

## 项目概述
本项目是一个基于语音交互的智能销售代理系统，通过实时语音与用户沟通，支持产品知识问答、用户数据采集，并自动生成通话报告。系统分为后台管理端（B端）和用户网页端（C端）两大模块。

---

## 技术栈
- **前端框架**: vue + TypeScript
- **后端框架**: python + fastapi
- **语音vad识别**: Silero VAD
- **语音转文字**: FunAsr paraformer-zh-streaming
- **文字转语音tts**: 调用阿里云TTS流式api
- **数据库**: SQLite
- **向量数据库**: ChromaDB (知识库检索)
- **知识库构建**: 使用llamaIndex库
- **agent框架和模型**: 使用agentscope框架
- **文件处理**: PDF.js / Tesseract (文档解析)
- **前后端通信**: 支持WebSocket实时通信

---

## 系统架构

### 核心模块
1. **语音交互模块**
   - 语音vad识别，用户实时打断语音，轮次检测，
   - 实时语音转文字 (STT)
   - 文字转语音 (TTS)
   - 语音流处理与降噪

2. **知识库模块**
   - 文档上传与解析 (PDF/TXT)
   - 文本向量化与存储
   - 语义检索与问答匹配并生成回答 (RAG)

3. **对话管理模块**
   - 销售话术流程编排
   - 用户意图识别
   - 上下文追踪

4. **数据采集模块**
   - 动态表单字段配置
   - 用户信息收集
   - 数据校验与存储

5. **报告生成模块**
   - 通话内容分析
   - 报告模板引擎
   - PDF/Word报告导出

---

## 后台管理系统 (B端)

### 1. 知识库管理
- 支持上传PDF、TXT等文档格式
- 自动解析文档内容并生成向量索引
- 支持知识库的增删改查操作
- 支持知识库分类与标签管理

### 2. 销售话术管理
- 可视化话术流程设计
- 支持分支逻辑与条件判断
- 话术版本管理与回滚
- 话术预览与测试

### 3. 数据采集配置
- 动态定义采集字段类型（文本、选择、日期等）
- 设置字段必填/可选属性
- 配置字段校验规则
- 采集流程编排

### 4. 报告模板管理
- 自定义报告模板设计
- 支持变量占位符配置
- 报告格式设置（PDF/Word）
- 模板预览功能

### 5. 系统管理
- 用户权限管理（角色分配）
- 通话记录查看与导出
- 系统日志与监控

---

## 网页端 (C端)

### 1. 语音聊天界面
- 实时语音通话功能
- 麦克风权限管理
- 静音/取消静音控制
- 通话状态指示

### 2. 聊天文本展示
- 实时显示用户语音转文字内容
- 展示Agent回复文本
- 支持消息时间戳显示
- 聊天记录滚动与历史查看

### 3. 用户信息采集
- 根据话术流程动态显示表单
- 实时字段验证
- 采集进度显示

### 4. 通话报告
- 通话结束后自动生成报告预览
- 支持报告下载
- 报告内容包含：对话摘要、采集信息、关键要点

---

## 业务流程

### 1. 知识上传流程
```
B端用户上传文档 → 文档解析 → 文本向量化 → 向量数据库存储 → 知识库创建完成
```

### 2. 话术配置流程
```
创建话术流程 → 添加节点与分支 → 设置触发条件 → 关联采集字段 → 保存发布
```

### 3. C端用户通话流程
```
用户进入页面 → 授权麦克风 → 开始语音通话 → 语音转文字 → 
意图识别/知识检索 → Agent回复 → 数据采集 → 通话结束 → 生成报告
```

### 4. 报告生成流程
```
通话结束 → 提取对话内容 → 匹配报告模板 → 填充数据 → 生成报告 → 用户下载
```

---

## API接口设计

### 知识库接口
| 方法 | 路径 | 描述 |
|------|------|------|
| POST | /api/knowledge/upload | 上传文档 |
| GET | /api/knowledge/list | 获取知识库列表 |
| GET | /api/knowledge/:id | 获取知识库详情 |
| PUT | /api/knowledge/:id | 更新知识库 |
| DELETE | /api/knowledge/:id | 删除知识库 |
| POST | /api/knowledge/search | 检索知识 |

### 话术接口
| 方法 | 路径 | 描述 |
|------|------|------|
| POST | /api/scripts | 创建话术 |
| GET | /api/scripts | 获取话术列表 |
| GET | /api/scripts/:id | 获取话术详情 |
| PUT | /api/scripts/:id | 更新话术 |
| DELETE | /api/scripts/:id | 删除话术 |

### 采集字段接口
| 方法 | 路径 | 描述 |
|------|------|------|
| POST | /api/fields | 创建采集字段 |
| GET | /api/fields | 获取字段列表 |
| PUT | /api/fields/:id | 更新字段 |
| DELETE | /api/fields/:id | 删除字段 |

### 通话接口
| 方法 | 路径 | 描述 |
|------|------|------|
| POST | /api/calls/start | 开始通话 |
| POST | /api/calls/message | 发送消息 |
| POST | /api/calls/end | 结束通话 |
| GET | /api/calls/:id/report | 获取报告 |

---

## 数据库设计

### 知识库表 (knowledge_base)
| 字段 | 类型 | 描述 |
|------|------|------|
| id | UUID | 主键 |
| name | VARCHAR | 知识库名称 |
| description | TEXT | 描述 |
| file_path | VARCHAR | 文件路径 |
| content | TEXT | 解析内容 |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

### 话术表 (scripts)
| 字段 | 类型 | 描述 |
|------|------|------|
| id | UUID | 主键 |
| name | VARCHAR | 话术名称 |
| flow_data | JSONB | 流程数据 |
| is_active | BOOLEAN | 是否启用 |
| created_at | TIMESTAMP | 创建时间 |

### 采集字段表 (fields)
| 字段 | 类型 | 描述 |
|------|------|------|
| id | UUID | 主键 |
| name | VARCHAR | 字段名称 |
| type | VARCHAR | 字段类型 |
| required | BOOLEAN | 是否必填 |
| validation | JSONB | 校验规则 |

### 通话记录表 (calls)
| 字段 | 类型 | 描述 |
|------|------|------|
| id | UUID | 主键 |
| user_id | UUID | 用户ID |
| script_id | UUID | 话术ID |
| status | VARCHAR | 通话状态 |
| duration | INTEGER | 通话时长(秒) |
| transcript | TEXT | 对话记录 |
| collected_data | JSONB | 采集数据 |
| report_path | VARCHAR | 报告路径 |
| created_at | TIMESTAMP | 创建时间 |

---

## 安全性考虑

1. **数据加密**: 用户敏感信息加密存储
2. **语音安全**: 通话内容加密传输
3. **权限控制**: RBAC角色权限管理
4. **输入验证**: 防止SQL注入和XSS攻击
5. **API限流**: 防止接口滥用

---

## 部署方案

```
├── Frontend (React)          → Nginx → 443
├── Backend (Node.js)         → Docker → 3000
├── PostgreSQL                → Docker → 5432
├── Redis                     → Docker → 6379
├── Vector DB (Pinecone)      → 云端服务
└── Speech API                → 云端服务
```

---

## 扩展规划

1. **多语言支持**: 支持中英文语音识别
2. **智能推荐**: 基于用户数据推荐产品
3. **情绪分析**: 分析用户情绪调整话术策略
4. **移动端适配**: 支持移动端语音通话
5. **Analytics**: 通话数据分析与可视化