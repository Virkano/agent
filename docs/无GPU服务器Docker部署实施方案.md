# 无 GPU 服务器 Docker 部署实施方案

> 方案版本：V1.0  
> 制定日期：2026-11-06  
> 目标环境：16 vCPU、32GB 内存、40GB 系统盘、500GB 数据盘、x86_64、无 GPU  
> 部署范围：业务系统、PostgreSQL、Redis、大语言模型、向量模型、语音识别模型  
> 不在本期范围：文字转语音 TTS、正式性能压测、多机高可用、Kubernetes

本方案的服务器假设已通过远程只读核查，具体实测结果和执行门禁以《服务器实测Docker部署计划-2026-11-12.md》为准。

## 1. 结论

这台服务器可以部署完整的第一版私有化系统，但必须采用“小模型、单路推理、CPU 优先”的方案，目标定位为内部使用、功能验收和低并发生产试运行，不承诺多人同时使用时的实时大模型体验。

固定模型组合如下：

| 能力 | 固定方案 | 运行位置 | 选择原因 |
| --- | --- | --- | --- |
| 大语言模型 | `qwen3:4b-instruct-2507-q4_K_M` | Ollama 容器 | 约 2.5GB，非思考版更适合 CPU 对话，中文和工具调用能力相对均衡 |
| 向量模型 | `bge-m3` | Ollama 容器 | 约 1.2GB，支持中文、多语言和 8K 文本，向量维度适合当前 pgvector HNSW 索引约束 |
| 语音识别 | SenseVoiceSmall / FunASR `sensevoice` | FunASR 容器 | 官方提供 CPU 与 OpenAI 兼容转写接口，适合中文短语音识别 |
| 开发兜底向量 | `telecom-ai-local-hash-embedding` | 不在生产启用 | 只保留代码能力，不作为正式语义检索模型 |

不选择 `qwen3:8b` 作为首发模型。它可以在 32GB 内存中尝试运行，但会明显增加 CPU 推理时间和内存竞争；首版稳定后再做单独对比，不与上线部署绑定。

## 2. 必须先处理的系统问题

截图中的 CentOS Linux 8.4 已结束维护，不满足生产安全基线。部署前优先重装以下任一系统：

1. Rocky Linux 9 x86_64；
2. AlmaLinux 9 x86_64；
3. Ubuntu Server 22.04 LTS 或 24.04 LTS x86_64。

如果服务器必须保留 CentOS Linux 8.4，可以完成技术验证，但不得把该状态标记为生产安全验收通过；需要单独记录系统漏洞和软件源不可持续风险。

## 3. 部署拓扑

```text
                         公网/内网用户
                              |
                    8080（或 HTTPS 反向代理）
                              |
                    +--------------------+
                    | telecom-ai-agent   |
                    | 前端 + Django      |
                    | Celery + 静态文件  |
                    +---------+----------+
                              |
                 Docker 内部网络 agent-internal
          +-------------------+-------------------+
          |                   |                   |
    +-----v------+       +----v----+       +------v-------+
    | PostgreSQL |       | Redis   |       | Ollama       |
    | + pgvector |       |         |       | Qwen3 4B     |
    | 5432 内部  |       |6379内部 |       | BGE-M3       |
    +------------+       +---------+       |11434 内部    |
                                             +------------+
                                                    |
                                             +------v-------+
                                             | FunASR       |
                                             | SenseVoice   |
                                             | 8000 内部    |
                                             +--------------+
```

首版共五个容器：

1. `telecom-ai-agent-app`：唯一业务镜像，对外 `8080`；
2. `telecom-ai-postgres`：PostgreSQL + pgvector；
3. `telecom-ai-redis`：Redis；
4. `telecom-ai-ollama`：LLM 与 Embedding；
5. `telecom-ai-funasr`：SenseVoice 语音识别。

管理端和对话端均由业务镜像的 `8080` 提供，不再运行开发环境的 `3000`、`3001`。业务容器内的 `11636` 哈希向量服务在本方案中关闭。

## 4. 端口与网络策略

| 端口 | 服务 | 宿主机暴露 | 规则 |
| --- | --- | --- | --- |
| `22` | SSH | 是 | 只允许指定运维 IP，优先 SSH 密钥 |
| `8080` | 业务系统 | 是 | 首版访问端口；有域名后建议由 HTTPS 反向代理转发 |
| `5432` | PostgreSQL | 否 | 仅 Docker 内部网络访问 |
| `6379` | Redis | 否 | 仅 Docker 内部网络访问 |
| `11434` | Ollama | 否 | 仅业务容器访问 |
| `8000` | FunASR | 否 | 仅业务容器访问 |
| `11636` | 旧本地向量服务 | 否 | 生产环境关闭 |

