# @capgo/capacitor-plugin-audiosession

Know when audio is interrupted or the output route changes on iOS, for example when headphones are plugged in, and switch output to the speaker. Keeps call, voice and media apps in control of sound.

<a href="https://capgo.app/?ref=plugin_audiosession"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-audiosession" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_audiosession">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_audiosession) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-audio-session` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-audio-session to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_audiosession) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_audiosession)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-audiosession/main/assets/github-social-preview.png" alt="@capgo/capacitor-audio-session for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Current route**: `currentOutputs()` returns the active audio outputs.
- **Override output**: `overrideOutput()` forces the speaker or returns to the default route.
- **Route changes**: the `routeChanged` event fires when headphones or other devices connect or disconnect.
- **Interruptions**: the `interruption` event fires when a call or another app interrupts audio.
- **Platforms**: iOS. iOS only. Android and web are stubs.

**This plugin works on iOS only.**

This plugin is a port of <https://github.com/saghul/cordova-plugin-audioroute> and allows iOS applications to get notified about audio session interruptions and route changes (for example when a headset is connected). To query and override the audio device in use is also supported.

## Why Capacitor AudioSession?

The only **free** and **maintained** iOS audio session plugin for Capacitor:

- **Audio route control** - Detect and manage headphones, Bluetooth, speakers
- **Interruption handling** - Respond to phone calls, alarms, and other interruptions
- **Output override** - Force audio to speaker or restore default routing
- **Same JavaScript API** - Compatible interface with paid alternatives
- **iOS-specific** - Leverages AVAudioSession for deep iOS integration

Essential for VoIP apps, music players, podcast apps, and any app requiring precise audio routing control.

## Documentation

The most complete doc is available here: https://capgo.app/docs/plugins/audiosession/

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\* | v9.\*.\* | ✅ |
| v8.\*.\* | v8.\*.\* | On demand |
| v7.\*.\*       | v7.\*.\*                | On demand   |
| v6.\*.\*       | v6.\*.\*                | ❌          |
| v5.\*.\*       | v5.\*.\*                | ❌          |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-audio-session` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-audio-session@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-audio-session` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
npm install @capgo/capacitor-plugin-audiosession
npx cap sync
```

For now this plugin works only in Capacitor 4.0+.

## API

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Need more features? Full-suite Capgo plugins

This plugin is a focused, lightweight package. If you need a broader native feature set in one plugin:

