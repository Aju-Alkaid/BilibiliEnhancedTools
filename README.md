# BilibiliEnhancedTools

B站增强工具：自动字幕（C键切换）+ 跳过片头片尾，统一配置面板

## 🎯 功能特性

### 📺 字幕控制
- **自动开启字幕**：进入视频页面自动开启字幕
- **快捷键切换**：默认C键切换字幕开关
- **可配置快捷键**：支持自定义快捷键，支持录制模式
- **URL监听**：自动检测视频切换，重新开启字幕

### ⏩ 跳过片头片尾
- **自动跳过片头**：可配置跳过时长（默认90秒）
- **自动跳过片尾**：可配置跳过时长（默认68秒）
- **智能下一集**：片尾跳过时自动播放下一集
- **启停控制**：可随时启用/禁用跳过功能

### ⚙️ 统一配置面板
- **齿轮按钮**：右上角统一入口，渐变蓝粉色设计
- **分组设置**：字幕设置区 + 跳过设置区
- **实时状态**：显示当前快捷键、功能启停状态
- **即时保存**：所有设置自动保存到 localStorage

## 📦 安装方式

### 方式一：直接安装（推荐）
1. 安装浏览器油猴扩展（如 Tampermonkey、Violentmonkey）
2. 点击以下链接安装脚本：
   - [bilibili-enhanced-tools.user.js](https://github.com/Aju-Alkaid/BilibiliEnhancedTools/blob/main/bilibili-enhanced-tools.user.js)
3. 访问B站视频页面，脚本将自动生效

### 方式二：手动安装
1. 克隆本仓库
2. 在油猴扩展中新建脚本
3. 将 `bilibili-enhanced-tools.user.js` 的内容复制粘贴
4. 保存并启用脚本

## 🚀 使用说明

### 字幕功能
1. 访问任意B站视频页面
2. 脚本会自动开启字幕
3. 按 **C键**（默认）切换字幕开关
4. 点击右上角齿轮按钮可自定义快捷键

### 跳过功能
1. 访问B站视频页面
2. 脚本会自动跳过片头（默认前90秒）
3. 视频接近片尾时自动跳到下一集
4. 点击齿轮按钮可调整跳过时长或启停功能

### 配置面板
1. 点击页面右上角的 **⚙ 齿轮按钮**
2. 在 **字幕设置区**：
   - 查看当前快捷键
   - 点击"更改快捷键"按钮录制新按键
3. 在 **跳过设置区**：
   - 点击启停按钮控制功能开关
   - 输入片头/片尾时长（秒）
   - 点击"保存并生效"或"重置"

## 🛠️ 技术实现

### 存储机制
- 使用 `localStorage` 存储所有配置
- 存储前缀：`BILI_ENHANCED_`
- 配置项：
  - `BILI_ENHANCED_SUBTITLE_SHORTCUT`：字幕快捷键
  - `BILI_ENHANCED_SKIP_INTRO_LENGTH`：片头跳过时长
  - `BILI_ENHANCED_SKIP_OUTRO_LENGTH`：片尾跳过时长
  - `BILI_ENHANCED_SKIP_ENABLED`：跳过功能启停状态

### 模块化设计
- **SubtitleModule**：字幕控制模块
- **SkipModule**：跳过片头片尾模块
- **Storage**：统一配置存储工具
- **Config**：全局配置常量

## 📋 兼容性

- ✅ Chrome / Edge (Tampermonkey)
- ✅ Firefox (Greasemonkey / Tampermonkey)
- ✅ 支持B站主站视频页面
- ✅ 支持番剧播放页面
- ✅ 支持播放列表页面

## 🤝 致谢

本项目整合并二次开发了以下优秀开源项目，在此向原作者表示衷心感谢：

### 1. bilibili-auto-subtitle
- **作者**：[Apixus](https://github.com/Apixus)
- **项目**：[bilibili-auto-subtitle](https://github.com/Apixus/bilibili-auto-subtitle)
- **功能**：B站自动字幕开启，C键快捷键切换
- **引用**：本项目的字幕控制功能基于此项目重构

### 2. B站跳过片头片尾脚本
- **作者**：[aqiongbei](https://github.com/aqiongbei)
- **项目**：[scripts/bilibili_skip](https://github.com/aqiongbei/scripts/tree/master/bilibili_skip)
- **功能**：可配置面板的跳过片头片尾功能
- **引用**：本项目的跳过功能和配置面板设计参考此项目

### 3. BiliBili-skip-IntroL-Outro-Tampermonkey
- **作者**：[RyananChen](https://github.com/RyananChen)
- **项目**：[BiliBili-skip-IntroL-Outro-Tampermonkey](https://github.com/RyananChen/scripts/tree/main/BiliBili-skip-IntroL-Outro-Tampermonkey)
- **功能**：B站跳过片头片尾油猴脚本
- **引用**：本项目的跳过逻辑和播放器API调用参考此项目

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源。

## 🐛 问题反馈

如果你在使用过程中遇到问题或有改进建议，欢迎：
- 提交 [Issue](https://github.com/Aju-Alkaid/BilibiliEnhancedTools/issues)
- 发起 [Pull Request](https://github.com/Aju-Alkaid/BilibiliEnhancedTools/pulls)

## ⭐ Star History

如果这个项目对你有帮助，欢迎给个 Star ⭐ 支持一下！

---

**作者**：MIMO-2.5pro、codex and Alkaid   
**版本**：1.0.0  
**更新时间**：2026年7月
