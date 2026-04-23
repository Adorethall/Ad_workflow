<div align="center">

<h1>🎬 MaterialCraft</h1>
<p><strong>素材采集与智能混剪工作流平台</strong></p>
<p>自动化素材采集 · 在线素材库 · AI 智能混剪 · 批量广告视频生成</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-0.109-green?logo=fastapi" alt="FastAPI">
  <img src="https://img.shields.io/badge/React-18-blue?logo=react" alt="React">
  <img src="https://img.shields.io/badge/FFmpeg-6.0-purple?logo=ffmpeg" alt="FFmpeg">
  <img src="https://img.shields.io/badge/Docker-Compose-orange?logo=docker" alt="Docker">
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="License">
</p>

<p>
  <a href="#快速开始">快速开始</a> •
  <a href="#功能特性">功能特性</a> •
  <a href="#系统架构">系统架构</a> •
  <a href="#API文档">API文档</a> •
  <a href="#贡献指南">贡献指南</a>
</p>

<img src="docs/assets/preview.png" alt="MaterialCraft Preview" width="800">

</div>

---

## 📖 简介

MaterialCraft 是一个面向广告设计团队的**素材采集与智能混剪工作流平台**，旨在解决以下痛点：

- ❌ 素材分散在本地/网盘/微信群，无统一入口
- ❌ 手动从抖音/B站/快手下载素材，效率低下
- ❌ 每个广告视频都需要手动剪辑、加字幕、配音乐
- ❌ 一名设计师一天最多产出 5-10 条广告视频

MaterialCraft 通过**自动化采集** + **在线素材库** + **AI 智能混剪**，将广告视频产出效率提升 **10 倍以上**。

> 🚀 **核心能力**：输入一个主题（如"奶茶"），系统自动检索素材 → 智能编排 → 批量生成 N 个 15 秒广告视频。

---

## ✨ 功能特性

### 🕷️ 自动化素材采集
- 支持 **抖音 / B站 / 快手 / YouTube** 多平台采集
- 基于关键词自动搜索并批量下载
- 智能筛选：时长、分辨率、发布时间
- 定时任务调度，持续补充素材弹药库
- 自动转码、提取缩略图、元数据识别

### 🗄️ 在线素材库
- 多人同时在线浏览、搜索、下载
- **全文检索**：标题 / 标签 / 平台 / 时长 / 分辨率
- 在线视频预览（播放/暂停/进度/倍速）
- 个人收藏夹与协作标注
- 权限管理：浏览 / 下载 / 上传 / 管理

### ✂️ AI 智能混剪
- 输入主题自动筛选相关素材
- **智能编排**：镜头去重、节奏控制、转场效果
- **AI 文案生成**：基于主题自动生成广告文案
- **TTS 语音合成**：自动配音，支持多音色
- **字幕压制**：ASS 样式模板，支持动画效果
- **BGM 混音**：智能匹配背景音乐，自动音量平衡
- 批量输出：一次生成 N 个不同版本

### 📊 系统监控
- 采集任务实时监控与日志
- 渲染队列与 Worker 负载监控
- 存储容量预警
- 操作审计日志

---

## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                        前端应用层                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  素材库 Web   │  │  剪辑工作台   │  │  任务监控面板     │  │
│  │  React 18    │  │  时间线编辑   │  │  实时渲染进度     │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                        服务端 API 层                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   FastAPI    │  │  剪辑编排引擎  │  │  Celery 任务队列  │  │
│  │  异步高性能   │  │  智能脚本生成  │  │  分布式渲染调度   │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                        数据存储层                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │PostgreSQL│  │  MinIO   │  │  Redis   │  │   ES     │   │
│  │  元数据   │  │ 对象存储  │  │ 缓存队列  │  │ 全文检索  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                        采集处理层                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  yt-dlp      │  │   FFmpeg     │  │    TTS 语音      │  │
│  │ 多平台采集   │  │ 转码/缩略图  │  │   合成配音       │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 技术栈