- [`@capgo/capacitor-native-audio`](https://github.com/Cap-go/capacitor-native-audio) ([docs](https://capgo.app/docs/plugins/native-audio/)) — Need more than Querying & overriding audio output routes and listening to audio route changes & interruptions? `@capgo/capacitor-native-audio` includes this plus Full native audio playback engine, preloading, playlists/queues, background playback, and lockscreen notifications.

<!-- capgo-related-plugins:end -->

<docgen-index>

* [`currentOutputs()`](#currentoutputs)
* [`overrideOutput(...)`](#overrideoutput)
* [`addListener('routeChanged', ...)`](#addlistenerroutechanged-)
* [`addListener('interruption', ...)`](#addlistenerinterruption-)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)
* [Type Aliases](#type-aliases)
* [Enums](#enums)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

iOS-only plugin to query and control the audio session output and listen to
route changes and interruptions.

### currentOutputs()

```typescript
currentOutputs() => Promise<AudioSessionPorts[]>
```

Get the current active audio output routes.

On web and non-iOS platforms, this resolves to an empty array.

**Returns:** <code>Promise&lt;AudioSessionPorts[]&gt;</code>

--------------------


### overrideOutput(...)

```typescript
overrideOutput(type: OutputOverrideType) => Promise<OverrideResult>
```

Override the current audio output route.

Use `speaker` to force playback through the built-in speaker, or
`default` to restore the system-selected route.

| Param      | Type                                                              | Description                       |
| ---------- | ----------------------------------------------------------------- | --------------------------------- |
| **`type`** | <code><a href="#outputoverridetype">OutputOverrideType</a></code> | The desired output override type. |

**Returns:** <code>Promise&lt;<a href="#overrideresult">OverrideResult</a>&gt;</code>

--------------------


### addListener('routeChanged', ...)

```typescript
addListener(eventName: 'routeChanged', listenerFunc: RouteChangeListener) => Promise<PluginListenerHandle>
```

Listen for audio route changes (e.g. headset connected/disconnected).

| Param              | Type                                                                | Description                                    |
| ------------------ | ------------------------------------------------------------------- | ---------------------------------------------- |
| **`eventName`**    | <code>'routeChanged'</code>                                         | The route change event name.                   |
| **`listenerFunc`** | <code><a href="#routechangelistener">RouteChangeListener</a></code> | Callback invoked with the route change reason. |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### addListener('interruption', ...)

```typescript
addListener(eventName: 'interruption', listenerFunc: InterruptionListener) => Promise<PluginListenerHandle>
```

Listen for audio session interruptions (e.g. incoming call) and their end.

| Param              | Type                                                                  | Description                                  |
| ------------------ | --------------------------------------------------------------------- | -------------------------------------------- |
| **`eventName`**    | <code>'interruption'</code>                                           | The interruption event name.                 |
| **`listenerFunc`** | <code><a href="#interruptionlistener">InterruptionListener</a></code> | Callback invoked with the interruption type. |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

--------------------


### Interfaces


#### PluginListenerHandle

| Prop         | Type                                      |
| ------------ | ----------------------------------------- |
| **`remove`** | <code>() =&gt; Promise&lt;void&gt;</code> |


### Type Aliases


#### OverrideResult

Result of an output override request.

<code>{ success: boolean; message: string; }</code>


#### OutputOverrideType

Output override type.
- `default`: Use the system-selected route.
- `speaker`: Force playback through the built-in speaker.

<code>'default' | 'speaker'</code>


#### RouteChangeListener

Listener called when the audio route changes.

<code>(reason: <a href="#routechangereasons">RouteChangeReasons</a>): void</code>


#### InterruptionListener

Listener called when the audio session is interrupted or ends.

<code>(type: <a href="#interruptiontypes">InterruptionTypes</a>): void</code>


### Enums


#### AudioSessionPorts

| Members                 | Value                           |
| ----------------------- | ------------------------------- |
| **`AIR_PLAY`**          | <code>'airplay'</code>          |
| **`BLUETOOTH_LE`**      | <code>'bluetooth-le'</code>     |
| **`BLUETOOTH_HFP`**     | <code>'bluetooth-hfp'</code>    |
| **`BLUETOOTH_A2DP`**    | <code>'bluetooth-a2dp'</code>   |
| **`BUILT_IN_SPEAKER`**  | <code>'builtin-speaker'</code>  |
| **`BUILT_IN_RECEIVER`** | <code>'builtin-receiver'</code> |
| **`HDMI`**              | <code>'hdmi'</code>             |
| **`HEADPHONES`**        | <code>'headphones'</code>       |
| **`LINE_OUT`**          | <code>'line-out'</code>         |


#### RouteChangeReasons

| Members                              | Value                                         |
| ------------------------------------ | --------------------------------------------- |
| **`NEW_DEVICE_AVAILABLE`**           | <code>'new-device-available'</code>           |
| **`OLD_DEVICE_UNAVAILABLE`**         | <code>'old-device-unavailable'</code>         |
| **`CATEGORY_CHANGE`**                | <code>'category-change'</code>                |
| **`OVERRIDE`**                       | <code>'override'</code>                       |
| **`WAKE_FROM_SLEEP`**                | <code>'wake-from-sleep'</code>                |
| **`NO_SUITABLE_ROUTE_FOR_CATEGORY`** | <code>'no-suitable-route-for-category'</code> |
| **`ROUTE_CONFIGURATION_CHANGE`**     | <code>'route-config-change'</code>            |
| **`UNKNOWN`**                        | <code>'unknown'</code>                        |


#### InterruptionTypes

| Members     | Value                |
| ----------- | -------------------- |
| **`BEGAN`** | <code>'began'</code> |
| **`ENDED`** | <code>'ended'</code> |

</docgen-api>

## License

MIT

