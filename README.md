# studyQuiz

西南交通大学大学公共思政课刷题工具。

在线访问：https://study.b1ank.cn/quiz/



## 题库

所有题库位于 `data/` 目录（仅包含整理后的 JSON，不含原始 PDF），共 5 门课 4,080 题：

| 文件 | 科目 | 章节 | 题数 | 题型 |
| --- | --- | ---: | ---: | --- |
| `data/Xi.json` | 习近平新时代中国特色社会主义思想概论 | 19 | 1,351 | 单选、多选、判断、填空 |
| `data/Si.json` | 思想道德与法治 | 7 | 1,021 | 单选、多选、判断 |
| `data/Ma.json` | 马克思主义基本原理 | 8 | 966 | 单选、多选、判断 |
| `data/Mao.json` | 毛泽东思想和中国特色社会主义理论体系概论 | 9 | 501 | 单选、多选、判断 |
| `data/Jin.json` | 中国近现代史纲要 | 15 | 241 | 单选、多选、判断 |

## 本地运行

页面需通过本地 HTTP 服务访问：

```bash
git clone https://github.com/B1AnKAlpha/studyQuiz.git
cd studyQuiz
python -m http.server 8000
```

浏览器打开 `http://localhost:8000` 即可。部署到 GitHub Pages、Cloudflare Pages 或 Nginx 时直接托管仓库根目录即可。

## 题库格式

每个科目对应 `data/` 下的一个 JSON 文件：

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

- `type` 支持 `single`（单选）、`multi`（多选）、`judge`（判断）、`fill`（填空）
- `judge` 与 `fill` 不需要 `options` 字段；判断题 `answers` 为 `["正确"]` 或 `["错误"]`，填空题按空位顺序填入 `answers` 数组
- 如需增删科目，修改 `index.html` 顶部的 `SUBJECTS` 对象并放入对应 JSON 即可



## License

[MIT](LICENSE)
