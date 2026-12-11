# 5. Experiment with print settings

Once you have a successful baseline print, explore what the slicer changes. Use the same small model and filament so you can compare results. Save a separate preset and change one setting at a time.

| Setting | What it changes |
| --- | --- |
| Layer height | Thickness of each layer; smaller layers often look finer but take longer. |
| Infill | Structure inside the object; affects weight, time and some aspects of strength. |
| Walls / perimeters | The outer shell; often important for strength. |
| Orientation | Which face rests on the bed; affects appearance, supports and strength. |
| Supports | Temporary printed structures for areas that cannot print unsupported. |

Try slicing the same object with the baseline 0.20 mm layer height and one other compatible layer height. Compare the preview, estimated time and material. Then print a small comparison if the settings and preview are suitable. Keep printer geometry, startup code and motion limits unchanged. PLA is not appropriate for every load or hot environment.

## Learn when to use supports

Start with the model designer's suggested orientation. Some overhangs and short bridges can print without extra material; unsupported islands and steep overhangs may need help. Rotating the model can sometimes avoid supports altogether.

In PrusaSlicer, enable supports when needed and look at **Print Settings → Support material**. The available settings depend on the interface mode. In version 2.9.2, the tree-like option is called **Organic**. Start with Organic supports for PLA when supports are necessary.

| Option | What it does |
| --- | --- |
| No supports | Good for models designed to print without them. |
| Organic (tree-like) | Branches reach overhangs; often convenient to remove and useful for irregular shapes. |
| Grid | Conventional, relatively rigid support structures; useful when more stable or extensive support is needed. |
| Snug | Conventional supports that more closely follow the supported surface. |
| Build plate only | Limits supports to those originating on the build plate. Check that all required areas are reached. |
| Everywhere | Allows supports to start on the model as well; can reach more areas but may leave marks. |

Organic is a starting preference, not a rule for every model. Inspect the sliced preview to check that supports actually reach the areas that need them. Use paint-on supports or enforcers/blockers later if automatic placement is not satisfactory.

## Understand skirts and brims

These are first-layer aids, not overhang supports. Look under **Print Settings → Skirt and brim**.

| Option | When to use it |
| --- | --- |
| Skirt | A line around the model, separate from it, useful for checking extrusion before the model starts. |
| Brim | Extra first-layer material around and attached to (or closely adjoining) the base, helping small or narrow footprints resist lifting. Remove it after printing. |

Your supplied start G-code already includes a purge line; a skirt is optional. A brim may help a tall, narrow or lifting-prone PLA print, but is not necessary for every model on a clean PEI plate.

## Try a supported print

Choose a small model with a modest overhang. Slice it with Organic supports and inspect the layer preview. Compare its estimated material and time with an alternative orientation or support style before deciding what to print. After the print has cooled, remove the supports using the [print cleanup guide](../how-to/clean-up-prints.md).

Explore [PrusaSlicer's knowledge base](https://help.prusa3d.com/product/prusaslicer) and its [infill](https://help.prusa3d.com/article/infill_42) and [support material](https://help.prusa3d.com/article/support-material_1698), [Organic supports](https://help.prusa3d.com/article/organic-supports_480131) and [skirt and brim](https://help.prusa3d.com/article/skirt-and-brim_133969) guides as questions arise.

With the [AI context prompt](../getting-help.md), add: "I've made a successful PLA print with the supplied presets. Help me compare one slicer setting at a time. Explain the tradeoff and suggest an observable result. Keep printer and start G-code settings unchanged."

## Next step

[**6. Print from your browser with OctoPrint →**](print-with-octoprint.md)

OctoPrint is optional. If you prefer to continue printing directly, skip to [7. Solve problems and keep learning](keep-learning.md).

[Back to the learning guide](../../README.md#start-here)
