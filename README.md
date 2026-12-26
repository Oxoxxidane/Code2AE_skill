# Code2AE Skill

[English](#english) · [Examples · 示例](#examples-示例) · [中文](#中文)

## English

Code2AE is an AI agent skill for creating scenes, visual effects, motion graphics, and animations directly in Adobe After Effects (AE) from natural language prompts. It combines native AE capabilities with ArbiFX, an external rendering engine integrated into AE, enabling agents to render virtually any visual, including highly complex 2D and 3D scenes, with high-performance, real-time interaction with AE cameras and other layers.

It also enables agents to control and automate AE through MCP and CLI. Code2AE supports faithfully rebuilding HTML, Remotion, Hyperframe, and other code-based animation projects as editable AE projects, with verification inside After Effects.

> Creating ArbiFX effects directly with Code2AE is **completely free** and uses **zero ArbiFX credits**.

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

### Examples 示例

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <a href="https://www.arbifx.com/effects/08b31d85-fb81-4233-b920-2188a78017b7">
        <img src="assets/examples/winter-night.webp" width="100%" alt="A lone figure walking down a snowy road under warm streetlights"><br>
        <strong>Winter Night</strong>
      </a>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://www.arbifx.com/effects/1014fa81-8503-497c-a6ff-ac30b4052bf5">
        <img src="assets/examples/three-in-the-wind.webp" width="100%" alt="Three lambs running through tall grass at sunset"><br>
        <strong>Three in the Wind</strong>
      </a>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://www.arbifx.com/effects/artifact_v2_job_16ba3b5ea3754385b901a034a073f7ab">
        <img src="assets/examples/optical-confluence.webp" width="100%" alt="Liquid crystal curves with layered reflections and silver highlights"><br>
        <strong>Optical Confluence</strong>
      </a>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://www.arbifx.com/gallery">Explore more effects · 前往效果广场查看更多效果</a>
</p>

## 中文

Code2AE 是一个让 AI Agent 能够通过自然语言描述，直接在 Adobe After Effects（AE）中创作场景、视觉特效、动态图形和动画的 Skill。它将 AE 原生能力与集成于 AE 的外部渲染引擎 ArbiFX 相结合，使 Agent 能够在 AE 中渲染几乎任意画面，包括高度复杂的二维和三维场景，并与 AE 摄像机及其他图层进行高速、实时的交互。

它还支持 Agent 通过 MCP 和 CLI 控制和自动化操作 AE。Code2AE 支持将 HTML、Remotion、Hyperframe 及其他代码动画工程忠实地重建为可编辑的 AE 工程，并在真实的 After Effects 环境中进行验证。

> 使用 Code2AE 直接创建 ArbiFX 效果，**完全免费，不消耗任何 ArbiFX 额度**。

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
