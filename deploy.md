# 把简历网站发布成在线链接

网站生成完成后，电脑里的 `index.html` 只能本地查看。要让招聘方或朋友通过链接访问，还需要把网站部署到公开网络。

本教程统一使用 GitHub Pages。它适合纯静态网站，GitHub Free 用户可以通过公开仓库免费发布，并且后续修改文件后可以继续更新网站。

需要注意：GitHub 和 `github.io` 在中国大陆不同地区、运营商和时间段的访问情况可能不同。本方案适合免费学习、作品演示和个人简历，但不能承诺所有大陆网络都稳定访问。

## 部署前检查

选择需要发布的网站文件夹，例如：

```text
myAicle/1124/sites/style-02/
└── index.html
```

发布前确认：

1. `index.html` 位于所选文件夹的第一层，不能藏在其他子目录中。
2. 双击 `index.html` 或通过本地服务器打开时，网站能够正常显示。
3. 电脑端和手机端没有文字溢出或横向滚动。
4. 页面里的邮箱、电话、地址和社交账号可以公开。
5. 不要发布身份证号、家庭住址、私人手机号等敏感信息。
6. 网站中的链接和按钮能够正常打开。

## 使用 GitHub Pages 部署

### 第一步：创建仓库

1. 登录 GitHub。
2. 点击右上角加号，选择 `New repository`。
3. 仓库名称填写 `resume-site`。
4. 可见性选择 `Public`。GitHub Free 用户需要使用公开仓库发布 Pages 网站。
5. 勾选 `Add a README file`，然后创建仓库。

### 第二步：上传网站文件

进入仓库，选择 `Add file > Upload files`，上传网站文件。

本项目需要上传：

```text
myAicle/1124/sites/style-02/index.html
```

上传完成后，仓库根目录结构应为：

```text
resume-site/
├── README.md
└── index.html
```

如果网站还有图片、CSS 或 JavaScript 文件，需要保持原来的相对路径一起上传。确认无误后填写提交说明，例如“上传简历网站”，然后提交文件。

### 第三步：开启 GitHub Pages

1. 进入仓库的 `Settings`。
2. 在侧边栏打开 `Pages`。
3. 在 `Build and deployment` 中，将来源选择为 `Deploy from a branch`。
4. 分支选择 `main`，目录选择 `/ (root)`。
5. 保存设置并等待部署完成。

部署完成后，网站地址通常类似：

```text
https://你的用户名.github.io/resume-site/
```

GitHub 官方说明，更新内容发布到线上最多可能需要约 10 分钟。

### 第四步：检查在线网站

回到 `Settings > Pages`，点击 `Visit site`，然后检查：

- 首页是否正常显示
- 页面是否可以滚动
- 项目和联系方式是否完整
- 手机浏览器是否能够访问
- 未登录 GitHub 时是否也能打开

### 第五步：更新网站

本地修改网站后，重新进入仓库并上传新的 `index.html`，覆盖旧文件并提交。GitHub Pages 会自动重新部署。

## 常见问题

### 打开链接显示 404

首先检查上传文件夹的第一层是否存在 `index.html`。最常见的错误是多上传了一层父目录。

错误结构：

```text
style-02/
└── website/
    └── index.html
```

正确结构：

```text
style-02/
└── index.html
```

### 本地正常，线上图片不显示

检查图片路径是否使用了本机绝对路径，例如：

```text
/Users/你的名字/Desktop/photo.jpg
```

线上网站无法访问这个路径。应将图片复制到网站目录，并使用相对路径，例如：

```text
images/photo.jpg
```

### 修改文件后线上没有变化

确认新文件已经提交到 `main` 分支，然后等待 GitHub Pages 重新部署。官方说明变更最长可能需要约 10 分钟发布。

### 可以绑定自己的域名吗

可以。GitHub Pages 支持自定义域名，但需要先购买域名并配置 DNS。第一次制作简历网站时，可以先使用平台提供的免费 `github.io` 地址，确认内容和样式稳定后再绑定域名。

### 在中国大陆一定能打开吗

不能保证。不同地区和运营商可能出现访问速度慢、间歇性失败或无法打开。发布后应使用自己的宽带、手机流量和至少一位异地朋友的网络进行测试，不要只在发布者自己的网络验证。

## 视频演示建议

部署过程只展示四个关键画面：

1. 文件夹第一层存在 `index.html`。
2. 把 `index.html` 上传到 GitHub 仓库根目录。
3. 在 `Settings > Pages` 中选择 `main` 和 `/ (root)`。
4. 点击 `Visit site`，在手机或新浏览器中打开在线网站。

这一段控制在 8 至 12 秒，不展开账号注册和平台设置。

## 官方资料

- [GitHub Pages 入门](https://docs.github.com/en/pages/getting-started-with-github-pages)
- [创建 GitHub Pages 网站](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
