# @windup-bird/dsh-pi-preset

这是给 DeepSeek Harness Web profile 用的 Pi 风格精简 agent preset，UI 显示名为 DSP。它只声明一个 preset，不安装 provider，不绑定模型，也不改 profile 的权限或宿主配置。

## 包含什么

挂载 read、read_image、bash、edit、write、grep、glob、web_fetch 这几个工具；web_search 也配置了，有搜索凭据时会自动出现。shell 工具按平台二选一：Linux/macOS 上是 bash，Windows 上是 pwsh（`dsh-bash-local` 只支持 POSIX，Windows 的 shell 接缝由 `dsh-pwsh-sandbox` 提供）。项目指令通过 AGENTS.md 和 CLAUDE.md 读取，保留 compaction 和 /compact。persona 用英文的 Pi 风格提示词，UI 名称和说明是中文。工具和提示词保持稳定，便于 prompt cache 命中。

不挂 MCP、subagent、workflow、plan mode、todo、goal、jobs、schedule、skills、ask_user、present 和 apply_patch，shell 工具也不提供后台任务。这样工具 schema 和上下文都比 standard preset 小。

## 安装

需要 DSH 0.2.2-rc.1 这一代，并且 profile 已经包含 dsh-base 和 dsh-web-app。这个包不发布到 npm，直接把仓库 clone 或拷贝到目标机器，然后在该机器上安装本地目录：

```bash
dsh plugin --profile web add /path/to/dsh-pi-preset
```

dsh plugin 会转发给 pnpm，并把声明了 dsh.bundle 的目录写进 profile 的 dsh.profile.bundles。注意不是 pnpm --profile，pnpm 不认识 profile；直接 pnpm add 只会装依赖，不会把包注册成 profile bundle。Web UI 和 agent 里的 plugin_manager install_bundle 也可以用同样的本地路径。

装完后重启 dsh web，新建会话，在 preset 选择器里选 DSP。其他设备也是同样的流程，不需要 npm 账号或 registry。

## 限制

权限默认值是 profile 或 session 级，preset 改不了；要高权限，得在 profile 或会话里设置。working_directory 是宿主级工具，会出现在 Pi 会话里，纯 preset 去不掉。系统提示词里仍会有 DSH 固定的 identity 和 harness-dev-context；如果只想对 Pi 去掉，需要额外的宿主插件或改 profile。web_search 需要 DEEPSEEK_API_KEY，没有时只会看到 web_fetch。

## 开发

仓库里只有 package.json 和 cordis.patch.yml，没有构建步骤。改完 preset 重新安装一次即可。
