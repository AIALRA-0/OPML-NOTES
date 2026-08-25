# README 升级审计记录

## 1 原始材料

本文全部数值来自 2026-08-24 的文件解析、摘要计算和仓库检查记录

升级前 README 的 SHA-256 为 `5c8d930d270b959b8f0f2d81cf1c93cc91138ccf927c361f5a9a53804f8c3bb7`

相同 Git 内容已保存到 `docs/legacy/README-original.md`，原远程展示图已保存到 `docs/assets/readme/linear-circuits-notes-overview.png`

## 2 数据检查

OPML 源文件大小为 2,571,924 字节，SHA-256 为 `3b19a7afb16b0ec53ed42145c56fed996f4d4461dbb2325b4d69c7c91f6e4cb1`

Python 标准 XML 解析器读取成功，根元素为 `opml`，版本属性为 `2.0`

<div align="center">

<p><strong>表 1 OPML 节点统计</strong></p>

<table>
  <thead>
    <tr><th>检查项</th><th>数量</th><th>推导或说明</th></tr>
  </thead>
  <tbody>
    <tr><td>顶层条目</td><td>24</td><td>18 章 + 6 个附录 = 24</td></tr>
    <tr><td>全部大纲节点</td><td>3,227</td><td>3,225 个非空文本节点 + 2 个空文本节点 = 3,227</td></tr>
    <tr><td>叶节点</td><td>2,627</td><td>没有子级 <code>outline</code> 的节点</td></tr>
    <tr><td>最大层级</td><td>5</td><td>从顶层 <code>outline</code> 开始计数</td></tr>
  </tbody>
</table>

</div>

## 3 图片引用检查

1,446 个节点含 `_mubu_images` 属性，解析后得到 1,924 个图片路径引用，其中 1,903 个路径不同

重复路径数量按 $1,924 - 1,903 = 21$ 计算

仓库没有 `document_image/` 资源目录，因此 README 明确提示导入后可能缺少公式截图和插图

## 4 信息保留

新版中英文 README 保留原项目名称、个人笔记定位、书名、下载入口和原展示图

新增内容目录、节点统计、数据流、格式结构、完整性摘要、兼容性、图片限制、隐私和版权边界

## 5 隐私检查

仓库文本没有发现电子邮箱、访问令牌、密码、私钥、外部服务地址或部署网址

OPML 图片数据只包含不具备外部访问能力的相对资源路径

## 6 验证结果

<div align="center">

<p><strong>表 2 发布前验证</strong></p>

<table>
  <thead>
    <tr><th>验证项</th><th>结果</th></tr>
  </thead>
  <tbody>
    <tr><td>OPML XML 解析</td><td>通过</td></tr>
    <tr><td>中英文 README 对称结构</td><td>通过，均为 16 个一级章节、4 个表格、2 个图形</td></tr>
    <tr><td>中文技术写作检查</td><td>通过，问题数量为 0</td></tr>
    <tr><td>敏感信息扫描</td><td>通过</td></tr>
  </tbody>
</table>

</div>

## 7 发布边界

仓库没有许可证文件，新 README 不把材料描述为可自由复制或再分发

当前交付是可读取的个人笔记档案，不包含应用程序、自动化测试、发行包或在线服务
