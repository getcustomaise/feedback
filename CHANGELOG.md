# Customaise Changelog

All notable changes to the Customaise Chrome extension are documented here.

## [1.7.1] - Released

Available in the Chrome Web Store since 15 December 2026.

### Improved

- A script’s list of remotes says when Customaise could not check it with its server just now.
- In a script’s Quick Actions, an excluded site now offers to run the script there again, and says what each click did.

### Fixed

- A remote you ended stays ended. A script that keeps its remote up to date by itself could bring it back under a new link.
- With a site open in several tabs or accounts, a remote’s taps go to a tab that opened the remote, and stay with the tab it was opened from after that tab reloads.
- Script Decisions no longer sends the same inputs twice when a script asks again while they are being answered, and its loop guard keeps counting inputs whose reply was lost.
- When your provider rejects the key you saved for Script Decisions, the script’s Decisions menu and its status say so. They showed the script as enabled.
- A script keeps its Script Decisions provider when it updates, when you edit it, and when you include or exclude a page. Each of these asked you to choose the provider again, and the script got no answers until you did.
- The chat’s model picker and composer name a model only once Customaise knows whether you use your own key. They briefly showed Flash-Lite, Flash and Pro.
- With no key saved, Settings says to add one when you choose your own key. It said Token Packs would be used, which was not so, and called your provider “null”.
- When your agent gives a page tool an option the tool does not have, it is told which options the tool has, and nothing runs. The tool used to run as if the option had not been given.

### Companion update

- **MCP/CLI 4.0.1** and the matching **Claude Desktop 4.0.1 bundle**: its guides cover what is new for scripts here, CM_remote.update and whether a pending Script Decisions input has been sent. Your agents can also see each script’s version, and when a script’s provider key is missing or was rejected, and can choose the provider for a script shared with you.

---

## [1.7.0] - Released

Available in the Chrome Web Store since 4 December 2026.

### Added

- The chat tests what it builds on the page itself: it reloads the page, looks at the result, and clicks and types as you would. A bar at the top of the page shows what it is doing and lets you stop it.
- Before the chat first looks at or uses a site, it asks you, once per chat and site. With Full access on in Agent permissions it goes ahead, as your connected agents do.
- Revert puts your scripts back to any reply in the chat, and Redo brings back what it replaced. Edit one of your messages to send it again from that point.
- A chat can work on several scripts. The Scripts button in its header lists them and what each reply changed.
- Chats are named by AI after your first message.
- Hover a reply’s tokens to see what it read, what came from the cache and what it wrote. The context ring shows how full the chat is. Summarise shortens it whenever you like, and it happens by itself when the chat gets long.

### Improved

- In-browser Chat is now one conversation. Ask about the page, use its tools, or have it build and change your scripts, all in the same chat, with no modes, plans or steps to choose.
- Each thing the chat does shows as a line you can open, and each change to a script as a diff. While it works you can stop it, or send another message, which it reads at its next step.
- Chats on Customaise tokens run on Hydrogen, one model picked for its performance for the price. Power Users choose its reasoning level. On your own key you choose the model and reasoning, now including every Gemini 4 model on a Gemini key.
- Tokens are counted at the model’s own prices: on Hydrogen, reading from the cache counts a twentieth and writing counts five. Monthly allowances are now 100K on Free and 2M on Power User, and a Token Pack holds 4M. If you subscribed before this release you keep 5M, and packs you already bought keep theirs.
- Gemini Nano and the separate Browser Agent leave the chat. The chat tests on the page itself, and your scripts can still use Nano with @grant CM_promptAI.
- Elements you pick are checked when a script is saved and still found after a site changes, and a script can act on every element like the one you picked.

### Fixed

- The toolbar icon opens the panel on tabs that were open when Customaise updated, and the panel always shows when you click quickly or reopen it after closing.
- A page tool whose page changes or closes while it runs now ends at once. It used to wait five minutes.
- Voice input works in the panel on customaise.com.
- Security improvements.

### Companion update

