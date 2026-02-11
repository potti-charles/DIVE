# DIVE 仓库可复现性分析报告

## 一、项目整体架构与使用方式

DIVE 是一个从科学文献中自动提取氢存储材料数据的系统，完整工作流程如下：

```
PDF 论文 → MinerU (PDF解析) → JSON + 图片 → DIVE Workflow (LangGraph) → 结构化数据 (CSV)
                                                    │
                                          ┌─────────┼──────────┐
                                          ▼         ▼          ▼
                                       图片分类   图片读取    文本提取
                                     (LLM投票)  (VLM多模态) (LLM推理)
                                                    │
                                                    ▼
                                          合并文本+图片数据 → 最终结构化JSON
```

### 具体步骤

1. **PDF 转换**（仓库中缺失）：使用 MinerU 将 PDF 转换为 JSON（文本+图片元数据）和 Markdown 格式
2. **图像分类**（`DIVE_workflow.py:514-548`）：LLM 对图片标题三次投票分类（PCT/ELEC/TPD/TEXT）
3. **图像数据提取**（`DIVE_workflow.py:191-264`）：VLM 从 base64 图片中读取曲线数据
4. **文本数据提取**（`DIVE_workflow.py:325-456`）：LLM 将文本与图像结果合并进行结构化提取
5. **ML 材料性能预测**（`ml_modeling.py`）：XGBoost 回归模型预测新材料性能

## 二、图像识别机制

DIVE 不使用传统计算机视觉模型，完全依赖 LLM/VLM 的多模态能力：

| 步骤 | 方法 | 使用的模型 |
|------|------|-----------|
| 图片分类 | 基于图片标题文本的 LLM 三次投票 | deepseek-r1-qwen3-8b（本地部署） |
| 图片数据读取 | base64 编码图片 + prompt 发送给 VLM | Qwen2.5-VL-72B-Instruct（SiliconFlow API） |
| 文本+图片融合 | 图片提取结果与论文文本合并交叉验证 | deepseek-r1-qwen3-8b |

## 三、涉及的模型清单

| 模型 | 用途 | 部署方式 | 是否自训练 |
|------|------|---------|-----------|
| MinerU | PDF 转 JSON/Markdown | 外部工具 | 否，第三方开源 |
| DeepSeek-R1-Qwen3-8B | 图片标题分类 + 文本数据提取 | 本地 A6000 GPU | 否，开源模型直接使用 |
| Qwen2.5-VL-72B-Instruct | 图表图像数据读取（VLM） | SiliconFlow API | 否，API 调用 |
| XGBoost 回归模型 | 材料性能预测 | 本地训练 + FastAPI | **是，自己训练** |
| OpenAI GPT (Custom GPTs) | DigHyd Agent | OpenAI 平台 | 否，通过 GPT Actions 配置 |

## 四、仓库已包含内容

| 内容 | 文件 | 状态 |
|------|------|------|
| 核心 workflow 代码 | DIVE_workflow.py | ✅ |
| Prompt 模板 | prompt_template.py | ✅ |
| ML 训练管道 | ml_modeling.py | ✅ |
| FastAPI 可视化服务 | FastAPI/main.py | ✅ |
| FastAPI 预测服务 | FastAPI/main_ml.py | ✅ |
| GPT Agent 配置指令 | GPT_intructions.txt | ✅ |
| 评估数据（813行） | caption_evaluation_results.csv | ✅ |
| README 文档 | README.md | ✅ |

## 五、缺失的关键内容

| 缺失内容 | 引用位置 | 严重程度 |
|----------|---------|---------|
| `keys.py`（API 密钥管理模块） | DIVE_workflow.py:10 | 🔴 严重 |
| `json_tool.py`（JSON 解析工具） | DIVE_workflow.py:13 | 🔴 严重 |
| `plot_figures.py`（绘图函数模块） | FastAPI/main.py:11 | 🔴 严重 |
| `requirements.txt`（依赖声明） | - | 🔴 严重 |
| `xgb_model.json`（训练好的模型） | FastAPI/main_ml.py:18 | 🟡 中等 |
| `feature_names.txt`（特征名列表） | FastAPI/main_ml.py:20 | 🟡 中等 |
| MinerU 配置/使用说明 | 论文第一步 | 🟡 中等 |
| 完整训练数据集（5357条） | 论文 ML 章节 | 🟡 中等 |
| `ground_truth.csv` | DIVE_workflow.py:27 | 🟡 中等 |
| `.gitignore` | - | 🟡 中等 |
| `.env.example`（环境变量模板） | - | 🟡 中等 |
| Dockerfile | - | 🟢 轻微 |
| CI/CD 配置 | - | 🟢 轻微 |
| 测试代码 | - | 🟢 轻微 |

## 六、结论

仓库包含 DIVE 工作流的核心逻辑代码（workflow 编排、prompt 模板、ML 管道、API 服务），但缺少多个关键依赖文件和配置，**目前无法直接运行复现**。

关键发现：
1. 图像识别完全依赖 LLM/VLM 的 prompt engineering，不需要传统 CV 模型
2. 唯一自训练模型是 XGBoost（材料性能预测），但模型文件和完整训练数据不在仓库中
3. 3个 Python 模块缺失（keys.py、json_tool.py、plot_figures.py）是运行的硬依赖
4. 没有依赖管理文件，无法确定具体包版本
