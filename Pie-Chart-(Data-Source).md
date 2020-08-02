# Pie Chart (Data Source)

## Overview
The following functions are part of the Pie Chart's Data Source method.

## numberOfItems(in pieChart: PieChart) -> Int

### Description
Asks the data source for the number of items that will be drawn on the chart

### Parameters

**pieChart**  
The requesting PieChart. 

### Return Value
Outputs Int.


## pieChart(_ pieChart: PieChart, backgroundColorForItemAt index: Int, selected boolSelected: Bool) -> UIColor

### Description
Asks the data source what the background color of the slice should be

### Parameters

**pieChart**  
The requesting PieChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs a UIColor value. If this method is not implemented, `UIColor.opaqueSeparator` will be used.


## pieChart(_ pieChart: PieChart, fillColorForItemAt index: Int, selected boolSelected: Bool) -> UIColor

### Description
Asks the data source what the fill color of the slice should be

### Parameters

**pieChart**  
The requesting PieChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs a UIColor value. If this method is not implemented, the value as defined in `Settings.slice.color` will be used and stepped down incrimentally.


## pieChart(_ pieChart: PieChart, tooltipTitleForItemAt index: Int) -> String

### Description
Asks the data source what the title for the tooltip should be

### Parameters

**pieChart**  
The requesting PieChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs String. If the output is `nil`, `Index \(index)` will be used.


## pieChart(_ pieChart: PieChart, tooltipValueForItemAt index: Int) -> String

### Description
Asks the data source what the value for the tooltip should be

### Parameters

**pieChart**  
The requesting PieChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs String. If the output is `nil`, the value of the payload at this index will be used.


## pieChart(_ pieChart: PieChart, valueForItemAt index: Int) -> Double

### Description
Asks the data source for the value at the specified index

### Parameters

**pieChart**  
The requesting PieChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs Double