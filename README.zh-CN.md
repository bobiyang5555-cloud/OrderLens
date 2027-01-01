# OrderLens 免费版 · v0.3.0

作者 Nikki Yang · [下载 Windows 版 ZIP](https://github.com/bobiyang5555-cloud/OrderLens/releases/download/v0.3.0/OrderLens-Windows-x64-0.3.0.zip) · [版本说明与校验值](https://github.com/bobiyang5555-cloud/OrderLens/releases/tag/v0.3.0)

[English](README.md) · [中文使用指南](docs/guide.zh-CN.md) · [English user guide](docs/guide.en.md)

**目前仅支持 Windows 11 x64。** 个人和店铺可免费自用。转售、重新分发或对外托管须另行授权。请在安装或导入前阅读[软件使用许可协议](OrderLens-Free-License.zh-CN.md)，入库前核对识别结果。

在集换社「我卖出的」里录一段滚动视频，回到电脑导入。核对订单号和金额后，就能按月看成交、按状态查订单，或导出 CSV。

![工作台结构示意，使用虚构订单](docs/dashboard.svg)

**Windows 11 x64** · 本机 n8n · 中英文界面 · 无需付费 OCR 接口

## 第一次使用，先试三笔示例

1. 在 GitHub 的 **Releases** 中打开 **0.3.0** 正式版，从 **Assets** 下载 `OrderLens-Windows-x64-0.3.0.zip`。GitHub 自动生成的源码包不含客户端。
2. 完整解压，启动本机 n8n，双击 `OrderLens.exe`。
3. 按[连接指南](docs/guide.zh-CN.md#首次连接)导入一次 [OrderLens.json](OrderLens.json)，新建专用凭证。
4. 点击「检查并试跑」。预期识别出 **3 笔，共 ¥525.40**，过滤 3 次重复观察。示例不会写进历史订单。

## 从导入到对账

| 操作 | 工作台会做什么 |
| --- | --- |
| 导入 | 一次最多 20 张截图或一段竖屏录屏。浏览器按播放顺序提取画面。 |
| 核对 | Windows 识别中文，n8n 校验编号、时间、金额和状态。点击时间可对照原帧。 |
| 保存 | 只保存勾选项。相同记录跳过，金额或状态发生变化时确认后再覆盖。 |
| 对账 | 按交易月份看每日已完成实付，筛选订单状态，导出当前明细。 |

## 数据保存在什么地方

工作台把筛选后的 OCR 文本和坐标交给本机 n8n，原始截图和录屏不会传给 n8n。核对后的订单存放在 `OrderLensFreeSales03` 表。请自行备份 n8n 持久化数据和导出的 CSV。

只导入工作流时，输入是结构化 OCR 数据。要直接上传录屏、识别截图和查看报表，请同时使用 Windows 客户端。

## 当前范围

支持集换社中文卖出列表、单店铺和人民币。切换英文只改变界面和导出语言，不改变识别平台。无需提供集换社账号密码。订单由你主动导入，实付金额未扣除成本和手续费。

识别录屏期间请保持标签页在前台。大额订单、识别断档和黄色提示请对照原始画面检查。客户端尚未签名，运行前请按[使用指南](docs/guide.zh-CN.md)校验文件。
