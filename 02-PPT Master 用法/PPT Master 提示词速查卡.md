---
title: PPT Master 提示词速查卡
tags:
  - 工具/PPT
  - 速查
created: 2026-12-10
updated: 2026-12-10
---
# PPT Master 提示词速查卡

> [!tip] 用法
> 在装好 PPT Master 的 Agent 窗口里（工作目录 = `C:\Users\27667\ppt-master`），把下面任意一行改一改直接发出去。详细说明见 [[PPT Master 用法指南]]。

## ⁠1. ⁠出片

```
用 projects\xxx\sources\report.pdf 做一份 PPT
```
```
把这份内容做成 PPT：<粘贴文字>
```
```
用 <文件路径> 快速生成一份 PPT，不用跟我确认
```
```
这份内容直接做成 PPT，跳过确认，10 页左右，浅色极简风，讲给投资人听
```

## ⁠2. ⁠模板

```
用 sources\report.pdf 做 deck，模板用 skills\ppt-master\templates\layouts\presentation_core\
```
```
用 /create-template 从 projects\brand\our_deck.pptx 创建一个可复用 Deck 模板
```
```
有哪些模板可用？
```

## ⁠3. ⁠改稿

```
重做第 4 页，标题太长，改成两行
```
```
应用标注
```
```
把全片配色改成深色高级感，保留内容不动
```

## ⁠4. ⁠动画 / 旁白 / 视频

```
给这份 PPT 加上 fade 转场和标题的淡入动画
```
```
给这个 PPT 生成音频，并把音频嵌回重新导出
```
```
用我的音色（voice_id: xxx）给这份 deck 生成旁白
```

## ⁠5. ⁠格式

```
做成小红书尺寸（xiaohongshu）
```
```
做成 A4 竖版，方便打印
```

> [!warning] 三个高频坑
> 1. 导出物在 `projects\<项目名>\exports\`，不在仓库根目录。
> 2. 预览里改了东西，**必须点 Apply changes** 才写回。
> 3. 动画效果以 Microsoft PowerPoint 为准，WPS/Keynote 可能表现不同。
