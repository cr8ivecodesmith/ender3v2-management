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

Explore [PrusaSlicer's knowledge base](https://help.prusa3d.com/product/prusaslicer) and its [infill](https://help.prusa3d.com/article/infill_42) and [support material](https://help.prusa3d.com/article/support-material_1698) guides as questions arise.

With the [AI context prompt](../getting-help.md), add: "I've made a successful PLA print with the supplied presets. Help me compare one slicer setting at a time. Explain the tradeoff and suggest an observable result. Keep printer and start G-code settings unchanged."

Next: [Print from your browser](print-with-octoprint.md) or [keep learning](keep-learning.md).
