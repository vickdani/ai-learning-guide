# 🛠️ AI 学习工具箱

> 实用工具和资源，助力 AI 学习之旅

---

## 一、编程环境

### Python 环境

#### 方式一：Anaconda（推荐新手）
- 一键安装 Python + 常用库
- 包管理器 conda
- 虚拟环境管理
- 下载：https://www.anaconda.com/

#### 方式二：Miniconda（轻量级）
- 只安装 conda 和 Python
- 需要什么装什么
- 更节省空间

#### 方式三：官方 Python + pip
- 最轻量
- 需要自己配置
- 适合有经验的开发者

### 常用库安装

```bash
# 数据处理
pip install numpy pandas matplotlib

# 机器学习
pip install scikit-learn

# 深度学习
pip install torch  # 或 tensorflow

# 大模型开发
pip install openai langchain transformers

# 其他工具
pip install jupyter notebook
```

### 开发工具

#### VS Code（推荐）
- 免费、轻量、插件丰富
- Python 扩展：代码补全、调试
- Jupyter 扩展：运行 notebook
- Git 集成：版本控制

#### PyCharm
- 专业 Python IDE
- 功能强大
- 社区版免费

#### Jupyter Notebook
- 交互式编程环境
- 边写代码边看结果
- 适合学习和实验

---

## 二、AI 平台和服务

### 大模型 API

#### OpenAI
- GPT-4、GPT-3.5
- DALL-E（图像生成）
- Whisper（语音识别）
- 官网：https://openai.com/

#### 国产大模型
| 平台 | 模型 | 特点 |
|------|------|------|
| 百度 | 文心一言 | 中文能力强 |
| 阿里 | 通义千问 | 多模态支持 |
| 智谱 | ChatGLM | 开源可私有化 |
| 月之暗面 | Kimi | 长文本处理 |
| DeepSeek | DeepSeek | 开源、代码能力强 |

### 云计算平台

#### Google Colab
- 免费 GPU/TPU
- Jupyter 环境
- Google Drive 集成
- 适合学习和实验

#### Kaggle
- 数据科学竞赛平台
- 免费计算资源
- 大量数据集和代码
- 学习社区

#### Hugging Face
- 模型托管平台
- 数据集仓库
- Transformers 库
- AI 社区

---

## 三、本地大模型工具

### Ollama
- 本地运行大模型
- 支持 Llama、Qwen、DeepSeek 等
- 简单命令行操作
- 官网：https://ollama.ai/

**常用命令**：
```bash
# 安装模型
ollama pull llama2

# 运行对话
ollama run llama2

# 查看已安装模型
ollama list
```

### LM Studio
- 图形界面本地大模型
- 支持多种模型格式
- 可调节参数
- 适合非程序员使用

### LocalAI
- OpenAI API 兼容
- 本地部署
- 支持多种模型

---

## 四、AI 应用开发框架

### LangChain
- LLM 应用开发框架
- 支持 RAG、Agent 等
- 丰富的集成

**快速开始**：
```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

# 定义提示模板
template = "给我讲一个关于{topic}的笑话"
prompt = PromptTemplate(template=template, input_variables=["topic"])

# 创建链
llm = OpenAI(temperature=0.9)
chain = LLMChain(llm=llm, prompt=prompt)

# 运行
result = chain.run("程序员")
print(result)
```

### LlamaIndex
- 数据索引框架
- 专注于 RAG 应用
- 支持多种数据源

### Hugging Face Transformers
- 预训练模型库
- 支持几乎所有主流模型
- NLP、CV、多模态

**示例**：
```python
from transformers import pipeline

# 文本生成
generator = pipeline('text-generation', model='gpt2')
result = generator("Hello, I am a language model", max_length=50)

# 情感分析
classifier = pipeline('sentiment-analysis')
result = classifier("I love learning AI!")
```

---

## 五、学习资源

### 在线课程

