# 人员数据看板

一个简单的人员数据展示页面,使用蓝白主题设计。

## 📊 数据说明

- **正编人数**: 1,154人
- **同比变化**: 减少12%
- **数据年份**: 2025年

## 🚀 快速部署

### 方法一: 使用自动化脚本(推荐)

1. 在 GitHub 创建新仓库
2. 运行脚本:
```bash
./upload_helper.sh <你的GitHub用户名> <仓库名>
```

示例:
```bash
./upload_helper.sh zhangsan staff-dashboard
```

3. 在仓库 Settings → Pages 中启用 GitHub Pages
4. 等待1-2分钟,访问 `https://你的用户名.github.io/仓库名/`

### 方法二: 手动上传

1. 在 GitHub 创建仓库
2. 点击仓库页面 `Add file` → `Upload files`
3. 上传以下文件:
   - `index.html`
   - `.nojekyll`
   - `README.md`
4. 在 Settings → Pages 启用 GitHub Pages

详细步骤请查看 [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)

## 🛠 技术栈

- 纯 HTML + CSS
- 无需任何依赖
- 响应式设计
- 支持所有现代浏览器

## 📝 自定义修改

如需修改数据,编辑 `index.html` 文件中的以下部分:

```html
<div class="data-value">1,154</div>  <!-- 修改人数 -->
<span>同比减少 12%</span>          <!-- 修改趋势 -->
```

## License

MIT
