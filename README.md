# Surge

个人 Surge 模块与分流规则集仓库。

## 去广告净化

### 肯德基去广告
基于肯德基 iOS App 实抓包构建，使用 Map Local 返回空 JSON 避免广告接口无限重试，并拦截追踪域名，保留正常点餐、门店与导航功能。

- 安装链接：
  `https://raw.githubusercontent.com/ouyubaixibao/Surge/main/kfc-adblock.sgmodule`

### 美团外卖去广告
移除开屏广告、首页弹窗/二楼/搜索轮播/角标/信息流广告与运营卡、必点榜横幅、搜索热榜、频道页/闪购页/买药页/神抢手/订单详情页广告与推荐、我的页神券与食安横幅及底部猜你喜欢，并提供底栏神券与我的页模块独立开关。

- 安装链接：
  `https://raw.githubusercontent.com/ouyubaixibao/Surge/main/meituan-waimai.sgmodule`

## 汽车出行

### 一汽丰田丰享汇签到
支持每日定时自动签到与积分变动通知（优先显示厂家积分 `FTMSPoints` 与经销商积分，到期积分提醒，自带防抖冷却）。

- 安装链接：
  `https://raw.githubusercontent.com/ouyubaixibao/Surge/main/faw-toyota-checkin.sgmodule`

## 游戏签到

### 米游社 · 原神（国服）签到
支持国服 `hk4e_cn` 每日定时签到与 Cookie 失效/风控提醒（默认 `08:10`）。

- 安装链接：
  `https://raw.githubusercontent.com/ouyubaixibao/Surge/main/genshin-checkin.sgmodule`

### 火影忍者福利站（QQ 区）签到
基于 QQ 小程序实抓包构建，支持每日签到、情报积分任务查询与领取（默认 `08:15`）。Token 失效后重新打开一次小程序即可自动更新。

- 安装链接：
  `https://raw.githubusercontent.com/ouyubaixibao/Surge/main/naruto-checkin.sgmodule`

## 分流规则集

### NodeSeek 全家桶（NodeSeek.list）
收录 NodeSeek 及关联站点域名（`nodeseek.com`、`nodeseek.org`、`deepflood.com`、`nodeimage.com`、`nodequality.com`、`nodeget.com`），数据综合自 `v2fly/domain-list-community` 与 `Loyalsoldier/surge-rules`。

- 规则集链接：
  `https://raw.githubusercontent.com/ouyubaixibao/Surge/main/NodeSeek.list`
- Surge `[Rule]` 引用示例（将 `Proxy` 替换为你的策略组名）：
  `RULE-SET,https://raw.githubusercontent.com/ouyubaixibao/Surge/main/NodeSeek.list,Proxy,update-interval=86400`

### Muse（Meta AI）分流（Muse.list）
收录 Muse 相关域名及 Meta 共享 CDN（`muse.ai`、`meta.ai`、`metaaivm.com`、`meta.com`、`facebook.com`、`fbcdn.net`、`cdninstagram.com`），建议走美国节点（香港等不支持地区会隐藏部分功能）。

- 规则集链接：
  `https://raw.githubusercontent.com/ouyubaixibao/Surge/main/Muse.list`
- Surge `[Rule]` 引用示例（将 `Proxy` 替换为你的策略组名）：
  `RULE-SET,https://raw.githubusercontent.com/ouyubaixibao/Surge/main/Muse.list,Proxy,update-interval=86400`

### HTTPDNS拦截器（淘宝放行版）(httpdns-blocker.sgmodule)
拦截各 App 的 HTTPDNS（去广告模块的前提），唯独放行阿里 httpdns.alicdn.com，避免淘宝页面卡住。

- 模块链接：
  `https://raw.githubusercontent.com/ouyubaixibao/Surge/main/httpdns-blocker.sgmodule`

