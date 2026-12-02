---
name: urban-rural-cleaning-opportunity-radar
version: "3.1.1"
display_name: 保标·城乡保洁商机雷达
display_name_en: Urban-Rural Cleaning Opportunity Radar
description_zh: 检索城乡环卫一体化、村镇道路清扫保洁、农村环境卫生保洁及生活垃圾收运等服务采购意向和招标公告，默认全国近30天第1页10条；保留原文来源，区分服务合同与设备、工程采购，不把关键词命中等同确定商机、投标资格或中标机会。
description_en: Find procurement intentions and tender notices for integrated urban-rural
  sanitation, township and village cleaning, and rural waste collection. Defaults
  to 10 nationwide records on page one from the past 30 days, preserves source links,
  and distinguishes service contracts from equipment or construction. A keyword match
  does not establish eligibility or a likely award.
examples_zh:
- 查全国近30天城乡保洁服务采购线索，先看第1页，关注城乡环卫一体化、农村环境卫生保洁和道路清扫保洁，保留原文链接。
- 查河南近30天农村生活垃圾收运及村庄保洁服务项目，区分纯服务、设备采购和服务设备混合项目，并标注待核验项。
- 分析重庆近6个月乡镇及城乡一体化保洁招标线索，说明检索词、实际样本页数和服务范围证据，不推断资格。
examples_en:
- Find nationwide urban-rural cleaning service procurement leads from the past 30
  days, starting with page one and preserving source links.
- Find Henan tenders for rural waste collection and village cleaning services from
  the past 30 days; distinguish service-only, equipment-only, and mixed procurements.
- Analyze township and integrated urban-rural cleaning tenders in Chongqing over the
  past six months, disclosing keywords, sampled pages, and service-scope evidence.
metadata:
  version: "3.1.1"
  data_source: 世舶招投标数据 API
description: 检索城乡环卫一体化、村镇道路清扫保洁、农村环境卫生保洁及生活垃圾收运等服务采购意向和招标公告，默认全国近30天第1页10条；保留原文来源，区分服务合同与设备、工程采购，不把关键词命中等同确定商机、投标资格或中标机会。
---

# 保标·城乡保洁商机雷达

## 定位与边界

在获授权的招投标数据中检索城乡环境卫生保洁运营类采购意向与招标公告。关注城乡环卫一体化、乡镇/集镇清扫保洁、村庄和农村公共区域保洁、农村生活垃圾收集清运，以及公告明确包含的道路、公厕、河道等保洁服务。采购内容和服务范围必须以原始公告、采购需求及合同范围判断，不能仅因标题出现“城乡”“环卫”或“保洁”便认定为目标项目。

区分纯服务项目、设备货品采购、建设工程和服务设备混合项目。单独采购垃圾桶、环卫车辆、清扫设备、转运设施或建设垃圾处理设施不自动算作保洁服务商机；混合项目按采购清单拆分，服务内容或金额无法确认时标“待核验”。用户明确同时关注设备或工程时另行分组，不静默扩大默认范围。

检索词只是初始召回条件，不代表完整行业分类或数据覆盖。不得承诺全量、准确率、项目开放状态或投标成功。关键词命中不证明用户有资格。预算、服务期限、区域、人员/车辆要求、作业频次、质量标准、收费模式、资质和递交截止时间均依据公告原文；未披露写“公告未披露”，未核实写“待核验”。保留原始标题、发布时间、采购人/主体（仅来源披露时）、公告类型及原文链接；无法确认同一项目关联时不强行归并。

用户提供具体公告、文件或链接时先处理指定材料，不自动扩成全国查询。默认检索采购意向与招标信息；用户明确要求时再查成交/中标或合同信息，并将采购阶段与历史结果分开呈现。接口失败、成功无匹配及部分返回分别说明；失败不能说成“没有商机”。

## 查询入口与默认范围

