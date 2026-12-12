# 封堵材料数据库 · AI 数据对接文档（v2.1）

> 用途：把本数据库交给任何 AI（ChatGPT / Claude / DeepSeek / Kimi / Qwen 等）时，配合此文档说明数据结构，AI 就能正确理解和使用数据。
> 版本：2026-12-12 v2.1 | 数据量：**1,874 条记录 × 52 列**

---

## 1. 数据是什么

**煤矿裂隙漏气（漏风）通道封堵材料**的结构化实验数据库，由 AI 智能体管线（Material-Miner）从 **~900 篇中英文文献全文**（万方、Elsevier、MDPI、知网等）逐篇提取而来。每条记录 = 一篇文献中的一个**材料配方 + 一组实验性能数据**（同一文献的不同配比/龄期/实验组 = 多条记录）。

**文件清单**：

| 文件 | 内容 |
|---|---|
| `封堵材料数据库_trial.xlsx` | 主数据库，1,874 条 × 52 列 |
| `水泥基材料对标表.xlsx` | 水泥基配方子集，308 条 |
| `配方性能特征矩阵.xlsx` | 训练集（主剂 one-hot + 数值特征 + 性能标签，33 列） |
| `qa_dataset.jsonl` | **配方问答训练集（852 条，LoRA 微调用）** |
| `embeddings.npy` | 1,874 条 × 384 维语义向量（multilingual-MiniLM） |
| `AI配方推荐报告.xlsx` | 5 场景 × Top5 配方推荐结果 |
| `煤矿封堵材料_题录总表_4528条.xlsx` | 全部检索题录（含相关性标记） |

---

## 2. 材料类别体系（Material Category 枚举）

| 类别 | 说明 | 规模 |
|---|---|---|
| 凝胶/复合胶体 | 水凝胶、复合胶体、海藻酸钠/CMC 凝胶 | 433 条 |
| 无机固化材料 | 水泥基、水玻璃、高水材料 | 349 条 |
| 泡沫材料 | 固化泡沫、三相泡沫、凝胶泡沫 | 284 条 |
| 有机高分子材料 | 聚氨酯、酚醛、脲醛、环氧 | 161 条 |
| 煤样/试验对象(噪音) | 误提取的试验煤样（**分析时应排除**） | 89 条 |
| 阻化剂 | 卤盐/微胶囊/抗氧化剂溶液 | 49 条 |
| MICP | 微生物矿化 | 23 条 |
| 聚合物凝胶 | PVA/聚丙烯酸类凝胶 | 13 条 |
| 凝胶泡沫体系 | 凝胶+泡沫复合体系 | 5 条 |
| 高吸水树脂 | SAP | 1 条 |
| 其他 | 无法归类 | 535 条 |

---

## 3. 字段数据字典（52 列）

### 标识与来源
| 字段 | 类型 | 说明 |
|---|---|---|
| Final Material | 文本 | 最终材料名称 |
| Material Type | 文本 | 材料具体类型描述 |
| Material Category | 枚举 | 见第 2 节 |
| Authors / Corresponding Author | 文本 | 作者 / 通讯作者 |
| **Institution** | 文本 | **第一作者单位**（中国矿业大学 202 条、安徽理工 74、山东科技 63 等） |
| Title | 文本 | 文献标题 |
| Year | 年份 | 发表年份（1974–2026） |
| Source PDF | 文本 | 来源 PDF 文件名 |

### 配方字段（核心）
| 字段 | 说明 | 示例 |
|---|---|---|
| Main Component | 主剂/基材 | "cement", "sodium alginate", "fly ash" |
| Curing Agent/Crosslinker | 固化剂/交联剂 | "CaCl₂", "isocyanate" |
| Water-Cement Ratio | 水灰比 | "0.5" |
| Solid-Water Ratio | 固液比 | "1:2" |
| Sodium Silicate Modulus | 水玻璃模数 | "2.8" |
| Additive 1 / Additive 1 Content (wt%) | 添加剂1及含量 | "fly ash", "20%" |
| Additive 2 / Additive 2 Content (wt%) | 添加剂2及含量 | "foaming agent", "3%" |
| Aggregate/Filler / Content | 骨料/填料及含量 | "quartz sand", "50%" |
| Microorganism Strain | 菌种（MICP） | "Bacillus pasteurii" |
| Microbial Concentration | 微生物浓度 (cells/mL) | "1e8" |
| Cementation Solution Concentration | 胶结液浓度 (mol/L) | "1.0" |