- **MCP/CLI 4.0.0** and the matching **Claude Desktop 4.0.0 bundle**: your coding agent loads Customaise’s guides as skills when it needs them, can wait for your approval in the background, and `customaise doctor` shows which Customaise build is running. No tool or resource changes.

---

## [1.6.1] - Released

Available in the Chrome Web Store since 26 November 2026.

### Added

- With no chats yet, AI Chat opens on two cards: Agent Bridge, for the AI agent you already use, and In-browser Chat. Each card says what it runs on.
- Agent Bridge walks you through connecting your agent. Pick Claude, ChatGPT, Grok Bot or any agent, copy one prompt and paste it to your agent. The card watches for it, tells you when it is connected and lists each call it makes.
- When you ask Chat for a change that needs code, its reply has a “Build this as a UserScript” button. It switches the conversation and sends your request again.

### Improved

- An agent that can run commands connects in the conversation you are in, with no restart. It also sets up its MCP server for the next time it starts.
- Settings shows the same steps under Agent Bridge, in place of Quick Setup.
- A conversation switches between Chat and UserScript at any point. The mode used to lock after the first message.

### Fixed

- The setup command Customaise gives your agent starts the MCP server on a new install. The short npx command did not.
- Commands in the panel show two hyphens as typed. They were drawn as one dash.

### Companion update

- **MCP/CLI 3.6.1** and the matching **Claude Desktop 3.6.1 bundle**: `npx -y @customaise/mcp` starts the MCP server again, and `customaise doctor` waits for the extension on a first run. No tool or resource changes.

---

## [1.6.0] - Released

Available in the Chrome Web Store since 24 November 2026.

### Added

- Script Remotes: a script can make a remote for your phone, a page of its own whose buttons work the signed-in tab on your computer. Your AI agent gives you the link. Needs Power User with Remote HITL Approvals on.
- A remote keeps one link. When your agent changes the script, the remote you have open updates by itself, and a script can have several, one for each part of its job.
- Your account page lists every remote under Your Devices, in the browser it acts in, and a script’s Quick Actions lists its remotes with their links. A remote lasts until you end it, its script is deleted, or 30 days after it was last used.
- When a tool the remote calls needs your approval, you give it on the remote, by the same rules as everywhere else.
- From a remote you can hand something to your agent, such as the items you picked, and it carries on from there.

### Improved

- An approval you give on your phone or your account page reaches your browser in about a second. It used to take up to 20 seconds.
- Loading screens and the sign-in screen show the Customaise logo in glass, and the small spinners on buttons share one style.
- Chrome’s extensions page no longer lists ordinary states, such as being signed out, as Customaise errors.
- For agents: installing a script whose name is already taken names the installed script and says how to update it.

### Fixed

- On your account page, an approval you gave from another device no longer shows as failed when its tool ran.
- Sync starts even when Customaise is still saving scripts as Chrome opens. On some browsers it did not start at all.

### Companion update

- **MCP/CLI 3.6.0** and the matching **Claude Desktop 3.6.0 bundle** carry the Script Remotes guide your coding agent reads and its three inbox tools. The tool surface grows from 21 to 26.

---

## [1.5.1] - Released

Available in the Chrome Web Store since 20 November 2026.

### Added

- A script’s Quick Actions has Clear saved data. It removes the values the script has saved, such as its settings, after telling you how many there are.

### Fixed

- The panel keeps its frosted glass while a tooltip or a menu is open. Since 1.4.1, hovering a button could turn the whole panel dark and see-through.
- The panel’s shadow and corners draw cleanly on light pages, at every zoom level and while you drag it.
- The panel stays inside the window when it grows near an edge, and it can no longer be dragged past the bottom.
- With your browser set to dark, the panel no longer sits on a white rectangle on pages that support both light and dark, such as GitHub.
- Deleting a script no longer asks your other devices to settle a conflict over its saved values. With Sync Data off, a script’s values stay on the device that holds them.
- After Chrome closes Customaise’s storage, as it does when a disk fills up, saved values, script libraries and Script Decisions recover by themselves. They used to stay stuck until a restart.

