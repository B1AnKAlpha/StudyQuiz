<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/title-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/title-light.svg" />
    <img alt="StudyQuiz" src="assets/title-light.svg" width="200" />
  </picture>

  <p>西南交通大学公共思政课刷题工具</p>

  <a href="https://study.b1ank.cn/quiz/">
    <img alt="在线访问" src="https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E8%AE%BF%E9%97%AE_%C2%B7_study.b1ank.cn-18181b?style=for-the-badge" />
  </a>
</div>

## 题库

位于 `data/` 目录，共 5 门课 4,332 题：

| 文件 | 科目 | 章节 | 题数 | 题型 |
| --- | --- | ---: | ---: | --- |
| `data/Xi.json` | 习近平新时代中国特色社会主义思想概论 | 20 | 1,603 | 单选、多选、判断、填空 |
| `data/Si.json` | 思想道德与法治 | 7 | 1,021 | 单选、多选、判断 |
| `data/Ma.json` | 马克思主义基本原理 | 8 | 966 | 单选、多选、判断 |
| `data/Mao.json` | 毛泽东思想和中国特色社会主义理论体系概论 | 9 | 501 | 单选、多选、判断 |
| `data/Jin.json` | 中国近现代史纲要 | 15 | 241 | 单选、多选、判断 |

## 本地运行

```bash
git clone https://github.com/B1AnKAlpha/StudyQuiz.git
cd StudyQuiz
python -m http.server 8000
```

浏览器打开 `http://localhost:8000`。静态托管时将站点根目录指向仓库即可。

**离线使用**　完整解压后直接用浏览器打开 `index.html`，保留旁边的 `data/offline.js`。本地文件和纯静态部署可刷题并在浏览器保存记录，云同步等服务仅在配套服务可用时启用。不同浏览器、站点和本地文件的存储可能彼此独立，换路径、清除站点数据或退出隐私窗口前请注意备份。

若看到保存失败提示，请先导出记录，保留当前页面并重试。导出文件可包含学习记录和同步码，请单独妥善保存，不要提交到仓库或分享。当前页面不支持一键导入导出的 JSON。

## 题库格式

每个科目对应一个 JSON 文件，结构如下：

```json
{
  "chapters": ["导论", "第一章 ..."],
  "questions": [
    {
      "id": "q0001",
      "chapter": "导论",
      "type": "single",
      "question": "题干内容",
      "options": [
        { "label": "A", "text": "选项 A" },
        { "label": "B", "text": "选项 B" }
      ],
      "answers": ["A"]
    }
  ]
}
```

`type` 支持 `single`、`multi`、`judge`、`fill`（后两者无 `options`）。已有题目的 `id` 用于恢复进度和关联错题，请保持稳定。马原同章的精确重复题在随机抽题时只取一条，原始题号和历史保留。

## 更新题库

修改 `data/*.json` 后，更新 `index.html` 中的 `DATA_VERSION`，再用 Python 3.6 或更高版本生成题库清单与离线文件。只使用标准库。

```bash
python scripts/build_offline.py
python scripts/build_offline.py --check
```

核对 `index.html` 中的 `QUESTION_BANK_MANIFEST`、`data/offline.js` 与五科 JSON 后一同发布。清单的 SHA-256 忽略 UTF-8 BOM 并将换行统一为 LF。`--check` 只检查生成文件的一致性，题目和答案仍需人工校对。增删科目时还需同步调整 `SUBJECTS`、题号校验、科目入口、生成脚本和相关测试。

## License

[MIT](LICENSE)
