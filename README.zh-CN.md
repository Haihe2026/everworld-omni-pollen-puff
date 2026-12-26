# 花粉小胡子

![一只系青绿围巾的熊蜂落上芍药，打了个喷嚏，嘴边沾了一圈花粉。](preview.gif)

[看有声短片](demo.mp4) · [English](README.md) · [提示词和分镜](prompts.md)

听一听翅膀何时安静下来，再看花粉从哪里飞起。

下载并解压 ZIP，用浏览器打开 **index.html**。点击 **Play** 播放无声动画，拖到 3.25 秒，用 **Save frame** 存下闭眼的瞬间。再向前走八帧，看花粉怎样散开。MP4 另有本地合成的振翅、花瓣轻响和喷嚏声。

## 用三张图安排一个镜头

依次点 **1 · First**、**2 · Last**、**3 · Bee**，分别导出 [首帧](before.png)、[尾帧](after.png)和[角色参考](example.png)。每张 1344 × 768，导出不改变播放位置。想让熊蜂从更靠左处出现，可以调小源码 `render` 中的横向起点 383，再导出首尾帧。

[EverWorld Omni 1.0](https://huggingface.co/EverWorld/EverWorld-Omni-1.0) 在 2026 年 12 月 25 日[加入 Compose2VA](https://github.com/everworld-games/EverWorld-Omni)。首尾帧规定动作从哪里开始、在哪里结束，第三张单独交代围巾和后腿上的花粉篮。试用[提示词](prompts.md)时，观察围巾是否始终跟在同一只熊蜂身上。

这里的画面由 Canvas 绘制，声音在本地合成，未运行模型。MIT 许可仅涵盖本仓原创文件，未附权重或第三方媒体。按[作者说明](https://huggingface.co/EverWorld/EverWorld-Omni-1.0)，权重适用范围排除欧盟、英国、韩国和美国，下载前请自行核对许可和适用地区。

## 做一张前后对照卡

打开 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=pollen_puff&utm_campaign=before-after-studio&utm_content=before-after-studio)，依次放入 before.png 和 after.png，选 **Side by side**，在 **Adjust individual images** 里选完整适配 保留翅尖，导出 PNG。网页用于双图比较，原动画在本地播放。

[继续试做更多动效](https://github.com/Haihe2026/awesome-ai-motion-examples)
