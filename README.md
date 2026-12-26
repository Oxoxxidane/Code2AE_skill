# Code2AE Skill

[English](#english) · [中文](#中文) · [Examples · 示例](#examples-示例)

## English

Code2AE is an AI agent skill for creating scenes, visual effects, motion graphics, and animations directly in Adobe After Effects (AE) from natural language prompts. It combines native AE capabilities with ArbiFX, an external rendering engine integrated into AE, enabling agents to render virtually any visual, including highly complex 2D and 3D scenes, with high-performance, real-time interaction with AE cameras and other layers.

It also enables agents to control and automate AE through MCP and CLI. Code2AE supports faithfully rebuilding HTML, Remotion, Hyperframe, and other code-based animation projects as editable AE projects, with verification inside After Effects.

### Installation

Download or clone this repository, then name the folder `code2ae`:

```sh
git clone https://github.com/Oxoxxidane/Code2AE_skill.git code2ae
```

Place that complete folder in your agent's user skill directory, such as `~/.codex/skills/code2ae/` for Codex or `~/.claude/skills/code2ae/` for Claude Code.

### Requirements and usage

Complete these steps before using the skill:

1. Visit [www.arbifx.com](https://www.arbifx.com), download the ArbiFX plugin, and follow its installation instructions to install it in After Effects.
2. Register an account at [www.arbifx.com](https://www.arbifx.com) and sign in.
3. Open your account dashboard on the website and create an API Key.
4. In AE, open the **Start** window for your ArbiFX effect instance, then click the **API** button in the upper-right corner.
5. Enter the **API Key** you just created, verify it, and save the configuration.

**Use this skill only after the API Key has been successfully verified and the configuration has been saved.**

Before using this skill in your agent, open AE and apply the **ArbiFX/AFX** effect to any layer at least once.

Describe a scene you want to create in AE, or attach a source project and ask your agent to rebuild it.

> Use code2ae to rebuild this Remotion project as an editable After Effects project, faithfully reproduce its visuals and motion, and verify the result in AE.

## 中文

Code2AE 是一个让 AI Agent 能够通过自然语言描述，直接在 Adobe After Effects（AE）中创作场景、视觉特效、动态图形和动画的 Skill。它将 AE 原生能力与集成于 AE 的外部渲染引擎 ArbiFX 相结合，使 Agent 能够在 AE 中渲染几乎任意画面，包括高度复杂的二维和三维场景，并与 AE 摄像机及其他图层进行高速、实时的交互。

它还支持 Agent 通过 MCP 和 CLI 控制和自动化操作 AE。Code2AE 支持将 HTML、Remotion、Hyperframe 及其他代码动画工程忠实地重建为可编辑的 AE 工程，并在真实的 After Effects 环境中进行验证。

### 安装

下载或克隆本仓库后，将文件夹命名为 `code2ae`：

```sh
git clone https://github.com/Oxoxxidane/Code2AE_skill.git code2ae
```

把整个文件夹放入所用 Agent 的用户技能目录，例如：

| Agent | 用户技能目录 |
|---|---|
| Codex | `~/.codex/skills/code2ae/` |
| Claude Code | `~/.claude/skills/code2ae/` |

### 使用前提与开始方式

请先完成以下设置：

1. 前往 [www.arbifx.com](https://www.arbifx.com) 下载 ArbiFX 插件，并按安装说明安装到 After Effects。
2. 在 [www.arbifx.com](https://www.arbifx.com) 注册并登录账号。
3. 进入网站的用户后台，创建一个 API Key。
4. 打开 AE 中 ArbiFX 插件实例的 **Start** 窗口，点击窗口右上角的 **API** 按钮。
5. 填入刚创建的 **API Key**，进行验证并保存配置。

**确认 API Key 验证成功且配置已保存后，才可以使用本 Skill。**

在 Agent 中使用本 Skill 前，请先打开 AE，并在任意图层上应用一次 **ArbiFX/AFX** 效果。

你可以直接描述想在 AE 中创作的场景，也可以附上源工程，请 Agent 将它重建为可编辑的 AE 工程。

> 使用 code2ae，将这个 Remotion 工程重建为可编辑的 AE 工程，忠实还原画面和动画，并完成实际 AE 检查。

## Examples 示例

<p align="center">
  <a href="https://www.arbifx.com/effects/08b31d85-fb81-4233-b920-2188a78017b7"><img src="assets/examples/winter-night.webp" width="32%" alt="A lone figure on a snowy road beneath golden streetlights · 雪夜 · 独自回家"></a>
  <a href="https://www.arbifx.com/effects/1014fa81-8503-497c-a6ff-ac30b4052bf5"><img src="assets/examples/three-in-the-wind.webp" width="32%" alt="Three lambs running through tall grass at sunset · 幻想世界 · 三羊逐风"></a>
  <a href="https://www.arbifx.com/effects/cf8c5dab-d144-49d7-85e6-d2cfce87695b"><img src="assets/examples/window-light.webp" width="32%" alt="Sunlight streaming through an open window onto a desk · 窗边的照片 · 逆光"></a>
</p>

1. **[Winter Night · 雪夜 · 独自回家](https://www.arbifx.com/effects/08b31d85-fb81-4233-b920-2188a78017b7)**<br>
   Move the AE camera slowly along a snowy road at night. Fade out each streetlight as the walker passes.<br>
   让 AE 摄像机在雪夜沿公路缓缓推进。行人每经过一盏路灯，那盏灯就渐渐熄灭。

2. **[Three in the Wind · 幻想世界 · 三羊逐风](https://www.arbifx.com/effects/1014fa81-8503-497c-a6ff-ac30b4052bf5)**<br>
   In AE, track three lambs at grass level as they bound through a windswept meadow at sunset.<br>
   在 AE 里让镜头贴近草地，跟拍三只小羊在夕阳下跃过随风起伏的草浪。

3. **[Window Light · 窗边的照片 · 逆光](https://www.arbifx.com/effects/cf8c5dab-d144-49d7-85e6-d2cfce87695b)**<br>
   In AE, cast sunlight through a window onto a photo on a desk. Show drifting dust only in the sunbeams.<br>
   在 AE 里让斜阳穿过窗户，落在桌上的照片上。细小的浮尘只在光束里显现。

*Sample prompts inspired by the [ArbiFX gallery](https://www.arbifx.com/gallery). Click a thumbnail to view the original effect.*<br>
*以上提示词以 [ArbiFX 效果广场](https://www.arbifx.com/gallery) 的作品为灵感。点击缩略图可查看原作。*