#### 英文课程
- **Coursera - Machine Learning**：Andrew Ng 经典课程
- **fast.ai**：实践导向的深度学习课程
- **Stanford CS231n**：计算机视觉
- **Stanford CS224n**：自然语言处理

#### 中文课程
- **吴恩达机器学习**：B站有中文字幕版
- **李沐动手学深度学习**：配套教材 d2l.ai
- **周志华机器学习**：南大课程视频

### 书籍推荐

#### 入门级
- 《Python编程：从入门到实践》
- 《机器学习实战》
- 《深度学习入门》（鱼书）

#### 进阶级
- 《机器学习》（西瓜书）
- 《深度学习》（花书）
- 《统计学习方法》

#### 实战级
- 《Python深度学习》
- 《动手学深度学习》
- 《机器学习实战：基于Scikit-Learn、Keras和TensorFlow》

### 在线平台

#### 刷题平台
- **LeetCode**：算法练习
- **Kaggle**：数据科学竞赛
- **牛客网**：面试题库

#### 学习社区
- **GitHub**：开源项目学习
- **Stack Overflow**：问题解答
- **知乎/CSDN**：经验分享
- **Discord/微信群**：实时交流

---

## 六、效率工具

### 笔记工具
- **Notion**：全能笔记+数据库
- **Obsidian**：双向链接笔记
- **Typora**：Markdown 编辑器
- **语雀/飞书文档**：在线协作

### 思维导图
- **XMind**：专业思维导图
- **Draw.io**：免费在线绘图
- **Miro**：协作白板

### 代码工具
- **GitHub Copilot**：AI 代码助手
- **ChatGPT/Claude**：代码解释和调试
- **Carbon**：代码截图美化

### 时间管理
- **番茄时钟**：专注工作
- **Trello**：任务看板
- **Notion**：项目规划

---

## 七、实践项目推荐

### 入门级项目

#### 1. 数据可视化
- 技术：Python + Matplotlib/Seaborn
- 数据：公开数据集（如房价、天气）
- 目标：学会数据清洗和可视化

#### 2. 聊天机器人
- 技术：大模型 API + Python
- 功能：回答问题、日常聊天
- 目标：学会 API 调用和 Prompt 设计

#### 3. 图像分类
- 技术：PyTorch + CNN
- 数据：MNIST/CIFAR-10
- 目标：理解深度学习训练流程

### 进阶级项目

#### 1. RAG 知识库问答
- 技术：LangChain + 向量数据库
- 功能：基于文档回答问题
- 目标：掌握 RAG 架构

#### 2. 情感分析系统
- 技术：Transformers + Fine-tuning
- 功能：分析文本情感倾向
- 目标：学会模型微调

#### 3. AI Agent
- 技术：LangChain Agent + Tools
- 功能：自动执行任务
- 目标：理解 Agent 架构

### 高级项目

#### 1. 多模态应用
- 技术：GPT-4V / LLaVA
- 功能：图像理解 + 文本生成
- 目标：掌握多模态开发

#### 2. 推荐系统
- 技术：协同过滤 + 深度学习
- 功能：个性化推荐
- 目标：理解推荐算法

#### 3. AI 产品开发
- 技术：前后端 + AI 模型
- 功能：完整的应用
- 目标：产品思维 + 工程能力

---

## 八、学习建议

### 每日学习流程

**早上（1小时）**：
- 学习新知识
- 看教程、读文档

**下午（1-2小时）**：
- 动手实践
- 写代码、做项目

**晚上（30分钟）**：
- 复习总结
- 整理笔记

### 每周学习计划

- **周一到周五**：学习 + 练习
- **周六**：项目实战
- **周日**：复习 + 规划下周

### 学习记录

建议记录以下内容：
- 每天学了什么
- 遇到的问题和解决方法
- 代码和项目链接
- 下一步计划

---

> 💡 工具是手段，不是目的。选择适合自己的工具，不要花太多时间折腾工具本身，把精力放在学习和实践上！
