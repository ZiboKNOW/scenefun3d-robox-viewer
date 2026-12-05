# SceneFun3D × RoboX: 10 distinct-scene samples

[Open the public viewer](https://ziboknow.github.io/scenefun3d-robox-viewer/)

Ten distinct scenes and ten original tasks: five two-view samples and five three-view samples. Each task appears with only one view count.

| Scene | Original task | Views |
|---|---|---:|
| 421013 | Open the window | 2 |
| 421063 | Plug the device in the right socket above the sink | 3 |
| 421397 | Turn on the tap in the sink | 3 |
| 422203 | Flush the toilet | 3 |
| 422383 | Increase the oven's temperature | 2 |
| 421386 | Open the bathroom door | 2 |
| 467139 | Control the temperature using the bathroom radiator dial | 2 |
| 468282 | Select a washing machine program | 3 |
| 466832 | Open the left drawer of the gray table | 2 |
| 466841 | Turn on the ceiling light | 3 |

Each trajectory uses the original RoboX general-branch prompt and tool schemas. The first assistant turn batches all crops; native tool replies and actual crop images enter history before one triangulate_batch call. Assistant targets contain function calls only. Task text is the original SceneFun3D description without any added prefix.

All selected cameras are within 1 m of every annotated target-part point. Crop width and height are randomly expanded by 10%–50% per view, then clipped to image bounds. Initial RGB images have no GT overlay; the crop tab shows actual tool arguments and native crop outputs.

Samples were visually reviewed for obvious target misalignment and occlusion. Some input photographs have motion blur. Faro-rendered depth checks and projection/triangulation round trips are internal consistency checks, not independent proof of RGB alignment or real-world calibration accuracy. The reported misaligned bedroom-door candidate is excluded.

The self-contained HTML embeds all images and offers a JSON download for each sample.
