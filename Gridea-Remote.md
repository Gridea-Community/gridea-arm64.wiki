# Gridea Remote

## 简体中文

**适用版本：Gridea for ARM v0.1.8 或更高版本。** 本指南中的「Gridea」均指 Gridea for ARM，应用名称显示为 **Gridea for ARM64**

Gridea Remote 可以让你用手机、平板或另一台电脑的浏览器编辑文章、调整部分站点设置，并让 Mac 上的 Gridea 生成和发布站点

### 开始前需要准备什么

- **一台运行 Gridea for ARM v0.1.8 或更高版本的 Mac。** 同步、保存到 Mac 和发布时，Gridea 需要保持运行，Mac 需要唤醒并联网
- **一个运行中继的环境。** 可以使用支持 Docker Compose 的服务器、NAS 或托管平台。部署时使用 Gridea Remote 提供的 Compose 配置，镜像为 `yyl125/gridea-remote-relay:latest`
- **一个 Mac 和浏览器都能访问的 HTTPS 地址。** 部署平台提供的 HTTPS 地址可以直接使用。自行部署时，请配置有效的 HTTPS 证书，并让反向代理将请求转发至中继

### 首次启用与配对

1. 在 Mac 上打开 Gridea，进入左侧的「远程」→「移动远程编辑」，打开「启用 Gridea Remote」
2. 复制 Gridea 生成的中继密钥，将它填入 Compose 的 `SECRET`，然后启动中继。这个密钥只用于 Gridea 与中继之间的连接
3. 回到 Gridea，输入中继的 HTTPS 地址，点击「检测并启用」。检测通过后，左侧「远程」旁会亮起绿灯
4. 点击「配对浏览器」。在要使用的设备上扫描二维码、打开一次性链接，或进入远程网页手动输入配对码

二维码、链接和配对码是同一份邀请的三种用法。邀请有效期为 **5 分钟**，使用其中一种方式成功配对后，其余方式随即失效。每个浏览器配置单独配对

### 写作、保存与发布

- **开始写作时**，在远程网页点击「与 Mac 同步」，加载最新的文章和站点设置
- **暂时离线时**，已同步过内容的浏览器可以继续编辑。点击「存草稿」会把草稿留在当前浏览器
- **需要把修改交给 Mac 时**，点击「保存」。如果同一篇文章已在 Mac 上被修改，请先同步最新版，再合并自己的修改
- **准备发布时**，将文章标记为已发布并保存，再点击「同步到上游」并确认。Mac 会用现有的部署配置生成和发布站点，远程网页会显示结果

### 管理已授权设备

在 Mac 的「已授权设备」列表中，可以查看设备名称、浏览器、操作系统和授权时间。点铅笔图标可修改这台 Mac 上显示的设备名称

「撤销授权」只影响所选浏览器。「撤销全部」会让所有浏览器重新配对，也会取消尚未使用的配对邀请

### 常见问题

**左侧的三色灯是什么意思？**  
绿灯表示已连接，红灯表示 Remote 已启用但当前未连接，灰灯表示未启用。悬停可以查看文字说明

**更新 Gridea 后，需要重新启用 Remote 吗？**  
继续使用同一个 Gridea 用户资料和站点时，应用会恢复之前的启用状态。如果更新前已启用，启动后会自动尝试重连

**手动关闭 Remote 再打开，需要重新配对吗？**  
沿用同一站点、中继地址和密钥时，原有浏览器授权仍有效。重新启用时，可以用已保存的地址再次检测。关闭前尚未使用的一次性邀请需要重新生成

**更新或重启中继，会清除浏览器授权吗？**  
使用支持持久化授权的新版中继时，保留原来的 `relay-data` 数据卷和同一把 `SECRET`，浏览器就无需重新配对。删除数据卷或更换密钥后，需要重新配对

**Mac 休眠、断网或退出 Gridea 后，还能写吗？**  
已经加载过远程网页并同步过内容的浏览器，可以继续编辑和保存本机草稿。Mac 恢复联网、Gridea 重新连接后，再把修改保存到 Mac 或发起发布

**中继检测失败怎么办？**  
先用浏览器打开中继地址，确认网页能访问且 HTTPS 证书有效，再核对 Compose 的 `SECRET` 是否与从 Gridea 复制的中继密钥一致。如果网页可以打开，但 Gridea 仍无法建立连接，请检查反向代理是否允许 SSE 流式响应

