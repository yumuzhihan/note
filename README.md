# Yumu.log

## 用 Obsidian 编辑

在 Obsidian 的仓库管理窗口选择「打开本地仓库」，然后选择本仓库的 `content` 目录。站点首页是 [index.md](content/index.md)，从这里可进入 [SSH 运维笔记](content/ops/security/01-ssh-mfa-hybrid-auth.md)。

按主要用途归档笔记。服务器运维归入 `ops/`，开发实践归入 `dev/`，基础知识归入 `basic/`。目录随笔记增加。图片附件放在 `assets/`，跨主题的笔记可用标签和 `[[笔记名]]` 链接关联。

## 本地预览

使用 Node.js 22.22 或更高版本，以及 npm 10.9.2 或更高版本。在仓库根目录运行以下命令。

```sh
npm ci
node quartz/bootstrap-cli.mjs plugin install --from-config
node quartz/bootstrap-cli.mjs build --serve
```

预览地址为 [http://localhost:8080](http://localhost:8080)。运行 `node quartz/bootstrap-cli.mjs build` 会将静态站点生成到 `public/`。
