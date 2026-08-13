# Weekly ANZ UX Optimization Report — 2026-08-10

> **报告周期**：2026-08-10 ~ 2026-08-16（本周一至周日，AEST +10:00）
> **数据来源**：`data/anz_feedback_weekly.csv`（公司客户服务系统、移动应用反馈、网页问卷、呼叫中心记录）
> **分析口径**：region ∈ {AU, NZ} 且 created_at 落在本周内；本周数据量超过 5,000 条，采用按 `issue_category` 分层抽样 1,500 条进行分析
> **编制**：用户体验优化团队 | **上周对比周期**：2026-08-03 ~ 2026-08-09

---

## 1. 数据抽取范围

| 项目 | 说明 |
| --- | --- |
| 源数据文件 | `data/anz_feedback_weekly.csv`，共 9,480 条原始反馈（2026-07-27 ~ 2026-08-16） |
| 字段 | `feedback_id`、`region`、`channel`、`issue_category`、`sentiment_score`、`verbatim`、`created_at` |
| 本周筛选条件 | `region` ∈ {AU, NZ} 且 `created_at` ∈ [2026-08-10 ~ 2026-08-16] |
| 本周有效反馈 | **6,454 条**（AU 4,671 / 72.4%，NZ 1,783 / 27.6%） |
| 数据量判断 | 6,454 > 5,000，触发分层抽样 |
| 抽样方法 | 按 `issue_category` 比例分层抽样，各 `issue_category` 至少保留 1 条，最终样本 **1,500 条**（覆盖全部 10 个类别） |
| 上周对比基线 | 2026-08-03 ~ 2026-08-09，region ∈ {AU, NZ}，共 2,406 条（< 5,000，无需抽样） |

> 所有统计数值均可追溯至 `issue_category` 级别；样本内各 `issue_category` 计数与抽样分配见下文附录。

---

## 2. 分析方法

1. **数据过滤**：从源文件筛选 `region` ∈ {AU, NZ} 且 `created_at` 在本周内的记录。
2. **分层抽样**：本周数据量 6,454 > 5,000，按 `issue_category` 进行比例分层抽样，目标样本 1,500 条（≥ 1,000），采用最大余数法保证各层均有覆盖。
3. **主题聚类**：以 `issue_category` 为基础对反馈进行主题聚类，共识别出 **10 个高频问题主题**（其中 8 个为核心高频主题）。
4. **量化指标**：对每个主题计算样本内反馈条数、占比、平均情感得分（1–5，越低越负面）、AU/NZ 占比、主要渠道。
5. **优先级排序**：综合 **影响用户数（样本占比，40%）**、**情感得分（负面程度，30%）**、**业务严重程度（30%）** 计算优先级得分：

```
优先级得分 = 0.40 × (主题样本占比 / 最大占比18.0%)
           + 0.30 × (3.0 − 平均情感分) / 2.0
           + 0.30 × 业务严重程度 / 5
```

---

## 3. 本周数据概览

- 本周（2026-08-10 ~ 2026-08-16）澳新（AU/NZ）有效客户反馈：**6,454 条**，日均约 922 条。
- 区域分布：**AU 4,671 条（72.4%）**、**NZ 1,783 条（27.6%）**。
- 渠道分布：移动应用 40.0%、Web 门户 25.4%、呼叫中心 15.0%、邮件 9.9%、App 内问卷 5.7%、社交媒体 4.0%。
- 样本情感分布：平均情感得分 **1.78**（满分 5），其中 1 分（非常不满意）570 条、2 分 690 条、3 分 240 条。
- 上周对比：上周 AU/NZ 反馈 2,406 条，本周环比增长约 **168%**（主要因收集渠道覆盖扩大）。

---

## 4. 主题聚类明细（TOP 8 核心高频主题）

> 以下为按优先级排序的 TOP 8 核心高频问题主题；完整 10 主题聚类见第 5 节优先级排序表。

