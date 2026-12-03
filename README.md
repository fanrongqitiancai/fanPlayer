# fanPlayer

Windows 桌面播放器，内核是 [libmpv](https://github.com/mpv-player/mpv)。画面下面是一条胶片时间线：能看缩略图、缩放、拖动跳转，也能在同一支片子上做笔记、截图、标记多段并合并导出。

English follows the Chinese section.

## 能做什么

### 胶片时间线
![时间线](image/时间线.png)
视频下方是一条时间线。上面是时间尺，中间是胶片，格子里是这一段的画面，播放头是一根竖线。

- 在尺或胶片上按下并拖动，播放头跟着走。拖动过程中按关键帧跳转，松开后跳到精确时间。
- 滚轮在时间线上：以鼠标下的时间为中心缩放。视野最短约 2 秒，最长是整段。
- 底部滚动条只移动视野，不改变播放位置。
- 标记好的片段画在胶片上，两端可以拖。

### libmpv 播放

播放、暂停、跳转、倍速和音量都交给 libmpv。打开文件，或把视频路径传给程序即可播放。

- 空格：暂停 / 继续
- 左 / 右方向键：后退 / 前进 5 秒
- `1` `2` `3` `4`：1 到 4 倍速
- `K`：画面顺时针转 90 度
- 鼠标在画面上时，滚轮一格调节约 5 点音量

### 截图到视频同目录

按 `F` 截取当前画面，存成 PNG，和视频放在同一个文件夹。文件名带上当时的时间，冒号写成连字符，例如：

```text
D:\Videos\a.mp4
D:\Videos\a_00-12-34.567.png
```

同一时刻再截一次，会覆盖这一张。截的是视频画面。

### 笔记，并快速跳转
![时间线](image/笔记.png)
按 `D` 在当前时间记一条笔记，并暂停。笔记出现在右侧列表里，可以改文字。笔记按时间排序，跟视频走，写在旁边的 `视频全名.fanlabel`：

```text
D:\Videos\a.mp4.fanlabel
```

跳回去：

- 上 / 下方向键：上一条 / 下一条
- 双击列表中的一行：跳到那一条

到头或到尾时不再循环。列表有焦点时，`Delete` 删除当前笔记。

### 多段剪切，再合并成一个文件
![时间线](image/多段剪切.png)
在要保留的每一段上按 `I` 记下入点，按 `O` 记下出点。可以标很多段。片段按开始时间排序，画在时间线上，选中后按 `Delete` 删除（焦点在笔记列表上时，`Delete` 删的是笔记）。

片段写在旁边的 `视频全名.fanseg`。点 **导出片段**，各段按时间顺序接成一个新文件，放在源片同目录，文件名在扩展名前加上 `cut`：

```text
D:\Videos\a.mp4      →  D:\Videos\acut.mp4
```

同名文件会被覆盖。导出使用流复制，不重新编码；入点和出点不在关键帧上时，实际切点会落在附近的关键帧。

## 快捷键

焦点在输入文字时，这些键留给输入框。按住 Ctrl 或 Shift 时不触发。

| 键 | 作用 |
| --- | --- |
| 空格 | 暂停 / 继续 |
| ← → | 后退 / 前进 5 秒 |
| ↑ ↓ | 跳到上一条 / 下一条笔记 |
| `1`–`4` | 1 到 4 倍速 |
| `F` | 截图到视频同目录 |
| `D` | 在当前时间记笔记 |
| `I` / `O` | 片段入点 / 出点 |
| `K` | 顺时针旋转 90 度 |
| `Delete` | 删除选中片段；笔记列表有焦点时删除该笔记 |

## 视频旁边的文件
![时间线](image/视频旁边的文件.png)
这些文件都用视频的完整文件名当名字，所以 `a.mp4` 和 `a.mkv` 不会混用。

| 文件 | 内容 |
| --- | --- |
| `a.mp4.fanlabel` | 笔记 |
| `a.mp4.fanseg` | 入点和出点 |
| `a_00-12-34.567.png` | 截图 |
| `acut.mp4` | 合并后的剪切结果 |

## 环境

仅 Windows x64。播放使用动态链接的 libmpv（LGPL-2.1 或更高版本）。第三方说明见 [licenses/ThirdPartyNotices.txt](licenses/ThirdPartyNotices.txt)。

---

## English

fanPlayer is a Windows desktop player built on [libmpv](https://github.com/mpv-player/mpv). Under the picture is a filmstrip timeline: thumbnails, zoom, and drag-to-seek, plus notes, screenshots, and multi-range cut-and-join on the same file.

### Filmstrip timeline

A ruler sits above a filmstrip. Each cell shows a frame from that span, and the playhead is a vertical line.

- Press and drag on the ruler or the filmstrip. The playhead follows the pointer. While dragging, seeks land on keyframes; on release, the seek is exact.
- The wheel over the timeline zooms around the time under the cursor. The view can shrink to about 2 seconds, or open out to the whole file.
- The scrollbar at the bottom moves the view only. It does not change the play position.
- Marked ranges are drawn on the filmstrip. Drag either end to adjust one.

### libmpv playback

Play, pause, seek, speed, and volume go through libmpv. Use **打开文件** (Open), or pass a video path on the command line.

- Space: pause / resume
- Left / Right: back / forward 5 seconds
- `1` `2` `3` `4`: playback at 1× through 4×
- `K`: rotate the picture 90 degrees clockwise
- Wheel over the picture: about 5 volume steps per notch

### Screenshots beside the video

Press `F`. The current frame is saved as a PNG in the same folder as the video. The timestamp is part of the name, with hyphens instead of colons:

```text
D:\Videos\a.mp4
D:\Videos\a_00-12-34.567.png
```

A second shot at the same timestamp overwrites that file. The image is the video frame.

### Notes, and jump back to them

Press `D` to drop a note at the current time. Playback pauses. The note shows in the list on the right, where its text can be edited. Notes stay in time order and are stored next to the video as `full-video-name.fanlabel`:

```text
D:\Videos\a.mp4.fanlabel
```

To jump:

- Up / Down: previous / next note
- Double-click a row: jump to that note

There is no wrap at either end. With the list focused, `Delete` removes the current note.

### Cut several ranges and join them

Press `I` for an in point and `O` for an out point on each span you want to keep. Mark as many as you need. Ranges sort by start time and appear on the timeline. Select one and press `Delete` to remove it. When the note list has focus, `Delete` removes a note instead.

Ranges are stored as `full-video-name.fanseg`. **导出片段** (Export segments) joins them in time order into a new file beside the source. `cut` is inserted before the extension:

```text
D:\Videos\a.mp4      →  D:\Videos\acut.mp4
```

An existing file of that name is overwritten. Export is a stream copy, so it does not re-encode. If an in or out point is not on a keyframe, the cut falls on a nearby keyframe.

### Keys

These keys are left alone while a text field has focus, and while Ctrl or Shift is held.

| Key | Action |
| --- | --- |
| Space | Pause / resume |
| ← → | Back / forward 5 seconds |
| ↑ ↓ | Previous / next note |
| `1`–`4` | Speed 1× through 4× |
| `F` | Screenshot beside the video |
| `D` | Note at the current time |
| `I` / `O` | Segment in point / out point |
| `K` | Rotate 90 degrees clockwise |
| `Delete` | Delete the selected segment; with the note list focused, delete that note |

### Files beside the video

Each sidecar uses the video’s full filename, so `a.mp4` and `a.mkv` stay separate.

| File | Contents |
| --- | --- |
| `a.mp4.fanlabel` | Notes |
| `a.mp4.fanseg` | In and out points |
| `a_00-12-34.567.png` | Screenshot |
| `acut.mp4` | Joined cut |

### Requirements

Windows x64 only. Playback uses a dynamically linked libmpv (LGPL-2.1 or later). Third-party notices: [licenses/ThirdPartyNotices.txt](licenses/ThirdPartyNotices.txt).
