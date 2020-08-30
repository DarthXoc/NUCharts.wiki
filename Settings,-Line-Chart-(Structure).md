# Settings, Line Chart (Structure)

## Description
Properties used to configure a chart's settings

## Properties

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| backgroundColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | .secondarySystemBackground | The chart's background color || border | [[Border\|Border-(Structure)]] | Border() | The chart's border |
| cornerRadius | [CGFloat](https://developer.apple.com/documentation/coregraphics/cgfloat) | 8.0 | The chart's corner radius |
| gridX | [[Grid\|Grid-(Structure)]] | ChartCore.Grid(lineStyle: .dashed) | Properties used in configuring the grid on the x-axis |
| gridY | [[Grid\|Grid-(Structure)]] | ChartCore.Grid() | Properties used in configuring the grid on the y-axis |
| initialScrollLocation | [[ScrollLocation\|ScrollLocation-(Enumerations)]] | .left | The chart's initial scroll location after it has been drawn |
| overscroll | [Bool](https://developer.apple.com/documentation/swift/bool) | false | Determines if a chart will show a bounce effect on an overscroll event |
| padding | [UIEdgeInsets](https://developer.apple.com/documentation/uikit/uiedgeinsets) | UIEdgeInsets(top: 8.0, left: 8.0, bottom: 8.0, right: 8.0) | Padding applied to the left, top, right and bottom edges of the chart |
| smartZeroGridLine | [Bool](https://developer.apple.com/documentation/swift/bool) | true | Determines if the zero grid line is drawn only if it is needed |
| segment | [[Segment\|Segment-(Structure)]] | Segment() | Properties used in configuring the line segments on a line chart |
| tooltip | [[Tooltip\|Tooltip-(Structure)]] | Tooltip() | Properties used in the drawing of tooltips |
| zeroGridLine | [[Grid\|Grid-(Structure)]] | ChartCore.Grid(color: .opaqueSeparator, width: 1.0) | Properties used in configuring the zero grid line on the y-axis |