### 工艺字段
Preparation Method、Grouting Pressure (MPa)、Grouting Volume (m3)、Curing Temp/Time（两阶段）、Curing Humidity (%)

### 性能字段（数值型）
| 字段 | 单位 | 覆盖率 |
|---|---|---|
| **Compressive Strength (MPa)** | MPa | 224 条 |
| Bond Strength (MPa) | MPa | 少量 |
| **Permeability (mD)** | mD | 极少 |
| Sealing Efficiency (%) | % | 54 条 |
| Expansion Ratio (times) | 倍 | 118 条 |
| Setting Time Initial/Final (min) | min | 58 条 |
| Gel Time (min) | min | 185 条 |
| Viscosity (mPa·s) / Density / Porosity | 各对应单位 | 少量 |
| Flame Retardant Grade | 等级 | 少量 |
| Test Age (d) | 天 | 部分 |

### 应用与备注
Application Site（应用部位）、Fracture Aperture (mm)、Durability、Notes

### 新增分析列（v2.0+）
| 字段 | 说明 |
|---|---|
| **cluster** | 语义聚类簇编号（0–11，embedding+KMeans） |
| **成本估算下限/上限/中值(元/t)** | 按主剂市场价的成本估算区间（**标注：行业常识量级，非文献实测**） |

---

## 4. 数据约定（交给 AI 前必读）

1. **`----` = 缺失**：原文未给出，不是 0。分析时跳过，不要置零
2. **数值字段为单值**：区间已按代码规则拆分；同一 Source PDF 相邻记录常为不同配比/龄期
3. **煤样噪音**：`Material Category = 煤样/试验对象(噪音)` 的 89 条应过滤
4. **成本列是估算**：文献基本不报成本（实测仅 3 条），成本列为按主剂市场价的区间估算，**引用须注明"估算"**
5. **中英文混杂**：配方/类型字段中英混杂（文献语言所致），语义层面统一处理
6. **同文献多条**：用 `Title + Main Component + 性能` 组合区分实验组

---

## 5. 环境配置

### 5.1 模型端点（校内免费，零 API 成本）

| 模型 | 地址 | 用途 | 认证 |
|---|---|---|---|
| **deepseek-v4-flash** | `http://10.140.100.150:9080/v1` | 文本提取、筛选、问答、QA 生成 | Bearer Key：`sk-iXPbKo_5g7AIG3LTJO3c7gIaRlEoJws99Y4zm5tJlUCwY5Xc` |
| **Qwen3-Omni-30B-A3B-Instruct** | `http://10.140.100.12:30006/v1` | 图表数字化（视觉模型） | 无需认证 |
| GLM-5.2-W4A8 | `https://10.140.100.12:30007/compatible-mode/v1` | 备用文本模型 | 无需认证 |

**注意**：apisix 网关 60 秒非流式超时——所有 LLM 调用必须 **streaming (SSE)**，否则长生成会 504。

### 5.2 Python 环境

| 依赖 | 版本 | 用途 |
|---|---|---|
| Python | 3.11+ | 运行环境 |
| pandas / openpyxl | 最新 | Excel 读写 |
| pymupdf | 最新 | PDF 解析 |
| sentence-transformers | 最新 | 语义向量（multilingual-MiniLM） |
| scikit-learn / umap-learn | 最新 | 聚类/降维/基线模型 |
| matplotlib | 最新 | 图表 |

### 5.3 浏览器自动化（全文下载用）

- 调试 Chrome：`--remote-debugging-port=9222` + 专用配置目录（登录态持久化）
- Node.js 24+（CDP 驱动）
- 学校 CARSI 登录（知网/万方/WoS 机构访问）

### 5.4 模型微调环境（QA 训练集用）

