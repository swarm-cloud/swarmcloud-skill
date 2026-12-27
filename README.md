English · [简体中文](./README.zh-CN.md)

# SwarmCloud Skill

Use your coding assistant to add SwarmCloud P2P delivery to an existing player or downloader, troubleshoot an integration, verify traffic between peers, or improve the P2P ratio. Works with Codex, Claude Code, Gemini CLI, and OpenCode.

## Start with a GitHub link

Open your **application project** in your coding assistant. Paste the entire prompt below into the chat and adapt the request to your project. You can skip cloning and installation for a one-time task.

```text
https://github.com/swarm-cloud/swarmcloud-skill
Read SKILL.md at the root of the linked repository and follow it for this task.
Add SwarmCloud P2P to my existing Video.js player. Check which playback engine
it uses and preserve authentication and stream switching.
I haven't registered yet. Test playback and P2P with two clients on localhost
using the SDK defaults. I'll bind the domain and configure the SDK token before launch.
```

The assistant needs access to your project and permission to read GitHub and the [live SwarmCloud documentation index](https://www.swarmcloud.net/llms.txt). If it can't open the repository, paste the contents of [SKILL.md](./SKILL.md) alongside your request. In a chat without project access, include the player initialization code and relevant dependency versions for a tailored example.

### Keep your mobile player

Flutter, React Native, native iOS and native Android all use a local proxy with any player. The assistant keeps your existing player and stream-switching logic. On first play and each source change, it passes the original URL to the SDK and gives the returned local proxy URL to your player.

```text
https://github.com/swarm-cloud/swarmcloud-skill
Read SKILL.md at the repository root and integrate SwarmCloud into my React Native app.
Keep the existing players, authentication and stream switching on Android and iOS.
I registered in Europe. The SDK token is in my local SWARMCLOUD_TOKEN setting.
Check each app binding and verify first play, switching and two-client P2P traffic on each platform.
```

Both platforms use the same React Native SDK. The assistant checks each platform's build configuration and reuses the zone and token reference you confirmed.

### Already using SwarmCloud?

Describe the symptoms and ask the assistant to check the existing integration.

```text
https://github.com/swarm-cloud/swarmcloud-skill
Read the linked repository's SKILL.md and use it to troubleshoot this project.
Playback works and I see peers, but P2P downloads stay at zero.
Check the active playback path and SDK logs. Show me how to reproduce
the issue with two clients and which counters to compare.
```

### Check for duplicate initialization in a single-page app

The assistant checks whether a player plugin, CDN script or existing component already starts SwarmCloud. It reuses working integrations and checks ownership before removing anything.

```text
https://github.com/swarm-cloud/swarmcloud-skill
Read SKILL.md and check why SwarmCloud callbacks multiply after I leave the
player page and return. Fix duplicate initialization without upgrading dependencies.
Test rapid switching, leaving during startup and returning without a page reload.
Check that closing one player leaves the other playing.
```

### Upgrade the SwarmCloud SDK

Name a target SDK version or ask for the latest stable release. For an upgrade plan without code changes, ask for a read-only review.

```text
https://github.com/swarm-cloud/swarmcloud-skill
Read SKILL.md and upgrade this project's SwarmCloud SDK to the latest stable release.
Verify that the new SDK version is compatible with the current player.
Preserve authentication, channel IDs and stream switching. Compare playback and P2P
before and after the upgrade. Report the actual versions and how to roll back.
```

### Improve P2P efficiency

If traffic is already flowing, share the playback type, latency constraints and any available HTTP and P2P counters. A redacted media playlist helps the assistant compare your live stream with the [current SwarmCloud recommendations](https://www.swarmcloud.net/guides/optimization#recommended-m3u8-config-for-live).

```text
https://github.com/swarm-cloud/swarmcloud-skill
Read SKILL.md in this repository. Our live HLS player already uses SwarmCloud,
but the P2P download share is low. How can we improve it without increasing live latency?
Check the active playlist, rendition overlap and CDN range support.
Rank your recommendations and explain how to measure each change. Give advice only.
```

## What happens during integration

For Web projects, tell the assistant which path you prefer.

- **Test locally first.** If the SDK supports it, verify playback, stream switching, and P2P traffic on `localhost` with the defaults. Before launch, complete the account setup below and retest on the verified domain.
- **Bind the domain and configure the token first.** If you know the deployment domain, start with step 1 or share the details you have already confirmed.

1. **Choose a zone.** Tell the assistant where most viewers are. It will recommend a tracker zone, including [Guangzhou](https://www.cdnbye.com/tracker.html#%E5%B9%BF%E5%B7%9E) for audiences primarily in mainland China, and guide you to the [SwarmCloud dashboard](https://dash.swarmcloud.net). If you already have an account, use the zone you registered in.
2. **Bind your site or app.** Verify the domain of the page running the player, including the embedded page for an iframe. For mobile apps, register the release App ID for each platform. Obtain the SDK token in the dashboard.
3. **Configure the SDK.** Confirm the zone and binding, then share the name of the local setting that holds the SDK token. The assistant reads the current integration guide and API reference for your platform, checks installed versions, and updates the project. Keep token values out of chat and source control. A token bundled into a client is visible to its users.
4. **Verify delivery.** The assistant reports playback or download success, SDK activity, and measured P2P traffic separately. It identifies any tests you still need to run.

For example, after registering you can reply:

```text
I registered in the Hong Kong zone and verified player.example.com.
The SDK token is in my local SWARMCLOUD_TOKEN setting. Please use that setting,
run the project tests, and show me how to verify P2P traffic.
```

### HLS playlists with per-viewer URLs

If two viewers get different m3u8 URLs for the same video, share a redacted URL pattern and identify the fields that change. For example, in `/auth/{viewer}/movie-A/720p/index.m3u8`, only `{viewer}` rotates. The assistant checks the SDK's matching rules and preserves the original signed requests.

For Web HLS, a changing query signature alone usually works with the defaults. A viewer-specific path may require a custom `channelId` and a SwarmCloud SDK token even on `localhost`. With no SDK token yet, you can still test the same URL in both sessions. Matching different viewer URLs remains unverified until you test them together.

## Verify P2P traffic

For a local test, open the same `localhost` player page in two isolated browser sessions on one computer. Use the defaults for a baseline. For custom channels, use the same registered zone and SDK token with each viewer's own media URL. For a bound site or app, use two pages or two physical mobile devices on the same LAN with the same zone and SDK token. Use the same content ID on both clients. Play overlapping segments of the same stream, or download overlapping ranges of the same file.

On mobile, switch A → B → A and check that all three loads use the local proxy. Then keep both clients on one stream for about 90 seconds after both start playing. If you see only HTTP traffic, try starting the second client 5–10 seconds later while keeping the segments in sync.

Compare each client's HTTP and P2P counters at two points in the same session. **An increase in P2P upload or download volume on either client confirms a transfer.** A peer count indicates connectivity. If you have only one client, ask the assistant for the SDK's counter names, units, and steps for a second client.

## Optional installation for repeat use

Paste this prompt to install the skill for future sessions. The table lists paths relative to your application’s project root.

```text
https://github.com/swarm-cloud/swarmcloud-skill
Install swarmcloud-skill for this project. Read the repository's SKILL.md
and save it as .claude/skills/swarmcloud-skill/SKILL.md for Claude Code
or .agents/skills/swarmcloud-skill/SKILL.md for Codex, Gemini CLI, or OpenCode.
Create parent directories as needed.
Show me any differences before replacing an existing copy.
```

| CLI | Project destination | Check in a new session |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/swarmcloud-skill/SKILL.md` | Run `/skills` or type `$` to find the skill. |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/swarmcloud-skill/SKILL.md` | Type `/swarmcloud-skill` and check completion. |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/swarmcloud-skill/SKILL.md` | Run `/skills list`. Refresh with `/skills reload`. |
| [OpenCode](https://opencode.ai/docs/skills/) | `.agents/skills/swarmcloud-skill/SKILL.md` | Ask the assistant to load `swarmcloud-skill` with the `skill` tool. |

Codex, Gemini CLI, and OpenCode can share the same file. To install for all your projects, use the same destination under your home directory instead of the project root. Repeat the installation request to update the workflow. The skill reads the online SDK docs on each integration or troubleshooting task.

### Examples after installation

Paste one of these prompts into the corresponding CLI's chat.

**Codex**

```text
$swarmcloud-skill Add SwarmCloud to this Video.js project. Check whether it uses VHS or an hls.js plugin before choosing the SDK.
```

**Claude Code**

```text
/swarmcloud-skill Integrate SwarmCloud with the existing hls.js player. Keep the current auth headers and verify cleanup when switching streams.
```

**Gemini CLI**

```text
Use swarmcloud-skill to integrate SwarmCloud into this Flutter app. Find the Android and iOS release App IDs and walk me through registration.
```

**OpenCode**

```text
Load swarmcloud-skill with the skill tool. Check why this player shows peers but zero P2P downloads, then give me a two-client test.
```
