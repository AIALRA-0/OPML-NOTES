<div align="center">

<h1 align="center">OPML NOTES</h1>
**可下载、可检索、可迁移的双语电路学习大纲**

把《线性电路分析与设计》第 9 版的个人读书笔记保存为开放大纲处理标记语言 2.0 文件

[![Format](https://img.shields.io/badge/OPML-2.0-2563EB?style=for-the-badge)](https://opml.org/spec2.opml)
[![Chapters](https://img.shields.io/badge/Chapters-18-7C3AED?style=for-the-badge)](#3-内容目录)
[![Outline nodes](https://img.shields.io/badge/Outline_nodes-3%2C227-059669?style=for-the-badge)](#4-数据概览)
[![Language](https://img.shields.io/badge/Notes-中文_%2B_English-EA580C?style=for-the-badge)](#2-笔记内容)
[![License](https://img.shields.io/badge/License-Not_provided-6B7280?style=for-the-badge)](#13-授权边界)

[中文](README.md) · [English](README.en.md) · [下载笔记](<电路/线性电路分析与设计 第九版 The Analysis and Design of Linear Circuits 9th .opml>) · [数据审计](docs/readme-audit.md)

</div>

---

## 1 项目定位

本文全部数值来自 2026-08-24 的 OPML 解析结果、文件摘要和仓库检查记录

OPML 是一种以 XML 表达层级大纲的交换格式，本仓库用它保存个人读书笔记，方便在支持 OPML 的工具之间迁移和继续整理 [1]

当前仓库收录 1 份笔记，覆盖《The Analysis and Design of Linear Circuits》第 9 版的 18 章和 6 个附录

这是一份学习索引和复习材料，不是教材原文、课程答案库或电路仿真工程

## 2 笔记内容

<div align="center">

![线性电路分析与设计笔记的大纲总览](docs/assets/readme/linear-circuits-notes-overview.png)

图 2.1 线性电路笔记的大纲总览

</div>

笔记把中文概念、英文术语、公式提示和章节总结组织在同一棵大纲树中

截图展示了章节层级和第 4 章的局部展开效果，仓库中的 OPML 文件才是可下载的数据源

## 3 内容目录

<div align="center">

<p><strong>表 1 笔记覆盖范围</strong></p>

<table>
  <thead>
    <tr><th>范围</th><th>主题</th></tr>
  </thead>
  <tbody>
    <tr><td>第 1–4 章</td><td>简介、基础分析、分析技术、主动电路</td></tr>
    <tr><td>第 5–11 章</td><td>信号波形、储能元件、动态电路、正弦稳态、拉普拉斯变换、s 域分析、网络函数</td></tr>
    <tr><td>第 12–18 章</td><td>频率响应、傅里叶级数、主动滤波器、互感与变压器、交流功率、二端口网络、傅里叶变换</td></tr>
    <tr><td>附录 A、B、C、D、G、F</td><td>线性方程、滤波器极点、学习方法、计算工具、标准值、复数</td></tr>
  </tbody>
</table>

</div>

注：附录顺序和字母沿用源文件，源文件没有顶层附录 E

## 4 数据概览

<div align="center">

<p><strong>表 2 2026-08-24 文件审计结果</strong></p>

<table>
  <thead>
    <tr><th>项目</th><th>结果</th></tr>
  </thead>
  <tbody>
    <tr><td>OPML 文件</td><td>1 个，2,571,924 字节</td></tr>
    <tr><td>顶层条目</td><td>24 个，由 18 章和 6 个附录组成</td></tr>
    <tr><td>大纲节点</td><td>3,227 个，其中 3,225 个含文本</td></tr>
    <tr><td>叶节点</td><td>2,627 个</td></tr>
    <tr><td>最大层级</td><td>5 层</td></tr>
    <tr><td>格式验证</td><td>OPML 2.0，Python XML 解析通过</td></tr>
  </tbody>
</table>

</div>

## 5 快速使用

- 第一步，点击页面顶部的“下载笔记”，保存扩展名为 `.opml` 的源文件

- 第二步，在支持 OPML 2.0 的大纲、思维导图或知识管理工具中选择导入

- 第三步，先检查 24 个顶层条目和中文文本，再确认目标工具是否识别幕布扩展属性

- 第四步，在自己的副本中继续编辑，保留本仓库文件作为可回退的原始版本

## 6 数据流

<div align="center">

```mermaid
%% OPML 笔记从仓库到阅读工具的使用流程
flowchart TB
    A[下载 OPML 源文件] --> B{工具支持 OPML 2.0}
    B -->|支持| C[导入层级大纲]
    B -->|不支持| D[使用 XML 查看器读取文本]
    C --> E[检查章节和公式提示]
    D --> E
    E --> F[在个人副本中补充笔记]
```

图 6.1 笔记读取与继续整理流程

</div>

## 7 OPML 结构

<div align="center">

<p><strong>表 3 文件结构与可移植性</strong></p>

<table>
  <thead>
    <tr><th>层级或属性</th><th>仓库中的内容</th><th>迁移提示</th></tr>
  </thead>
  <tbody>
    <tr><td><code>opml</code></td><td>版本号为 2.0</td><td>标准根元素</td></tr>
    <tr><td><code>head/title</code></td><td>书名与中文标题</td><td>标准元数据</td></tr>
    <tr><td><code>body/outline</code></td><td>章节、概念和复习条目</td><td><code>text</code> 文本具有较好的通用兼容性</td></tr>
    <tr><td><code>_mubu_*</code></td><td>富文本、备注和图片引用</td><td>幕布扩展属性，非幕布工具可能忽略</td></tr>
  </tbody>
</table>

</div>

标准 OPML 2.0 规定了 `head`、`body` 和递归 `outline` 结构 [1]

本文件另外保留 `_mubu_text`、`_mubu_note` 和 `_mubu_images` 等幕布导出属性，以减少原笔记信息损失

## 8 图片资源限制

源文件包含 1,446 个带图片属性的节点，共引用 1,924 个图片路径，其中 1,903 个路径不同

重复出现的图片路径数量按 $1,924 - 1,903 = 21$ 计算

这些路径指向导出工具使用的 `document_image/` 相对位置，仓库没有对应的图片资源目录

因此，章节文字和层级可以读取，公式截图或插图可能在导入后显示为空白

页面中的图 2.1 只用于展示大纲外观，不代表 1,924 个引用图片已经随仓库提供

## 9 完整性记录

<div align="center">

<p><strong>表 4 可复核文件摘要</strong></p>

<table>
  <thead>
    <tr><th>文件</th><th>SHA-256</th></tr>
  </thead>
  <tbody>
    <tr><td>OPML 笔记</td><td><code>3b19a7afb16b0ec53ed42145c56fed996f4d4461dbb2325b4d69c7c91f6e4cb1</code></td></tr>
    <tr><td>升级前 README 归档</td><td><code>5c8d930d270b959b8f0f2d81cf1c93cc91138ccf927c361f5a9a53804f8c3bb7</code></td></tr>
  </tbody>
</table>

</div>

升级前的首页保存在 [`docs/legacy/README-original.md`](docs/legacy/README-original.md)，原展示图已保存为仓库内资源

## 10 兼容性

Python 标准库的 `xml.etree.ElementTree` 已成功读取根元素、版本号和全部大纲节点 [2]

不同应用对私有扩展属性的支持程度不同，导入前应先复制文件，并用少量章节验证目标工具的显示效果

## 11 仓库结构

```text
# 仓库目录结构
OPML-NOTES/
├─ 电路/
│  └─ 线性电路分析与设计 第九版 The Analysis and Design of Linear Circuits 9th .opml
├─ docs/
│  ├─ assets/readme/linear-circuits-notes-overview.png
│  ├─ legacy/README-original.md
│  └─ readme-audit.md
├─ README.md
└─ README.en.md
```

注：目录树用于说明文件位置，不包含运行命令

## 12 隐私保护

仓库文本扫描没有发现账号、电子邮箱、访问令牌、密码、私钥或部署地址

OPML 中的图片标识和相对路径属于导出数据，不提供可访问的外部地址

后续贡献前应删除个人批注、学习账号、云端分享地址和任何带身份信息的截图

## 13 授权边界

仓库当前没有提供开源许可证，因此没有授予复制、修改或再分发权限

笔记是个人学习材料，教材名称和相关内容的权利归原权利人所有

请把笔记用于复习和索引，并回到正式教材核对公式、定义和例题

## 14 贡献建议

欢迎通过议题说明错别字、层级错误、损坏链接或可验证的公式问题

提交新笔记时，请同时提供来源范围、OPML 版本、节点统计、预览图和隐私检查结果

大型二进制附件应先确认版权和仓库容量影响

## 15 项目状态

当前仓库是单文件个人笔记档案，没有应用程序、自动化测试、发布包或在线服务

2026-08-24 的验证确认文件可被标准 XML 解析器读取，图片引用缺失仍是已知限制

## 16 参考资料

[1] D. Winer, “OPML 2.0 Specification,” *OPML.org*, May 24, 2007. [Online]. Available: https://opml.org/spec2.opml. [Accessed: Aug. 24, 2026]

[2] Python Software Foundation, “XML processing modules,” *Python 3 Documentation*. [Online]. Available: https://docs.python.org/3/library/xml.html. [Accessed: Aug. 24, 2026]
