# 跳过广告在线更新托管模板

把本目录三个文件放到一个公开 GitHub 仓库根目录（或 Cloudflare Pages /
Vercel 静态站），App 的更新源基地址填仓库的 jsDelivr 镜像地址，例如
`https://cdn.jsdelivr.net/gh/<user>/<repo>@main`
（国内可达；也可同时粘贴多个镜像地址，空格分隔，App 依次回退）。

## 以后怎么推规则（不用装包）
改 `rules.json`：`version` 加 1，增删 `rules`（pkg/text/desc/viewId/
category/bottomCorner）或调 `config` 几何阈值/语境词/冷却参数，提交即
上线。App 每天自动拉一次（也可点「立即更新规则」），校验后生效，
失败保留旧配置。安全红线在 App 代码里硬编码，配置突破不了：
危险词永不点、自己/桌面/系统界面永不点、严格包不变、同窗限次上限 2。

## 以后怎么发新版（App 内点更新）
1. 构建新 APK（同 keystore 签名，versionCode 递增）。
2. 把 APK 传到 GitHub Release，算 sha256。
3. 改 `version.json`：versionCode/versionName/apkUrl/sha256/notes，提交。
App 每天检查一次，首页提示有新版；用户点「下载并安装新版」，
App 下载后校验 sha256、包名、签名证书与当前一致，再拉起系统安装界面，
用户点确认安装（安卓不许静默安装）。

## 当前状态
已托管在公开仓库 f12553/adskip-updates。App 更新源基地址：
https://cdn.jsdelivr.net/gh/f12553/adskip-updates@main
（镜像回退可加 https://raw.githubusercontent.com/f12553/adskip-updates/main）
粘贴到 App 设置「更新源地址」一次即可，以后不用重装。