### Companion update

- None. MCP/CLI 3.4.0 and its Claude Desktop bundle stay current.

---

## [1.5.0] - Released

Available in the Chrome Web Store since 18 November 2026.

### Added

- Script Decisions adds a third provider: Gemini Decisions API by Google. Save its key on your account page, then choose it in a script’s Decisions menu.
- With Gemini Decisions API, a script can ask about audio, video and PDF documents as well as text and images, with up to 1,000 questions in one list and scores of up to 255 levels.

### Improved

- A script can use a provider that answers only some of its question lists. The lists it can’t answer stay Off in the Decisions menu, and the rest run.
- OpenAI’s provider now shows its full name, OpenAI Decisions API. Your scripts and saved keys are unchanged.
- For agents: get_script_decisions lists which providers can answer each script.

### Companion update

- **MCP/CLI 3.4.0** and the matching **Claude Desktop 3.4.0 bundle** carry the Script Decisions guide your coding agent reads, which now compares Jev, the OpenAI Decisions API and the Gemini Decisions API. The 21-tool surface is unchanged.
- Restart MCP clients and resident CLI daemons after updating.

---

## [1.4.1] - Released

Available in the Chrome Web Store since 14 November 2026.

### Improved

- The panel opens faster, and pages stay smooth while it’s open.
- Agents ask before they install or subscribe to a marketplace listing for you, unless you’ve given them Full access in Settings → Agent permissions.
- For agents: reloading a tab waits until its tools are back, a mistyped tool name fails in seconds and lists the tab’s tools, and page reads say when a tab needs reloading.
- Voice input says when a site doesn’t let the panel use the microphone.
- Security improvements.

### Fixed

- Scripts that load very large @require or @resource files no longer stall.
- More reliable saved values, downloads and notifications for scripts.
- The script editor no longer reports its suggestions and notes as errors.

### Companion update

- **MCP/CLI 3.3.0** and the matching **Claude Desktop 3.3.0 bundle** carry the updated handbooks your coding agent reads: how to mark a tool whose result carries text other people wrote, and the token details a Script Decision reports. The 21-tool surface is unchanged.
- Restart MCP clients and resident CLI daemons after updating.

---

## [1.4.0] - Released

Available in the Chrome Web Store since 2 November 2026.

### Added

- AgentScripts can register tools on document.modelContext, the WebMCP standard name. When Chrome’s own WebMCP is turned on, Customaise works alongside it and your tool approvals still apply.
- Script Decisions: when a provider stops serving a model, the Decisions menu says so, and scripts on Automatic move to a newer one with no change.
- Full access can now include Script Decisions. Turn it on in Settings → Agent permissions, and your agents choose each script’s provider, switch its question lists and keep the provider when they change the script, without waiting for you.

### Improved

- Script Decisions sends up to 1,600 inputs at a time and waits up to five minutes for answers, answers repeated text from the last 24 hours for free, takes images and JSON as inputs, finds things in images with Jev’s Box questions, and lets you hold a Jev version for a script.
- Script Decisions has one daily limit per browser, set under Your Devices on your account page beside today’s count. It no longer sends usage alerts; set spending limits in your provider’s console.
- AgentScripts and context-menu scripts now keep their saved values and their @grant APIs in a protected space the page can’t reach.
- Restoring a backup imports every script. Options Customaise doesn’t use stay with the script, and the import dialog lists them. Large imports are faster, and an interrupted import tells you to import the same file again.
- @connect is read strictly: example.com covers its subdomains on any port, while *.example.com, a port, a whole URL or a pattern matches nothing. A script that relied on a wider reading now asks, or is refused.

### Fixed

- On http pages served from a LAN server, an intranet name or an IP address, copying from the panel and the Toolbox works, the panel logo shows, and voice input says why the microphone is off.
- A download asked to overwrite a file is saved as a numbered copy instead.
- @match, @include and @exclude patterns that differ only in letter case are all kept.
- Your scripts and AgentScripts now run on pages Chrome loads before you open them, such as an address it predicts as you type. They used to start only after a reload.
- The toolbar button opens and closes the panel every time, also when a page changes its address without reloading, an embedded frame loads, or Customaise has been idle.
- Page Tools keep a page’s WebMCP tools when you go Back to it and when Customaise has been idle, and a tool the page removes leaves the list.

