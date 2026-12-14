# MD Notes

[English](README.md) · [下载技能包](dist/md-notes.zip) · [查看完整规则](skills/md-notes/SKILL.md)

把课堂 PDF、截图或随手记整理成可编辑的 Markdown。保留你的原话、例子和配图。**每个知识点最多补一句简短解释，能看懂就不补。**

## 试一下

可以直接发一份 PDF，附上一句要求。

> 把第 3–5 页做成 md 笔记。截图放在对应步骤下面，保留英文控件名。

也可以只发文字。

> 10 月 8 号 Drum Programming。hat 先 1/16 铺满，再删几下留点空。我觉得第二个 loop 比较好听。

整理进课堂笔记后会是这样。

```markdown
## oct 8：Drum Programming

### Hi-hat

1. 先用 **1/16** 铺满 hi-hat。
2. 再删掉几下，给节奏留点空。

我觉得第二个 loop 比较好听。
```

后续补图时，把已有笔记放在当前项目里或随消息附上，告诉 AI「这张也加进 10 月 8 号的 Hi-hat 小节」。

## 免安装使用

打开 [SKILL.md](skills/md-notes/SKILL.md)，从 **# MD Notes** 开始复制正文，粘贴到 AI 对话里，然后发材料。可以直接用中文提要求。新对话中可能需要重新粘贴。

## 长期使用

打开 [md-notes.zip](dist/md-notes.zip)，在 GitHub 点击 **Download raw file** 下载技能包。右上方的 **Code → Download ZIP** 会下载整个仓库。

| 客户端 | 使用方法 |
| --- | --- |
| 已开放技能上传的 ChatGPT | 进入 **Plugins → Skills → Add → Upload from your computer**，选择技能包并按提示操作。[官方说明](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) |
| Codex | 解压后，把 `md-notes` 文件夹放进项目或用户主目录的 `.agents/skills/`。确认路径以 `.agents/skills/md-notes/SKILL.md` 结尾，然后输入 `$md-notes` 调用。[官方说明](https://developers.openai.com/codex/skills/) |

## 需要什么环境

只需一个能读取你所发材料的 AI 客户端。技能包内只有整理规则和显示配置，无需另装 Python、Node.js、Git 或其他依赖，也无需为这个技能单独申请 API Key。

- 处理扫描件和截图需要客户端支持读图。遇到无法读取的页面，可以单独发清晰截图或粘贴文字。
- 导出文件和保存配图取决于客户端能力。纯文字对话会返回可复制的 Markdown。移动笔记时记得一起移动配图文件夹。
- 材料由你选择的 AI 服务处理。请勿把私人笔记上传到公开仓库或问题反馈区。

## 仓库内容

[技能源码](skills/md-notes/) 和 [分发包](dist/md-notes.zip) 内容一致。修改规则后，在 `skills/` 目录里压缩整个 `md-notes` 文件夹，替换 `dist/` 下的同名 ZIP 即可。