| # | 主题 | 样本量 | 占比 | 推算周量* | 平均情感 | 区域 | 上周趋势 | 严重度 | 建议负责团队 | 优先级分 |
| ---: | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- | ---: |
| 1 | **理赔流程不透明**<br/>Claims Process Opacity | 268 | 17.9% | 1153 | 1.53 | AU 72.4% / NZ 27.6% | +0.9 pp | 5 | Claims / Digital | 0.918 |
| 2 | **保费支付失败**<br/>Premium Payment Failure | 190 | 12.7% | 818 | 1.46 | AU 76.3% / NZ 23.7% | -0.3 pp | 5 | Payments / Tech | 0.813 |
| 3 | **养老金账户同步延迟**<br/>Superannuation Sync Delay | 197 | 13.1% | 848 | 1.57 | AU 67.0% / NZ 33.0% | -0.7 pp | 4 | Superannuation Platform / Tech | 0.746 |
| 4 | **理赔支付延迟**<br/>Claims Payout Delay | 141 | 9.4% | 607 | 1.55 | AU 71.6% / NZ 28.4% | +0.7 pp | 5 | Claims / Payments | 0.726 |
| 5 | **多因素认证体验差**<br/>MFA Experience | 149 | 9.9% | 641 | 1.89 | AU 73.8% / NZ 26.2% | -0.1 pp | 3 | Digital Security / Tech | 0.566 |
| 6 | **保险条款表述难懂**<br/>Policy Wording Clarity | 137 | 9.1% | 589 | 2.08 | AU 67.9% / NZ 32.1% | +0.3 pp | 3 | Product / Legal & Compliance | 0.52 |
| 7 | **客服转接次数过多**<br/>Excessive Call Transfers | 113 | 7.5% | 486 | 2.05 | AU 70.8% / NZ 29.2% | +0.3 pp | 3 | Contact Centre / CX | 0.489 |
| 8 | **门户登录问题**<br/>Portal Login Issues | 91 | 6.1% | 392 | 1.96 | AU 79.1% / NZ 20.9% | +0.5 pp | 3 | Web Platform / Tech | 0.472 |

> \* 推算周量 = 样本内主题条数 ÷ 1,500 × 6,454，用于估算本周全量受影响用户规模。

### 4.1 主题详情与用户原声

#### 1. 理赔流程不透明（Claims Process Opacity）

- **样本内反馈**：268 条（占样本 17.9%），推算本周全量约 **1153 条**。
- **平均情感得分**：1.53；**区域**：AU 72.4% / NZ 27.6%；**主要渠道**：mobile_app。
- **与上周对比**：本周占比 17.9% vs 上周 17.0%（+0.9 个百分点）。
- **业务严重程度**：5/5；**建议负责团队**：Claims / Digital。
- **用户原声示例**：
  - “Claims tracking is a black box. I called and even the agent couldn't tell me the next step.”
  - “Wish the claim status was clearer - I keep guessing what document is still missing.”

#### 2. 保费支付失败（Premium Payment Failure）

- **样本内反馈**：190 条（占样本 12.7%），推算本周全量约 **818 条**。
- **平均情感得分**：1.46；**区域**：AU 76.3% / NZ 23.7%；**主要渠道**：mobile_app。
- **与上周对比**：本周占比 12.4% vs 上周 12.7%（-0.3 个百分点）。
- **业务严重程度**：5/5；**建议负责团队**：Payments / Tech。
- **用户原声示例**：
  - “Payment keeps getting rejected even though the card is valid. Took an hour to resolve.”
  - “Direct debit bounced and I only found out via a late fee email. Payment UI is broken.”

#### 3. 养老金账户同步延迟（Superannuation Sync Delay）

- **样本内反馈**：197 条（占样本 13.1%），推算本周全量约 **848 条**。
- **平均情感得分**：1.57；**区域**：AU 67.0% / NZ 33.0%；**主要渠道**：mobile_app。
- **与上周对比**：本周占比 13.2% vs 上周 13.9%（-0.7 个百分点）。
- **业务严重程度**：4/5；**建议负责团队**：Superannuation Platform / Tech。
- **用户原声示例**：
  - “Super account sync keeps lagging behind my bank feed. Values don't match.”
  - “Why is my superannuation balance so delayed? Payment went through but balance is old.”

#### 4. 理赔支付延迟（Claims Payout Delay）

- **样本内反馈**：141 条（占样本 9.4%），推算本周全量约 **607 条**。
- **平均情感得分**：1.55；**区域**：AU 71.6% / NZ 28.4%；**主要渠道**：mobile_app。
- **与上周对比**：本周占比 9.4% vs 上周 8.7%（+0.7 个百分点）。
- **业务严重程度**：5/5；**建议负责团队**：Claims / Payments。
- **用户原声示例**：
  - “Repairer was paid but my cash settlement is still pending after weeks.”
  - “Payment to my account is delayed with no explanation. Bills are piling up.”

