# Pollen Puff

![A scarf-wearing bumblebee lands, sneezes and gets a golden moustache.](preview.gif)

[Watch with sound](demo.mp4) · [中文](README.zh-CN.md) · [Prompt & shot plan](prompts.md)

One bee, one flower and a sneeze just big enough to shake the greenhouse. Listen for the wings folding before the puff.

## Try the scene offline

Download the ZIP, unpack it and open **index.html**. Play the silent drawing or scrub to **3.25 s**. Save that frame, then move forward a third of a second to see the pollen spread. The MP4 adds a stereo buzz, petal rustle and a short breath of air.

| 1 · First | 2 · Last | 3 · Bee |
| --- | --- | --- |
| ![Hover](before.png) | ![Pollen](after.png) | ![Character](example.png) |
| [Opening](before.png) | [Landing](after.png) | [Cast reference](example.png) |

The three numbered buttons export these 1344 × 768 drawings independently of the playhead. To try a different entrance, change the horizontal start value **383** inside `render` and export the pair again.

## A three-picture experiment

[EverWorld Omni 1.0](https://huggingface.co/EverWorld/EverWorld-Omni-1.0) added [Compose2VA support](https://github.com/everworld-games/EverWorld-Omni) on December 25, 2026. It can use timing cues and a separate subject reference in one shot. The two flower frames fix the start and finish. The neutral portrait shows the scarf and amber pollen basket before the sneeze. [Try the prompt](prompts.md) and check whether the scarf stays on the same bee.

We drew the animation in Canvas and synthesized the sound locally. We did not run the model. The MIT license covers this original example. No model files or third-party media are included. The [model card](https://huggingface.co/EverWorld/EverWorld-Omni-1.0) lists separate weight terms and excludes the EU, UK, Republic of Korea and USA. Check eligibility before any model download.

## Make a comparison card

Open [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=pollen_puff&utm_campaign=before-after-studio&utm_content=before-after-studio), load **before.png** and **after.png**, select **Side by side** and use the full-image fit option in **Adjust individual images** to keep both wing tips. Export a PNG. This step compares two stills. Use the local file for the animation.

[More motion examples to try](https://github.com/Haihe2026/awesome-ai-motion-examples)
