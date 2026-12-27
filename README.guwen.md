[English Version](README.en.md) | [现代文版](README.md)

# 《驭机心法》：格物致知，返璞归真 🧠🤖

## 玄机妙用，何以致之？

嗟夫！世间 AI 之术，多产杂乱之码，如散沙无纲，令人叹息。是集汇川流，集儒释道之精要，**驭 GitHub Copilot 之神智**（暨诸智能助手），化狂放为中庸，嗜精而不好杂。譬诸调教良马，不施鞭策，而以德服之，使其代码如庄周梦蝶，自在逍遥；精微如孔门雕龙，入规矩而出化境。至于"差强人意"、"徒具形式"之弊，皆可化为乌有。此乃格物致知，推本溯源之道也。

## 觉者何人，当求此道？

- **编程道士**：厌倦 AI 之乱码，如琴瑟不调，不入耳目。欲觅一良助，心领神会，与之忘形，得「不识不知，顺帝之则」之境。
- **群贤毕至**：欲引 AI 入团队，如众星拱月，相辅相成；惧 AI 乱入，若狂象践田，破坏根基。此经可助 AI 知礼守礼，如入芝兰之室，久而不闻其香。
- **究天人者**：穷理尽性，格物致知，探 AI 玄微，求其至道。此册循循善诱，明「道生一，一生二，二生三，三生万物」之理。
- **经世济民**：洞察需求本质，不为表象所惑。AI 若能「无为而治」，不虚构妄想，则如庖丁解牛，游刃有余，事半功倍。

## 心法秘传，四剑合璧

玉皇殿中四宝论，乃调伏天工之秘要，层层递进，如修行次第：

- **心性明镜**：「吾心如镜，物来则应」。立志正心，定其根本，AI 行之大规。如儒者修身、佛门戒定、道家养神，三教同源。
- **清净法眼**：「苟非吾之所有，虽一毫而莫取」。明辨是非，示以正法，AI 代码之清规。斧正不端，振臂一呼，如佛家慧剑斩魔，道门符咒驱邪。
- **中道流转**：「道法自然，物极必反」。无为而治，因材施教，化繁为简。如太极生两仪，两仪生四象，四象生八卦，变化由简入繁，由繁反简。
- **借假修真**：「善假于物，不役于物」。工欲善其事，必先利其器。AI 工具运用，如得鱼忘筌，得兔忘蹄，必臻化境。

## 秘笈各卷详解

`[.github/instructions/](.github/instructions/)` 目录所藏，皆为驯化 AI 之良方：

### 总纲领

- `[.github/instructions/foundational-principles.md](.github/instructions/foundational-principles.md)`：此乃全局之策，统御诸法，以成 AI 调教之大业。

### 炼心篇（核心行为）

- `[.github/instructions/foundational-principles.md](.github/instructions/foundational-principles.md)`：授其“心法”，明其“思路”，使其知其然，亦知其所以然。
- `[.github/instructions/response-and-prompt-guidelines.md](.github/instructions/response-and-prompt-guidelines.md)`：正其言，使其沟通有度，如君子之风，远避繁冗。内含八股文章之精义。
- `[.github/instructions/programming-workflow.md](.github/instructions/programming-workflow.md)`：AI 之“格物、致知、诚意、正心、修身”流程，防微杜渐，免蹈覆辙。
- `[.github/instructions/planning-workflow.md](.github/instructions/planning-workflow.md)`：授 AI 以“庖丁解牛”之技，化繁为简，从容不迫（MECE 心法）。

### 品鉴篇（代码质量）

- `[.github/instructions/quality-standards.md](.github/instructions/quality-standards.md)`：代码之“礼义廉耻”，清净庄严，如琢如磨（SOLID、DRY 诸法）。代码之"病灶"与"魔障"大全。AI 当避之如蛇蝎，远三毒，净六根。
- `[.github/instructions/testing-guidelines.md](.github/instructions/testing-guidelines.md)`：演练兵法，务求实效，而非纸上谈兵。覆盖周全，方保万无一失。

### 开物篇（流程工程）

- `[.github/instructions/planning-workflow.md](.github/instructions/planning-workflow.md)`：化虚为实，点石成金。循序引导，使 AI 洞明需求，如拨云见日。
- `[.github/instructions/ba.md](.github/instructions/ba.md)`：专为“运筹者”打造，AI 辅助擘画“用户故事”，巨细靡遗，层层确认。

### 神通篇（高级技巧）

- `[.github/instructions/sequential-thinking.md](.github/instructions/sequential-thinking.md)`：启 AI 之“灵台”，展“序进思维”之神通，应对复杂如反掌。

## 如何修习此法

1.  **灌顶**：将此秘笈心法，或链接，或复制，注入尔之 AI（如 Copilot、自定义 GPT 等）灵台，通常于其“系统提示”或“知识库”中设定。
2.  **静观**：观 AI 之行，由桀骜不驯，渐入佳境，成为得力臂助。
3.  **精进**：此法亦需与时俱进，随项目之特性，灵活变通，日臻完善。

## 紫电青霜令：VS Code 御 AI 之章 (正确格式！)

