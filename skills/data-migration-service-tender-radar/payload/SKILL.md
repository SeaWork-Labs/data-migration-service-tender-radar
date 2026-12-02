---
name: data-migration-service-tender-radar
version: "1.0.0"
display_name: "数据迁移服务招投标商机雷达"
display_name_en: "Data Migration Service Tender Radar"
description_zh: "数据迁移服务招投标商机雷达，依托世舶招投标数据 API，聚焦全国数据迁移实施服务的招标公告、中标结果、采购意向与变更澄清，覆盖数据库迁移、系统上云迁移、机房搬迁数据迁移、存储迁移、异构与国产化替代迁移、历史与存量数据迁移、数据迁移与割接、迁移验证与回退等服务类采购。帮助用户快速发现匹配项目、查看采购人、预算、截止与中标信息，默认全国近30天第1页，分析默认近6个月有限样本。按公告原文区分迁移实施服务、含迁移的集成项目与纯软件/硬件购置，分别标注；数据迁移、迁移仅作背景提及时标「同词跨域命中」。工具、工期、资质以公告原文为准，不预设迁移方案，不代为选型投标。排除存储硬件、云资源租用、数据备份、同步软件产品、数据库软件与运维服务。"
description_en: "Find tender, award, intent and change notices for data migration services nationwide: database migration, system-to-cloud migration, relocation migration, storage migration, heterogeneous and localization substitution migration, legacy/existing data migration, migration with cutover, and cutover verification/rollback. Filter by type, region, time, amount and purchaser; output lists with verification status. Default page one nationwide, 30 days; analysis to six months, sampled. Distinguish migration services, integration projects including migration, and pure software/hardware purchases; mark cross-domain hit when migration appears only as background. Tools, schedule and qualifications follow source notices. Excludes storage hardware, cloud resource rental, data backup, sync software, database software and O&M services."
description: "数据迁移服务招投标商机雷达，依托世舶招投标数据 API，聚焦全国数据迁移实施服务的招标公告、中标结果、采购意向与变更澄清，覆盖数据库迁移、系统上云迁移、机房搬迁数据迁移、存储迁移、异构与国产化替代迁移、历史与存量数据迁移、数据迁移与割接、迁移验证与回退等服务类采购。帮助用户快速发现匹配项目、查看采购人、预算、截止与中标信息，默认全国近30天第1页，分析默认近6个月有限样本。按公告原文区分迁移实施服务、含迁移的集成项目与纯软件/硬件购置，分别标注；数据迁移、迁移仅作背景提及时标「同词跨域命中」。工具、工期、资质以公告原文为准，不预设迁移方案，不代为选型投标。排除存储硬件、云资源租用、数据备份、同步软件产品、数据库软件与运维服务。"
examples_zh:
  - "帮我找最近30天全国范围内的数据迁移服务项目招标，先看第1页。"
  - "查一下政务云上云迁移实施服务的中标结果。"
  - "分析近6个月金融与政务行业数据迁移服务采购趋势，说明样本范围。"
examples_en:
  - "Find recent data migration service tenders nationwide in the last 30 days, starting with page one."
  - "Check the awarded result of a government cloud migration implementation service."
  - "Analyze the last 6 months data migration service procurement trend across finance and government sectors, stating sample limits."
---

# 数据迁移服务招投标商机雷达

## 定位与边界
面向数据迁移实施服务供应商发现公开招采线索。根据公告采购标的识别数据库迁移、系统上云迁移、机房搬迁数据迁移、存储迁移、异构平台迁移、国产化/信创替代迁移、历史与存量数据迁移、数据迁移与割接、迁移验证与回退等服务形态；用户指定类型、地区或排除项时优先按其要求筛选，不假定用户资质、迁移能力或具体方案。

存储硬件（存储阵列、存储服务器）、云资源租用、数据备份、同步软件产品、数据库软件与运维服务，不自动视为迁移实施服务；用户明确需求相关货物或服务的，分别标注。综合项目包含数据迁移分项时仅标明已证实内容，不将整包预算、数量或成交金额归属迁移服务。新闻、招聘及无明确采购行为的信息不当作采购公告；范围不足标“待核验”，项目或标段关联不明不强行归并。

采购意向是早期线索，不等于已启动采购；中标成交或候选人公示属于结果或阶段信息，不当作仍可参与项目。迁移工具、范围、工期、停机窗口、资质要求仅依据公告或采购文件记录；关键词命中不等于公开可参与或供应商符合要求，不虚构事实或中标概率。

