### Stand · 人带领智能体

Super Agent 之后，Agent 的下一站是**组织智能**：多人多机的虚拟工作空间——人带领智能体干活。

我在做的 Stand 就是这个：装在自己机器上的工作台，一个常驻 Bot 专职守一个项目，好友和群聊打通人与人，多设备之间工作现场接着走。不是 AI 替代人，方向盘留在人手里。

**三条腿**

- **人与 BOT** — 一个常驻 Bot 专职守一个项目，独立人设与模型配置；临时会话只聊方案，一句 `@` 交接给它执行
- **人与人** — 好友与群聊。会话是人和人的，Bot 在门后：帮你翻记录、起草回复，替你发消息前先出「允许发送」确认
- **多设备** — 设备花名册与跨端接管，换台机器工作现场不断

**仓库**

| | |
|---|---|
| [stand](https://github.com/MashiroKai/stand) | 主仓：自托管 AI 智能体工作台（Scala 3 · MIT） |
| [document-production](https://github.com/MashiroKai/document-production) | 长文文档生产流水线 |
| [visual-report](https://github.com/MashiroKai/visual-report) | 图表与汇报产出 |
| [browser-use](https://github.com/MashiroKai/browser-use) | 真实浏览器会话 |
| [computer-use](https://github.com/MashiroKai/computer-use) | 本机应用与桌面操作 |
| [web-search-toolkit](https://github.com/MashiroKai/web-search-toolkit) | 联网检索与抓取 |

装起来三步：`stand` 仓的 README 有一键安装脚本，跟着走，打开就是工作台。数据都在你自己机器上。

[mystand.space](https://mystand.space) · [Releases](https://github.com/MashiroKai/stand/releases) · MIT

---

### Stand — humans lead, agents work

Beyond the super agent comes **organizational intelligence**: a shared workspace across people and machines, where humans lead and agents do the work.

Stand is self-hosted. A resident bot keeps one project — its own persona, model profile and continuous memory. Friends and group chat carry the human-to-human side. Every device is an entry, so the work follows you instead of starting over.

- **Humans & bots** — one resident bot per project; a temp session to think, one `@` to hand off
- **Humans** — friends and group chat. The conversation is between people; the agent sits behind the door — it reads and drafts, and asks with an allow-send card before it speaks for you
- **Devices** — a device roster with cross-device takeover; the working state keeps going

Main repo: [MashiroKai/stand](https://github.com/MashiroKai/stand) · [mystand.space](https://mystand.space) · MIT