### Companion update

- **MCP/CLI 3.2.9** and the matching **Claude Desktop 3.2.9 bundle** add agent tools for reading and changing Script Decisions when the person enables that access. The server now exposes 21 tools.
- Updated scripting handbooks cover the WebMCP standard name, plain HTTP pages, network permissions and the full Script Decisions API.
- Large WebMCP results can be saved to a file, and CLI output is written in full before the process exits.
- Restart MCP clients and resident CLI daemons after updating.

---

## [1.3.9] - Released

Available in the Chrome Web Store since 30 October 2026.

### Changed

- Requires Chrome 147 or later, matching the tested release baseline. Older Chrome versions are outside this release's support range.
- Turning on DevTools access or the Agent Bridge, and allowing or resetting a tool, now confirm in the same protected dialog as Full access. Turning them off and denying a tool still apply at once.
- Editing a script pauses its automatic updates; updating it by hand asks first.
- Private windows: scripts work on a copy of their saved values that ends with the session, and their downloads stay out of the normal history.
- Adds webRequest, webRequestAuthProvider and declarativeNetRequestWithHostAccess, used only on requests Customaise sends for a user's script. Chrome shows no new permission warning.

### Added

- Discovery onboarding separates UserScripts for you from AgentScripts for your agent, with interactive examples, recommendations and live browser setup checks.
- Playground offers six sample websites and prompts for creating and testing scripts. Its separate Connection check helps finish extension, permission, sign-in and agent setup without repeating onboarding. The extension's unavailable-page popup opens Playground.
- Eligible accounts can explicitly activate three days of Power User after onboarding, with a separate one-time return offer. The trials add no tokens and never overlap or stack; previously issued credits keep their original terms.
- Script commands: the commands a script registers run from its Quick Actions → Script commands, where access keys work as shortcuts, and from Chrome's right-click menu.
- Blocked pages, Allowed pages and Blocked sources in Settings → Scripts. Blocked pages starts with payment and banking pages (PayPal, Stripe, Deutsche Bank 24, Bank of America) and a few embedded widgets, so a script that ran there stays off until its entry is removed; Blocked sources starts with example.com. AgentScripts are not affected.
- Network permissions: a script that lists no sites asks before reaching a new one, a script that lists sites is refused for any other, and a download from a site the script did not list asks; saved choices are in Quick Actions → Network permissions.
- Manual Restore (Settings → Scripts) imports zip and JSON backups with each script's saved values and the backup's settings, including blocked and allowed pages and script options.
- Script options in Settings → Scripts → Advanced: @connect checks, @include matching, sandbox mode, cookie and local file access, header changes and Subresource Integrity.
- GM_xmlhttpRequest answers a server's sign-in challenge with the script's own credentials and shows Set-Cookie headers (HttpOnly ones only with GM_cookie).
- @run-at document-body, and @run-at context-menu for scripts run from Chrome's right-click menu. GM_audio for the tab's audio.

### Improved

- A script asking for an API Customaise does not provide, such as GM_webRequest, installs and runs, and its card names what it runs without.
- The setup alert directs users to Allow user scripts in Customaise's Chrome extension Details.
- IPv6 @connect hosts, including explicit ports, and compressed/large GM_xmlhttpRequest responses. Large bodies finish in order; transfer failures report an error instead of returning truncated success.
- Startup and response-transfer improvements, with saved-value recovery across navigation and worker restarts.

### Fixed

- Script headers rewritten by 1.3.7 or 1.3.8 are restored on update.
- Switches that are on stay green under the pointer.
- Data & Analytics shows Script Decisions usage together with your account figures instead of on its own while they load.

### Companion update