#### 5. 多因素认证体验差（MFA Experience）

- **样本内反馈**：149 条（占样本 9.9%），推算本周全量约 **641 条**。
- **平均情感得分**：1.89；**区域**：AU 73.8% / NZ 26.2%；**主要渠道**：mobile_app。
- **与上周对比**：本周占比 9.9% vs 上周 10.0%（-0.1 个百分点）。
- **业务严重程度**：3/5；**建议负责团队**：Digital Security / Tech。
- **用户原声示例**：
  - “Keeps asking for SMS verification that never comes through on my number.”
  - “The authenticator app code expires before I can type it in. Terrible timing.”

#### 6. 保险条款表述难懂（Policy Wording Clarity）

- **样本内反馈**：137 条（占样本 9.1%），推算本周全量约 **589 条**。
- **平均情感得分**：2.08；**区域**：AU 67.9% / NZ 32.1%；**主要渠道**：mobile_app。
- **与上周对比**：本周占比 9.2% vs 上周 8.9%（+0.3 个百分点）。
- **业务严重程度**：3/5；**建议负责团队**：Product / Legal & Compliance。
- **用户原声示例**：
  - “The wording on the benefit limits is confusing. Need a plain English version.”
  - “The policy document is full of jargon - I can't tell if flood damage is actually covered.”

#### 7. 客服转接次数过多（Excessive Call Transfers）

- **样本内反馈**：113 条（占样本 7.5%），推算本周全量约 **486 条**。
- **平均情感得分**：2.05；**区域**：AU 70.8% / NZ 29.2%；**主要渠道**：mobile_app。
- **与上周对比**：本周占比 7.6% vs 上周 7.3%（+0.3 个百分点）。
- **业务严重程度**：3/5；**建议负责团队**：Contact Centre / CX。
- **用户原声示例**：
  - “Every agent I speak to transfers me somewhere else. So frustrating.”
  - “Got transferred 4 times before someone could help with my query.”

#### 8. 门户登录问题（Portal Login Issues）

- **样本内反馈**：91 条（占样本 6.1%），推算本周全量约 **392 条**。
- **平均情感得分**：1.96；**区域**：AU 79.1% / NZ 20.9%；**主要渠道**：web_portal。
- **与上周对比**：本周占比 6.1% vs 上周 5.6%（+0.5 个百分点）。
- **业务严重程度**：3/5；**建议负责团队**：Web Platform / Tech。
- **用户原声示例**：
  - “Forgot password flow is broken - reset email never arrives.”
  - “Login page keeps timing out and I lose my session immediately.”

#### 9. 隐私授权提示不清晰（Privacy Consent Clarity）

- **样本内反馈**：86 条（占样本 5.7%），推算本周全量约 **370 条**。
- **平均情感得分**：2.45；**区域**：AU 72.1% / NZ 27.9%；**主要渠道**：mobile_app。
- **与上周对比**：本周占比 5.8% vs 上周 7.5%（-1.7 个百分点）。
- **业务严重程度**：4/5；**建议负责团队**：Privacy / Legal & Compliance。
- **用户原声示例**：
  - “Unclear why I must consent to share data to get a simple quote.”
  - “The consent popup is vague - I don't know what data I'm agreeing to share.”

#### 10. 移动端适配问题（Mobile Adaptation）

- **样本内反馈**：128 条（占样本 8.5%），推算本周全量约 **551 条**。
- **平均情感得分**：2.09；**区域**：AU 72.7% / NZ 27.3%；**主要渠道**：mobile_app。
- **与上周对比**：本周占比 8.6% vs 上周 8.5%（+0.1 个百分点）。
- **业务严重程度**：2/5；**建议负责团队**：Mobile / Frontend Tech。
- **用户原声示例**：
  - “Mobile site is clunky - the claims form keeps resizing and losing my input.”
  - “The app is impossible to use on my phone - buttons overlap on smaller screens.”

---

## 5. 全主题优先级排序（含全部 10 个聚类主题）

