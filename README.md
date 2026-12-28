# Hia · 你一笔，它一笔

## 项目简介

[Hia 的个人网站](https://tangzhaochu.com/)是一张互动的画纸。留下一条线，小兽会用红铅笔把它接成一只小鸟。

## 快速开始

打开主页，在黄纸上拖动或点一下。也可以按 Tab 选择画纸，方向键选笔迹，回车起笔。右上角的问号可以查看玩法。

## 功能列表

- 合画后可以再飞一次、撤回小兽的一笔或重画。支持暂停和系统的减少动态偏好。
- [Coding 作品](https://tangzhaochu.com/#coding)收录练刻、江湖随机录、江小满、Memphis × Pop Art 3D、极光雪谷与圣诞明信片。点击封面或「体验原作」进入原站。关闭 JavaScript 时仍可使用六个作品链接。
- [AI 手记与实验](https://tangzhaochu.com/#ai)提供日落情境、条件切换和[情境手记](https://tangzhaochu.com/#reading)。情境在浏览器内模拟，不调用模型，不访问日历，不上传或保存选择。

## 配置说明

GitHub Pages 从 `main` 分支根目录发布。主域名为 `https://tangzhaochu.com/`。首页不加载第三方脚本、远程字体或统计服务。各作品在各自的地址运行，登录、存储及服务按原作处理。

## 项目结构

- `index.html` 包含主站及 AI 入口、页面样式、互动脚本和绘制素材。
- `christmas.html` 与 `images/` 保留原有明信片和图片地址。
- `404.html`、`styles.css`、`script.js`、`favicon.svg` 和 `CNAME` 继续服务现有站点。
- 旧链接 `#projects`、`#explore`、`#studio` 可直达作品区，`#notes` 可查看使用与数据说明。

## 测试

在本地静态服务器打开根目录，检查开场、合画、撤回、六件作品的封面和去向、AI 情境及返回。复测键盘、触控、减少动态、关闭 JavaScript 和旧链接。发布后对照 Pages 构建提交与正式首页，并复查 [圣诞明信片](https://tangzhaochu.com/christmas)。

## 变更日志

- 2026 年 12 月 28 日更新 Hia 互动首页、Coding 作品与 AI 情境入口。查看[发布历史](https://github.com/hiack/hiack.github.io/commits/main/)。
