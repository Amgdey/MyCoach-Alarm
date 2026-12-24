# MyCoach Alarm

> 面向个人的原生 SwiftUI iOS 效率工具 —— 集成 **MyCoach 课程签出闹钟**、**盖雅排班自动同步与上班闹钟**、**IPVA 双客流服务率** 与 **周服务时长目标追踪**。

[![Platform](https://img.shields.io/badge/iOS-18.0%2B-0d9488?style=flat-square)](https://github.com/Amgdey/MyCoach-Alarm/releases)
[![AlarmKit](https://img.shields.io/badge/iOS%2026%2B-AlarmKit-0d9488?style=flat-square)](https://github.com/Amgdey/MyCoach-Alarm/releases)
[![Release](https://img.shields.io/github/v/release/Amgdey/MyCoach-Alarm?style=flat-square&color=0d9488)](https://github.com/Amgdey/MyCoach-Alarm/releases)

---

## 闹钟演示

iOS 26+ 原生 `AlarmKit` 系统级闹钟提醒效果（Apple Watch 无需单独安装 Watch App，自动联动镜像提醒）：

<table>
  <tr>
    <th align="center">iPhone 锁屏提醒</th>
    <th align="center">Apple Watch 联动提醒</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/images/alarm-demo-iphone.jpg" alt="iPhone 课程签出闹钟锁屏演示" width="260" />
    </td>
    <td align="center">
      <img src="docs/images/alarm-demo-watch.png" alt="Apple Watch 课程签出闹钟联动演示" width="220" />
    </td>
  </tr>
</table>

---

## 应用界面预览

<table>
  <tr>
    <th align="center">课程签出闹钟</th>
    <th align="center">盖雅排班与上班闹钟</th>
    <th align="center">客流与周服务时长目标</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/images/screen-courses.png" alt="课程签出闹钟界面" width="220" />
    </td>
    <td align="center">
      <img src="docs/images/screen-shifts.png" alt="盖雅排班界面" width="220" />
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

### 1. MyCoach 课程签出闹钟
- 通过 Persona 统一账号后台静默登录，前台每 20 分钟自动轮检当日课程，支持后台刷新（`BGAppRefreshTask`）。
- 按课程类型自动计算结束时间并设置系统级签出闹钟（默认：私教答疑 30m / 私教课程 90m / 公开课 50m / 门店支持 60m，均可自定义）。
- iOS 26+ 使用原生 **`AlarmKit`** 强提醒，iOS 18–25 自动回退 Time Sensitive 通知；课程提前签出后自动取消闹钟。

### 2. 盖雅排班与上班闹钟
- 复用 Persona SSO 会话，**无需打开网页即可后台自动刷新盖雅排班**与拉取历史周排班（本地保留近 5 周缓存）。
- 默认首行展示当天排班（`今天` 徽章），历史排班折叠收纳。
- 支持**一键设置 / 取消本周上班闹钟**，可自定义提前响铃时间（15–180 分钟）及二次提醒间隔（5–60 分钟），与课程闹钟名称和配色明确区分。

### 3. IPVA 双客流、服务率与周服务时长目标
- **精准客流 · 服务率（Coach 考核）**：自动同步 IPVA `#/storeFlowV1`，按公司 `onSite` 口径实时计算当前服务率、目标交付课数与剩余差额：
  $$\text{onSite 服务率} = \frac{\text{对客交付次数}}{\text{精准客流} \times \frac{\text{排班天数}}{7}} \times 100\%$$
- **周服务时长目标**：独立卡片实时展示本周已完成服务时长、完成还差（或已超额）时长与进度条；支持按 0.5 小时步进在 15–35 小时（常用 20–25 小时）区间自由调节。
- **门店当周客流**：同步 IPVA `#/passengerGeneralV1` 标准进店客流并展示精准占比。
- **历史周报**：支持查看和同步近 4 周的精准客流、门店客流、私教课数、服务率与服务时长。

---

## 下载与安装

> 📖 **零基础图文教程**：如果你是第一次接触自签或 Xcode 安装，请直接查看 / 下载 **[MyCoach Alarm 安装教程（PDF）](docs/MyCoach-Alarm-安装教程.pdf)**（涵盖 Sideloadly、AltStore / SideStore、UDID 证书与 Xcode 源码真机编译全流程及常见问题）。

请前往 **[Releases](https://github.com/Amgdey/MyCoach-Alarm/releases)** 下载最新版本的无签名安装包（`MyCoachAlarm-x.x.x-unsigned.ipa`）：

- **自签工具安装（推荐）**：下载 Release 中的 `*-unsigned.ipa`，使用 **AltStore**、**SideStore**、**Sideloadly** 或 **TrollStore（巨魔）** 自签安装。
- **个人证书 / UDID 签名安装**：使用个人 Apple Developer 账号或 UDID 个人证书对 `*-unsigned.ipa` 签名后安装。

> **系统要求**：仅支持 iOS 18.0+ 真机使用；iOS 26+ 自动启用系统级 `AlarmKit` 闹钟。

---

## 首次使用

1. 打开 App 输入有效激活码完成**一机一码**联网绑定（绑定凭证加密保存在本机 iOS Keychain，日常使用完全离线）。
2. 阅读并同意免责声明与开源许可。
3. 前往 **「设置 → 账号管理」** 保存 Persona 账号密码（仅加密存储于本机 iOS Keychain）。
4. 首次同步若触发图形验证码，按页面提示手动完成一次验证即可，后续将自动保持会话。

---

## 安全与隐私

- 所有账号密码仅通过 iOS **Keychain（钥匙串）** 加密保存在用户本机，不上传任何第三方服务器。
- 内置诊断日志仅保留本地，绝不记录明文密码、Cookie 或敏感令牌。
- 公开仓库与 Release 安装包均不包含任何个人开发者证书或 `DEVELOPMENT_TEAM`。

---

## 免责声明

本项目为个人效率辅助工具，非任何官方出品。所有数据均来自用户本人合法授权的账号会话，仅供个人时间管理与参考；请勿用于违反所在机构规定或法律法规的用途。
