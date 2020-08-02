# Bar Chart (Data Source)

## Overview
The following functions are part of the Bar Chart's Data Source method.

## barChart(_ barChart: BarChart, axisXGridLineActiveForItemAt index: Int) -> Bool?

### Description
Asks the data source whether the X-Axis grid line should be drawn on the left side of the UICollectionViewCell.

### Parameters

**barChart**  
The requesting BarChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs a Bool value. If the output is `nil`, the value as defined in `Settings.gridX.active` will be used.


## barChart(_ barChart: BarChart, axisXGridLineColorForItemAt index: Int) -> UIColor?

### Description
Asks the data source what the color of the X-Axis grid line drawn on the left side of the UICollectionViewCell should be.

### Parameters

**barChart**  
The requesting BarChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs a UIColor value. If the output is `nil`, the value as defined in `Settings.gridX.color` will be used.


## barChart(_ barChart: BarChart, axisXGridLineStyleForItemAt index: Int) -> ChartCore.LineStyle?

### Description
Asks the data source what the line style of the X-Axis grid line drawn on the left side of the UICollectionViewCell should be.

### Parameters

**barChart**  
The requesting BarChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs ChartCore.LineStyle. If the output is `nil`, the value as defined in `Settings.gridX.lineStyle` will be used.


## barChart(_ barChart: BarChart, axisXGridLineWidthForItemAt index: Int) -> CGFloat?

### Description
Asks the data source what the width of the X-Axis grid line drawn on the left side of the UICollectionViewCell should be.

### Parameters

**barChart**  
The requesting BarChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs CGFloat. If the output is `nil`, the value as defined in `Settings.gridX.width` will be used.


## barChart(_ barChart: BarChart, sectionTitleForItemAt index: Int) -> String?

### Description
Asks the data source for the title of this section, drawn to the right of the X-Axis grid line, should be

### Parameters

**barChart**  
The requesting BarChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs String. If the output is `nil`, an empty string will be used.


## barChart(_ barChart: BarChart, sectionTitleColorForItemAt index: Int) -> UIColor?

### Description
Asks the data source what the color of this section title text, drawn to the right of the X-Axis grid line, should be

### Parameters

**barChart**  
The requesting BarChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs UIColor. If the output is `nil`, the value as defined in `Settings.gridX.color` will be used.


## barChart(_ barChart: BarChart, sectionTitleFontForItemAt index: Int) -> UIFont

### Description
Asks the data source what the font of the section title text, drawn to the right of the X-Axis grid line, should be

### Parameters

**barChart**  
The requesting BarChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs UIFont. If the output is `nil`, `UIFont.preferredFont(forTextStyle: .caption1)` will be used.


## barChart(_ barChart: BarChart, tooltipTitleForItemAt index: Int) -> String

### Description
Asks the data source what the title for the tooltip should be

### Parameters

**barChart**  
The requesting BarChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs String. If the output is `nil`, `Index \(index)` will be used.


## barChart(_ barChart: BarChart, tooltipValueForItemAt index: Int) -> String

### Description
Asks the data source what the value for the tooltip should be

### Parameters

**barChart**  
The requesting BarChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs String. If the output is `nil`, the value of the payload at this index will be used.


## barChart(_ barChart: BarChart, valueForItemAt index: Int) -> Double

### Description
Asks the data source for the value at the specified index

### Parameters

**barChart**  
The requesting BarChart.

**index**  
The index value of the requesting item.

### Return Value
Outputs Double.


## maxValue(in barChart: BarChart) -> Double

### Description
Asks the data source for the max value of the chart

### Parameters

**barChart**  
The requesting BarChart.

### Return Value
Outputs Double.


## minValue(in barChart: BarChart) -> Double

### Description
Asks the data source for the min value of the chart

### Parameters

**barChart**  
The requesting BarChart.

### Return Value
Outputs Double.


## numberOfItems(in barChart: BarChart) -> Int

### Description
Asks the data source for the number of items that will be drawn on the chart

### Parameters

**barChart**  
The requesting BarChart. 

### Return Value
Outputs Int.