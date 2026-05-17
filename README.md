# 微信读书工具集

基于微信读书开放 API 构建的两个小工具，均为单页 HTML，无需安装，输入 API Key 即用。

## 工具列表

### 📊 书单诚实报告
> 告诉你那些微信读书不会说的真相

- **在线地址**：http://dkfile.net/zzy/weread-report.html
- 书架转化率 · 弃读图鉴 · 积灰排行榜 · 品类陷阱 · 机会榜

### 🧠 阅读人格画像
> 分析你的阅读风格，生成专属人格标签

- **在线地址**：http://dkfile.net/zzy/reading-persona.html

## 使用方法

1. 前往 [weread.qq.com/r/weread-skills](https://weread.qq.com/r/weread-skills) 获取 API Key
2. 打开工具链接，输入 API Key，点击生成

## 技术说明

- 纯前端单页应用，数据不离开浏览器
- 通过 Cloudflare Worker 代理解决跨域限制
