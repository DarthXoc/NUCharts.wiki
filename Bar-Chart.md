# Bar Chart

## Overview
Bar Charts display vertical bars either above or below the zero axis that represent their data and scroll horizontally. Tapping on a bar will display a customizable Tooltip and tapping on it again will cause the Tooltip to dismiss. Tapping on the Tooltip will cause the [[barChart(_ barChart: BarChart, didSelectItemAt index: Int?)|Bar-Chart-(Delegate)#barchart_-barchart-barchart-didselectitemat-index-int]] delegate function to be executed.

Bar Charts are built on top of a UICollectionView for memory management and performance. 

## Method Reference
- [[Data Source|Bar-Chart-(Data-Source)]]
- [[Delegate|Bar-Chart-(Delegate)]]

## Variables
- [[selectedIndex\|selectedIndex-(Property)]]
- [[settings\|Settings,-Bar-Chart-(Structure)]]