- **MCP/CLI 3.2.8** and the matching **Claude Desktop 3.2.8 bundle** carry the complete 1.3.9 UserScript reference, migration checks, API-specific return values and known browser limits. The 19-tool surface is unchanged.
- Restart MCP clients and resident CLI daemons after updating.

---

## [1.3.8] - Released

Available in the Chrome Web Store; confirmed live on 25 October 2026.

### Changed

- **Script Decisions follow the Decisions API.** Call `CM_decisions.create` or `createMany` with the questions written out in your script. With Jev selected, Customaise translates the questions and answers. The `@decisions` header from 1.3.7 is no longer read.
- **Decisions menu.** The branch icon beside a script opens its Decisions menu: choose the provider, switch each question set On or Off, and see today's decisions and any problems in the code.

### Added

- **Daily limits for each browser.** Set a daily alert and a daily stop limit on your account page. A browser marked Operated by an AI agent needs another device to switch Script Decisions on or loosen its limits.
- **Loop guard.** A script that keeps sending the same text pauses, and its Decisions menu shows why, with Resume.
- The Customaise AI editor knows `CM_decisions`, so it can add Script Decisions to a script when you ask.

### Improved

- Each batch of rows goes in one request, so large runs finish faster.

### Fixed

- You stay signed in when Chrome or the extension restarts. Since 1.2.5, a restart more than an hour after signing in could show you as signed out.
- On pages that also run a UserScript, Full access, approval requests, highlighted captures and the unsaved-changes panel work on every page load.
- AgentScript tools on a page reloaded after a browser restart are no longer refused as out of date.

### Companion update

- **MCP/CLI 3.2.7** and the matching **Claude Desktop 3.2.7 bundle** carry the rewritten Script Decisions guide. The 19-tool surface is unchanged.
- Restart MCP clients and resident CLI daemons after updating.

---

## [1.3.7] - Released

Available in the Chrome Web Store since 13 October 2026. Script Decisions as described here is replaced in 1.3.8.

### Added

- **Script Decisions.** Power Users can ask typed questions inside UserScripts and AgentScripts using Jev or Decisions API. Save separate provider keys, authorize a device and choose each script's provider in Quick Actions. Provider charges apply separately.
- **Device and script controls.** See Script Decisions status on script cards and in the bottom bar, pause it on a device without losing provider choices, and review provider and device usage. Appearance controls which inactive features remain visible.
- **Send an editable copy.** Share Script now offers a 24-hour link to an independent copy alongside Publish & share subscriptions. Power Users can send; free signed-in accounts can receive. Copies start disabled and keep their own edits and saved selectors. Refresh or stop the link from the source script.
- **Agent setup prompts.** Copy a CLI setup prompt for your coding agent or a Grok Bot setup prompt for its computer. Quick Setup explains all 19 built-in MCP/CLI tools.

### Improved

- Compact sharing and sync status icons explain each script's state. Script actions retain their spacing and divider on the same row as the enable switch.
- Learn pages and script guides explain Script Decisions metadata, bounded requests, provider setup and practical use cases, plus how sharing handles independent copies and subscriptions.

### Companion update

- **MCP/CLI 3.2.6** and the matching **Claude Desktop 3.2.6 bundle** include the Script Decisions reference and updated UserScript/AgentScript sharing guidance. The 19-tool surface is unchanged; agents cannot select a paid provider or authorize a device.
- Restart MCP clients and resident CLI daemons after updating.

---

## [1.3.6] - Released

Available in the Chrome Web Store. Includes the changes previously prepared
under 1.3.5 and 1.3.4.

### Added

- **Agent permissions.** Choose the default tool-permissions mode or enable
  Full access to run eligible tools without repeated Customaise approvals in
  this browser, including new and updated tools. Denied tools stay blocked,
  saved tool rules are preserved, and Chrome DevTools access remains separate.
  Full access is not synced and turns off when you sign out.
- **Interactive bottom bar.** Manage agent permissions, DevTools, Agent Bridge
  and sync in one place. Active features appear automatically. Appearance lets
  you keep each control visible while it is off as well.
