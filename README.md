# 方寸 · 库位查错器

**[下载免费版 ZIP](https://github.com/tranducthao262-cyber/fangcun-bin-checker/archive/refs/heads/main.zip)** · [反馈问题](https://github.com/tranducthao262-cyber/fangcun-bin-checker/issues)

解压后双击 `index.html`，用电脑浏览器打开。无需安装、登录或上传仓库数据。适合打印货架标签前复查清单。

把下面三行粘贴到库位清单里试一下。

```text
A-03-01
A-03-03
a-3-3
```

第三行和第二行指向同一库位。工具还会提示可能漏掉了 A-03-02。结果可下载为 TXT。

仅检查同一货架已录入层数的内部缺口。若现场有意跳号，请人工确认。每批最多 5000 行、15 万字符。

反馈问题时请用虚构编号举例，避免公开真实仓库数据。

开发者可使用 Node.js 运行 node test.cjs 可复查示例和边界用例。

[方寸小店工具坊 · 爱发电主页](https://ifdian.net/a/fangcunshoptools26) | 本工具免费使用，赞助自愿。
