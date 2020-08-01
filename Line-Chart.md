# Line Chart

## Overview
Line Charts display a line drawn between points either above or below the zero axis that represent their data and scroll horizontally. Tapping on a point will display a customizable Tooltip and tapping on it again will cause the Tooltip to dismiss. Tapping on the Tooltip will cause the [[lineChart(_ lineChart: LineChart, didSelectItemAt index: Int?)|Line-Chart-(Delegate)#linechart_-linechart-linechart-didselectitemat-index-int]] delegate function to be executed.

Line Charts are built on top of a UICollectionView for memory management and performance. 

## Method Reference
- [[Data Source|Line-Chart-(Data-Source)]]
- [[Delegate|Line-Chart-(Delegate)]]

## Variables
- [[selectedIndex\|selectedIndex-(Property)]]
- [[settings\|Settings,-Line-Chart-(Structure)]]