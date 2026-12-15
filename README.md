# 签到中心 · SigninHub

**纯手机端的 AI 平台签到聚合工具**：装上 APK，每天自动签到。不需要电脑、不需要服务器、不需要一直开机挂机。

[⬇️ 下载最新版](https://github.com/Ayanguser/SigninHub/releases/latest) · [📖 更新日志](docs/更新日志.md) · [🐛 问题反馈](https://github.com/Ayanguser/SigninHub/issues)

`Android 8.0+` · `Kotlin` · `本地运行` · `CC BY-NC-SA 4.0`

> 当前版本 **V3.2.3 (406)**，支持 12 家平台、多账号、记录统计、积分资产、任务中心、社区与邀请、应用内 OTA 更新。

---

## 界面预览

![演示](docs/screenshots/00-demo.gif)

| 签到中心 | 记录 | 统计 |
|---|---|---|
| ![](docs/screenshots/01-home.jpg) | ![](docs/screenshots/02-logs.jpg) | ![](docs/screenshots/03-stats.jpg) |

| 配置 | 任务中心 | 关于 / 更新 |
|---|---|---|
| ![](docs/screenshots/04-config.jpg) | ![](docs/screenshots/05-tasks.jpg) | ![](docs/screenshots/06-about.jpg) |

> 真机截图；已隐藏个人账号与头像信息。

---

## 支持平台

| 平台 | 签到方式 | 多账号 | 积分资产 |
|---|---|---|---|
| WorkBuddy（含国际版） | 官方 plugin + billing 协议直连 | ✅ | 可用 / 累计已用 |
| Trae Solo（含国际版） | `Cloud-IDE-JWT` + 设备头 | ✅ | ✅ |
| Qoder（CN / 国际版） | `device_token` / `refreshToken` / 网页 Cookie | ✅ | ✅ |
| MiniMax Code | 自带 `x-signature` / `yy` 签名 | ✅ | ✅ |
| 华为码道 | `delivery → claim → confirm` 三步 | ✅ | ✅ |
| 智谱清言 | 本地算 `X-Sign` | ✅ | ✅ |
| 百度搭子 DuMate | Cookie + `csrftoken` | ✅ | ✅ |
| TeleAgent（中国电信） | Cookie `x-token`，v2 → v3 双协议 | ✅ | ✅ |
| 小浣熊（商汤） | `raccoon_token` JWT + 桌面 grant | ✅ | ✅ |
| 讯飞 Loomy | `loomy_session` token / `auth-session.json`，`first-login` 领每日赠送 | ✅ | ✅ |
| 讯飞 AStudio | `astron-session.json` / Cookie，桌面 `init-app` + `client-popups` 领奖 | ✅ | ✅ |
| 豆包 | 电脑版 WebView 页面签名 + 多账号 | ✅ | ✅ |

> 豆包：签到写接口只认电脑版客户端（`710010702` 为平台风控），软件会提示去电脑版领取；余额与多账号管理可用。

---

## 主要功能

### 签到
- **一键全部签到 / 单卡签到**：每家、每个账号独立结果。
- **每日定时自动签到**：精确闹钟 + 开机自启 + 保活 + 看门狗，息屏也能跑。
- **多账号**：同一平台多个号一起签，积分与状态各自独立。
- **当天已签就跳过**：只有成功 / 已签才跳过，失败下次重试，不会重复签。

### 记录
- **只记有效签到**：`success` / `already` 才算，失败只计数。
- **按账号聚合**：同一天多账号分别显示，不再混成一条。
- **只显示签到所得 `+N`**：不混入总余额，也不会把消耗算成奖励。

### 统计
- 连续天数、活跃天数、成功率、近 30 天积分。
- **26 周签到热力图**：点格子看当天每家详情；今天自动可见；选中态与滚动位置不会被轮询重置。
- 近 30 天堆叠趋势图，一眼看哪天签了哪几家。

### 积分资产
- 当前可用 + **累计已用**，支持多账号切换。
- 一键查询，三态按钮：未查询 / 查询中 / 已查询。

### 任务中心
- **WorkBuddy 成长中心**：每日任务、连登、抽奖、派猫旅行。
- **WorkBuddy 派猫自动执行**：每日签到成功后自动领养 / 到站领奖 / 空闲派出；领奖后立刻再次出发。
- **智谱清言任务中心**：新手任务 / 每日任务一键跑。
- **Qoder 权益中心**：每日 100 Credits 领取，多账号。
- **Loomy 任务中心**：8 项新手 / 进阶任务，最高 10000 积分，支持多账号切换。

### 账号与更新
- 邮箱注册 / 登录 / 找回密码、登录设备下线。
- **GitHub 一键登录**，自动同步昵称与头像。
- **应用内 OTA**：检查 → 下载 → 五道校验 → 安装；也支持 GitHub Releases 覆盖安装。
- **社区与邀请**：QQ 群与六家邀请链接一键复制。
- 深色 / 浅色 / 薄荷三套主题，水滴宠物，捐赠入口。

---

## 安装与首次配置

1. 下载 `SigninHub-v3.2.3-406.apk`，覆盖安装（不需要卸载）。
2. 打开 App → **配置** → 选择平台「登录主账号」；有多号就点「多账号管理」继续加。
3. 点「测试签到」确认凭据可用（测试不写记录）。
4. 打开「每日自动签到」，设置时间。
5. 按提示授予通知、精确闹钟、电池优化白名单，避免息屏后被系统杀掉。

> 升级不会清数据：账号、Cookie、昵称头像、签到记录全部保留。

## 各平台登录方式

- **WorkBuddy**：官方 OAuth，浏览器手机号登录后自动回跳保存。
- **Trae Solo**：Cloud-IDE-JWT / Cookie，支持多设备身份。
- **Qoder**：`device_token` / `refreshToken` / 网页 Cookie，CN 与国际版分开。
- **MiniMax Code**：网页 Cookie + 自带签名。
- **华为码道**：网页登录自动抓 Cookie，失败时可手动粘贴。
- **智谱清言**：网页登录，本地计算 `X-Sign`。
- **百度搭子 DuMate**：网页 Cookie + `csrftoken`。
- **TeleAgent**：Cookie 里的 `x-token`，v2 / v3 双协议。
- **小浣熊**：`raccoon_token` JWT（自动排除游客票）。
- **讯飞 Loomy**：粘贴 `auth-session.json` 或整串 Cookie（`loomy_session=`）；网页登录拿不到 `loomyad` token。
- **讯飞 AStudio**：网页登录自动抓 `astron-session.json` / Cookie；桌面 `init-app` + `client-popups` 领每日 100 积分。
- **豆包**：网页 Cookie（含 `sessionid`），支持多账号；签到写接口需电脑版客户端。

> 每个平台更详细的步骤在 App 内「设置 → 使用说明」。

---

## 隐私与安全

- 所有签到请求在**本机**完成，不上传 Cookie / Token。
- 凭据使用 **Android Keystore + AES/GCM** 加密后存本机。
- 只有登录「我的账号」时，才上传脱敏快照（平台 + 额度读数），不包含凭据。
- OTA 安装包五道校验：大小 / SHA-256 / 包名 / 签名证书 PIN / versionCode 递增。
- 代码开源，可自行审计；发现安全问题欢迎提 Issue。

---

## 从源码构建

环境：JDK 17、Android SDK 34。

```bash
cd android
./gradlew assembleRelease
```

- 签名配置：`android/keystore/keystore.properties`（不入库，丢失后无法覆盖升级）。
- 前端源在 `backend/web/`，构建时 `syncWebAssets` 自动同步到 `android/app/src/main/assets/`。
- 电脑端后端仍保留在 `backend/`（Python 标准库），但**手机端已完全独立，不需要它**。

## 目录结构

```
signin-hub/
├─ android/                 安卓工程（Kotlin + WebView）
├─ backend/web/             内置前端（PWA）
├─ backend/signbot/         可选电脑端后端
├─ docs/                    文档 / BUG 报告 / 截图
├─ release/                 版本归档（APK + CHANGELOG）
└─ tools/                   构建 / 发布 / 校验脚本
```

---

## 常见问题

- **签到失败**：多半是 Cookie / Token 过期，重新登录一次即可。
- **自动签到不准点**：检查通知、精确闹钟、电池优化白名单三项权限。
- **检查更新没反应**：确认网络可达 `aab-account-proxy.pages.dev`；灰度期间可能还没轮到你的设备。
- **覆盖安装会丢数据吗**：不会；账号、Cookie、昵称头像、签到记录都在本机保留。
- **支持 iOS 吗**：目前只有 Android。

---

## 更新日志

- 仓库内：[docs/更新日志.md](docs/更新日志.md)
- 每个版本的完整说明与安装包：[GitHub Releases](https://github.com/Ayanguser/SigninHub/releases)

## 开源声明 / License

本项目采用 **CC BY-NC-SA 4.0（署名-非商用-相同方式共享 4.0 国际）** 许可证开源。

- 允许个人学习、研究、教育用途自由使用。
- 允许修改和二创，但必须署名原作者并附本仓库链接，衍生作品以相同的 CC BY-NC-SA 4.0 开源。
- **禁止任何形式的商业用途**：出售、付费分发、集成进商业产品、企业内部商用、以此收费提供服务等。
- 商业授权请联系作者（GitHub Issue 或仓库主页联系方式）。
- 完整许可证文本见 [`LICENSE`](LICENSE)，第三方素材说明见 [`NOTICE.txt`](NOTICE.txt)。

---

## 捐赠

如果这个软件帮你省了时间，可以请作者喝杯咖啡。设置页「关于」底部有微信 / 支付宝收款码，支持保存或一键复制。

| 微信 | 支付宝 |
|---|---|
| <img src="docs/donate/wechat.jpg" width="320" alt="微信收款码"> | <img src="docs/donate/alipay.jpg" width="320" alt="支付宝收款码"> |
