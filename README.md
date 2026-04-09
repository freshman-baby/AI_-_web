# 新闻资讯管理系统

一个基于 Vue 3 + Vite 构建的新闻资讯管理前端应用。

## 技术栈

- **框架**：Vue 3 (Composition API)
- **构建工具**：Vite
- **UI 组件库**：Vant 4
- **状态管理**：Pinia
- **路由**：Vue Router 4
- **国际化**：Vue i18n
- **HTTP 请求**：Axios
- **Markdown**：marked + dompurify

## 项目结构

```
src/
├── assets/          # 静态资源
├── components/      # 公共组件
├── router/          # 路由配置
├── stores/          # Pinia 状态管理
├── views/           # 页面组件
├── App.vue          # 根组件
└── main.js          # 入口文件
```

## 开发

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 预览生产版本
npm run preview
```

## 功能特性

- 新闻列表展示
- Markdown 文章渲染
- 用户评论功能
- 国际化支持
- 移动端适配

##  License

MIT
