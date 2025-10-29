# Typst CJC 模板

《计算机学报》Typst 模板，用于撰写符合计算机学报格式要求的论文。

效果见 [template/main.pdf](template/main.pdf)。

## 快速开始

```bash
typst compile template/main.typ --root .
```

## 使用方法

### 基本结构

```typst
#import "lib.typ": cjc, author, institute

// 定义机构
#let inst_bjtu = institute(
  "(北京交通大学 软件学院，北京 100044)",
  "(School of Software Engineering, Beijing JiaoTong University, Beijing 100044)"
)
#let inst_other = institute(
    "(其他机构)",
    "(Other Institution)"
)

#show: cjc.with(
  title_zh: [论文中文题目],
  title_en: [Paper English Title],
  abstract_zh: [中文摘要内容],
  keywords_zh: ("关键词1", "关键词2", "关键词3"),
  abstract_en: [English abstract content],
  keywords_en: ("keyword1", "keyword2", "keyword3"),
  authors: (
    author("张三", "ZHANG San", insts: inst_bjtu),
    author("李四", "LI Si", insts: (inst_bjtu, inst_other)),
  ),
  bib: bibliography("bibliography.bib", style: "计算机学报.csl"),
)

= 引言
论文正文内容...
```

## API 文档

### 核心函数

#### `cjc(...)`
主模板函数，用于配置整个文档的格式和元数据。

**参数：**
- `title_zh`: 中文标题
- `title_en`: 英文标题
- `abstract_zh`: 中文摘要
- `keywords_zh`: 中文关键词（数组）
- `abstract_en`: 英文摘要
- `keywords_en`: 英文关键词（数组）
- `authors`: 作者列表（使用 `author()` 函数创建）
- `bib`: 参考文献（可选）
- `body`: 正文内容

#### `author(name_zh, name_en, insts: ())`
创建作者信息。

**参数：**
- `name_zh`: 中文姓名
- `name_en`: 英文姓名
- `insts`: 所属机构（可以是单个或多个 `institute` 对象）

**示例：**
```typst
author("张三", "ZHANG San", insts: inst_bjtu)
author("李四", "LI Si", insts: (inst_bjtu, inst_other))
```

#### `institute(name_zh, name_en)`
创建机构信息。

**参数：**
- `name_zh`: 中文机构名称（包含地址）
- `name_en`: 英文机构名称（包含地址）

**示例：**
```typst
#let inst_bjtu = institute(
  "(北京交通大学 软件学院，北京 100044)",
  "(School of Software Engineering, Beijing JiaoTong University, Beijing 100044)"
)
```

### 辅助函数

#### `show_heading(body)`
配置标题样式，包括自动编号、字体、字号等。

#### `show_math(body)`
配置数学公式样式，包括编号格式、补充说明等。

#### `show_figure(body)`
配置图表样式，包括图、表、算法等的格式和编号。

#### `show_body_style(body)`
配置正文样式，包括字体、行距、缩进等。

#### `show_appendix(body)`
配置附录样式，用于附录部分的格式设置。
