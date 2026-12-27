---
name: swarmcloud-skill
description: Integrate or upgrade SwarmCloud SDKs, fix duplicate initialization and SPA lifecycle issues, configure channelId, and verify, troubleshoot or optimize P2P traffic. Use for SwarmCloud requests and projects using its SDKs. 适用于 SwarmCloud 接入与 SDK 升级、重复初始化、单页面应用切流与销毁、可用区和 SDK token 配置、动态 m3u8 路径与 channelId、流量验证和排错、提升 P2P 效率及降低 CDN 用量。
---

# SwarmCloud SDK integration

Work in the user's language. Preserve the user's player and project conventions. Inspect the existing integration before editing. For verification alone, use the current setup and step 4. For an upgrade or lifecycle fix, follow the relevant sections below and reuse confirmed account settings. Keep advice and audits read-only unless the user requests changes.

## Read the live documentation

Fetch [the SwarmCloud index](https://www.swarmcloud.net/llms.txt) afresh for each task. Use a web reader or an HTTP client such as `curl -fsSL --max-time 20 https://www.swarmcloud.net/llms.txt`. Confirm the response contains SwarmCloud documentation links. Open the relevant linked pages as needed, including the actual code examples and configuration tables. The index alone is insufficient to implement an API.

- **Web:** select by playback engine and content type. Video.js using VHS and Video.js using `videojs-hlsjs-plugin` have different guides. Trace the active source handler when both dependencies exist.
- **Flutter, React Native, native iOS and native Android:** select by framework and content type. All four use a local proxy and support any player. Use the framework guide for Flutter or React Native, including when the app wraps a native view. React Native uses `react-native-swarmcloud` on both Android and iOS. For a native app, use its platform guide. Treat example players as illustrations of where to supply the URL.
- Ask which target to integrate only if the project and request leave a material ambiguity.
- Use the selected SDK's integration guide and matching API reference together. Check installed types, exports and package versions before applying examples. Resolve differences against the installed version or its official versioned docs. Avoid silently upgrading the player's dependencies.
- If retrieval fails or a page is incomplete, retry with another available reader. If still blocked, identify the missing URL and request its contents or a matching official export. Continue independent work and flag any unverified assumptions. Do not guess package names, API calls, zone values or eligibility. Keep project data and credentials out of documentation requests.

## Detect existing integrations and duplicate initialization

Trace the active player or downloader from its entry point through source loading, switching and teardown. Check manifests and lockfiles, CDN scripts, wrappers, plugins, native dependencies and runtime versions for SwarmCloud. A package name or CDN hostname alone cannot establish which engine runs or whether it is obsolete.

- **New or partial setup:** follow the normal setup order for a new integration. For a partial integration, resume at the first missing step and reuse compatible dependencies.
- **Already working:** reuse the active path and verify it. Repeating the same integration request should leave code and dependencies unchanged.
- **Suspected duplicates:** identify who creates and releases each engine. Check for bundled P2P plus a standalone engine, duplicate script or plugin registration, and app-level plus component-level initialization. Verify overlapping instances or repeated callbacks for the same owner before removing anything. Account for legitimate concurrent players, per-source replacements and shared mobile proxies.
- **Confirmed duplicates:** keep the documented integration that handles the active source. Consolidate redundant hooks and configuration without losing authentication, settings or independent players. Check remaining consumers before removing a dependency.

## Upgrade an existing SwarmCloud SDK

Upgrade when requested. For an integration or repair that requires a version change, explain the compatibility issue and scope the change to the affected dependency. Distinguish an SDK upgrade from a player upgrade.

1. Record the resolved and runtime versions, integration method and pre-change playback or download results. Capture switching, SDK activity and transfer evidence when available. Preserve a rollback path for the affected files and lockfiles.
2. Honor the requested target. For “latest”, check the official package registry or release channel for the current stable release and confirm compatibility with the player, framework, platform and build tools. Identify blockers if that release is incompatible. Do not silently substitute a different version.
3. Compare official release notes, exports and types for the installed and target SDK versions. Map changed package names, initialization, options, callbacks, counter units and cleanup. Flag unsupported settings rather than guessing replacements.
4. Use the existing package manager or CDN approach. Update the relevant lockfile and matching worker or runtime assets where required. Replace superseded wiring in the same change. Preserve zone, token references, content identity, proxy behavior and fallback. Avoid unrelated dependency updates.
5. Verify the loaded version. Repeat the baseline using the playback and P2P checks in section 4 below. Check for stale bundles and old hooks. Report old → new versions, changes, regressions, unverified behavior and how to restore the prior integration.

## Improve P2P efficiency

When asked to raise the P2P ratio, improve sharing or reduce CDN traffic, start with the indexed [P2P optimization guide](https://www.swarmcloud.net/guides/optimization) and the relevant SDK reference. For advice alone, give prioritized recommendations without starting registration or changing the project. Use available evidence first. If details are missing, give conditional suggestions and ask only for useful context such as a redacted media playlist or traffic samples.

1. Identify the platform, content type and goal. If P2P traffic is zero, use step 4 and the troubleshooting guide first. For low but nonzero traffic, check how many viewers request overlapping segments of the same content, rendition and channel. Check HLS identity below when URLs vary.
2. **Live HLS.** Inspect the active media playlist, following the selected variant if given a master playlist. Count complete segments from `#EXTINF`, inspect actual durations and sum the live window. Compare both duration and count with the [current live m3u8 recommendations](https://www.swarmcloud.net/guides/optimization#recommended-m3u8-config-for-live). Give the current targets, check outliers across refreshes and suggest packager changes where justified. Measure playback delay from the live edge separately from playlist length. Respect the latency budget and keep these targets specific to live HLS.
3. **Renditions and delivery.** If adaptive bitrate splits viewers across renditions, propose a controlled same-rendition comparison and explain the quality trade-off. Check [HTTP Range support](https://www.swarmcloud.net/guides/optimization#allow-http-range-request) on the origin and CDN where applicable. Verify a partial segment request returns `206` and the expected `Content-Range`. For cross-origin Web playback, check CORS and any required OPTIONS preflight. Confirm SDK support and defaults before suggesting a setting. Follow platform-specific tips only for the active SDK.
4. For each priority, explain the evidence, proposed change, trade-off and retest. Compare one change at a time under similar concurrency, content, quality and observation windows. For a measured download share, use `ΔP2P downloaded / (ΔHTTP downloaded + ΔP2P downloaded)` with consistent units and a positive denominator. Exclude uploads. Track startup, rebuffering and live latency alongside the ratio. A two-client transfer confirms sharing but cannot predict production savings.

## Check HLS playlist identity

For HLS integration, optimization or traffic diagnosis, inspect the playlist URL builder and any existing channel logic. Compare the original m3u8 URLs for the same rendition across viewers or token refreshes, and for different videos. If a variable field is ambiguous, ask for the URL template or two redacted paths showing which parts vary. Never request live signed URLs.

Check the current identity rules in the selected SDK's API reference linked from the index. For Web HLS, read [Dynamic M3u8 Path Support](https://www.swarmcloud.net/web-hls/API#dynamic-m3u8-path-support).

- Keep the default when it already groups equivalent streams and separates distinct ones. Web HLS ignores query parameters by default, so a rotating query signature alone usually needs no override.
- If viewer-specific path segments split one stream, or ignored query fields distinguish different content, follow step 3 to derive a stable channel. Preserve an existing mapping that already works.

## Choose the Web integration order

For a new Web setup, when the selected SDK guide confirms that `localhost` can use the defaults, offer both paths before asking for account details. Follow an explicit preference immediately. If the user hasn't chosen, ask once in their language, for example:

> 你可以先在 localhost 验证播放和 P2P 流量，稍后再绑定域名、配置 SDK token。也可以先绑定域名、配置 token，再开始接入。你想先走哪条路径？

- **Local first:** proceed to steps 3 and 4 on `localhost` with the documented defaults. Skip account questions for this baseline. If custom channel matching is needed, explain the SDK token requirement in step 3. Without it, continue with a shared test URL where possible and mark cross-viewer matching as pending. Keep production settings intact. Before deployment, complete steps 1 and 2 and retest on the bound origin.
- **Account first:** follow steps 1–4, reusing confirmed details. If the user wants to deploy after a local test, complete steps 1 and 2, apply the confirmed configuration to the existing integration, and repeat step 4 on the bound origin.

Check the actual player page origin. Do not extend the localhost allowance to a LAN IP, preview domain or native app without documentation.

## 1. Select the tracker zone

Read the account setup and tracker zone guides from the index. Reuse confirmed account details. If registration status is unknown, ask whether the user already has an account and, if so, which zone they registered in.

Include **Guangzhou (广州)** alongside the zones in the English guide. For users registered in Guangzhou or audiences mainly in mainland China, read the [official Guangzhou section](https://www.cdnbye.com/tracker.html#%E5%B9%BF%E5%B7%9E). In step 3, use the code example for the target platform under that section and verify it against the installed SDK. The dashboard label and SDK value can differ.

For a new account, ask where most viewers or download users are located. Recommend Guangzhou for a primarily mainland Chinese audience. Otherwise recommend the nearest available zone from the current guides. Explain the choice and direct the user to [the SwarmCloud dashboard](https://dash.swarmcloud.net) to register. If the audience spans regions, explain that peers in different zones cannot share data. Use the zone actually selected during registration for configuration, even if it differs from the recommendation.

## 2. Bind the site or app and obtain the SDK token

Identify the binding target from the project and confirm any deployment-specific details with the user.

- **Web:** identify the production origin of the page running the player. For an iframe, check the embedded page's origin. Distinguish it from the media CDN hostname. Guide the user through domain validation in the dashboard.
- **Apps:** identify the app ID for each targeted platform and build variant. Check the final Android application ID, Apple bundle identifier, or desktop app ID as applicable. Reuse the confirmed zone and local token reference where applicable. Confirm each platform's binding independently, even when the IDs match. Ask only about missing bindings.

For any details still missing, ask the user to confirm the binding and registered zone and supply the **SDK token** or the name of an existing configuration entry containing it. Prefer a local configuration reference. Keep token values out of chat summaries, logs, committed examples and test fixtures. Never ask for a dashboard password or management API key.

While waiting, inspect the code and run the unmodified playback baseline if available. Wait for confirmation before wiring the live configuration. If the user explicitly requests a scaffold, use clearly marked placeholders and identify what remains unconfigured.

## 3. Configure and integrate

Read the selected integration guide and API reference before editing. Refresh the index and those pages when resuming in a new session. For account-based integration, map the confirmed zone and token to the documented `p2pConfig` fields or platform-specific initialization arguments. Match field casing, zone values and types to the target SDK. Follow the project's configuration conventions. A client SDK token bundled in an app is visible to its clients.

Reuse a compatible SDK dependency or install the missing one using the project's package manager. On the Web, attach the engine at the active player's documented loading hook. Preserve playback controls, authentication, HTTP fallback and existing Service Worker behavior. Clean up listeners and engine resources according to their ownership and lifetime.

For any stream or file, keep the SDK's default content identity when it correctly matches equivalent data and separates distinct content.

### Web single-page applications

- Initialize in the client lifecycle once the player and its DOM node are ready. Keep ownership in a stable component reference or the existing shared service. Avoid render-time construction, server-side browser access and duplicate setup while imports are pending.
- Separate source changes from mounting. Reuse the engine when supported. If the SDK binds to a replaced loader, release the old binding before attaching its successor. Cancel pending work or ignore stale completions after a newer selection, navigation or unmount. Dispose any late-created resources.
- Pair setup with cleanup in the framework's own lifecycle. Handle React effect replays, Vue cached route activation and deactivation, and reused route components when applicable. Preserve intended background playback. Remove owned hooks, listeners, timers and subscriptions. Release engines and players in the documented order, leaving shared resources in use by others intact.

### Configure a custom HLS channel only when needed

Use the selected SDK's documented hook. For Web HLS, set the SwarmCloud SDK token in `p2pConfig` before configuring `channelId`, even on `localhost`. Use the same registered zone and SDK token on both clients. Reuse confirmed settings. Ask for missing settings only when proceeding with a custom channel. The viewer's media authorization token belongs only in the original request.

Derive the ID from a stable content key or parse the original playlist URL on each load, switch and refresh. Remove only confirmed viewer-specific fields from the ID. For example, `/auth/{viewer}/movie-A/720p/index.m3u8` should match across viewers while remaining distinct from movie B and other renditions. Retain relevant site, tenant, asset, version and content-selecting query fields. Avoid a global constant or a shared filename such as `index.m3u8`. Never rewrite signed playlist or segment requests to make IDs match. Do not group personalized or otherwise different media bytes.

### Mobile playback through the local proxy

1. Trace the existing first load, source switch, retry and disposal paths. Keep the user's player, source selection, controller lifecycle and switching logic. If a wrapper hides the URL, find its source setter or adapter. Ask for that code if needed. Do not introduce a sample player or rewrite the switch flow. Before editing, record a playback and switching baseline when possible.
2. Check the build setup for each target. Verify Android Gradle, plugin and AndroidX requirements, or iOS deployment target, package manager and native module registration. For React Native check the app's architecture and native linking. If a build fails, identify the failing module and its actual requirement before proposing a scoped fix. Avoid copying a test project's build settings or changing the whole app's network policy for a loopback exception.
3. Initialize the SDK once per documented lifetime and await readiness before parsing. At the point where the player accepts a source, pass the original media URL through the installed SDK's URL parser and supply its returned local proxy URL to the existing player. Apply this on first play, every switch, switching back and any retry that reloads the source. Keep the original URL separate for content identity, refreshed credentials and documented fallback. Never proxy an already proxied URL.
4. Preserve headers, cookies and signed URLs using the SDK's documented upstream request options. Keep existing controls, error handling and cancellation. If parsing is asynchronous, discard stale results after a newer selection or disposal. Reuse the project's cleanup path and release only resources owned by this integration.

## 4. Verify playback and P2P transfer

Run the project's relevant build and tests. Exercise playback, source changes and cleanup, or download completion for file delivery. Use the matching SDK's documented counters, callbacks and errors. Reuse existing diagnostics or add a small test-only probe when needed. Include the actual test steps and any relevant error messages with sensitive values redacted.

For duplicate or SPA checks, count live instances and subscriptions per owner across rerenders, rapid A → B → A changes, navigation away and return without a full reload. Include leaving during initialization. Verify that only the latest source plays, disposed owners stop receiving updates, and remounting restores playback and SDK traffic without accumulating listeners. When players coexist, disposing one must leave the others working.

For mobile playback, repeat the baseline on each requested platform. Exercise A → B → A through the existing switch controls when a second source is available. On every load verify actual playback progress and that the player consumes the SDK's returned local URL. Distinguish a direct source bypass from HTTP downloads through the proxy. For live HLS, a sliding window can move the position backwards and a UI may clamp progress to the reported duration. Check the native playback clock and decoded frames when UI progress is unreliable. Allow time for delayed traffic callbacks after playback starts.

For a transfer test, use two clients on the same LAN. For Web localhost tests, open the same player page in two isolated browser sessions on one machine. Use SDK defaults for the baseline and the step 3 settings for custom channels. For a bound site or app, use two pages or two devices with the same registered zone and SDK token. Prefer physical devices for mobile. If using independent simulators, identify them and report the scope of the result. Match content identity and play overlapping segments of the same stream, or request overlapping data from the same file.

For dynamic HLS paths, give each viewer a different valid URL for stream A. Confirm both original requests succeed, both channel IDs match and P2P traffic grows. Switch one client to B and back to A when possible. Check for a distinct ID and no cross-stream sharing on B, then renewed transfer on A. If IDs match but traffic stays at zero, check segment identity against the selected SDK's guide before considering a `segmentId` override.

Record initial and later HTTP and P2P counters for each client in the same session. Sum incremental callbacks or subtract cumulative samples as documented, with units. Reset the baseline on a source change or session restart. For mobile tests, observe about 90 seconds of overlapping playback by default, respecting user time limits. If P2P stays at zero, record the result, allow automatic signaling retries and repeat with the second client starting 5–10 seconds later while keeping segment overlap. These timings are test defaults, not SDK requirements.

Report three results separately, with evidence for each:

- **Playback or download:** report first load, switching or file completion per target. Include initial failures, retries, fallback paths and untested targets.
- **SDK activity:** report the actual request path and observed engine events or HTTP/P2P traffic callbacks. A proxy URL confirms routing. Successful playback alone cannot establish SDK activity.
- **P2P transfer:** an increase in P2P upload or download volume on either client confirms transfer. Report the client, direction, change and units. The other client's counters may update later. Peer counts, tracker connections and HTTP traffic alone are insufficient.

If traffic stays at zero, consult the indexed troubleshooting guide. Check SDK warnings, the actual origin or app ID, content identity, and whether a peer has data the other client needs. For account-based integrations, also check binding, zone and token configuration. If a second client or runtime is unavailable, mark transfer as pending and give a reproducible test with the exact counters to watch. Include links to the official pages used and any remaining user action.
