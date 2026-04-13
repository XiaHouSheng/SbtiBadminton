# SbtiBadminton

这是一个基于Vue 3和Tailwind CSS开发的羽毛球风格测试项目，核心功能是**SBTI答题系统**，通过一系列精心设计的问题，帮助用户了解自己的羽毛球风格类型。

## 项目特性

- **SBTI答题系统**：通过12道精心设计的问题，分析用户的羽毛球风格类型
- **详细的风格分析**：根据答题结果，提供个性化的羽毛球风格分析和建议
- **响应式设计**：适配不同设备，在手机、平板和电脑上都能流畅使用
- **现代化UI**：采用Tailwind CSS构建的美观界面
- **数据驱动**：所有题目和风格数据都存储在data.json文件中，易于修改和扩展
- **Vue 3 Composition API**：使用最新的Vue 3特性
- **radix-vue组件库**：提供高质量的UI组件

## 技术栈

- **前端框架**: Vue 3
- **构建工具**: Vite
- **样式框架**: Tailwind CSS
- **组件库**: radix-vue

## 快速开始

### 环境要求

- Node.js 18.0 或更高版本
- npm 9.0 或更高版本

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

这将启动开发服务器，通常运行在 `http://localhost:5173`

### 构建生产版本

```bash
npm run build
```

构建产物将保存在 `dist` 目录中

### 预览生产构建

```bash
npm run preview
```

## 项目结构

```
├── dist/             # 构建输出目录
├── src/              # 源代码目录
│   ├── App.vue       # 主应用组件
│   ├── main.js       # 应用入口文件
│   └── style.css     # 全局样式
├── data.json         # 数据文件
├── index.html        # HTML入口文件
├── package.json      # 项目配置和依赖
├── tailwind.config.js # Tailwind CSS配置
└── vite.config.js    # Vite配置
```

## 功能说明

- **SBTI答题系统**：12道羽毛球相关问题，涵盖不同场景和技术特点
- **风格分析**：根据答题结果，匹配用户的羽毛球风格类型
- **详细报告**：为每种风格提供详细的描述、特点和改进建议
- **数据可视化**：直观展示风格匹配结果
- **响应式设计**：在各种设备上都能流畅使用
- **数据可定制**：通过修改data.json文件，可轻松更新题目和风格数据

## 数据管理

项目的所有数据都存储在 `data.json` 文件中，包括：

- **分类信息**：不同的羽毛球风格分类
- **成员信息**：各种类型的羽毛球玩家描述、特点和建议
- **问题信息**：测试题目及选项

### 如何修改数据

1. 打开 `data.json` 文件
2. 根据需要修改对应的数据字段：
   - 修改 `questions` 数组可以更新测试题目
   - 修改 `members` 可以更新玩家类型信息
   - 修改 `category` 可以更新分类信息
3. 保存文件后，刷新页面即可看到更新效果

无需重新构建项目，修改 `data.json` 文件后会立即生效。

## 贡献指南

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开Pull Request

## 许可证

本项目采用MIT许可证 - 详见 [LICENSE](LICENSE) 文件

## 联系方式

如有问题或建议，请通过以下方式联系：

- 项目链接: [https://github.com/yourusername/sbti-badminton](https://github.com/yourusername/sbti-badminton)
