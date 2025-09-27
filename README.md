# 🎮 Canvas Ball Eater Game

一个基于HTML5 Canvas的现代化弹球吞噬游戏，具有精美的UI设计和流畅的游戏体验。

## 🌟 游戏特色

- **🎯 简单易上手**: 使用鼠标控制恶魔圈吞噬彩色小球
- **🎨 现代化UI**: 毛玻璃效果、渐变背景、流畅动画
- **📱 响应式设计**: 完美适配桌面、平板和手机设备
- **⚡ 流畅体验**: 60FPS游戏循环，丝滑的动画效果
- **🎵 视觉反馈**: 吞噬特效、动态大小变化

## 🎮 游戏玩法

1. **开始游戏**: 点击"开始游戏"按钮进入游戏
2. **控制角色**: 使用鼠标移动控制红色恶魔圈
3. **吞噬小球**: 碰撞彩色小球来吞噬它们
4. **成长机制**: 每吞噬一个小球，恶魔圈会稍微变大
5. **胜利条件**: 吞噬所有小球即可获胜
6. **游戏控制**: 
   - 按 `ESC` 键暂停/继续游戏
   - 点击"暂停"按钮暂停游戏

## 🚀 在线体验

[点击这里在线游玩](https://svdssv.github.io/canvas-ball-eater-game/)

## 📦 本地运行

### 方法一：直接打开
```bash
# 克隆仓库
git clone https://github.com/svdssv/canvas-ball-eater-game.git

# 进入项目目录
cd canvas-ball-eater-game

# 直接用浏览器打开 index.html
```

### 方法二：本地服务器
```bash
# 使用Python启动本地服务器
python -m http.server 8000

# 或使用Node.js
npx serve .

# 然后在浏览器访问 http://localhost:8000
```

## 🛠️ 技术栈

- **HTML5**: 页面结构
- **CSS3**: 现代化样式设计
  - CSS Grid & Flexbox 布局
  - CSS动画和过渡效果
  - 响应式媒体查询
  - 毛玻璃效果 (backdrop-filter)
- **JavaScript (ES6+)**: 游戏逻辑
  - Canvas 2D API
  - 面向对象编程
  - 事件处理
  - 动画循环 (requestAnimationFrame)

## 📁 项目结构

```
canvas-ball-eater-game/
├── index.html          # 主页面文件（包含HTML、CSS、JavaScript）
└── README.md          # 项目说明文档
```

## 🎨 设计特点

### 视觉设计
- **渐变背景**: 深色径向渐变营造太空感
- **毛玻璃效果**: 现代化的半透明UI元素
- **流畅动画**: CSS动画和JavaScript动画结合
- **响应式布局**: 适配各种屏幕尺寸

### 用户体验
- **直观操作**: 鼠标跟随控制
- **即时反馈**: 碰撞检测和视觉效果
- **状态管理**: 开始、游戏中、暂停、结束状态
- **键盘支持**: ESC键快速暂停

## 🔧 核心功能

### 游戏机制
- **碰撞检测**: 精确的圆形碰撞检测算法
- **物理模拟**: 小球的随机运动和边界反弹
- **状态管理**: 完整的游戏状态控制系统
- **动态调整**: 窗口大小变化时自动调整画布

### 界面功能
- **游戏HUD**: 实时显示剩余球数和恶魔圈大小
- **暂停功能**: 支持游戏暂停和继续
- **结算界面**: 显示游戏统计信息
- **重新开始**: 一键重新开始游戏

## 📱 兼容性

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ 移动端浏览器

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 🎯 未来计划

- [ ] 添加音效和背景音乐
- [ ] 增加难度等级选择
- [ ] 实现本地最高分记录
- [ ] 添加更多视觉特效
- [ ] 支持触摸设备的手势控制
- [ ] 添加多种游戏模式

## 👨‍💻 作者

**svdssv** - [GitHub](https://github.com/svdssv)

---

⭐ 如果这个项目对你有帮助，请给它一个星标！