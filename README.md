# 个人简历仓库

在线简历：[lucian-why.github.io/resume](https://lucian-why.github.io/resume)

## 文件说明

| 文件 | 说明 |
|------|------|
| `resume.md` | 简历源文件（Markdown） |
| `index.html` | 在线简历页面（由 Pandoc 自动生成） |
| `template.html` | Pandoc 转换模板（含样式） |

## 更新简历

修改 `resume.md` 后，重新生成 HTML：

```bash
pandoc resume.md -o index.html --template=template.html
```

## 部署到 GitHub Pages

### 1. 在 GitHub 创建仓库

- 仓库名：`resume`
- 设为 **Public**（Public 仓库才能免费使用 GitHub Pages）

### 2. 推送本地代码

```bash
cd resume
git init
git add .
git commit -m "init: 个人简历"
git remote add origin https://github.com/lucian-why/resume.git
git push -u origin main
```

### 3. 开启 GitHub Pages

1. 打开仓库 `Settings` -> `Pages`
2. **Source** 选择 `Deploy from a branch`
3. **Branch** 选择 `main`，文件夹选择 `/(root)`
4. 点击 **Save**
5. 等待约 1-2 分钟，访问 `https://lucian-why.github.io/resume`

## 注意事项

- 修改简历后只需更新 `resume.md` 并重新运行 Pandoc，然后 push 到 GitHub 即可自动刷新
- 如需打印，直接按 `Ctrl + P`，样式已针对 A4 纸优化
