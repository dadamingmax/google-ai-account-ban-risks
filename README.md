![Google AI 封号风波，聊聊 Gemini 和 Antigravity 的使用风险](https://picx.zhimg.com/70/v2-4c3771f74cef9a6fb61bc3230a964e07_1440w.image?source=172ae18b&biz_tag=Post)

# Google AI 封号风波，聊聊 Gemini 和 Antigravity 的使用风险

这几天，Google AI 的封号问题在开发者圈引起了不少讨论。

起因是 11 月 28 日，开发者 Noah（@itsnoahd）在 X 上发了一张自己的 Google 账号被停用的截图。

![img](https://pica.zhimg.com/80/v2-e7b6bca718db22c398246a8cd6395452_720w.webp)

Google 给出的理由是，该账号可能与其他账号共同违反了 Google 的政策，或者存在由计算机程序、机器人创建或操作的情况。

因为 Noah 此前使用过 Antigravity，不少开发者开始担心，使用 Google AI 编程会不会影响自己的主账号。

毕竟很多人的 Google 账号用了十几年，里面除了 Gemini 的会员订阅，还有 Gmail 邮件、Google Drive 文件、照片，以及各种第三方网站的登录授权。

不过，这件事很快就有了后续。

11 月 29 日，Noah 的 Google 账号恢复了正常。

![img](https://picx.zhimg.com/80/v2-c068126d2fbf9ca26b50e829ed67e5d5_720w.webp)

根据后续披露的信息，这次封号与账号长期不活跃、领取赠送试用触发的欺诈检测有关，并非直接由使用 Antigravity 导致。

![img](https://pic4.zhimg.com/80/v2-056c6d9ddb543d08f09ea82067cd2825_720w.webp)

虽然这次属于账号风控问题，但在 Google 官方开发者论坛和 GitHub 上，确实有不少用户反馈过 Antigravity 和 Gemini CLI 被封禁的情况。

其中比较常见的，就是通过 OpenClaw 等第三方工具调用 Google AI 的会员额度。

## 一、为什么用 OpenClaw 会被 Google 封号？

这里需要先了解 Google AI 会员和 Gemini API 的区别。

我们平时开通 Google AI Pro 或 Ultra，获得的是 Gemini、Antigravity 等产品的订阅权益。

>Gemini Pro/Ultra 升级订阅：[https://fe.clawdo.com/](https://fe.clawdo.com/)

Gemini API 则有独立的计费体系，开发者可以通过 API Key，在第三方软件或者自己开发的应用中调用模型。

但由于 Ultra 提供的编程额度比较多，社区里出现了不少第三方 OAuth 接入方案。

简单来说，就是通过 Google 账号登录 OpenClaw、OpenCode 等工具，直接使用 Antigravity 的会员额度，省去单独购买 API 的费用。

Google 对这种接入方式有明确的限制。

![img](https://picx.zhimg.com/80/v2-e0233710ae1aa071cdce17cdb9061cb5_720w.webp)

在 Antigravity 附加服务条款第 6 条中，Google 对第三方工具使用 Antigravity 授权凭证的行为作出了限制。

今年 2 月，就有 Google AI Ultra 用户在官方开发者论坛反馈，自己通过 OpenClaw 接入 OAuth 后，账号的 Antigravity 使用权限遭到了封禁。

![img](https://picx.zhimg.com/80/v2-9aa6915683231922b853ab415c34aa05_720w.webp)

官方论坛原帖

OpenClaw 的 GitHub 仓库里也有类似的反馈，一些用户遇到了 Gemini 服务因违反服务条款而被停用的提示。

除了第三方 OAuth 接入，还有几种操作需要注意：

- 使用多个 Pro、Ultra 账号组成额度池，自动切换账号。
- 将个人会员额度转换成 API，提供给其他用户使用。
- 修改官方客户端或伪造请求，绕过产品的使用限制。
- 通过 API 中转服务共享或转售个人订阅额度。

如果只是正常使用 OpenClaw，并通过官方 Gemini API Key 接入模型，则属于另一种使用方式。

## 二、Google 在 12 月 1 日修改了服务条款

这次事件之后，Google 更新了 Antigravity 的服务条款和官方 FAQ。

![img](https://picx.zhimg.com/80/v2-36bb0f8d4499e9468d387bc754d9b11d_720w.webp)

我比较关注其中的两个变化。

第一个变化是，Google 放宽了第三方编程工具调用 Antigravity 的限制。

之前社区里有不少争议，比如第三方 Agent 能不能直接调用 Antigravity CLI 的无头模式，能不能通过 ACP 协议接入，又或者能不能将 Antigravity 作为一个子 Agent 使用。

按照 12 月 1 日更新后的政策，**只要使用未经修改的官方运行环境，并遵守相关使用限制，这些操作都得到了支持。**

对于喜欢折腾多 Agent 工作流的开发者来说，这次更新还是挺有意义的。

第二个变化，也是我认为更重要的一点：**Google 明确了 Antigravity 的违规处罚范围。**

违反 Antigravity 使用条款，可能导致 Antigravity 的使用权限被暂停，但相关处罚不会影响其他 Google 账号服务。

也就是说，单纯违反 Antigravity 的服务条款，不应导致你的 Gmail、Google Drive 等服务被连带停用。

当然，如果 Google 账号本身还存在其他违反通用服务条款的行为，Google 仍然可以对账号进行独立处罚。

我把目前的使用规则整理成了一张表，大家可以对照一下自己的配置。



| 使用方式                                  | 是否允许 |
| ----------------------------------------- | -------- |
| Antigravity 官方客户端                    | 允许     |
| Antigravity 官方 CLI                      | 允许     |
| 通过官方 ACP 协议接入                     | 允许     |
| 使用 agy -p 无头模式                      | 允许     |
| 将官方 Antigravity 作为子 Agent           | 允许     |
| 使用 MCP、Skills、Hooks、Plugins          | 允许     |
| 第三方工具通过 Gemini API Key 接入        | 允许     |
| 第三方工具直接复用 Antigravity OAuth 凭证 | 禁止     |
| 将会员额度转换为模型 API 中转服务         | 禁止     |
| 多账号额度池及自动切号                    | 禁止     |
| 共享、转售个人订阅额度                    | 禁止     |
| 修改或绕过官方运行环境                    | 禁止     |

官方服务条款：[https://antigravity.google/terms](https://antigravity.google/terms)

官方 FAQ：[https://antigravity.google/docs/faq](https://antigravity.google/docs/faq)

## 三、其实 Pro 和 Ultra 会员本身就有 API 赠金

之前写 Google AI 会员权益介绍的时候，我就提到过这个功能。

![img](https://pic4.zhimg.com/80/v2-dd54fc187b3cd3ee0d73fd21d8fea687_720w.webp)

很多人开通 Google AI Pro 或 Ultra 之后，只用了 Gemini 和 Antigravity，却没有领取每个月的 API 赠金。

目前不同档位的会员，对应的月度赠金如下：



| 会员类型            | 每月赠金 | 12 个月合计 |
| ------------------- | -------- | ----------- |
| Google AI Pro       | $10      | $120        |
| Google AI Ultra 5x  | $40      | $480        |
| Google AI Ultra 20x | $100     | $1,200      |

如果你只是想在 OpenClaw、OpenCode 或自己开发的应用中使用 Gemini，可以先看看这部分额度是否够用。

打开 Google AI Studio：`https://aistudio.google.com/`

登录已经开通会员的 Google 账号，领取符合条件的赠金，创建 API Key，然后将它配置到自己使用的第三方工具中即可。

这部分赠金和 Antigravity 的会员使用额度是独立计算的，也不会消耗你在 Antigravity 中的订阅额度。

不过需要注意，赠金用完后继续调用付费 API，可能会产生额外费用。建议提前配置预算提醒，留意实际用量。

## 四、普通 Gemini 用户需要担心封号吗？

最近 Gemini 的编程能力受到了不少关注，开通 Google AI Pro 和 Ultra、开始使用 Antigravity 的用户也越来越多。

如果你平时只是使用 Gemini 网页版、手机 App，或者通过 Antigravity 官方客户端写代码，暂时没有必要因为这些封号案例而停止使用。

如果你正在使用第三方 Agent，可以花几分钟检查一下自己的配置：

- 有没有通过第三方 OAuth 代理调用会员额度？
- 有没有配置多个账号自动轮询？
- 有没有把个人订阅额度作为 API 提供给其他人？
- 有没有修改过官方客户端的运行环境？

另外，如果你的主 Google 账号绑定了大量重要数据，也建议定期通过 Google Takeout 备份邮件和文件，并检查账号恢复方式。

Google Takeout：`https://takeout.google.com/`

Google 账号授权管理：`https://myaccount.google.com/connections`

**参考资料：**

- [Google Antigravity 服务条款](https://antigravity.google/terms)
- [Google Antigravity 官方 FAQ](https://antigravity.google/docs/faq)
- [Google AI Developers Forum](https://discuss.ai.google.dev/)
- [Google AI 会员权益](https://one.google.com/about/google-ai-plans/)
- [Google Developer Program 权益说明](https://developers.google.com/profile/help/benefits)