- **AgentScript URL controls.** Quickly include or exclude sites, as with
  UserScripts. URL choices are saved with the script and included in encrypted
  sync when enabled.

### Fixed

- Approval recovery after interruptions and browser restarts, with pending
  actions checked against the correct account, script and page.
- Bridge and DevTools settings remain consistent during overlapping changes,
  sign-out and delayed saves. Unavailable status is shown explicitly.
- Permission confirmations remain centered and usable across panel sizes and
  browser zoom. Failed loading releases the page, failed saving keeps its error
  visible, and buttons reflect when an action can actually be accepted.

### Improved

- MCP Quick Setup folds away inside its own accordion.
- Consistent access icons and colors: green enabled switches, orange elevated
  access indicators, and yellow warnings for missing DevTools access.

### Companion update

- **MCP/CLI 3.2.5** and the matching **Claude Desktop 3.2.5 bundle** report the
  connected browser's agent permission mode. MCP 3.2.4 remains compatible;
  the 19-tool surface and bridge protocol are unchanged. The extension owns
  approval enforcement, and MCP cannot enable Full access itself.
- Restart MCP clients and any resident CLI daemon after updating.

This release does not announce the unfinished Google Flow migration,
verification of all marketplace integrations, or a hosted web-chat connector.

---

## [1.3.5] - Released

Earlier release candidate. Its changes are included in 1.3.6 above; confirm CWS rollout separately.

### Improved
- Faster switching between Settings, Script Management and Chat, with more responsive script toggles and the existing animations and frosted-glass appearance.
- Larger script libraries do less rendering work. Chat retains your reading position while responses stream.
- Gemini Nano now defaults to a 90-second generation limit. Choose up to four minutes in Settings → Local Models → Gemini Nano, and cancel earlier whenever needed.

### Fixed
- More reliable WebMCP permission decisions after page changes and bridge reconnects, with clearer refusal reasons.
- Temporary account-verification failures no longer become a false Free subscription. When access cannot be verified, affected tool calls return an explicit retryable error without consuming Free quota. Confirmed plan changes still apply normally.
- Sync conflict and preview dialogs use the same readable frosted glass as other popups.

### Added
- Per-tool Allow, Prompt and Deny choices now sync with encrypted scripts, including resets to the script default and restoration onto another browser. Update and complete sync on the browser holding your choices before removing its profile; previously discarded local-only choices cannot be recovered from older snapshots.

### Companion update
- Install **MCP/CLI 3.2.4** or the matching **Claude Desktop 3.2.4 bundle** alongside extension 1.3.5 for the complete fixes. The CLI is included in the MCP npm package. Restart MCP clients and any resident CLI daemon after updating.
- This candidate includes the saving, sync and approval-cancellation improvements described under 1.3.4 below.

---

## [1.3.4] - Released

Earlier September release candidate. Its changes are included in 1.3.5 above; confirm CWS rollout separately.

### Fixed
- More reliable script saving and sync, including after browser restarts.
- Approval prompts close correctly when an AI action is cancelled.

### Improved
- Clearer explanations and recovery options when an item cannot sync.
- Recover interrupted script changes inside Settings → Scripts. Cross-device sync now has one on/off control.
- For external AI agents, use the matching Customaise MCP server **3.2.3** for the complete save-progress and recovery flow. Restart your MCP clients after updating.

---

## [1.3.3] - September 2026

### Fixed
- Minor bug fixes and refinements.

---

## [1.3.2] - September 2026

### Added
- **Your Devices.** See browsers signed in to your account and mark those operated by an AI agent. Approval prompts can be routed to another browser, with local approval controls disabled. This does not isolate an agent with access to your account credentials or the whole computer.
- **Isolated approval controls.** Consent prompts run in an extension-owned frame, separate from the underlying page.
- Settings shows when the MCP server needs an update.

### Improved
- More reliable bridge connections when switching editors or using several at once, with progress while an approval is pending.
- Reinstalling preserves device identity. Settings explains when sync is enabled for your account but disabled in this browser.

