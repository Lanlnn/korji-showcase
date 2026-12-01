<p align="center">
  <img src="media/korji-cover.jpg" width="880" alt="KORJI 贴纸生活手账。浅色纸面上并排展示手账首页、记录详情与分享预览。">
</p>

<p align="center">
  <strong>拍下日常，把它贴进手账。</strong><br>
  <sub>照片变成贴纸，贴进当天，收藏起来下次再用，也能做成一张分享卡。</sub>
</p>

<p align="center">
  <a href="https://github.com/Lanlnn/korji-showcase/raw/refs/heads/main/media/korji-demo.mp4"><strong>下载演示（46 秒）</strong></a>
  · <a href="docs/design.md">设计理念</a>
  · <a href="docs/requirements.md">功能需求</a>
  · <a href="docs/roadmap.md">迭代与验证</a>
</p>

## 一枚贴纸，三种用法

<table>
  <tr>
    <td width="66%" valign="middle">
      <h3>拍一张，把照片做成贴纸</h3>
      <p>拍照或从相册导入，KORJI 把主体从背景中抠出来，放进带白边的贴纸预览。你可以确认识别结果，补上标题、备注和时间，再选一本手账保存。</p>
      <p>照片识别遇到问题时，可以重试，也可以直接保存为普通生活记录。原图仍可从详情回看。</p>
    </td>
    <td width="34%" align="center" valign="middle">
      <a href="media/record-detail.png"><img src="media/record-detail.png" width="184" alt="记录详情。文玩核桃被抠成带白边的贴纸，下方显示可见特征和 AI 提示。"></a>
    </td>
  </tr>
  <tr>
    <td width="66%" valign="middle">
      <h3>贴进今天，常用的收起来</h3>
      <p>咖啡、散步和随手拍的小物件可以留在同一页。按日期回看，用饮水、摄入或活动消耗等纸卡看有用的数据。</p>
      <p>又喝了同一款咖啡？从手账底部打开收藏，挑选原来的贴纸。每次贴入都生成一条独立的记录，可以单独编辑。</p>
    </td>
    <td width="34%" align="center" valign="middle">
      <a href="media/journal.png"><img src="media/journal.png" width="184" alt="手账首页。日期切换、饮水与摄入纸卡位于照片贴纸上方。"></a>
    </td>
  </tr>
  <tr>
    <td width="66%" valign="middle">
      <h3>选几条，排成一张分享卡</h3>
      <p>从手账中选取想分享的记录，调整排版、文字和背景，再预览成品。确认后可以保存为图片，也可以用系统分享发给朋友。</p>
      <p>演示视频走了一遍从收藏复用、多选，到编辑预览、保存图片和系统分享的流程。</p>
    </td>
    <td width="34%" align="center" valign="middle">
      <a href="media/share.png"><img src="media/share.png" width="184" alt="分享卡预览。底部提供排版、文字、背景编辑，以及保存图片和系统分享。"></a>
    </td>
  </tr>
</table>

<sub>截图来自 Android 体验版 1.74.7（构建 306）的浅色界面，点图可查看原尺寸。</sub>

## 几个产品取舍

- **把填写放在拍照之后。** 先留下能回看的照片或语音，再决定要补多少信息。统计使用已知数值，缺少的数据保留待补状态。
- **每本手账有自己的用途。** 新建时从空白纸面开始。想记饮水、活动或收藏，再把需要的纸卡加进去。
- **陪伴由用户决定。** 宠物是可选入口，可以调整形象、出现的时机和提醒。希望只看手账时，可以关掉陪伴。

## 项目文档

| 文档 | 内容 |
| --- | --- |
| [设计理念](docs/design.md) | 贴纸、纸卡、翻页与分享是怎么设计的，以及这些选择解决了什么问题。 |
| [功能需求](docs/requirements.md) | 15 个体验版模块、可观察的结果和质量要求，附历史方案与探索项。 |
| [迭代与验证](docs/roadmap.md) | Android 和 iOS 的体验里程碑、跨平台验证进展及待复验场景。 |

KORJI 是一个使用 Flutter 开发的 Android 和 iOS 项目，目前处于体验与验收阶段。产品文档与演示材料在此公开，应用源码在私有仓库。

[在 GitHub 提交产品反馈](https://github.com/Lanlnn/korji-showcase/issues/new)
