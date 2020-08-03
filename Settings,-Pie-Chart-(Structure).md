# Settings, Pie Chart (Structure)

## Description
Properties used to configure a chart's settings

## Properties

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| backgroundColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | .secondarySystemBackground | The chart's background color |
| border | [[Border\|Border-(Structure)]] | Border() | The chart's border |
| cornerRadius | [CGFloat](https://developer.apple.com/documentation/coregraphics/cgfloat) | 8.0 | The chart's corner radius |
| donutHole | [CGFloat](https://developer.apple.com/documentation/coregraphics/cgfloat) | .zero | The size of the center 'donut' hole, expressed at a percent of the pie's radius |
| padding | [UIEdgeInsets](https://developer.apple.com/documentation/uikit/uiedgeinsets) | UIEdgeInsets(top: 8.0, left: 8.0, bottom: 8.0, right: 8.0) | Padding applied to the left, top, right and bottom edges of the chart |
| pieType | [[PieType\|PieType-(Enumerations)]] | .full | The type of pie chart that will be drawn |
| slice | [[Slice\|Slice-(Structure)]] | Slice() | Properties used in the drawing of slices in a pie chart |
| tooltip | [[Tooltip\|Tooltip-(Structure)]] | Tooltip() | Properties used in the drawing of tooltips |