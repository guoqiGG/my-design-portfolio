# 个人设计作品集网站

## 项目简介

这是一个使用 Vue3 + TypeScript + Vite + ElementPlus + Tailwind CSS 开发的个人设计作品集网站。该网站展示了设计师的个人信息、项目作品、技能和联系方式，采用深色主题和现代设计风格。

### 技术栈

- Vue 3
- TypeScript
- Vite
- ElementPlus
- Tailwind CSS
- Vue Router
- Pinia

### 主要功能

- 响应式设计，适配不同屏幕尺寸
- 深色主题，使用渐变色作为强调色
- 平滑的滚动动画和过渡效果
- 项目列表展示，支持跳转到项目详情页
- 个人简介和技能展示
- 联系方式和联系表单
- 导航栏和页脚

## 项目目录结构

```
├── public/              # 静态资源
├── src/
│   ├── assets/         # 资源文件
│   ├── components/     # 公共组件
│   │   ├── About.vue     # 关于组件
│   │   ├── Contact.vue   # 联系组件
│   │   ├── Footer.vue    # 页脚组件
│   │   ├── Header.vue    # 头部导航组件
│   │   ├── Hero.vue      # 首页英雄区组件
│   │   └── Projects.vue  # 项目列表组件
│   ├── router/         # 路由配置
│   │   └── index.ts      # 路由定义
│   ├── views/          # 页面视图
│   │   ├── AboutView.vue        # 关于页面
│   │   ├── ContactView.vue      # 联系页面
│   │   ├── Home.vue             # 首页
│   │   ├── ProjectDetailView.vue # 项目详情页面
│   │   └── ProjectsView.vue     # 项目列表页面
│   ├── App.vue         # 根组件
│   ├── main.ts         # 应用入口
│   └── style.css       # 全局样式
├── .gitignore         # Git忽略文件
├── index.html          # HTML入口
├── package.json        # 项目配置和依赖
├── postcss.config.js   # PostCSS配置
├── tailwind.config.js  # Tailwind CSS配置
├── tsconfig.json       # TypeScript配置
├── tsconfig.node.json  # TypeScript节点配置
└── vite.config.ts      # Vite配置
```

## 安装和运行

### 安装依赖

```bash
npm install
```

### 开发模式运行

```bash
npm run dev
```

### 构建生产版本

```bash
npm run build
```

### 预览生产构建

```bash
npm run preview
```

## 项目特点

1. **现代化技术栈**：使用 Vue3 + TypeScript + Vite 构建，确保代码质量和开发效率
2. **响应式设计**：适配桌面端、平板和移动端
3. **深色主题**：符合现代设计趋势，减少视觉疲劳
4. **渐变色效果**：使用渐变色作为强调色，提升视觉效果
5. **动画效果**：添加平滑的滚动动画和过渡效果
6. **性能优化**：图片懒加载，代码分割
7. **可维护性**：组件化设计，代码结构清晰

## 设计规范

- 深色主题：背景 #0a0a0a，文字 #ffffff
- 使用渐变色作为强调色
- 组件要可复用
- 代码要有注释
- 保持设计简洁，避免过度设计
