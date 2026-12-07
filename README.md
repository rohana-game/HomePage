# Rohana 官网项目（HomePage）

上海洛哈纳网络科技有限公司（Rohana）官方网站 / 落地页。

## 技术栈

- React 18 + Ant Design 4
- 脚手架：`antd-init`（`atool-build` + `dora`，较老，建议使用 Node 8/10 构建）

## 目录说明

- `src/Home/`：页面组件（Header、Banner、Page1~3、Footer 等）
- `src/images/`：图片资源（logo、案例图、GIF 等）
- `dist/`：构建产物（静态文件）
- `index.html` / `index.js`：入口模板与入口脚本

## 本地开发

```bash
npm i
npm start
```

> 注意：旧版 `atool-build`/`dora` 对高版本 Node 兼容性较差，如构建失败请切换到 Node 8/10。

## 构建

```bash
npm run build
```

产物输出到 `dist/`，构建脚本会自动把 `src/images` 拷贝到 `dist/images`。

## 部署方式

本项目为纯静态站点，生产环境只需用 Web 服务器（推荐 nginx）托管 `dist/`，服务器上无需安装 Node。

### 1. 手动打包

在本地构建完成后，将 `dist` 打包成一个压缩包：

```bash
tar -czf HomePage-dist.tar.gz -C dist .
```

### 2. 上传到服务器

```bash
scp HomePage-dist.tar.gz user@your-server:/tmp/
```

### 3. 解压并配置 nginx

```bash
sudo mkdir -p /var/www/homepage
sudo tar -xzf /tmp/HomePage-dist.tar.gz -C /var/www/homepage
```

nginx 示例：

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/homepage;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

> 重要：务必确保 `dist/images/` 一并上传，否则页面中的图片、页脚 logo 等资源会缺失。
