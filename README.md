# MyCoach Alarm

> 面向个人的原生 SwiftUI iOS 效率工具 —— 集成 **课程签出闹钟**、**排班自动同步与上班闹钟**、**双客流服务率** 与 **周服务时长目标追踪**。

[![Platform](https://img.shields.io/badge/iOS-18.0%2B-0d9488?style=flat-square)](https://github.com/Amgdey/MyCoach-Alarm/releases)
[![AlarmKit](https://img.shields.io/badge/iOS%2026%2B-AlarmKit-0d9488?style=flat-square)](https://github.com/Amgdey/MyCoach-Alarm/releases)
[![Release](https://img.shields.io/github/v/release/Amgdey/MyCoach-Alarm?style=flat-square&color=0d9488)](https://github.com/Amgdey/MyCoach-Alarm/releases)

---

## 闹钟演示

iOS 26+ 原生 `AlarmKit` 系统级闹钟提醒效果（配对手表无需单独安装 Watch App，自动联动镜像提醒）：

<table>
  <tr>
    <th align="center">手机锁屏提醒</th>
    <th align="center">手表联动提醒</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/images/alarm-demo-iphone.jpg" alt="手机课程签出闹钟锁屏演示" width="260" />
    </td>
    <td align="center">
      <img src="docs/images/alarm-demo-watch.png" alt="手表课程签出闹钟联动演示" width="220" />
    </td>
  </tr>
</table>

---

## 应用界面预览

<table>
  <tr>
    <th align="center">课程签出闹钟</th>
    <th align="center">排班同步与上班闹钟</th>
    <th align="center">客流与周服务时长目标</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/images/screen-courses.png" alt="课程签出闹钟界面" width="220" />
    </td>
    <td align="center">
      <img src="docs/images/screen-shifts.png" alt="排班与上班闹钟界面" width="220" />
    </td>
    <td align="center">
      <img src="docs/images/screen-traffic.png" alt="客流与周服务时长目标界面" width="220" />
    </td>
  </tr>
  <tr>
    <th align="center">设置与自定义目标</th>
    <th align="center">一机一码激活界面</th>
    <th align="center"></th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/images/screen-settings.png" alt="设置界面" width="220" />
    </td>
    <td align="center">
      <img src="docs/images/screen-activation.png" alt="一机一码激活界面" width="220" />
    </td>
    <td></td>
  </tr>
</table>

---

## 核心功能

### 1. 课程签出闹钟
- 通过统一工作账号后台静默登录，前台每 20 分钟自动轮检当日课程，支持后台刷新（`BGAppRefreshTask`）。
- 按课程类型自动计算结束时间并设置系统级签出闹钟（默认：私教答疑 30m / 私教课程 90m / 公开课 50m / 门店支持 60m，均可自定义）。
- 支持**课程二次响铃**开关与自定义间隔（1–30 分钟）；已完成课程自动展示实际服务时长并自动取消剩余闹钟。
- iOS 26+ 使用原生 **`AlarmKit`** 强提醒，iOS 18–25 自动回退 Time Sensitive 通知。

### 2. 排班同步与上班闹钟
- 复用统一 SSO 会话，**无需打开网页即可后台自动刷新本周与下周排班**（新增「本周 / 下周 / 全部」三栏切换，提前查看下周班次与上下班时间）。
- 默认首行展示当天排班（`今天` 徽章），历史排班折叠收纳。
- 支持**一键设置 / 取消本周或下周上班闹钟**，支持按**早 / 中 / 晚班分别设置提前量**、二次提醒间隔与**每日收工复盘提醒**。
- 支持一键将排班同步到独立的 iOS **「MyCoach 排班」系统日历**，以及一键清空已添加的日历排班。

### 3. 双客流、服务率与周服务时长目标
- **统一考核卡片**：首页一屏清爽汇总当前服务率、精准客流、对客交付、目标课数、周服务时长进度与门店当周客流占比，计算公式折叠收纳不占空间。
- **精准客流 · 服务率**：按出勤天数实时计算当前服务率、目标交付课数与剩余差额：
  $$\text{服务率} = \frac{\text{对客交付次数}}{\text{精准客流} \times \frac{\text{排班天数}}{7}} \times 100\%$$
- **历史周报与趋势图**：支持极速并发拉取近 4 周客流与课数，内置 Swift Charts 近 4 周服务率柱状趋势图与一键生成脱敏周报长图分享。

### 4. 个性化与系统联动
- **色盘自定义主题色**：内置 6 套精选配色与 iOS 系统色盘自由选色，实时作用于底部导航栏、按钮、进度条与高亮徽章。
- **Siri / 快捷指令**：内置「查询今日排班」「查询本周服务率进度」「立即同步课程」快捷指令。
- **无感更新与双栈授权**：支持 IPv4/IPv6 双栈激活（Wi-Fi 与流量均可直接激活），每 7 天静默复核；自动检测新版本并在「设置」Tab 提示红点。

---

## 下载与安装

> 📖 **零基础图文教程**：如果你是第一次接触自签安装，请直接查看 / 下载 **[MyCoach Alarm 安装教程（PDF）](docs/MyCoach-Alarm-安装教程.pdf)**（涵盖 Sideloadly、AltStore / SideStore、个人 UDID 证书安装全流程及常见问题）。

请前往 **[Releases](https://github.com/Amgdey/MyCoach-Alarm/releases)** 下载最新版本的无签名安装包（`MyCoachAlarm-x.x.x-unsigned.ipa`）：

- **自签工具安装（推荐）**：下载 Release 中的 `*-unsigned.ipa`，使用 **AltStore**、**SideStore**、**Sideloadly** 自签安装。
- **个人证书 / UDID 签名安装**：使用个人开发者账号或 UDID 个人证书对 `*-unsigned.ipa` 签名后安装。

> **系统要求**：仅支持 iOS 18.0+ 真机使用；iOS 26+ 自动启用系统级 `AlarmKit` 闹钟。

---

## 首次使用

1. 打开 App 输入有效激活码完成**一机一码**联网绑定（绑定凭证加密保存在本机 iOS Keychain，日常使用完全离线）。
2. 阅读并同意免责声明与开源许可。
3. 前往 **「设置 → 账号管理」** 保存统一工作账号密码（仅加密存储于本机 iOS Keychain）。
4. 首次同步若触发图形验证码，按页面提示手动完成一次验证即可，后续将自动保持会话。

---

## 安全与隐私

- 所有账号密码仅通过 iOS **Keychain（钥匙串）** 加密保存在用户本机，不上传任何第三方服务器。
- 内置诊断日志仅保留本地，绝不记录明文密码、Cookie 或敏感令牌。
- 公开仓库与 Release 安装包均不包含任何个人开发者证书或 `DEVELOPMENT_TEAM`。

---

## 免责声明

本项目为个人效率辅助工具，非任何官方出品。所有数据均来自用户本人合法授权的账号会话，仅供个人时间管理与参考；请勿用于违反所在机构规定或法律法规的用途。
