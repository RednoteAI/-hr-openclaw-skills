---
name: xhs-interview-scheduler
description: 在小红书招聘系统（hr.xiaohongshu.com）中安排面试。当用户发送候选人姓名、面试时间、面试官姓名，需要帮候选人排面试时使用。触发词：排面试、安排面试、约面、发面试邀请。
---

# xhs-interview-scheduler

## 用户输入格式

用户发送：**候选人姓名 + 面试时间 + 面试官姓名**

示例：
> "帮我约郭翊峰，明天晚上8点，面试官是半月"

---

## 完整操作流程

### Step 1：确认收到信息，向用户展示选项

收到用户的候选人/时间/面试官信息后，**先不操作系统**，而是向用户询问：

```
好的！帮你安排 [候选人姓名] 的面试，[时间]，面试官 [面试官姓名]。

请选择：

📹 面试方式
  A. 腾讯会议（线上视频）
  B. 赛码网（在线笔试/技术测评）
  C. 现场面试

📱 通知方式（应聘者）
  1. 短信通知
  2. 邮件通知
  3. 短信 + 邮件

请回复如 "A3"，我来帮你安排。
```

### Step 2：获取登录态

```bash
/app/skills/data-fe-common-sso/script/run-sso.sh "/home/node/.openclaw/workspace"
```

输出格式：`common-internal-access-token-prod=AT-xxx`

用 browser 工具将 cookie 注入到 `.xiaohongshu.com` 域：
```
browser action=navigate, profile=openclaw, url=https://hr.xiaohongshu.com
browser action=act, kind=evaluate: document.cookie = "common-internal-access-token-prod=AT-xxx; domain=.xiaohongshu.com; path=/"
```

若返回登录链接，提示用户先登录再操作。

### Step 3：搜索候选人，找到安排面试入口

1. 导航到社招列表：`https://hr.xiaohongshu.com/applicant-manage/social`
2. 快照找到搜索框（通常是 `textbox` ref），输入候选人姓名，回车
3. 在结果列表找到目标候选人，点击「安排面试」按钮

**直接URL方式（已知 applicantId 和 jobId）：**
```
https://hr.xiaohongshu.com/next/arrange-interview/{applicantId}/{jobId}
```

**若找到多个同名候选人**：列出所有候选人（姓名、职位、轮次、部门）让用户确认。

**若找不到「安排面试」**：
- 候选人在简历初筛阶段 → 先「通过初筛」推进到面试环节
- 已淘汰 → 告知用户，询问是否撤销淘汰

### Step 4：关闭引导弹窗

首次进入安排面试页面可能有新手引导浮层，用 evaluate 关闭：
```js
document.querySelector('.guide-close') && document.querySelector('.guide-close').click()
```
或找到「退出」/「关闭」按钮 ref 点击。

### Step 5：填写面试表单

安排面试页面是独立页面（非弹窗），使用 Ant Design 组件。

#### 5.1 填写面试官

- 快照找到第一个 `combobox` ref（面试官搜索框）
- `act kind=type` 输入面试官花名/姓名
- 等待下拉出现，用 evaluate 点击匹配的 option：
```js
document.querySelector('.ant-select-item-option-content')?.click()
// 或 act kind=act "点击 [面试官名]"
```

#### 5.2 填写面试日期（关键！用 evaluate，不要用 type）

**日期选择器必须通过日历 UI 点击，直接 type/fill 无法触发 React 受控组件更新。**

操作步骤：
1. `act kind=click` 点击开始日期 textbox（ref=eXX）打开日历
2. 用 evaluate 跳转到目标月份：
```js
// 点下一月按钮
document.querySelector('.ant-calendar-next-month-btn')?.click()
```
3. 用 evaluate 精确点击目标日期（用 title 属性精确匹配，避免跨月日期错误）：
```js
const cells = document.querySelectorAll('td[title]');
for(const c of cells) {
  if(c.getAttribute('title') === '2026年3月27日') {
    c.querySelector('.ant-calendar-date')?.click() || c.click();
    break;
  }
}
```
4. 结束日期同上操作

> ⚠️ 直接点 `.ant-calendar-date` 按数字匹配容易点到上月溢出格，**必须用 title 属性精确匹配**。

#### 5.3 填写面试时间（唯一可靠方法：snapshot → 找 button ref → click）

**⚠️ 关键：不要用 evaluate 遍历 li 来点击，必须用 snapshot 找 button ref！**

