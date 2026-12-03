# GenAI 支持的课堂学习投入学习分析（多模态表里诊断 + Dify + IB-GRPO）

> **课程项目**：2026级《教育大数据与学习分析技术》综合项目  
> **研究主题**：基于多模态表里诊断与 IB-GRPO 多目标对齐的课堂学习投入 GenAI 学习分析研究  
> **技术路线**：公开多模态数据集（视觉/眼动 + 生理 EEG/PPG/EDA）→ 传统 ML 基线 → Dify 多智能体与 `Q-S` 知识库工作流 → Colab Pro 本地 7B 模型 **IB-GRPO** 多目标强化对齐 → 人工编码与专家盲评验证

---

## 📌 项目实时进度看板（供组员同步）

- [x] **第 1 关（即将通关）**：确定研究设计、四象限表里编码手册、教育护栏清单与统一 JSON 协议
  - [x] 选定公开数据集：**EduGage**（ACM IMWUT 2026, `arXiv:2605.01238`, Figshare DOI: `10.6084/m9.figshare.32145994`）
  - [ ] 在 Colab Pro 运行 [`notebooks/00_edugage_download_and_explore.ipynb`](notebooks/00_edugage_download_and_explore.ipynb) 拉取并查看数据结构
- [ ] **第 2 关**：多模态数据清洗与基线归一化、双人人工编码（算 Kappa）、传统 ML 基线（RF / XGBoost / SVM）
- [ ] **第 3 关**：构建 `Q-S` 知识卡片库与 Dify 网页版 3-Agent 诊断工作流（跑通 Prompt + RAG 基线）
- [ ] **第 4 关**：Colab Pro 上完成 Qwen2.5-7B 微调对比（`SFT → DPO → 标量GRPO → IB-GRPO`）
- [ ] **第 5 关**：微调模型接回 Dify 演示、教师/专家盲评（NASA-TLX）与时序可视化
- [ ] **第 6 关**：撰写个人综合研究报告与 7 项支撑材料规范归档（截止：2027-01-25）

---

## 📂 目录结构说明（对应作业 7 项支撑材料）

```text
genai_engagement_project/
├── docs/                   # 研究设计、四象限编码手册、教育护栏清单、分工表（材料 #1 #2 #4）
├── data/
│   ├── raw/                # 原始公开数据集（不上传大文件，仅本地/Google Drive 存放）
│   ├── processed/          # 脱敏处理后的标准特征窗口 CSV/JSON（材料 #3）
│   └── annotations/        # 双人人工编码表、Kappa 验证表、微调集划分（材料 #3 #7）
├── src/                    # 数据清洗与传统 ML 基线脚本（材料 #6）
├── notebooks/              # Colab Pro 可直接打开运行的微调与实验 Notebook（材料 #6）
├── dify/                   # Dify 工作流 DSL(.yml)、Prompt、Q-S 知识库与输出样例（材料 #5）
└── eval/                   # 专家/教师盲评表、统计检验脚本与可视化图表（材料 #7）
```

---

## 📖 核心文档入口

- [项目总览与 6 关通关手册](docs/00_项目总览与通关手册.md)
- [第 1 关：研究设计、四象限表里编码手册与教育护栏规范](docs/01_研究设计与编码手册.md)

---

## ⚠️ 隐私与仓库规范提醒

1. 本仓库仅托管**代码、文档、Dify 配置、Prompt、脱敏后的小规模特征表及统计图表**；
2. 原始大型数据集（`data/raw/`）、模型权重（`*.safetensors` / `*.bin`）与 API 密钥（`.env`）均已通过 `.gitignore` 自动忽略，**严禁上传任何含真实人脸原图或敏感密钥的文件**。
