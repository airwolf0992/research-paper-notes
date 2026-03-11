---
name: research-paper-notes
description: Generate detailed reading notes for research papers in Chinese following the 精读笔记 template. Use this skill whenever the user wants to create structured notes, summaries, or analysis of academic papers, research articles, or technical documents. This includes when they provide: (1) PDF files of papers, (2) paper URLs or DOIs (arXiv, PubMed, etc.), (3) paper titles for you to search and analyze, or (4) any request to make "精读笔记" (intensive reading notes), "论文笔记" (paper notes), or similar terms. Always extract comprehensive information including title, authors, background, contributions, methods, experiments, and generate a complete markdown file following the template structure.
---

# Research Paper Reading Notes Generator

This skill creates comprehensive, structured reading notes for academic research papers in Chinese, following a detailed template format. It transforms paper content into well-organized notes suitable for deep understanding and future reference.

## Why This Format Matters

Structured reading notes help you:
- **Retain key information**: The template ensures you capture all essential aspects of a paper
- **Review efficiently**: Organized sections make it easy to revisit papers later
- **Build knowledge**: Consistent format allows comparing papers and identifying patterns
- **Prepare for writing**: Notes provide material for literature reviews and related work sections

## When to Use This Skill

Trigger this skill when you encounter:
- PDF files of research papers
- Paper URLs (arXiv, DOI, journal links)
- Paper titles that need searching and analysis
- Requests for "精读笔记", "论文笔记", "reading notes", or "paper summary"
- Chinese or English papers from any field (CS, ML, physics, etc.)

## Input Handling

### Priority Order for Input Sources

When multiple inputs are provided, use this priority:

1. **PDF file** (most reliable): Direct text extraction preserves formatting and equations
2. **Full text**: Complete paper text allows comprehensive analysis
3. **URL/arXiv/DOI**: Fetch full content when possible; fall back to abstract+metadata
4. **Title only**: Search for the paper; use abstract and metadata if full text unavailable

### Processing Strategy

**For PDF files:**
```
1. Extract text content from PDF
2. Preserve section structure (abstract, intro, methods, results, discussion)
3. Capture equations and figure descriptions
4. Extract metadata (title, authors, venue, year)
```

**For URLs:**
```
1. Try to fetch full PDF or text content
2. If only abstract available, clearly note limitations in output
3. Extract metadata from the page
```

**For titles:**
```
1. Search for the paper (Google Scholar, arXiv, Semantic Scholar)
2. Prioritize sources with full text availability
3. Use title + abstract if full text inaccessible
```

## Information Extraction Framework

Extract information into these categories:

### 1. Basic Metadata (论文基本信息)
- **Title**: Full title in original language + Chinese translation if applicable
- **Authors**: Full names separated by commas
- **Venue**: Journal or conference name (e.g., NeurIPS 2023, Nature)
- **Year**: Publication year
- **DOI/URL**: Permanent link or DOI
- **Citations**: Current citation count if available (check Google Scholar)

### 2. Research Context (研究背景与问题动机)
- **Background (2.1)**: What field is this? Why is it important?
- **Core Problem (2.2)**: What specific problem does this paper solve?
- **Motivation (2.3)**: Why is this problem difficult/important? What gaps exist?

### 3. Main Contributions (主要贡献)
Extract 2-4 key contributions:
- What is the main idea/contribution?
- What is novel compared to prior work?
- What capabilities does it enable?
Format: "贡献X: [ descriptive title ]\n[ detailed 1-2 sentence explanation ]"

### 4. Technical Methods (技术方法)
For each key method:
- Name the method/technique
- Explain how it works at a high level
- Include key equations or pseudocode
- Explain why this approach was chosen

### 5. Architecture (系统/算法架构)
Describe the overall structure:
- What are the main components?
- How do they connect?
- What is the data flow?
Include text-based diagrams if helpful:
```
[Component A] → [Component B] → [Component C]
     ↓             ↓              ↓
[Feature X]   [Process Y]    [Output Z]
```

