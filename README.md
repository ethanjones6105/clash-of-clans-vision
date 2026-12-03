# Clash of Clans Vision

A labelled screen dataset of Clash of Clans attack screens, and a segmentation model trained on it that marks where troops can and cannot be deployed.

Original work by [nihatxp](https://github.com/nihatxp), used with permission.

![Every labelled object](assets/dataset_overview_19630.png)

## Data and model links

- Dataset sample (30 frames): [Hugging Face](https://huggingface.co/datasets/nihatxp/clash-of-clans-screen-segmentation-sample) · [Kaggle](https://www.kaggle.com/datasets/nihatxp/clash-of-clans-screen-segmentation-sample)
- Dataset viewer: [Hugging Face Space](https://huggingface.co/spaces/nihatxp/coc-dataset-viewer)
- Deploy Zone Finder demo: [Hugging Face Space](https://huggingface.co/spaces/nihatxp/coc-deploy-zone-finder)

## Screen dataset

Every object on an attack screen, segmented by its visible pixels, in three scenes: the first 30 seconds before the battle, the battle itself and the result screen.

| | |
|---|---|
| Frames | 19,600+ |
| Scenes | before, during and after the battle |
| Classes | 2,900+ |
| Objects per frame | about 600 |
| Screen sizes | 2400×1080 and 1121×978 |
| Formats | YOLO segmentation and COCO |

What is labelled:

- Buildings with type and level (`building/Inferno Tower/12`)
- Walls by shape and level: left, right, junction, single (`building/Wall/junction/18`)
- Traps, obstacles and decorations, including seasonal and event ones
- Troops and heroes on the map, and hero placement flags
- The army bar: each troop, spell and hero slot with count and level
- Interface elements and HUD text by meaning (enemy name, clan, available loot, own resources)
- The deploy zone itself
- During the battle: deployed troops, revealed traps, destroyed buildings, hero and siege machine cards with their state, the destruction percentage and the stars
- At the battle end: the result window with stars, total damage, loot and the troops used

![One frame split by category](assets/dataset_frame_layers.png)

Each mask covers only the pixels that are actually visible, so an object behind another object or behind the interface is cut accordingly, and the same asset always gets the same class name.

![Classes](assets/dataset_classes_2948.png)

## Deploy Zone Finder

Takes a screenshot of a base and returns the no-deploy area as a mask, with the boundary traced on top. The boundary follows the game's tile grid, including the gaps where deployment is allowed inside the border.

![Screenshot and model output](assets/model_output.png)

![Web app](assets/model_app.png)

![Zoomed result](assets/model_zoom.png)

![Wall-heavy base](assets/model_walls.png)

![Another base](assets/model_another_base.png)

### Models

| | Light | Full |
|---|---|---|
| Architecture | U-Net, MobileNetV2 encoder | U-Net, EfficientNet-B4 encoder |
| Output | no-deploy area | no-deploy area + interface |
| Input size (long side) | 640 px | 1280 px |
| Training screens | 4,674 | 8,824 |
| IoU, no-deploy area (1,458 validation screens) | 0.987 | 0.996 |
| Size | 27 MB | 78 MB |
| Speed, 2400×1080 screenshot | about 0.5 s | 1–3.5 s |
