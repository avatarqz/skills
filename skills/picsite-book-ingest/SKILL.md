---
name: picsite-book-ingest
description: 把用户上传的文档加入 pic-site：非中文全文翻译成中文，更新搜索总目与计数，重新生成 OPDS 1.2 XML / 2.0 JSON。收到 PDF/EPUB/TXT/Markdown 文档并要求入库、翻译、加入搜索或 OPDS 时使用。
metadata:
  trigger: 上传文档入库、翻译后加入搜索列表或 OPDS
  site: /home/webadmin/codebuddy/pic_site_build
---

# 文档入库与翻译

把上传文档整理成站内可检索的条目。原文、译文和目录条目三者都要齐，缺一项就不要收尾。

## 1. 判断语言与落点

先看文件开头和文件名。中文文档只归档，不翻译；非中文文档按下面流程译为中文。

目录选择：

- 一般书籍、论文集：`ebooks/`
- 梵文、佛学写本研究：`ebooks/sanskrit/`
- 期刊论文：`smallpdfs/` 或 `mediumfiles/`
- 已有专门分库的按分库放：`analayo/`、`smallepubs/`

文件名保留书名与作者、年份，空格与括号不必改写。译文放到同级的 `zh/` 子目录，文件名与原文一致。

## 2. 翻译

站点根目录是 `/home/webadmin/codebuddy/pic_site_build`，脚本在 `/home/webadmin/codebuddy/`。全部脚本支持断点续传，重跑只处理未完成部分。

| 文件类型 | 脚本 | 说明 |
|---|---|---|
| TXT / 单本 Markdown | `translate_txt_book.py` | `--src` 原文，`--out` 译文，`--cache /tmp/<书名>_cache.json`，`--workers 6` |
| `ebooks/sanskrit/` 下的 PDF | `translate_sanskrit.py` | 按目录扫描，`--workers 8`；`--only` 可单本重试 |
| `mediumfiles/` 下的 PDF/EPUB | `translate_extra.py --mode mediumfiles` | 按目录扫描 |
| `ebooks/Articles/` 下的 Markdown | `translate_extra.py --mode articles` | 保留脚注与标题层级 |
| `smallpdfs/` 下的 PDF | `translate_all_v2.py` | 用 `--only` 限定篇目 |

译文必须含 `## 全文（机器翻译）` 标记；续跑检测依赖这个标记。标题用 `###`。

翻译注意事项：

- 先用 `pdftotext` 检查文本层。没有文本层时按本地多线程序列 OCR，优先用已有文本层，不调用在线 OCR。
- 瑞典文式软连字符 `\xad` 会造成断词，翻译前去掉；行尾连字符接到下一行。
- 字体编码的私有区字符（如 `\uf730`–`\uf739` 对应数字）会让 Bing 返回非 JSON。先把这些字符还原成普通字符再送翻译，或单独补译该段并写回缓存。
- Bing 偶发 `非 JSON: 200` 属瞬时错误，重跑即可；缓存保留已完成段落。

## 3. UTF-8 BOM

阅读器常忽略 `Content-Type` 里的 charset，把 UTF-8 当 GBK 读。给 `zh/` 下的 Markdown 加 BOM：

```python
from pathlib import Path
for p in root.glob("*/zh/*.md"):
    b = p.read_bytes()
    if not b.startswith(b"\xef\xbb\xbf"):
        p.write_bytes(b"\xef\xbb\xbf" + b)
```

网页端的 `stripFrontmatter` 已兼容开头 BOM，不用改前端。

## 4. 更新目录

新增条目后同步改这几个文件，漏一个就会出现搜索不到或计数不一致：

- `all-catalog.md`：在「电子书库 ebooks」分组插入 `<li class="ebook-item" data-title="...">`，给出原文与 `[中译]` 两个链接；更新页首总数与分组里的 `ebook-count`。
- `ebooks/README.md`：在对应分组插入条目，更新总数与分组计数。
- `README.md`、`_sidebar.md`、`index.html`：同步总篇数。

链接一律用 URL 编码后的路径，逐段编码，保留 `/`。改完用脚本核对每个 `href` 都能落到真实文件。

## 5. 重新生成 OPDS

```bash
cd /home/webadmin/codebuddy
python3 generate_opds.py --base http://192.168.4.32:8081/ --out opds
python3 generate_opds.py --base https://avatarqz.github.io/pic/ --out opds-gh
```

`opds/catalog.xml` 是 OPDS 1.2 导航订阅，`opds/catalog.json` 是 OPDS 2.0。1.2 没有 JSON 版本。XML 用相对链接，本地和 GitHub Pages 都能用；JSON 用 `--base` 生成绝对链接。发布到 GitHub Pages 前要用第二个 base 重跑。

`generate_opds.py` 从目录自动发现条目，新增分库时要在脚本的 `COLLECTIONS` 里加配置。

## 6. 收尾检查

- 译文文件存在，含标记，字数不为零。
- 首页、译文、目录条目、OPDS 链接都返回 200；`Content-Type` 分别是 `text/markdown; charset=utf-8`、`application/atom+xml;profile=opds-catalog;kind=...`、`application/opds+json`。
- 字数与篇数在几处一致。

写说明文档时按 Humanizer-zh 的规则过一遍，去掉空话和模板化表达，保留事实与路径。