不得使用 `0.0.0.0` 将 PostgreSQL、Redis、Ollama 或 FunASR 直接暴露到公网。

## 5. 数据盘规划

500GB 数据盘统一挂载到 `/data`。Docker 的 `data-root` 改为 `/data/docker`，避免 40GB 系统盘被镜像、日志和模型占满。

建议目录与容量预算：

| 目录 | 用途 | 初始预算 |
| --- | --- | ---: |
| `/data/docker` | 镜像层、容器可写层 | 80GB |
| `/data/postgres` | PostgreSQL 数据 | 80GB |
| `/data/redis` | Redis AOF/RDB | 5GB |
| `/data/app` | 上传文件、Large Object 导出、应用持久数据 | 80GB |
| `/data/models/ollama` | Qwen3、BGE-M3 与后续模型 | 80GB |
| `/data/models/funasr` | SenseVoice 模型缓存 | 20GB |
| `/data/backups` | 数据库、文件和配置备份 | 100GB |
| 未分配空间 | 日志增长、临时文件和扩容余量 | 55GB |

以上是逻辑预算，不要求切成多个磁盘分区。通过目录、监控和日志轮转控制增长即可。模型文件可以按清单重新下载，备份重点是 PostgreSQL、业务文件和生产配置，不重复备份可再生模型缓存。

## 6. 内存与 CPU 预算

32GB 内存的首版预算如下：

| 服务 | 内存上限建议 | CPU 上限建议 | 说明 |
| --- | ---: | ---: | --- |
| 业务容器 | 6GB | 4 核 | Web、Celery、文件处理共用 |
| PostgreSQL | 4GB | 2 核 | 根据真实数据量再调优 |
| Redis | 1GB | 1 核 | 设置最大内存和淘汰策略 |
| Ollama | 12GB | 10 核 | LLM 优先获得 CPU；并行推理限制为 1 |
| FunASR | 4GB | 4 核 | 单路语音转写 |
| 操作系统与页缓存 | 至少保留 5GB | 动态 | 不分配给容器 |

CPU 上限可以重叠，但优先级为 Ollama > 业务容器 > FunASR > PostgreSQL > Redis。系统只允许一个 LLM 生成请求同时执行；语音识别与 LLM 同时运行时允许排队，不追求双路实时推理。

可配置 8GB～16GB Swap 作为 OOM 保护，但 Swap 不能作为模型内存扩容方案；一旦持续换页，应降低并发或模型规格。

## 7. 模型配置

### 7.1 大语言模型

- 模型：`qwen3:4b-instruct-2507-q4_K_M`；
- 服务：Ollama；
- 默认上下文：4096 tokens；
- 最大建议上下文：8192 tokens；
- 并行生成：1；
- 温度：先沿用应用配置，业务问答建议从 `0.2～0.5` 验证；
- 输出长度：按业务限制，避免无上限长回答占用 CPU；
- 预热：业务验收前执行一次短对话，使模型进入内存。

不使用思考型模型作为默认客服模型，避免 CPU 上生成大量不可见推理内容。若后续尝试 `qwen3:8b`，必须作为独立评估版本，不覆盖 4B 模型配置。

### 7.2 向量模型

- 模型：`bge-m3`；
- 服务：与 LLM 共用 Ollama；
- 文本切分：沿用项目知识库切分策略，单段不超过模型上下文；
- 索引：PostgreSQL pgvector；
- 检索：向量召回与关键词检索继续使用当前混合检索链路；
- 并发：文档向量化任务单任务执行，避免与用户对话争抢 CPU。

项目 `embedding` 列未固定维度，可以保存 BGE-M3 向量；当前代码只为不超过 2000 维的向量创建 HNSW 索引，BGE-M3 符合该部署方向。实际维度必须在部署时调用 `/api/embed` 记录，不在方案中靠模型名称猜测。

切换模型后必须对全部知识库重新向量化。旧 384 维哈希向量不能与 BGE-M3 混用，也不能只修改模型配置后继续使用旧索引。

### 7.3 语音识别模型

- 模型：SenseVoiceSmall；
- 服务：FunASR OpenAI 兼容 API；
- 内部地址：`http://funasr:8000/v1`；
- 模型名：`sensevoice`；
- 设备：CPU；
- 并发：1；
- 初始语言：自动识别或中文优先；
- 首版限制：短语音输入，单文件时长先限制在 2 分钟以内，超长音频后续再做异步转写。

当前项目的 `DockerAISpeechToText` 已经使用 OpenAI 兼容的 `/v1/models` 与 `/v1/audio/transcriptions` 调用方式，但 Docker AI 模型目录中的 STT 入口被注释。部署前需要：