操作步骤：
1. `act kind=click ref=eXX`（时间 textbox）打开面板
2. 立刻执行 `snapshot`
3. 面板展开后 snapshot 里会出现所有时间 button，格式如：
   ```
   button "21" [ref=e56]    ← 小时
   button "00" [ref=e59]    ← 分钟（nth=1 表示第二列）
   ```
4. 用 `act kind=click ref=e56` 点小时，`act kind=click ref=e59` 点分钟（00）
5. 面板自动关闭，textbox 值会正确更新

然后用同样方式点开结束时间框，snapshot 找 ref，点 22 和 00。

> ⚠️ 不要用 evaluate 遍历 li + innerText 匹配 — 两个 panel 的 li 混在一起，下标不可靠，且点击结果不稳定。
> ⚠️ 不要用 nativeInputValueSetter 强制写值 — React 提交时会用内部 state 覆盖 DOM value。
> ⚠️ 填完时间后不要再点其他字段 — 任何 re-render 都会重置时间 state，要先填好所有其他字段，**最后填时间，然后立刻提交**。

**正确顺序：**
1. 填面试官
2. 选日期
3. 选视频面试 radio
4. 选含代码考核（否）
5. 选视频工具（腾讯会议）
6. **最后填时间（开始 → 结束）**
7. 立刻提交

#### 5.4 选择面试形式

快照找到「视频面试」radio ref，`act kind=click` 点击。

选完视频面试后，页面会新增两个必填字段：
- **含代码考核**：radio「是」/「否」，根据岗位性质选择（AI/算法/infra 通常选「否」）
- **视频工具**：combobox，选「腾讯会议」

**视频工具选择方式（用 evaluate）：**
```js
// 先点开下拉
const all = document.querySelectorAll('.ant-select');
for(const s of all) {
  if(s.innerText.includes('腾讯会议') || s.innerText.includes('请选择视频工具')) {
    s.querySelector('.ant-select-selector')?.click();
    break;
  }
}
// 再选选项
setTimeout(() => {
  const opts = document.querySelectorAll('.ant-select-item-option');
  for(const o of opts) {
    if(o.innerText.includes('腾讯会议')) { o.click(); break; }
  }
}, 300);
```

若 combobox 已显示「腾讯会议」字样且 snapshot 中 value 为 `tecent`，说明已选中，**可直接提交**。

#### 5.5 确认通知设置

默认通知设置通常已满足要求：
- 应聘者：邮件 ✓ 短信 ✓
- 面试官：邮件 ✓ 企业微信 ✓

根据用户在 Step 1 的选择核实，若不符则手动勾选/取消。

### Step 6：提交

快照找到「提 交」button ref，`act kind=click` 点击。

**提交成功标志**：页面跳转到候选人详情页，招聘记录中出现新的安排面试记录。

### Step 7：截图确认，回复用户

截图后告知用户面试已安排成功，包含：候选人、时间、面试官、形式。

---

## 刚性规则

- **必须先询问选项，再操作系统**，不假设默认选择。
- 若找到多个同名候选人，列出所有让用户确认。
- 操作完成后截图确认。

---

## 已知坑点

| 问题 | 解法 |
|---|---|
| 日期 type 无效 | 必须用日历 UI + evaluate 点击 td[title] |
| 跨月日期点错 | 用 `td[title='2026年X月Y日']` 精确匹配，不要用 innerText 数字 |
| 时间选择器误匹配/不生效 | 不要用 evaluate+li，必须 snapshot 找 button ref 后 act click |
| 视频工具选择报错 | 显示腾讯会议但 validate 报错时，直接提交即可（value 已是 tecent） |
| 页面新增字段 | 选视频面试后出现「含代码考核」+「视频工具」两个必填项，需处理 |
| ant-select ref 失效 | snapshot ref 会变，用 evaluate + querySelector 操作更稳定 |
| 时间被 re-render 覆盖 | 点 radio/选其他字段会触发组件重置时间 state，必须最后填时间，填完立刻提交 |
| React input 强制写值无效 | nativeInputValueSetter + dispatchEvent 可改 DOM，但提交时 React 用内部 state 覆盖，无效 |
| 引导浮层遮挡 | 进入安排面试页后先检查并关闭引导弹窗 |
| 登录态失效 | 重新执行 SSO 脚本，重新注入 cookie |

---

## 注意事项

- **面试官搜不到**：尝试花名、真名、邮箱前缀。
- **赛码网**：技术岗在线编程测试，选B时在表单中选择「赛码网」。
- **安排面试页面是独立页面**，不是弹窗，直接 URL 可访问。
- **日历默认停在当前月**，若目标日期在下月，需点「下一月」按钮。
