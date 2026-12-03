---
title: 拼音输入日文汉字 + 单词转片假名的 Rime 输入方案
date: 2026-12-01 22:43:04
source:
  repository: SheepYhangCN/rime-ribenyu
---

前段时间听闻了一个叫[玛嗒玛嗒](http://madamada.catchingnow.com/)的输入法
可以用拼音打出日文汉字，还可以直接打单词出片假名
只能说是非常爽 可惜其只支援移动端（甚至我一开始看到的时候只有 iOS 而没有安卓）

因为我电脑目前在用的方案是 [Weasel](https://github.com/rime/weasel) + [rime-ice](https://github.com/iDvel/rime-ice)
我就想是不是可以在 Rime 上做一个输入方案来实现这个功能

{% image https://cdn.jsdmirror.com/gh/SheepYhangCN/sheepyhangcn.github.io/source/assets/images/rime-ribenyu/screenshot.png %}
于是我就在尽力挤出的空余时间用 DeepSeek Harness 做出了这个
[SheepYhangCN/rime-ribenyu](https://github.com/SheepYhangCN/rime-ribenyu)
{% image https://cdn.jsdmirror.com/gh/SheepYhangCN/rime-ribenyu/showcase.png  ratio:495/77 %}
反复 review 修正，人工测试和检查，断断续续用了两天有余
{% image https://cdn.jsdmirror.com/gh/SheepYhangCN/sheepyhangcn.github.io/source/assets/images/rime-ribenyu/stat.png %}
花了大概 3.5 亿 Token，大约 60 CNY
{% image https://cdn.jsdmirror.com/gh/SheepYhangCN/sheepyhangcn.github.io/source/assets/images/rime-ribenyu/token-spent.png %} {% image https://cdn.jsdmirror.com/gh/SheepYhangCN/sheepyhangcn.github.io/source/assets/images/rime-ribenyu/cost-cny.png %}
目前出来的效果我还是比较满意的 还凑活

由于是 Vibe Coding 作品，难免会有各种幻觉和 Bug
还请各位批判性使用，遇到问题欢迎 Issue