1. 在 Docker AI 私有模型供应商中增加 `sensevoice` STT；
2. 保持私有供应商仍只有 Docker AI 和 Ollama，不重新显示 vLLM/Xinference；
3. 将 API URL 配置为 FunASR 内部地址；
4. 通过真实 WAV/MP3 文件验证认证检查、上传和返回文本；
5. 补齐模型新增、配置和调用失败的中文操作日志，日志不保存原始音频或识别文本。

## 8. 生产环境变量基线

业务容器至少使用以下配置方向，真实秘密值在服务器创建，不写入仓库：

```dotenv
JB_DEPLOYMENT_MODE=production
JB_DEBUG=false
JB_ALLOWED_HOSTS=<服务器IP或域名>
JB_SECRET_KEY=<随机生成的生产密钥>
JB_DEFAULT_PASSWORD=<首次管理员密码>

JB_DB_NAME=initdb
JB_DB_HOST=postgres
JB_DB_PORT=5432
JB_DB_USER=<业务数据库用户>
JB_DB_PASSWORD=<数据库密码>

JB_REDIS_HOST=redis
JB_REDIS_PORT=6379
JB_REDIS_DB=0
JB_REDIS_PASSWORD=<Redis密码>

JB_OLLAMA_BASE_URL=http://ollama:11434
JB_START_LOCAL_MODEL=false
JB_APP_PORT=8081
```

FunASR 地址由模型管理中的 Docker AI STT 配置保存，凭证只保存引用或最小必要信息，不在 Compose 日志中输出。

## 9. Compose 设计要求

最终 `docker-compose.production.yml` 必须满足：

- 业务、PostgreSQL、Redis、Ollama、FunASR 使用同一专用内部网络；
- 只有业务服务声明宿主机 `8081:8080`；
- 所有服务使用固定版本或镜像摘要，不使用未经记录的 `latest`；
- PostgreSQL、Redis、Ollama、FunASR、业务数据使用明确的 `/data` 绑定目录；
- 每个服务具有健康检查和 `restart: unless-stopped`；
- 业务服务在 PostgreSQL、Redis 健康后启动；
- 模型拉取不写入业务镜像构建层；
- 配置文件与秘密文件权限为 `600`；
- Docker 日志启用大小与文件数量限制；
- 生产启动执行安全预检和 Django migrations；
- PostgreSQL 初始化只使用现有 `docker/initdb.sql` 创建空库与扩展，业务表由 migrations 管理。

## 10. 部署前代码准备

在上服务器前先在开发环境完成：

- [ ] Ollama 目录增加并验证 `qwen3:4b-instruct-2507-q4_K_M`；
- [ ] Ollama Embedding 目录增加并验证 `bge-m3`；
- [ ] Docker AI 目录启用 `sensevoice` STT；
- [ ] STT API URL 支持 Docker 内部服务名；
- [ ] 新增模型仍遵循现有权限规则、菜单隐藏规则和全局中文操作日志；
- [ ] 添加 LLM、Embedding、STT 的接口测试；
- [ ] 生成 `docker-compose.production.yml` 与 `.env.production.example`；
- [ ] 确认业务镜像在 `JB_START_LOCAL_MODEL=false` 时不启动 `11636`；
- [ ] 构建并在本地 Docker 环境完成五容器联调；
- [ ] 固定镜像标签、源码提交号和模型清单。

业务镜像优先在开发机或构建环境完成构建，再通过私有镜像仓库或 `docker save/load` 交付到服务器，避免生产服务器重复编译前端和 Python 依赖。

## 11. 服务器部署步骤

### 阶段 1：服务器初始化

1. 重装受支持的 Linux；
2. 挂载 500GB 数据盘到 `/data`；
3. 创建部署用户，配置 SSH 密钥和最小 sudo 权限；
4. 安装 Docker Engine 与 Compose Plugin；
5. 将 Docker `data-root` 设置为 `/data/docker`；
6. 配置防火墙、时区、NTP 和日志轮转；
7. 验证服务器重启后数据盘自动挂载。

### 阶段 2：制品上传

1. 上传或拉取固定版本镜像；
2. 校验镜像摘要；
3. 创建 `/data` 下各业务目录并设置最小权限；
4. 创建生产 `.env`，不回显秘密值；
5. 运行 `docker compose config` 检查，但不把含秘密的输出保存到公开日志。

### 阶段 3：中间件

1. 启动 PostgreSQL 与 Redis；
2. 执行 `docker/initdb.sql`；
3. 验证 `vector` 扩展；
4. 验证数据库业务账号权限与 Redis PING；
5. 建立首次空库备份点。

### 阶段 4：模型服务

1. 启动 Ollama；
2. 拉取 Qwen3 4B 与 BGE-M3；
3. 分别执行 `/api/chat` 与 `/api/embed` 真实请求；
4. 启动 FunASR/SenseVoice；
5. 使用真实中文 WAV 文件调用 `/v1/audio/transcriptions`；
6. 记录模型文件摘要、实际向量维度、首次加载时间和稳定调用时间。