## 查询与核验
1. 优先处理用户指定材料或链接，不自动扩大检索。普通查询未指定地域、时间时按 Asia/Shanghai 动态计算全国近30个自然日（含当日），以公告发布时间查询第1页、每页10条。使用 `数据迁移|数据库迁移|上云迁移|机房搬迁数据迁移` 等关键词初筛，按用户指定类型、地区及排除项调整；关键词不保证相关性或完整覆盖。依据已核实接口和任务选择公告类别，不假定支持采购意向分类，不默认拆分多次请求。
2. 先用列表已有字段呈现原始标题、地区、采购人、公告类型、发布时间、金额及其口径、原文链接、匹配依据、采购阶段及迁移或其他采购标签。字段不足标“待核验”，未读正文不写“公告未披露”。说明实际地域、起止日期、日期字段、类别、页码、返回及筛选后条数，并说明“本次默认展示第1页，并非全部数据”，不为凑数自动续页。首页日期集中时说明其为窗口内最新记录，不代表窗口内只有当天数据。
3. 用户选定项目或要求资格、截止时间和范围核验时，按需读取正文、有效更正及必要附件，核验迁移类型、源端与目标端、迁移范围与数据量、工具平台、割接与回退方案、工期与停机窗口、配套实施与验收、预算与计价口径、采购方式、资格和关键节点。已读正文确未披露的写“公告未披露”，未读或有疑点写“待核验”。不得仅凭标题确认资格、方案适配或有效报名；准备行动时重新核验最新公告。
4. 用户明确要求下一页且前页有效并有可信 `hasNext=true` 时，沿用原日期、地域、关键词、类别、排序、页大小及过滤规则，仅请求下一页；以公告 ID 和发布时间与已知记录去重，报告原始、重复及新增条数，无前页标识说明去重缺口。末页、全页重复、错误页码、无效记录或业务失败时停止。页大小回显0不等于请求0，关键数据有效时允许主动单页续查，但不代表自动批量完整性已确认。
5. 统计或趋势分析未指定时间时按日历回溯近6个月（含当日；目标月无对应日取月末），优先使用适用且已核实的聚合接口，否则最多读取5页有限样本。说明实际日期、日期字段、页数、条数、筛选、去重单位、金额口径及截断限制；只称样本分析，不将公告数当项目数、样本占比当市场份额或混加预算、中标额与合同额。本次默认分析近6个月，不代表平台只有6个月历史，覆盖、权限及额度以实际为准。
6. 默认不自动全量翻页、逐条详情或批量附件。只读临时失败最多补试一次；鉴权、权限、额度、参数或业务异常停止并保留有效结果。用户明确全量或扩展时说明额度与限制，再依授权执行；不自动联系、投标、订阅或购买。失败说明原因、是否发出业务请求与下一步，不把失败当空结果；最多给1—2项贴合任务的下一步。

## 实际调用入口
随包 `scripts/query_bid.py` 使用 Python 3 标准库；字段与限制见 `references/bbiao-api-contract-v1.112.md`。从技能目录运行示例并按实际条件替换；`--dry-run` 不读密钥、不联网，真实查询需要联网、获授权凭据与额度。
```text
python scripts/query_bid.py query --keyword "数据迁移|数据库迁移|上云迁移|机房搬迁数据迁移|存储迁移|异构平台迁移|国产化替代迁移|数据迁移割接" --classes 招标信息 --dry-run
python scripts/query_bid.py query --keyword "数据迁移|数据库迁移|上云迁移|机房搬迁数据迁移|存储迁移|异构平台迁移|国产化替代迁移|数据迁移割接" --classes 招标信息
python scripts/query_bid.py analysis --keyword "数据迁移|数据库迁移|上云迁移|机房搬迁数据迁移|存储迁移|异构平台迁移|国产化替代迁移|数据迁移割接" --classes 招标信息,中标信息 --max-pages 5
```
仅请求必要数据；按明确要求使用 `--page` 续页，按脚本帮助传入已知前页标识。需要详情时按实际返回的 ID 和发布时间调用 `detail`。运行环境不支持 Python 或平台不允许执行时说明限制，不冒称查询成功。

## API 概览
基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与安全
先读取环境变量 `BBIAO_API_KEY`，从 `BBIAO_SERVER_URL` 读取服务地址，默认 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺密钥立即停止接口调用，访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或安全提供已有密钥；可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。

不自动注册、猜测密钥或显示真实密钥及完整请求地址；优先安全凭据库并同步用户级环境变量，不能设置时用权限受限的本地凭据文件，无法安全持久化要说明。不可将普通会话记忆当安全存储。自定义服务地址须确认可信且获授权。以公告原文及采购文件为准，记录来源和链接，不保证覆盖全部市场。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 帮我找最近30天全国范围内的数据迁移服务项目招标，先看第1页。
2. 查一下政务云上云迁移实施服务的中标结果。
3. 分析近6个月金融与政务行业数据迁移服务采购趋势，说明样本范围。