| 层级 | 技术选型 |
|------|----------|
| 前端 | React 18 + Ant Design + Video.js + Tailwind CSS |
| 后端 | Python 3.11 + FastAPI + SQLAlchemy + Celery |
| 数据库 | PostgreSQL 15 + Redis 7 + Elasticsearch 8 |
| 存储 | MinIO (兼容 S3 协议) |
| 视频处理 | FFmpeg 6.0 + yt-dlp |
| AI 能力 | OpenAI GPT-4 (文案) + OpenAI TTS / Edge-TTS (配音) |
| 部署 | Docker Compose + Nginx |

---

## 🚀 快速开始

### 环境要求

- Docker >= 24.0
- Docker Compose >= 2.20
- 内存 >= 8GB（视频渲染需要）
- 磁盘 >= 100GB（素材存储）

### 一键部署

```bash
# 1. 克隆仓库
git clone https://github.com/your-org/materialcraft.git
cd materialcraft

# 2. 配置环境变量
cp .env.example .env
# 编辑 .env 文件，配置必要的密钥和参数

# 3. 启动所有服务
docker-compose up -d

# 4. 查看服务状态
docker-compose ps

# 5. 访问应用
# Web 界面: http://localhost:3000
# API 文档: http://localhost:8000/docs
# MinIO 控制台: http://localhost:9001
```

### 开发环境

```bash
# 后端
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload

# 前端
cd frontend
npm install
npm run dev

# Worker（视频渲染）
cd backend
celery -A tasks worker --loglevel=info --concurrency=4
```

---

## 📚 使用指南

### 1. 配置素材采集任务

进入「采集任务」页面，配置关键词和平台：

```yaml
任务名称: 奶茶类素材采集
关键词: ["奶茶", "奶茶制作", "奶茶探店", "奶茶测评"]
平台: ["douyin", "bilibili", "kuaishou"]
筛选条件:
  时长范围: [10, 60]  # 秒
  分辨率: ">=720p"
  发布时间: "近7天"
采集数量: 100  # 条/关键词
执行方式: "每天 02:00"
```

### 2. 浏览素材库

- 搜索关键词（如"奶茶"）
- 使用筛选器：分类 / 平台 / 时长 / 分辨率
- 点击缩略图预览视频
- 收藏喜欢的素材到个人收藏夹

### 3. 创建混剪项目

进入「剪辑工作台」：

1. **选择主题**：输入关键词（如"奶茶"）
2. **筛选素材**：系统自动推荐相关素材，勾选确认
3. **配置风格**：快节奏 / 温情 / 搞笑
4. **设置参数**：时长（15s）、数量（5个）、字幕样式、BGM
5. **生成文案**：AI 自动生成广告文案，支持编辑修改
6. **开始渲染**：一键生成，等待 10-15 分钟
7. **挑选成品**：预览所有版本，下载满意的视频

---

## 📡 API 文档

启动服务后访问：http://localhost:8000/docs

### 核心接口

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/api/v1/crawl/tasks` | 创建采集任务 |
| `GET` | `/api/v1/crawl/tasks` | 获取任务列表 |
| `GET` | `/api/v1/materials` | 搜索素材 |
| `GET` | `/api/v1/materials/{id}` | 获取素材详情 |
| `POST` | `/api/v1/materials/{id}/download` | 下载素材 |
| `POST` | `/api/v1/projects` | 创建混剪项目 |
| `GET` | `/api/v1/projects/{id}` | 获取项目状态 |
| `POST` | `/api/v1/projects/{id}/render` | 开始渲染 |
| `GET` | `/api/v1/projects/{id}/outputs` | 获取成品列表 |

### 示例：创建混剪项目

```bash
curl -X POST http://localhost:8000/api/v1/projects \
  -H "Content-Type: application/json" \
  -d '{
    "theme": "奶茶",
    "style": "fast",
    "target_duration": 15,
    "output_count": 5,
    "subtitle_template": "modern",
    "bgm_genre": "pop",
    "script": "这杯奶茶，丝滑浓郁，一口就爱上"
  }'