### 阶段 5：业务系统

1. 启动业务容器；
2. 通过安全预检；
3. 自动执行 migrations；
4. 验证 `/healthz`、`/admin`、`/chat`；
5. 登录后登记 Ollama LLM、Ollama Embedding 和 Docker AI STT；
6. 建立测试智能体与测试知识库；
7. 完成文字对话、知识检索和语音识别端到端验证。

### 阶段 6：数据迁移与重建索引

如果需要迁移现有数据：

1. 部署前对源 PostgreSQL 和 Large Object 做完整备份；
2. 导入目标 PostgreSQL；
3. 校验表数量、业务行、文件数量/字节与 Large Object 指纹；
4. 新建 BGE-M3 模型配置；
5. 按知识库逐个重新向量化；
6. 通过检索评估页面验收召回效果；
7. 验收通过后再把智能体切换到 BGE-M3；
8. 保留旧模型配置和迁移前备份直到观察期结束。

## 12. 验收标准

### 12.1 基础设施

- [ ] 宿主机重启后五个容器自动恢复；
- [ ] 只有批准的 SSH 和业务端口可以从外部访问；
- [ ] 数据全部落在 `/data`，系统盘保持足够空间；
- [ ] 容器无持续重启、OOM 或高频 Swap；
- [ ] PostgreSQL、Redis、Ollama、FunASR 与业务健康检查通过。

### 12.2 模型

- [ ] Ollama `/api/tags` 包含指定 Qwen3 和 BGE-M3；
- [ ] 全新会话能完成普通问候与中文业务问答；
- [ ] 纯问候跳过知识检索，业务问题正常召回；
- [ ] BGE-M3 返回非空向量并记录实际维度；
- [ ] 知识库重新向量化后不存在混合维度；
- [ ] 中文 WAV/MP3 能通过 SenseVoice 返回可用文本；
- [ ] 语音接口异常不会影响文字对话主链路。

### 12.3 CPU-only 性能观察

本期不做正式压测，但必须记录：

- LLM 首次加载时间、首字时间、完整回答时间；
- 单路生成时 CPU、内存与 Swap；
- Embedding 单条请求和批量建库耗时；
- 30 秒、60 秒、120 秒音频的转写耗时；
- LLM 与 STT 同时请求时是否出现超时；
- 连续 20 次业务问答是否稳定。

如果单路业务问答仍无法接受，优先顺序为：缩短上下文和输出长度、错峰向量化/语音任务、改用更小 LLM，最后才考虑把模型改为公网 API；不得通过无上限增加并发掩盖 CPU 瓶颈。

## 13. 备份与回滚

- PostgreSQL 每日备份，保留 7 份日备和 4 份周备；
- 业务文件每日增量备份；
- 生产 `.env`、Compose 和镜像清单加密备份；
- 模型缓存不做全量备份，保存模型名称、标签和摘要即可；
- 每次升级保留上一业务镜像标签；
- 新旧 Embedding 配置并存到检索验收通过；
- STT 接入失败时关闭语音入口，不影响文字对话；
- 数据库恢复只在唯一临时库演练，确认无误后再制定生产恢复窗口。

## 14. 已知限制

1. 无 GPU 时，大语言模型响应速度取决于云服务器真实 CPU 型号和主频，不能仅凭 16 vCPU 承诺固定速度；
2. 首版只支持一个 LLM 推理请求和一个 STT 请求，出现资源竞争时需要排队；
3. 4B 模型可满足基础问答，但复杂推理和长上下文能力弱于 8B/14B；
4. 大批量知识库向量化会持续占用 CPU，应安排在低峰时段；
5. 本期只有 STT，不包含 TTS；
6. CentOS Linux 8.4 不应作为最终生产系统；
7. 该配置适合低并发试运行，不等同于高可用或规模化生产部署。

## 15. 实施交付物

正式开始部署前后将产生以下文件：

- `docker-compose.production.yml`；
- `.env.production.example`；
- 服务器初始化命令清单；
- 固定版本镜像清单与 SHA-256；
- 模型清单与实际向量维度记录；
- 数据迁移和恢复脚本；
- 一键健康检查脚本；
- 部署、升级、停止、回滚操作手册；
- 最终部署验收报告。

## 16. 官方依据

- CentOS Linux 8 生命周期：https://www.centos.org/centos-linux-eol/
- Qwen3 4B Instruct：https://ollama.com/library/qwen3:4b-instruct-2507-q4_K_M
- BGE-M3：https://ollama.com/library/bge-m3
- FunASR：https://github.com/modelscope/FunASR
- SenseVoice：https://github.com/QwenAudio/SenseVoice