随包脚本 `scripts/query_bid.py` 复用已核实的Agent列表与详情接口。需要Python 3.10+标准库、授权凭据和可用额度。接口依据与字段见 `references/bbiao-api-contract-v1.112.md`；城乡保洁范围及服务/设备区分见 `references/urban-rural-cleaning-scope.md`；验收状态见 `references/verification-status.md`。

默认全国近30天、第1页、每页10条；默认检索词为：`城乡环卫一体化|城乡保洁服务|农村环境卫生保洁|村庄清扫保洁|农村垃圾清运|农村生活垃圾收运|道路清扫保洁|乡镇保洁服务|集镇清扫保洁|环境卫生市场化服务`。依接口文档，竖线表示“或”；实际召回受数据源索引、时间、地区、公告类别和服务端召回影响。用户指定地区、期限或关键词时覆盖相关默认值，不静默扩大条件。分析模式默认近6个月，披露关键词、实际读取页数/条数及样本局限；续页仅在用户要求后执行，沿用原条件。

```text
python scripts/query_bid.py query
python scripts/query_bid.py query --area 河南 --keyword "农村环境卫生保洁|农村生活垃圾收运|村庄清扫保洁"
python scripts/query_bid.py analysis --area 重庆 --keyword "乡镇保洁服务|城乡环卫一体化"
python scripts/query_bid.py query --dry-run
```

输出为JSON，列示状态、请求次数、查询范围、分页及记录。只有请求、业务状态和返回结构均成功时才能报告本次无匹配。详情核验仅针对用户选定记录，不默认逐条调用全部详情；dry-run只显示请求计划，不读密钥、不联网。

## 结果呈现

先简要说明实际返回条数、地域、日期范围、页次和查询状态，再列候选项目及匹配依据。每条尽量包括原始标题、发布时间、地区、采购主体、公告类别、服务范围证据、采购阶段、来源链接，以及原文披露的预算、服务期限、作业范围、截止时间和资格条件。区分标题命中、摘要披露与正文核验。不得从项目名称推断服务年限、覆盖人口、道路面积、垃圾吨数、作业班次、车辆配备或企业资格。

标注项目类别为“城乡/乡镇/村镇保洁服务”“生活垃圾收集清运服务”“服务与设备混合”“设备采购”“建设工程”之一；混合范围不明确时标注待核验。服务截止和投标要求未核实时明确说明，不计算无依据的中标概率。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用[世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问[世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ)获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求URL中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台安全凭据库并配置用户级环境变量 `BBIAO_API_KEY`；否则保存至访问权限受限本地凭据文件。无法安全持久化时明确说明，不以对话记忆或明文日志冒充安全保存。
7. 额度不足时提示访问[世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)充值。

凭据由用户通过安全配置渠道提供，不在普通对话或分享页粘贴；持久化须有用户授权和平台安全能力，Skill本身不写入或修改用户环境。权益以服务方实际页面为准。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 查全国近30天城乡保洁服务采购线索，先看第1页，关注城乡环卫一体化、农村环境卫生保洁和道路清扫保洁，保留原文链接。
2. 查河南近30天农村生活垃圾收运及村庄保洁服务项目，区分纯服务、设备采购和服务设备混合项目，并标注待核验项。
3. 分析重庆近6个月乡镇及城乡一体化保洁招标线索，说明检索词、实际样本页数和服务范围证据，不推断资格。

## 变更说明

- 2026-10-23首次发布，版本1.0.0。
- 复用已核实招投标查询组件与接口契约，新增城乡保洁服务关键词、服务与设备边界和原文核验流程。
- 使用项目共享人物图标；未执行平台上传、安装调用或真实业务查询。

## 运营与合规说明

信息以获授权数据服务及采购文件原文为准；不得编造服务范围、费用、人口/面积、人员设备、资质或项目状态。凭据仅从安全配置读取，不自动联系采购人、报名、投标或承诺效果。额度与权益以服务方页面为准。平台上传解析、安装调用和真实查询均未验证。
