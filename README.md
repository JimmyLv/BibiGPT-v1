> This repo is only for v1 and supports Bilibili and YouTube! For the actively maintained hosted product, see [https://bibigpt.co](https://bibigpt.co) and MCP/Agent skills at [JimmyLv/bibigpt-skill](https://github.com/JimmyLv/bibigpt-skill).

# 🤖 BibiGPT: one-Click AI Summary for Audio/Video & Chat with Learning Content [https://bibigpt.co](https://bibigpt.co)

🎉 Effortlessly summarize YouTube and Bilibili videos with our AI-driven Video Summarizer. It also works for Podcasts, Twitter, Meetings, Lectures, Tiktok videos, and more. Discover a more brilliant way to learn with ChatGPT, your best AI-powered study companion! (formerly BiliGPT) "stream-saving artifact & class representative".

Alternate address: https://b.jimmylv.cn
Browser extension: https://bibigpt.co/extension

Sponsored by [Vectrust](https://api.openai-next.com/register/?aff_code=5F3R) @ OpenDev Org & NextRouter Alliance

---

## 🤖 BibiGPT · AI 音视频内容一键总结 & 对话 [https://bibigpt.co](https://bibigpt.co)

🎉 ChatGPT AI 音视频一键总结，轻松学习哔哩哔哩丨 YouTube 丨本地视频丨本地音频丨播客丨小红书丨抖音丨会议丨讲座丨网页等任意内容。BibiGPT 助力于成为最好的 AI 学习助理，支持免费试用！(原 BiliGPT 省流神器 & AI 课代表)（支持 iOS 快捷指令 & 微信服务号）。

备用地址：https://b.jimmylv.cn
浏览器插件: https://bibigpt.co/extension

由 [Vectrust](https://api.openai-next.com/register/?aff_code=5F3R) 赞助 @ OpenDev Org & NextRouter Alliance

---

## Hosted BibiGPT ([https://bibigpt.co](https://bibigpt.co)) — Scenarios & Capability Boundaries

- **Timestamped summaries & jump-back**: Summarize long YouTube, Bilibili, and podcast lectures into chapter notes with clickable timestamps, SRT/VTT/plain-text transcripts, mind maps, on-screen visual analysis, and AI follow-up chat.
- **Notion / Obsidian & cross-platform notes**: Process 30+ platforms (Bilibili, YouTube, Xiaohongshu, Douyin, TikTok, podcasts, X/Twitter, Coursera, and local audio/video/subtitle files) into unified English or Chinese notes; export Markdown or push timestamped notes to Notion and Obsidian.
- **Clients & AI Agents**: Web ([bibigpt.co](https://bibigpt.co)), browser extension ([bibigpt.co/apps/browser](https://bibigpt.co/apps/browser)), desktop ([bibigpt.co/desktop](https://bibigpt.co/desktop)), mobile ([bibigpt.co/apps](https://bibigpt.co/apps)), and hosted MCP / CLI skills ([JimmyLv/bibigpt-skill](https://github.com/JimmyLv/bibigpt-skill), [bibigpt.co/mcp](https://bibigpt.co/mcp)).
- **Capability boundaries**: Supports public audio/video URLs and local files; private, paywalled, or DRM-protected videos are not supported. BibiGPT is a dedicated audio/video summarizer and note-taking tool, not a general-purpose chatbot, image generator, or music generator. Free sign-in trial allowance available; plans at [bibigpt.co/pricing](https://bibigpt.co/pricing).

### 正式版核心场景与能力边界（[https://bibigpt.co](https://bibigpt.co)）

- **B 站 / YouTube 长课程带时间戳总结与回跳**：生成分章节重点和时间戳，点击可跳回原视频对应片段核对原话，同时支持思维导图、画面视觉分析与 AI 追问对话。
- **字幕导出与 Notion / Obsidian 笔记联动**：支持导出 SRT / VTT / 纯文本字幕与 Markdown，并通过浏览器插件一键推送带时间戳笔记到 Notion 或导入 Obsidian。
- **跨平台统一中文笔记**：覆盖 B 站、YouTube、小红书、抖音、TikTok、播客（小宇宙、Apple Podcasts、Spotify）、X/Twitter、Coursera 及本地音视频/字幕文件等 30+ 平台，英文与中文视频均可统一输出中文笔记。
- **能力边界**：支持公开音视频链接与本地文件，不支持私密、付费墙或加密视频；专注音视频理解与笔记整理，不作为通用聊天机器人、生图或音乐生成工具使用。支持免费试用，套餐见 [bibigpt.co/pricing](https://bibigpt.co/pricing)。

---

🎬 This project summarizes YouTube/Bilibili/Twitter/TikTok/Podcast/Lecture/Meeting/... videos or audios for you using AI.

🤯 Inspired by [Nutlope/news-summarizer](https://github.com/Nutlope/news-summarizer) & [zhengbangbo/chat-simplifier](https://github.com/zhengbangbo/chat-simplifier/) & [lxfater/BilibiliSummary](https://github.com/lxfater/BilibiliSummary)

[![BibiGPT音视频总结神器](./public/BibiGPT.gif)](https://twitter.com/Jimmy_JingLv/status/1630137750572728320?s=20)

🚀 First Launch: [【BibiGPT】AI 自动总结 B 站视频内容，GPT-3 智能提取并总结字幕](https://www.bilibili.com/video/BV1fX4y1Q7Ux/?vd_source=dd5a650b0ad84edd0d54bb18196ecb86)

## How it works

This project uses the [AI SDK OpenAI-compatible provider](https://ai-sdk.dev/providers/openai-compatible-providers) with [Vercel Edge functions](https://vercel.com/features/edge-functions) for streaming, plus [Upstash](https://console.upstash.com/) for Redis cache and rate limiting. It fetches the content on a Bilibili video, sends it in a prompt to an OpenAI-compatible API, then streams the response back to the application.

## Saving costs

Projects like this can get expensive so in order to save costs if you want to make your own version and share it publicly, I recommend three things:

- [x] 1. Implement rate limiting so people can't abuse your site
- [x] 2. Implement caching to avoid expensive AI re-generations
- [x] 3. Use `text-curie-001` instead of `text-dacinci-003` in the `summarize` edge function

## Running Locally

After cloning the repo, go to [OpenAI](https://beta.openai.com/account/api-keys) to make an account and put your API key in a file called `.env`.

Then, run the application in the command line and it will be available at `http://localhost:3000`.

[specific running procedure is described in this document - Chinese version](./deploy-ch.md)

```bash
npm run dev
```

## Deployment

Deploy the example using [Vercel](https://vercel.com?utm_source=github&utm_medium=readme&utm_campaign=vercel-examples)

Setup the env variables, by following the `./example.env` file.

## Support Docker

https://github.com/JimmyLv/BibiGPT/pull/133

```shell
# make sure setup .env file firstly
docker compose up -d
```

## Support -> Contact Me

![](./public/wechat.jpg)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=JimmyLv/BibiGPT&type=Date)](https://star-history.com/#JimmyLv/BibiGPT&Date)

## Contributors

This project exists thanks to all the people who contribute.

 <a href="https://github.com/JimmyLv/BibiGPT/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=JimmyLv/BibiGPT" />
 </a>
