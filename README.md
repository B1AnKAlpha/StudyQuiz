# studyQuiz

大学公共思政课纯静态刷题工具，单文件前端 + 结构化 JSON 题库。

在线访问：https://study.b1ank.cn/quiz/

## 特性

- 纯原生 HTML/CSS/JS 单文件（`index.html`），无框架、无构建步骤，可直接部署到任意静态托管服务
- 支持练习模式与学习模式（直接展示答案）切换，按章节、题型筛选
- 刷题位置、作答记录与错题本存储在浏览器 `localStorage`，离线可用
- 悬浮题卡跳题、键盘快捷键（`A-F` / `1-6` 选选项，`Enter` 提交，方向键切题）、移动端左右滑动切题
- 支持浅色 / 深色主题切换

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

由于页面通过 `fetch` 加载 `data/*.json`，直接以 `file://` 打开会被浏览器的同源策略拦截，需通过本地 HTTP 服务访问：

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

## 后端接口说明

线上站点额外接入了私有后端，用于跨设备同步码云备份、问题反馈与公告下发（源码中的 `/quiz/api/*` 请求），后端及统计服务未包含在本仓库内。纯静态部署时这些接口请求会自动静默忽略，本地刷题、进度持久化与错题本功能不受影响。

## 勘误与贡献

题库整理自教材配套习题与公开复习资料，已经过全量校对，但仍可能存在个别答案或文字疏漏。如发现错题，欢迎直接提交 Issue（注明科目、章节及题干片段），或直接修改对应的 `data/*.json` 提交 PR。

## License

[MIT](LICENSE)
