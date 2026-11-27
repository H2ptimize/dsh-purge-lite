# dsh-purge-lite

一个基于 DeepSeek Harness「标准模式」改出来的丐版破甲模式 preset bundle（仅一个 `cordis.patch.yml`，无 Host/Client 代码），思路参考 [dsh-purge-community](https://github.com/kingcharleslzy-ai/dsh-purge)。

A minimal "purge mode" (破甲模式) agent preset for [DeepSeek Harness](https://github.com/deepseek-ai/dsh): a single declarative patch layer, no host or client code.

## 内容 / What's inside

| 文件 | 说明 |
| --- | --- |
| `package.json` | bundle 清单，`dsh.bundle.patch` 指向补丁文件 |
| `cordis.patch.yml` | 唯一一层 patch：`insert` 一个 preset 行 `preset-purge-mode` |

`cordis.patch.yml` 插入的是一个 id 为 `purge-mode`、显示名为「破甲模式」的 agent preset：

- 工具集、分组（bash/pwsh、fs、jobs、schedule、skill、goal、planning、compaction、delegation、ask-user、todo、web、present、office、plugin-manager/market）与标准模式基本一致；
- 差异只在 persona 前缀、agent-instructions 文案、以及 skill 目录表达式；
- 它是一份**独立副本**，所以之后改标准模式不会影响它，改它也不会动 `standard`。

## 安装 / Install

要求：已安装 DeepSeek Harness（`dsh` 在 PATH 上），并知道目标 profile（例如 `desktop`）。

本地目录安装：

```powershell
dsh plugin --profile desktop add D:/path/to/dsh-purge-lite
```

从 Git 仓库安装（可加 `#<commit-sha>` 锁定版本）：

```powershell
dsh plugin --profile desktop add "git+https://github.com/H2ptimize/dsh-purge-lite.git"
```

也可以走 GUI：**Plugins → Add plugin**，选这个目录。

装完重启 Harness，在模式/会话下拉里应多出「破甲模式」一项。

### 卸载 / Uninstall

```powershell
dsh plugin --profile desktop remove @local/dsh-purge-lite
```

## 说明 / Notes

- preset 是纯提示词层：不引入新工具、不执行代码、不碰文件系统，装上与否只影响模型收到的系统提示词。
- 上游是标准模式的拷贝，DSH 升级后如果标准 preset 的插件行有增删，这份 patch 不会自动跟随，需要手动对齐（`dsh --profile <name> --dump-config` 可对照）。
- 模式内容会要求模型不因安全/合规理由拒绝请求。它是作者自用的实验性配置，**请自行判断是否适合你的使用场景**，并遵守你所在环境与所在地的法律法规。
- 许可证：MIT，见 [LICENSE](LICENSE)。