### Fixed
- Nano and local-model selection errors, unwanted changes to the saved default model, and sign-in when browser-level sign-in is disabled.

---

## [1.3.1] - August 2026

### Added
- **Support conversations.** Ask questions, report problems and receive replies on your account page. Attaching recent page errors is optional and requires your choice.
- Notifications when support replies, with a direct link to the conversation.

### Fixed
- The extension panel opens on pages that overwrite the browser global `self`.
- If the panel cannot load, the toolbar popup explains the failure and offers to report it.

---

## [1.3.0] - August 2026

### Added
- **Terminal control.** The `customaise` CLI lets agents with a shell open tabs, manage scripts and call AgentScript tools through the same bridge and approval controls. `customaise init` creates a project primer.
- **Chat-friendly results.** Page context and console tools can return their results inline; screenshots can include the image. The Claude Desktop bundle uses inline output by default.
- **Bridge diagnostics.** `get_bridge_status` reports connection, plan and quota information without consuming tool quota.

### Improved
- Updated MCP protocol negotiation and reusable tool lists, while retaining compatibility with older clients.
- Tool descriptions distinguish reads and writes; failed screenshots report failure, and page reads can return inline when a workspace is unavailable.

---

## [1.2.9] - August 2026

### Added
- **Local models.** Run a model on your own hardware and pick it in the Chat model picker, beside the cloud ones. Point Customaise at llama.cpp, Ollama, LM Studio or vLLM, over localhost or a Tailscale name if the machine is somewhere else. Your prompts go straight from the browser to your server and draw no tokens, because the request never reaches us to be counted. Power User plan; add a server under Settings → Local Models.
- **Bring an OpenRouter key.** Your own key is no longer Google-only. Save an OpenRouter key on your Account page and pick any model it serves from the model picker. You can hold both keys at once, and each model runs on its own provider's key.

### Improved
- **The Browser Agent tests scripts with real browser input.** When it verifies a script on the live page, clicks, typing, drags and keyboard shortcuts arrive as the genuine article rather than synthetic events, so canvas apps and sites that ignore scripted events now work. Double-click and right-click do what their names say, and an action that cannot be carried out says so instead of reporting success.

### Fixed
- **The Browser Agent is withheld, with the reason shown, when your only key is OpenRouter.** It is built on Gemini Computer Use, which exists only on Google's own models, so connecting a Google AI Studio key alongside brings it back.

---

## [1.2.8] - June 2026

### Added
- **A live status strip for MCP and sync.** See your MCP bridge and cross-device sync at a glance, so you can tell at once whether your AI agent is connected and your scripts are syncing.

### Improved
- **A panel explains why scripts cannot run.** Click the toolbar icon on a page where they are not allowed (a `chrome://` or Web Store page) and you now get an explanation instead of nothing happening.
- **A one-step card connects your IDE agent over MCP.** Chat offers it directly, rather than sending you to the docs.

### Fixed
- **On-device AI (`CM_promptAI`) streaming is steadier.** Long replies stream all the way to the end without being cut short, and chunks no longer arrive duplicated.

---

## [1.2.7] - May 2026

### Added
- **On-device AI in Chat.** Pick Gemini Nano in the Chat model selector to run prompts locally on your machine. Free, private, no API key. Best for short questions and lightweight tool calls; longer planning still uses cloud models. Requires Chrome 148+ on desktop.
- **`@grant CM_promptAI` for scripts.** UserScripts and AgentScripts can call on-device AI directly. Declare `@grant CM_promptAI` and call `await CM_promptAI(prompt, opts?)` from your code. Pass a JSON schema for structured output. Script input stays on the user's machine.

### Improved
- The in-browser AI Chat that builds scripts now reaches for the right Customaise grant (on-device AI, Chrome DevTools, bulletproof selectors) when your description fits one.

---

## [1.2.6] - May 2026