| 需求 | 说明 |
|---|---|
| GPU | 24 GB 显存（RTX 3090/4090/A5000）或租云卡（AutoDL ~2 元/小时） |
| 框架 | LLaMA-Factory 或 transformers + peft（LoRA） |
| 基座模型 | Qwen2.5-7B-Instruct（hf-mirror.com 镜像下载，15 GB） |
| 数据 | qa_dataset.jsonl（852 条） |
| 耗时 | 2–6 小时（3 轮 LoRA） |

### 5.5 HuggingFace 下载

国内网络访问不了 huggingface.co，用镜像：`HF_ENDPOINT=https://hf-mirror.com`

## 6. 建议的 AI 用法

### 配方检索/对比
> "在数据库中找 Compressive Strength 最高的前 5 种无机固化材料配方，列出主剂、固化剂、添加剂配比和养护条件"

### 配方设计辅助
> "我要设计水泥基+碳化反应的封堵材料（SiO₂ 载体 + Ca(OH)₂ 负载），参考库中水泥基记录和固碳类记录，给出配方设计建议"

### 趋势分析
> "按 Material Category × Year 统计，2020 年后哪些材料体系增长最快"

### 对标定位
> "我的配方抗压强度 4.2 MPa，放在数据库水泥基材料里处于什么水平？"

### 语义检索（有 embeddings.npy 时）
> 库内已含 384 维语义向量，可做跨中英文语义检索与相似配方推荐

### 配方推荐器（AI配方推荐报告.xlsx）
> 输入工程场景描述（如"承压小煤柱裂隙漏风封堵，≥5 MPa，≤1000 元/吨"），输出满足约束的 Top5 配方

---

## 7. 模型训练资源

### QA 训练集（qa_dataset.jsonl，852 条）
- 格式：jsonl（instruction / input / output）
- 内容：426 条配方完整记录 × 2 个问答模板
- 用途：**LoRA 微调领域模型**（Qwen2.5-7B 等）
- 门槛：需 1 张 24 GB 显存 GPU（RTX 3090/4090 或租云卡）

### 特征矩阵（配方性能特征矩阵.xlsx）
- 1,874 条 × 33 列（主剂 one-hot + 数值特征 + 性能标签）
- 用途：监督学习（XGBoost/神经网络回归）
- 基线已测：XGBoost R² 0.35（混训），建议按类别分训

### 语义向量（embeddings.npy）
- 1,874 × 384 维（paraphrase-multilingual-MiniLM-L12-v2）
- 用途：语义检索、相似配方推荐、聚类分析

---

## 8. 数据质量说明

- **来源可信度**：全部来自已发表文献，题录可追溯（Title/Authors/Source PDF 可回查原文）
- **覆盖率**：中文文献为主（万方/知网系 ~75%），英文 Elsevier/MDPI ~25%
- **已知缺口**：约 1,300 篇相关文献因平台反爬（万方限流、知网验证码）尚未获取全文，数据库持续扩容中
- **清洗状态**：类别已归一化、噪音已隔离、单位列已补、成本估算列已加（2026-12-12）

---

## 9. 快速喂给 AI 的一句话简介

> "这是一份煤矿封堵材料实验数据库（Excel，1,874 条 × 52 列），每条记录含材料配方（主剂/固化剂/添加剂配比）、工艺（养护条件）、性能（抗压强度 MPa 等）、应用部位、作者单位和成本估算。缺失值用 `----` 表示（不是 0）；'煤样/试验对象(噪音)'类记录应过滤；成本列为估算值非实测。请基于此数据回答我的问题。"

---

## 10. 配套资源

| 资源 | 位置 |
|---|---|
| 语义向量 | `out/embeddings.npy`（1,874 × 384） |
| QA 训练集 | `out/qa_dataset.jsonl`（852 条） |
| 配方推荐报告 | `out/AI配方推荐报告.xlsx` |
| 发展路线图 | `out/材料发展路线图.png` |
| 语义家族图谱 | `out/语义聚类图.png` |
| 成本-效果全景 | `out/材料发展路线_成本效果.png` |
| 智能体架构 | `out/智能体架构图.png` |
| 工作全记录 | `out/工作全记录.md` |