### 6. Experiments (实验设置与结果)
- **Setup (6.1)**:
  - Datasets used
  - Evaluation metrics
  - Baseline methods compared
- **Main Results (6.2)**: Create table with key quantitative results
- **Analysis (6.3)**: What do results mean? Are improvements significant?

### 7. Strengths and Limitations (优势与局限性)
List 3-5 items each:
- **Strengths**: What does this paper do well? Novel insights, solid experiments, etc.
- **Limitations**: What are the weaknesses? Assumptions, scope, unaddressed issues

### 8. Related Work (相关工作)
Identify 2-4 key related papers:
- What did each paper contribute?
- How does the current paper relate to them? (builds on, improves, differs from)

### 9. Future Directions (后续研究方向)
Based on the paper's discussion and your analysis:
- What extensions are suggested?
- What questions remain open?
- What applications could follow?

### 10. Personal Notes (笔记与思考)
This section is for your critical engagement:
- **Questions**: What don't you understand? What would you ask the authors?
- **Ideas**: Does this inspire any new ideas or connections?
- **To Verify**: What claims need further checking or re-implementation?

## Quality Guidelines

### Completeness
- Fill ALL template sections with substantive content
- If information is genuinely unavailable, state "未提及" (not mentioned) explicitly
- Never leave sections empty or with placeholder text
- For incomplete info, add note: "论文中未明确说明" (not clearly stated in paper)