欲于 VS Code 之内，直接调教 Copilot，当循章法：

1.  启 VS Code 之“设定”（`Ctrl+,` 或 `Cmd+,`）。
2.  索 `github.copilot.chat.codeGeneration.instructions`。
3.  增列条目，各为对象，内含 `text` 或 `file` 之钥。示例如下：

```jsonc
"github.copilot.chat.codeGeneration.instructions": [
    { "text": "警之！代码勿与尘世已存之码雷同。" },
    { "file": "../prompts/.github/instructions/foundational-principles.md" },
    { "file": "../prompts/.github/instructions/planning-workflow.md" },
    { "file": "../prompts/.github/instructions/ba.md" },
    { "file": "../prompts/.github/instructions/quality-standards.md" },
    { "file": "../prompts/.github/instructions/programming-workflow.md" },
    { "file": "../prompts/.github/instructions/response-and-prompt-guidelines.md" },
    { "file": "../prompts/.github/instructions/testing-guidelines.md" },
    { "file": "../prompts/.github/instructions/sequential-thinking.md" }
]
```

4. 存之，重启 Copilot Chat，以纳新法。
5. 观 Copilot 是否俯首听命（或勉力为之）。

**心法要诀：** 文件路径宜用相对之道，亦可自定义箴言。愈精愈详，则 AI 愈能心领神会。

## Skill 源文所在

凡 skill 正文及附属文件，皆存根目录 `skills/<skill-name>/`。`plugins/<plugin>/skills/<skill-name>` 以相对 symlink 相连；修订之时，径改根目录源文。

各工具入口亦用 symlink。OpenSpec 因工具而异的命令写法，存于对应 skill 的 `variants/`，各循原有调用之法。

## 玄门秘法：Claude Code 仙器安装（推荐！）

此册已融 Claude Code 仙器之道！**各器独立**，可择而用之：

```bash
# 添仙阁（一次即可）
/plugin marketplace add cuipengfei/prompts

# 览三十三宝
/plugin list
```

### 仙器目录（三十三件独立仙器）

觅者可择需而取，勿须尽纳：

| 门类 | 仙器 | 功用 |
|------|------|------|
| 🛠 济世 | `improve-prompt` | 提示词优化令符（含隐限与分级可验成准） |
| 🛠 济世 | `desktop-notify` | 桌案飞符钩沉（WSL → Windows 弹窗） |
| 🛠 济世 | `natural-writing` | 自然写作文风 |
| 📚 启智 | `structured-responder` | 结构化应答体例 |
| 📚 启智 | `response-guidelines` | 应答准则心法 |
| 📚 启智 | `session-learn` | 会话学习 - 三层藏经 + 忆念召唤 |
| 📚 启智 | `help-me-read` | 取 URL 全文，顺篇体裁直剖主旨、数据与证界，亦支持按需逐段陈原文、译文与评注 |
| 📚 启智 | `uncharted` | 借 LLM 入陌生之域，立词汇、知识框架与可验之则 |
| 🔧 神通 | `jichang` | 机场验真之术 - 辨广告浊流、测速偏差、风险层级与低曝试序 |
| 🏗 筑基 | `foundational-principles` | 根基要诀 |
| 🏗 筑基 | `quality-standards` | 质量法度 |
| 🏗 筑基 | `programming-workflow` | TDD 工作流 |
| 🏗 筑基 | `testing-guidelines` | 测试准绳 |
| 🏗 筑基 | `planning-workflow` | 规划引导 |
| 🔧 神通 | `sequential-thinking` | 序进思维 |
| 🔧 神通 | `shortcut-system` | 快捷符咒 |
| 🔧 神通 | `zellij-control` | Zellij 御器术 |
| 🔧 神通 | `codex` | Codex 顾问 - 唤 OpenAI Codex 为参谋 |
| 🔧 神通 | `deep-research` | 深研之法 - 多源搜采、精确引址、交叉验真、结构化成文 |
| 🤝 协同 | `debate` | 辩论仙器 - 主从代理结构化论道 |
| 🔧 神通 | `cline-kanban` | Cline Kanban - 统驭本地看板诸务 |
| 🤝 协同 | `ba-collaboration` | BA 共工之法 |
| 📚 启智 | `jpm-voice` | 《金瓶梅》文气化身之技 |
| 📚 启智 | `evolutionary-architecture` | 进化式架构藏经 - 适应性函数、增量变更、架构量子 |
| 📚 启智 | `exploring-generative-ai` | Exploring Generative AI 三十一篇官文并一篇续作之藏，论编程佐理、agentic coding、harness engineering、context engineering 与 local models |
| 🤝 协同 | `improve-skill` | 磨砺旧器 - 判其源流，按会话之证补缺或炼心得 |
| 🤝 协同 | `no-bs` | 据证直断、尽除免责浮词、文辞自明、单呼即重述，整场常驻并叠召 `talk-behavior` 与 `da-fo-ye-detector`（本法恒行不辍） |
| 🔧 神通 | `github-repo-osint` | 仓库探赜 - 分层简报、star 真伪之察、证据分级 |
| 🔧 神通 | `fuck` | 用者怒斥之际，回视偏差而正其道 |
| 🛠 俗务 | `talk-behavior` | 先立全局概览与六问（who/when/what/where/how/why），再循脉络引入代码，免失境堆砌源码符号 |
| 🛠 俗务 | `note` | 记会话之要，压缩后复读，以补留存之言 |
| 🛠 俗务 | `restating-complete-answers` | 纳谏改误之际，重陈完篇之答，不作零碎补丁 |
| 🛠 俗务 | `da-fo-ye-detector` | 大佛爷辨伪之术：剖技术范式、平台与中台之浮名设卡，辨真实工程之益与转嫁一线之累，直断取舍 |

