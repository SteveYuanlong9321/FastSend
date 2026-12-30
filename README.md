# 快速互传（FastSend）

FastSend 是一款开源的 Android 文件互传应用，目标是让附近设备之间传输文件变得简单、快捷。

> **项目状态：开发中。** 功能和设备兼容性可能因设备型号、Android 版本及系统权限而有所不同。

## 项目目标

- 让附近设备之间的文件传输更加简单。
- 探索多种设备发现与连接方式，提升不同设备之间的兼容性。
- 保持项目开源，方便用户通过应用商店以外的渠道获取。

## 传输方式

项目正在开发多种传输与设备发现方式，包括 Google Nearby、蓝牙低功耗（BLE）、NFC 辅助连接和局域网传输。

具体功能是否可用，取决于当前实现、设备硬件、Android 版本以及用户授予的权限。

## 下载应用

正式版 APK 将发布在 [GitHub Releases（版本发布页）](https://github.com/SteveYuanlong9321/FastSend/releases)。

目前尚未发布正式版本。请勿将源码或未经验证的构建产物视为稳定正式版。

## 从源码构建

1. 安装兼容版本的 Android Studio 和所需的 Android SDK。
2. 克隆本仓库：

   ```bash
   git clone https://github.com/SteveYuanlong9321/FastSend.git
   ```

3. 使用 Android Studio 打开项目根目录，并等待 Gradle 同步完成。
4. 构建应用，并在自己的设备上进行测试。

项目仍在开发中，具体构建要求可能会随版本变化。完整项目源码将在整理完成后上传至本仓库。

## 获取更新

请关注 [GitHub Releases（版本发布页）](https://github.com/SteveYuanlong9321/FastSend/releases)，查看版本、下载文件和更新说明。

## 开源许可证

FastSend 使用 [Apache License 2.0（Apache 2.0 开源许可证）](LICENSE) 发布。

## 关于 AI 使用的立场

作为项目作者，我不欢迎 Anthropic 及其关联主体（包括 Claude、Claude Code 等服务）未经单独明确许可，抓取、复制或将本项目内容用于模型训练、微调、蒸馏、评估或其他类似用途。

我支持开发者和普通用户在遵守适用许可证的前提下，自主学习、研究和使用本项目，也不反对个人使用 AI 工具辅助开发。本声明针对的是未经许可的数据获取与使用行为，并非对普通用户的限制。

本声明表达项目作者对 AI 数据使用的立场；**它不修改本仓库现有 LICENSE 的条款，也不追溯撤销此前已经授予的许可证权利**。如未来调整项目许可证，将另行明确说明适用范围与生效方式。

## Position on AI Use

As the project author, I do not welcome Anthropic or its affiliates, including Claude and Claude Code, scraping, copying, or using this project's contents for model training, fine-tuning, distillation, evaluation, or similar purposes without separate, explicit permission.

Developers and ordinary users remain welcome to learn from, research, and use this project under its applicable license. I do not object to individuals using AI tools to assist their own development. This position concerns unauthorized collection and use of project material, not ordinary users.

This statement expresses the project author's position on AI data use. **It does not amend the terms of the repository's existing LICENSE or retroactively revoke rights already granted under that license.** Any future license change will be documented separately, including its scope and effective date.
