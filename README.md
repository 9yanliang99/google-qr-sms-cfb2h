# google-qr-sms-cfb2h

把 Google 桌面端强制跨设备扫码验证（`/challenge/iap/qrcode`）降级回「输入手机号接收 6 位短信验证码」的 Chrome 扩展。

**2026-12 修复版（v2.3.2）。** 2026-12-06 在 Windows 11 + Chrome 158 + 真实 Google 账号上实测通过，可完成验证并登录 Antigravity / Cloud Shell。

> 本仓库是 [havenicec/google-qr-sms-helper](https://github.com/havenicec/google-qr-sms-helper) 的衍生版本，基于 [Dgkncn/google-qr-sms-auto-helper](https://github.com/Dgkncn/google-qr-sms-auto-helper) v2.1.0。核心降级逻辑来自原作者；本仓库只做 2026-12 Google 改版后的兼容修复。

## 为什么需要这个版本

2026 年 11 月底开始，Google 改了验证页：

- `tl` 令牌从旧的 `ds:0` / `ADG-` 挪到了 `WIZ_global_data.cfb2h`
- `g.co/verify/<code>` 短链在页面上下文被 CORS 拦截
- `/devicephoneverification/consent` 变成 SPA 外壳，不再内嵌 UUID

结果就是旧版本（v1.1.0 / 2.1.0）会报：

```
未能从二维码页面提取出 SNlM0e / Qzxixc / TL 参数
```

本版把这三处都补上了。

## 本版改动

| 改动 | 说明 |
|---|---|
| `cfb2h` 提取 | TL 优先从 `WIZ_global_data.cfb2h` 取，旧 `ds:0` / `ADG-` 保留兜底 |
| 同源短链展开 | 用 `accounts.google.com/shorturl?ns=1&sc=<code>` 代替 `g.co` fetch，绕开 CORS |
| 不消耗二维码 | v2.3.2 起不再在后台 fetch `g.co/verify`，避免一次性二维码被 Service Worker 消耗或绑到错误会话 |
| 跳过 consent | consent 拿不到 UUID 时不再报错，跳过 `YDtwf`，靠 `MypxBd + idv_xdevice=1` 跳选择页 |
| 繁体 UI 适配 | 补 `驗證` / `啟用 Cloud Shell` / `簡訊` 匹配 |
| 稳定性 | 所有网络步骤加硬超时（8–15 秒）；后台每步回报进度；90 秒看门狗；在 `accounts.google.com` 点扩展图标不再导航走；找不到 SMS 时不盲选第一个选项 |

## 安装

> 下面截图来自 Windows 11 + Chrome 158。Edge 把 `chrome://` 换成 `edge://`，按钮文字可能略有差异。

Chrome 137+ 已经禁止 `--load-extension` 命令行加载，只能在扩展管理页手动加载。

### 1. 下载并解压

下载 [Releases](../../releases) 里的 `google-qr-sms-cfb2h-v2.3.2.zip`，解压到一个固定目录（例如 `D:\qr-sms-v23`）。也可以直接 clone 本仓库。

### 2. 打开扩展管理页

地址栏输入 `chrome://extensions` 回车。

### 3. 开启开发者模式

打开页面右上角的「开发者模式」开关。

![开启开发者模式](docs/01-developer-mode.png)

### 4. 加载扩展文件夹

点左上角「加载未打包的扩展程序」（部分版本显示为「加载已解压的扩展程序」），选择**直接包含 `manifest.json` 的那一层文件夹**。

![选择文件夹](docs/02-select-folder.png)

判断标准：选中的文件夹里应该直接能看到：

```
manifest.json
background.js
content.js
ua_spoof.js
```

不要选上一级目录，不要选 zip 文件，也不要选某个单独文件。

### 5. 确认加载成功

扩展卡片出现「Google 验证降级短信助手 v2.3.2 (cfb2h fix)」，开关为开启状态，就装好了。

如果提示「清单文件缺失或无法读取」，说明文件夹选错了，回到第 4 步，选到 `manifest.json` 所在的那一层。

## 使用

1. 在同一个 Chrome 配置里打开 `https://console.cloud.google.com/?cloudshell=true`
2. 激活 Cloud Shell，等 **Verify / 驗證** 弹出并点击
3. 到二维码页后，右下角会出现面板；正常会自动降级，没动就点「重试一键降级」
4. 跳到验证方式选择页后，选 **簡訊/文字訊息 (SMS)**，填手机号
5. 输入收到的 `G-xxxxxx`

成功后回 Antigravity / Gemini CLI 重新登录。

## 注意

- **一个二维码只能试一次。** 失败就回 Cloud Shell 重新生成，不要拿旧码反复点。
- 同一小时最多试 1–2 次，多了会触发「设备验证次数过多」。
- 验证成功后，同一账号 + 同一浏览器配置 + 同一出口 IP，通常不会再弹；换节点/设备/无痕仍可能重新触发。
- 这只是改变验证方式，不能绕过账号级风控，也不处理 Antigravity 的地区/资格限制。
- 验证完成后建议关闭或移除扩展：它在启用期间会持续伪装 `accounts.google.com` 的 UA。
- 仅供个人账号使用。违反 Google 服务条款、批量注册、账号被封等风险自负。

## 常见问题

### 卡在「正在识别并注入...」

v2.2 及更早版本没有全局超时，如果短链展开或 RPC 被网络卡住，面板会一直停在这句话。

v2.3.2 的表现应该变成：

- 面板会依次显示「正在展开短链...」「正在读取验证页...」「正在发送 MypxBd...」等进度
- 任何一步超过 8–15 秒会跳过或失败
- 最多 90 秒会报「后台无响应」，并提示重新生成二维码

如果 v2.3.2 仍然卡住，按顺序检查：

1. 扩展卡片版本是不是 v2.3.2
2. 二维码是不是刚生成的（旧码一次性失效后会一直等）
3. 当前节点能不能正常打开 `accounts.google.com`，代理是否稳定
4. 打开扩展的 Service Worker 控制台，看有没有一直 pending 的 `batchexecute` 请求

### 一直重复在二维码页

先检查二维码是不是已经过期。过期的短链会跳到 `accounts.google.com/shorturl/error`，扩展即使能拿到令牌，跳转后也会被 Google 弹回二维码页，看起来就是一直重复。

处理：

1. 回 Cloud Shell 重新触发 Verify，拿一张新二维码
2. 二维码出现后尽快点降级，不要放着等
3. 如果你是从 Antigravity 客户端直接弹的二维码页进来的，换 Cloud Shell 入口，`continue` 参数更干净

v2.3.2 起做了两件事：

- 不再在 Service Worker 里 `fetch g.co/verify`，因为二维码是一次性的，后台 fetch 可能把它消耗掉或绑到错误会话；现在直接用同源 `accounts.google.com/shorturl?ns=1&sc=<code>` 在页面上下文取。
- 短链落到 `/shorturl/error` 会直接提示「二维码已过期或已使用」，不会再假装成功然后弹回去。

### 报「未能提取 SNlM0e / Qzxixc / TL」

说明你装的不是 v2.2+，或者拿的是旧 Release。旧版本不认识 `cfb2h`，必须换成本仓库的 v2.3.2。

### 填完手机号又跳回二维码

通常是 UA 或 `continue` 参数回环。先确认入口是 Cloud Shell 的 Verify，不是 Antigravity 客户端直接弹的二维码页；仍不行就重新生成二维码再试，不要连续重试。

## 血统与致谢

- 原始项目：[havenicec/google-qr-sms-helper](https://github.com/havenicec/google-qr-sms-helper)（MIT）
- 自动化底座：[Dgkncn/google-qr-sms-auto-helper](https://github.com/Dgkncn/google-qr-sms-auto-helper)（MIT）
- 2026-12 参数变化的实测线索：[hys550663898/google-qr-sms-web issue #2](https://github.com/hys550663898/google-qr-sms-web/issues/2)

核心 RPC、`[3,null,4]` 回退、UA 伪装、二维码识别与自动流程均来自上述项目；本仓库的改动仅为 12 月改版适配与兼容性修补。

## 免责声明

- 本项目仅供个人学习、研究与技术交流。它只改变 Google 验证方式的选择，不破解账号、不窃取密码或短信验证码。
- 作者仅在**本人的 Google 账号**、Windows 11 + Chrome 158 上做过完整实验；没有在其他账号、地区、浏览器版本或设备上验证过，不保证任何人任何时候都能用。
- 使用本扩展可能违反 Google 服务条款，可能导致账号被限制、封禁、触发「设备验证次数过多」，或造成其他损失。
- **由此产生的一切后果由使用者自行承担，作者不承担任何责任。** 请勿在重要账号、主号或生产环境使用；请勿用于批量注册、商业用途或其他滥用场景。
- 本项目按 MIT 协议「按原样」提供，不提供任何明示或暗示的担保。

## License

MIT，见 [LICENSE](LICENSE)。保留原作者的版权声明。
