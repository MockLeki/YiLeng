<p align="center">
  <img src="assets/icon.png" width="80" height="80" alt="译棱图标">
</p>

<h1 align="center">译棱 YiLeng</h1>

<p align="center"><strong>Windows 本地屏幕翻译工具</strong><br>
选中文字、框选字幕，或直接在图片的原位置查看中文译文。</p>

<p align="center">
  <a href="https://yileng-win.netlify.app/">官网下载最新版</a> ·
  <a href="https://yileng-win.netlify.app/#how">在线演示</a> ·
  <a href="YiLeng-project.pdf">一页项目说明</a> ·
  <a href="https://yileng-win.fastblanket64.chatgpt.site/#talk">反馈问题</a>
</p>

**译棱** 是林孝强开发的个人项目。针对图片、视频字幕等不能直接选中文字的场景，它可以识别屏幕中的文字，在本机翻译。首次安装组件后可离线使用，免费版无需注册、激活或订阅。

Windows screen translator with local OCR, on-device translation, live subtitles and in-place image translation.

## 一张图片，多处翻译

下图来自同一张测试图片。按 **Alt + T** 框选整张图片后，译棱会分别处理左上角和右下角的文字。点击图片或按空格键可以反复切换原图与译图，无需再次推理。

| 原图 | 原位覆盖译文 · AI 生成 |
| :---: | :---: |
| [![两处英文分别位于图片的左上角和右下角](assets/before.png)](assets/before.png) | [![两处文字在原位置显示为中文](assets/after.png)](assets/after.png) |

## 试用与验证

1. 打开 [译棱官网](https://yileng-win.netlify.app/)，在图片示例上点击一次查看译图，再点一次切回。网页展示预置样例，无需上传图片。
2. 在 Windows 电脑上下载并完整解压安装包，运行 `译棱.exe`。首次启动按提示安装约 1.3 GB 组件。
3. 将下面的英文粘贴到译棱，选择简体中文，按 **Ctrl + Enter**。再用 **Alt + W** 截取同一句话，比较取词和截图两种方式的结果。

> The next train leaves at half past nine.

核对译文是否保留了“下一班火车”和“九点半”两处信息。下图是实际运行截图，推理耗时因设备而异。

<p align="center"><img src="assets/translation.png" width="420" alt="译棱运行实测，将火车发车时间从英语翻译为简体中文"></p>

## 快捷键

| 操作 | 快捷键 | 使用方式 |
| --- | --- | --- |
| 划词翻译 | Alt + Q | 先选中网页或文档中的文字 |
| 截图翻译 | Alt + W | 框选文字所在区域，松开鼠标识别 |
| 实时字幕 | Alt + E | 框选字幕，文字变化时刷新译文，再按一次停止 |
| 图片翻译 | Alt + T | 框选图片，在原位置查看译文 |
| 打开图片 | Ctrl + O | 在主窗口选择本地图片，也支持拖入和粘贴 |
| 切换与退出 | 空格 / Esc | 在图片窗口切换原图与译图，或关闭窗口 |

## 实现思路

- **桌面交互**　使用 C# 和 WPF 实现全局快捷键、区域选择与图片预览，原图和译图分别保留，切换时不改写原文件。
- **识别与推理**　用 Tesseract 提取文字及位置，通过 llama.cpp 在本机运行腾讯 HY-MT1.5 翻译模型。优先尝试 Vulkan，图形加速不可用时尝试 CPU。
- **连续翻译**　固定区域的识别结果不变时跳过重复翻译。快速修改输入时取消旧请求，避免过期结果覆盖新译文。
- **发布与更新**　两个官网入口共用发布服务和下载计数。管理工具核对版本号和 SHA-256。GitHub 统一链接到官网下载页，避免分发过期安装包。

## 安装与使用限制

- 仅限中国大陆地区下载和使用。推荐 Windows 11 x64、16 GB 内存和至少 4 GB 可用空间。需 .NET Framework 4.8 和 Microsoft Visual C++ x64 运行库。
- 安装包尚未进行 Windows 代码签名。请从官网下载，使用 PowerShell 的 `Get-FileHash` 核对官网公布的 SHA-256，来源或校验值不符时请勿运行。
- 文字、截图和译文在本机处理。初次安装组件需要联网。划词取词可能替换剪贴板内容，反馈时请勿附带敏感信息。
- 小字、倾斜文字和复杂背景会影响识别。译文由 AI 生成，重要内容请人工核对。

## 项目信息

**作者及实际提供者**　林孝强（自然人） · [@MockLeki](https://github.com/MockLeki)

本仓库用于展示项目、演示实际效果和提供下载入口。开发过程中使用了 AI 编程辅助工具。客户端源码未公开，第三方模型和组件遵循各自许可，详见安装包内的授权与使用条款。腾讯与本产品及提供者无关联，未赞助、认可或背书。
