# 110 基于Flask的食品标签分析与审核系统-设计展示

> **代码有偿获取 可接受定制 微信联系方式: csbysj2020 或 ACE2487，备注(BS)**

> **完整源码与全套文档 · 在线自助获取 >>> [https://mbd.pub/o/bread/YZaWm5puaA==](https://mbd.pub/o/bread/YZaWm5puaA==)**

> **成品页（功能介绍 / 更多选题）>>> [https://bishe.suilang.net/products/food-label-audit](https://bishe.suilang.net/products/food-label-audit)**

> ![](./qrcode2.jpg)

> ![](./qrcode.jpg)

## 视频

> **点击查看 >>> [https://www.bilibili.com/video/BV1SNk6zJEvD/](https://www.bilibili.com/video/BV1SNk6zJEvD/)**

## 项目简介

浅色营养标签风，Flask 3.0 + SQLite 真系统（8 类分析页面 + 入库审核与召回纠错双工作流 + 三角色 + 审计）。数据来自 Open Food Facts 公开接口现场采集：取证实测 api/v2/search 与 category/*.json 多次 503 已弃用，改用 api/v0/search 与 cgi/search.pl 双路径、world/fr/us 三 host 重试；12 类 × 50 条 = 600 条真实食品，23 次请求中 11 次 503 均由重试兜底，原始响应与采集日志落盘可回溯。五类分析按当前库现算：Nutri-Score 有效 522 条（A 123 / B 96 / C 90 / D 106 / E 107，A/B 占 42.0%、D/E 占 40.8%，未知 73、不适用 5 单列）；12 类每 100g 营养均值（巧克力含糖 30.83g 最高、酱料含盐 2.444g 最高）；品牌 309 个 TOP12；过敏原覆盖 403/600、多过敏原 182、milk 261；NOVA 4 级 298 条。管理侧：入库审核 待审核→已入库/驳回（同条码未结唯一，通过才写入食品库），召回纠错 待派发→已派发→处理中→已完成（处理中可驳回，同食品未结唯一）；管理员/审核员/观察员三角色越权 403 + 拒绝审计，全部写操作留痕。食品为公开真实数据，工单与账号为教学演示并带「演示数据」角标。

针对公开食品标签数据「只展示、不复核」以及分析结果缺少人工处理闭环的问题，设计并实现了一套基于 Flask 3.0 与 SQLite 的食品标签分析与审核系统。

系统以 Open Food Facts 开放数据库为数据源：取证阶段实测 api/v2/search 与 category/*.json 多次返回 503，故弃用，改用 api/v0/search（categories_tags 过滤）与 cgi/search.pl（关键词搜索）双路径，并在 world / fr / us 三个 host 间重试；以 1.2 秒/请求的限速采集 12 类 × 50 条 = 600 条真实食品，23 次请求中 11 次 503 由重试与换 host 兜底，原始响应落盘 data/raw/，请求明细写 collection_log.json。

清洗后建 users / categories / foods / intake_tasks / recall_tickets / audits 六表，条码唯一去重，过敏原等列表字段以 JSON 存储。

本仓库为**设计展示**：包含项目说明、技术架构、实验结果与运行截图；完整源码、任务书、开题报告、毕业论文与使用说明可通过上方链接自助获取，成品页可查看更多选题，也可联系微信咨询定制。

## 功能特性

1. 真实公开数据：Open Food Facts 免 key，12 类 × 50 = 600 条，条码唯一，原始响应落盘

2. 双路径采集：api/v0/search + cgi/search.pl，三 host 重试兜底 503，限速 1.2s/请求，采集日志可查

3. 五类现算分析：等级分布 / 类别营养均值 / 品牌 TOP12 / 过敏原结构 / NOVA 加工度，结论由数据拼装

4. 口径诚实：未知/不适用等级单列，未标注过敏原不等于不含，营养均值逐列标注样本数

5. 入库审核状态机：待审核→已入库/驳回，同条码未结唯一，通过才写入食品库

6. 召回纠错状态机：待派发→已派发→处理中→已完成，处理中可驳回，同食品未结唯一

7. 三角色鉴权：管理员/审核员/观察员，越权 403 + allowed=0 拒绝审计

8. 浅色营养标签风：五色等级块 + 每 100g 营养表 + 琥珀警示条，Chart.js 本地 vendor 离线可用

## 技术架构

| 项目 | 说明 |
| --- | --- |
| 编程语言 | Python 3.8+ |
| Web 框架 | Flask 3.0 + Jinja2 + Chart.js |
| 数据库 | SQLite（users/categories/foods/intake_tasks/recall_tickets/audits 六表） |
| 数据 | Open Food Facts：600 条食品 / 12 类 / 23 次请求 |
| 端口 | http://127.0.0.1:8801 |
| 演示账号 | admin/123456、reviewer/123456、viewer/123456 |

## 目录结构

以下为完整交付版的结构（本仓库仅作设计展示）：

```
food-label-audit/
├── data/
│   ├── raw/
│   │   ├── biscuits_page1.json
│   │   ├── bread_page1.json
│   │   ├── breakfast-cereals_page1.json
│   │   ├── cheeses_page1.json
│   │   ├── chocolate_page1.json
│   │   ├── coffee_page1.json
│   │   ├── ice-creams_page1.json
│   │   ├── juices_page1.json
│   │   ├── milk_page1.json
│   │   ├── sauces_page1.json
│   │   ├── water_page1.json
│   │   └── yogurts_page1.json
│   ├── collection_log.json
│   ├── foodlabel110.sqlite3
│   ├── products.json
│   └── stats.json
├── 任务书/
│   └── 毕业设计任务书.docx
├── 开题报告/
│   └── 毕业设计开题报告.docx
├── 最终论文/
│   └── 基于Flask的食品标签分析与审核系统设计与实现.docx
├── 源码/
│   ├── static/
│   │   ├── vendor/
│   │   └── style.css
│   ├── templates/
│   │   ├── 403.html
│   │   ├── about.html
│   │   ├── allergens.html
│   │   ├── audits.html
│   │   ├── base.html
│   │   ├── brands.html
│   │   ├── categories.html
│   │   ├── food_detail.html
│   │   ├── food_edit.html
│   │   ├── foods.html
│   │   ├── grades.html
│   │   ├── home.html
│   │   ├── intake_detail.html
│   │   └── …
│   └── …
└── …
```

## 数据与实验结论

- 三角色（admin/reviewer/viewer）服务端鉴权，越权与非法流转返回 403 并写 allowed=False 审计；建单、审核、编辑、删除、流转全部留痕。
- 系统含 19 个模板，端口 8801，采用浅色营养标签风，Chart.js 本地 vendor 离线可用。
- 真实公开数据：Open Food Facts 免 key，12 类 × 50 = 600 条，条码唯一，原始响应落盘
- 双路径采集：api/v0/search + cgi/search.pl，三 host 重试兜底 503，限速 1.2s/请求，采集日志可查

## 交付内容

1. 完整 Flask 源码 + 采集/数据层/分析引擎 + 原始数据 JSON + 采集日志
2. SQLite 库（600 食品 / 5 入库工单 / 4 召回工单 / 6 审计）
3. 任务书与开题报告（Word）
4. 毕业论文（Word 七章制 + 配图）
5. 二次开发说明（Word + md）
6. 24 张截图 + 封面 + 96 秒视频

## 常见问题

**食品数据哪来的？**

来自 Open Food Facts 公开接口现场采集。取证时实测 api/v2/search 与 category/*.json 多次返回 503，已弃用；最终走 api/v0/search（按类别标签）与 cgi/search.pl（关键词）双路径，并在 world/fr/us 三个 host 间重试。12 类各 50 条共 600 条，23 次请求中 11 次 503 均被重试兜底；每次请求的 URL、状态、体积与条数写入 collection_log.json，原始响应在 data/raw/，可逐条回溯。

**数据缺失怎么办？**

如实标注、不编造。Nutri-Score 有效 522 条，未知 73/不适用 5 单列且不计入比例；过敏原标注覆盖 403/600，未标注不等于不含；糖/盐营养成分分别 526/532 条有值，均值只按有值样本计算并逐列给出样本数。

**五类结论怎么算的？**

engine.py 每次运行读当前 SQLite 库重算：等级分布、12 类每 100g 含糖/含盐均值、品牌精确计数 TOP12、过敏原标签展开计数与 ≥2 种高风险清单、NOVA 加工度分布。结论文字由数字格式化生成，换数据重跑即变；结果写 data/stats.json，页面与文档同源。

**管理系统是真的吗？**

是两套真工作流，但业务数据是教学演示。入库审核：待审核→已入库/驳回，通过才写入 foods 表，同条码未结唯一；召回纠错：待派发→已派发→处理中→已完成，处理中可驳回，同食品未结唯一。三角色在视图层校验，越权返回 403 并写 allowed=0 审计。工单列表/详情与审计页都有「演示数据」角标，与真实采集食品区分。

**能直接跑起来吗？**

可以。cd 源码 && python3 db.py --force && python3 engine.py && python3 app.py，打开 http://127.0.0.1:8801。账号 admin / reviewer / viewer，口令都是 123456。Chart.js 已放在 static/vendor，离线可用；改 app.py 需重启，改模板/CSS 刷新即可。

**能改哪些东西？**

配色在 源码/static/style.css 的 :root 与模板中的等级色块；文案在 源码/templates/；分析在 源码/engine.py；采集在 源码/collect.py；文档内容在 tools/docs110_content.py、thesis110_content.py、manual110_content.py，改后跑 tools/build_docs.py 110 与 tools/build_manual.py 110 重新生成 Word。

## 截图

![](./01.png)
![](./02.png)
![](./03.png)
![](./04.png)
![](./05.png)
![](./06.png)
![](./07.png)
![](./08.png)
![](./09.png)
![](./10.png)
![](./11.png)
![](./12.png)
![](./13.png)
![](./14.png)
![](./15.png)
![](./16.png)
![](./17.png)
![](./18.png)
![](./19.png)
![](./20.png)
![](./21.png)
![](./22.png)
![](./23.png)
![](./24.png)
