# 微信公众号媒体下载器 WeChat Media Downloader

一个面向中文微信公众号场景的 OpenClaw Skill，用于下载公众号文章中的视频、音频和音乐卡片。

## 它解决什么问题

很多公众号文章里的视频、音频明明可以在浏览器里正常播放，但直接脚本抓取时常会被微信拦截，返回：

- 环境异常
- 去验证

这个 skill 不走“死磕反爬”的路线，而是采用更稳定的实战流程：

1. 先尝试普通抓取
2. 若被微信验证页拦截，则切换到可见 Chrome
3. 由用户手动完成验证
4. 通过 Chrome 远程调试连接真实页面
5. 抓取视频直链与音频 mediaid
6. 自动下载、提取标题、重命名并整理输出

## 适用场景

- 一篇公众号文章里有 1 个或多个视频
- 同时还有多个音频/音乐卡片
- 需要完整保存到本地
- 需要按文章顺序整理成可读文件名
- 主要面向中文用户

## 特点

- 专门适配微信公众号媒体页面
- 支持视频 + 多段音频
- 能处理微信“环境异常 / 去验证”拦截
- 优先用户级安装，尽量不要求 sudo
- 支持中文标题提取与重命名
- 最终输出成干净目录，便于归档

## 目录结构

```text
wechat-media-downloader/
├── SKILL.md
├── _meta.json
├── LICENSE
├── README.md
├── scripts/
│   ├── capture_wechat_media.py
│   └── download_wechat_media.py
└── references/
    ├── reusable-workflow.md
    ├── publish-notes-zh.md
    └── github-readme-zh.md
```

## 安装方式

### 方式 1：作为本地 skill 使用

把这个技能目录放到 OpenClaw workspace 的 `skills/` 下，例如：

```bash
cp -r wechat-media-downloader /path/to/your/openclaw-workspace/skills/
```

或直接放到当前工作区的：

```bash
./skills/wechat-media-downloader
```

### 方式 2：从 ClawHub 安装

如果已经发布到 ClawHub，可使用：

```bash
openclaw skills install clawhub:wechat-media-downloader-weixin
```

> 实际命令可能依你的 OpenClaw 版本和安装方式略有差异；也可以使用 `clawhub` CLI。

## 依赖

建议用户级安装：

```bash
python3 -m pip install --user playwright yt-dlp
```

还需要本机有：
- `google-chrome`
- `python3`

## 使用示例

### 示例 1：下载被微信验证拦截的公众号文章媒体

用户请求：

> 这个微信公众号网页上有 1 个视频和 7 个音乐，我需要把它们都下载到本地。

执行流程：

1. 尝试普通抓取文章 URL
2. 如果页面返回“环境异常 / 去验证”，让用户启动 Chrome：

```bash
google-chrome --remote-debugging-port=9222 --user-data-dir=/tmp/openclaw-wechat-debug
```

3. 让用户在 Chrome 中：
   - 打开文章
   - 完成验证/登录
   - 确认视频和音频可播放

4. 运行抓取脚本：

```bash
python3 scripts/capture_wechat_media.py 'https://mp.weixin.qq.com/s?...' --out /tmp/wechat_media
```

5. 如果只抓到视频，没抓到音频：
   - 让用户把每个音频都点一次播放
   - 再运行一次抓取脚本

6. 运行下载脚本：

```bash
python3 scripts/download_wechat_media.py \
  --workdir /tmp/wechat_media \
  --final-dir ~/wechat_download \
  --article-title '绿度母心咒' \
  --video-url 'https://mpvideo.qpic.cn/...'
```

7. 最终得到：
   - 视频文件
   - 多个按标题重命名的音频文件

### 示例 2：仅抓 URL，不立即下载

如果想先拿到媒体地址：

```bash
python3 scripts/capture_wechat_media.py 'https://mp.weixin.qq.com/s?...' --out /tmp/wechat_media
cat /tmp/wechat_media/manual_captured_urls.json
```

### 示例 3：把输出整理到新目录

```bash
mkdir -p ~/wechat_download
python3 scripts/download_wechat_media.py \
  --workdir /tmp/wechat_media \
  --final-dir ~/wechat_download \
  --article-title '公众号文章标题' \
  --video-url 'https://mpvideo.qpic.cn/...'
```

## 关键说明

- 微信公众号抓取的关键不是“更强的爬虫”，而是“接管已通过验证的真实浏览器会话”。
- 纯 headless 路线经常失败。
- 音频 URL 常常只有点击播放后才出现。
- 如果直接连接 `http://127.0.0.1:9222` 返回 400，需要先读取 `/json/version` 中的 `webSocketDebuggerUrl`。

## 注意事项

- 请仅在你有权访问和保存这些媒体内容时使用本 skill。
- 某些文章结构可能不同，未来可继续增强兼容性。
- 某些视频直链更适合直接 HTTP 下载，而不是交给 `yt-dlp`。

## License

MIT
