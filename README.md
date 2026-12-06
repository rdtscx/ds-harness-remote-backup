# DS Harness Remote（镜像备份）

基于 DeepSeek Harness 插件机制构建的远程访问方案：通过低延迟、端到端加密的 P2P 网络，使用 PC、移动端和 Web 随时访问本地设备上的 DSH、Codex、Cursor、Claude Code 等工作区。

本仓库是 [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote) 的个人镜像备份：

- **源码**：每天由 [`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml) 从上游同步，只增不删，上游删除的文件在本仓库继续保留。
- **安装包**：上游每个 Release 的可安装包（Android APK、浏览器 Web 包 zip、DSH 插件 tgz）都会镜像到本仓库对应的 Release，只增不删；未签名 HarmonyOS 包与校验清单不入库。
- **下载站**：根目录 `index.html` 从本仓库的 `releases.json` 读取版本信息，所有下载直链指向本仓库，**即使上游仓库被删除，这里的下载链接依然有效**。

## 访问

- 下载站：<https://rdtscx.github.io/ds-harness-remote-backup/>
- 镜像仓库：<https://github.com/rdtscx/ds-harness-remote-backup>
- 上游仓库：<https://github.com/liguobao/ds-harness-remote>

## 手动同步

可在 Actions 页面用 `workflow_dispatch` 立即触发一次镜像；定时任务每天 08:00 / 20:00（北京时间）自动执行。

## 许可

跟随上游项目的许可声明：MIT，详见上游仓库的 `LICENSE`。