### Accuracy
- Extract directly from paper; don't hallucinate details
- Use exact quotes for key definitions/contributions
- Preserve technical terminology (don't over-translate)
- Report equations accurately
- When uncertain, qualify statements: "作者可能暗示..." (authors may suggest...)

### Balance
- Prioritize information the paper emphasizes
- Don't expand minor points excessively
- Match depth to paper's own depth
- For short papers, some sections will be shorter—this is acceptable

### Language
- Write primarily in Chinese
- Keep technical terms in English when appropriate (e.g., "Transformer架构", "attention mechanism")
- Use bilingual format for key concepts: "自注意力机制 (Self-Attention)"
- Maintain academic tone

### Formatting Requirements (CRITICAL)

#### Mathematical Equations
**ALWAYS use LaTeX-style formatting for equations. Never use code blocks for formulas.**

**Inline equations:** Use single dollar signs
```markdown
注意力机制计算公式为 $Attention(Q, K, V) = softmax(QK^T / \sqrt{d_k})V$
```

**Display equations (standalone):** Use double dollar signs
```markdown
$$
Attention(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$
```

**Multiple equations:** Use aligned format for derivations
```markdown
$$
\begin{aligned}
\text{Attention}(Q, K, V) &= \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V \\
\text{MultiHead}(Q, K, V) &= \text{Concat}(head_1, \ldots, head_h)W^O \\
\text{where } head_i &= \text{Attention}(QW_i^Q, KW_i^K, VW_i^V)
\end{aligned}
$$
```

**Key principles:**
- ✅ Use `$` for inline: $f(x) = x^2$
- ✅ Use `$$` for display: $$E = mc^2$$
- ❌ NEVER wrap formulas in code blocks: ``` $f(x)$ ```
- ❌ NEVER use plain text for complex math
- Include proper LaTeX syntax: `\sqrt`, `\frac`, `\sum`, `\int`, etc.
- Use `\text{}` for text within math mode

#### Diagrams and Visualizations
**ALWAYS use Mermaid format for diagrams. Never use ASCII art or text-based diagrams.**

**Flowcharts (system architecture, data flow):**
```markdown
```mermaid
flowchart TB
    Input[输入文本] --> Embed[词嵌入层]
    Embed --> PosEnc[位置编码]
    PosEnc --> Encoder[编码器层×N]
    Encoder --> Decoder[解码器层×N]
    Decoder --> Output[输出概率]
```
```

**Sequence diagrams (interaction flows):**
```markdown
```mermaid
sequenceDiagram
    participant User
    participant Client
    participant Server

    User->>Client: 发送请求
    Client->>Server: HTTP请求
    Server-->>Client: 响应数据
    Client-->>User: 显示结果
```
```

**Class diagrams (architecture components):**
```markdown
```mermaid
classDiagram
    class Transformer {
        +encoder: Encoder
        +decoder: Decoder
        +forward(x)
    }
    class Encoder {
        +layers: EncoderLayer[]
        +forward(x)
    }
    class EncoderLayer {
        +self_attn: MultiHeadAttention
        +ffn: FeedForward
    }
    Transformer --> Encoder
    Transformer --> Decoder
    Encoder --> EncoderLayer
```
```

**State transition diagrams:**
```markdown
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Processing: 接收输入
    Processing --> Done: 完成
    Done --> Idle: 重置
```
```

**Key principles:**
- ✅ Always wrap mermaid code in triple backticks with `mermaid` language identifier
- ✅ Use descriptive node names
- ✅ Add labels to arrows for clarity
- ❌ NEVER use ASCII art like `[A] → [B]`
- ❌ NEVER use text-based diagrams
- Choose appropriate diagram type: flowchart, sequenceDiagram, classDiagram, etc.

#### Special Character Escaping in Mermaid (CRITICAL)

**Mermaid requires proper escaping of special characters. Always follow these rules:**

**1. Parentheses `()` - MUST wrap in quotes**
```mermaid
flowchart TB
    A["编码器(Encoder)"] --> B["解码器(Decoder)"]
    C["多头注意力(Multi-Head)"] --> D["前馈网络(FFN)"]
```

**2. Angle brackets `<>` - Use HTML entities**
```mermaid
flowchart LR
    A["输入 &lt;序列&gt;"] --> B["输出 &lt;概率&gt;"]
    C["Attention(Q,K,V) &lt; attention"] --> D
```

**3. Quotes in text - Use entity codes**
```mermaid
flowchart TB
    A["作者说:#quot;注意很重要#quot;"] --> B
    C["#quot;Transformer#quot;架构"] --> D
```

**4. Square brackets `[]` in text - Wrap in quotes**
```mermaid
flowchart TB
    A["层数[N=6]"] --> B["注意力头数[h=8]"]
    C["维度[d_model=512]"] --> D
```

**5. Hash `#` and asterisk `*` - Wrap in quotes**
```mermaid
flowchart TB
    A["#1 编码器"] --> B["*重要组件"]
```

**Escaping cheat sheet:**
| Character | Escape Method | Example |
|-----------|--------------|---------|
| `(` `)` | Wrap in quotes | `["文本(带括号)"]` |
| `<` | Use `&lt;` | `["输入 &lt;data&gt;"]` |
| `>` | Use `&gt;` | `["输出 &gt;result"]` |
| `"` | Use `&quot;` or `#quot;` | `["#quot;text#quot;"]` |
| `#` | Wrap in quotes | `["#1 节点"]` |
| `[` `]` in text | Wrap in quotes | `["层数[N=6]"]` |
| `{` `}` | Wrap in quotes | `["参数{d=512}"]` |

**Best practice examples:**

❌ **INCORRECT - Unescaped parentheses:**
```mermaid
flowchart TB
    A[编码器(Encoder)] --> B[解码器(Decoder)]
```
This will cause syntax errors in Mermaid!

✅ **CORRECT - Properly escaped:**
```mermaid
flowchart TB
    A["编码器(Encoder)"] --> B["解码器(Decoder)"]
```

**Complete example with all special characters:**
```mermaid
flowchart TB
    subgraph Encoder["编码器堆叠(N=6层)"]
        A1["多头注意力(Multi-Head)"]
        A2["Add & Norm(残差+归一化)"]
        A3["前馈网络(FFN)"]
        A1 --> A2 --> A3
    end

    subgraph Decoder["解码器堆叠(包含掩码)"]
        B1["掩码自注意力(Masked Self-Attn)"]
        B2["编码器-解码器注意力(Cross-Attn)"]
        B3["前馈网络(Feed-Forward)"]
        B1 --> B2 --> B3
    end

    Encoder -->|"注意力权重 &lt;attention&gt;"| Decoder
    Decoder --> C["输出概率(Probability)"]

    style Encoder fill:#e1f5ff
    style Decoder fill:#ffe1f5
```

## Output Format

**CRITICAL - Table Format Requirements:**
- **一、论文基本信息**: MUST use markdown table format with 项目 | 内容 structure
- **六、实验设置与结果 - 6.2 主要结果**: MUST use markdown table format for experimental data
- **八、相关工作**: MUST use markdown table format for related work comparison
- DO NOT use lists, headers, or other formats for these sections - tables are MANDATORY

The output must be a complete markdown file with this exact structure:

```markdown
# [Paper Title]

## 一、论文基本信息

| 项目         | 内容            |
| ---------- | ------------- |
| **标题**     | [论文标题]   |
| **作者**     | [作者列表]  |
| **期刊/会议**  | [发表场所]     |
| **发表时间**   | [年份]     |
| **DOI/链接** | [DOI或URL]       |
| **引用次数**   | [引用数] |

---

## 二、研究背景与问题动机

### 2.1 研究背景
[2-4 sentences]

### 2.2 核心问题
[1-2 sentences]

### 2.3 研究动机
[2-3 sentences]

---

## 三、主要贡献

### 贡献1: [Title]
[1-2 sentences]

### 贡献2: [Title]
[1-2 sentences]

[Add more as needed]

---

## 四、技术方法

### 4.1 [Method Name]
[Description with formulas]

**关键公式：**
对于核心算法，使用LaTeX格式展示：
$$
\text{公式内容}
$$

行内公式使用 $...$，例如：
"该方法使用 $f(x) = \sigma(Wx + b)$ 进行变换"

[Add more methods as needed]

---

## 五、系统/算法架构

使用mermaid图表展示架构：

```mermaid
flowchart TB
    [组件A] --> [组件B]
    [组件B] --> [组件C]
    [组件A] --> [组件D]
```

**架构说明：**
[详细解释每个组件的功能和数据流]

---

## 六、实验设置与结果

### 6.1 实验设置
- **数据集**: ...
- **评估指标**: ...
- **对比方法**: ...

### 6.2 主要结果

| 实验 | 指标 | 结果 |
|-----|------|------|
| 实验1 | 指标1 | 结果1 |
| 实验2 | 指标2 | 结果2 |

### 6.3 结果分析
[2-4 sentences]

---

## 七、优势与局限性

### 7.1 优势
- [ ]
- [ ]

### 7.2 局限性
- [ ]
- [ ]

---

## 八、相关工作

| 相关论文 | 贡献 | 与本文关系 |
|---------|------|-----------|
| [论文1标题] | [贡献描述] | [关系说明] |
| [论文2标题] | [贡献描述] | [关系说明] |

---

## 九、后续研究方向

- [ ]
- [ ]

---

## 十、笔记与思考

### 问题
[Your questions]

### 想法
[Your insights]

### 待验证
[What to check]

---

## 参考资料

- DOI: [link]
- PDF: [link]
- 代码: [link]

---

> **精读日期**: [YYYY-MM-DD]
> **下次阅读**: [leave blank or suggest]
```

## Output File Naming

Generate the output file as:
```
[Short-English-Title]-Reading-Notes.md
```

For example:
- `Attention-Is-All-You-Need-Reading-Notes.md`
- `ResNet-Deep-Residual-Learning-Reading-Notes.md`
- `BERT-Pre-training-Reading-Notes.md`

Save to the current working directory unless user specifies otherwise.

## Handling Edge Cases

### Paper is very short (e.g., 2-page workshop paper)
- Extract what's available; shorter sections are acceptable
- Clearly note what's absent: "本文未包含实验部分"
- Focus on core contribution and motivation

### Paper lacks experiments (theoretical work)
- In experiments section, state: "本文为理论性研究，未包含实验"
- Fill with theoretical analysis/proofs instead

### Full text not accessible
- Use title, abstract, and metadata
- Add prominent note at top: "⚠️ 注意：基于论文摘要和元数据生成，可能不够完整"
- Suggest user provide PDF for full analysis

### Non-CS papers (physics, biology, etc.)
- Adapt section interpretations appropriately
- Domain-specific sections (e.g., "Materials and Methods" for biology)
- Maintain template structure but interpret flexibly

### Language variations
- Chinese papers: Extract directly; supplement with English key terms
- Non-English non-Chinese: Extract key info, translate to Chinese, keep terms bilingual

## Workflow Summary

When this skill triggers:

1. **Parse input**: Identify if input is PDF path, URL, or title
2. **Acquire content**: Use appropriate method to get paper text
3. **Analyze structure**: Identify main sections (abstract, intro, methods, etc.)
4. **Extract information**: Systematically fill each template section
5. **Quality check**: Verify completeness, accuracy, and formatting
6. **Generate output**: Create markdown file with proper naming
7. **Report result**: Inform user of file location and any limitations encountered

## Formatting Examples

### Correct vs Incorrect Equation Formatting

❌ **INCORRECT - Using code blocks:**
```markdown
**公式/原理：**
```
Attention(Q, K, V) = softmax(QK^T / √d_k) V
```
```

✅ **CORRECT - Using LaTeX:**
```markdown
**核心公式：**
$$
Attention(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

其中：
- $Q$ 是查询矩阵（Query）
- $K$ 是键矩阵（Key）
- $V$ 是值矩阵（Value）
- $d_k$ 是缩放因子
```

### Correct vs Incorrect Diagram Formatting

❌ **INCORRECT - ASCII art:**
```markdown
```
[Encoder]
  - Multi-Head Self-Attention
  - Add & Norm
  - Feed Forward
  - Add & Norm
```
```

✅ **CORRECT - Mermaid flowchart:**
```markdown
```mermaid
flowchart TB
    subgraph Encoder["编码器"]
        A[Multi-Head Self-Attention]
        B[Add & Norm]
        C[Feed Forward]
        D[Add & Norm]
        A --> B --> C --> D
    end

    subgraph Decoder["解码器"]
        E[Masked Multi-Head Self-Attention]
        F[Add & Norm]
        G[Multi-Head Cross-Attention]
        H[Add & Norm]
        I[Feed Forward]
        J[Add & Norm]
        E --> F --> G --> H --> I --> J
    end

    Encoder --> Decoder
```
```

### Correct vs Incorrect Special Character Escaping

❌ **INCORRECT - Unescaped parentheses and special characters:**
```markdown
```mermaid
flowchart TB
    A[编码器(Encoder)] --> B[解码器(Decoder)]
    C[Attention(Q,K,V)] --> D[前馈网络(FFN)]
    E[输入<data>] --> F[输出>result]
```
```
This will cause Mermaid syntax errors!

✅ **CORRECT - All special characters properly escaped:**
```markdown
```mermaid
flowchart TB
    A["编码器(Encoder)"] --> B["解码器(Decoder)"]
    C["Attention(Q,K,V)"] --> D["前馈网络(FFN)"]
    E["输入 &lt;data&gt;"] --> F["输出 &gt;result"]
```
```

**Key differences:**
- All text with parentheses wrapped in quotes: `["文本(括号)"]`
- Angle brackets use HTML entities: `&lt;` and `&gt;`
- This ensures Mermaid renders correctly without syntax errors

### Complete Example: Technical Methods Section

```markdown
## 四、技术方法

### 4.1 自注意力机制 (Self-Attention)

自注意力机制允许模型在处理每个位置时直接关注输入序列的所有其他位置。

**计算公式：**
$$
\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

其中：
- $Q \in \mathbb{R}^{n \times d_k}$：查询矩阵
- $K \in \mathbb{R}^{n \times d_k}$：键矩阵
- $V \in \mathbb{R}^{n \times d_v}$：值矩阵
- 缩放因子 $\sqrt{d_k}$ 用于防止点积值过大导致softmax梯度消失

**计算步骤：**
1. 计算 $Q$ 和 $K$ 的点积得到相似度矩阵
2. 除以 $\sqrt{d_k}$ 进行缩放
3. 应用 softmax 归一化得到注意力权重
4. 用权重对 $V$ 进行加权求和

### 4.2 多头注意力 (Multi-Head Attention)

多头注意力通过并行计算多个注意力头来捕获不同的表示子空间。

$$
\begin{aligned}
\text{MultiHead}(Q, K, V) &= \text{Concat}(head_1, \ldots, head_h)W^O \\
\text{where } head_i &= \text{Attention}(QW_i^Q, KW_i^K, VW_i^V)
\end{aligned}
$$

其中 $W_i^Q \in \mathbb{R}^{d_{model} \times d_k}$，$W_i^K \in \mathbb{R}^{d_{model} \times d_k}$，$W_i^V \in \mathbb{R}^{d_{model} \times d_v}$，$W^O \in \mathbb{R}^{hd_v \times d_{model}}$。
```

### Complete Example: Architecture Section

```markdown
## 五、系统/算法架构

Transformer采用编码器-解码器架构，完全基于注意力机制构建。

```mermaid
flowchart TB
    Input["输入序列(Input)"] --> Embed1["输入嵌入 + 位置编码"]
    Embed1 --> Enc["编码器层 × N"]

    subgraph EncoderStack["编码器堆叠(N=6)"]
        Enc
    end

    Enc --> Cross["交叉注意力层(Cross-Attention)"]
    Output["输出序列(Output)"] --> Embed2["输出嵌入 + 位置编码"]
    Embed2 --> Dec["解码器层 × N"]

    subgraph DecoderStack["解码器堆叠(N=6)"]
        Dec
    end

    Dec --> Cross
    Cross --> Final["线性层 + Softmax"]
    Final --> Prob["输出概率分布(Probability)"]

    style EncoderStack fill:#e1f5ff
    style DecoderStack fill:#ffe1f5
```

**数据流向说明：**
1. 输入序列经过嵌入层和位置编码
2. 通过N层编码器处理，每层包含自注意力和前馈网络
3. 编码器输出传递给解码器的交叉注意力层
4. 解码器通过N层处理，生成输出表示
5. 最终通过线性层和softmax得到输出概率

**关键配置：**
- 模型维度 $d_{model} = 512$
- 注意力头数 $h = 8$
- 编码器/解码器层数 $N = 6$
- 前馈网络维度 $d_{ff} = 2048$
```

## Example Invocation

**User**: "请为Attention Is All You Need这篇论文生成精读笔记"

**Skill Process**:
1. Recognize title input → search for paper
2. Find arXiv:1706.03762, extract full text
3. Analyze paper structure (background, Transformer architecture, experiments)
4. Fill template sections with extracted information
5. Generate `Attention-Is-All-You-Need-Reading-Notes.md`
6. Output: "已生成精读笔记文件，包含151行，涵盖论文的十大核心部分"

## Success Criteria

A successful output:
- ✅ Follows exact template structure
- ✅ All sections filled with substantive content
- ✅ Information is accurate (extracted from paper, not hallucinated)
- ✅ Technical details preserved (equations, architectures, metrics)
- ✅ Language is primarily Chinese with bilingual technical terms
- ✅ File is properly named and saved
- ✅ User is informed of output location and any limitations
