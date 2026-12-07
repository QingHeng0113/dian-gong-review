# 电工及电子技术 · 期末复习站

按邓小蕾老师课程资料整理的三入口复习站：

- `index.html`：首页，介绍两种复习形态与考试重点。
- `drill/index.html`：刷题通关型。做题、判分、看解析、下一题；六关按难度推进。
- `journey/index.html`：线性复习总流程型。考试说明 → 路线 → 四章要点/课件速览 → 原题检验 → 考前清单。
- `classic.html`：v1 经典课件版，保留全文搜索、逐页课件和老师复习要点。

## 本地预览

在 `site` 目录执行：

```powershell
python -m http.server 8000
```

然后打开 <http://localhost:8000>。

## GitHub Pages

把 `site` 目录作为仓库根目录推送到 GitHub，在仓库设置里将 Pages 的 source 设置为：

| 字段 | 值 |
| --- | --- |
| Branch | main |
| Folder | /(root) |

部署后，默认地址类似 <https://qingheng0113.github.io/dian-gong-review/>。

## 数据说明

- `assets/ch1` 到 `assets/ch4`：课程课件图，共 367 页。
- `assets/fuxi`：老师复习要点原文页。
- `assets/quiz`：章节测验原图。
- `data/*.json`：课件按页提取文本，用于线性流程中的文字速览。

本站仅供同课程同学复习使用，请勿用于商业用途。
