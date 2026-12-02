# [Sendbird](https://sendbird.com) Chat SDK v3 for iOS(Obj-C)

## Deprecation Note (v3)
:warning: Please note that Sendbird’s SDK v3 will be deprecated by **July 2023**. You may still use the older SDKs at your choice, but no new updates or bug fixes will be made to SDK v3.

**We recommend clients to plan their migration to SDK v4 as early as possible as there are breaking changes.** We also provide prioritized support for migration and any issues related to v4. SDK v4 provides far richer and robust features in Websocket, Local caching, Polls, Scheduled Messages, Pinned Message, and many more. So try it out now! ([Chat SDK v4 samples](https://github.com/sendbird/sendbird-chat-sample-ios/))

## Build with Claude Code or Codex

The [Sendbird Client Plugin](https://tools.docs.sendbird.com/plugins/client) is Sendbird's official plugin for Claude Code and Codex. It adds Sendbird Chat, UIKit, and Calls (1-to-1 voice and video calls) to iOS, Android, React, and React Native apps, writing code from Sendbird documentation and the Sendbird SDK installed in your project. Its source is at [sendbird/sendbird-client-plugin](https://github.com/sendbird/sendbird-client-plugin).

The [Sendbird CLI plugin](https://tools.docs.sendbird.com/plugins/cli) signs you in to Sendbird and manages your apps, users, and channels, and the Client Plugin can take the App ID from the app you choose there. The CLI plugin needs Node.js 22.23.4 or a later 22.x release, or 24.22.1 or a later 24.x release, and its setup installs the Sendbird CLI with npm if it is missing.

In Claude Code:

```bash
claude plugin marketplace add sendbird/sendbird-plugins
claude plugin install sendbird-client@sendbird
claude plugin install sendbird-cli@sendbird
```

To move an app from Chat SDK v3 to v4, start a new session in your project and run `/sendbird-client:upgrade-sdk`, asking to move to v4. The plugin plans the move from Sendbird's public migration guide, Chat SDK first and UIKit after it, and changes your project only after you confirm.

In Codex:

```bash
codex plugin marketplace add sendbird/sendbird-plugins
codex plugin add sendbird-client@sendbird
codex plugin add sendbird-cli@sendbird
```

Start a new session. When Codex shows **Hooks need review**, choose **Review hooks**, check what each hook runs, and press `t` to trust them. Then call `$sendbird-client:upgrade-sdk` in your project and ask to move to v4.

The Client Plugin runs local shell scripts as hooks. Review [What runs on your machine](https://github.com/sendbird/sendbird-client-plugin#what-runs-on-your-machine) before installing.