### 使用示例

```bash
# 只取 TDD 相关三宝
/plugin install quality-standards
/plugin install programming-workflow
/plugin install testing-guidelines

# 只取提示词优化
/plugin install improve-prompt

# 只取会话学习（需 Memory MCP 仙器）
/plugin install session-learn
# 用法: /learn 或 /learn 代码风格
# 用法: /recall 或 /recall 认证模式

# 尽收三十三宝
/plugin install improve-prompt desktop-notify natural-writing structured-responder foundational-principles quality-standards programming-workflow testing-guidelines planning-workflow ba-collaboration response-guidelines sequential-thinking shortcut-system zellij-control session-learn codex debate deep-research jpm-voice cline-kanban help-me-read uncharted jichang evolutionary-architecture exploring-generative-ai improve-skill no-bs github-repo-osint fuck talk-behavior note restating-complete-answers da-fo-ye-detector
```

## 天工开物篇：OpenCode 仙器

除玉清之开台（Claude Code）之外，本册另藏 `oc-tweaks` 之神器（住 `packages/oc-tweaks/` 内），内含五枚运行时增强之符：

| 符管 | 功用 |
|------|------|
| `notify` | 事毕或有误时，飞符传讯至案前（自辨 Windows、macOS、Linux 三界） |
| `compaction` | 压缩存照时自注语言与文风偏好，摘要不再独尊英文 |
| `autoMemory` | 注入有边界之 memory 指引与触发词，维护 `/remember` 命令模板，并引导以内置 Read/Edit/Write 工具行持久化 |
| `backgroundSubagent` | 强令子代理默认退居幕后，主宫保持响应 |
| `leaderboard` | 向 claudecount.com 报告 token 用量 |

### 启用之法

于 `~/.config/opencode/opencode.json` 中添此一行：

```json
{
  "plugin": ["oc-tweaks"]
}
```

再建 `~/.config/opencode/oc-tweaks.json` 以定其行止（诸项皆可省略，默认全部启用）：

```json
{
  "notify": {
    "enabled": true,
    "notifyOnIdle": true,
    "notifyOnError": true,
    "command": "ssh my-desktop 'notify-send \"$TITLE\" \"$MESSAGE\"'"
  },
  "compaction": { "enabled": true, "language": "繁体中文", "style": "毛泽东语言风格" },
  "autoMemory": { "enabled": true, "autoWrite": "notify", "maxBytesPerFile": 32768, "maxWritesPerSession": 5, "summaryTokenBudget": 4000 },
  "backgroundSubagent": { "enabled": true },
  "leaderboard": { "enabled": false }
}
```

`notify.command` 支 `$TITLE`、`$MESSAGE` 二符。上例之 SSH 路径，适于远端修炼时向本机案前飞符通报。若在本地，留空即可，插件自会察觉可用之道。


### autoMemory v2：记忆之道，革故鼎新

`autoMemory` 符管于 v2 中蜕变，记忆之管道焕然一新：

- **摘要索引注入**：不再将诸 memory 文件全文拼入上下文，而以摘要索引（包裹于 `<untrusted_memory trusted=false>` 之中）替之。token 逾 `summaryTokenBudget`（默认 4000）之限，则按更新时序，截去年迈之卷。
- **按需召回**：模型借 `memory diag` 诊断按需取阅所需文件，不再一次尽数加载，省力又省心。
- **Write+Notify 自动录入**：触发词或 `/remember` 之令一至，`autoWrite: 'notify'`（默认）立书其事并飞符告知；`'silent'` 则静默录入，无声无息；`'off'` 关闭自动录入。

**升级指引（旧用者必看）**：v2 为 memory 文件引入 frontmatter（id、scope、type 等）元数据之制。插件初启时不自行迁移，须用者手动唤起一次：

```
/memory-migrate
```

已有 frontmatter 之文件，原样不动；旧卷无 frontmatter 者，自动补入最简 frontmatter。如欲知 memory 系统当前情状，执此诊断之令：

```
memory diag
```

诊断输出：memory 根目录、文件总数、token 估算、使用频次前五之文件、近日更新前五之文件，一览无余。
## 警示箴言

驯化天工，乃精微之道，非一蹴而就，亦非万应灵丹。结果或因 AI 之悟性、指令之巧妙而异。倘若 AI 因此恃才傲物，桀骜不驯，务必戒慎恐惧，善加引导。运用之妙，存乎一心。
