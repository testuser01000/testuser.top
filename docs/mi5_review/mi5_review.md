---
layout: post
title: 小米5折腾记录
description: 小米5折腾，刷机，降压记录。
image: /docs/mi5_review/assets/mi5_android10.webp
nav_exclude: true
date: 2027-01-01
last_modified_at: 2027-01-01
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

降压选择的kernel为Barokah_Project-4.4-HMP-051221-2226 (源码:https://github.com/unkl933/kernel_xiaomi_msm8996-4.4/tree/HMP)

这个内核并不带降压功能 所以让ai重新编译了个降压内核(ai真好用)

<div style="display: flex; justify-content: center; align-items: flex-start; gap: 6px; flex-wrap: wrap; margin: 1rem 0;">
  <img src="/docs/mi5_review/assets/mi5_modules.webp" alt="降压模块，需搭配内核" style="width: 23%; min-width: 140px; height: auto;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_android10_kernel2.webp" alt="新内核" style="width: 23%; min-width: 140px; height: auto;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_scene4.webp" alt="Scene4 概览" style="width: 23%; min-width: 140px; height: auto;" loading="lazy" decoding="async">
  <img src="/docs/mi5_review/assets/mi5_antutu.webp" alt="安兔兔跑分 377,386" style="width: 23%; min-width: 140px; height: auto;" loading="lazy" decoding="async">
</div>

刷完发现好像没啥变化

施工中
