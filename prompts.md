# One shot, three pictures

| Input | File | Role |
| --- | --- | --- |
| Picture 1 | before.png | Opening frame |
| Picture 2 | after.png | Last frame |
| Picture 3 | example.png | Character reference only |

## English

```text
<Picture 1> starts a five-second shot. <Picture 2> is the last frame. The only bee is the one in <Picture 3>. Keep its teal scarf, curved antennae, round dark eyes and little amber pollen basket. Never cut to the portrait background.

In a sunlit glasshouse, follow the fuzzy bumblebee in a low arc toward a coral peony. Let the wings fold as its feet settle into the petals around 2.5 seconds. Push in gently. It draws a breath, squeezes its eyes shut and sneezes once at 3.25 seconds. A handful of golden grains flies up from the stamens. Let the bee smile with a dusting of pollen on its chin as the petals spring back. Keep the glass ribs soft behind the flower. Warm textured storybook illustration, one continuous shot.

Sound follows the action. The wing buzz travels from left to center and stops at touchdown. A soft rustle, one tiny puff, then fine dry patter. No speech or music.
```

## 中文

```text
<Picture 1> 是五秒镜头的首帧，<Picture 2> 是尾帧，全片只有 <Picture 3> 这一只熊蜂。保留青绿围巾、弯触角、圆黑眼睛和后腿的琥珀色花粉篮。不要切到角色参考图的背景。

阳光穿过玻璃温室，毛茸茸的熊蜂沿一道低弧线靠近珊瑚色芍药。约 2.5 秒，脚落在花瓣上，翅膀收起。镜头缓慢推近。它先吸气，紧闭双眼，在 3.25 秒打一个小喷嚏。花蕊扬起一小捧金粉。花瓣回弹，熊蜂笑了，下巴还沾着几粒花粉。后方温室骨架保持虚焦。温暖、有纸纹的绘本画面，一镜到底。

振翅声从左边移到中间，落脚时停下。花瓣轻响，短促的喷嚏过后，细小的颗粒沙沙落下。无人声，无音乐。
```

### Optional external experiment · 可选的外部实验

Check the [weight terms](https://huggingface.co/EverWorld/EverWorld-Omni-1.0) first. Eligible users with the [authors’ SDK](https://github.com/everworld-games/EverWorld-Omni) installed can save one prompt above as prompt.txt alongside the three PNGs. This Bash recipe follows the authors’ picture order. We tested the local inputs only.

先核对权重使用范围。已安装作者 SDK 且符合许可的用户可任选一段提示词，存为 prompt.txt，与三张 PNG 放在同一目录。以下 Bash 示例遵循作者的图片编号，模型运行效果未经验证。

```bash
everworld-omni --variant base --cpu-offload \
  --first-frame before.png --last-frame after.png --ref image:example.png \
  --prompt "$(cat prompt.txt)" --seed 42 --duration 5 \
  --width 1344 --height 768 --out experiment.mp4
```

Inspect the instant of contact. If a second bee appears, simplify the character description and keep the same three files. If grains appear before the sneeze, retime just that beat in the prompt.

重点看落脚时刻。若出现第二只熊蜂，先精简角色描述并保留三张图。若花粉提前扬起，只调整喷嚏的时间提示。
