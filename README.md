# KORJI · 贴纸生活手账

**拍下日常，记成贴纸。** 把散在相册里的照片，变成按日期找得到、下次还能用的生活记录。

[应用截图](#应用截图) · [目前已交付](#目前已交付) · [完整功能](docs/requirements.md) · [下载演示](https://github.com/Lanlnn/korji-showcase/raw/refs/heads/main/media/korji-demo.mp4)

## 用户想要什么

| 用户的需求 | KORJI 提供的体验 |
| --- | --- |
| **忙的时候也来得及记。** | 拍一张，或者长按说一句，核对后就能贴进手账。 |
| **过几天还能找得到。** | 按日期翻看照片和记录，也能回看饮水、饮食或运动。 |
| **经常记的东西，下次可以直接用。** | 收藏一张贴纸，每次再用都生成一条独立记录。 |
| **分享时自己决定给别人看什么。** | 选几条记录，排成一张卡片，预览后再保存或分享。 |

<p align="center">
  <img src="media/korji-cover.jpg" width="820" alt="KORJI 浅色手账的首页、蒸饺记录详情和四条记录组成的分享卡">
</p>

## 应用截图

下方 28 张截图来自 Android 体验版，点击可查看大图。食物、运动、物件和人物采用演示样图，饮食数值为识别估算。

### 同一个入口，识别四类照片

| 食物识别 | 运动识别 | 物件识别 | 自拍识别 |
| :---: | :---: | :---: | :---: |
| <a href="media/screens/food-recognition.webp"><img src="media/screens/food-recognition.webp" width="175" alt="一笼蒸饺识别结果，显示份量与营养估算"></a> | <a href="media/screens/sport-detail.webp"><img src="media/screens/sport-detail.webp" width="175" alt="台阶机登阶记录，未确认的时长与消耗显示待补充"></a> | <a href="media/screens/object-recognition.webp"><img src="media/screens/object-recognition.webp" width="175" alt="黄色雨靴的贴纸、类别、颜色和可见特征"></a> | <a href="media/screens/selfie-recognition.webp"><img src="media/screens/selfie-recognition.webp" width="175" alt="合成人物自拍的贴纸及基于画面的友好提示"></a> |

### 从相机到手账

| 拍摄模式 | 自动抠图 | 照片工具 | 手账首页 |
| :---: | :---: | :---: | :---: |
| <a href="media/screens/camera.webp"><img src="media/screens/camera.webp" width="175" alt="相机界面的拍立得、自动抠图和滤镜入口"></a> | <a href="media/screens/food-result.webp"><img src="media/screens/food-result.webp" width="175" alt="蒸饺原图的抠图处理中状态，可取消"></a> | <a href="media/screens/photo-tools.webp"><img src="media/screens/photo-tools.webp" width="175" alt="识别结果中的重新自动抠图和使用原图选项"></a> | <a href="media/screens/gallery-home.webp"><img src="media/screens/gallery-home.webp" width="175" alt="同一页展示蒸饺、登阶、雨靴与自拍贴纸，以及饮水和摄入纸卡"></a> |

### 整理和回看日常

| 新建手账 | 自选纸卡 | 摄入趋势 | 饮水时间线 |
| :---: | :---: | :---: | :---: |
| <a href="media/screens/new-journal.webp"><img src="media/screens/new-journal.webp" width="175" alt="新建时选择生活、旅行、学习、收藏或空白手账"></a> | <a href="media/screens/widget-config.webp"><img src="media/screens/widget-config.webp" width="175" alt="配置手账，添加饮水、摄入、活动消耗等纸卡"></a> | <a href="media/screens/demo-intake.webp"><img src="media/screens/demo-intake.webp" width="175" alt="蒸饺记录进入当天摄入趋势和时间线"></a> | <a href="media/screens/demo-water.webp"><img src="media/screens/demo-water.webp" width="175" alt="250 毫升饮水记录及实际录入时刻"></a> |

### 常用贴纸和分享卡

| 收藏快选 | 管理收藏夹 | 分享卡预览 | 系统分享 |
| :---: | :---: | :---: | :---: |
| <a href="media/screens/collection-quick.webp"><img src="media/screens/collection-quick.webp" width="175" alt="长按收藏，打开包含蒸饺贴纸的食物托盘"></a> | <a href="media/screens/collection-manager.webp"><img src="media/screens/collection-manager.webp" width="175" alt="收藏夹管理中的分类、贴纸数量和回收站"></a> | <a href="media/screens/gallery-share.webp"><img src="media/screens/gallery-share.webp" width="175" alt="四条记录组成的分享卡，可调整排版、文字或背景"></a> | <a href="media/screens/system-share.webp"><img src="media/screens/system-share.webp" width="175" alt="Android 系统分享面板中的实际生成图片预览"></a> |

### 没拍照，也能开口补记

| 长按录音 | 转写与整理 | 编辑补记 | 语音已入账 |
| :---: | :---: | :---: | :---: |
| <a href="media/screens/voice-recording.webp"><img src="media/screens/voice-recording.webp" width="175" alt="长按手账底部相机时出现录音波形"></a> | <a href="media/screens/voice-summary.webp"><img src="media/screens/voice-summary.webp" width="175" alt="录音转写原文和黄色郁金香整理稿"></a> | <a href="media/screens/voice-editor.webp"><img src="media/screens/voice-editor.webp" width="175" alt="可修改转写整理后的标题、正文和日期"></a> | <a href="media/screens/voice-saved.webp"><img src="media/screens/voice-saved.webp" width="175" alt="黄色郁金香的语音文字贴纸入账后显示在所选日期"></a> |

### 按自己的方式使用陪伴

| 选择宠物 | 陪伴偏好 | 和宠物对话 | 提醒与安静时段 |
| :---: | :---: | :---: | :---: |
| <a href="media/screens/pet-settings.webp"><img src="media/screens/pet-settings.webp" width="175" alt="AI 宠物页展示可选角色和陪伴开关"></a> | <a href="media/screens/pet-preferences.webp"><img src="media/screens/pet-preferences.webp" width="175" alt="宠物大小、停靠位置、回复语气和主动气泡设置"></a> | <a href="media/screens/pet-dialog.webp"><img src="media/screens/pet-dialog.webp" width="175" alt="宠物聊天界面提供文字、语音、图片和换肤选项"></a> | <a href="media/screens/reminders.webp"><img src="media/screens/reminders.webp" width="175" alt="用餐、活动回顾和每日回顾的提醒设置与免打扰时段"></a> |

### 把手账调成自己习惯的样子

| 饮食详情 | 修正估算 | 皮肤中心 | 显示与拍摄 |
| :---: | :---: | :---: | :---: |
| <a href="media/screens/food-detail.webp"><img src="media/screens/food-detail.webp" width="175" alt="蒸饺记录详情回看照片、份量和对应营养估值"></a> | <a href="media/screens/nutrition-edit.webp"><img src="media/screens/nutrition-edit.webp" width="175" alt="点击营养数值后可手动修改碳水估值"></a> | <a href="media/screens/skins.webp"><img src="media/screens/skins.webp" width="175" alt="浅色皮肤预览及可选主题"></a> | <a href="media/screens/settings.webp"><img src="media/screens/settings.webp" width="175" alt="显示模式、字号、触感、减少动画和照片保留设置"></a> |

## 一张照片怎样变成一条记录

[![照片到手账的流程，从选择照片、生成贴纸到确认入账](media/product/04-photo-flow.png)](docs/implementation.md)

[看实现图解](docs/implementation.md) · [看产品案例与设计取舍](docs/product-case.md)

## 目前已交付

下面三项已在 **Android 体验版 1.74.7（构建 306）**实测。

- 食物、运动、物件和自拍都完成了识别并贴入手账，能从首页打开查看。
- 录音可以转成文字，修改后按选定日期保存。饮水记录也能从首页写入，再到时间线回看。
- 四条记录已生成一张分享卡，成功保存为图片，并调出系统分享。

[完整功能清单](docs/requirements.md) · [设计理念](docs/design.md) · [Android 与 iOS 的交付记录](docs/roadmap.md)

## 合作与内推

欢迎联系 [wanlann93@gmail.com](mailto:wanlann93@gmail.com)
