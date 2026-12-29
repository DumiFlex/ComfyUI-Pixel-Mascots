<img src=".github/images/banner.png" width="100%" alt="Rollo, Gus and Bruno, each on a node of their own. The nodes are joined by wires, at night">

# Pixel Mascots for ComfyUI

Eight small mascots that live on the canvas of [ComfyUI](https://github.com/Comfy-Org/ComfyUI): on your nodes and round the edges. They watch your workflows run, and in between they wander about, bring you things, eat, grow, play together and have secrets to find. There are no nodes to add and nothing to wire up.

<!-- soon -->
> **The first version is on its way.** Until it is out there is nothing to install here.
<!-- /soon -->

<p><img src="https://raw.githubusercontent.com/DumiFlex/pixel-mascots/daed2f70c7226589550817f9990a132d1181c693/docs/guides/images/comfyui.gif" width="800" alt="ComfyUI while a workflow runs: Rollo walks to the node that is at work and changes colour there, and Bruno makes room for the progress window. When the picture is there, everybody celebrates on the nodes"></p>

## Install

You need ComfyUI 0.49 or newer. It works with the classic nodes, with Nodes 2.0 and in app mode.

**By name.** In ComfyUI's **Manager**, search for **Pixel Mascots** and click **Install**. Or in a terminal:

```bash
comfy node install pixel-mascots
```

**With the Git link.** In the Manager choose to install from a Git address and paste `https://github.com/DumiFlex/ComfyUI-Pixel-Mascots`. Or in a terminal, in the folder of ComfyUI:

```bash
git clone https://github.com/DumiFlex/ComfyUI-Pixel-Mascots custom_nodes/pixel-mascots
```

Take one of the two, not both. Then restart ComfyUI and reload the page. A window asks who moves in.

## What they do

- The first of them walks to the node that is at work, and everybody is happy when the picture is there.
- Click them, stroke them, pick them up and put them down on another node. When you move a node, whoever stands on it goes along.
- The button **Mascots** in the sidebar opens their panel: snacks, tricks, outfits, what they found, and where they may go.
- They let everything through while you drag, and in app mode they stand beside your finished pictures.
- They speak the language ComfyUI is set to: English, Chinese, Japanese, Spanish, French, Russian or Portuguese.
- Nothing in a workflow changes, and nothing is sent anywhere. In ComfyUI's settings, **Show mascots** switches them off, and then nothing of them runs.

The [guide](https://github.com/DumiFlex/pixel-mascots/blob/main/docs/guides/comfyui.md) has the rest.

## Where else they live

<p>
<a href="https://github.com/DumiFlex/pixel-mascots/blob/main/docs/guides/deepseek-harness.md" title="DeepSeek Harness"><img src="https://raw.githubusercontent.com/DumiFlex/pixel-mascots/main/docs/icons/deepseek.svg" height="30" alt="DeepSeek Harness"></a>&nbsp;&nbsp;&nbsp;
<a href="https://github.com/DumiFlex/pixel-mascots/blob/main/docs/guides/claude.md" title="Claude"><img src="https://raw.githubusercontent.com/DumiFlex/pixel-mascots/main/docs/icons/claude.svg" height="30" alt="Claude"></a>&nbsp;&nbsp;&nbsp;
<a href="https://github.com/DumiFlex/pixel-mascots/blob/main/docs/guides/chatgpt.md" title="ChatGPT"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DumiFlex/pixel-mascots/main/docs/icons/openai-dark.svg"><img src="https://raw.githubusercontent.com/DumiFlex/pixel-mascots/main/docs/icons/openai-light.svg" height="30" alt="ChatGPT"></picture></a>&nbsp;&nbsp;&nbsp;
<a href="https://github.com/DumiFlex/pixel-mascots/blob/main/docs/guides/opencode.md" title="OpenCode"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DumiFlex/pixel-mascots/main/docs/icons/opencode-dark.svg"><img src="https://raw.githubusercontent.com/DumiFlex/pixel-mascots/main/docs/icons/opencode-light.svg" height="30" alt="OpenCode"></picture></a>&nbsp;&nbsp;&nbsp;
<a href="https://github.com/DumiFlex/pixel-mascots/blob/main/docs/guides/pi.md" title="Pi"><img src="https://raw.githubusercontent.com/DumiFlex/pixel-mascots/main/docs/icons/pi.svg" height="30" alt="Pi"></a>&nbsp;&nbsp;&nbsp;
<a href="https://github.com/DumiFlex/pixel-mascots/blob/main/docs/guides/windows.md" title="Windows"><img src="https://raw.githubusercontent.com/DumiFlex/pixel-mascots/main/docs/icons/windows.svg" height="30" alt="Windows"></a>&nbsp;&nbsp;&nbsp;
<a href="https://github.com/DumiFlex/pixel-mascots/blob/main/docs/guides/linux.md" title="Linux"><img src="https://raw.githubusercontent.com/DumiFlex/pixel-mascots/main/docs/icons/linux.svg" height="30" alt="Linux"></a>
</p>

You can also see all of them [on the website](https://mascots.dumiflex.dev/).

## Code, questions and bugs

This repository holds only the finished extension, so an install stays small. Each release fills it from [pixel-mascots](https://github.com/DumiFlex/pixel-mascots), where the code is. Please send [questions and bugs](https://github.com/DumiFlex/pixel-mascots/issues) there too.

## License

[MIT](LICENSE), code and drawings. The mascots are fan-made and not affiliated with Comfy Org. Based on what, and what the license covers, is in [NOTICE.md](NOTICE.md).
