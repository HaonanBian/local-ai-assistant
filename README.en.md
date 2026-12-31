# Building a local AI assistant on Windows

[简体中文](README.md) · **English**

**Ollama for local inference · Dify for shopping workflows · AstrBot for messaging · WebView2 for the desktop app**

I wanted one window where I could chat, compare prices, change a budget, and turn useful replies into cards. A pricing bug changed the order in which I built the system. Two stores quoted ¥29 and ¥28. Adding “no other fees at either store” to the same quotes made the assistant report ¥27 for the first store and reverse its recommendation. I fixed the calculator before adding model-driven tool selection, draft confirmation, and crash recovery.

As of December 31, 2026, I had verified local chat, price calculations, public product searches, and the activity log in the main workspace. The Windows app passed cold-start and repeat-launch checks. The account holder also confirmed the status of one Taobao order in a read-only check. **Drafts and background tasks use fictional data. The workspace cannot place, pay for, cancel, or refund real orders, or send unsolicited messages.**

[Architecture](#architecture-and-entry-points) · [Setup](#setup-in-dependency-order) · [Shopping](#shopping-and-order-status) · [Permissions](#permissions-and-recovery) · [Troubleshooting](#troubleshooting) · [Test results](#test-results) · [Deployment](#deployment-and-rollback) · [Status](#status-of-the-twelve-planned-capabilities)

## Architecture and entry points

The workspace, Dify, and the original assistant share one Ollama service. Each manages its own conversations and permissions. Ordinary workspace chat goes directly to the local model. Public product searches send keywords to shopping sites. Messaging and signed-in order checks also require network access.

**For a first chat**, prepare the project environment and model in steps 1 and 2, then go to step 6. Start Dify for shopping workflows and AstrBot for messaging when needed. Offline calculations require a separate pricing file.

```text
Windows desktop app / browser
└─ Chat workspace 8767
   ├─ Chat and restricted tool selection → Ollama 11434
   ├─ Offline quotes → local offers.py
   ├─ Public search → Manmanbuy, Suning, Dangdang
   ├─ Explicit read-only command → published Dify app (connector paused)
   ├─ Order guidance → Taobao or Instant Commerce panel → temporary browser
   └─ Simulated drafts, simulated tasks, activity log → separate SQLite stores

Dify 80 → shopping Chatflow → shopping MCP → direct answer or Ollama
QQ / WeChat direct messages → AstrBot adapters and plugin → original assistant
Original web UI 8765 → original assistant → Ollama / local drafts and memory
```

| Purpose | Local entry point | What to check |
| --- | --- | --- |
| Desktop app | `desktop\bin\LocalAI.exe` | One window with the embedded UI. Starts or reuses the workspace and model service |
| Browser workspace | `Open-Chat-Workspace.cmd`, `127.0.0.1:8767` | Chat, cards, tool history, permissions, tasks, audit |
| Model | `127.0.0.1:11434/api/tags` | Installed models. Verify inference separately |
| Dify | `localhost/apps`, `localhost/published-apps` | Edit the draft in Studio and test the active flow in the published app |
| Bot management | `127.0.0.1:6185/#/platforms` | Configure, enable, disable, or sign in to each adapter |
| Original assistant | `127.0.0.1:8765/#chat`, `127.0.0.1:8765/#qq` | Original web chat, QQ pairing and unpairing |
| Order panels | `Open-Taobao-Orders.cmd`, `Open-Flash-Orders.cmd` | Separate temporary loopback ports. Connect to the relevant site manually |
| Earlier previews | `Open-AI-Workspace.cmd` on 8766, task rehearsal on 8768 | The former is read-only. The latter has its own test database. Daily use is on 8767 |

These are configured addresses. Which services are running depends on how the system was started. An HTTP success response alone cannot establish that a model can answer, a plugin has loaded its settings, or a login is still valid.

### Four days of changes

| Date | Main changes |
| --- | --- |
| Dec 28 | Inventoried existing services and channels, built a read-only preview, and switched to a chat-first design. Reproduced a pricing bug during review and tested the fix in a container without network access. |
| Dec 29 | Updated only the shopping MCP service. Released chat, cards, tool selection, product matching, and bundle suggestions. Aligned the Dify draft and published flow. Started isolated tests and a simulated order ledger. |
| Dec 30 | Completed one live read-only request from the workspace to Dify and later paused the old configuration. Added separate grants, simulated drafts, a task queue, bot settings, and a read-only Taobao panel. |
| Dec 31 | Switched the desktop app to WebView2. Fixed page changes in Instant Commerce and routing for order questions. Deployed the activity log and waited 15 minutes to verify real expiry in the main workspace. |

## Setup in dependency order

Dify, Ollama, AstrBot, and the original assistant were already installed when I took inventory on December 28. I reconstructed their setup from the project scripts and deployment notes. Later changes have test and runtime evidence. I did not reinstall the entire system on a clean machine.

`<project-root>` and `<dify-root>` refer to separate directories. Commands assume PowerShell 7 on Windows. **This is a documentation repository.** The named scripts and application dependencies belong to the original installation and are not bundled here.

### 1. Separate source, runtime, and user data

| Location | What belongs there |
| --- | --- |
| `<project-root>` | `workspace_app` for chat, `local_agent` for the original assistant, `console_app` for the old preview and shared probes, `desktop` for the Windows app, `tests` |
| Model and Python | `ollama\ollama.exe`, `models`, and `astrbot-venv`. Startup scripts point the services at a shared set of model weights |
| Bots | `third_party\AstrBot` source, `astrbot-dashboard\dist` management UI, `astrbot-runtime` for runtime files and the local shopping plugin |
| `<dify-root>` | Compose files and overrides under `repo\docker`, the `shopping-mcp` source, deployment and verification scripts |
| Persistent data | Browser site data, a dedicated WebView2 profile, bot runtime data, the original assistant’s drafts and memory, simulation databases, and the audit database stay separate |

The recorded environment used Windows x64, Python 3.13.15, Ollama 0.40.26, `qwen3:8b`, Dify 1.21.1, and AstrBot 4.30.5. These versions describe this installation.

- `setup.ps1` creates the base directories and `.venv`. The full launcher uses a different environment, `astrbot-venv`. This AstrBot checkout requires Python 3.12 or later. Prepare its dependencies, then check `aiohttp`, `httpx`, `beautifulsoup4`, Playwright, and Edge. `requirements-optional.txt` only covers optional browser dependencies.
- Before moving the installation, review fixed paths in initialization and startup scripts, model and data directories, and `workspace_app/chat.py`. Copying the workspace alone leaves out `<dify-root>\shopping-mcp\offers.py`. Offline calculations need that file on the host, even if Docker is running.
- Verify that Docker Desktop can run Linux containers. Check the WSL disk location and available space. Building the desktop app also requires the system C# compiler, the WebView2 Runtime, and the SDK version expected by the build script.

### 2. Verify the local model

Place the Ollama executable under `ollama` and point `OLLAMA_MODELS` at the project's `models` directory. For initial setup, `pull-model.ps1` sets that variable, starts the service if needed, and pulls `qwen3:8b`. If the model is already present, check the list first. The normal launcher does not download weights.

```powershell
# From the project root, list local model names.
(Invoke-RestMethod 'http://127.0.0.1:11434/api/tags').models.name
```

Ollama listens on `127.0.0.1:11434`. Both parallel requests and concurrently loaded models are limited to one, so conversations can queue. After the model appears, send a short, non-sensitive prompt and a follow-up. The first cold-start probe timed out here. The model list and chat worked after the service was ready.

### 3. Deploy Dify and the shopping tools

1. Prepare the matching Dify Compose files and local settings. Preserve volumes and bind the site and debug ports to loopback. This installation had a Linux amd64 image archive. Run `.\Download-Dify-Images.cmd --list` from the project root to inspect the package list. For an offline move, import the matching archive into Docker first. Prepare the custom shopping image and persistent data separately.
2. Add `shopping-mcp` to the Compose override with build context `../../shopping-mcp`. Its image includes `offers.py`, `shopping.py`, and `server.py`. The service uses Streamable HTTP at `shopping-mcp:8080` on the container network. That port is not published to Windows.
3. `Start-Dify.cmd` runs the deployment script. It checks the Linux engine, data disk, model, and Compose configuration, then obtains missing images. Check the proxy, web UI, API, workers, plugins, sandbox, PostgreSQL, Redis, Weaviate, and shopping service. The first inventory showed 16 running containers. The one-time permissions initializer exited with code 0. Use the current service list and health checks for subsequent deployments.
4. Check `/apps` and `/console/api/setup`. The first returned 200 and the second reported `step` as `finished`. Initialize the administrator through `/install` only when the step is `not_started`. Install the Ollama plugin with signature verification enabled. Add `qwen3:8b` as a chat model in the provider settings. In this setup, containers reach Ollama at `http://host.docker.internal:11434`.
5. Register the shopping Model Context Protocol (MCP) service in Dify and inspect its five read-only tools. Taobao/Tmall lookup, Meituan lookup, and cross-platform coupon search provide public leads. `compare_offers` calculates quotes and `shopping_assistant` handles combined requests. Test fictional quotes before trying the published app.

```powershell
# From <dify-root>\repo\docker, inspect services and status.
docker --context desktop-linux compose config --services
docker --context desktop-linux compose ps --all
```

From `<dify-root>`, `.\verify-docker.ps1 -ProbeModel` tests inference from the API container. Test the Dify plugin and the published workflow separately.

### 4. Publish the Chatflow and check which branch ran

Create a Chatflow in Dify Studio. In the published graph, user input goes to `shopping_assistant`, followed by a code node and a conversation-variable update for follow-up questions. A conditional branch returns useful shopping results directly. Empty results go to the local model.

The draft once had 3 nodes while the published flow had 8. Publishing the old draft would have dropped the shopping branch. I saved a reference snapshot, restored the published flow into the draft, and compared nodes, edges, features, and variables. The first publish attempt failed because of an incompatible session type. A separate session created the new version, but the app still pointed to the old one. I completed the switch, verified version 2 in a fresh session, and retained version 1.

**Verify the executed nodes.** All five version 2 requests succeeded. An ordinary question went through 7 nodes, including the shopping tool and Ollama. The public product example used 6 nodes and returned the tool output directly. Three more requests covered an initial quote, a delivery-fee correction, and a change to an unknown fee in the same conversation. Each request traversed only one branch of the 8-node graph.

### 5. Connect AstrBot and the original assistant

Place the dashboard under `astrbot-dashboard\dist`, set `ASTRBOT_ROOT` to `astrbot-runtime`, and put `astrbot_plugin_local_shopping` in `data\plugins` under that runtime. The plugin serves the original assistant through `local_agent/server.py`. One process hosts the AstrBot dashboard on 6185 and the original assistant on 8765. Starting the fallback `app.py` as well would cause a port conflict.

- Use `.\launch-local-ai.ps1 -ServiceOnly` when needed. Check the dashboard and the original assistant separately. Launching the new desktop app alone does not start the bot backend.
- Give each QQ bot a stable, distinct instance identifier. Select the intended bot on the original connection page and send its one-time pairing instruction privately before it expires. Switching bots clears the old hint. Check the target again before unpairing. WeChat uses the existing `weixin_oc` adapter and requires the account holder to sign in. Login, verification, and payments stay with the user.
- The shopping plugin handles supported direct messages and filters duplicates, group messages, and unpaired QQ senders. Each bot pairs separately. Context and drafts are scoped by instance and private conversation. Up to 6 recent messages stay in memory. The original assistant accepts 1 to 8 allowlisted product links and uses temporary browser contexts for remote channels. Confirming a local draft only changes its local state.
- Under Bots and channels, each instance has settings for local model, role, chat, context, link comparison, and local drafts. After a plugin upgrade, check that the UI says the assistant has loaded the settings before relying on new restrictions.

### 6. Replace the preview with a chat workspace

The original preview on 8766 showed read-only service status and grouped shortcuts for everyday use, shopping, and administration. Its search box only found shortcuts. The daily workspace on 8767 opens on a blank chat page, with connections and permissions in settings. The current browser stores history, theme, and cards. Cards support drag-and-drop with gaps, keyboard movement, undo, and persistence across refreshes. Narrow screens have their own ordering. A reply becomes a saved card only after manual confirmation.

Open `Open-Chat-Workspace.cmd` from the project root or use the command it runs.

```powershell
& .\astrbot-venv\Scripts\python.exe -B -m workspace_app --model --open
```

The workspace listens on loopback and checks the host and request origin. In `workspace_app`, `registry.py` lists tools, while `policy.py` and `router.py` constrain selection and execution. Ordinary questions go to the model. Simple quotes use the calculator. For multi-step tasks, the model can select steps, but the program extracts arguments from the original request and verified results. Missing, misordered, repeated, or unauthorized steps stop execution. Expand a reply to see sources, steps, timing, and status.

The examples below retain the Chinese prompts used by the application. The English descriptions explain their intent and expected behavior.

| Prompt to paste into the workspace | Meaning and expected behavior |
| --- | --- |
| `讲讲如何比价` | Explain how to compare prices without visiting websites |
| `先检查本机模型，再把结果做成卡片` | Check the model and preview a card. Do not save it automatically |
| `不要联网，甲店商品25元包邮；乙店商品20元运费6元，再做成卡片` | Compare ¥25 with ¥26 offline and preview a card. Follow up with `乙店运费改为2元` to change store B's shipping to ¥2. Its total becomes ¥22 and it should win |
| `帮我看看外卖送到了吗` | Ask whether a food delivery has arrived. The UI asks for the provider and waits without opening a website |

### 7. Build the Windows app

After trying an Edge app window, I kept the web UI and embedded it in a C# WinForms application with WebView2. Place the matching SDK package at `desktop\WebView2.nupkg`. The build pins `1.0.3537.50`. Run `.\desktop\build.ps1` to verify the package digest, component versions, and signatures, then compile the x64 `LocalAI.exe`. Point the desktop shortcut to that executable. `launch-local-ai.ps1` without arguments also starts it.

The client uses `--model --ensure` to start or reuse the workspace, checks the home page identity, and loads the UI. A second launch brings the existing window to the front. The old Tk client was removed. The bot backend and pairing page remain available. WebView2 has its own storage, so browser cards do not automatically appear on the desktop. In an isolated profile, fictional cards and the theme survived reopening, and the narrow window had no horizontal overflow.

## Shopping and order status

### Fixing a quote that reversed the recommendation

The same fictional quote failed in both the original source and the running container. To verify the fix, disable public queries in the workspace and paste the exact regression input.

```text
预算28元，甲店餐费24元，配送费3元，包装费2元；乙店餐费26元，配送费2元，包装费0元，均无其他费用
```

The budget is ¥28. The prompt gives the item, delivery, and packaging charges below and ends with “no other fees at either store.”

| Store | Items | Delivery | Packaging | Old result | Correct result |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | ¥24 | ¥3 | ¥2 | ¥27 | **¥29, over budget** |
| B | ¥26 | ¥2 | ¥0 | ¥28 | **¥28, eligible** |

Both per-store and global parsing rules could interpret “no other fees” as free packaging. Missing fields in structured quotes could also turn into zeros. The combined tool sometimes treated a quote with a budget as a request for help.

The fix keeps items, delivery, packaging, other charges, and verified discounts separate. Calculations use integer fen, with 100 fen per yuan. Preserve explicit amounts and ask about missing or conflicting charges. A delivery voucher does not replace the shipping fee. Conditional free shipping keeps its threshold. Corrections affect only the named store and field. A new quote clears the previous terms.

- Five of the original 15 inputs picked the wrong store. After adding counterexamples, 32 calculator tests passed. A separate sweep of 288 combinations of wording, separators, suffixes, and store order produced ¥29 for A and ¥28 for B every time.
- After the container update, loopback HTTP checks covered two calculation tools and four follow-ups. “No other fees” still selected B. A ¥27 budget was ¥1 short. A delivery correction could produce a tie. Unknown packaging stopped the comparison.
- In a separate published-flow test, increasing B's delivery fee to ¥5 brought its total to ¥31 and put A first. Marking that fee unknown stopped the recommendation. With a ¥28 budget, both would be over budget.

### Comparing public prices

The workspace extracts model numbers, ISBNs, colors, editions, and quantities from links or keywords. It honors the requested sources. Manmanbuy provides promotion leads. Suning and Dangdang provide listings, sellers, and product details. Different editions, bundles, conflicting categories, and unclear discounts need separate treatment. A login challenge, verification screen, or empty page leaves the relevant information unverified.

**Shipping can reverse the ranking.** A public ISBN search found five sellers. The first two listed ¥6.20 and ¥7.20, with shipping unknown. Assuming ¥2 shipping for the first and free shipping for the second makes the second ¥1 cheaper. If both ship for free, the first is ¥1 cheaper. Only the listed prices came from the sites. Both shipping scenarios were hypothetical.

**Meeting a free-shipping threshold can still cost more.** Two books from one seller were listed at ¥24 and ¥21, both with free shipping at ¥45. The original search truncated site-wide results and missed the same seller's sixth-ranked item. The revised search checks the seller, category, product link, threshold, and budget before selecting candidates. The main workspace found the pair and stopped suggesting it when the add-on budget dropped to ¥20.

Buying the first book alone costs `24 + shipping` yuan. If the pair ships free and all other conditions stay the same, the pair costs ¥45. It saves money only when shipping on the first book exceeds ¥21. With shipping unknown, show the subtotal and that condition. Personal coupons, subsidies, regional shipping, membership, stock, and the final checkout amount still require verification on the platform.

### What counts as a verified order check

I reviewed pre-checkout quotes, order submission, lookup, cancellation, and refunds across Taobao, Tmall, instant delivery services, Meituan, JD, Pinduoduo, Suning, and Dangdang. I also checked the scope of AI integrations on Taobao and Douyin's merchant platform. Store orders, merchant after-sales tools, and enterprise procurement each require a specific business role. Product search access does not grant personal order-history access.

This project has no general personal-buyer order API or verified transaction sandbox. Order checks use a visible official web page and are limited to the selected order.

| Route | How it works | Evidence and limits |
| --- | --- | --- |
| Standard Taobao | The user signs in. Identify the order list and search box, check the current page, and use a temporary search tab if needed. Accept only a complete visible number and an explicit status from the same order | Live switching from All orders to Awaiting receipt and back succeeded. The user confirmed one lookup matched. The exact internal matching path was not recorded |
| Taobao Instant Commerce / Ele.me | Use a separate connection. The user opens the detail page and explicitly checks it before matching the number. Main-page navigation invalidates that check | Live login and detail-page troubleshooting took place. The revised match passed on fictional pages only. Live retesting is paused |
| Meituan food delivery | The consumer page directed the user to the app. The workspace gives the same guidance | Personal order lookup is unavailable |
| Other or ambiguous sources | Ask which provider owns a bare number. Offer guidance for unsupported providers. Reject mixed requests that also ask for a transaction | Tested with fictional prompts and history. No cross-platform forwarding, bulk retrieval, or automatic sign-in |

Temporary order windows do not share the everyday browser login. Closing, refreshing, revoking access, or leaving a connection idle for 15 minutes can require a new login. During initial routing, recognized private input is cleared and excluded from chat history, model prompts, public searches, and the activity log. Actual lookup requires user action in the relevant panel.

## Permissions and recovery

### Calling Dify from the workspace

Running the published app inside Dify and invoking it from the workspace require separate validation. The connector accepts an explicit standalone command such as `Dify 只读查询 <公开商品关键词>`, meaning a read-only query with a public product keyword. Windows DPAPI protects local configuration under the current user.

The connector sends only the current public topic to Chatflow. It reads the final reply from the single-turn `answer` field and presents the source, estimate, and remaining checks. The workspace hides returned links, omits chat history from the request, and excludes the reply from later model context. Timeouts and malformed responses do not trigger automatic retries.

One authorized live request returned four price leads and three promotion leads in about 2.8 seconds. Dify showed one successful run. The administration page's usage time lagged, so I checked the run record without repeating the request.

A follow-up review identified a risk that old access material had been retained. After pausing the local configuration and restarting the workspace, the connector showed as unconfigured and an enable request returned 409. **Pausing the local connector does not revoke upstream access.** Check the upstream state and address the old grant before configuring new access. The later permission rules were tested with simulated configuration and isolated browsers, without reusing the old access.

### Which permissions expire

| Capability | Requirements | Effect of revocation or restart |
| --- | --- | --- |
| Public product search | The browser preference permits it and the request explicitly opts in | Local-only mode preserves chat and calculation while revoking this browser's Dify permission |
| Read-only Dify | Valid protected local configuration, public query permission, a separate 15-minute browser grant, and a standalone command | Stops waiting and discards late results. Re-enabling public search does not renew the grant. Requests already sent cannot be recalled |
| Simulated drafts | A 15-minute browser grant. Drafts are retrieved by conversation. A separate 60-second review window starts when confirmation is prepared | Authorize again to retrieve drafts. Old confirmations expire. Pending records remain |
| Simulated background tasks | A 15-minute grant for the current conversation. Scheduled starts must fall within the grant | Closing the page can leave the queue running. After expiry, revocation, or restart, authorize again and manually resume eligible tasks |
| Activity log | Separate 15-minute viewing permission for this browser | Revocation or expiry clears the view and blocks queries and exports. A service restart preserves records and clears viewing permission |

Tabs in the same browser profile share some grants. Another browser or the desktop client needs its own authorization. Order windows have a separate idle timeout. Clearing site data or deleting the original conversation can remove the route back to simulated records.

### Preventing duplicate confirmations

Enable simulated drafts in Settings → Tools and permissions. The first implementation ran in memory. Later versions used a dedicated SQLite ledger for revisions and a separate ownership database. Use fictional identifiers and integer fen. The furthest state available in the main UI is **pending simulated reconciliation, no order placed**.

1. **Calculate.** Two items at ¥12 each plus ¥3 shipping and ¥1 packaging, less a verified ¥2 discount, total ¥26. Calculating alone saves nothing. Missing fees, excess cost, or unavailable stock stop the process.
2. **Save.** Changing shipping to ¥4 raises the total to ¥27. Bind the save to the request, contents, and resulting revision. If the reply is lost, an identical retry can retrieve only that save's still-valid result. Restoring a deleted draft recalculates it and increments the revision.
3. **Confirm.** Bind confirmation to the user, bot, channel, conversation, action, request, and quote revision. A change in specifications, delivery, or fee breakdown requires another review even if the total stays the same. Only one concurrent confirmation succeeds.
4. **Reconcile.** In isolation, terminate the process after confirmation and before the receipt arrives. Restart and authorize again to retrieve only pending records in scope. Commit a terminal result once, only when request, revision, scope, and amount match. Missing or mismatched receipts stay pending without resubmission. The main service has no receipt injection endpoint.

### Task center and activity log

Typing `打开任务中心` opens the task panel. Grant the current conversation 15 minutes of access, then click Add to queue to create a task. A separate `tasks.sqlite3` database stores state and checkpoints. Tasks support queueing, scheduling, pausing, resuming, and cancellation.

Only a fixed fictional quote runs through fee validation, offline calculation, and preview. It does not contact a model or a shopping site or save a card automatically. If step two stops before its database commit, step one remains complete and step two stays pending after restart. Resume and cancel cannot overwrite that uncertainty. Manual resolution remains unavailable.

In Settings → Activity log, allow viewing for 15 minutes to filter by category and status. The workspace records actual tool execution, committed task steps, and simulated draft actions. Pending simulated reconciliation counts as partial completion. Records are scoped by browser. The database keeps up to 10,000 events in total, with 30 per page.

CSV exports contain six columns covering UTC time, category, step, status, duration in milliseconds, and error category. Message bodies, raw exceptions, credentials, private order lookups, and transaction-blocking prompts stay out of the log. Ordinary chat remains usable if the log component fails.

## Troubleshooting

### Environment, models, and services

| Symptom | Diagnosis and fix | Verification |
| --- | --- | --- |
| Docker status failed, then the Linux engine pipe disappeared | Distinguish a restricted shell from a stopped Docker Desktop instance. Check from an authorized local environment, start the engine normally, and verify the `desktop-linux` context | Existing containers recovered under their original settings. Comparing images and files showed that the interrupted deployment still ran the old version |
| Offline shopping image build failed | The dependency layer was absent from cache. Use the verified local image of the same version as the base, replace only the pricing and routing modules, and retain the prior image | Tests passed in an unprivileged, read-only container without networking. After switching only the shopping service, health and MCP loopback checks passed |
| Startup notes requested administrator setup despite a working Studio | The status file predated initialization. Check the live setup endpoint and page | The endpoint showed `finished` and the page returned 200. No reinitialization was needed |
| Binding failed with `WinError 10013` despite no listener | Windows TCP exclusions included 8765 and 8767. Inspect with `netsh interface ipv4 show excludedportrange protocol=tcp`. Test on a temporary loopback port without changing system policy | Port 8767 recovered and passed checks after the exclusion cleared. The plugin on 8765 still needs a separate settings check |
| Launcher exited before the first window opened | Windows loopback preflight timed out before refusing the connection. Separate service and window startup. On connect timeout, attempt a real bind and still verify an occupied port's home page identity | Cold start and repeated activation passed with one desktop window |
| AstrBot and the shared environment expected different MCP versions | AstrBot pinned MCP 1.x while another component expected 2.x. Prepend a separate MCP 1.26.0 path only for the bot process and restore the search path afterward | Verified the launcher and prior dashboard availability. No clean-install comparison was run |
| QQ went offline and WeChat login expired | The original runtime could not reach channel endpoints. Check TLS from the normal network and restart only the relevant AstrBot process, preserving pairing. WeChat requires a fresh user login | One paired QQ instance recovered. Two-bot tests used simulated networking. WeChat remained signed out |

### Tools, pages, and data

| Symptom | Diagnosis and fix | Verification |
| --- | --- | --- |
| Offline mockup lost icons and timed out | External icons and fonts were dependencies of the preview. Replace them with local graphics and block external requests | Light and dark themes, keyboard, and touch passed in the mockup. Its order buttons only demonstrated interaction |
| Correcting one store dropped the other, or a combined request only previewed a card | Separate new quotes from corrections and preserve clarification context. Narrow diagnostic choices and clarify short prompts while rejecting incomplete plans | Twelve local model planning checks passed. A correction recalculated once. Saving the card still required a click |
| Matching titles hid category conflicts and coupon prices looked too low | Inspect details and reject category, specification, and edition conflicts. Distinguish publication dates from eligibility periods. An empty 200 response leaves shipping unknown | Public checks excluded mismatches. Unverified shipping produced conditional comparisons. Unverified coupons were not deducted |
| Read-only replies lost their source and could not become cards | The adapter kept only the body, and the UI and backend disagreed about eligible replies. Keep approved source, estimate, and caveat fields and preview only the adjacent reply | Simulated responses and isolated browser checks passed without sending the read-only text to the model |
| A missing public-access flag could allow a query | The old API defaulted to allow. Require explicit permission and a separate grant. Reject local-only, nested, multiline, or mixed commands | Disabled, unconfigured, unauthorized, and expired cases were denied in isolation. Two browser profiles kept separate grants |
| The first Enter key after refresh did nothing | The input became editable before its handler was attached. Keep it read-only until ready and load bot controls when settings open | Isolated tests covered Enter, input methods, cards, history, and retries after failed saves. Content survived refresh |
| New scripts returned 404 and basic controls could fail | The old process read updated files with an outdated asset list. Let chat work without optional components and update the backend and assets together | Chat worked without optional components. All 12 main workspace resources returned 200 with caching disabled and matched disk contents |
| Updated web assets still produced 503 for informal order questions | The running backend had old routing logic. Verify on a temporary instance, then reload only the idle workspace backend | The same fictional prompt returned 200 with temporary guidance and no automatic lookup |
| Unsaved shipping edits could confirm an old price and drafts disappeared after reopening | Editing did not invalidate confirmation. Browser ownership lasted only for the session. Invalidate on edit and store ownership separately from short-lived grants | After restarting both browser and service, reauthorization recovered the draft. The neighboring conversation was empty |
| Retrying a lost save response produced a stale error or a newer version | Store the resulting revision with the request. Check contents, revision, and editability on retry | Dropping the initial create and edit replies yielded revisions 1 and 2 on retry. Restore produced revision 3 at ¥27 |
| Corrupt progress blocked unrelated tasks | Validate step structure and amounts before committing checkpoints. Isolate the affected task as pending | Temporary database and process-interruption checks passed. No rehearsal jobs were written to the daily task database |

### Order panels, audit, and release

| Symptom | Diagnosis and fix | Verification |
| --- | --- | --- |
| Taobao lookup gave a generic error or mistook product text for status | Separate input, search, waiting, and status recognition. Use only the order search field. Wait for stable results and reject neighboring cards, hidden fields, partial numbers, or conflicting states. Add a current-page-only option | Fictional pages covered retries and manual checks. The user confirmed one live match. The original failed path could not be reconstructed from that feedback |
| Instant Commerce closed the window when moving to details | Page changes, timeouts, and site changes all ended the session. Pause on navigation or unknown sites, keep the window open, and avoid running scripts there. On `tb.ele.me`, require an explicit single-page check with detail markers and one complete number | Fictional pages covered wrong numbers, conflicting states, reloads, navigation, and revocation. Live verification of the fix is pending |
| ISBNs were treated as order numbers, breaking price follow-ups | Allow matching ISBNs only in the relevant public comparison context. Recognize fixed informational notices and continue checking the rest of the sentence for private data or transaction requests | Frontend and backend passed 136 fictional prompts and 19 histories. The main endpoint also handled 99 fictional requests as expected |
| Release checks claimed both versions failed to start | A PowerShell variable collided with read-only `$HOME`, and retry logic hid the exception. After rollback, rename the variable, preserve the error type, and test the probe against the old version | The old home page returned 200. After switching again, tasks, assets, and original chat all passed |
| The first audit revocation test failed | Clearing a short-lived grant omitted a browser protection attribute used when setting it. Apply consistent attributes | All 22 audit checks passed in both regular and offline runs. Cross-tab revocation was also verified |
| A missing-component browser test stalled | The content security policy blocked a string-based wait. Wait for an editable chat input without weakening the policy | Five isolated Edge scenarios passed, including missing components, restart, and expiry |
| Local connections made it hard to determine whether release was safe | Pause the switch. Inspect both endpoints, owners, and ports. Reproduce the Windows Python event loop's internal connection with an empty loop | Excluded only the verified internal connection, checked for idle state again, and reloaded without changing the Ollama process |
| Offline tests reported file or network isolation errors during initialization | Imports tried to read configuration and the preview needed assets. Substitute in-memory configuration, temporary directories, and fictional pages before importing. Fix duplicated test client arguments | Network and subprocess restrictions stayed enabled. The full offline run recorded zero blocked attempts. Loopback and restart tests ran separately |

## Test results

These are historical results as of December 31. Both runs cover the same 22 test modules. Do not add the totals. The 288 pricing permutations described earlier were an independent check.

| Run | Total | Passed | Skipped | Failures / errors | Reason for skips |
| --- | ---: | ---: | ---: | ---: | --- |
| Regular regression with temporary directories and simulated browser control | 288 | 287 | 1 | 0 / 0 | Windows symlink permission unavailable |
| Offline `tests/run_offline.py` | 288 | 276 | 12 | 0 / 0 | The same symlink case and 11 cases requiring the external pricing module |

**Main workspace.** A new browser profile on 8767 could not read the activity log until authorized. The grant lasted 900 seconds, and another browser stayed unauthorized. With no records, the UI disabled downloads and the export endpoint returned only six column headings. Manual revocation made both query and export return 403. A second grant expired after a full 15-minute wait, cleared the view, and produced 403 from both endpoints again.

**Isolated environment.** Filtering, pagination, and full CSV exports used fictional events. Simulated draft tests killed a process after confirmation but before receipt, and again after writing a receipt but before committing the transaction. Four processes sharing one temporary database verified recovery, reauthorization, and protection of final results. Background tasks had separate cross-process tests. These tests ran real programs and browsers with fictional business data.

### Test entry points

Run from the original project root with dependencies installed. The first group uses no browser or external service. The focused tests are included in the full run.

```powershell
$python = '.\astrbot-venv\Scripts\python.exe'
& $python -I -B -X utf8 .\tests\run_offline.py
& $python -I -B -X utf8 .\tests\run_offline.py test_workspace_audit test_task_center test_checkout_ledger
```

The second group launches temporary processes or Edge to exercise windows, loopback traffic, and interruptions outside the offline runner. These tests use isolated profiles and require no shopping account.

```powershell
$python = '.\astrbot-venv\Scripts\python.exe'
& .\tests\smoke_checkout_restart.ps1
& $python -I -B -X utf8 .\tests\smoke_task_restart.py
& $python -B -X utf8 .\tests\smoke_chat_workspace.py
& $python -B -X utf8 .\tests\smoke_workspace_audit.py
```

For targeted checks, see `smoke_checkout_enhance.py`, `smoke_task_workspace.py`, `smoke_bot_workspace.py`, `smoke_taobao.py`, `smoke_flash.py`, and `desktop_smoke.ps1` under `tests`. Live login, current page structure, and actual permissions need separate checks.

## Deployment and rollback

The project progressed from a read-only inventory and separate preview to existing integrations, permission checks, task recovery, and continuous regression tests. Each release targeted only the affected service.

1. **Back up.** List modified and new files, preserve relative paths, and compare file digests. Keep code, image versions, and recoverable data separate. Check database compatibility first.
2. **Rehearse.** Use a temporary port, temporary databases, and an independent browser. Test denial and malformed input before normal flows, assets, restart, and rollback.
3. **Switch.** Check the listener, launch arguments, active requests, and task writes. Reload only the idle target with its original arguments. Restarting the workspace clears temporary grants. Preserve other Dify services when changing the shopping MCP.
4. **Verify.** Check the home page identity, `/api/status`, static responses and contents, initial permissions, and a non-sensitive example. Confirm other services are unaffected. Halt the rollout on unexpected results.
5. **Roll back.** Use the module-specific recovery path below, then repeat the same checks. Reverting software cannot recall an external request.

| Module | Recovery method and limitations |
| --- | --- |
| Workspace and desktop | Restore the listed originals and archive added files separately. Preserve cards, browser data, and databases. If an older version cannot read a new task type, keep the original conversation and open another. Use the browser if the desktop fails. The Tk client has been removed |
| Shopping MCP and Dify | Restore the verified earlier image and matching pricing files. Repeat the pricing cases. Use retained version 1 as the workflow reference and check the active version. The old draft snapshot is not an importable DSL file |
| Simulation ledger and queue | Stop scheduling and review pending work. Preserve the ownership, ledger, and task databases. The old program refuses a ledger upgraded from v1 to v2. A rollback requires a matching pre-upgrade backup. Otherwise, disable that component and preserve the newer data |
| Bots and permissions | Keep pairing and configuration by instance. Older plugins do not enforce new restrictions, so recheck after rollback. Local connector shutdown, upstream revocation, and browser sign-out have separate effects |

## Status of the twelve planned capabilities

| No. | Capability | Status at the end of the recorded period |
| --- | --- | --- |
| 01 | Overview | Settings show service and model checks. Reachability, permission, and execution must be assessed separately |
| 02 | Workspace | Browser and desktop verified. The old 8766 preview lacks a complete retest of Escape reopening a panel and malformed empty state |
| 03 | AI chat | Local replies, follow-ups, cards, and restricted multi-step planning verified. Cross-channel continuity unverified |
| 04 | Agents | The model can select restricted tools. Independent agent executors and role-based authorization remain unverified |
| 05 | MCP, tools, and skills | Five registered read-only Dify tools and a separate workspace catalog. Bundled skills have not all been connected |
| 06 | Workflows | Dify version 2 passed live tests. The workspace connector succeeded once and is now paused. Check upstream authorization before restoring it |
| 07 | Task center | Main UI deployed. Queueing, scheduling, and recovery cover fictional quotes only. No general business job execution |
| 08 | Bots | Settings UI deployed. The upgraded plugin still needs a live settings check. A second real QQ bot and WeChat sign-in remain pending |
| 09 | Shopping and orders | Public comparisons and one read-only Taobao check verified. Enhanced drafts were tested in isolation without a complete write test in the daily instance. Instant Commerce retest paused. Meituan personal lookup unavailable. Real transactions disabled |
| 10 | Files, memory, and knowledge | The original assistant keeps its own memory. The workspace has no unified personal file or knowledge connection. Scope, citations, and revocation still need validation |
| 11 | Activity log | Deployed. Grants and expiry passed with an empty log in the daily instance. Nonempty exports, pagination, and degraded operation passed in isolation |
| 12 | Settings | Themes, public query switches, and separate grants are available. Unified authorization across users, channels, bots, and actions remains incomplete |

Priorities are to check that the bot plugin reads the new settings, resolve upstream access for the paused connector, and broaden tests across browsers, zoom levels, screen readers, cold and warm startup, and long-running memory use. Live channel and Instant Commerce checks require the account holder. Real transaction writes remain disabled pending buyer permissions, a verified sandbox, pre-checkout quotes, and reliable receipts.

---

**Before publishing source code** review fixed paths, dependency versions, third-party licenses, and commit history. Keep runtime configuration, browser profiles, personal memory, databases, backups, logs, order screenshots, and credentials out of the repository.