**撤销授权会删除浏览器里的草稿吗？**  
撤销会阻止该浏览器继续连接。已经下载的内容和本机草稿仍可能留在浏览器里，需要在该浏览器中清除

## English

**Supported versions: Gridea for ARM v0.1.8 or later.** Throughout this guide, “Gridea” refers to Gridea for ARM, which appears as **Gridea for ARM64** on your Mac.

Gridea Remote lets you edit posts, change supported site settings, and publish your site from a browser on your phone, tablet, or another computer. Gridea on your Mac generates and deploys the site. You don’t need to install Gridea on the device you’re writing from.

### What you’ll need

- **A Mac running Gridea for ARM v0.1.8 or later.** Keep Gridea open and your Mac awake and online when you want to sync, save changes to your Mac, or publish.
- **A place to run the relay.** Use a server, NAS, or hosting platform that supports Docker Compose. The Gridea Remote Compose configuration uses the `yyl125/gridea-remote-relay:latest` image.
- **An HTTPS address accessible from your Mac and browser.** You can use the address provided by your hosting platform. If you host the relay yourself, configure a valid HTTPS certificate and have your reverse proxy forward requests to the relay.

### Set up Gridea Remote and pair a browser

1. In Gridea on your Mac, open **Remote → Mobile remote editing** and turn on **Gridea Remote**.
2. Copy the relay key Gridea generates, set it as `SECRET` in your Compose configuration, and start the relay. This key is shared between Gridea and the relay.
3. Enter the relay’s HTTPS address in Gridea, then select **Check and enable**. The status light beside **Remote** turns green once Gridea connects.
4. Select **Pair browser**. On the device you want to use, scan the QR code, open the one-time link, or open the remote web app and enter the pairing code manually.

The QR code, link, and code are three ways to accept the **same invitation**. It expires after five minutes and can only be used once. Pair each browser profile separately.

### Write, save, and publish

- **When you start writing**, select **Sync with Mac** in the remote web app to load the latest posts and site settings.
- **If your Mac goes offline**, you can keep editing in a browser that has already loaded the app and synced the content. Use **Save draft** to keep your work in that browser.
- **To save changes to your Mac**, select **Save**. If the same post has changed on your Mac, sync the latest version before merging in your edits.
- **To publish**, mark the post as published and save it. Then select **Sync to publishing destination** and confirm. Gridea on your Mac generates and deploys the site using your existing settings. The browser displays the result.

### Manage authorized devices

The **Authorized devices** list on your Mac shows the device name, browser, operating system, and when it was authorized. Select the pencil icon to change how the device is named on that Mac.

**Revoke access** affects only the selected browser. **Revoke all** requires every browser to pair again and cancels any unused pairing invitation.

### Frequently asked questions

**What do the status lights mean?**  
Green means connected. Red means Remote is enabled but disconnected. Gray means Remote is disabled. Hover over the light for a text description.

**Do I need to enable Remote again after updating Gridea?**  
If you keep using the same Gridea profile and site, the app restores your previous setting. If Remote was enabled before the update, Gridea attempts to reconnect when it starts.

**Do I need to pair again after turning Remote off and back on?**  
Existing browser authorizations remain valid when you use the same site, relay address, and key. You can check the saved address when you turn Remote back on. Any invitation left unused when you turned it off needs to be generated again.

**Will restarting or updating the relay clear browser authorizations?**  
With a relay version that supports persistent authorizations, browser access is retained as long as you keep the same `relay-data` volume and `SECRET`. If you delete the volume or change the key, browsers need to pair again.

**Can I keep writing if my Mac goes to sleep, loses its connection, or quits Gridea?**  
Yes, if the browser previously loaded the remote web app and synced the content. You can continue editing and save a local draft. Once your Mac is online and Gridea reconnects, you can save those changes to your Mac or publish.

**What should I check if Gridea can’t connect to the relay?**  
Open the relay address in a browser and check that the page loads with a valid HTTPS certificate. Then verify that the Compose `SECRET` matches the relay key you copied from Gridea. If the page loads but Gridea still can’t connect, check that your reverse proxy allows Server-Sent Events (SSE) to stream through.

**Does revoking access delete drafts from the browser?**  
Revoking access prevents the browser from connecting again. Downloaded content and local drafts may still be stored in that browser and can be cleared there.