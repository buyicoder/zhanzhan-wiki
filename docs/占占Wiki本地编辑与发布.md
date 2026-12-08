# 占占 Wiki 本地编辑与发布

## 我平时从哪里写

首选入口是 Finder 中的：

`/Users/m/Documents/占占Wiki网站内容`

这是映射，不是副本。里面的中文目录全部指向唯一源码仓库
`/Users/m/Documents/部署mac/zhanzhan-wiki/content`，从 Finder 或 Obsidian 保存后，改动会直接落到源码文件。

不要移动或复制这个目录里的链接目标，也不要在 `public/`、`public-self-host/` 中编辑文章；它们是构建产物。底层唯一内容目录始终是：

`/Users/m/Documents/部署mac/zhanzhan-wiki/content`

中文作者视图可以安全重建：

```bash
cd /Users/m/Documents/部署mac/zhanzhan-wiki
node scripts/rebuild-author-view.mjs
```

脚本只创建或校验符号链接。遇到同名真实文件或目录会停止，不会删除或覆盖真实内容。

## 写完以后

1. 在本地预览：

   ```bash
   cd /Users/m/Documents/部署mac/zhanzhan-wiki
   npm ci
   npx quartz plugin install
   npx quartz build --serve
   ```

2. 浏览器打开 `http://localhost:8080`，检查文章、目录、搜索和手机宽度。
3. 对 Jarvis 说：`发布占占 Wiki`。

这句话的上线路径是：审查差异与公开边界 → 只提交确认过的文件 → 推送到 `main`。`.github/workflows/deploy.yml` 用 self-host profile 构建（默认输出 `public/`，其中 `CNAME` 为 `wiki.zhanzhanai.com`）并部署到 GitHub Pages。DNS 把 `wiki` CNAME 到 `buyicoder.github.io` 之后，https://wiki.zhanzhanai.com 就是这个站点。制品由这条工作流发布。任何一步失败都停止，未审查的改动留在本地。

## 发布前边界

公开仓库不得包含密码、密钥、账号凭据、本机绝对路径、私人关系、未脱敏业务数据、日记、人物卡、财务流水或未经本人确认可公开的长期记忆。草稿和私密材料留在私人知识库，不要先放进本仓库再期待发布脚本替你保密。

## 查看本地、GitHub 与线上是否一致

```bash
cd /Users/m/Documents/部署mac/zhanzhan-wiki
node scripts/wiki-author-status.mjs
```

该命令只读：不会 stage、commit、push、构建或部署。

## 确定性 self-host 构建

正式站使用现有 self-host profile，由 GitHub Pages 这一条工作流发布到 https://wiki.zhanzhanai.com 。

本地复现 CI 产物：

```bash
cd /Users/m/Documents/部署mac/zhanzhan-wiki
npm run build:self-host
```

产物在 `public/`。`CNAME` 的内容应为 `wiki.zhanzhanai.com`。

需要隔离工作区核对时，仍可使用同一 profile：

```bash
cd /Users/m/Documents/部署mac/zhanzhan-wiki
node scripts/build-selfhost-release.mjs /tmp/zhanzhan-wiki-self-host /tmp/zhanzhan-wiki-self-host.release-manifest.json
```

该脚本从当前 `HEAD` 建立临时、只读语义的 detached worktree，再调用既有 self-host profile 构建；因此当前工作目录里的未提交草稿不会混入 artifact。它拒绝覆盖已有输出，构建后执行现有 artifact 验证，并生成按路径排序的逐文件 SHA-256 manifest。用它在本地核对。推送到 `main` 会更新 GitHub Pages；在 DNS 已把 `wiki.zhanzhanai.com` 指到 `buyicoder.github.io` 时，这次推送就是正式站更新。