```

---

## 🗂️ 项目结构

```
materialcraft/
├── backend/                    # 后端服务
│   ├── app/
│   │   ├── api/               # API 路由
│   │   ├── core/              # 配置、安全、日志
│   │   ├── models/            # 数据库模型
│   │   ├── schemas/           # Pydantic 数据校验
│   │   ├── services/          # 业务逻辑
│   │   │   ├── crawler.py     # 采集服务
│   │   │   ├── material.py    # 素材服务
│   │   │   └── editor.py      # 混剪引擎
│   │   └── tasks.py           # Celery 异步任务
│   ├── scripts/               # 采集脚本
│   ├── tests/                 # 测试用例
│   ├── Dockerfile
│   ├── requirements.txt
│   └── main.py                # 应用入口
│
├── frontend/                   # 前端应用
│   ├── src/
│   │   ├── components/        # 组件
│   │   ├── pages/             # 页面
│   │   ├── services/          # API 封装
│   │   └── stores/            # 状态管理
│   ├── Dockerfile
│   └── package.json
│
├── worker/                     # Celery Worker（渲染节点）
│   ├── Dockerfile
│   └── entrypoint.sh
│
├── docker-compose.yml          # 编排配置
├── .env.example                # 环境变量模板
├── nginx.conf                  # Nginx 配置
└── README.md                   # 本文档
```

---

## ⚙️ 配置说明

### 环境变量 (.env)

```env
# 应用配置
APP_NAME=MaterialCraft
DEBUG=false
SECRET_KEY=your-secret-key-here

# 数据库
DATABASE_URL=postgresql://user:pass@postgres:5432/materialcraft

# Redis
REDIS_URL=redis://redis:6379/0

# MinIO
MINIO_ENDPOINT=minio:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=materials

# Elasticsearch
ES_HOST=elasticsearch:9200

# AI 服务（可选）
OPENAI_API_KEY=sk-xxx
OPENAI_BASE_URL=https://api.openai.com/v1

# 采集配置
CRAWL_PROXY_POOL=http://proxy-pool:5010  # 代理池地址（可选）
CRAWL_MAX_CONCURRENT=5                    # 并发下载数
```

---

## 🧪 测试

```bash
# 后端单元测试
cd backend
pytest tests/ -v --cov=app

# 集成测试（需要启动所有服务）
docker-compose -f docker-compose.test.yml up --abort-on-container-exit

# 前端测试
cd frontend
npm run test
```

---

## 🤝 贡献指南

我们欢迎所有形式的贡献！

### 提交 Issue

- 🐛 **Bug 报告**：描述复现步骤、期望行为、实际行为
- ✨ **功能建议**：描述使用场景和预期效果
- 📖 **文档改进**：指出错误或缺失的内容

### 提交 PR

1. Fork 本仓库
2. 创建功能分支：`git checkout -b feature/your-feature`
3. 提交更改：`git commit -m 'feat: add some feature'`
4. 推送分支：`git push origin feature/your-feature`
5. 创建 Pull Request

### 代码规范

- Python 遵循 [PEP 8](https://peps.python.org/pep-0008/)，使用 Black 格式化
- 提交信息遵循 [Conventional Commits](https://www.conventionalcommits.org/)
- 所有 API 变更需更新文档和测试

---

## 📜 开源协议

本项目基于 [MIT License](LICENSE) 开源。

```
MIT License

Copyright (c) 2026 MaterialCraft Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 🙏 致谢

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - 强大的视频下载工具
- [FFmpeg](https://ffmpeg.org/) - 音视频处理基石
- [FastAPI](https://fastapi.tiangolo.com/) - 现代 Python Web 框架
- [Celery](https://docs.celeryq.dev/) - 分布式任务队列
- [MinIO](https://min.io/) - 高性能对象存储

---

## 📮 联系我们

- 📧 Email: contact@materialcraft.dev
- 💬 Discord: [加入社区](https://discord.gg/materialcraft)
- 🐦 Twitter: [@MaterialCraft](https://twitter.com/MaterialCraft)
- 📖 文档: [https://docs.materialcraft.dev](https://docs.materialcraft.dev)

---

<div align="center">

**如果这个项目对你有帮助，请给我们一个 ⭐ Star！**

</div>
