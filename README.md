# 旗袍定价引擎 · Qipao Pricing Engine

一个单文件网页定价工具，为新中式女装/旗袍小店设计：输入拿货价，自动算出朋友圈售价与小红书售价，并对低于毛利红线的定价标红提醒。

A single-file web pricing tool for a small new-Chinese-style womenswear shop. Enter the wholesale cost and it calculates retail prices for different sales channels, with a warning when the gross margin falls below the red line.

## 功能 Features

- 成本核算：拿货价 + 包装费 + 运费 + 按比例计入的损耗
- 目标毛利率定价，低于毛利红线自动标红
- 渠道价换算：小红书售价按朋友圈售价上浮自动生成
- 售价尾数自动取 9
- 纯前端单文件，无依赖、无构建，浏览器打开即用

Cost breakdown, target-margin pricing with a red-line margin warning, per-channel price conversion, and retail prices rounded to end in 9. Pure front-end, no dependencies, no build step.

## 使用 Usage

直接用浏览器打开 `index.html` 即可。

Just open `index.html` in a browser.

## 背景

作者经营一家新中式女装小店，这个工具是日常店务中实际在用的定价计算器，现整理为公开版本分享。

Built and used daily by the owner of a small womenswear shop in Nanxun, China.
