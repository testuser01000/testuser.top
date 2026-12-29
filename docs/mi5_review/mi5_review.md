---
layout: post
title: 小米5折腾记录
description: 小米5折腾，刷机，降压记录
image: /docs/mi5_review/assets/mi5_cover.webp
nav_exclude: true
date: 2026-12-29
last_modified_at: 2026-12-29
---

# 小米5 折腾记录

## 前情提要

很早的时候我就想给小米5复活刷机来玩，刚好没开过京东白条，于是含泪拿下3块钱的电池

<p align="center"><img src="/docs/mi5_review/assets/mi5_battery_order.webp" width="233" height="360" alt="小米5电池订单" decoding="async" fetchpriority="high"></p>

> 电池排线折叠的时候露铜了所以申请了个售后

## 折腾过程

复活完其实我刷了个lineageos16.1想要挂qqbot玩的，但是发现息屏bot就寄，耗电还大

甚至给我QQ封了，还不如玩点别的，所以我开始折腾养老

酷安看了很多文章，最终选了Crdroid6.12(Android 10)

<p align="center"><img src="/docs/mi5_review/assets/mi5_android10.webp" width="240" alt="Android 10 / crDroid 6.12 / 内核 4.4.251" loading="lazy" decoding="async"></p>

但是刷完感觉还是一坨，于是开始找其他方法

很久前就听闻降压对性能提升很大，于是开始尝试降压

降压选择的kernel为Barokah_Project-4.4-HMP-051221-2226

这个内核并不带降压功能 所以让ai重新编译了个降压内核

<div style="display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 6px; margin: 1rem 0;">
  <img src="/docs/mi5_review/assets/mi5_modules.webp" alt="降压模块，需搭配内核" style="width: 100%; height: auto; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_android10_kernel2.webp" alt="新内核" style="width: 100%; height: auto; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_scene4.webp" alt="Scene4 概览" style="width: 100%; height: auto; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_antutu.webp" alt="安兔兔跑分 377,386" style="width: 100%; height: auto; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
</div>

刷完发现好像没啥变化，可能是这个降压本来就没生效，也可能是这个cpu还是太烂了，很容易撞温控墙，然后💥

<div style="display: flex; justify-content: center; align-items: flex-start; gap: 8px; flex-wrap: wrap; margin: 1rem 0;">
  <img src="/docs/mi5_review/assets/mi5_scene4_photo.webp" alt="Scene 满载" style="width: 48%; min-width: 170px; height: auto;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_thermal_warning.webp" alt="跑安兔兔温度爆炸中" style="width: 48%; min-width: 170px; height: auto;" loading="lazy" decoding="async">
</div>

## 资源

- 内核源码:[https://github.com/unkl933/kernel_xiaomi_msm8996-4.4/tree/HMP](https://github.com/unkl933/kernel_xiaomi_msm8996-4.4/tree/HMP)
- 降压记录和编译的内核已保存到我的永硕e盘，有需要可以自提[点我前往-testuser的避难所](https://testuser.ysepan.com/)

## 结尾

后面也试图给屏幕刷超频模块，不过迫于时间原因所以没去深入研究

虽然这一切好像都没有意义，但是挺有意思的，不是么

<div style="display: flex; justify-content: center; align-items: flex-start; gap: 8px; flex-wrap: wrap; margin: 1rem 0;">
  <img src="/docs/mi5_review/assets/mi5_fps_test.webp" alt="刷新率超频尝试" style="width: 31%; min-width: 170px; height: auto;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_home_desktop.webp" alt="米5 桌面" style="width: 31%; min-width: 170px; height: auto;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_lockscreen_music.webp" alt="锁屏" style="width: 31%; min-width: 170px; height: auto;" loading="lazy" decoding="async">
</div>

结尾放两张壁纸图 有需要可以自取

<div style="display: flex; justify-content: center; align-items: flex-start; gap: 8px; flex-wrap: wrap; margin: 1rem 0;">
  <img src="/docs/mi5_review/assets/wallpaper1.jpg" alt="天宫心" style="width: 48%; min-width: 170px; height: auto;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/wallpaper2.jpg" alt="Crdroid自带壁纸" style="width: 48%; min-width: 170px; height: auto;" loading="lazy" decoding="async">
</div>

> 图一来源[https://www.pixiv.net/artworks/104855214](https://www.pixiv.net/artworks/104855214)
