# Update Citations

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

为 Word（`.docx`）论文和学位论文更新、核验、格式化参考文献，并建立正文交叉引用的 Codex Skill。

## 功能

- 统一 Vancouver 顺序编码制参考文献。
- 将正文引用整理为方括号形式，例如 `[1]`、`[1,2]`。
- 为正文引用插入 Word `REF` 交叉引用字段，并保留文末参考文献条目。
- 检查正文引用与参考文献条目的对应关系、编号顺序及重复文献。
- 规范文末条目的编号、悬挂缩进、对齐和 DOI 位置。
- 可按需逐条核验文献的真实存在性（如 Google Scholar、Crossref、PubMed、出版社页面）。
- 默认关闭“打开文档时更新域”，避免 Word 每次打开时询问是否更新链接/域。

## 安装

1. 下载并解压发布包。

2. 将解压后的 `update-citations` 文件夹复制到 Codex 的技能目录：

   ```text
   C:\\Users\\你的用户名\\.codex\\skills\\update-citations
   ```

   安装完成后的目录应为：

   ```text
   .codex\\skills\\update-citations\\SKILL.md
   .codex\\skills\\update-citations\\agents\\openai.yaml
   .codex\\skills\\update-citations\\scripts\\citation_docx.py
   ```

3. 新开一个 Codex 对话（或重启 Codex），使其重新加载技能。

## 使用

在对话中明确调用技能，并附上 `.docx` 文件：

```text
$update-citations 将这篇论文的参考文献改为 Vancouver 格式，
正文使用 [1,2] 方括号交叉引用，并检查重复文献。
```

常用请求示例：

```text
$update-citations 逐条核验参考文献是否真实存在，并修正文献信息。
```

```text
$update-citations 检查正文每个引用是否都有对应参考文献；找不到可靠来源的引用请标记出来。
```

```text
$update-citations 给正文引用插入 Word 交叉引用，文末参考文献按编号对齐，并关闭打开时更新域提示。
```

## 直接运行脚本（可选）

脚本适合已具备 Word 参考文献书签的文档；书签名称应为 `ref_001`、`ref_002` 等。运行前安装 Python 依赖：

```bash
pip install lxml
```

将 `[1]`、`[1,2]` 等正文引用替换为 Word `REF` 交叉引用字段：

```bash
python scripts/citation_docx.py crossref input.docx output.docx
```

将文末参考文献设为编号制、悬挂缩进与对齐格式：

```bash
python scripts/citation_docx.py align input.docx output.docx
```

关闭或开启 Word 的“打开时更新域”设置：

```bash
python scripts/citation_docx.py field-update input.docx output.docx --enabled false
```

## 注意事项

- 脚本不会凭空补写未知的文献信息；无法可靠核验的项目应保留为待确认项。
- DOI 应紧跟在页码或出版信息之后；避免使用手动换行，以便 Word 自然换行。
- 处理前请保留原始 `.docx` 备份；交叉引用依赖文末参考文献书签。
