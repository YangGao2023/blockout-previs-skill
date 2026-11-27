[English](README.md) | [简体中文](README.zh-CN.md)

# blockout-previs

A free skill for Claude Code and Codex. Use before generating an AI video shot that has two or more people, real movement, or must connect to neighbouring shots (where things sit, who stands where). Build a grey-box 3D previs in Blender, render a small reference clip, and attach it to the video model. Skip it for one person talking, close-ups and empty shots.

It is plain text. There are no scripts to run and nothing is sent anywhere.

## Example output

To be added with the video for this skill.

## Video

Coming soon.

## Install

Claude Code:

```
git clone https://github.com/YangGao2023/blockout-previs-skill
cp -r blockout-previs-skill/blockout-previs ~/.claude/skills/
```

Codex: copy the same folder into `~/.codex/skills/`. On Windows, copy it into the `.claude\skills` or `.codex\skills` folder in your user directory. Start a new agent session, then ask for the task in plain words.

## More skills

This skill is one of a full set for making videos with AI: script, shot prompts, acting, editing, covers, publishing and review. See [ai-video-skills](https://github.com/YangGao2023/ai-video-skills).

## Run this skill from your phone: YAAH

YAAH is an iPhone app that lets you direct the Claude Code and Codex agents already running on your own Mac or Windows PC, by voice or by typing. When an agent needs permission, the request appears on your phone and you tap Allow or Deny. You can follow what it is doing step by step while you are away from your desk, as long as your computer is on and online.

- App Store: https://apps.apple.com/us/app/yaah-ai-agents/id6780028804
- Website: https://yaah.ai

<p>
<img src="assets/yaah-01-home.jpg" alt="YAAH home screen" width="220">
<img src="assets/yaah-02-assistant-chat.jpg" alt="Chatting with an assistant" width="220">
<img src="assets/yaah-04-agent-task.jpg" alt="An agent working on a task" width="220">
</p>

## License

MIT, see [LICENSE](LICENSE). You may modify and use this skill commercially. The names are not licensed; see [TRADEMARK.md](TRADEMARK.md).
