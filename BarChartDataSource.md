## barChart(_ barChart: BarChart, axisXGridLineActiveForItemAt index: Int) -> Bool?

### Description
Asks the delegate whether the X-Axis grid line should be drawn on the left side of the UICollectionViewCell.

### Parameters

**barChart**  
The requesting BarChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs a Bool value. If the output is `nil`, the value as defined in `Settings.gridX.active` will be used.


## barChart(_ barChart: BarChart, axisXGridLineColorForItemAt index: Int) -> UIColor?

### Description
Asks the delegate what the color of the X-Axis grid line drawn on the left side of the UICollectionViewCell should be.

### Parameters

**barChart**  
The requesting BarChart. 

**index**  
The index value of the requesting item.

### Return Value
Outputs a UIColor value. If the output is `nil`, the value as defined in `Settings.gridX.color` will be used.