# Line Chart (Data Source)

## Overview
The following functions are part of the Line Chart's Data Source method.

## lineChart (_ lineChart: LineChart, axisXGridLineActiveForItemAt index: Int) -> Bool?

### Description
Asks the data source whether the X-Axis grid line should be drawn on the left side of the UICollectionViewCell.

### Parameters

**lineChart**  
The requesting LineChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs a Bool value. If the output is `nil`, the value as defined in `Settings.gridX.active` will be used.


## lineChart(_ lineChart: LineChart, axisXGridLineColorForItemAt index: Int) -> UIColor?

### Description
Asks the data source what the color of the X-Axis grid line drawn on the left side of the UICollectionViewCell should be.

### Parameters

**lineChart**  
The requesting LineChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs a UIColor value. If the output is `nil`, the value as defined in `Settings.gridX.color` will be used.


## lineChart(_ lineChart: LineChart, axisXGridLineStyleForItemAt index: Int) -> ChartCore.LineStyle?

### Description
Asks the data source what the line style of the X-Axis grid line drawn on the left side of the UICollectionViewCell should be.

### Parameters

**lineChart**  
The requesting LineChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs ChartCore.LineStyle. If the output is `nil`, the value as defined in `Settings.gridX.lineStyle` will be used.


## lineChart(_ lineChart: LineChart, axisXGridLineWidthForItemAt index: Int) -> CGFloat?

### Description
Asks the data source what the width of the X-Axis grid line drawn on the left side of the UICollectionViewCell should be.

### Parameters

**lineChart**  
The requesting LineChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs CGFloat. If the output is `nil`, the value as defined in `Settings.gridX.width` will be used.


## lineChart(_ lineChart: LineChart, sectionTitleForItemAt index: Int) -> String?

### Description
Asks the data source for the title of this section, drawn to the right of the X-Axis grid line, should be

### Parameters

**lineChart**  
The requesting LineChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs String. If the output is `nil`, an empty string will be used.


## lineChart(_ lineChart: LineChart, sectionTitleColorForItemAt index: Int) -> UIColor?

### Description
Asks the data source what the color of this section title text, drawn to the right of the X-Axis grid line, should be

### Parameters

**lineChart**  
The requesting LineChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs UIColor. If the output is `nil`, the value as defined in `Settings.gridX.color` will be used.


## lineChart(_ lineChart: LineChart, sectionTitleFontForItemAt index: Int) -> UIFont

### Description
Asks the data source what the font of the section title text, drawn to the right of the X-Axis grid line, should be

### Parameters

**lineChart**  
The requesting LineChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs UIFont. If the output is `nil`, `UIFont.preferredFont(forTextStyle: .caption1)` will be used.


## lineChart(_ lineChart: LineChart, tooltipTitleForItemAt index: Int) -> String

### Description
Asks the data source what the title for the tooltip should be

### Parameters

**lineChart**  
The requesting LineChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs String. If the output is `nil`, `Index \(index)` will be used.


## lineChart(_ lineChart: LineChart, tooltipValueForItemAt index: Int) -> String

### Description
Asks the data source what the value for the tooltip should be

### Parameters

**lineChart**  
The requesting LineChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs String. If the output is `nil`, the value of the payload at this index will be used.


## lineChart(_ lineChart: LineChart, valueForItemAt index: Int) -> Double

### Description
Asks the data source for the value at the specified index

### Parameters

**lineChart**  
The requesting LineChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs Double.


## maxValue(in lineChart: LineChart) -> Double

### Description
Asks the data source for the max value of the chart

### Parameters

**lineChart**  
The requesting LineChart. 

### Return Value
Outputs Double.


## minValue(in lineChart: LineChart) -> Double

### Description
Asks the data source for the min value of the chart

### Parameters

**lineChart**  
The requesting LineChart. 

### Return Value
Outputs Double.


## numberOfItems(in lineChart: LineChart) -> Int

### Description
Asks the data source for the number of items that will be drawn on the chart

### Parameters

**lineChart**  
The requesting LineChart. 

### Return Value
Outputs Int.