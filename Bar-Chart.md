## Overview
Bar charts display vertical bars either above or below the zero axis that represent their data and scroll horizontally. Tapping on a bar will display a customizable Tooltip and tapping on it again will cause the Tooltip to dismiss. Tapping on the Tooltip will cause the [[barChart(_ barChart: BarChart, didSelectItemAt index: Int)|Bar-Chart-(Delegate)#barchart_-barchart-barchart-didselectitemat-index-int]] delegate function to be executed.

Bar Charts are built on top of a UICollectionView for memory management and performance. 

## Method Reference
- [[DataSource|Bar-Chart-(Data-Source)]]
- [[Delegate|Bar-Chart-(Delegate)]]

## Settings
| Name | Type | Default Value | Description |
| --- | --- | --- | --- |
| backgroundColor | UIColor | UIColor.secondarySystemBackground | The background color of the chart |
| border | ChartCore.Border | ChartCore.Border() | The border that will be drawn around the chart |
| cornerRadius | CGFloat | 8.0 | The radius of the rounded corners that will be applied to the chart |
| gridX | ChartCore.Grid | ChartCore.Grid(lineStyle: .dashed) | The default configuration for all grids drawn for the X-Axis |
| gridY | ChartCore.Grid | ChartCore.Grid() | The default configuration for all grids drawn for the Y-Axis |
| gridYAxis | ChartCore.Grid | ChartCore.Grid(color: .systemRed) | The zero axis grid line |
| segment | Segment | Segment() | Used in configuring the line segments on a line chart |
| padding | UIEdgeInsets | UIEdgeInsets(top: 8.0, left: 8.0, bottom: 8.0, right: 8.0) | Padding applied to the left, top, right and bottom edges of the chart |
| tooltip | ChartCore.Tooltip | ChartCore.Tooltip() | Used in the drawing of tooltips |