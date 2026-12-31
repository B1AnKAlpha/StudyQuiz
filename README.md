<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/title-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/title-light.svg" />
    <img alt="StudyQuiz" src="assets/title-light.svg" width="200" />
  </picture>

  <p><strong>免费开源的</strong>西南交通大学公共思政课刷题工具</p>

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

## License

[MIT](LICENSE)