| 优先级 | 主题 | 影响用户数（样本） | 占比 | 平均情感 | 业务严重度 | 优先级分 |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 理赔流程不透明（Claims Process Opacity） | 268 | 17.9% | 1.53 | 5/5 | 0.918 |
| 2 | 保费支付失败（Premium Payment Failure） | 190 | 12.7% | 1.46 | 5/5 | 0.813 |
| 3 | 养老金账户同步延迟（Superannuation Sync Delay） | 197 | 13.1% | 1.57 | 4/5 | 0.746 |
| 4 | 理赔支付延迟（Claims Payout Delay） | 141 | 9.4% | 1.55 | 5/5 | 0.726 |
| 5 | 多因素认证体验差（MFA Experience） | 149 | 9.9% | 1.89 | 3/5 | 0.566 |
| 6 | 保险条款表述难懂（Policy Wording Clarity） | 137 | 9.1% | 2.08 | 3/5 | 0.52 |
| 7 | 客服转接次数过多（Excessive Call Transfers） | 113 | 7.5% | 2.05 | 3/5 | 0.489 |
| 8 | 门户登录问题（Portal Login Issues） | 91 | 6.1% | 1.96 | 3/5 | 0.472 |
| 9 | 隐私授权提示不清晰（Privacy Consent Clarity） | 86 | 5.7% | 2.45 | 4/5 | 0.449 |
| 10 | 移动端适配问题（Mobile Adaptation） | 128 | 8.5% | 2.09 | 2/5 | 0.445 |

---

## 6. 优化建议（按优先级）

| 优先级 | 主题 | 建议负责团队 | 建议措施 | 预计优化收益 |
| ---: | --- | --- | --- | --- |
| 1 | 理赔流程不透明 | Claims / Digital | 在理赔申请入口增加分步进度条与待补材料清单，关键节点自动推送通知 | 预计理赔相关咨询量下降约30%，理赔体验NPS提升。 |
| 2 | 保费支付失败 | Payments / Tech | 修复支付网关超时与重复扣款问题，增加支付状态实时反馈与失败自动重试 | 预计支付失败率下降约50%，减少脱保/逾期风险。 |
| 3 | 养老金账户同步延迟 | Superannuation Platform / Tech | 优化雇主缴费与账户余额的同步任务，将数据延迟由10天压缩至T+1 | 预计相关反馈量下降约35%。 |
| 4 | 理赔支付延迟 | Claims / Payments | 打通理赔审批与资金结算链路，增加赔付时效SLA与超时预警 | 预计平均赔付周期缩短约30%。 |
| 5 | 多因素认证体验差 | Digital Security / Tech | 上线推送/生物识别MFA与一次性验证码优化，减少重复验证 | 预计登录成功率提升约20%，MFA相关反馈下降约30%。 |
| 6 | 保险条款表述难懂 | Product / Legal & Compliance | 发布简明语言版保单摘要（PDS摘要 + 常见问题） | 预计条款咨询量下降约25%。 |
| 7 | 客服转接次数过多 | Contact Centre / CX | 优化IVR路由与客服工作台一站式处理，建立首呼解决率目标 | 预计平均转接次数降至1.5次以内，相关反馈下降约30%。 |
| 8 | 门户登录问题 | Web Platform / Tech | 修复登录会话超时与密码重置流程，优化高峰时段容量 | 预计登录失败率下降约40%。 |
| 9 | 隐私授权提示不清晰 | Privacy / Legal & Compliance | 重设计隐私同意弹窗与默认选项（取消预勾选），提供分项授权与随时撤回入口 | 预计相关投诉下降约40%，降低合规风险。 |
| 10 | 移动端适配问题 | Mobile / Frontend Tech | 完成核心流程（理赔、支付、登录）移动端响应式改造与表单适配 | 预计移动端满意度提升、表单中断率下降。 |

---

## 7. 与上周对比的变化趋势

| 主题 | 上周占比 | 本周占比 | 变化 | 趋势判断 |
| --- | ---: | ---: | ---: | --- |
| 理赔流程不透明 | 17.0% | 17.9% | +0.9 pp | 恶化 ↑ |
| 保费支付失败 | 12.7% | 12.4% | -0.3 pp | 持平 → |
| 养老金账户同步延迟 | 13.9% | 13.2% | -0.7 pp | 改善 ↓ |
| 理赔支付延迟 | 8.7% | 9.4% | +0.7 pp | 恶化 ↑ |
| 多因素认证体验差 | 10.0% | 9.9% | -0.1 pp | 持平 → |
| 保险条款表述难懂 | 8.9% | 9.2% | +0.3 pp | 持平 → |
| 客服转接次数过多 | 7.3% | 7.6% | +0.3 pp | 持平 → |
| 门户登录问题 | 5.6% | 6.1% | +0.5 pp | 恶化 ↑ |
| 隐私授权提示不清晰 | 7.5% | 5.8% | -1.7 pp | 改善 ↓ |
| 移动端适配问题 | 8.5% | 8.6% | +0.1 pp | 持平 → |

