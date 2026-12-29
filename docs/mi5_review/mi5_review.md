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

很早的时候我就想给小米5复活刷机来玩，刚好没开过京东白条，于是含泪拿下 3 块钱的电池。

<p align="center"><img src="/docs/mi5_review/assets/mi5_battery_order.webp" alt="小米5电池订单" style="max-width: 233px; width: 100%; height: auto; border-radius: 6px; cursor: zoom-in;" decoding="async" fetchpriority="high"></p>

> 电池排线折叠的时候露铜了，所以申请了个售后。

## 折腾过程

复活完其实我刷了个 LineageOS 16.1 想要挂 QQ Bot 玩的，但是发现息屏 Bot 就寄，耗电还大；甚至给我 QQ 封了，还不如玩点别的，所以我开始折腾养老。

酷安看了很多文章，最终选了 crDroid 6.12（Android 10）：

<p align="center"><img src="/docs/mi5_review/assets/mi5_android10.webp" alt="Android 10 / crDroid 6.12 / 内核 4.4.251" style="max-width: 240px; width: 100%; height: auto; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async"></p>

但是刷完感觉还是一坨，于是开始找其他方法。很久前就听闻降压对性能提升很大，于是开始尝试降压。

降压选择的内核为 `Barokah_Project-4.4-HMP-051221-2226`，这个内核并不带降压功能，所以让 AI 重新编译了个降压内核。

<div data-grid="4" style="display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 6px; margin: 1rem 0;">
  <img src="/docs/mi5_review/assets/mi5_modules.webp" alt="降压模块，需搭配内核" style="width: 100%; height: auto; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_android10_kernel2.webp" alt="新内核" style="width: 100%; height: auto; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_scene4.webp" alt="Scene4 概览" style="width: 100%; height: auto; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_antutu.webp" alt="安兔兔跑分 377,386" style="width: 100%; height: auto; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
</div>

刷完发现好像没啥变化，可能是这个降压本来就没生效，也可能是这个 CPU 还是太烂了，很容易撞温控墙，然后 💥。

<div data-grid="2" style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; max-width: 680px; margin: 1rem auto;">
  <img src="/docs/mi5_review/assets/mi5_scene4_photo.webp" alt="Scene 满载" style="width: 100%; max-height: 400px; object-fit: contain; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_thermal_warning.webp" alt="跑安兔兔温度爆炸中" style="width: 100%; max-height: 400px; object-fit: contain; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
</div>

## 资源

- 内核源码：[kernel_xiaomi_msm8996-4.4 (HMP)](https://github.com/unkl933/kernel_xiaomi_msm8996-4.4/tree/HMP)
- 降压记录与编译内核：已保存到永硕 E 盘，有需要可以自提 —— [点我前往 testuser 的避难所](https://testuser.ysepan.com/)

## 结尾

后面也试图给屏幕刷超频模块，不过迫于时间原因所以没去深入研究。虽然这一切好像都没有意义，但是挺有意思的，不是么？

<div data-grid="3" style="display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 8px; margin: 1rem 0;">
  <img src="/docs/mi5_review/assets/mi5_fps_test.webp" alt="刷新率超频尝试" style="width: 100%; height: auto; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_home_desktop.webp" alt="米5 桌面" style="width: 100%; height: auto; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_lockscreen_music.webp" alt="锁屏" style="width: 100%; height: auto; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
</div>

结尾放两张壁纸图，有需要可以自取：

<div data-grid="2" style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; margin: 1rem 0;">
  <img src="/docs/mi5_review/assets/wallpaper1.jpg" alt="天宫心" style="width: 100%; height: 380px; object-fit: cover; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/wallpaper2.jpg" alt="crDroid 自带壁纸" style="width: 100%; height: 380px; object-fit: cover; display: block; border-radius: 6px; cursor: zoom-in;" loading="lazy" decoding="async">
</div>

> 图一来源：[Pixiv #104855214](https://www.pixiv.net/artworks/104855214)