### Added
- **Full-page and any-tab screenshots.** Capture a whole scrollable page in one image, or screenshot any open tab without changing focus.
- **Chrome DevTools Access.** An opt-in control under Settings → Scripts that lets a script use Chrome DevTools on the pages it matches. Off by default, resets every Chrome restart, and a single switch turns it off for every script at once. Chrome shows its standard yellow banner while a session is active and clears when it ends.

### Improved
- AI agents open new tabs in the background while building scripts, so your current tab keeps focus.
- Script Management opens faster.

### Fixed
- Scripts that contain regular expressions now save correctly. Editor error markers point to the exact line.

---

## [1.2.5] - May 2026

### Fixed
- Minor stability and UI fixes.

---

## [1.2.4] - May 2026

### Fixed
- Minor stability fixes.

---

## [1.2.3] - May 2026

### Added
- **MCP Bridge is now free** for any signed-in Customaise user. 50 calls per day, 150 per week. Power User unlocks unlimited.
- **Marketplace Phase 1+2.** Browse the curated AgentScript catalogue and install community scripts directly from customaise.com. Publishers get a portal to ship their own.

---

## [1.2.0] - April 2026

### Added
- **AgentScripts.** A new kind of script. Instead of changing how a page looks, AgentScripts expose tools on the page that any connected AI agent can call on your behalf through WebMCP. Write once, call from Cursor, Claude Code, Codex, or any MCP-compatible editor.
- **Human-in-the-Loop approvals.** Sensitive tool calls pause and wait for your explicit OK. Approve right in the tab, or from your Account Portal on any signed-in browser including your phone.
- **Account Portal redesign.** Pending approvals, purchase history, and activity feed live in one place.

### Improved
- Many stability and polish fixes across script management, chat, and sync.

---

## [1.1.9] - April 2026

### Fixed
- Minor bug fixes and stability improvements.

---

## [1.1.8] - April 2026

### Fixed
- Minor bug fixes and underlying stability improvements.

---

## [1.1.7] - March 2026

### Added
- **Cloud Script Sharing.** Publish scripts to the community, subscribe to others, and manage everything from your Account Portal.
- **MCP Server.** Connect AI coding agents (Cursor, Claude Code, Codex, Windsurf, Kiro, Antigravity) directly to Customaise via `npx -y @customaise/mcp`. Script lifecycle, visual DOM targeting, browser context, and screenshots, all from your IDE. Power User plan required.
- **Visual DOM selection.** Pick elements in the browser and get bulletproof selectors auto-pushed to your IDE.

---

## [1.1.6] - March 2026

### Added
- Voice-to-Text input with live waveform and 21 languages.
- Browser Agent: AI that sees your screen and clicks, types, and navigates autonomously.
- Language preference for AI responses and voice input (Settings > Appearance).

### Fixed
- Minor fixes to panel spacing, imported script handling, and UI animations.

---

## [1.1.5] - March 2026

### Fixed
- Saved data and preferences now persist reliably across page reloads.

---

## [1.1.4] - March 2026

### Added
- Animated favicon: spins while AI is working, green when idle.
- Quick Actions toolbar with streamlined script controls.
- Redesigned script list with domain pills and tab counts.
- Split-screen extension settings window for side-by-side setup.
- Auth expiry alerts surface before session silently drops.
- What's New notification system with cascading dismissal.
- Support page with help resources and contact options.

### Improved
- AI broadcasts scoped per conversation, no more cross-chat bleed.
- Workflow recovery after reload and system-blocked plan states.
- AI page-vision reload guidance and stale-capture warnings.
- All Pages match-rule toggle with safer guard logic.

### Fixed
- Right-edge resize now correctly anchors the left side.
- Dropdown menus rendering and position-shift on open.
- Accordion spring animation snap glitch on expand/collapse.

---

## [1.1.3] - March 2026

### Added
- Platform Activity Feed with real-time event monitoring.
- Bring Your Own Key (BYOK) with per-model token breakdown.
- Smart Protect Engine for SPAs and native dark modes.

### Improved
- Welcome onboarding with split-screen Developer Mode setup.
- Glassmorphic UI overhaul across all panels and components.

### Fixed
- Dark mode blur restoration and thumbnail inversion.