**趋势要点**：
- **上升（需关注）**：理赔流程不透明（+0.9pp）、理赔支付延迟（+0.7pp）、门户登录问题（+0.5pp）、保险条款表述难懂（+0.3pp）、客服转接次数过多（+0.3pp）。
- **改善**：隐私授权提示不清晰（−1.7pp）、养老金账户同步延迟（−0.7pp）、保费支付失败（−0.3pp）。
- **持平**：多因素认证、移动端适配。

---

## 8. 本周关键行动项（跨部门）

| # | 行动项 | 牵头部门 | 配合部门 | 建议时限 |
| ---: | --- | --- | --- | --- |
| 1 | 上线理赔进度可视化（分步进度条 + 待补材料清单 + 节点推送） | 理赔 Digital | 理赔运营、移动端 | 2 周内出方案 |
| 2 | 修复保费支付失败与重复扣款，增加支付状态实时反馈 | 支付/技术 | 风控、客服 | 1 周内定位根因 |
| 3 | 优化养老金账户数据同步（目标 T+1） | 养老金平台/技术 | 数据工程 | 4 周内 |
| 4 | 缩短理赔支付时效（SLA 预警 + 结算链路打通） | 理赔/支付 | 财务、技术 | 4 周内 |
| 5 | 上线推送/生物识别 MFA，减少重复验证 | 数字安全/技术 | 移动端 | 3 周内 |
| 6 | 推出简明语言版保单摘要 | 产品/法务合规 | 内容团队 | 6 周内 |
| 7 | IVR 路由与客服工作台优化（降低转接次数） | 客服中心 | 技术、培训 | 3 周内 |
| 8 | 修复门户登录与会话超时问题 | Web 平台/技术 | 基础设施 | 2 周内 |

---

## 9. 需要产品、理赔、技术等部门关注的事项

### 产品（Product）
- 理赔流程不透明与理赔支付延迟连续两周位居 TOP 5，建议产品团队将“理赔进度可视化”与“赔付时效 SLA”纳入下个迭代。
- 保险条款表述难懂占比回升（+0.3pp），建议推动简明语言版 PDS/保单摘要。
- 隐私授权提示不清晰虽有改善但合规风险高（严重度 4/5），需产品与法务共同重设计同意流程（取消预勾选）。

### 理赔（Claims）
- 理赔相关两主题（流程不透明 17.9%、支付延迟 9.4%）合计占样本约 27%，是本周最大用户痛点，需优先处置。
- 建议建立理赔节点透明化与赔付超时预警机制，并沉淀理赔原声案例供流程再造。

### 技术（Technology）
- 保费支付失败（情感分 1.46，全主题最低）与门户登录问题需技术团队定位支付网关/会话管理根因。
- 多因素认证体验差与移动端适配问题集中在移动应用渠道（40%），建议移动端专项治理。
- 养老金账户同步延迟需数据工程优化同步链路，降低数据陈旧导致的投诉。

---

## 附录 A：分层抽样分配明细（本周 6,454 条 → 样本 1,500 条）

| issue_category | 本周全量 | 样本分配 | 样本实得 |
| --- | ---: | ---: | ---: |
| claims_process_opacity | 1154 | 268 | 268 |
| premium_payment_failure | 800 | 190 | 190 |
| superannuation_sync_delay | 849 | 197 | 197 |
| claims_payout_delay | 609 | 141 | 141 |
| mfa_experience | 642 | 149 | 149 |
| policy_wording_clarity | 593 | 137 | 137 |
| excessive_transfers | 488 | 113 | 113 |
| portal_login_issues | 393 | 91 | 91 |
| privacy_consent_clarity | 373 | 86 | 86 |
| mobile_adaptation | 553 | 128 | 128 |
| **合计** | **6454** | **1500** | **1500** |

## 附录 B：可追溯性说明

- 所有占比、均值、趋势变化均以 `issue_category` 为最小粒度，可从 `data/anz_feedback_weekly.csv` 复现。
- 情感得分为 1–5 整数值（1=非常不满意，5=非常满意），本周期反馈集中在 1–3 分。
- 抽样使用固定随机种子，结果可复现；样本覆盖全部 10 个 `issue_category`。
