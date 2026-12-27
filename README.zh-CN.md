[English](./README.md) · 简体中文

# SwarmCloud Skill

让编程助手为现有播放器或下载器接入 SwarmCloud SDK、排查接入问题、验证实际流量或提升 P2P 效率。支持 Codex、Claude Code、Gemini CLI 和 OpenCode。

## 粘贴 GitHub 链接，直接开始

在编程助手里打开**要接入 SDK 的应用项目**。将下面整段提示词粘贴到对话框，按项目实际情况调整需求。单次使用无需克隆仓库或安装 Skill。

```text
https://github.com/swarm-cloud/swarmcloud-skill
请读取上面仓库根目录的 SKILL.md，按里面的流程给现有 Video.js 播放器接入 SwarmCloud P2P。
先检查项目实际使用的播放内核，保留现有鉴权和切流逻辑。
我还没注册，先在 localhost 用默认配置验证播放和双端 P2P 流量。上线前再绑定域名、配置 SDK token。
```

助手需要能访问你的项目、GitHub 和 [SwarmCloud 在线文档索引](https://www.swarmcloud.net/llms.txt)。如果助手打不开仓库，可以把 [SKILL.md](./SKILL.md) 的内容和需求一起发给它。使用无法访问项目文件的聊天工具时，可附上播放器初始化代码和依赖版本，让助手给出适合项目的示例。

### 给移动端现有播放器接入

Flutter、React Native、原生 iOS 和原生 Android 都通过本地代理接入，支持任意播放器。助手会保留现有播放器和切流逻辑，在首播和每次切流时把原始地址交给 SDK 解析，再把返回的本地代理地址传给播放器。

```text
https://github.com/swarm-cloud/swarmcloud-skill
请读取仓库根目录的 SKILL.md，给我的 React Native 项目接入 SwarmCloud。
Android 和 iOS 都要接入，保留两端现有的播放器、鉴权和切流逻辑。
我已注册欧洲区，SDK token 在本地配置项 SWARMCLOUD_TOKEN 中。
请核对两端的应用绑定，分别验证首播、切流和双端 P2P 流量。
```

两端共用 React Native SDK。助手会分别检查 Android 和 iOS 的构建配置，并复用你已确认的可用区和 token 配置项。

### 已经接入了 SwarmCloud？

可以直接描述现象，让助手检查已有接入。

```text
https://github.com/swarm-cloud/swarmcloud-skill
请读取链接仓库里的 SKILL.md，帮我排查当前项目。
视频能播放，也能看到 peer，但 P2P 下载量一直为零。
请检查实际播放路径和 SDK 日志，告诉我如何用两个客户端复现，以及要比较哪些流量指标。
```

### 检查单页面应用中的重复初始化

助手会检查播放器插件、CDN 脚本和现有组件是否已经启动 SwarmCloud，复用正常工作的接入，确认每个实例由谁创建和释放后再清理冗余代码。

```text
https://github.com/swarm-cloud/swarmcloud-skill
请读取 SKILL.md。我离开播放页再返回后，SwarmCloud 的统计回调次数越来越多。
帮我定位并修复重复初始化，保留现有依赖版本。
请测试快速切流、初始化中途离开、不刷新页面再返回，以及关闭一个播放器后另一个能否继续播放。
```

### 升级 SwarmCloud SDK

可以指定目标 SDK 版本，也可以要求升级到最新稳定版。如果只想评估升级影响，可以明确要求只读检查。

```text
https://github.com/swarm-cloud/swarmcloud-skill
请读取 SKILL.md，将当前项目的 SwarmCloud SDK 升级到最新稳定版。
核对新版 SDK 与当前播放器的兼容性。
保留鉴权、频道标识和切流逻辑。对比升级前后的播放和 P2P 流量，
告诉我实际加载的版本和回滚方法。
```

### 提升 P2P 效率

如果已有 P2P 流量，可以说明播放类型、延迟要求和现有的 HTTP、P2P 流量统计。对于直播，可以提供脱敏后的媒体播放列表，方便助手对照 [SwarmCloud 最新直播配置建议](https://www.swarmcloud.net/guides/optimization#recommended-m3u8-config-for-live)。

```text
https://github.com/swarm-cloud/swarmcloud-skill
请读取仓库根目录的 SKILL.md。我的 HLS 直播已接入 SwarmCloud，但 P2P 下载占比偏低。
怎样在不增加直播延迟的前提下提升 P2P 效率？
请检查实际播放列表、同一清晰度下观众请求的分片是否重叠，以及 CDN 的 Range 支持情况。
按优先级给出建议和验证方法，先不要改配置。
```

## 接入流程

Web 项目可以自己选择接入顺序。告诉助手你想先做哪一步，它会沿着这条路径继续。

- **先在本地验证。** 如果对应 SDK 支持，直接用 `localhost` 默认配置测试播放、切流和 P2P 流量。等准备上线时，再完成下面的账号配置，并在绑定的域名下复测。
- **先绑定域名和配置 token。** 如果已有部署域名，可以从第一步开始，也可以直接提供已确认的配置。

1. **选择可用区。** 告诉助手观众主要在哪些国家或地区。观众主要在中国大陆时，助手会推荐[广州区](https://www.cdnbye.com/tracker.html#%E5%B9%BF%E5%B7%9E)，并引导你到 [SwarmCloud 控制台](https://dash.swarmcloud.net) 注册。已有账号请提供注册时实际选择的可用区。
2. **绑定域名或 App ID。** Web 项目验证运行播放器的页面域名。如果播放器在 iframe 里，核对内嵌页面的域名。移动端按平台绑定发布版 App ID。完成后在控制台获取 SDK token。
3. **配置 SDK。** 确认可用区和绑定结果，告诉助手本地存放 SDK token 的配置项名称。助手会读取对应平台的最新接入指南和 API，核对依赖版本后修改项目。请避免将 token 值粘贴到对话或提交到仓库。打包进客户端的 SDK token 对客户端用户可见。
4. **验证传输。** 助手会分别报告播放或下载结果、SDK 活动和实测 P2P 流量，列出仍需你完成的测试。

例如，完成注册和绑定后，可以这样回复：

```text
我注册时选了香港区，已验证 player.example.com。
SDK token 在本地配置项 SWARMCLOUD_TOKEN 里。请使用这个配置项完成接入，
运行项目测试，再告诉我如何验证 P2P 流量。
```

### 同一视频的 m3u8 地址因用户而异

如果不同用户播放同一视频时拿到的 m3u8 地址不同，可以提供脱敏后的地址结构，注明哪些字段会变化。例如 `/auth/{viewer}/movie-A/720p/index.m3u8` 中只有 `{viewer}` 会变化。助手会检查 SDK 的频道匹配规则，保留原始播放请求和鉴权信息。

Web HLS 如果只有查询参数里的签名变化，通常可以沿用默认配置。如果用户鉴权信息位于路径中，可能需要自定义 `channelId`，即使在 `localhost` 也需要 SwarmCloud SDK token。还没有 SDK token 时，可以先让两端使用同一播放地址验证基础传输。不同用户地址能否匹配，需要再用各自的播放地址实测。

## 如何确认 P2P 生效

本地验证时，在同一台电脑上用两个独立浏览器会话打开相同的 `localhost` 播放器页面。基础测试使用默认配置。验证自定义频道时，两端使用相同的注册可用区和 SDK token，分别加载各自的播放地址。已绑定的站点或 App 使用相同的可用区和 SDK token，在同一局域网用两个网页或两台移动真机测试。两端使用相同的内容标识，同时播放同一视频的重叠片段。测试文件下载时，让两端请求同一文件中有重叠的数据。

移动端先按 A → B → A 切流，确认三次都通过本地代理播放。再让两端持续播放同一条流，从两端都起播后开始计时，建议观察约 90 秒。若只有 HTTP 流量，可让第二端晚 5–10 秒启动，保持两端播放的分片有重叠，再测一轮。

对比每端同一会话前后两次记录的 HTTP 和 P2P 流量。**任一端的 P2P 上传量或下载量增长**即可确认发生了实际传输。peer 数量反映连接情况。只有一个客户端时，可以让助手列出当前 SDK 的统计字段、单位和双端复测步骤。

## 可选安装，方便下次使用

想在后续会话中直接调用 Skill，可以把下面整段安装请求发给助手。表中的路径相对于应用项目根目录。

```text
https://github.com/swarm-cloud/swarmcloud-skill
请为当前项目安装 swarmcloud-skill。读取仓库根目录的 SKILL.md，
如果你是 Claude Code，保存到 .claude/skills/swarmcloud-skill/SKILL.md。
如果你是 Codex、Gemini CLI 或 OpenCode，保存到 .agents/skills/swarmcloud-skill/SKILL.md。
按需创建父目录。如果已有同名文件，覆盖前先让我看差异。
```

| CLI | 项目内目标路径 | 如何在新会话中检查 |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/swarmcloud-skill/SKILL.md` | 输入 `/skills` 或键入 `$` 查找 Skill。 |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/swarmcloud-skill/SKILL.md` | 输入 `/swarmcloud-skill` 查看命令补全。 |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/swarmcloud-skill/SKILL.md` | 输入 `/skills list`，需要刷新时运行 `/skills reload`。 |
| [OpenCode](https://opencode.ai/docs/skills/) | `.agents/skills/swarmcloud-skill/SKILL.md` | 请助手用 `skill` 工具加载 `swarmcloud-skill`。 |

Codex、Gemini CLI 和 OpenCode 可以共用同一份文件。希望所有项目都能调用时，将表中的路径放在用户主目录下即可。更新接入流程时，重新发送安装请求。每次接入或排错时，Skill 都会重新查阅在线 SDK 文档。

### 安装后的调用示例

在对应 CLI 的对话框里输入以下提示词。

**Codex**

```text
$swarmcloud-skill 帮我给这个 Video.js 项目接入 SwarmCloud。请先确认项目使用的是 VHS 还是 hls.js 插件，再选择对应的 SDK。
```

**Claude Code**

```text
/swarmcloud-skill 给现有 hls.js 播放器接入 SwarmCloud。保留鉴权请求头，并验证切流时旧实例是否释放。
```

**Gemini CLI**

```text
请使用 swarmcloud-skill 给这个 Flutter 项目接入 SwarmCloud。先找出 Android 和 iOS 发布版的 App ID，告诉我如何在控制台注册。
```

**OpenCode**

```text
请用 skill 工具加载 swarmcloud-skill。检查播放器能看到 peer 但 P2P 下载量为零的原因，并给出双端测试步骤。
```
